# MeetupKiller — Build Plan v1.0

| Field | Value |
| --- | --- |
| Owner | Steve Mariani (PM/PO, sole reviewer) |
| Builder | One human dev + DeepSeek v4 Pro agent on Hermes (one session per task) |
| Scope | MVP: 3 Tenerife cities, native events + groups + RSVP + ticketing + ads marketplace on day 1 |
| Stack | Next.js App Router + TypeScript on Vercel; Supabase Postgres + PostGIS; Base L2 Solidity/Foundry + OpenZeppelin; Coinbase Smart Wallet + Pimlico; Cloudflare R2; Vonage SMS with Twilio fallback; MapLibre + OSM |
| Window | 13 weeks (90 days) to closed beta readout and open-launch go/no-go |
| Source | PRD v2.1 (§2, §4–§7, §9, §10, §12, Appendix D, Appendix F) |

## 1. Build Principles

### 1.1 The unit of work is a spec'd task
Every task in §3 is a complete work order: id, build instruction, file surface, an acceptance test that exists before the code does, and its blockers. The agent receives one task per session and no other context beyond the repo, the task text, and the linked PRD section. If the task text and the PRD disagree, the task text wins and the agent records the conflict in the PR description for Steve to resolve; it never invents scope.

### 1.2 Tests first, per task
Each task opens with a failing acceptance test committed in the same PR. The test lives at tests/acceptance/tNNN.spec.ts (or test/TNNN_*.t.sol for contracts, e2e/tNNN.spec.ts for browser flows) and is wired to a package script, so the exact command in the task is the exact command CI runs. A task with no acceptance test is not started. A test that passes before the implementation is rejected as vacuous during review.

### 1.3 One PR per task, one task per session
Branch name is task/T0NN-slug; PR title is the task id plus title; the PR body carries the acceptance command, the evidence output, and a one-line risk note. Squash merge only. The agent stops at PR-open and does not merge, deploy contracts, or touch production data. Maximum PR size is 600 changed lines excluding generated files and migrations; larger work is split before it starts.

### 1.4 Feature flags and merge-to-main discipline
Trunk-based: main is always deployable, everything incomplete ships dark behind a flag (events_v1, ads_v1, moderation_v1, ticketing_v1, beta_city). Flags are database-backed with a typed accessor and a guard that returns 404 (not 403) on a disabled surface. No long-lived branches, no release branches, no "merge Friday" rule — the flag is the release mechanism, and production promotion is a flag flip plus a checklist, not a deploy.

### 1.5 What the human reviews
| Gate | Artifact reviewed | Reviewer | Time box |
| --- | --- | --- | --- |
| Every PR | Diff, acceptance command output, migration diff if any | Dev (Steve spot-checks 1 in 5) | 30 min |
| Money paths (FeeSplit, EscrowVault, settlement, refunds) | Contract diff, invariant tests, before/after ledger fixture | Steve, mandatory | 90 min |
| Schema migrations | Destructive-change declaration, rollback plan | Steve, mandatory | 20 min |
| External-facing copy and legal pages | ES/EN/DE strings, counsel-approved text diff | Steve + counsel | 45 min |
| Weekly demo | Staging walkthrough of the week's epics | Steve | 60 min |
| Gate weeks (W4, W8, W11, W13) | Evidence pack from the gate script, not screenshots | Steve signs | 2 h |

### 1.6 Agent working agreement
The agent reads the task, runs the existing test suite first to confirm a clean baseline, writes the failing test, implements, runs typecheck, lint, unit and the acceptance test, then opens the PR. It stops and asks when: a task needs a second task's file surface, a secret or account is missing, a gate number in §5 cannot be met without a design change, or the PR would exceed the size cap. It never edits files outside the task's declared file surface without saying so in the PR body. Context budget: the agent loads the PRD section named in the task, not the whole PRD.

### 1.7 Task spec template
Every task in §3 follows: id and title; Build (what to produce); Files (declared surface); Test (exact runnable acceptance); Blocked by. Session estimate is 2–8 hours of agent work, including test authoring.

## 2. Epic Map

Epics are ordered by dependency. E01–E02 run first because the audit calendar, not the feature calendar, sets the critical path.

| Epic | Goal and one-line done definition | REQ coverage | Depends on |
| --- | --- | --- | --- |
| E01 Platform skeleton and CI | One deployable Next.js app with Postgres, migrations, flags and a blocking CI pipeline. Done when main auto-deploys to staging and a red pipeline blocks merge. | §7 groundwork, enabler for all | — |
| E02 Contracts on Base | Five contracts (EventRegistry, EscrowVault, FeeSplit, AttestationRegistry, MeetupTicket) tested and deployed to Base Sepolia. Done when forge tests, invariants and slither pass and addresses are committed. | REQ-018, 023, 024, 034, 035, 036, 038, 055, 069 | E01 |
| E03 Auth, invisible wallet, paymaster | Email and social login that provisions a passkey smart wallet and sponsors gas. Done when a new user RSVPs with one sponsored transaction and never sees a key. | REQ-001, 040 (OTP), §6.1, §7 sessions | E01, E02 |
| E04 Data and indexer | Chain events projected into a queryable read model with lag visibility. Done when the indexer replays Sepolia from genesis twice with identical state and exposes syncedThroughBlock. | REQ-023, 024, §5 consistency | E02 |
| E05 Events, groups, media | Creator publishes a geo event in five fields with hashed media. Done when a publish completes in under two minutes and the on-chain hash equals the stored hash. | REQ-009, 011 (enqueue), 024, 039, 046 | E03, E04 |
| E06 Discovery, map, search | Radius and keyword search over a live map. Done when seeded 10k events return p99 under 1.5 s with correct distance ordering. | REQ-002, §7 performance | E05 |
| E07 RSVP and guest path | One-tap RSVP for logged-in users and phone-verified RSVP for guests. Done when a logged-out visitor RSVPs from a share link and gets a ticket link and calendar file. | REQ-003, 004, 040, 045 (partial) | E03, E05, E06 |
| E08 Ticketing and check-in | Paid tiers, escrow-held funds, signed QR tickets, offline door scan, refunds. Done when buy, mint, scan once, reject duplicate and auto-refund all pass end to end. | REQ-034, 035, 036, 037, 069, 070, 071 | E07, E02 |
| E09 Ads marketplace | Self-serve campaign create, escrow funding, deterministic clearing, viewability accounting, aggregate reports. Done when a funded campaign fills one slot and the 5% split reconciles to zero. | REQ-013, 015–022, 049 (flagged) | E06, E02, E03 |
| E10 Moderation and DSA | Classifiers gate every publish; blocklist hides within one hour; console and transparency log work. Done when a CSAM-hash match never publishes and a blocklist append hides content in under 15 minutes. | REQ-007, 011, 025, 026, 066, 067, 068 | E05, E06 |
| E11 Notifications and alerts | Email, web push and SMS reminders, broadcasts and follow alerts. Done when a T-24h reminder and a 15-minute follow alert both fire in staging. | REQ-044, 045, 006, 007 (60 s ack) | E07, E09 |
| E12 i18n, SEO, PWA, legal | Three locales, indexable event pages, installable PWA, DSA legal surfaces. Done when all three locales render, rich results validate and an offline ticket opens. | REQ-025, 046, 047, 072, 073, §7.2 | E05, E06, E10 |
| E13 Observability | Seven golden signals dashboarded with paging alerts and a status page. Done when a staging latency injection pages in under five minutes with a working runbook link. | §7.1, §10 instrumentation | E01, E04, E09 |
| E14 Launch hardening and beta | Security gate, load gate, three-city seed, go/no-go evidence pack. Done when gate:beta prints PASS on every line and Steve signs the beta. | §12 Phase 1, REQ-055, §5 | All |

## 3. Task Backlog

Conventions: the acceptance command runs from the repo root; pnpm acc tNNN maps to tests/acceptance/tNNN.spec.ts, pnpm e2e tNNN to e2e/tNNN.spec.ts, and forge test --match-path test/TNNN to the contract suite. T-001 through T-010 are executable in an empty repo, in order. Each is mergeable on its own.

### E01 Platform skeleton and CI

