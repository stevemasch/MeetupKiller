# MeetupKiller — On-Chain Specification (Base L2)

Status: implementable spec v1.0 · Scope: PRD v2.1 REQ-015…REQ-038, §5, Appendix D, Appendix G.2 · Target: Solidity 0.8.24, OpenZeppelin Contracts 5.x, Foundry, Base mainnet + Base Sepolia.

Global constants used throughout: USDC has **6 decimals**; all monetary values are `uint` in USDC base units (1 USDC = `1_000_000`); all timestamps are `uint64` unix seconds UTC; all bps are `uint16` where `10_000 = 100%`. No Base precompiles, no L2-specific opcodes: only ERC-20, EIP-712, ERC-721, ERC-4337 interfaces and `block.timestamp`. Every function that moves value is pull-payment or settles to a payee address supplied in a proof; no unbounded loops over user arrays.

---

## 1. Contract Inventory

| Contract | Purpose | Upgrade posture | Chain |
|---|---|---|---|
| EventRegistry | Canonical event/tier record: content hash, organizer, geohash, time window, capacity, ticket terms | UUPS + 48 h timelock | Base |
| EscrowVault | Custody of all USDC: campaign budgets, per-fill settlement, ticket escrow, creator pools, gas budgets | **Immutable** | Base |
| FeeSplit | Protocol fee parameters, accrual, treasury withdrawal, epoch pool accounting | UUPS + 48 h timelock | Base |
| AttestationRegistry | Merkle-root batch commits for attendance / organizer reputation | UUPS + 48 h timelock | Base |
| MeetupTicket | ERC-721 ticket, single redeem, transfer cap | **Immutable** | Base |
| OracleRegistry | Settlement signer set, threshold, key epochs | UUPS + 48 h timelock | Base |
| SponsorPolicy | Paymaster caps, allowlist of selectors, kill switch, per-wallet tiers | UUPS + 48 h timelock | Base |
| MeetupPaymaster | ERC-4337 verifying paymaster enforcing SponsorPolicy | UUPS + 48 h timelock | Base |
| TreasuryVault | L1 fee anchor; hold-only, rare manual sweeps | **Immutable** + Ownable2Step | Ethereum L1 |

### 1.1 Upgrade posture rationale

Rationale for the split: **custody is immutable; policy is upgradeable.** EscrowVault and MeetupTicket hold or gate user money and permanent user-facing assets, so a compromised upgrade key would be an instant total loss; they are deployed once with all mutable policy read through external addresses (`FeeSplit`, `OracleRegistry`, `EventRegistry`) that can be replaced by pointing a new version at the same vault only via the timelock. EventRegistry, AttestationRegistry, FeeSplit, OracleRegistry, SponsorPolicy and MeetupPaymaster carry evolving schemas and parameter sets (categories appended per REQ-015 governance, fee scopes, signer rotation, paymaster rules) and are UUPS proxies owned by the 48 h timelock. TreasuryVault on L1 is immutable and hold-only: it cannot move funds without a timelocked `release`, and it never custodies user money.

Because EscrowVault is immutable, its constructor wiring is permanent: `USDC`, `eventRegistry`, `feeSplit`, `oracleRegistry`, `paymaster`. Replacing any of those requires deploying `EscrowVaultV2` and migrating balances through a timelocked `drainTo` gated by `DEFAULT_ADMIN_ROLE` + 7-day delay. That is a deliberate, expensive escape hatch, not a routine path.

### 1.2 Roles (OZ `AccessControl`, all granted to the timelock unless noted)

| Role | Held by | Grants |
|---|---|---|
| `DEFAULT_ADMIN_ROLE` | 3-of-5 Safe behind 48 h TimelockController | role admin, upgrades |
| `REGISTRAR_ROLE` | backend signer (HSM) | create/update/cancel events, create tiers, open refunds, create campaigns |
| `SETTLER_ROLE` | backend signer (HSM) | commit/settle batches, close epochs |
| `ARBITER_ROLE` | 2-of-3 Safe (founder + counsel + advisor) | resolve disputes, force refunds |
| `ATTESTER_ROLE` | backend batcher | submit attestation batches |
| `MINTER_ROLE` | backend signer | mint tickets |
| `REDEEMER_ROLE` | backend scanner service | redeem tickets |
| `FEE_ADMIN_ROLE` | timelock only | fee bps per scope (raise needs 48 h), treasury address |
| `PAUSER_ROLE` | 2-of-3 Safe | pause new locks/mints/settles |
| `PAYMASTER_ROLE` | MeetupPaymaster | debit gas budgets |
| `TREASURY_ROLE` | timelock only | withdraw accrued protocol fees |

`AdminDelay`: `EventRegistry`, `FeeSplit`, `OracleRegistry`, `SponsorPolicy` use `AccessControlDefaultAdminRules` with `initialDelay = 48 hours` so that any admin transfer is publicly queued (OQ-1 default).

### 1.3 Invariants (asserted in Foundry invariant tests)

| # | Invariant |
|---|---|
| I-1 | `usdc.balanceOf(EscrowVault) >= sum(campaign.remaining) + sum(ticketEscrow.open) + sum(pool.unclaimed) + sum(gasBudget.open) + sum(ticketFeeReserve)` at all times, checked after every state transition |
| I-2 | A campaign's `remaining` never increases except by `fund`; it never goes negative; `spent <= funded` |
| I-3 | A fill `fillId` settles at most once, in any batch, forever (`settledFill[fillId] == true` terminal) |
| I-4 | `sum(feeAmount) + sum(netAmount) == grossAmount` per leaf, and `sum(leaf.gross) == batch.totalAmount` |
| I-5 | Ticket `tokenId` is redeemed at most once across the token's lifetime |
| I-6 | `ticketEscrow.released + ticketEscrow.refunded + ticketEscrow.open == ticketEscrow.deposited` per event |
| I-7 | Protocol fee bps: `adFeeBps <= 1000`, `ticketFeeBps <= 500`, `adFeeBps + ticketFeeBps` independent per scope |
| I-8 | No Merkle root is accepted twice: `rootUsed[root] == false` before, `true` after |
| I-9 | `EscrowVault.paused` never blocks `withdrawUnspent`, `claimRefund`, `claimCreatorProceeds`, `claimPoolShare` |
| I-10 | `OracleRegistry.epoch` only increases; a signature from an epoch `< current - 1` is rejected |

---

## 2. Full Interface Spec

Custom errors are declared per contract with the prefix shown (e.g. `EV_`, `VC_`, `FS_`, `AR_`, `MT_`, `OR_`, `SP_`). Every revert reason below refers to such an error; no `require` strings are used.

### 2.1 EventRegistry

| Function | Access | Preconditions → Effects | Reverts |
|---|---|---|---|
| `initialize(address admin, address usdc_, address feeSplit_)` | deployer once | sets roles; `_disableInitializers()` in constructor | `EV_AlreadyInit` |
| `createEvent(EventInput calldata in) returns (uint256 eventId)` | `REGISTRAR_ROLE` | `in.endsAt > in.startsAt`, `in.endsAt > block.timestamp`, `in.capacity > 0`, `in.geohash6 != 0`, `in.organizer != 0` (or `0` for aggregated), `in.categoryId < categoryCount` → writes `Event`, emits `EventCreated`; `eventId` = monotonic counter | `EV_BadWindow`, `EV_BadGeo`, `EV_BadCategory`, `EV_ZeroCapacity`, `EV_Paused` |
| `updateContentHash(uint256 eventId, bytes32 contentHash, bytes32 metadataHash)` | `REGISTRAR_ROLE` | event exists, not cancelled, `startsAt > block.timestamp` | `EV_UnknownEvent`, `EV_Cancelled`, `EV_TooLate` |
| `cancelEvent(uint256 eventId, uint8 reasonCode)` | `REGISTRAR_ROLE` or `organizer` | not already cancelled → `status = Cancelled`, emits `EventCancelled`; does not move money (EscrowVault reacts via `openRefunds`) | `EV_UnknownEvent`, `EV_AlreadyCancelled`, `EV_NotOrganizer` |
| `createTier(uint256 eventId, TierInput calldata t) returns (uint16 tierId)` | `REGISTRAR_ROLE` | `t.supply > 0`, `t.price <= MAX_TICKET_PRICE` (500 USDC), `t.saleEnd <= event.startsAt`, `t.refundFullUntil <= t.refundHalfUntil <= t.saleEnd` → writes tier, emits `TierCreated` | `EV_BadTier`, `EV_SaleAfterStart`, `EV_BadRefundWindow` |
| `lockRefundPolicy(uint256 eventId, uint16 tierId)` | `REGISTRAR_ROLE`, or auto on first mint | freezes tier refund policy permanently (`policyLocked = true`) | `EV_PolicyLocked` |
| `setEventGasBudgetBps(uint256 eventId, uint16 bps)` | `REGISTRAR_ROLE` | `bps <= 1000`, before first mint → organizer-funded gas share from the protocol fee accrual | `EV_BadBps`, `EV_TooLate` |
| `organizerOf(uint256 eventId) view returns (address)` | anyone | returns `address(0)` for aggregated listings | `EV_UnknownEvent` |
| `terms(uint256 eventId) view returns (EventTerms memory)` | anyone | `startsAt, endsAt, capacity, geohash6, organizer, ticketPriceMin, status, contentHash` | `EV_UnknownEvent` |
| `tierOf(uint256 eventId, uint16 tierId) view returns (Tier memory)` | anyone | price, supply, sold, refund windows, transferPolicy, policyLocked | `EV_UnknownTier` |
| `setPaused(bool)` | `PAUSER_ROLE` | blocks `createEvent`/`createTier` only | — |

Events (indexer read model — topic0 = `keccak256` of the canonical signature shown):

```
event EventCreated(uint256 indexed eventId, address indexed organizer, bytes32 indexed contentHash, bytes8 geohash6, uint64 startsAt, uint64 endsAt, uint32 capacity)
event EventUpdated(uint256 indexed eventId, bytes32 contentHash, bytes32 metadataHash)
event EventCancelled(uint256 indexed eventId, uint8 reasonCode, uint64 cancelledAt)
event TierCreated(uint256 indexed eventId, uint16 indexed tierId, uint128 price, uint32 supply, uint64 saleStart, uint64 saleEnd)
event RefundPolicyLocked(uint256 indexed eventId, uint16 indexed tierId)
event EventGasBudgetSet(uint256 indexed eventId, uint16 bps)
```

Indexer note: `EventCreated.organizer` is `address(0)` for aggregated listings; the read model keys `eventId → organizer` from this single event and must not assume non-zero.

### 2.2 EscrowVault (immutable)

Storage layout (order is final; `uint128` packing is intentional):

```
IERC20 usdc;                      // slot 0
address eventRegistry;            // slot 1 (packed)
address feeSplit;                 // slot 1
address oracleRegistry;           // slot 1
address paymaster;                // slot 2
bool paused;                      // slot 2
uint256 nextCampaignId;           // slot 3
mapping(uint256 => Campaign) campaigns;              // slot 4
mapping(uint256 => TicketEscrow) ticketEscrows;      // slot 5
mapping(bytes32 => bool) settledFill;                // slot 6
mapping(bytes32 => bool) rootUsed;                   // slot 7
mapping(bytes32 => uint64) fillCommittedAt;          // slot 8
mapping(bytes32 => bool) disputedFill;               // slot 9
mapping(bytes32 => uint32) openDisputesByEvent;      // slot 10
mapping(bytes32 => Pool) pools;                      // slot 11  (key = cellEpoch)
mapping(bytes32 => uint256) poolWeights;             // slot 12  (key = cellEpoch|eventId)
mapping(bytes32 => uint256) poolClaimed;             // slot 13
mapping(address => WalletRisk) wallets;              // slot 14  (gas)
```

`Campaign` struct: `address advertiser; uint128 funded; uint128 remaining; uint128 gasBudget; uint128 spentToday; uint64 dailyCapUsd; uint64 dayAnchor; uint64 lastSettleAt; uint32 maxBidUsd; uint8 status (0 none, 1 active, 2 paused, 3 closed);`.

`TicketEscrow` struct: `uint128 deposited; uint128 open; uint128 feeReserve; uint128 released; uint128 refunded; uint64 lastSaleAt; bool refundsOpen; uint64 refundOpenedAt;`.

`Pool` struct: `uint256 accrued; uint256 claimed; bool closed;` keyed `keccak256(abi.encode(bytes4 cell, uint64 epoch))`.

| Function | Access | Preconditions → Effects | Reverts |
|---|---|---|---|
| `createCampaign(address advertiser, uint256 campaignId, uint128 budget, uint64 dailyCapUsd)` | `REGISTRAR_ROLE` | `budget <= 50_000 USDC`, `dailyCapUsd <= budget`; pre-funds from an allowance pull in the same tx → `remaining = budget` | `VC_BadBudget`, `VC_DupCampaign` |
| `fund(uint256 campaignId, uint256 amount)` | anyone paying for that campaign (advertiser or `REGISTRAR_ROLE` relayer) | campaign active/paused, `amount > 0`; `safeTransferFrom` → `funded += amount; remaining += amount` | `VC_UnknownCampaign`, `VC_Closed`, `VC_Paused` |
| `withdrawUnspent(uint256 campaignId, uint256 amount)` | `campaign.advertiser` only | `amount <= remaining`, `block.timestamp >= lastSettleAt + 2` (one L2 confirmation), not disputed → `remaining -= amount`, transfer to advertiser | `VC_NotAdvertiser`, `VC_Insufficient`, `VC_SettleRace` |
| `setCampaignPaused(uint256 campaignId, bool paused)` | advertiser or `REGISTRAR_ROLE` | campaign not closed → toggles `status`; paused campaigns accept `fund` and settle but are excluded from clearing | `VC_UnknownCampaign`, `VC_Closed`, `VC_NotAdvertiser` |
| `fundGasBudget(uint256 campaignId, uint256 amount)` | `campaign.advertiser` or `REGISTRAR_ROLE` | `amount <= funded/10` and `gasBudget + amount <= funded/10`; moves USDC from `remaining` to `gasBudget` | `VC_GasCapExceeded` |
| `depositTicketEscrow(uint256 eventId, uint128 amount)` | `MINTER_ROLE` (called by MeetupTicket) | event exists, not cancelled → `open += amount; deposited += amount`, `lastSaleAt = now` | `VC_UnknownEvent`, `VC_Cancelled` |
| `commitSettlement(bytes32 batchId, bytes32 merkleRoot, uint128 totalAmount, uint32 fillCount, uint64 expiresAt, bytes[] sigs)` | `SETTLER_ROLE` | `totalAmount <= perBatchCap`, `fillCount <= 500`, `expiresAt > now`, `!rootUsed[root]`, threshold sigs valid for current oracle epoch → stores root, `committedAt = now`; emits `SettlementCommitted` | `VC_CapExceeded`, `VC_RootUsed`, `VC_BadSignature`, `VC_Expired`, `VC_Paused` |
| `settleFills(FillProof[] calldata fills, bytes32 merkleRoot)` | `SETTLER_ROLE` | for each: `block.timestamp >= committedAt + disputeWindow`, `!settledFill[fillId]`, `!disputedFill[fillId]`, `campaign.remaining >= net+fee`, per-fill cap, `feeAmount + net == gross`, `net+fee <= perFillCap`, leaf proves against root → debits campaign, credits `FeeSplit` fee, pays `payee` net (or pool) | `VC_DisputeWindow`, `VC_AlreadySettled`, `VC_BadProof`, `VC_CapExceeded`, `VC_FillDisputed`, `VC_Insufficient` |
| `dispute(bytes32 batchId, bytes32 fillId, bytes32 evidenceHash)` | campaign advertiser, event organizer of `contextId`, or `ARBITER_ROLE` | `now <= committedAt + disputeWindow`, fill not settled → `disputedFill[fillId] = true`, `openDisputes++`, emits `FillDisputed` | `VC_WindowClosed`, `VC_UnknownFill`, `VC_NotParty` |
| `resolveDispute(bytes32 fillId, bool uphold, uint128 payeeAmount)` | `ARBITER_ROLE` | fill disputed, not settled → `openDisputes--`; if `uphold` the fill is permanently voided (`settledFill = true` with 0 amount) else it becomes settleable with `payeeAmount` | `VC_NotDisputed` |
| `openRefunds(uint256 eventId, uint8 reason)` | `REGISTRAR_ROLE` or `ARBITER_ROLE` | event cancelled OR completion failed OR zero check-ins past cutoff → `refundsOpen = true`, `refundOpenedAt = now`, emits `RefundsOpened` | `VC_AlreadyOpen` |
| `claimRefund(uint256 eventId, uint256 tokenId)` | anyone (pays ticket owner) | `refundsOpen`, token not claimed, token owner retrieved from ticket contract → pays tier-appropriate amount, `refunded += amt` | `VC_NotOpen`, `VC_AlreadyClaimed`, `VC_NotOwner` |
| `cancelAttendeeTicket(uint256 tokenId)` | ticket owner (sponsored) | not redeemed, not already refunded, `now <= tier.refundHalfUntil`; refund `cut` = `P` if `now <= refundFullUntil`, else `P/2` (floor) → pays `cut` to owner, releases `cut * b / 10_000` back from `feeReserve`, calls `MeetupTicket.markRefunded`, `refunded += cut` | `VC_RefundClosed`, `VC_NotOwner`, `VC_AlreadyClaimed`, `VC_Redeemed` |
| `claimCreatorProceeds(uint256 eventId)` | `organizerOf(eventId)` | clean completion true (see §3.3), `openDisputes == 0`, not refunds-open → pays `open - ticketFeeReserve` to organizer, releases fee reserve to FeeSplit, `released +=` | `VC_NotComplete`, `VC_Disputes`, `VC_Refunding`, `VC_NotOrganizer` |
| `closeEpoch(bytes4 cell, uint64 epoch)` | `SETTLER_ROLE` | `now >= epochEnd(epoch) + 24h`, not already closed, `pool.accrued > 0` → computes weights from `AttestationRegistry.attendanceCount` (see §4.5), stores `poolWeights` summing `1e6`, emits `EpochClosed` | `VC_TooEarly`, `VC_EpochClosed`, `VC_EmptyPool` |
| `claimPoolShare(bytes4 cell, uint64 epoch)` | organizer of any event with a weight | closed epoch, not claimed → `share = accrued * w / 1e6`, pays organizer, marks claimed | `VC_NotClosed`, `VC_AlreadyClaimed`, `VC_NoWeight` |
| `sweepExpiredPool(bytes4 cell, uint64 epoch)` | `TREASURY_ROLE` | `now >= epochEnd + 365 days`, residual > 0 → residual to FeeSplit | `VC_TooEarly` |
| `chargeSponsoredGas(address source, uint256 amountUsd)` | `PAYMASTER_ROLE` | source is campaign gas budget or event gas budget with funds → debits | `VC_Insufficient`, `VC_NoBudget` |
| `setPaused(bool)` | `PAUSER_ROLE` | blocks lock/settle/mint/deposit only | — |
| `drainTo(address to)` | `DEFAULT_ADMIN_ROLE` | only when paused AND `pausedAt + 7 days` elapsed AND every campaign is closed | `VC_NotDrained` |

Events:

```
event CampaignCreated(uint256 indexed campaignId, address indexed advertiser, uint128 budget, uint64 dailyCapUsd)
event CampaignFunded(uint256 indexed campaignId, uint256 amount, uint128 remaining)
event CampaignPaused(uint256 indexed campaignId, bool paused)
event CampaignWithdrawn(uint256 indexed campaignId, address indexed advertiser, uint256 amount)
event GasBudgetFunded(uint256 indexed campaignId, uint256 amount)
event SettlementCommitted(bytes32 indexed batchId, bytes32 indexed merkleRoot, uint128 totalAmount, uint32 fillCount, uint64 committedAt, uint64 expiresAt)
event FillSettled(bytes32 indexed batchId, bytes32 indexed fillId, uint256 indexed campaignId, address payee, uint128 gross, uint128 fee, uint128 net, uint8 surface, uint256 contextId)
event FillDisputed(bytes32 indexed batchId, bytes32 indexed fillId, address indexed by, bytes32 evidenceHash)
event DisputeResolved(bytes32 indexed fillId, bool upheld, uint128 payeeAmount)
event TicketEscrowDeposited(uint256 indexed eventId, uint128 amount, uint128 open)
event RefundsOpened(uint256 indexed eventId, uint8 reason, uint64 openedAt)
event RefundClaimed(uint256 indexed eventId, uint256 indexed tokenId, address indexed buyer, uint128 amount)
event AttendeeCancelled(uint256 indexed eventId, uint256 indexed tokenId, address indexed buyer, uint128 refunded)
event CreatorProceedsReleased(uint256 indexed eventId, address indexed organizer, uint128 net, uint128 fee)
event EpochClosed(bytes4 indexed cell, uint64 indexed epoch, uint256 accrued, uint16 eventCount)
event PoolShareClaimed(bytes4 indexed cell, uint64 indexed epoch, uint256 indexed eventId, address organizer, uint256 amount)
event SponsoredGasCharged(address indexed source, uint256 amountUsd)
```