- T-001 Monorepo baseline. Build: pnpm workspace with apps/web, workers/*, packages/shared, packages/db, packages/contracts; Turbo pipelines; TS strict; ESLint, Prettier, Vitest, Playwright config. Files: pnpm-workspace.yaml, turbo.json, tsconfig.base.json, apps/web/package.json. Test: pnpm install and pnpm typecheck and pnpm lint and pnpm test all exit 0. Blocked by: none.
- T-002 App shell and design tokens. Build: Next.js App Router with route groups (public), (app), (internal); header/footer; design tokens lifted from design/design-guide.html; health route. Files: apps/web/app/**, apps/web/styles/tokens.css. Test: pnpm build and pnpm acc t002 (GET /api/health returns 200 with status ok on a booted test server). Blocked by: T-001.
- T-003 Config contract. Build: zod-validated environment schema split server/client, .env.example, fail-fast boot, chain id and contract address config module. Files: packages/shared/src/config/**. Test: pnpm acc t003 (missing PIMLICO_KEY exits non-zero naming the variable; complete fixture env boots). Blocked by: T-002.
- T-004 Supabase local and migration harness. Build: supabase/config.toml, SQL migrations under packages/db/migrations, db:reset, db:check (pg_dump schema diff against committed snapshot), CI job. Files: packages/db/**, supabase/config.toml. Test: pnpm db:reset and pnpm db:check print migration count and schema hash match, exit 0. Blocked by: T-003.
- T-005 Identity schema. Build: users, wallets, passkey_credentials, auth_sessions, idempotency_keys, feature_flags, audit_log per Appendix G. Files: packages/db/migrations/0002_identity.sql. Test: pnpm acc t005 (insert user+wallet; duplicate address violates unique; expired session query returns zero rows). Blocked by: T-004.
- T-006 Event and geo schema. Build: groups, memberships, events with geography(Point) and geohash_5/6/7, GiST index, categories seeded with the 20 bilingual entries, tags, ticket_tiers, tickets. Files: packages/db/migrations/0003_core.sql, packages/db/seed/categories.ts. Test: pnpm acc t006 (seed three cities; 5 km radius around Santa Cruz returns expected counts in distance order; query plan uses the GiST index). Blocked by: T-005.
- T-007 API conventions layer. Build: error envelope code plus message, Idempotency-Key middleware with 24 h byte-identical replay, cursor pagination capped at 100, rate limiter (60/min per IP reads, 30/min per wallet writes), request trace id. Files: apps/web/lib/http/**, packages/shared/src/errors.ts. Test: pnpm acc t007 (duplicate POST returns identical body and leaves one row; limit 101 returns invalid_limit; 61st read returns 429 with retry_after). Blocked by: T-006.
- T-008 Feature flags and CI pipeline. Build: DB-backed flags with typed getter and guard; events_v1, ads_v1, moderation_v1, ticketing_v1, beta_city; GitHub Actions for typecheck, lint, unit, db:check, gitleaks, forge fmt and test; branch protection documented. Files: .github/workflows/ci.yml, apps/web/lib/flags.ts, docs/ci.md. Test: pnpm acc t008 (flag defaults off, override on, guard returns 404 when off) and a green CI run on the PR. Blocked by: T-007.

### E02 Contracts on Base

- T-009 Foundry workspace and EventRegistry create. Build: packages/contracts with OZ 5.x, foundry.toml, EventRegistry.createEvent(contentHash, geohash, ticketPrice), organizer auth, EventCreated. Files: packages/contracts/src/EventRegistry.sol, test/EventRegistry.t.sol. Test: forge test --match-path test/EventRegistry.t.sol (non-organizer reverts NotOrganizer; duplicate content hash reverts; event emitted with correct args). Blocked by: T-001.
- T-010 Event lifecycle. Build: updateHash, cancelEvent, paused guard, status enum, AccessControl roles for organizer and admin. Files: packages/contracts/src/EventRegistry.sol. Test: forge test --match-path test/EventRegistryLifecycle.t.sol (cancel freezes RSVP guard; updateHash by non-organizer reverts; paused rejects create). Blocked by: T-009.
- T-011 EscrowVault. Build: lock(campaignId, amount), release with 2-of-3 oracle signature plus Merkle proof, per-batch cap 1000 USDC, per-fill cap 100, 24 h dispute window, pull-only refund, nonReentrant, native USDC 6 dp. Files: packages/contracts/src/EscrowVault.sol. Test: forge test --match-path test/EscrowVault.t.sol (over-cap reverts CapExceeded; release inside window reverts DisputeWindowOpen; unspent refund always allowed; invariant sum released plus balance equals locked). Blocked by: T-010.
- T-012 FeeSplit. Build: split(fillId, amount, adFeeBps, ticketFeeBps, scopeId); per-scope config; 48 h timelock on raises; immediate lowers; Split event; sweep function. Files: packages/contracts/src/FeeSplit.sol. Test: forge test --match-path test/FeeSplit.t.sol (500 bps of 20 USDC yields 1.00 treasury and 19.00 creator; raise reverts before timelock; lower applies same block; bps argument not equal to stored config reverts). Blocked by: T-011.
- T-013 AttestationRegistry. Build: submitBatch(merkleRoot, count), operator set, claim(proof), revocation, attendance and organizerRep schema ids. Files: packages/contracts/src/AttestationRegistry.sol. Test: forge test --match-path test/AttestationRegistry.t.sol (100-leaf batch verifies one claim; double claim reverts; revoked claim fails; non-operator submit reverts). Blocked by: T-012.
- T-014 MeetupTicket. Build: ERC-721 mint(to, eventId, tierId, nonce), validate(qrPayload) single use, maxTransfers 1, face-value cap, fee hook on mint. Files: packages/contracts/src/MeetupTicket.sol. Test: forge test --match-path test/MeetupTicket.t.sol (duplicate validate reverts TicketUsed; second transfer reverts TransferLimit; sale above face reverts AboveFaceValue). Blocked by: T-013.
- T-015 Deploy scripts and address registry. Build: Deploy.s.sol per environment, address file written to packages/shared/src/addresses/{base-sepolia,base}.json, Basescan verification, multisig ownership transfer script. Files: packages/contracts/script/**. Test: pnpm contracts:deploy:sepolia and pnpm acc t015 (five addresses have bytecode; FeeSplit.adFeeBps default reads 500; owner is the multisig). Blocked by: T-014.
- T-016 Security pass. Build: slither config, forge coverage gate, invariant and fuzz suites, gas snapshot, threat model note. Files: packages/contracts/slither.config.json, docs/threat-model.md. Test: pnpm sec:slither exits 0 with no high findings; forge test --match-test invariant_ runs 10k runs clean; coverage report shows FeeSplit and EscrowVault at or above 95 percent. Blocked by: T-015.
- T-017 Audit prep pack. Build: frozen scope, ABI diff, known-issues list, test evidence bundle, checksum manifest, engagement checklist. Files: build/audit/**. Test: pnpm acc t017 (pack contains SOW, five ABIs, coverage, slither and invariant reports, manifest verifies). Blocked by: T-016.

### E03 Auth, invisible wallet, paymaster

- T-018 Email magic-link and session. Build: POST /v1/auth/start and POST /v1/auth/session, Resend delivery, 30-day sliding bearer with rotation, token_hash storage, revocation, GET /v1/me. Files: apps/web/app/api/v1/auth/**, packages/shared/src/auth.ts. Test: pnpm acc t018 (login yields token; /v1/me 200; idle 31-day token rejected; refresh extends expiry). Blocked by: T-008.
- T-019 Google and Apple OAuth. Build: PKCE flows, verified-email account linking to one user, no duplicate wallets, callback routes. Files: apps/web/app/api/v1/auth/oauth/**. Test: pnpm e2e t019 against staging test IdP (Google login lands on home; one user row; one primary wallet). Blocked by: T-018.
- T-020 Coinbase Smart Wallet provisioning. Build: CDP SDK integration, passkey creation on first login, wallet row smartwallet, deterministic re-provisioning, documented export/recovery path. Files: apps/web/lib/wallet/**, packages/shared/src/wallet.ts. Test: pnpm acc t020 (new user gets a Base Sepolia smart wallet; second login reuses the same address; no seed-phrase surface in the response). Blocked by: T-019.
- T-021 Pimlico paymaster. Build: ERC-4337 client, sponsor policy with per-wallet daily cap and monthly ceiling, kill switch, auto-pause at 100 percent with gas_sponsorship_exhausted, reads unaffected. Files: apps/web/lib/paymaster/**, workers/batcher/sponsor-policy.ts. Test: pnpm acc t021 (sponsored UserOp returns a Sepolia tx hash; 51st op in a day blocked; kill switch blocks all writes and leaves reads 200). Blocked by: T-020.
- T-022 Authorization matrix. Build: roles participant, organizer, co-organizer, advertiser, moderator; per-route guards; co-organizer scopes publish and check-in only. Files: apps/web/lib/authz/**. Test: pnpm acc t022 (5 roles by 12 routes matrix matches expectations; organizer gets 403 on moderator routes; co-organizer cannot delete a group). Blocked by: T-021.
- T-023 SMS OTP provider abstraction. Build: Vonage Verify primary, Twilio fallback, 6-digit, 10-minute TTL, 5 attempts then reissue, 5 per hour per number, shared counters across login and guest RSVP, ES/EN/DE template, provider failover without cap reset. Files: packages/shared/src/otp/**, workers/notify/sms.ts. Test: pnpm acc t023 (primary failure falls through to fallback; 6th SMS in an hour returns 429 RATE_LIMITED with retry_after; 3 consecutive failures block the number for an hour). Blocked by: T-018.

### E04 Data and indexer

- T-024 Indexer skeleton. Build: workers/indexer with viem watchContractEvent, cursor table, idempotent upserts, /v1/status with syncedThroughBlock, multi-RPC fallback. Files: workers/indexer/**, apps/web/app/api/v1/status/route.ts. Test: pnpm acc t024 (replay 500 Sepolia blocks twice yields identical row counts; syncedThroughBlock is monotonic and never regresses without a rewind flag). Blocked by: T-015.
- T-025 Read model projections. Build: events, tickets, attestations, campaigns, fills projections from chain events plus lag computation and staleness flag. Files: workers/indexer/projections/**. Test: pnpm acc t025 (fixture transactions match expected projection rows; simulated 60-block lag reports lagging true with block delta). Blocked by: T-024.
- T-026 Attestation batcher. Build: hourly cron building Merkle batches from pending attendance, submitBatch, mark attested, retry with backoff, cost logging per batch. Files: workers/batcher/**, packages/shared/src/merkle.ts. Test: pnpm acc t026 (250 pending produce 3 batches at or under 120 leaves; re-run is a no-op; cost per batch recorded in USDC base units). Blocked by: T-025.
- T-027 Reconciliation service. Build: daily job diffing on-chain FeeSplit and ticket events against the off-chain ledger by (fillId, amount, bps), mismatch report table, alert hook, admin endpoint. Files: workers/reconcile/**, apps/web/app/api/internal/reconcile/route.ts. Test: pnpm acc t027 (clean fixture reports zero mismatches; a one-cent drift produces exactly one mismatch row and fires the alert hook). Blocked by: T-026.
- T-028 Chain outage write queue. Build: durable queue for RSVP and check-in intents, replay on recovery, idempotency dedupe, staleness banner data source. Files: workers/queue/**, packages/db/migrations/0004_write_queue.sql. Test: pnpm acc t028 (stop RPC, 20 writes queue, restart, all 20 land once, audit shows zero duplicates and zero losses). Blocked by: T-027.

### E05 Events, groups, media

- T-029 Group create and read. Build: POST /v1/groups, GET /v1/groups/{id}, canonical category validation, tag normalization (lowercase, hyphen, 30 chars, max 5, dedupe, blocklist hook). Files: apps/web/app/api/v1/groups/**, packages/shared/src/taxonomy.ts. Test: pnpm acc t029 (create succeeds; invalid category returns 400 invalid_category; tag "Yoga  Class" normalizes to yoga-class and duplicates merge). Blocked by: T-028.
- T-030 Five-field event create and publish. Build: POST /v1/events with title, category, when, where, capacity; draft and publish transitions; status draft, pending_review, published; classificationScore in response; EventRegistry write through paymaster. Files: apps/web/app/api/v1/events/**, apps/web/lib/events/publish.ts. Test: pnpm acc t030 (five-field payload publishes and returns an on-chain hash; publish without category returns 400; event appears in search within 60 s). Blocked by: T-029.
- T-031 Media pipeline. Build: R2 presigned upload, sharp resize to three variants, sha256 content hash, media_assets row, hash pinned to EventRegistry.updateHash, content-type and size limits. Files: apps/web/app/api/v1/media/**, workers/media/**. Test: pnpm acc t031 (2 MB jpg upload yields three variants in R2; DB hash equals recomputed sha256; on-chain hash equals DB hash; 15 MB rejected). Blocked by: T-030.
- T-032 Creation wizard and templates. Build: /create wizard with five templates (one-off, recurring, fixture, class, fiesta), autosave draft, MapLibre geo picker, capacity and visibility defaults. Files: apps/web/app/create/**, apps/web/components/create/**. Test: pnpm e2e t032 (complete one-off template entering only five required fields in under two minutes; draft survives reload; template count is five). Blocked by: T-031.
- T-033 Organizer manage surface. Build: /e/[id]/manage with RSVP list, capacity and waitlist, remove attendee, co-organizer invite with scoped roles. Files: apps/web/app/e/[id]/manage/**, apps/web/app/api/v1/events/[id]/attendees/**. Test: pnpm e2e t033 (cap 2 admits two and waitlists the third; co-organizer with check-in scope can scan but gets 403 deleting the event). Blocked by: T-032.
- T-034 Portable export. Build: REQ-046 export bundle (members with consent receipts, event history, content hashes, reputation attestations) as JSON plus CSV validated against a published JSON Schema v1, plus import. Files: apps/web/app/api/v1/groups/[id]/export/**, packages/shared/schemas/export.v1.json. Test: pnpm acc t034 (export validates against schema v1; import round-trip restores 100 percent of member ids and attestation refs). Blocked by: T-033.

### E06 Discovery, map, search

- T-035 Search API. Build: GET /v1/events/search with ST_DWithin plus bbox, Postgres full-text keyword, category and date filters, rank by distance then start, max 50 per page, public pin rounded to three decimals, invalid coordinate rejection. Files: apps/web/app/api/v1/events/search/route.ts, packages/db/sql/search.sql. Test: pnpm acc t035 (three-city fixture returns expected counts at 5 km; ordering correct; returned pin has three decimals; lat 91 returns 400 invalid_geo). Blocked by: T-033.
- T-036 Map surface. Build: MapLibre plus OSM, viewport-driven queries with debounce, radius chips 1/5/25/50 km, clustering, list and map selection sync, mobile bottom sheet. Files: apps/web/app/(public)/page.tsx, apps/web/components/map/**. Test: pnpm e2e t036 (one network call per viewport settle; cluster expands on click; list selection highlights the pin and scrolls into view). Blocked by: T-035.
- T-037 Geohash tiers, cache and performance. Build: geohash_5/6/7 writes, cell expansion for radius queries, antimeridian-safe bounds, five-minute stale-while-revalidate cache keyed by cell and filters. Files: packages/shared/src/geo.ts, apps/web/lib/cache/**. Test: pnpm acc t037 (200-query benchmark at 10k seeded events reports p99 under 1500 ms and p50 under 300 ms; antimeridian query returns the expected event; cache hit ratio above 0.7). Blocked by: T-036.
- T-038 Search states and filters. Build: empty, loading, error and stale-banner states; category chips for the 20 categories; date range presets; saved filter in URL; rate-limit UX. Files: apps/web/components/search/**, apps/web/app/(public)/page.tsx. Test: pnpm e2e t038 (empty result shows a create-event call to action; stale banner appears when status lag exceeds threshold; URL round-trips all filters). Blocked by: T-037.

### E07 RSVP and guest path

- T-039 RSVP core. Build: POST /v1/events/{id}/rsvp yes or no, idempotency, atomic capacity counter, waitlist engagement, cancel until start, attendeeCount recompute under 5 s. Files: apps/web/app/api/v1/events/[id]/rsvp/route.ts, packages/db/migrations/0005_rsvp.sql. Test: pnpm acc t039 (100 concurrent requests at cap 100 yield exactly 100 yes and 1 waitlist; count converges under 5 s; cancel frees a seat and promotes the waitlist head). Blocked by: T-035.
- T-040 Guest share-link RSVP. Build: /s/[token] public page with no account prerequisite, phone verification via T-023, ticket link plus .ics, upgrade prompt after RSVP. Files: apps/web/app/s/[token]/**, apps/web/app/api/v1/guest/**. Test: pnpm e2e t040 (logged-out browser completes RSVP with phone only; generated .ics parses and contains DTSTART, UID and LOCATION; upgrade prompt shown once). Blocked by: T-039, T-023.
- T-041 Guest email path and calendar. Build: email verification alternative to SMS, magic .ics endpoint, Google and Apple calendar add links, resend limits, same anti-abuse counters. Files: apps/web/app/api/v1/guest/email/**, packages/shared/src/calendar.ts. Test: pnpm acc t041 (email OTP issues a ticket; ICS validates against RFC 5545 fields; sixth email in an hour returns 429). Blocked by: T-040.
- T-042 RSVP UI and ticket wallet. Build: one-tap RSVP on /e/[id] with optimistic state and rollback on failure, /tickets list with QR render and add-to-wallet links. Files: apps/web/app/e/[id]/**, apps/web/app/tickets/**. Test: pnpm e2e t042 on staging (single tap confirms under 3 s; ticket appears without reload; a failed write restores the previous state with a retry affordance). Blocked by: T-041.
- T-043 No-show and reputation rules. Build: attendance window default start minus 30 to end plus 60 with per-event override, late and unverified marking, no-show sweep at end plus 60, points plus 10, minus 5, minus 20, floor zero, attestation enqueue. Files: workers/reputation/**, packages/db/migrations/0006_reputation.sql. Test: pnpm acc t043 (clock-injected scenarios produce plus 10, minus 5, minus 20 and zero; out-of-window scan is flagged late and earns nothing). Blocked by: T-042.
- T-044 Abuse controls and reputation-gated gas. Build: per-wallet and per-IP limits on RSVP, device hash, burst detection, reputation gate above five RSVPs per day, paymaster cap interaction. Files: apps/web/lib/abuse/**, apps/web/app/api/v1/events/[id]/rsvp/route.ts. Test: pnpm acc t044 (200 RSVPs from one wallet in a minute admit 30 and return 429 for the rest; a low-reputation wallet above five per day requires an extra verification step). Blocked by: T-043.

### E08 Ticketing and check-in

- T-045 Ticket tiers. Build: POST tiers with early-bird and standard, per-tier supply and sale window, refund rule immutable after first sale, integer USDC base units. Files: apps/web/app/api/v1/events/[id]/tiers/**, packages/db/migrations/0007_ticketing.sql. Test: pnpm acc t045 (two tiers created; editing the refund rule after the first sale returns 409 rule_immutable; supply oversell blocked). Blocked by: T-044.
- T-046 Purchase, onramp and mint. Build: POST /v1/events/{id}/tickets, Stripe or onramp to USDC into EscrowVault, mint only after settlement, gasless mint, receipt, 1 percent fee split, idempotent webhook handling. Files: apps/web/app/api/v1/events/[id]/tickets/**, workers/payments/**. Test: pnpm acc t046 (paid purchase mints exactly one ticket; escrow balance equals gross; fee split routes 100 bps; replayed webhook does not double mint). Blocked by: T-045.
- T-047 Signed QR payload and validation. Build: payload of eventId, ticketId, nonce and expiry signed with a server key, POST /v1/tickets/validate, duplicate rejection, offline validation bundle with rotating public key. Files: packages/shared/src/ticket-qr/**, apps/web/app/api/v1/tickets/validate/route.ts. Test: pnpm acc t047 (first validate 200; second 409 duplicate_scan; tampered payload 400 invalid_ticket; offline validator agrees with server on 100 fixtures). Blocked by: T-046.
- T-048 Door scanner PWA page. Build: /scan with camera via BarcodeDetector and jsQR fallback, manual code entry, offline queue with sync badge, per-event scanner scoping. Files: apps/web/app/scan/**, workers/checkin-sync/**. Test: pnpm e2e t048 (50 fixtures scanned offline queue and sync to 50 attendance rows; a duplicate is rejected on sync; p95 scan under 2 s on staging device profile). Blocked by: T-047.
- T-049 Refunds and escrow release. Build: organizer cancel triggers full refund within 7 days including fee; attendee windows 48 h full, 24 h half, none after; no-show settles to organizer at end plus 24 h; oracle release path. Files: apps/web/app/api/v1/events/[id]/cancel/**, workers/refunds/**. Test: pnpm acc t049 (cancel refunds 100 percent including fee; 47 h cancellation full, 30 h half, 12 h zero; clean completion releases net to creator). Blocked by: T-048.
- T-050 Ticket wallet delivery. Build: buyer wallet page, email with .pkpass attachment, resend, transfer behind flag with face-value cap surfaced as 409. Files: workers/notify/ticket-email.ts, apps/web/app/tickets/[id]/**. Test: pnpm e2e t050 (wallet lists three tickets; .pkpass opens; transfer above face returns 409 AboveFaceValue). Blocked by: T-049.

### E09 Ads marketplace

- T-051 Campaign create and creative validation. Build: POST /v1/campaigns with keywords, geo radius or category, max bid, budget in USDC base units, flat banner creative (image, optional text, one URL), keyword normalization with accent folding and ES/EN/DE plural stemming. Files: apps/web/app/api/v1/campaigns/**, packages/shared/src/keywords.ts. Test: pnpm acc t051 (campaign created; animated creative rejected creative_rejected; Senderismos matches senderismo and Hiking matches hike). Blocked by: T-035, T-021.
- T-052 Advertiser allowlist and creative review. Build: business identity fields, DNS TXT domain-ownership check, banned category and keyword screen, landing-page scan, 2-day SLA queue with 24 h fast-track, reason codes. Files: workers/ads-review/**, apps/web/app/api/internal/ads-review/**. Test: pnpm acc t052 (unverified domain returns creative_rejected domain_unverified; approved campaign serves; SLA timer recorded per decision). Blocked by: T-051.
- T-053 Escrow funding. Build: POST /v1/campaigns/{id}/fund, USDC transfer into EscrowVault.lock, balance mirror, idempotency, card onramp path with disclosed fees. Files: apps/web/app/api/v1/campaigns/[id]/fund/**, apps/web/lib/ads/escrow.ts. Test: pnpm acc t053 (100 USDC funds with on-chain locked balance 100 and mirror 100; replay is idempotent; insufficient funds returns 402). Blocked by: T-035, T-021.
- T-054 Clearing engine. Build: deterministic eligibility and winner selection per (context, block-N): normalized keyword equality against category slug or tag, geo overlap, budget and cap checks; highest effective bid wins; max one slot per ten results after the third and one on event detail; audit record per fill; 100 ms added-latency budget. Files: packages/shared/src/clearing/**, apps/web/app/api/v1/slots/route.ts. Test: pnpm acc t054 (50-campaign fixture yields the same winner across 100 replays; zero eligible campaigns returns no slot; measured clearing p99 under 100 ms). Blocked by: T-052.
- T-055 Impression and click accounting. Build: viewability via IntersectionObserver (50 percent of pixels for 1 s), idempotent impression key, served versus billable split, click dedupe 30 minutes, frequency caps 3 per 24 h per user, integer spend debit. Files: apps/web/components/ads/**, apps/web/app/api/v1/impressions/route.ts. Test: pnpm acc t055 (offscreen render logs served not billed; one-second view bills once; two clicks in 30 minutes count once; spend equals impressions times price to the base unit). Blocked by: T-054.
- T-056 Reports and attribution. Build: GET /v1/campaigns/{id}/report with impressions, clicks, attributed verified attendances, spend, remaining escrow; last-touch attribution with impression within 7 days or click within 14 days of RSVP plus verified check-in; aggregate only. Files: apps/web/app/api/v1/campaigns/[id]/report/**, packages/db/sql/attribution.sql. Test: pnpm acc t056 (report matches ledger to the base unit; payload scan finds zero PII fields; boundary cases at day 7 and day 14 attribute correctly). Blocked by: T-055.
- T-057 Ads Manager UI. Build: /ads dashboard with create, fund, pause, withdraw, live spend chart, slot preview, ad labels. Files: apps/web/app/ads/**, apps/web/components/ads-manager/**. Test: pnpm e2e t057 (create, fund, observe a fill on search, pause and observe no fill, withdraw settles within one L2 confirmation). Blocked by: T-056.

### E10 Moderation and DSA

- T-058 Classifier pipeline. Build: text moderation via OpenAI plus an illegal-content prompt, image moderation plus perceptual hash, CSAM vendor interface with hard-block, thresholds, fail-closed on timeout, queue enqueue, latency budget. Files: workers/moderation/**, packages/shared/src/moderation/**. Test: pnpm acc t058 (known-bad fixtures block; benign pass; vendor hash match never publishes; classifier timeout yields pending_review not published). Blocked by: T-030.
- T-059 Review console. Build: /moderation with four queues (pre-publish, reports, legal, appeals), severity, city, category and age filters, oldest-first, keyboard actions approve, reject, hide, escalate, reason codes. Files: apps/web/app/moderation/**, apps/web/app/api/internal/moderation/**. Test: pnpm e2e t059 (flag appears in queue under 2 s; approve publishes; reject notifies creator with the reason code and writes reviewer id). Blocked by: T-058.
- T-060 Signed blocklist and enforcement. Build: append-only hash chain with prev_hash, Ed25519 signature, public read endpoint, flagship hide propagation with target 15 minutes and binding 1 hour, geo-block support, search and sitemap exclusion. Files: workers/blocklist/**, apps/web/app/api/v1/blocklist/route.ts. Test: pnpm acc t060 (append hides content in under 15 minutes in staging; verify detects a tampered entry; hidden event disappears from search, detail and sitemap). Blocked by: T-059.
- T-061 Community reports and DSA intake. Build: POST /v1/reports with 60 s acknowledgement, /legal/notice form with Article 16 fields in ES/EN/DE, abuse mailbox ingestion, tracking id, 24 h auto-receipt in submitter language. Files: apps/web/app/api/v1/reports/**, apps/web/app/legal/notice/**. Test: pnpm acc t061 (report returns tracking id and ackSla under 60 s; notice missing the good-faith statement returns 400; receipt email language matches submission locale). Blocked by: T-060.
- T-062 Appeals and SLA clocks. Build: creator appeal flow, 48 h decision clock, restore within 1 hour of an upheld appeal, SLA dashboard, breach alarms. Files: apps/web/app/api/v1/appeals/**, workers/sla/**. Test: pnpm acc t062 (appeal decided inside 48 h in the fixture; upheld appeal removes the blocklist entry and restores visibility in under 1 hour; illegal-content entries are not appealable). Blocked by: T-061.
- T-063 Transparency report export. Build: half-yearly generator from the log covering notices by category, language and outcome, median acknowledgement and decision times, blocklist appends with hide latency, appeals and reversal rate. Files: workers/reports/transparency.ts. Test: pnpm acc t063 (500 seeded events produce a report with all seven required sections; counts reconcile exactly to the log). Blocked by: T-062.

### E11 Notifications and alerts

- T-064 Notification service. Build: channel abstraction for email (Resend), web push (VAPID) and SMS, prefs, quiet hours, per-user rate limits, delivery log with five retries then dead-letter. Files: workers/notify/**, apps/web/app/api/v1/notification-prefs/route.ts. Test: pnpm acc t064 (disabled channel is suppressed; quiet hours defer to the next window; five failures dead-letter and alert). Blocked by: T-042.
- T-065 Reminders and broadcasts. Build: T-7d, T-24h and T-2h reminder jobs, organizer broadcast to 1000 members with no fee line, unsubscribe one-tap, CSV export. Files: workers/notify/reminders.ts, apps/web/app/e/[id]/manage/broadcast/**. Test: pnpm acc t065 (1000-member broadcast delivers with zero fee line and p95 under 5 minutes; unsubscribe honored on the next send). Blocked by: T-064.
- T-066 Follow alerts. Build: follow keyword plus radius plus category, dispatch within 15 minutes of a matching publish or ingest, dedupe, volume cap of three per hour. Files: workers/alerts/**, apps/web/app/api/v1/follows/**. Test: pnpm acc t066 (a hiking plus 10 km follow fires on a matching publish within the 15-minute fixture; twenty matches in an hour cap at three). Blocked by: T-065.
- T-067 Web push and install path. Build: VAPID keys, subscribe and unsubscribe endpoints, iOS add-to-home-screen guidance, install analytics, SMS and email fallback for non-subscribers. Files: apps/web/public/sw-push.js, apps/web/lib/push/**. Test: pnpm e2e t067 (subscribe then receive a test push in Chrome; a non-subscriber gets the email fallback and the fallback is logged). Blocked by: T-066.

### E12 i18n, SEO, PWA, legal

- T-068 Locale scaffolding. Build: next-intl with es-ES default, en and de; locale-prefixed routes; browser detection with a one-tap switch; persisted choice; English fallback for missing keys. Files: apps/web/i18n/**, apps/web/middleware.ts. Test: pnpm acc t068 (all three locales render home; a missing key falls back to English; the choice persists across sessions). Blocked by: T-038.
- T-069 String extraction and translation QA. Build: full extraction of UI strings, glossary, pseudo-locale, lint rule banning hardcoded user-facing strings, ES and DE review pass. Files: apps/web/messages/**, scripts/lint-i18n.ts. Test: pnpm lint:i18n reports zero hardcoded strings; pseudo-locale renders without overflow at three breakpoints. Blocked by: T-068.
- T-070 Legal and DSA surfaces. Build: /terms, /privacy, /cookies, /legal/notice, /legal/transparency, footer DSA contact and respondent entity, processing register, GDPR delete flow that removes off-chain PII and preserves on-chain hashes. Files: apps/web/app/legal/**, apps/web/app/api/v1/privacy/delete/**. Test: pnpm acc t070 (all five routes 200 in three locales; footer contact present; deletion removes off-chain PII and leaves the on-chain hash assertion true). Blocked by: T-063.
- T-071 SEO and structured data. Build: schema.org Event, Organization and BreadcrumbList JSON-LD, canonical policy (self for native, to source for aggregated), hreflang triple, sitemap index in 50k chunks, robots, OG image generation. Files: apps/web/app/e/[slug]/**, apps/web/app/sitemap.ts. Test: pnpm acc t071 (100 sampled pages validate against schema.org; hreflang triple present on every page; an aggregated page canonical equals the source URL). Blocked by: T-070.
- T-072 PWA shell and offline. Build: manifest, Workbox service worker, offline ticket cache, offline scan page, install prompt, Lighthouse budget in CI. Files: apps/web/public/manifest.webmanifest, apps/web/public/sw.js, apps/web/next.config.ts. Test: pnpm e2e t072 (offline reload renders the cached ticket QR and event detail; Lighthouse reports installable true and performance at or above 90 on staging). Blocked by: T-071.

### E13 Observability

- T-073 Metrics, logs and traces. Build: OpenTelemetry SDK, Prometheus endpoint, JSON logs with trace id and idempotency key and no PII, Sentry error capture, client-to-L2 trace propagation. Files: apps/web/lib/telemetry/**, workers/**/telemetry.ts. Test: pnpm acc t073 (a log line contains trace_id and no email or phone; the metrics endpoint exposes the twelve named metrics; a synthetic error appears in Sentry). Blocked by: T-028.
- T-074 Dashboards and alert rules. Build: one Grafana dashboard with the seven golden signals, alert rules for latency, indexer lag, paymaster at 70, 90 and 100 percent, webhook failure, queue age, fee mismatch above zero and availability burn, runbook links, staging_ prefix. Files: infra/grafana/**, infra/alerts/**. Test: pnpm acc t074 (injected slow query fires the latency alert within 5 minutes in staging; every alert carries a resolvable runbook URL). Blocked by: T-073.
- T-075 Reconciliation dashboard and status page. Build: escrow versus reported ledger view with a mismatch counter, public status page with five components, incident template, monthly uptime report job. Files: apps/web/app/status/**, workers/reports/uptime.ts. Test: pnpm acc t075 (clean data shows zero mismatch; injected drift turns the counter red; status page returns 200 listing API, indexer, paymaster, webhooks, moderation). Blocked by: T-074.
- T-076 Load test and performance gate. Build: k6 scenarios for discovery at 200 rps, RSVP at 50 rps and ad clearing, 10k event and 100k RSVP seed, CI staging job enforcing the three p99 gates. Files: tests/load/**, .github/workflows/load.yml. Test: pnpm load:gate asserts discovery p99 under 1500 ms, RSVP p99 under 3000 ms and ad-clear added latency under 100 ms, exiting non-zero on any miss. Blocked by: T-075.

### E14 Launch hardening and beta

- T-077 Security gate. Build: authorization matrix rerun, OWASP top-ten checks, dependency audit, secret scan, rate-limit abuse cases, webhook signature tests, CSP and security headers. Files: .github/workflows/security.yml, docs/security-review.md. Test: pnpm sec:gate reports zero critical or high findings and a 100 percent pass on the role matrix. Blocked by: T-072, T-076.
- T-078 Runbooks and kill-switch drills. Build: runbook per alert, incident severities, kill-switch drills for events_v1 and ads_v1, PITR restore drill, on-call rota document. Files: ops/runbooks/**, ops/drills/**. Test: pnpm drill:killswitch (flipping ads_v1 stops fills within 60 s and preserves escrow balances; PITR restore to T-1h matches row counts). Blocked by: T-077.
- T-079 Three-city seed and organizer onboarding. Build: city config for Santa Cruz de Tenerife, Puerto de la Cruz and Adeje, beta_city geo gate, 300 native and 500 aggregated listings with attribution and canonical links, onboarding checklist, 20 pilot organizers invited. Files: packages/db/seed/cities.ts, ops/beta/**. Test: pnpm acc t079 (beta_city on hides non-launch geography; 800 listings visible; every aggregated listing carries source name and canonical link). Blocked by: T-078.
- T-080 Go/no-go evidence pack. Build: gate script collecting every numeric gate in §5.2 plus audit report link, classifier evaluation, fee mismatch, load test, uptime and paymaster caps into one signed artifact. Files: scripts/gate-beta.ts, build/gates/. Test: pnpm gate:beta prints PASS or FAIL per gate and exits 0 only when all pass. Blocked by: T-079.

## 4. Environment and CI

### 4.1 Environments

| Environment | Chain and data | Purpose | Promotion gate |
| --- | --- | --- | --- |
| Local | Supabase CLI stack in Docker, Anvil fork of Base Sepolia, stub Vonage, Pimlico and Stripe adapters, fixture seed of three cities | Agent and dev inner loop; every task's acceptance test runs here | All task tests green locally |
| Preview | Per-PR Vercel deployment, branch Supabase project with migrations applied, Base Sepolia, sandbox paymaster capped at 5 USD/day | PR review, Playwright e2e, visual check | CI green plus one Steve review |
| Staging | Production-shaped, Base Sepolia, real Pimlico sponsor capped at 50 USD/month, classifiers in shadow mode, synthetic monitors, 10k-event load seed | Gate weeks, drills, load gate, e2e for money paths | Gate script passes |
| Production | Base mainnet, live USDC, paymaster capped at 250 USD/month, registered SMS sender, beta_city flag on | Closed beta then open launch | Steve signs go/no-go and the kill switches are armed |

### 4.2 CI pipeline stages

Every pull request runs the full pipeline; nothing is skipped by label except the load job, which runs on merge to main and on demand.

| Stage | Command | Gate | Blocks merge |
| --- | --- | --- | --- |
| Install | pnpm install --frozen-lockfile | Lockfile unchanged | Yes |
| Typecheck | pnpm typecheck | Zero errors, TS strict | Yes |
| Lint | pnpm lint and pnpm lint:i18n | Zero errors, zero hardcoded strings | Yes |
| Unit | pnpm test (Vitest) and forge test | All pass, coverage floor 70 percent overall | Yes |
| Contract | forge fmt --check, forge test, forge snapshot --check | No diff, invariants pass, gas snapshot within 10 percent | Yes |
| Migration | pnpm db:check | Schema snapshot matches; destructive change requires the declare-destructive label and Steve approval | Yes |
| Security | gitleaks, semgrep, npm audit --audit-level high, slither | Zero secrets, zero high findings | Yes |
| Integration | pnpm test:integration against Sepolia fork | Fund to fill to settle to fee-split reconciliation green | Yes |
| E2E | pnpm e2e against the preview URL | Guest RSVP, paid ticket scan, campaign fund-to-report | Yes |
| Build and budget | pnpm build, bundle size check, Lighthouse budget | Build succeeds, budgets met | Yes |
| Deploy | Vercel preview, then staging on merge to main | Health check 200 | No, but alerts |

### 4.3 Secrets management

Three tiers: GitHub Actions secrets for CI only; Vercel environment variables scoped per environment for the app; Supabase Vault for runtime third-party keys that workers read. No secret is ever readable from the client bundle, and a CI step greps the built client output for the names of every known secret. Contract deployer keys live on hardware wallets and never in CI; deployment is a manual script run by Steve or the dev with the multisig as final owner.

| Secret class | Examples | Rotation | Holder |
| --- | --- | --- | --- |
| Chain | Deployer key, oracle signer, multisig shares | 90 days or on incident | Hardware wallet, 2-of-3 |
| Provider | Pimlico, CDP, Vonage, Twilio, OpenAI, R2 | 90 days | Vercel env and Supabase Vault |
| Session and signing | QR signing key, blocklist key, VAPID keys | 180 days with overlap window | Supabase Vault |
| Payments | Stripe, onramp webhook secrets | 90 days | Vercel env |

### 4.4 Branch and release policy

Trunk-based with short-lived task branches. main is protected: linear history, required checks, one approval for money or schema PRs. Merges to main auto-deploy staging. Production is a promotion of the same commit with a flag flip plus the checklist in §1.5, never a cherry-pick. Weekly tag release-YYYY.WW marks the commit deployed to production. Contracts are released separately: a tagged forge build, a multisig transaction, a post-deploy verification script, and an entry in build/audit/deploy-log.md. Rollback is a flag flip for features, an indexer rewind to syncedThroughBlock for read-model drift, and a forward-only fix for migrations, with PITR as the last resort.

## 5. Definition of Done and Quality Bars

### 5.1 Per-layer definition of done

| Layer | Done means | Verified by |
| --- | --- | --- |
| Task and PR | Acceptance test committed and passing, typecheck and lint clean, PR body carries evidence output, no file outside the declared surface | CI plus dev review |
| Contract | Unit, fuzz and invariant tests, coverage at or above 90 percent on money paths, slither clean, gas snapshot committed, owner is the multisig | Dev plus Steve on money paths, auditor at gate |
| API | Contract tests for every error code, idempotency proven, rate limit proven, p99 within budget on staging | CI integration job plus load gate |
| Data | Migration forward-only, snapshot updated, seed reproducible, destructive change approved, PITR drill passed | CI migration job plus Steve |
| Frontend | e2e covers the happy path and one failure path, keyboard reachable, Lighthouse budgets met, all strings translated | Playwright plus Lighthouse job |
| Money | Ledger fixture reconciles to the base unit, refund and cancel paths covered, dispute window enforced, reconciliation job zero mismatch | Steve mandatory plus T-027 and T-075 |
| Moderation | Fail-closed proven, blocklist propagation timed, transparency log tamper test, SLA clocks fire | Steve plus T-060 through T-063 |
| Ops | Alert fires in a drill, runbook link resolves, kill switch proven, restore drill passed | Steve at gate weeks |

### 5.2 Numeric gates

| Gate | Target | Measured by | Signed off by |
| --- | --- | --- | --- |
| Discovery latency | p50 under 300 ms, p99 under 1.5 s at 10k events | pnpm load:gate on staging, 200 rps, 15-minute soak | Steve |
| RSVP latency | p99 under 3 s end to end including L2 soft-confirm | pnpm load:gate, 50 rps | Steve |
| Ad clearing latency | Under 100 ms added at p99 | pnpm acc t054 plus load:gate | Steve |
| Fee-split reconciliation | 0 percent mismatch at mainnet gate; no mismatch above 0.1 percent ever ships | Daily reconciliation job, dashboard counter, T-027 fixture | Steve |
| Classifier quality | Pre-publish coverage 100 percent; illegal-content precision at or above 0.95 and recall at or above 0.90 on a 500-item labelled set; human queue median decision under 4 h | Label set evaluation script plus queue metrics | Steve approves the label set |
| Availability | 99.9 percent monthly on the flagship | Synthetic monitors plus monthly uptime report | Steve |
| Silent write loss | Zero, proven by replaying queued writes across a simulated sequencer outage | T-028 audit with zero duplicates and zero losses | Steve |
| Blocklist enforcement | Median 15 minutes, binding maximum 1 hour | Timed staging drill, transparency log metrics | Steve |
| Report acknowledgement | Under 60 s | T-061 acceptance plus production metric | Dev |
| Follow alert dispatch | Under 15 minutes | T-066 fixture plus production metric | Dev |
| Paymaster abuse | Bot burst capped, auto-pause fires at ceiling, no open-ended liability | Abuse test in T-044 plus T-021 kill switch | Steve |
| Security | Zero critical or high findings, authz matrix 100 percent | pnpm sec:gate | Steve |
| Frontend quality | LCP under 2.5 s at p75, PWA installable, offline ticket renders | Lighthouse CI plus T-072 | Dev |

### 5.3 Who runs each verification

The agent produces every piece of evidence as a script output attached to the PR; the dev reproduces it once per week on a clean checkout to confirm the evidence is real and not fixture-shaped. Steve personally runs the four gates that carry money or legal risk: fee reconciliation, refund and escrow release, blocklist propagation timing, and the go/no-go script. The auditor runs the contract gate from the frozen pack in T-017 and reports independently. No gate is self-certified by the agent alone.

## 6. Owner-Supply Checklist

Ordered by the week the build blocks on it. Anything in weeks 0 to 2 that slips moves the beta date one-for-one, because account provisioning lead times sit on the critical path.

| Order | Artifact Steve must provide | Exact form | Unblocks |
| --- | --- | --- | --- |
| 1 | GitHub org, private repo, branch protection, agent seat | Org name and admin access, protection rules accepted | T-001 |
| 2 | Domain plus Cloudflare account | Registered domain (suggest a .es or .com flagship), nameservers moved to Cloudflare, DNS edit access | T-002, abuse mailbox, cookies, canonical URLs |
| 3 | Vercel team | Pro team, domain attached, env scopes for preview, staging, production | Preview deploys |
| 4 | Supabase organization and two projects | Org plus one staging and one production project, connection strings in Vercel | T-004 |
| 5 | Base Sepolia RPC and faucet funds | Alchemy or QuickNode app key; 0.2 ETH on the deployer and 100 test USDC | T-015 |
| 6 | Vonage account plus Spanish alphanumeric sender ID registration | Account with Verify and Messages enabled, sender ID application submitted (allow up to 4 weeks), billing in EUR | T-023, T-040 |
| 7 | Coinbase CDP project | Project id and secret with Smart Wallet and onramp scopes enabled | T-020, T-046 |
| 8 | Pimlico account and sponsor policy approval | API key plus a signed note of the 250 USD/month beta ceiling and per-wallet caps | T-021 |
| 9 | Google Cloud OAuth client | OAuth consent screen, client id and secret, authorized redirect URIs for the three domains | T-019 |
| 10 | Apple Developer account | Paid account, Sign in with Apple service id and key, Pass Type ID certificate for .pkpass | T-019, T-050 |
| 11 | Twilio fallback account | Account SID, auth token, one Spanish long code or sender | T-023 |
| 12 | OpenAI organization and moderation quota | API key with moderation and chat scopes, spend limit set | T-058 |
| 13 | CSAM hash vendor contract | Thorn Safer or PhotoDNA agreement signed, API credentials and hash-match SLA | T-058 (hard block), audit readiness |
| 14 | Resend or SES sending domain | Domain verified with DKIM and SPF, abuse@ and no-reply@ mailboxes live | T-018, T-061 |
| 15 | Cloudflare R2 bucket and tokens | Bucket, access key, public CDN domain | T-031 |
| 16 | Push credentials | VAPID keypair generated by the build; optional FCM project if Chrome push quotas bind | T-067 |
| 17 | Founding entity decision and documents | Confirmed respondent (Mariani Studios LLC or an EU/ES entity), EIN, bank account, registered address, EU representative if LLC | Terms, Stripe, onramp, DSA notice, fiat payouts |
| 18 | Counsel engagement | Terms of service, privacy policy, cookie policy, DSA notice-and-action procedure, GDPR data processing terms, processor list, Article 11 contact wording | T-070, launch |
| 19 | Accountant and VAT position | VAT registration status, treatment of 5 percent ad fee and 1 percent ticket fee, USDC accounting policy, invoicing template | T-046 production, pricing page |
| 20 | Audit firm engagement | Signed SOW, scope of the five contracts, slot booked for weeks 8 to 10, point of contact | T-017, mainnet |
| 21 | Multisig setup | Three hardware wallets, 2-of-3 configured, signer identities recorded, recovery procedure written | T-015, T-011 |
| 22 | Stripe account and onramp provider decision | Stripe account approved with card payments, onramp provider chosen (Coinbase Pay or equivalent), fee disclosure text | T-046 |
| 23 | Map tile provider decision | OSM tile usage accepted for beta or a paid tile key issued | T-036 |
| 24 | Incident and status tooling | PagerDuty or Opsgenie account, status page subdomain, on-call number | T-074, T-075 |
| 25 | ES and DE native reviewers | Two named reviewers with a 48-hour turnaround commitment | T-069 |
| 26 | Beta organizer roster | 20 named organizers across the three cities with contact details and consent to be onboarded | T-079 |

## 7. Critical Path and Timeline

### 7.1 The 90 days, week by week

| Week | Must be true at the end of the week | Gate or decision |
| --- | --- | --- |
| W0 | Accounts 1 to 5 live; repo, toolchain, app shell and CI green; contract workspace compiling; audit firm shortlisted | Kickoff sign-off |
| W1 | T-001 to T-010 merged; EventRegistry and EscrowVault on Sepolia; SMS sender application filed; auth spike proving a passkey wallet can sign a sponsored transaction | Go/no-go on the wallet path |
| W2 | Contracts complete with invariants and slither clean; auth and paymaster working end to end; audit pack frozen and sent | Contract freeze for audit |
| W3 | Indexer live with syncedThroughBlock; identity and event schema in production shape; event create API publishing to Sepolia | Internal demo 1 |
| W4 | Discovery API and map live; search p99 gate passing at 10k seeded events; RSVP core merged | Gate 1: discovery performance |
| W5 | Guest SMS path live (sender ID must be approved); ticketing purchase and mint; SMS cost per OTP measured against the 175 to 245 USD/month envelope | Gate 2: guest funnel |
| W6 | Check-in scanner with offline queue; refunds and escrow release; moderation classifier pipeline in shadow mode | Internal demo 2: full RSVP to scan |
| W7 | Ads clearing, escrow funding and creative review live behind ads_v1; fee split reconciling on Sepolia | Internal demo 3: money loop |
| W8 | Ads Manager and reports; moderation console, blocklist and DSA intake; audit fieldwork complete | Gate 3: money and safety; audit exit meeting |
| W9 | Notifications, follow alerts, i18n in three locales, SEO pages; audit findings received and triaged | Audit findings triage |
| W10 | Observability dashboard and alerts, load gate green, reconciliation dashboard at zero; remediation of audit highs complete | Gate 4: performance and reconciliation |
| W11 | Legal pages live, PWA installable, audit report published, mainnet deploy executed and verified | Mainnet gate: audit published, zero mismatch, all p99 gates |
| W12 | Closed beta in three cities with 20 organizers, beta_city flag on, daily triage; no P0 defects open for 72 hours | Beta go/no-go |
| W13 | Beta readout against §10 metrics; open-launch decision; cut line applied if schedule slipped | Open-launch go/no-go |

### 7.2 Where audit and SMS sit on the path

The audit is the single longest external dependency. Scope freezes at the end of W2, fieldwork runs W7 to W9, findings land in W9, remediation consumes W10, and the published report gates the W11 mainnet deploy. If the auditor's start slips by one week, the mainnet date slips by one week; there is no compression available because remediation cannot start before findings exist. The mitigation is to freeze scope early (T-017 in W2, not W6) and to keep the contracts small enough that scope does not change after freeze.

SMS sender registration is the second external lead time. Spanish alphanumeric sender IDs can take up to four weeks, and the guest RSVP path (REQ-040) is the conversion lever the whole funnel depends on. The application is filed in W0, approval is expected by W4, and the guest path is scheduled in W5 with Twilio's Spanish long code as the fallback if approval is late. No code work is blocked by waiting, but the beta cannot open without a working sender, so this is the one account whose slip directly moves the beta date.

### 7.3 Beta go/no-go gate

Beta opens only when all twelve conditions hold: audit report published with no open high findings; fee-split reconciliation zero on staging for seven consecutive days; discovery, RSVP and ad-clear p99 gates green on the load test; classifier label set at or above precision 0.95 and recall 0.90 with the human queue median under 4 h; blocklist drill hides content in under 15 minutes; refund and cancel paths exercised on Sepolia with real money movement; SMS OTP delivery above 95 percent with fallback proven; 300 native and 500 aggregated listings seeded with attribution; all three locales live with legal pages approved by counsel; PWA installable with offline ticket proven on one iOS and one Android device; paymaster caps and kill switches armed and drilled; on-call rota and runbooks in place. Any failed condition blocks the beta and is not waived by schedule pressure.

## 8. Risk Register for the Build

| Risk | Trigger | Mitigation | Owner |
| --- | --- | --- | --- |
| Audit delay or scope creep | Auditor start slips, or contract changes after freeze | Freeze at W2, keep contracts minimal, pre-book the slot, no feature work in contracts after T-017 | Steve |
| SMS sender registration rejected or slow | No approval by W4 | Twilio Spanish long code fallback, email verification path shipped in parallel, apply in W0 | Steve |
| CSAM vendor procurement stalls | No contract by W3 | Ship the vendor interface with a stub that hard-blocks on any match and fails closed, then swap credentials; never ship to beta without the live vendor | Steve |
| Agent produces large unfocused PRs | PR above 600 lines or touches undeclared files | Hard size cap in CI, task template with declared surface, split before start | Dev |
| Paymaster abuse drains the float | Spend above 70 percent of the 250 USD ceiling | Per-wallet and per-IP caps, reputation gate, auto-pause, daily spend review | Dev |
| Classifier false negatives at beta | Labelled set recall below 0.90 | Fail-closed publishing, human queue, shadow mode from W6, tune before beta | Steve |
| Onramp settlement does not deliver USDC in time | Ticket minted before funds settle | Mint only on settlement webhook, escrow balance check before mint, queue with explicit pending state | Dev |
| Indexer drift or missed events | Reconciliation mismatch above zero | Idempotent projections, replay from a cursor, rebuildable read model, daily diff | Dev |
| Fee attribution ambiguity for non-event ad slots | Clearing fills a category or city slot with no event id | Default to the surfaced event, else city pool; requires the §10 decision before T-054 | Steve |
| iOS PWA push and camera limits degrade the beta | Installed-user scan or push below target | jsQR fallback, SMS and email fallback, native-app trigger criteria from §7.2 measured in beta | Steve |
| Single dev bus factor | Dev unavailable more than three days | Runbooks per subsystem, agent tasks self-contained, Steve holds all accounts and multisig shares | Steve |
| Alembic-style migration drift on shared preview DBs | Schema snapshot mismatch in CI | One Supabase project per environment, db:check blocking, no manual SQL in staging | Dev |
| Legal text late relative to launch | Counsel delivery after W10 | Draft from PRD §4 and §7 in W8, counsel reviews in W9, launch blocked without signed text | Steve |

## 9. Cut Line

If the schedule slips, cut in this order. Each cut is a flag left off or a scope reduction, never a P0 removal, and each is recorded as an ADR note in the PR that applies it.

1. Solo-join auto-match (REQ-043, P1). Drops entirely; the event page keeps a plain "coming alone" note.
2. Group and event chat (REQ-041, P1). Drops; organizers keep broadcasts.
3. Dues, waivers and rosters (REQ-042, P1). Drops; paid tickets remain the only money path for organizers.
4. Aggregation ingestion breadth (REQ-027 beyond one source, REQ-030, REQ-031). Keeps a manual seed of 500 curated listings with attribution; drops automated refresh.
5. Creation templates from five to two (REQ-039). Keeps one-off and recurring; the other three become post-beta.
6. Ticket tiers to a single tier (REQ-037). Keeps one price per event; early-bird and waitlist auto-promotion go post-beta.
7. Follow alerts (REQ-044, P1). Drops; reminders and broadcasts stay.
8. German locale (REQ-072, P1). Ships ES and EN only; the string extraction and fallback stay in place so DE is a catalog drop later. This is a stated P1 breach and needs Steve's signature.
9. Organizer CRM fields beyond broadcast and CSV export (REQ-045 partial). Keeps the send and the export; drops contact history.
10. Ads reporting depth to impressions, clicks, spend and remaining escrow (REQ-020 partial). Drops the attribution breakdown chart, keeps the number.

Never cut: email and social login with invisible wallets, geo discovery, RSVP, guest SMS path, paid ticketing with QR check-in, the full ads loop with escrow and 5 percent split, moderation with blocklist and DSA intake, legal pages, fee reconciliation, and the audit. These are the P0 set and the reason the product exists.

## 10. Gaps Found

These are contradictions or missing inputs that block a task as written. Each needs a decision before the named task starts.

| # | Quoted fragment | Why it blocks | Proposed resolution |
| --- | --- | --- | --- |
| 1 | "Fee-split correctness: 100% of ad fills ... verified by on-chain reconciliation" against "rollback trigger mismatch >0.1%" | Two tolerances for the same metric; T-027 and T-080 cannot encode both | Gate at exactly 0 percent for launch; 0.1 percent exists only as a post-launch rollback trigger, not an acceptable steady state |
| 2 | "classifier precision/recall at target" | No target is stated anywhere in the PRD, so T-058 has no pass condition and T-080 cannot gate it | Use the targets in 04 §10.3 verbatim rather than a new pair of numbers: precision at the remove band at or above 0.95, recall at the hold band at or above 0.97 and at the auto-reject band at or above 0.85, per-category floors including sexual_minors and terrorism recall at or above 0.95 (sexual_minors at hold at or above 0.99), measured on the 300-item eval-1.0 set, with Q1 median decision at or below 3.5 h |
| 3 | "remainder per payout rules (assumption: remainder to event creator/host revenue share — see OQ-3)" | Clearing can fill a category or city slot with no event attached, so there is no creator to pay 95 percent to | Pay the surfaced event's creator where an event exists; otherwise route to a city pool held by the treasury, recorded per fill |
| 4 | "FeeSplit.split(... uint16 adFeeBps ...)" against "fee % is adjustable per category/geo/tags by authorized parameter" | A per-call bps argument lets the caller pick the fee, which contradicts the parameterized config and the timelock | Keep bps in the signature for auditability but revert when it differs from stored scope config; only the timelock writes config |
| 5 | "Creator payout stays on-chain for MVP; fiat/card intake settles via a founding-entity bank account (manual, no automated offramp)" against the proposed default where "a third-party onramp provider converts the payment and lands native USDC into the on-chain ticket escrow" | Two incompatible money-in paths, and T-046 cannot implement both | Onramp pays USDC into the buyer smart wallet, then a sponsored deposit call moves it into EscrowVault — an onramp cannot safely deliver to a contract address (03 §14.11); manual bank intake only for invoiced amounts above 500 EUR, recorded as a manual ledger entry |
| 6 | "the named respondent is the founding entity [PLACEHOLDER — Steve to confirm: Option A Mariani Studios LLC vs Option B EU/ES entity]" | Blocks Terms, the DSA notice page, Stripe KYC and the onramp application | Start with Mariani Studios LLC plus a named EU representative; revisit only if counsel requires an ES entity for VAT |
| 7 | "abuse@[FLAGSHIP-DOMAIN — PLACEHOLDER, e.g. abuse@[domain].com — Steve to confirm]" | No domain means no mailbox, no canonical URLs and no OAuth redirect URIs | Pick the flagship domain in W0 as owner-supply item 2 and propagate it through config, not hardcoded strings |
| 8 | "POST /v1/auth/session — Request: { identifier: string, code: string }" | There is no endpoint for issuing a magic link or handling an OAuth callback, yet REQ-001 requires email and social login | Add POST /v1/auth/start, GET /v1/auth/callback and GET /v1/me as additive paths in the OpenAPI spec |
| 9 | "Errors: invalid_code, rate_limited, wallet_failed" against "429 code RATE_LIMITED + retry_after" | Casing is inconsistent between error tables, and clients generate typed errors from these strings | Lowercase all error codes; RATE_LIMITED becomes rate_limited with retry_after as a sibling field |
| 10 | "Every confirmed RSVP (free or paid) mints a ticket record with a unique signed QR payload" against "scores are batched on-chain ... never 1-tx-per-RSVP" | Minting an ERC-721 per free RSVP breaks the batching cost model in Appendix D | Free RSVPs get off-chain signed ticket records; only paid tickets mint ERC-721 |
| 11 | "check-in valid within organizer-defined window (assumption: e.g. start−30 min to end+60 min)" | The word assumption means T-043 has no fixed rule and no test boundary | Default 30 minutes before start to 60 minutes after end, per-event override by the organizer, immutability not required |
| 12 | "public pins fuzzy about 100m until RSVP" | 6-decimal storage is roughly 0.1 m, and no rounding rule is specified, so T-035 cannot assert a value | Round public API output to three decimals (about 100 m) in the query layer and test the rounding explicitly |
| 13 | "MVP sized to 10k events / 100k RSVPs" against "three-city beta ... ~1k events" in the cost basis | Load target and seed target differ by an order of magnitude, so the gate test and the beta cliff disagree | Seed 10k synthetic events for the load gate, and 800 curated real listings for the beta |
| 14 | "Advertiser ... Pre-approved via allowlist (assumption)" against "self-serve Ads Manager ... from beta" | Self-serve and allowlist are in tension and T-052 and T-057 assume different onboarding | Allowlist is a one-time business verification gate (KYB plus domain); after approval everything is self-serve |
| 15 | "(proposed) Canonical category taxonomy ... exactly 20" and "(proposed) Tag conventions" | Both are still marked proposed, so T-006 and T-029 cannot freeze seed data or validation | Ratify the 20 categories and tag rules as canonical before T-006 lands; changes then go through the timelocked taxonomy path |

## Amendment A1 — owner decisions of 2026-12-02

The owner-supply checklist shrinks: two items already exist and one vendor is gone.

Already held: Stripe account (Mariani Studios LLC) and Wise account. Removed from supply: the onramp application and its KYC, and the Coinbase CDP and Pimlico accounts for the fiat path, which are needed only if smart-wallet self-custody ships later.

Still required: flagship domain and abuse mailbox, Supabase project, Vercel, Cloudflare, R2, Base RPC and Sepolia faucet, Vonage sender ID registration (up to 4 weeks in Spain), OpenAI moderation access, PhotoDNA agreement, and the audit budget.

Epics change. E09 loses creator ad attribution and the pool claim flow, which removes about a dozen tasks. E08 gains the cost-estimate engine and the dual-rail checkout. E03 shrinks to session auth plus optional self-custody. T-046 (onramp integration) is replaced in place by T-046R: Stripe checkout session, webhook reconciliation, and a treasury-funded escrow deposit, with the same acceptance-test shape.

The rate card is configuration: cost_rates and service_fee_rate are admin-editable rows, so the commercial number changes without a release and without touching the contracts.