### 2.3 FeeSplit

| Function | Access | Preconditions → Effects | Reverts |
|---|---|---|---|
| `initialize(address admin, address usdc_, address treasury_)` | once | sets roles | `FS_AlreadyInit` |
| `accrue(uint256 amount, uint8 kind)` | `EscrowVault` only | `amount > 0` → `accrued[kind] += amount`, emits `FeeAccrued` | `FS_NotVault` |
| `setFeeBps(bytes32 scopeKey, uint16 adBps, uint16 ticketBps)` | `FEE_ADMIN_ROLE` | `adBps <= 1000`, `ticketBps <= 500`; a **raise** schedules `pendingFee[scopeKey]` with `effectiveAt = now + 48h`; a **lower or equal** applies same-block | `FS_BadBps`, `FS_TimelockActive` |
| `executeFeeChange(bytes32 scopeKey)` | anyone | `now >= effectiveAt` → applies pending | `FS_NotReady` |
| `cancelFeeChange(bytes32 scopeKey)` | `FEE_ADMIN_ROLE` | clears pending | `FS_NonePending` |
| `adBps(bytes32 scopeKey) view returns (uint16)` | anyone | falls back to `GLOBAL` scope (default 500) | — |
| `ticketBps(bytes32 scopeKey) view returns (uint16)` | anyone | falls back to `GLOBAL` (default 100) | — |
| `sweep(address to, uint256 amount)` | `TREASURY_ROLE` | `amount <= accrued[AD] + accrued[TICKET] - reserved` → transfer | `FS_Insufficient` |
| `setTreasury(address)` | `FEE_ADMIN_ROLE` | 48 h delayed via `AccessControlDefaultAdminRules`-style pending field | `FS_TimelockActive` |
| `splitPreview(uint256 gross, bytes32 scopeKey, uint8 kind) view returns (uint128 fee, uint128 net)` | anyone | pure math, mirrors on-chain rounding exactly | — |

`scopeKey = keccak256(abi.encode(uint8 scopeType, bytes32 scopeValue))` where `scopeType 0 = global, 1 = category, 2 = geohash4 cell, 3 = tag`. Resolution order at settle time: tag → category → cell → global, first non-zero wins; `adBps` never returns 0 for a configured scope unless explicitly set (a `0` value is rejected at set time; to disable a scope, call `clearScope`).

Events:

```
event FeeAccrued(uint8 indexed kind, uint256 amount, uint256 accruedTotal)
event FeeScopeSet(bytes32 indexed scopeKey, uint16 adBps, uint16 ticketBps, uint64 effectiveAt)
event FeeChangeCancelled(bytes32 indexed scopeKey)
event TreasurySwept(address indexed to, uint256 amount)
event TreasuryChanged(address indexed previous, address indexed next, uint64 effectiveAt)
```

### 2.4 MeetupTicket (ERC-721, immutable)

`tokenId` packing (uint256): `eventId << 96 | tierId << 80 | serial`. `eventId` is `uint64`, `tierId` `uint16`, `serial` `uint80` (per-tier counter). This makes `tokenId → (eventId, tierId)` decodable on-chain and by any indexer without a lookup call.

| Function | Access | Preconditions → Effects | Reverts |
|---|---|---|---|
| `mint(address to, uint256 eventId, uint16 tierId, bytes32 nonce, bytes calldata buyerSig)` | `MINTER_ROLE` | tier sale window open, `sold < supply`, `event.sold < capacity`, `nonce` unused; pulls `price` USDC from `to` into EscrowVault (`depositTicketEscrow`), splits fee into a **refundable reserve**, mints token, `usedNonce[nonce] = true` | `MT_SaleClosed`, `MT_SoldOut`, `MT_Capacity`, `MT_NonceUsed`, `MT_BadPrice` |
| `redeem(uint256 tokenId, bytes32 scanHash)` | `REDEEMER_ROLE` | token exists, not refunded, `redeemedAt == 0`; sets `redeemedAt`, `scanHash`, emits `TicketRedeemed`; a second call with the **same** `scanHash` is a no-op returning success (idempotent), a different hash reverts | `MT_AlreadyRedeemed`, `MT_UnknownToken`, `MT_Refunded` |
| `markRefunded(uint256 tokenId)` | `EscrowVault` (callback) | sets `refunded = true`, does not burn | `MT_UnknownToken` |
| `setBaseURI(string calldata)` | `DEFAULT_ADMIN_ROLE` | metadata only | — |
| `transferFrom` / `safeTransferFrom` (overridden `_update`) | token owner | `transferCount < tier.transferPolicy.maxTransfers` (0 = non-transferable, 1 = one hop, `type(uint8).max` = open), `block.timestamp < event.startsAt`, not redeemed, not refunded → `transferCount++` | `MT_TransferDisabled`, `MT_TransferCap`, `MT_AfterStart`, `MT_Redeemed` |
| `tokenState(uint256 tokenId) view returns (uint8, uint8, uint64)` | anyone | `(status 0 valid/1 redeemed/2 refunded, transferCount, redeemedAt)` | `MT_UnknownToken` |

Events:

```
event TicketMinted(uint256 indexed tokenId, uint256 indexed eventId, uint16 indexed tierId, address to, uint128 price, bytes32 nonce)
event TicketRedeemed(uint256 indexed tokenId, uint256 indexed eventId, bytes32 scanHash, uint64 at)
event TicketRefunded(uint256 indexed tokenId, uint256 indexed eventId, address to, uint128 amount)
event TicketTransferred(uint256 indexed tokenId, address indexed from, address indexed to, uint8 transferCount)
```

### 2.5 AttestationRegistry

| Function | Access | Preconditions → Effects | Reverts |
|---|---|---|---|
| `submitBatch(BatchHeader calldata h, LeafCounts[] calldata counts)` | `ATTESTER_ROLE` | `h.count` in `[1,100]`, `h.prevRoot == lastRoot` (chaining), `h.blockAnchor <= block.number - 20`, not a used root → stores root at `h.index`, `lastRoot = h.root`, `attendanceCount[eventId][epoch] += c` | `AR_BadSize`, `AR_ChainMismatch`, `AR_RootUsed`, `AR_TooRecent` |
| `revoke(bytes32 leaf, bytes32[] calldata proof, bytes32 root)` | `DEFAULT_ADMIN_ROLE` | leaf provable, not already revoked → `revoked[leaf] = true`, emits `AttestationRevoked` | `AR_BadProof`, `AR_AlreadyRevoked` |
| `verify(bytes32 leaf, bytes32[] calldata proof) view returns (bool)` | anyone | verifies against the **current** root only | — |
| `verifyAt(bytes32 leaf, bytes32[] calldata proof, uint64 index) view returns (bool)` | anyone | verifies against a historical root — used by third-party indexers (REQ-046) | `AR_UnknownBatch` |
| `rootAt(uint64 index) view returns (bytes32)` | anyone | batch history | `AR_UnknownBatch` |
| `attendanceCount(uint256 eventId, uint64 epoch) view returns (uint32)` | anyone | used by `closeEpoch` | — |

Events:

```
event BatchSubmitted(uint64 indexed index, bytes32 indexed root, bytes32 prevRoot, uint32 count, uint64 blockAnchor, uint64 submittedAt)
event AttestationRevoked(bytes32 indexed leaf, uint64 indexed index)
event AttesterChanged(address indexed previous, address indexed next)
```

### 2.6 OracleRegistry

| Function | Access | Preconditions → Effects | Reverts |
|---|---|---|---|
| `setSigners(address[] calldata signers, uint8 threshold)` | `DEFAULT_ADMIN_ROLE` (timelock) | `3 <= signers.length <= 9`, `2 <= threshold <= ceil(2n/3)`, all distinct, none zero, `now >= pendingEpochEffectiveAt` for the previous change → bumps `epoch`, clears old signer set at `now + 1 day` (grace so in-flight batches signed under the old epoch can still settle) | `OR_BadThreshold`, `OR_DupSigner`, `OR_TimelockActive` |
| `verify(bytes32 digest, uint64 epoch, bytes[] calldata sigs) view returns (bool)` | anyone | counts distinct signers of `epoch`, requires `>= threshold`; rejects `epoch < current - 1` | — |
| `isSigner(address) view returns (bool)` | anyone | — | — |
| `effectiveEpoch() view returns (uint64)` | anyone | — | — |

Events: `event SignersUpdated(uint64 indexed epoch, uint8 threshold, uint8 count, uint64 effectiveAt)`, `event OracleSigned(uint64 indexed epoch, bytes32 indexed digest, uint8 sigCount)`.

### 2.7 SponsorPolicy and MeetupPaymaster

| Function | Contract | Access | Effects / Reverts |
|---|---|---|---|
| `canSponsor(address wallet, bytes4 selector, uint256 gasLimit, uint8 tier) view returns (bool, uint8 reason)` | SponsorPolicy | anyone | reason codes: `0 ok, 1 killswitch, 2 selector, 3 walletCap, 4 globalCap, 5 gasLimit, 6 tier` |
| `setGlobalMonthlyCap(uint256 usd)` | SponsorPolicy | `FEE_ADMIN_ROLE` | raises need 48 h; default `250e6` (D.8) |
| `setWalletDailyCap(uint256 usd)` | SponsorPolicy | `FEE_ADMIN_ROLE` | default `0.50e6` per wallet per UTC day |
| `setTier(address wallet, uint8 tier)` | SponsorPolicy | `REGISTRAR_ROLE` | `0 = blocked, 1 = standard (30 ops/day), 2 = organizer (200 ops/day)` |
| `setSelectorAllowed(bytes4 selector, bool ok)` | SponsorPolicy | `FEE_ADMIN_ROLE` | blocks sponsorship of `withdrawUnspent`, `sweep`, upgrades |
| `killSwitch(bool)` | SponsorPolicy | `PAUSER_ROLE` | immediate, same block |
| `validatePaymasterUserOp(PackedUserOperation, bytes32, uint256) returns (bytes, uint256)` | MeetupPaymaster | EntryPoint | checks policy + gas budget source, reverts `PM_NotSponsored` |
| `postOp(PostOpMode, bytes, uint256, uint256)` | MeetupPaymaster | EntryPoint | charges `EscrowVault.chargeSponsoredGas(source, actualCostUsd)`; if source empty, falls back to global float and emits `SponsorFallback` |

Events: `event SponsorDecision(address indexed wallet, bytes4 indexed selector, bool ok, uint8 reason)`, `event SponsorshipCharged(address indexed source, address indexed wallet, uint256 usd)`, `event PolicyKillSwitch(bool on)`, `event GlobalCapChanged(uint256 usd, uint64 effectiveAt)`.

### 2.8 L1 TreasuryVault

| Function | Access | Effects |
|---|---|---|
| `recordSweep(bytes32 sourceChain, uint256 amount, bytes32 bridgeTxRef)` | `TREASURY_ROLE` | accounting only; emits `SweepRecorded`; does not move tokens |
| `release(address to, uint256 amount)` | `TREASURY_ROLE` via 48 h timelock | transfers USDC on L1 |
| `balance() view returns (uint256)` | anyone | — |

Events: `event SweepRecorded(bytes32 indexed sourceChain, uint256 amount, bytes32 bridgeTxRef)`, `event Released(address indexed to, uint256 amount)`.

Design note: Base-side fees accrue in `FeeSplit` and are **not** auto-bridged. Sweeping is an ops action (manual bridge transaction + `recordSweep` on L1) because automatic bridging would require cross-domain messaging (an L2 predeploy), which the portability rule excludes. Sweep cadence: monthly, or when `accrued > 5,000 USDC`.

---

## 3. Escrow Lifecycle

### 3.1 Ad escrow state machine

States per campaign: `NONE → ACTIVE → (PAUSED ↔ ACTIVE) → CLOSED`. Per fill: `NONE → COMMITTED → SETTLEABLE → SETTLED`, with `COMMITTED → DISPUTED → (VOID | SETTLEABLE)`.

| Transition | Trigger | Who | Timing rule |
|---|---|---|---|
| `NONE → ACTIVE` | `createCampaign` with USDC pull | `REGISTRAR_ROLE` (API call on advertiser behalf) | immediate |
| `ACTIVE → PAUSED` | `setCampaignPaused(true)` or daily cap hit | advertiser / `REGISTRAR_ROLE` | immediate; in-flight committed fills still settle |
| `ACTIVE → CLOSED` | `withdrawUnspent(remaining)` | advertiser | after last settle + 2 s |
| fill `NONE → COMMITTED` | `commitSettlement` | `SETTLER_ROLE` | batch `totalAmount <= 1,000 USDC`, `fillCount <= 500` |
| `COMMITTED → DISPUTED` | `dispute` | advertiser, organizer, arbiter | `committedAt + 24 h` at the latest |
| `COMMITTED → SETTLEABLE` | time passes | — | `now >= committedAt + 24 h`, not disputed |
| `SETTLEABLE → SETTLED` | `settleFills` | `SETTLER_ROLE` | before `expiresAt` (default `committedAt + 7 days`); after expiry a new batch must be committed |

Key rule: **commit and settle are two transactions at least 24 h apart.** This resolves D.3's contradictory phrasing ("reverts if called inside the 24 h dispute window" *and* "dispute window between proof-root publish and settle execution"): the window is between commit and settle, and settling inside it reverts. Escrow is debited only at settle, never at commit, so a committed-but-never-settled batch cannot strand funds.

### 3.2 Ticket escrow state machine

States per event: `NONE → SALES_OPEN → SALES_CLOSED → (SETTLED | REFUNDING → CLOSED)`.

| Transition | Trigger | Who | Timing |
|---|---|---|---|
| `NONE → SALES_OPEN` | first `depositTicketEscrow` | `MINTER_ROLE` | at first mint |
| `SALES_OPEN → SALES_CLOSED` | `event.endsAt` passes, or tier `saleEnd` passes | time | `now >= endsAt` |
| `SALES_CLOSED → SETTLED` | `claimCreatorProceeds` | organizer | earliest `endsAt + 60 min + 24 h` (attestation cutoff then dispute window) |
| `SALES_CLOSED → REFUNDING` | `openRefunds` | `REGISTRAR_ROLE` / `ARBITER_ROLE` | on cancellation (immediate) or failure to complete (after `endsAt + 60 min + 24 h`) |
| ticket `n/a → REFUNDED` | `claimRefund` | anyone (pays owner) | while `refundsOpen`; no expiry |

Money split at mint, for price `P` and `ticketBps = b`:
`fee = P * b / 10_000` (floor), `principal = P - fee`. Both are held in EscrowVault: `principal` in `ticketEscrow.open`, `fee` in `ticketEscrow.feeReserve`. Nothing leaves the vault at purchase. This is required by REQ-069 ("protocol ticket fee included (no fee kept on cancelled events)") and contradicts a literal reading of REQ-035 ("protocol fee routes at purchase"); see Gap G-2.

### 3.3 "Clean event completion" — executable rule

`EscrowVault.claimCreatorProceeds(eventId)` succeeds only if **all** of the following hold, evaluated in this order:

1. `event.status == Published` (never cancelled).
2. `block.timestamp >= event.endsAt + CHECKIN_WINDOW` where `CHECKIN_WINDOW = 60 minutes` (matches REQ-036's "end+60 min" late check-in boundary).
3. `attendanceCount[eventId][epoch] >= MIN_CHECKINS` where `MIN_CHECKINS = 1` (matches REQ-012's "≥1 checked-in attendee").
4. A settlement root covering the event's check-ins was committed at `t0 >= event.endsAt + CHECKIN_WINDOW` (attestation must be *after* the check-in window closes, otherwise late check-ins are omitted).
5. `block.timestamp >= t0 + DISPUTE_WINDOW` where `DISPUTE_WINDOW = 24 hours` (min 12 h, max 7 d, timelocked).
6. `openDisputesByEvent[eventId] == 0`.
7. `refundsOpen[eventId] == false`.

Therefore the earliest possible settlement is `endsAt + 60 min + 24 h`. Any condition failing keeps funds in escrow — the contract has no admin override; only `openRefunds` (which converts the event to REFUNDING) or a dispute resolution can change the outcome.

Cancellation variants and who can call:

| Path | Caller | Condition | Money movement |
|---|---|---|---|
| Organizer-cancel, paid event | `REGISTRAR_ROLE` (on organizer's signed API request) → `cancelEvent` + `openRefunds(reason=1)` | before `endsAt` | 100% of `P` back to each buyer via `claimRefund`; fee reserve also refunded; **no protocol fee kept** (REQ-069) |
| Organizer-cancel, free event | same | before `endsAt` | no money; attestation batch marks `cancelled` and applies organizer penalty (-20 per OQ-5) |
| Attendee cancel, full-refund tier | ticket owner calls `cancelAttendeeTicket(tokenId)` (sponsored) | `now <= tier.refundFullUntil` (default `startsAt - 48 h`) | `P` refunded from escrow, ticket marked refunded, serial returned to supply |
| Attendee cancel, half-refund tier | same | `refundFullUntil < now <= refundHalfUntil` (default `startsAt - 24 h`) | `P/2` refunded (floor), `P - P/2` stays as organizer proceeds, fee only on the retained half |
| Attendee cancel, no-refund | — | `now > refundHalfUntil` | reverts; buyer keeps ticket, may transfer if policy allows |
| No-show | nobody | `now > endsAt + CHECKIN_WINDOW`, not redeemed | no refund; principal settles to organizer net of fee (REQ-071), unless rule 3 fails |
| Zero check-ins | `REGISTRAR_ROLE` calls `openRefunds(reason=3)` | `now > endsAt + CHECKIN_WINDOW` and `attendanceCount == 0` | full refunds (REQ-069), organizer gets nothing |
| Dispute refund | `ARBITER_ROLE.resolveDispute` or `openRefunds(reason=4)` | any time before settlement | arbiter sets `payeeAmount`; remainder refunded pro-rata by a follow-up `openRefunds` |

Refund payout cap during REFUNDING: `claimRefund` pays `min(tierPrice, remainingOpenPerTicket)`, which prevents over-payment if a partially settled event is later converted to refunds. Settlement and refunding are mutually exclusive per event (`refundsOpen` blocks `claimCreatorProceeds` forever).

---

## 4. Fee Routing

### 4.1 The open problem, restated

REQ-018 says the remainder after the 5% cut goes "to event creator/host revenue share", and OQ-3 confirms "Net-of-fee shares (95% of ad fills at default, 99% of ticket revenue at default) route to the event creator/host revenue share." That is well-defined for the **event detail** slot: there is exactly one event on the page. It is undefined for the **search list** slot, where REQ-017 places one banner per 10 results after the 3rd result — a page whose results may span 3 cities, 4 organizers, and 1 aggregated listing with no native creator at all. Paying "the event creator" is impossible without an attribution rule, and paying nothing permanently is a product lie.

### 4.2 Three candidate rules

| Rule | Mechanics | Strength | Failure mode |
|---|---|---|---|
| A. Slot-context event organizer | Pay the organizer of the event whose card the slot is anchored to (detail page: the event; list page: result #3) | Trivial to verify on-chain, zero ambiguity | One arbitrary result captures 100% of a page's ad revenue; organizer can game rank to farm ad income; aggregated results pay `address(0)` |
| B. Geo-city pool | 95% accrues to a pool per geohash-4 cell, distributed pro-rata by verified attendance in the epoch | Cannot be gamed by rank; pays the organizers who actually create supply | Search across cells splits revenue by cell density; a single huge event in a cell dominates; slow (epoch-lagged) |
| C. Impression-share weighted split | 95% accrues per fill to the events that generated impressions in that epoch, weighted by impression share | Most economically faithful ("the ad was shown next to your event") | Requires per-fill impression attribution off-chain; heavy computation; impression counts are the advertiser's billing basis, so fraud in impressions directly inflates creator payouts |

### 4.3 Recommended default

**Hybrid: A for the detail surface, B for the list surface, C explicitly deferred.**

- **Event detail slot** (`surface = 0`): 100% of the 95% remainder to `EventRegistry.organizerOf(eventId)`, enforced on-chain — the settle leaf's `payee` must equal `organizerOf(contextId)` or the settlement reverts. If the event is aggregated (`organizer == address(0)`), the remainder routes to `FeeSplit` treasury, because there is no creator with a claim and paying a random address would be worse.
- **Search list slot** (`surface = 1`): 95% accrues to `creatorPool[cell][epoch]` where `cell = bytes4(event.geohash6)` of the **top-ranked result on the page** and `epoch = block.timestamp / 7 days`. The fill leaf sets `payee = address(0)` and `contextId = (uint64(cell) << 32) | epoch`. Organizers then claim pro-rata by **verified attendance** (`closeEpoch` + `claimPoolShare`), not by impression share. Attendance is the sybil-resistant, already-on-chain, already-audited quantity; impressions are not.
- **Rule C is rejected for MVP** and reserved for a `FeeSplit` upgrade after the ad system has impression-level on-chain anchors. Rationale to record: C's only advantage over B is precision, and its cost is trusting the same off-chain counter that bills the advertiser — circular.

Why not pure A on the list surface: it creates a direct incentive to manipulate ranking position, and the ranking is off-chain. Why not pure B on the detail surface: it would take money from the organizer whose page displayed the ad and give it to a cell-wide pool, which organizers would correctly read as a bait-and-switch on OQ-3.

### 4.4 Settlement math per surface

Let `gross` = billable fill amount in USDC base units, `b = adBps(scopeKey)`:

```
fee   = gross * b / 10_000          // integer floor, b <= 1000
net   = gross - fee                 // remainder never rounds to zero when gross >= 10_000
```

Detail surface (`surface = 0`):
```
require(payee == EventRegistry.organizerOf(contextId) || payee == address(0) && organizerOf(contextId) == address(0))
campaign.remaining -= (fee + net)
FeeSplit.accrue(fee, AD)
if (payee != 0) usdc.safeTransfer(payee, net) else FeeSplit.accrue(net, AD)
```

List surface (`surface = 1`, `payee` MUST be `address(0)`):
```
campaign.remaining -= (fee + net)
FeeSplit.accrue(fee, AD)
pools[cellEpoch].accrued += net
```
No transfer happens at settle; the pool holds it. This is where the unattributed 95% accrues: `pools[cellEpoch]`, keyed by `keccak256(cell, epoch)`.

Pool distribution at `closeEpoch(cell, epoch)`, with `c_i = attendanceCount[eventId_i][epoch]`:
```
T = Σ c_i                                  // if T == 0: pool stays closed-unclaimable, swept to treasury at +365d
cap = ceil(T / 4)                          // no single event may take >25%
c'_i = min(c_i, cap)
S = Σ c'_i
w_i = c'_i * 1_000_000 / S                 // floor
dust = 1_000_000 - Σ w_i                   // < eventCount, assigned to the largest w_i (tie -> lowest eventId)
```
Claim: `share_i = accrued * w_i / 1_000_000` (floor); residual `R = accrued - Σ share_i` is added to the claim of the highest-weight event (tie → lowest `eventId`), which makes the sum exact. Unclaimed weights after 365 days sweep to treasury via `sweepExpiredPool`.

Worked example, `gross = 2_000_000` (2.00 USDC), `b = 500`:
`fee = 100_000`, `net = 1_900_000`. Detail: organizer receives `1_900_000`. List: pool receives `1_900_000`; with `c = [70, 20, 10]`, `T = 100`, `cap = 25`, `c' = [25, 20, 10]`, `S = 55`, `w = [454_545, 363_636, 181_818]`, `dust = 1` → `w = [454_546, 363_636, 181_818]`.

Scope key used for the fee lookup is computed from the **event's** category and cell for detail fills, and from the cell for list fills, so a campaign bid in a cheap category cannot buy a discount on a premium one.

### 4.5 Ticket fee routing (1%)

`b_t = ticketBps(scopeKey)`, default `100`. At mint: `fee = P * b_t / 10_000`, `principal = P - fee`; both stay in the vault (fee in `feeReserve`, principal in `open`). At `claimCreatorProceeds`: `feeReserve → FeeSplit.accrue(fee, TICKET)`, `principal → organizer`. At `claimRefund`: `principal + feeReserve` share → buyer, `FeeSplit` is never credited. At no-show settlement: same as clean completion (fee to protocol, principal to organizer). Consequence: **the protocol never earns a fee on a refunded ticket**, which is exactly REQ-069 and cannot be expressed by routing the fee at purchase.

Gas budget carve-out (see §6): funded from `FeeSplit` accrual, never from ticket principal, because REQ-035 says "100% of ticket funds stay in on-chain escrow until clean event completion". Implementation: `EscrowVault.chargeSponsoredGas(source = eventGasBudget[eventId])` is pre-funded by `FeeSplit.preauthorizeGas(eventId, bps)` capped at `eventGasBudgetBps <= 1000` (10%) of the protocol's fee accrual for that event, not of the ticket price.

---

## 5. Oracle and Settlement

### 5.1 Signing scheme

Signers: 3 addresses held as (a) backend HSM key, (b) founder Ledger, (c) independent advisor key. Threshold **2-of-3**. Keys rotate every 90 days or on suspicion; rotation is a `setSigners` call through the 48 h timelock, which bumps `epoch`. Old signers remain valid for `epoch - 1` for exactly 24 h so in-flight batches do not fail; after that, signatures under the old epoch revert `VC_BadSignature`.

Signature envelope: EIP-712, not `personal_sign`, so the payload is human-readable in a hardware wallet and wallet-agnostic.

```
domain = { name: "MeetupKiller", version: "1", chainId: 8453 | 84532, verifyingContract: EscrowVault }

type SettlementBatch(bytes32 batchId, bytes32 merkleRoot, uint128 totalAmount,
                     uint32 fillCount, uint64 committedAt, uint64 expiresAt)
```

Exact byte layout of the signed digest:

```
digest = keccak256("\x19\x01" ‖ domainSeparator ‖ hashStruct(SettlementBatch))

domainSeparator = keccak256(abi.encode(
    keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
    keccak256("MeetupKiller"), keccak256("1"), chainId, address(escrowVault)))

hashStruct = keccak256(abi.encode(
    keccak256("SettlementBatch(bytes32 batchId,bytes32 merkleRoot,uint128 totalAmount,uint32 fillCount,uint64 committedAt,uint64 expiresAt)"),
    batchId, merkleRoot, totalAmount, fillCount, committedAt, expiresAt))
```

`sigs` is `bytes[]` of 65-byte `(r,s,v)`; recovery is `ECDSA.recover`, signers are deduplicated and each must be in the current epoch set; `v` must be 27/28 (reject EIP-155-encoded and `s > secp256k1n/2`). `batchId = keccak256(abi.encode(chainId, address(this), batchIndex, merkleRoot))` and must be unique.

### 5.2 Caps and window

| Parameter | Default | Bound | Change path |
|---|---|---|---|
| `perBatchCap` | 1,000 USDC | 100 … 25,000 | timelock 48 h |
| `perFillCap` | 100 USDC | 1 … 1,000 | timelock 48 h |
| `disputeWindow` | 24 h | 12 h … 7 d | timelock 48 h |
| `batchExpiry` | 7 d after commit | 1 d … 30 d | timelock 48 h |
| `maxFillsPerTx` | 100 | 1 … 500 | constant |

The caps are a **loss bound, not a pricing rule**. With REQ-017's fixed-price model a fill is roughly 0.02–0.10 USDC, so a 100 USDC per-fill cap binds only on a manifestly wrong batch — that is the intent. The binding constraint at beta is `perBatchCap = 1,000` against `maxBatchedEscrow` per campaign of 50,000, i.e. at most 10% of a campaign can be drained per batch, and a compromise needs 10 successful batches 24 h apart to drain one campaign.

### 5.3 Merkle proof verification

Sorted-pair tree (OZ `MerkleProof`), double-hashed leaves:

```
leaf = keccak256(bytes.concat(keccak256(abi.encode(
    bytes32 fillId, uint256 campaignId, address payee, uint128 gross,
    uint128 fee, uint128 net, uint8 surface, uint256 contextId))))
```

`bytes.concat` produces 32 bytes (not 64), which removes the classic second-preimage attack on `keccak256(abi.encodePacked(a,b))`. Nodes are sorted before hashing; odd nodes are promoted, not duplicated. Tree built over at most 500 leaves (depth ≤ 9, proof ≤ 9 × 32 = 288 bytes). Verification cost per fill is ~1.2k gas for 9 hashes plus calldata.

Settle loop per fill, in this order, so cheap checks fail first: `settledFill` → `disputedFill` → `block.timestamp >= committedAt + disputeWindow` → `campaign.remaining >= net + fee` → `fee + net == gross` → `gross <= perFillCap` → `MerkleProof.verify`. Then effects, then transfers last (checks-effects-interactions), all inside one `nonReentrant` frame.

---

## 6. Paymaster Policy

### 6.1 On-chain vs off-chain split

On-chain (`SponsorPolicy` + `MeetupPaymaster`) is the **hard ceiling**: the things that must be unbreakable even if the backend is compromised — global monthly spend, per-wallet daily cap, selector allowlist, kill switch, and the existence of funds. Off-chain (Pimlico/Coinbase service + our API) is the **soft layer**: per-IP rate limits, device fingerprinting, reputation scoring, suspicious-pattern detection, and the choice of which of several eligible sponsors pays.

Anything money-shaped is on-chain because a compromised service must not be able to spend beyond a fixed, publicly visible cap. Anything heuristics-shaped is off-chain because rules will change weekly and an on-chain update would need a 48 h timelock.

### 6.2 On-chain parameters

| Parameter | Default | Enforcement |
|---|---|---|
| `globalMonthlyCapUsd` | 250 USDC (D.8) | `monthlySpent + usdCost > cap` → reject; `killSwitch` auto-engaged at 100% by the service, but the contract refuses regardless |
| `perWalletDailyCapUsd` | 0.50 USDC / UTC day | per-wallet counter reset by `block.timestamp / 1 days` |
| `perOpGasLimit` | 500,000 | reject above |
| `tier` caps | tier 1: 30 ops/day; tier 2: 200 ops/day | `REGISTRAR_ROLE` sets tier; tier 0 blocks |
| selector allowlist | `createEvent, createTier, mint, redeem, cancelAttendeeTicket, createCampaign, fund` | `setSelectorAllowed` |
| `killSwitch` | false | `PAUSER_ROLE`, immediate, emits `PolicyKillSwitch` |

The paymaster must never sponsor `withdrawUnspent`, `sweep`, `commitSettlement`, `settleFills`, `setSigners`, or any upgrade — those are backend-signed and paid by the operator.

### 6.3 Escrow-funded gas budget

Two funding sources, both inside `EscrowVault`, both capped:

1. **Campaign gas budget** (advertiser money): `fundGasBudget(campaignId, amount)` moves USDC from `remaining` to `gasBudget`; total `gasBudget <= funded / 10` (10% of the campaign's total funding). Rationale: an advertiser whose campaign is running should not be able to have the platform's float drained by bots; they fund their own traffic. Gas debits are `chargeSponsoredGas(campaignIdAsSource, actualCostUsd)` in `postOp`.
2. **Event gas budget** (protocol fee money): funded from `FeeSplit` accrual, `eventGasBudgetBps <= 1000` of that event's accrued protocol fee, never from ticket principal. `FeeSplit.preauthorizeGas(eventId, bps)` transfers from accrual into `EscrowVault.eventGasBudget[eventId]`; `chargeSponsoredGas(eventIdAsSource, cost)` debits it.

`postOp` selection order: event budget → campaign budget (highest remaining) → global float. If all three are empty the operation is not sponsored at validation time (fail-closed write, fail-open read per §5), and the client receives an explicit retry error — never a silent drop.

### 6.4 Kill switch behavior

`killSwitch(true)` blocks **new** `validatePaymasterUserOp` calls; it does not revert already-submitted bundles, does not touch escrow, and does not block any withdrawal or refund. Recovery is `killSwitch(false)` by `PAUSER_ROLE`. A separate `pause()` on `EscrowVault` is stricter (blocks settlement too) and is reserved for an active exploit; routine budget exhaustion uses only the paymaster switch.

---

## 7. Attestation Batching

### 7.1 Leaf encoding

```
leaf = keccak256(bytes.concat(keccak256(abi.encode(
    uint8  kind,        // 0 = attendance, 1 = organizer_rep, 2 = no_show, 3 = event_cancelled
    address subject,    // attendee wallet or organizer wallet
    uint256 eventId,
    int16  points,      // +10 attend, -5 no-show, +5 host, -20 cancelled-spam (OQ-5)
    uint64 timestamp,   // check-in time (attendance) or event end (no-show)
    bytes32 salt        // random 32 bytes, prevents leaf enumeration by brute force
))))
```

The `salt` matters: without it, anyone can recompute `(address, eventId)` leaves and enumerate who attended an event by testing membership against the public root. With 32 random bytes the leaf is unguessable, and a user proves their own attendance by presenting their leaf + salt + proof. This satisfies REQ-046 (third-party verification) without publishing an attendance list.

### 7.2 Tree and batch

- Constructed off-chain by the batcher every **60 minutes**, or immediately when pending ≥ 100, whichever first.
- Batch size target 100, hard max 100, min 1 (a batch of one is allowed but wasteful; a batch of zero is not submitted).
- Sorted-pair tree, double-hashed leaves, odd node promoted.
- `BatchHeader`: `{ uint64 index, bytes32 root, bytes32 prevRoot, uint32 count, uint64 blockAnchor, uint64 fromTs, uint64 toTs }`.
- `blockAnchor` must be ≤ `block.number - 20` (**20 confirmations**): on Base this is ~40 s, far beyond the 1–2 block reorg depth, so an attestation can never reference a block that later disappears.
- Root chaining via `prevRoot` makes the batch sequence a hash chain. A missing or reordered batch is detectable by any third party, and `rootAt(index)` reconstructs the full history.

### 7.3 Reorg handling

Base's sequencer produces single-confirmation soft blocks; reorgs beyond 2 blocks are not expected but the design does not depend on that. Rules: (1) the batcher reads finalized state from an RPC at `block.number - 20`; (2) any check-in whose transaction is not in that window stays in the pending queue; (3) if a reorg is detected (parent hash mismatch against the stored anchor), the batcher drops the unsubmitted tree and rebuilds — no on-chain action is needed because nothing was submitted; (4) if a reorg happens *after* submission, the attestation stands (it is a claim, not a chain read) and correction happens through `revoke` + a new batch, which is the same path as a disputed attendance.

### 7.4 Third-party verification without the flagship API

An independent indexer needs three calls and zero trust: `AttestationRegistry.rootAt(index)` for the root, `verifyAt(leaf, proof, index)` for membership, and `EventRegistry.terms(eventId)` for the event's organizer and end time. The user supplies `(leaf, proof, index, salt)` in their portable export (REQ-046). Reputation is then computed client-side by summing `points` over verified leaves for that subject — the chain stores no per-user score, so there is no privileged oracle to trust and no aggregate that could be wrong. Revocations are checked per leaf via `revoked[leaf]` exposed through `verifyAt` returning `false` for revoked leaves.

---

## 8. Gas and Cost Validation

Assumptions, stated so they can be re-checked: Base L2 execution price **0.005 gwei**, ETH **$3,200**, L1 data fee **$0.002 per transaction** added on top of execution (post-EIP-4844 blob rates), ERC-4337 overhead **+40% on execution only** for sponsored user ops (EntryPoint validation + paymaster context + extra logs). Figures are estimates from opcode counting plus typical OZ 5.x storage patterns, not measurements on a live deployment; the runbook's `forge snapshot` step replaces them.

| Operation | Gas (est.) | USD (exec + data) | Notes |
|---|---|---|---|
| `createEvent` (2 cold slots + log) | 185,000 | 0.0050 (0.0061 sponsored) | strings are hashes only; no arrays |
| `createTier` | 95,000 | 0.0035 | per tier, 1–3 per event |
| `createCampaign` + first `fund` | 165,000 | 0.0046 | 2 slots + USDC transfer |
| `fund` top-up | 78,000 | 0.0033 | 1 slot + transfer |
| `commitSettlement` (root + 2 sigs) | 98,000 | 0.0036 | ECDSA ×2 ≈ 6k |
| `settleFills` per fill (50-fill tx) | 62,000 | 0.0011 | proof 1.2k + transfer 34k + accounting |
| `mint` ticket (ERC721 + escrow + fee reserve) | 148,000 | 0.0044 | 4 slots |
| `redeem` ticket | 52,000 | 0.0028 | 2 slots |
| `claimRefund` | 61,000 | 0.0031 | transfer + 2 slots |
| `submitBatch` (100 attestations) | 74,000 | 0.0032 | cost independent of leaf count |
| `claimPoolShare` | 68,000 | 0.0031 | — |
| UUPS upgrade | 38,000 | 0.0026 | timelock pays |

### 8.1 Recomputed D.7 table

| Flow at 10k events / 100k RSVPs / 10k locks | PRD | Recomputed | Verdict |
|---|---|---|---|
| 10k event creates (sponsored, +40%) | $80 | **$61** | PRD ~30% high |
| 100k RSVPs → 1,000 attestation batches | $8 | **$3** | PRD ~2.6× high |
| 10k ad locks (create + fund) | $80 | **$46** | PRD ~73% high |
| 10k ticket mints (20% of RSVPs paid) | not counted | **$44** | **missing from PRD** |
| 50k ad fills → 1,000 settle txs (50 fills each) | not counted ("~$1 sweeps") | **$53** | **missing; "~$1" is off by ~50×** |
| Fee sweeps + misc (~10 txns) | $1 | $0.03 | holds |
| **Total (~32,000 txns)** | **$169 (~21k txns)** | **$207** | **+22%, wrong composition** |

The PRD total lands within 25% of a bottom-up recomputation, but for the wrong reasons: it overstates the three lines it counts (by 30–73% each, because Base execution is cheaper than the assumed flat ~$0.008/tx) and omits two flows that are **47% of the true cost** (mints and settlement). The "~$1 for sweeps and misc" line is the load-bearing error — settlement is not misc.

Two claims do not survive scrutiny as written:

1. **"Batching saves 5–10x."** True of total *transaction count* (120k → 21k, 5.7×), false for the flow it is attached to: RSVP aggregation is 100k → 1,000, i.e. **100× in count and ~120× in cost** against the PRD's own per-tx rate ($960 naive vs $8 batched). The sentence should be split: total tx count 5–10×, RSVP line 100×.
2. **Composition hides the real optimization target.** Settlement (~$53–79 depending on fills per tx) and mints (~$44) are now comparable to event creation (~$61). Optimizing the attestation tree further is worthless at $3; batching fills harder inside `settleFills` and keeping ticket mint paths to one storage write each is where the remaining money is.

The strategic conclusion survives intact: $207 of chain cost is still well below the $1,380–6,000 six-month infra line, so chain choice remains a UX decision, not a cost decision.

---

## 9. Test Matrix (Foundry)

Naming is `test_<Contract>_<Behavior>`; invariant tests are `invariant_<Property>`. Each row is one test function.

| Contract | Test | Covers |
|---|---|---|
| EventRegistry | `test_CreateEvent_RevertsForNonRegistrar` | access control |
| | `test_CreateEvent_RevertsWhenEndsBeforeStarts` | window edge |
| | `test_CreateEvent_RevertsWhenEndsInPast` | window edge |
| | `test_CreateEvent_RevertsOnZeroGeohash` | input validation |
| | `test_CreateEvent_EmitsIndexedOrganizer` | event/read model |
| | `test_CancelEvent_RevertsWhenAlreadyCancelled` | idempotency |
| | `test_CancelEvent_ByOrganizerAllowedByRegistrar` | dual auth |
| | `test_UpdateHash_RevertsAfterStart` | window edge |
| | `test_CreateTier_RevertsWhenSaleEndAfterStart` | window edge |
| | `test_CreateTier_RevertsOnBadRefundOrdering` | refund policy |
| | `test_LockRefundPolicy_CannotBeUnlocked` | immutability |
| | `test_Pause_BlocksCreateButNotCancel` | pause scope |
| EscrowVault | `test_CreateCampaign_RevertsAboveMaxBudget` | cap |
| | `test_Fund_RevertsWhenClosed` | state machine |
| | `test_WithdrawUnspent_OnlyAdvertiser` | access control |
| | `test_WithdrawUnspent_CannotExceedRemaining` | invariant I-2 |
| | `test_WithdrawUnspent_RevertsWithinConfirmationWindow` | settle race |
| | `test_CommitSettlement_RevertsAbovePerBatchCap` | cap |
| | `test_CommitSettlement_RevertsOnDuplicateRoot` | replay |
| | `test_CommitSettlement_RevertsBelowThresholdSigs` | oracle threshold |
| | `test_CommitSettlement_RevertsOnOldEpochSignature` | key rotation |
| | `test_CommitSettlement_RejectsMalleableSignature` | ECDSA `s` bound |
| | `test_SettleFills_RevertsInsideDisputeWindow` | window edge |
| | `test_SettleFills_RevertsAfterExpiry` | window edge |
| | `test_SettleFills_RevertsOnDoubleSettle` | double-settle |
| | `test_SettleFills_RevertsOnDisputedFill` | dispute |
| | `test_SettleFills_RevertsOnPerFillCap` | cap |
| | `test_SettleFills_RevertsWhenFeePlusNetNeGoss` | arithmetic |
| | `test_SettleFills_DetailPayeeMustEqualOrganizer` | fee routing |
| | `test_SettleFills_SearchPayeeMustBeZero` | fee routing |
| | `test_SettleFills_RoutesFeeToFeeSplit` | fee routing |
| | `test_SettleFills_RevertsOnForgedProof` | merkle forgery |
| | `test_SettleFills_RevertsOnSecondPreimageLeaf` | merkle forgery |
| | `test_Dispute_RevertsAfterWindow` | window edge |
| | `test_Dispute_OnlyAdvertiserOrganizerArbiter` | access control |
| | `test_ResolveDispute_UpholdVoidsFillForever` | dispute |
| | `test_CancelAttendeeTicket_RefundsFullHalfNoneByWindow` | REQ-070 tiers |
| | `test_CancelAttendeeTicket_RevertsAfterHalfWindow` | window edge |
| | `test_CancelAttendeeTicket_ReleasesProportionalFee` | fee routing |
| | `test_CloseEpoch_AppliesQuarterCap` | pool math |
| | `test_CloseEpoch_WeightsSumToOneMillion` | pool math |
| | `test_ClaimPoolShare_SumNeverExceedsAccrued` | rounding |
| | `test_SweepExpiredPool_RevertsBefore365d` | timing |
| | `test_ChargeSponsoredGas_RevertsWithoutBudget` | gas budget |
| | `test_Pause_DoesNotBlockRefundOrWithdraw` | invariant I-9 |
| | `invariant_VaultSolvency` | I-1 |
| | `invariant_CampaignNeverNegative` | I-2 |
| MeetupTicket | `test_Mint_RevertsWhenSoldOut` | supply |
| | `test_Mint_RevertsOnRepeatedNonce` | replay |
| | `test_Mint_RevertsAfterSaleEnd` | window edge |
| | `test_Mint_SplitsFeeIntoReserve` | fee routing |
| | `test_Mint_OverflowsEventCapacity` | coupled cap |
| | `test_Redeem_SecondScanSameHashIsNoOp` | idempotency |
| | `test_Redeem_SecondScanDifferentHashReverts` | duplicate scan |
| | `test_Redeem_RevertsWhenRefunded` | refund after settle |
| | `test_Transfer_RevertsForNonTransferableTier` | transfer policy |
| | `test_Transfer_RevertsAboveMaxTransfers` | transfer cap |
| | `test_Transfer_RevertsAfterEventStart` | window edge |
| | `test_Transfer_RevertsWhenRedeemed` | redeemed guard |
| | `test_TokenIdDecodesEventAndTier` | encoding |
| | `test_OnERC721Received_ReentrancyBlocked` | reentrancy |
| AttestationRegistry | `test_SubmitBatch_RevertsAbove100Leaves` | batch size |
| | `test_SubmitBatch_RevertsOnPrevRootMismatch` | chaining |
| | `test_SubmitBatch_RevertsOnReusedRoot` | replay |
| | `test_SubmitBatch_RevertsWhenAnchorTooRecent` | reorg guard |
| | `test_SubmitBatch_UpdatesAttendanceCount` | pool input |
| | `test_VerifyAt_HistoricalRootWorks` | REQ-046 |
| | `test_Verify_FailsForRevokedLeaf` | revocation |
| | `test_Revoke_RevertsOnForgedProof` | merkle forgery |
| FeeSplit | `test_SetFeeBps_RaiseIsTimelocked` | OQ-1 |
| | `test_SetFeeBps_LowerAppliesImmediately` | OQ-1 |
| | `test_SetFeeBps_RevertsAbove1000Ad` | bps bounds |
| | `test_SetFeeBps_RevertsAbove500Ticket` | bps bounds |
| | `test_SetFeeBps_RejectsZeroScope` | scope disable path |
| | `test_ScopeResolution_TagBeatsCategoryBeatsCell` | precedence |
| | `test_SplitPreview_MatchesSettleRounding` | rounding parity |
| | `test_Sweep_OnlyTreasuryRole` | access control |
| OracleRegistry | `test_SetSigners_RevertsBelowThreshold` | threshold edge |
| | `test_SetSigners_RevertsOnDuplicateSigner` | rotation edge |
| | `test_SetSigners_TimelockEnforced` | timelock |
| | `test_Verify_RevertsTwoEpochsOld` | rotation edge |
| | `test_Verify_OldEpochValidFor24h` | rotation grace |
| | `test_Verify_DeduplicatesRepeatedSigner` | signature forgery |
| SponsorPolicy | `test_CanSponsor_KillSwitchBlocks` | kill switch |
| | `test_CanSponsor_WalletDailyCapResets` | cap reset |
| | `test_CanSponsor_GlobalCapBlocks` | cap |
| | `test_CanSponsor_SelectorAllowlist` | selector guard |
| | `test_CanSponsor_TierBlockedWallet` | tier |
| MeetupPaymaster | `test_ValidatePaymasterUserOp_RevertsWhenAllSourcesEmpty` | fail-closed |
| | `test_PostOp_ChargesEventBudgetFirst` | source order |
| | `test_PostOp_FallsBackToGlobalFloat` | fallback |
| Cross-contract | `test_ReentrantUSDC_CannotDrain` | reentrancy (mock token) |
| | `test_FullLifecycle_CreateSellSettleRefund` | end-to-end |
| | `test_UpgradeOnlyThroughTimelock` | upgrade guard |

Fuzzing targets: `settleFills` with random `(gross, bps)` asserting `fee + net == gross`; `closeEpoch` with random attendance vectors asserting `Σ share <= accrued` and `Σ w == 1e6`; `mint` with random price/supply asserting `Σ principal + Σ feeReserve == deposited`.

---

## 10. Deploy Runbook

### 10.1 Base Sepolia staging (ordered)

1. `forge build`, `forge snapshot` (record real gas, replace §8 numbers), `forge test -vvv` green, `forge coverage` ≥ 90% on EscrowVault/FeeSplit.
2. Confirm USDC: `cast call $USDC "decimals()(uint8)"` → `6`, `"symbol()(string)"` → `USDC`, `"currency()(string)"` → `USD`. Base Sepolia `0x036CbD53842c5426634e7929541eC2318f3dCF7e`; Base mainnet `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`. **Verify on-chain, never trust this document for the address.**
3. Deploy in this order (each dependency exists before its dependent): `TimelockController` (48 h, proposer = 3-of-5 Safe, executor = same, admin = same) → `OracleRegistry` proxy → `FeeSplit` proxy → `SponsorPolicy` proxy → `EventRegistry` proxy → `EscrowVault` (immutable, constructor takes the four above + USDC) → `MeetupTicket` (immutable, takes registry + vault) → `MeetupPaymaster` proxy (takes SponsorPolicy + EscrowVault + EntryPoint `0x0000000071727De22E5E9d8BAf0edAc6f37da032`).
4. Wire: `FeeSplit.grantRole(PAYMASTER, paymaster)`; `EscrowVault` constructor already fixes `feeSplit`/`eventRegistry`; `MeetupTicket` needs `EscrowVault` to be allowed to call `markRefunded` (vault is the only caller — set `vault` in constructor).
5. Transfer every proxy admin to the TimelockController; `renounceRole(DEFAULT_ADMIN_ROLE, deployer)` on all five upgradeable contracts; verify `hasRole` for deployer is false on all.
6. Grant operational roles to the backend HSM address: `REGISTRAR_ROLE`, `SETTLER_ROLE`, `MINTER_ROLE`, `REDEEMER_ROLE`, `ATTESTER_ROLE`. Grant `ARBITER_ROLE` to the 2-of-3 Safe. `PAUSER_ROLE` to the 2-of-3 Safe (fast response) and to the on-call hot key (documented).
7. Verify source: `forge verify-contract --chain 84532 --verifier etherscan` for all 8 contracts; confirm proxy + implementation both verified.
8. Smoke tests on Sepolia, in order: createEvent → createTier → mint (buyer pays test USDC) → redeem → second redeem with same hash (no-op) → submitBatch with 3 leaves → verifyAt → commitSettlement with 2-of-3 sigs on a 3-leaf tree → `settleFills` **before** 24 h (must revert) → `warp 24 h` → settle → claimCreatorProceeds (must revert: <1 check-in) → openRefunds → claimRefund. Then `withdrawUnspent` (unpaused) and again with `killSwitch(true)` (must still succeed).
9. Reconciliation: sum `FillSettled.gross` vs `FeeAccrued.amount` and assert `Σ fee == Σ gross × bps / 10⁴` with zero tolerance (PRD §7 gate: mainnet requires 0% mismatch on staging).
10. Chaos pass: pause mid-batch, kill switch mid-bundle, upgrade a proxy through timelock with `warp`, rotate signers mid-flight and confirm the old epoch still verifies for 24 h.

### 10.2 Mainnet

Same order, with these deltas: (a) 3-of-5 Safe, not 2-of-3; (b) timelock delay 48 h for upgrades and fee raises, 7 days for `drainTo`; (c) caps start at sep-verified values, then raise per §5.2 only after 30 clean days; (d) first week runs with `ads_v1` flag inside the app but contracts live — settlements proceed normally, just not surfaced; (e) a dry-run settlement with real 3-leaf batch and immediate refund before opening campaigns.

### 10.3 Audit scope and estimate (estimate)

Scope: 8 contracts, ~2,400–2,900 nSLOC (EscrowVault ~700, EventRegistry ~450, MeetupTicket ~350, FeeSplit ~300, AttestationRegistry ~250, OracleRegistry ~180, SponsorPolicy/Paymaster ~300, L1 TreasuryVault ~120) plus tests. Fixed-price audit with a mid-tier firm: **$25,000–45,000**, **4–6 weeks**, 2 auditors, one re-audit round included. Top-tier (Trail of Bits/Trail of Bits-class) would be $60k–90k and 6–8 weeks; a competitive platform (Sherlock/Cantina) is $30k–60k with a 2–3 week contest window plus judging. Budget **$35,000 and 6 weeks** as the planning number, with $8,000 contingency for re-audit of EscrowVault only. All of this is an estimate, not a quote.

Gate: no mainnet deploy until the report is published, all High/Critical findings closed and re-verified, and Medium findings either closed or documented with an accepted-risk note signed by the founder.

### 10.4 Rollback and kill-switch checklist

| Trigger | Action | Who | Time to effect |
|---|---|---|---|
| Settlement mispricing / bad batch | `SponsorPolicy.killSwitch(true)` stops gas to new ops; `EscrowVault.setPaused(true)` stops settle | on-call + Safe | same block |
| Disputed fill pattern | `dispute` on affected fills; no pause needed | organizer/advertiser | within window |
| Signer compromise | `OracleRegistry.setSigners` through timelock; old epoch dies after 24 h | Safe + timelock | 48 h (or 0 via pre-approved emergency proposal) |
| Contract exploit | `setPaused(true)`; refunds and withdrawals remain live by design | Safe | same block |
| Total loss scenario | `drainTo` after 7 days once paused and campaigns closed | Safe + timelock | 7 days |
| Fee param error | lower immediately, raise cancel | `FEE_ADMIN_ROLE` | same block / 48 h |

Never in the checklist: pausing refunds. If a pause ever blocks `claimRefund`, that is a bug, not a procedure.

---

## 11. Gaps Found in the PRD

**G-1 — Ad revenue attribution is undefined for the search surface.** REQ-018: "the remainder per payout rules (assumption: remainder to event creator/host revenue share — see OQ-3)"; OQ-3: "Net-of-fee shares (95% of ad fills at default…) route to the event creator/host revenue share." REQ-017 places a banner on "search/discovery list: max 1 banner slot per 10 event results", a page with no single creator. **Resolution:** §4.3 hybrid — detail slot pays `organizerOf(eventId)` enforced on-chain; list slot accrues to a geohash-4 epoch pool distributed by verified attendance, with a 25% per-event cap and a 365-day treasury sweep for the unattributed residual.

**G-2 — Ticket fee timing contradicts the refund promise.** REQ-035: "protocol fee routes at purchase via fee-split"; REQ-069: "all buyers are auto-refunded full face value… protocol ticket fee included (no fee kept on cancelled events)." A fee routed at purchase cannot be returned without clawing back treasury. **Resolution:** the fee is *accounted* at mint into a per-event `feeReserve` inside EscrowVault and only *released* to `FeeSplit` at clean completion (§3.2, §4.5).

**G-3 — The dispute window is specified twice with opposite semantics.** D.3: "reverts if called inside the 24 h dispute window"; D.6: "dispute window 24 h between proof-root publish and settle execution". Read literally, these contradict: one forbids settling during the window, the other describes settling after it. **Resolution:** two-phase commit — `commitSettlement` publishes the root, `settleFills` reverts before `committedAt + 24 h` and after `expiresAt` (§3.1, §5.2).

**G-4 — `EscrowVault.settle` is referenced but never declared.** D.6: "submitting oracle-signed batch roots to EscrowVault.settle"; D.3 canonical list has `release(...)` and no `settle`. **Resolution:** `commitSettlement` + `settleFills` replace both; `release` is dropped because a single-signature release cannot express a 50-fill batch.

**G-5 — The fee is a caller-supplied argument.** D.3: `FeeSplit.split(uint256 fillId, uint256 amount, uint16 adFeeBps, uint16 ticketFeeBps, bytes32 scopeId)`. If the caller passes the bps, any caller can pass 0 and the 5% is unenforceable. **Resolution:** `FeeSplit` reads bps from its own scope table and exposes only `accrue(amount, kind)` to the vault; the settle leaf carries the *applied* fee so it can be reconciled, but the contract recomputes and rejects any leaf whose fee is below the configured minimum (§2.3, §5.3).

**G-6 — "Immutable contracts" vs adjustable per-scope fees.** D.6: "Immutable contracts except OQ-1 timelock path"; D.1: "percent parameterized per category/geo/tags". **Resolution:** custody contracts immutable, policy contracts UUPS behind a 48 h timelock; the phrase "immutable" in D.6 is replaced by "no upgrade path for custody" (§1.1).

**G-7 — No-show settlement conflicts with the zero-check-in refund.** REQ-071: no-show "share settles to the organizer net of the REQ-035 fee-split on event completion"; REQ-069: "the event ends with zero verified check-ins… all buyers are auto-refunded". With zero check-ins every attendee is a no-show, so both rules fire. **Resolution:** zero check-ins is a failed event — refunds win, organizer gets nothing, and `claimCreatorProceeds` requires `attendanceCount >= 1` (§3.3 rule 3).

**G-8 — Refund policy is both organizer-set and immutable after sale, with no snapshot point.** REQ-070: "organizers may set stricter or looser windows but the rule is shown pre-purchase and immutable after first sale". Nothing says what "first sale" binds to. **Resolution:** `lockRefundPolicy` fires automatically on the first `mint` of that tier and is irreversible; the exact refund windows are emitted in `RefundPolicyLocked` so buyers can prove what they were promised.

**G-9 — Face-value resale cap cannot be enforced by an ERC-721.** REQ-038: "capped at face value (assumption); above-face resale blocked by contract rule". An ERC-721 has no visibility into the price of a peer-to-peer sale; `transferFrom` moves a token for any consideration or none. **Resolution:** the contract enforces what it can — `maxTransfers` (default 1) and a pre-start-only window — and the app enforces the price on platform-mediated transfers. Direct wallet-to-wallet transfers are capped in count but not in price; this limitation must be stated in the terms rather than implied away.

**G-10 — `geohash` type is inconsistent.** D.3: `createEvent(bytes32 contentHash, bytes32 geohash, uint256 ticketPrice)`; G.1: `geohash_5/6/7 TEXT` tier columns. **Resolution:** store `bytes8 geohash6` (6 ASCII chars packed) on-chain for one canonical precision, with pool cells as `bytes4(geohash6)`; the 5/7-char tiers remain an off-chain index concern (§2.1).

**G-11 — Caps are set at a scale that never binds.** D.6: "per-batch payout cap $1,000 USDC and per-fill cap $100 USDC on mainnet beta". Under REQ-017's fixed-price model a fill is cents, so a $100 per-fill cap permits a 1,000× overcharge per fill and the batch cap is the only real bound. **Resolution:** keep the published numbers for beta but add `maxFillsPerTx` and a per-campaign `maxSettlementPerDay` (= 10% of funded) so the bound is proportional to the campaign, not to an absolute dollar figure that will be wrong at every scale (§5.2).

**G-12 — "Ticketed-event gas budget" contradicts "100% of ticket funds stay in escrow".** D.8: "beyond the cap, gas is funded from campaign escrows / ticketed-event gas budgets"; REQ-035: "100% of ticket funds stay in on-chain escrow until clean event completion, then release to creator". Diverting ticket principal to gas breaks the promise. **Resolution:** the event gas budget is carved from the protocol fee accrual (≤10% of that event's fee), never from ticket principal; campaign gas budgets come from the campaign's own funds, capped at 10% (§6.3).

**G-13 — D.7's cost table has the right total for the wrong reasons, and one multiplier is misapplied.** D.7 totals "~21k txns ~$169" but omits ticket mints and per-fill settlement (together 47% of true cost) while overstating the three flows it does count by 30–73%; recomputed total is $207 across ~32,000 txns (§8.1). The takeaway's "batching saves 5–10x" is true of total transaction count (5.7×) but is attached to the RSVP flow, where it is 100× in count. **Resolution:** corrected table and split claim in §8.1. The strategic conclusion (infra dominates) survives.

**G-14 — Single-use ticket nonce vs offline scanning.** REQ-034 requires a "single-use nonce" and REQ-036 requires "offline-capable validation… with sequenced sync". Two offline scanners can both accept the same QR before either syncs; the chain cannot prevent it. **Resolution:** on-chain `redeem` is strictly single-use and idempotent per `scanHash`; offline scanners must gossip a per-device nonce ledger and are documented as best-effort, with the on-chain redeem as the authoritative record (§2.4).

## Amendment A1 — owner decisions of 2026-12-02

This amendment supersedes 4.3, 4.4 and the creator-payee half of 5.

Ad revenue is 100 percent platform (PRD R-18). Every settle leaf pays FeeSplit with the treasury as payee. There is no creator payee, so organizerOf(payee) validation, creatorPool, closeEpoch and claimPoolShare are deleted from the contract scope, from the settlement math and from the test matrix. What was split 5/95 is now a 100/0 route into the treasury, with cost recovery handled as an off-chain accounting split of what the treasury receives.

The ticket service fee is a rate card, not a constant (PRD R-20): percent of gross plus a per-ticket amount plus a per-event amount, read from scope config at accrual time. Default proposal is 3 percent plus EUR 0.35 per paid ticket plus EUR 3.00 per event. feeReserve still accrues at mint and releases only on clean completion, exactly as R-02 describes.

Unchanged and still binding: two-phase settlement, the 24 hour dispute window, oracle key epochs, the proportional daily settlement bound, immutable custody with upgradeable policy, and the test matrix minus the pool tests.

Gas impact: removing the pool claim removes one user-facing path, so the section 8 total drops slightly; settlement is unchanged because fills still settle in batches.
