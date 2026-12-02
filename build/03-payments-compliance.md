# Build Spec 03 — Payments & EU Compliance (MeetupKiller MVP)

Status: build-ready draft v1.0 · 2 December 2026 · Owner: Steve · Companions: PRD v2.1 (§4, §5, §6, §7, D.3, D.8, App. G).

Reading key. DECIDED = build it this way. PROPOSED = default unless Steve overrides in writing. COUNSEL-REVIEW = no legal conclusion asserted; do not ship wording or tax treatment until a Spanish/EU adviser signs off. Every price in this document is a point-in-time observation and must be re-verified in the provider dashboard at purchase.

## 1. Ground truth: who holds what, and the three ledgers

The product moves money across four hops. Each hop has a different legal actor, and the spec only works if the build never confuses them.

### 1.1 The four hops

| Hop | Instrument | Legal actor | Who bears the loss |
|---|---|---|---|
| Buyer pays | Card / Apple Pay / SEPA, EUR | Onramp provider (licensed, KYC owner) | Provider, then platform via reserve |
| Fiat becomes USDC | Provider conversion + delivery to Base | Provider executes; platform never holds fiat | Buyer at quote, platform at drift |
| Escrow + fee split | USDC in EscrowVault, Split events | Platform-operated contracts, 2-of-3 oracle key | Platform (operational) |
| Creator payout | USDC on-chain; EUR by manual bank transfer | Founding entity bank account | Founding entity until transfer clears |

### 1.2 Three ledgers, one truth each

The on-chain ledger is truth for amounts received and split. The payment ledger (Postgres) is truth for orders, refunds, and who is owed what. The bank ledger is truth for fiat in and out. Reconciliation exists to prove the three agree; no report is authoritative on its own.

### 1.3 What the platform must never do

It must not hold buyer fiat at any point, must not accept card details, must not hold user private keys, and must not net creator balances against each other. The only fiat account in the flow is the operating account that pays refunds and manual creator transfers, and every entry in it must trace to an on-chain Split or a refund case number.

## 2. Fiat onramp spec

### 2.1 Evaluation

Four candidates were scored against the Spanish/EU launch: card acceptance in EUR, who owns KYC, who owns chargebacks, refund reality, and Base/USDC delivery.

| Provider | Fee signal (verify at purchase) | KYC + liability owner | EU/ES card coverage |
|---|---|---|---|
| Stripe crypto onramp | ~1.5% (preview pricing, confirm in Dashboard) | Stripe is merchant of record; assumes fraud and dispute liability; runs KYC | EU + US on embedded onramp; EU KYC flow documented for MiCA identifiers |
| Transak | 0.99% SEPA · ~3.5% EUR card · ~5.5% non-EUR card | Transak entity is the licensed CASP; KYC and AML owned by Transak | 30-country MiCA passport; widget + API; EUR cards |
| Coinbase Onramp / CDP | No developer fee; Coinbase charges the user a spread | Coinbase is the counterparty; KYC with Coinbase | Spain supported, but guest card checkout is US/UK/CA only; Coinbase-hosted requires a Coinbase account |
| MoonPay | ~1% bank, materially higher on card (~3.5–4.5%) | MoonPay Europe entity; KYC owned by MoonPay | 150+ countries; strong EU card UX |

Two findings decide the ranking. First, Stripe's onramp is the only option where the provider absorbs chargeback liability as merchant of record — decisive for a solo founder with no fraud desk. Second, Coinbase's guest checkout (card without an account) is being retired on 30 June 2026 and was never available in Spain; a Spanish buyer without a Coinbase account cannot pay through it.

### 2.2 Decision

DECIDED. Primary: Stripe crypto onramp (embedded, EUR, Base USDC). Fallback: Transak (same widget slot, feature-flagged by provider preference stored per country). Contingency only: Coinbase Onramp for users who already hold a Coinbase account — it is a conversion booster, never the default path.

Why Stripe primary: merchant-of-record status moves dispute and fraud liability off the entity; KYC is Stripe's problem and Stripe's regulatory perimeter; one integration serves EU and US; EUR pricing is native. Why Transak fallback: it is a MiCA-licensed CASP with EUR card rails and no dependence on Stripe approving the onramp application (Stripe's onramp is approval-gated, most applications reviewed within 48 hours but not guaranteed). Why not Coinbase primary: account wall in Spain kills the "no account prerequisite" promise, and the user pays the spread out of a price we must display all-in.

Risk accepted: Stripe's onramp remains in public preview. Mitigation is the Transak fallback behind a provider flag plus a manual "pay by SEPA transfer" escape hatch for high-value tickets, which is slower but always available.

### 2.3 Checkout flow, state by state

The buyer sees four screens maximum. The euro amount is fixed and all-inclusive at screen one; nothing is added later.

| Step | Buyer sees | System state |
|---|---|---|
| 1 | Ticket tier, all-in EUR price, event date, "no right of withdrawal" notice | ORDER drafted |
| 2 | Email or login, name, country | order.identity_verified |
| 3 | Provider sheet: card form, Apple Pay, SEPA | ONRAMP session created |
| 4 | Provider KYC prompt if amount or risk triggers it | KYC_PENDING |
| 5 | "Paying…" then ticket with QR | FUNDS_RECEIVED → ESCROWED → MINTED |

State machine, canonical names for code and dashboards:

draft → quoted → session_created → kyc_pending → payment_processing → funds_received → escrowed → ticket_minted → confirmed, with terminal failure states quote_expired, kyc_failed, payment_declined, delivery_failed, underfunded, abandoned, and the compensating state refund_pending.

Rules the build must enforce. The quote TTL is 90 seconds and the UI counts it down. The onramp session is single-use and expires in 5 minutes at Coinbase and per session TTL at Stripe; never reuse a session id. The ticket is minted only after the USDC transfer is observed with at least 2 Base confirmations, never on the provider's "payment succeeded" webhook alone. If the webhook says paid but no transfer lands within 15 minutes, move the order to delivery_failed and open a support case — do not mint.

### 2.4 Failure cases and required behaviour

| Case | Detection | Buyer experience | Money movement |
|---|---|---|---|
| Quote expired | TTL check at pay | "Price refreshed" with new quote | None |
| KYC abandoned or failed | Provider status webhook | Reason-agnostic retry; support link | None; auth released |
| Card declined | Provider status | Retry with another method | None |
| Provider paid, USDC short | funds_received below expected by >50 bps | Ticket still minted; no buyer action | Platform tops up from FX buffer |
| Provider paid, USDC short > cap (e.g. >2%) | Drift guard | Ticket minted, order flagged | Manual review next business day |
| No delivery within 15 min | Watchdog | "Payment confirming" banner, then support | Refund case opened proactively |
| Duplicate webhook | Idempotency on provider event id | None | None |
| Buyer closes tab after auth | Session poll | Resume link by email/SMS | Payment completes normally |
| Event sells out mid-payment | Inventory lock at session creation (10 min hold) | Held seat or auto-refund | Full refund, fee absorbed |

### 2.5 Backend API calls the platform makes

Platform-side endpoints (ours), all under /v1, idempotent by Idempotency-Key:

POST /v1/checkout/quote — body: eventId, tierId, locale, country. Returns quoteId, priceEurCents, igicBps, usdcExpected, eurUsdRate, expiresAt.

POST /v1/checkout/session — body: quoteId, buyer identity, provider hint. Returns sessionId, providerSessionToken, redirectMode.

GET /v1/checkout/{sessionId} — poll fallback when webhooks are late; returns state plus last known provider status.

POST /v1/orders/{orderId}/cancel — releases inventory hold, closes provider session.

POST /v1/webhooks/onramp/stripe and POST /v1/webhooks/onramp/transak — inbound, signature-verified.

Admin/ops: GET /v1/admin/recon/day?date=, POST /v1/admin/refunds/{caseId}/approve, GET /v1/admin/payouts/queue.

Calls to the provider (Stripe shown; Transak mirrors shape):

Create session — POST /v1/crypto/onramp_sessions with destination currency usdc, destination network base, wallet address = buyer smart wallet, lock_wallet_address true, customer ip and country, and a client reference equal to our orderId. The client reference is how every later webhook maps back to an order; if the provider cannot carry a reference, embed our orderId in metadata and treat it as mandatory.

Retrieve session — GET /v1/crypto/onramp_sessions/{id} for polling.

Refunds to card — the onramp does not refund a completed crypto purchase. Fiat refunds run through the platform's own card-refund rail (Stripe Payments refund against a payment the platform made to itself is not possible; see 4.3), so the real integration is a payouts/transfer call: POST /v1/transfers or POST /v1/payouts with destination an IBAN or a card-refund token issued by the PSP.

### 2.6 Webhooks the platform consumes

Stripe: crypto.onramp_session.updated (status transitions), plus payment_intent.succeeded and charge.dispute.created when the onramp payment object is exposed. Transak: ORDER_CREATED, ORDER_PAYMENT_VERIFIED, ORDER_COMPLETED, ORDER_FAILED, ORDER_CANCELLED.

Rules. Verify the signature before parsing; store the raw body and the provider event id; process idempotently; never trust an amount from the webhook body as the credited amount — the credit comes from the on-chain transfer, the webhook only tells us to go look. Replay window 24 hours. Any webhook we cannot map to an order goes to an orphan queue with a daily report — orphan webhooks are the single most common cause of silent money loss in this design.

### 2.7 Data stored per payment attempt

order_id, provider, provider_session_id, provider_event_ids[], buyer_id, buyer_country, buyer_ip_hash, kyc_status, payment_method_type, card_brand_last4 (from provider only, never PAN), eur_amount_cents, igic_bps, igic_amount_cents, net_eur_cents, provider_fee_cents, provider_fee_bearer, quote snapshot, expected_usdc, delivered_usdc, delivered_tx_hash, chain_confirmations, drift_bps, escrow_address, escrow_deposit_tx, ticket_id, status, failure_code, created_at, settled_at, refund_case_id, chargeback_case_id.

## 3. Pricing and FX rule

### 3.1 The rule that constrains everything

The buyer is charged one all-in euro amount, displayed before payment, including tax and every fee. EU consumer law does not allow adding a card or FX fee at checkout on top of an advertised price: the Consumer Rights Directive requires the total price including taxes and all charges, and PSD2 bars surcharging consumer card payments beyond the cost actually borne by the merchant. This overrides the PRD sentence that the buyer bears card and onramp fees. The onramp fee and the FX spread are absorbed into the displayed price and become a cost of sale.

### 3.2 How a EUR price becomes a USDC amount

The organizer prices the tier in EUR cents. That number is the contract. The USDC amount is an internal settlement quantity, never shown to the buyer except inside the wallet detail if the user opens it.

Who quotes. The backend quotes from a server-side rate source with two independent feeds: primary a Chainlink EUR/USD feed on Base (on-chain, auditable, same block as settlement), secondary a Coinbase or ECB reference fetched server-side. The two must agree within 30 bps or the quote endpoint returns quote_unavailable rather than invent a rate. The quote is stored, never recomputed later.

Refresh interval. The EUR/USD rate is refreshed every 60 seconds and cached; each quote carries a 90-second validity window starting at issue. After expiry the buyer must re-quote and re-confirm, but the displayed EUR price never changes — only the USDC expectation and, if the drift is large, the platform's cost.

Allowed drift. 50 bps between quoted and delivered USDC. Inside 50 bps the platform absorbs the difference silently. Between 50 and 200 bps the order completes and is flagged fx_drift_minor for the daily report. Above 200 bps the order is flagged fx_drift_major; the ticket still mints (the buyer has paid and must not be punished for our rail), and the shortfall is booked to fx_buffer.

If the quote moves before the buyer pays: nothing changes for the buyer. The euro amount is locked at quote; the USDC expectation moves with the rate at the moment of session creation, and that versioned quote is what the escrow credits against.

Rounding. EUR amounts are integer cents. USDC amounts are integer base units (6 decimals). Convert EUR cents to USDC units as cents × 1e4 ÷ rate, integer-divided (floor). Never round up: over-crediting escrow is an accounting error that compounds. Display EUR to 2 decimals; display USDC only in the ops console at 2 decimals.

### 3.3 Fields stored on the ticket order

| Field | Type | Why it exists |
|---|---|---|
| price_eur_cents | integer | the contract with the buyer |
| igic_bps, igic_cents, net_cents | integer | tax split, needed for invoice and refund |
| quote_id, quote_ts, quote_ttl_s | string/int | dispute evidence |
| eur_usd_rate, rate_source, rate_block | decimal/bigint | proves the conversion |
| expected_usdc, delivered_usdc | bigint | drift measurement |
| delivered_tx, escrow_tx, escrow_addr | hex | on-chain audit trail |
| fee_bps_ticket | integer | 100 default, snapshotted at purchase |
| refund_policy_id, policy_version | string | REQ-070 immutability proof |
| withdrawal_ack | bool + text version | CRD disclosure evidence |

### 3.4 Ad budgets

Advertisers think in EUR or USD; escrow is USDC. The advertiser enters a budget in EUR (display) and the platform converts once, at funding, and never re-quotes an existing escrow. Funding creates quote → deposit → escrow credit at the funding rate; the campaign's USDC budget is then fixed, and the advertiser's remaining budget in EUR display is derived by dividing by the stored funding rate, not by the current rate. That keeps what the advertiser sees monotonic as they spend.

Fixed price per billable impression is stored in USDC base units. The report shows spend in USDC and a EUR equivalent at the funding rate, labelled as such. Do not show a live-rate EUR equivalent: it will move while the advertiser watches and generate support tickets.

If the PRD's bid language survives into build, the max bid is expressed in the same USDC unit and acts only as a ceiling; in MVP the price is fixed, so bids that exceed the fixed price pay the fixed price, and bids below it do not win. This resolves the maxBid versus fixed-price tension in one rule rather than two pricing engines.

## 4. Refund execution

### 4.1 Case matrix

| Case | Trigger | On-chain movement | Fiat path |
|---|---|---|---|
| Organizer cancels (REQ-069) | Organizer cancelEvent, or event end with zero check-ins and no attestation within 48 h | Escrow returns 100% of each deposit to a refund address; fee tranche never sweeps | Platform pays EUR to buyer card/IBAN within 7 calendar days |
| Zero check-in auto-cancel | Scheduled job at end + 48 h | Same as above, permissionless after on-chain cancel flag | Same |
| Attendee cancels ≥48 h (REQ-070) | Buyer action | Full deposit refund, oracle-signed authorisation | Platform pays EUR |
| Attendee cancels 24–48 h | Buyer action | 50% refund, remainder releases to organizer at completion | Platform pays 50% EUR |
| Attendee cancels <24 h | Buyer action | None | None |
| No-show (REQ-071) | Event completes, no scan | Nothing moves; deposit releases to organizer net of fee | None |
| Card chargeback | Scheme dispute | Escrow already released; platform claws back from creator payable | Provider debits platform |
| Duplicate payment | Recon detects two deposits for one order | Excess refunded on-chain | Platform pays EUR for the excess |

### 4.2 Who signs, when

Ticket refunds are pull-based but not permissionless on their own: the ticket holder's refund must be authorised by the event status on-chain (cancelled events = open refunds) or by a backend oracle signature attesting "cancelled inside window W" with an expiry equal to the event start. The oracle key is the same 2-of-3 multisig used for release, rotated on the D.6 schedule. No single hot key may authorise both a release and a refund for the same ticket; the contract must reject that combination.

The escrow records a per-ticket deposit at mint time (deposit(eventId, ticketId, amount)). A refund reads that record, never a caller-supplied amount. This is the single most important guard against the classic escrow bug where a caller names their own refund value.

Fee reversal. The PRD requires the protocol fee to be included in a cancellation refund, which means the 1% cannot be irreversibly swept at purchase. Build the fee as an earmarked tranche inside escrow (escrow_fee_pending) that sweeps to treasury only on clean completion. Economically identical to splitting at purchase; mechanically it makes REQ-069 true. This is a contract amendment to D.3 and needs Steve's sign-off (see 13).

### 4.3 When the onramp cannot refund

It never can. A crypto purchase that has been delivered cannot be reversed to the card by the provider. Therefore every refund in this product is a fresh euro payment from the platform's operating account, funded by recovering the USDC from escrow and selling it back to fiat at the entity treasury level. Concretely:

Step 1, recover: on-chain refund moves USDC from escrow to the platform treasury wallet. Step 2, sell: treasury converts USDC to EUR through the entity's own exchange/bank relationship in batches, not per refund (per-refund conversion bleeds fees and looks like money transmission). Step 3, pay: refund is executed as a card refund where the PSP supports refunding a prior charge, otherwise as a SEPA credit transfer to the buyer's named account. Step 4, evidence: proof of payment stored against the refund case.

If a buyer has no reachable card and no IBAN, fall back to platform credit redeemable against a future ticket — but only with the buyer's written acceptance, because a refund the buyer cannot spend is not a refund.

Timelines. Organizer cancel: refund initiated within 7 calendar days of cancellation, card credit visible within 5–10 business days after initiation (scheme timing, not ours). Attendee cancel: within 5 business days. Disputed refunds: within 10 business days. Publish these windows in the checkout policy and in the confirmation email.

### 4.4 Ledger entries

Double-entry, one chart for tickets and ads.

| Event | Debit | Credit |
|---|---|---|
| Card charge captured by provider | onramp_clearing | buyer_payable |
| USDC delivered to escrow | escrow_usdc | onramp_clearing |
| Ticket minted | buyer_payable | ticket_revenue_deferred |
| Event completes, fee split | ticket_revenue_deferred | creator_payable_usdc + fee_pending |
| Fee sweeps to treasury | fee_pending | treasury_usdc |
| Refund authorised | ticket_revenue_deferred | refund_payable |
| USDC recovered from escrow | escrow_usdc | refund_payable (asset side) |
| EUR paid to buyer | refund_payable | operating_bank |

The constraint that keeps this honest: refund_payable must never go negative, and operating_bank movements must be traceable to a refund case or a payout batch, never to an ad-hoc transfer.

### 4.5 Reconciliation report fields (refund section)

report_date, case_id, order_id, event_id, ticket_id, case_type, trigger_source, authorised_by, authorised_at, usdc_recovered, recovery_tx, eur_refunded, eur_fx_rate_used, payment_rail, payment_reference, buyer_reference_hash, initiated_at, confirmed_at, sla_days_target, sla_breached, notes.

## 5. Payout ledger and reconciliation

### 5.1 Payout ledger record

One row per creator per event per batch, immutable after posting: payout_id, creator_user_id, creator_legal_name, creator_tax_id, creator_iban_masked, event_id, event_end_at, completion_evidence (attestation id or check-in count), gross_usdc, fee_bps, fee_usdc, net_usdc, onchain_release_tx, release_block, release_ts, eur_rate_used, eur_gross, eur_net, bank_fee_eur, net_eur_paid, payment_reference, batch_id, approval_1, approval_2, paid_at, proof_of_payment_uri, status (accrued, approved, sent, confirmed, failed, reversed).

### 5.2 Daily reconciliation against FeeSplit

Run at 06:00 local, over the previous UTC day, in four passes.

Pass 1, chain to ledger: for every Split event in the block range, match fillId or ticketId to an internal settlement row. Unmatched chain events are the highest-severity finding — money moved that we cannot explain.

Pass 2, amount and parameter: recompute amount × fee_bps ÷ 10000 from the snapshotted fee_config and compare to the emitted fee. Any parameter mismatch means the on-chain fee config drifted from the admin config.

Pass 3, treasury sweep: sum of treasury transfers must equal sum of fees in the period plus or minus the in-flight balance.

Pass 4, fiat: bank statement lines must match refund cases and payout batches to the cent; unmatched bank lines over 24 hours escalate.

### 5.3 Tolerance and escalation

Tolerance is zero on USDC amounts and on fee bps; 0.01 EUR on fiat lines caused by bank rounding. There is no "materiality" allowance in the daily check, because the PRD's own launch gate is 100% fee-split correctness and its rollback trigger is a 0.1% mismatch.

Escalation ladder: any mismatch pages Steve the same morning with the transaction hash and the internal row; T+1 root cause note; if unresolved at T+3, payouts for the affected event freeze and the incident is logged in the reconciliation report; if the aggregate mismatch exceeds 0.1% in a month, the ads flag pauses per the Phase 3 rollback rule.

### 5.4 The 7-business-day manual transfer runbook

Day 0. On-chain release confirmed; payout row created with status accrued; creator notified with the USDC amount and the EUR amount to expect.

Day 0 (same day). Automated checks: creator KYB status valid, IBAN name matches the legal name within fuzzy tolerance, sanctions screening clean, tax id on file, no open refund or chargeback against this creator.

Day 1. Batch assembled for the week (Tuesday and Thursday runs recommended, so nothing sits near the 7-day edge). Maker prepares the payment file; checker (accountant or second signatory) approves. A solo founder cannot be both maker and checker, so the compensating control is an external accountant as checker — this is a hard requirement, not a nice-to-have.

Day 2. SEPA credit transfer sent with reference MK-E{eventId}-B{batchId}. Same-day value where the bank supports it.

Day 3. Proof of payment captured; status sent; creator emailed a remittance advice listing event, gross, fee, net.

Day 4–5. Confirmation of receipt chased; if unconfirmed by day 5, status confirmed_unverified and the creator is asked to confirm in-app.

Day 7. Hard stop. Any payout not confirmed by day 7 is a SLA breach: logged, escalated, and disclosed in the monthly reconciliation report. The remedy is not silence — it is a named owner and a dated new commitment.

Bank fees on the transfer are deducted from the EUR amount and shown as a separate line; never netted invisibly into the fee.

## 6. Chargebacks and fraud

### 6.1 Liability

Liability sits with whoever was merchant of record on the card leg. With Stripe's onramp that is Stripe, which is the main commercial reason it is the primary. With Transak, disputes flow back to the platform under its terms; assume platform liability there. Either way, the platform must model the case where a dispute lands after escrow has released to the creator.

### 6.2 What a chargeback does to escrow and payout

The dispute arrives days or weeks after the event. Escrow is empty and the creator has been paid. Therefore: the platform debits the loss against the creator's future payouts (a negative balance carried forward), capped per event at the creator's accrued unpaid balance; beyond that, the platform absorbs it and records it in chargeback_loss. Never attempt to pull USDC back from a creator wallet — that requires a key we must not hold.

Evidence pack, assembled automatically per dispute: order record, quote snapshot, KYC status at purchase, ticket mint event, QR scan record with timestamp and venue, check-in operator id, terms version accepted, withdrawal-acknowledgement version and timestamp, IP and device hash, email/SMS delivery receipts, refund policy shown pre-purchase, and the checkout screenshot hash. For "item not received" style disputes the scan record is the decisive artefact; for "unauthorised" disputes the KYC and device evidence is.

Response deadline discipline: the platform aims to submit within 5 days of notice, never the last day. A missed deadline is an automatic loss.

### 6.3 Reserve and hold policy for MVP

PROPOSED. Hold 10% of each creator's ticket proceeds for 30 days after event completion, released on the next payout batch if no dispute or refund case is open. Cap total reserve exposure at a level Steve can fund from the operating account (e.g. 2,000 EUR at beta). Advertiser funds are never held back — they are prepaid into escrow, so the platform's exposure there is only the 5% fee, not the principal.

Fraud signals to watch in MVP, in priority order: multiple cards to one smart wallet, one card across many wallets, KYC name mismatch at delivery, purchase velocity above 5 tickets per hour per buyer, refund requests clustered on one event, and any event whose organizer is also the top buyer.

## 7. EU consumer law: right of withdrawal

COUNSEL-REVIEW. Nothing below is a legal opinion; it is the build requirement that follows from the cited texts.

### 7.1 The rule

Directive 2011/83/EU, Article 16(l), excludes the right of withdrawal for services related to leisure activities where the contract provides for a specific date or period of performance. Spain transposed this in the consolidated consumer statute (Texto Refundido de la Ley General para la Defensa de los Consumidores y Usuarios, approved by Real Decreto Legislativo 1/2007, as amended by Ley 3/2014), Article 103(l). The Spanish consumer authority states the practical position directly: tickets for shows and events with a fixed date generally cannot be withdrawn from.

Three consequences the build must respect. First, the exclusion depends on a specific date — so a dated ticket is excluded, but an open-date voucher or a flexible ticket with no fixed performance date is not, and would carry a 14-day withdrawal right. If the product ever ships flexible tickets, the checkout must flip to a withdrawal flow. Second, the exclusion does not license misleading terms: the refund policy is contractual, must be shown before purchase, and must not be presented as if the law granted something it did not. Third, the exclusion covers the leisure service, not ancillary goods or memberships bundled with it (dues, merchandise) — bundle accordingly or disclose per component.

### 7.2 How checkout must disclose it

Before the pay button, in the buyer's locale (ES/EN/DE), three statements in plain language: (a) the event name, venue and date-time, exactly once; (b) "This ticket is for a dated event, so the statutory right of withdrawal does not apply — your cancellation options are set by the organizer and shown below"; (c) the organizer's cancellation tiers with their exact cut-off times and amounts. The buyer must actively confirm (a checkbox or equivalent explicit action, never pre-ticked). Store withdrawal_ack_text_version, the acknowledgement timestamp, and the policy version against the order.

Do not bury this in the general terms. A term that is not shown at the point of sale is at risk of being unenforceable as not incorporated — the build should treat disclosure at checkout as the operative act, with the terms page as backup.

### 7.3 How it changes REQ-070

REQ-070's default tiers (full refund to 48 h, 50% to 24 h, none after) are lawful as contract terms, because the statutory right does not apply. But three adjustments follow.

The "no refund after 24 h" tier is the one most likely to be attacked as an unfair term if applied to a buyer who cancels weeks early, so the cut-offs must be organizer-set per tier and visible on the tier, not only in a global policy. Organizers may set stricter terms, but the platform should refuse the absolute "no refunds ever, no exceptions" configuration when the organizer also cancels selectively — that asymmetry is the classic unfairness fact pattern. The checkout copy must distinguish "cancellation by you" from "cancellation by the organizer", because the organizer-cancel path (REQ-069) is a full refund regardless of tier and buyers routinely do not know this.

### 7.4 Related obligations that ride along

The marketplace must disclose, before checkout, who the seller is and that the platform is not the seller (Consumer Rights Directive Article 6a, added by Directive 2019/2161 and transposed in Spain by Real Decreto-ley 24/2021) — this is the same disclosure that makes the VAT agency model coherent. The pre-contract information set (identity, address, complaint handling, price incl. tax, payment terms) must also be available in a form the buyer can retain. Paid ad placements must be labelled as paid (Unfair Commercial Practices Directive Annex I, point 11a) — the PRD already labels banners, but the label must identify it as advertising, not merely "promoted".

## 8. VAT and IGIC

COUNSEL-REVIEW with a Canarian tax adviser. The launch cities are in Tenerife, and the Canary Islands are outside the EU VAT territory and outside the scope of Spanish IVA; IGIC applies instead. Any answer that assumes IVA is wrong for this launch.

### 8.1 Who is the merchant of record

Two coherent models; pick one and make the whole stack consistent.

| Model | Who supplies the ticket | Who invoices the buyer | Platform tax footprint |
|---|---|---|---|
| A — disclosed agent (PROPOSED) | Organizer | Organizer, with platform named as agent | No IGIC registration for ticket sales; platform invoices its 1% to the organizer |
| B — principal | Platform | Platform | IGIC registration in Canarias; platform pays IGIC on gross and remits net to organizer |

Model A is recommended for MVP: it matches "the organizer runs the event", keeps the platform out of IGIC on gross ticket sales, and matches the DSA/consumer disclosure that the organizer is the trader. Its weakness is supply quality — many small Tenerife organizers will not be IGIC-registered or will not issue invoices, and the platform will be judged for it. Model B is cleaner for the buyer, costs one registration, and turns the 1% into a margin rather than a fee; it also makes the platform the seller for consumer law, which raises the stakes on refunds and withdrawal disclosure.

Trigger to revisit: if more than ~30% of paid events come from organizers without a valid tax id, Model B becomes the less risky path.

### 8.2 Place of supply

Tickets (admission to a cultural, artistic, sporting or entertainment event): place of supply is where the event takes place, for both business and consumer customers (VAT Directive 2006/112/EC Articles 53 and 54). Tenerife events are therefore Canary-territory supplies; mainland and other EU events would be Spanish IVA or the relevant member state. IGIC general rate is 7% (verify the applicable rate and any reduced rate for the specific event type with the adviser — admissions treatment varies by category).

Ads: business-to-business advertising is supplied where the customer is established (Article 44), so a Spanish advertiser reverse-charges; the platform invoices without IGIC/IVA and states the reverse-charge basis. Business-to-consumer advertising by a non-EU supplier falls outside EU VAT under Article 45, unless the platform has an EU establishment, in which case the establishment's country governs. This is a direct argument for keeping the contracting entity as the US LLC until scale and doing the tax analysis before creating a Spanish subsidiary.

### 8.3 The 1% and the 5%

If Model A holds, the 1% is a platform commission invoiced to the organizer: B2B service, place of supply Spain/Canarias, reverse charge, no IGIC on the platform invoice, organizer self-assesses. Same for the 5% ad fee where the advertiser contracts with the platform for a service. If the platform is principal on ads (contracts with the advertiser for the advertising, pays the creator a revenue share), the taxable base is the gross ad spend, not the 5% — the 5% is margin, not a fee. These two are not interchangeable; the invoicing must match the contractual story or the VAT base is wrong.

### 8.4 Invoice data fields and what the build must store

Simplified invoice is acceptable for consumers under the Spanish invoicing regulation (RD 1619/2012) up to the statutory threshold; B2B needs a full invoice. Required per invoice: issuer legal name, tax id, address; sequential number within a series; issue date and time; description of the supply with event reference; quantity; unit price; taxable base; tax rate; tax amount; total; currency; payment method; and for B2B the customer's tax id and the reverse-charge or exemption note.

Per transaction the build must store: issuer entity id, invoice series and number, issue timestamp, buyer tax id when B2B, event id, tier, gross cents, tax bps, tax cents, net cents, currency, payment rail, order id, on-chain tx hash, invoice pdf hash, and the model (A or B) under which it was issued — because switching models must not corrupt history.

Spain's anti-fraud invoicing regime (Verifactu, RD 1007/2023) has been deferred to 6 October 2028 by Real Decreto-ley 43/2026 and is tied to B2B e-invoicing. Confirm applicability to a US entity with a Spanish registration at the time, and keep the invoice generator capable of producing a compliant record — do not hard-code an assumption that it never applies.

## 9. DSA operations checklist

Regulation (EU) 2022/2065 applies to intermediary services offered to EU recipients regardless of establishment. MeetupKiller is a hosting service and, because it also matches ads to inventory, an online platform.

Scope note that matters commercially: while the entity is a micro or small enterprise, Article 19 exempts it from the Section 3 platform obligations (internal complaint handling, out-of-court dispute settlement, advertising-transparency duties, the statements-of-reasons database feed) and Article 15(2) exempts it from the annual transparency report. Articles 11 to 17 still apply — points of contact, terms, notice-and-action, statement of reasons — and the exemption lapses 12 months after the entity stops being small. Build the full set anyway; the PRD already promises more than the floor.

| Obligation | What it requires | Where it lives in product |
|---|---|---|
| Art. 11 contact | Single electronic point of contact for recipients, published and kept current | Footer link, /legal/notice, Terms, transparency page header |
| Art. 12 contact | Point of contact for authorities and the Board, able to reply in the authority's language | abuse@ mailbox with SLA routing, named authority channel |
| Art. 13/14 terms | Restrictions, moderation policies, tools, complaint rules, plain and machine-readable | /legal/terms plus a machine-readable moderation policy endpoint |
| Art. 16 notice and action | Electronic form, easy access, precise and substantiated notices | /legal/notice form with the four required fields |
| Art. 17 statement of reasons | Clear, specific reasoning to the affected recipient, with redress path | Automated decision email plus decision record in console |
| Art. 15 report | Annual content-moderation report (exempt while small; PRD commits biannually) | Public /transparency page generated from the append-only log |

Article 16 notice fields the form must capture: a sufficiently substantiated explanation of why the content is illegal; the exact URL or content id; the notifier's name and email (except for the child-sexual-abuse offences where the DSA deliberately allows omission); and a good-faith statement that the notice is accurate and complete. The PRD's plan to accept anonymous notices is compatible with the DSA but must be flagged in the UI as limiting our ability to follow up, and the form must record which fields were absent.

Article 17 statement-of-reasons fields, all mandatory in the outbound notice: the measure taken (removal, disabling, demotion, visibility restriction, payment suspension) with territorial scope and duration; the facts and circumstances relied on, including whether it followed an Article 16 notice or an own-initiative investigation; whether automated means were used and how; the legal ground for illegality or the contractual ground for a terms breach; and clear, user-friendly redress information (internal complaint, out-of-court settlement, judicial redress). The PRD's appeal SLA of 48 hours satisfies the redress promise; the wording must name all three routes even while the platform is exempt from operating the out-of-court route itself.

Transparency report data points, generated from the same log that powers REQ-067: notices received by category, language (ES/EN/DE) and outcome; median acknowledgement and decision times against the 24-hour and 1-hour commitments; blocklist appends with measured flagship-hide latency; appeals filed, upheld and reversal rate; authority orders received and complied with; automated-means usage with a qualitative description and known error rate. Publish as machine-readable JSON plus a human page.

Ties to existing requirements. REQ-025 defines the intake and the Article 11 contact; REQ-026 defines the 1-hour hide SLA that the report measures; REQ-066 to REQ-068 define the console, actions and clocks that produce the numbers. The build implication is that the moderation console must write an append-only, tamper-evident record for every decision with reviewer id, timestamp, reason code, legal or contractual ground, and the notice id it answers — because that record is the only thing that makes the transparency report cheap to produce.

Also required and easy to forget: Article 9 orders from authorities must be actioned and logged as orders (not as notices), and Article 18 requires notifying law enforcement where the provider becomes aware of information indicating a serious criminal offence involving a threat to life or safety — the CSAM path in REQ-011 already assumes this, but the runbook should name the recipient (Spanish law enforcement via the national contact) and the record to keep.

## 10. GDPR data map

### 10.1 Roles

The founding entity is the controller for platform data. Onramp providers are independent controllers for KYC and payment data — they will not sign a processor DPA and must not be described as processors in the privacy notice. Hosting, email, media and moderation vendors are processors under Article 28.

### 10.2 Per-entity map

| Entity | Lawful basis | Purpose | Retention |
|---|---|---|---|
| Attendee / buyer | Contract (6(1)(b)); legal obligation for invoices | Ticketing, entry, refunds, tax | Order + invoice 6 years; attendance record 3 years |
| Guest RSVP (phone only) | Contract; consent for marketing | One event, SMS delivery | Phone purged 30 days after event unless converted |
| Creator / organizer | Contract; legitimate interests for fraud and payout checks | Publishing, payouts, KYB | Payout records 6 years after last payment |
| Advertiser | Contract | Campaigns, billing, reporting | 6 years for billing; aggregate reports indefinitely |
| Media-pool contributor (REQ-060) | Consent (6(1)(a)) | Pool sharing within the event | Until withdrawal; asset 90 days full quality |
| Lead-sync subject (REQ-051) | Explicit consent naming the advertiser | Delivering the lead | Consent receipt 6 years; lead payload 24 months |
| Moderator / staff | Contract; legal obligation | Trust and safety, DSA records | Decision log indefinite (DSA) |

Retention tension to resolve: the PRD's "≥7 years for event metadata" exceeds the Spanish commercial six years and the four-year tax window. Keep six years for financial records and three years for non-financial event metadata, and justify any longer hold for active disputes under Article 17(3)(e) rather than a blanket seven.

### 10.3 Consent flows

Cookies: prior informed consent for anything non-essential, with refuse as easy as accept, no pre-ticked boxes, no cookie wall (ePrivacy Directive Article 5(3) as implemented by Spanish LSSI Article 22.2; AEPD cookie guidance). Analytics must be consent-gated or genuinely aggregate and cookieless.

Marketing: prior express consent for commercial email and SMS (LSSI Article 21), with the narrow existing-customer soft opt-in available only for similar products and always with an unsubscribe in every message. Consent records store text version, timestamp, source surface, IP hash.

Media pooling: per-event opt-in at RSVP plus an in-event toggle, with a stored receipt per user per event. Withdrawal stops future sharing; already-shared copies get best-effort removal within 72 hours, disclosed honestly as best-effort. Note that consent does not cure third-party faces in the background — that is the OQ-10 rights question, not a GDPR question.

Lead sync: the platform may only transmit a lead where the subject consented to that specific advertiser being contacted. The advertiser then becomes its own controller; the notice must say so, and the consent receipt must name the advertiser. Batch CSV/webhook exports carry only consented fields, and non-consented fields must be provably absent (empty, not redacted).

### 10.4 Data subject request runbook

Intake: an in-app form plus privacy@ mailbox, identity verified by a logged-in session or by a challenge on the registered phone/email. Clock starts at verified receipt.

Access/export: within one month, extendable by two months for complexity with notice. Export as JSON plus a human-readable PDF: profile, orders, tickets, attendance, messages, consents, ad interactions as aggregate only, and a list of processors that received data.

Rectification: self-serve for display name and contact; support-mediated for anything tied to a financial record, because invoices cannot be silently rewritten — correct with a credit note instead.

Erasure: pseudonymise the user record, delete media, chat, phone numbers, addresses and marketing history. Retain what law requires (invoices, payout records) under Article 17(3)(b) and (e), and tell the subject exactly what was retained and why.

Objection and restriction: honour immediately for direct marketing; for legitimate-interests processing, assess and record the balancing test.

### 10.5 What cannot be deleted

On-chain hashes, wallet addresses, transaction records and attestations are not erasable. The defensible design is to never put personal data on-chain in the first place (PRD REQ-024 already requires hashes only), to pseudonymise the link between wallet and identity off-chain, and to disclose in the privacy notice that on-chain records are technically immutable and persist. Wallet addresses are personal data; treat them as such in the ROPA rather than pretending they are anonymous.

### 10.6 Transfers and sub-processors

| Processor | Function | Location | Transfer mechanism |
|---|---|---|---|
| Vercel / Supabase | App hosting, database | US/EU regions | DPF if certified, otherwise SCCs + TIA |
| Stripe | Onramp, fiat refunds | Ireland (EU entity), US parent | Intra-EU contract; SCCs for US support access |
| Transak | Fallback onramp | EU entity | Intra-EU |
| Coinbase (CDP, Smart Wallet) | Wallet infra, optional onramp | Ireland/US | DPF or SCCs |
| OpenAI / Thorn / PhotoDNA | Classifiers | US | DPF or SCCs; no raw PII sent |
| Twilio / Vonage, SES | OTP, email | US/EU | SCCs |
| Cloudflare / R2 | CDN, media | EU/US | DPF or SCCs |

Required DPAs: all of the above processors need an Article 28(3) DPA with sub-processor list, breach notification within 48 hours, audit rights, deletion on termination, and assistance with data subject rights. The onramp providers will refuse to sign as processors — record that refusal and describe them as independent controllers instead. Also appoint an Article 27 EU representative in Spain, since a Wyoming LLC offering services to EU users has no establishment here. Run a DPIA before launch: geolocation, reputation scoring and content moderation together are enough to justify one.

## 11. Accessibility (EAA)

### 11.1 Does it apply

Directive (EU) 2019/882 (the European Accessibility Act), transposed in Spain by Ley 11/2023, applies to e-commerce services from 28 June 2025. Selling tickets online to consumers is e-commerce. The Act exempts service providers that are microenterprises (fewer than 10 staff and turnover at or below the small-enterprise threshold), and the Spanish disability authority's own guidance confirms microenterprises are exempt.

So the honest position: the entity is probably exempt today, the exemption disappears the moment headcount or turnover crosses the line, several large customers and public-sector partners will require accessibility contractually, and the cost of retrofitting a live checkout is far higher than building it now. DECIDED: build to the standard regardless, and record the exemption analysis rather than relying on it.

### 11.2 Target standard

EN 301 549 v3.2.1, which incorporates WCAG 2.1 level AA for web content; clauses 9 (web), 10 (non-web documents, e.g. generated ticket PDFs and invoices) and 11 (software, if a native app ever ships). Treat AA as the floor and add the EN 301 549-specific extras that WCAG does not cover, notably the accessibility statement and the feedback mechanism.

### 11.3 Concrete build requirements

Keyboard: every interactive element reachable and operable by keyboard, visible focus indicator with at least 3:1 contrast against its surroundings, no keyboard trap, logical tab order, skip-to-content link, and Escape closes any modal. The QR scanner screen must have a non-camera alternative (manual code entry) because camera-only flows exclude blind and motor-impaired users.

Contrast and type: 4.5:1 for body text, 3:1 for large text and UI components, no text in images for anything meaningful, resizable to 200% without loss of content, and no reliance on colour alone for state (sold out, refunded, checked in must carry text or icon too).

Screen readers: semantic headings in order, labelled form fields with programmatic association, error messages tied to their field and announced, alt text on every event image (organizer-supplied, with a required field or a generated fallback), and ARIA only where native semantics fail. Test with NVDA on Windows and VoiceOver on iOS.

Motion and timing: respect prefers-reduced-motion, no autoplaying carousels, no parallax, no flashing above three times per second, and any timed element (quote countdown) must be pausable or generous enough not to force a purchase under time pressure — the 90-second quote should not be presented as a countdown pressure device for accessibility reasons as well as ethical ones.

Checkout specifics: the payment iframe is the hardest part and the least under our control — if the onramp provider's embedded widget fails the keyboard or label checks, ship the hosted redirect variant instead, and record the finding. Error prevention and confirmation before final payment; no cognitive test (puzzle CAPTCHA) anywhere in the purchase path.

Content: captions and transcripts for any event video; plain-language (ES/EN/DE) summaries for the refund policy; no justified text; line length capped.

### 11.4 Pre-launch audit checklist

Automated scan of every route (axe-core in CI, zero critical issues). Manual keyboard-only pass of discover → event → checkout → ticket → check-in. Screen-reader pass of the same path on iOS Safari and Android Chrome. Contrast audit of the design tokens. Zoom to 200% and 400% reflow check. Reduced-motion check. PDF ticket and invoice tagging check (clause 10). Accessibility statement published at /legal/accessibility with contact and enforcement route. Feedback channel monitored with a 5-day response commitment. Re-audit at every major release and at least annually.

## 12. Age and content policy

Minimum age. 18 for account creation and ticket purchase. Rationale: the 14-year digital-consent age in Spanish data protection law sets a floor for data processing, but alcohol-licensed venues, nightlife categories and card-payment terms make 18 the only workable commercial line for a ticketing platform. Events in the family category may be attended by minors, but the purchasing account must be an adult, and the ticket must state that a guardian accompanies minors where the venue requires it.

How age is declared. Self-declaration with date of birth at signup, enforced server-side, plus a second check at checkout for 18+ events. No ID upload in MVP. Do not use the declaration as consent for anything else, and do not re-ask to create friction. If a payment provider requires age data for KYC, it collects it independently.

Alcohol and nightlife. Categories "Vida Nocturna" and "Fiestas y Carnaval" default to 18+ with a visible age badge on the event card and detail page, not just in the terms. Organizers must confirm the venue's licence status at publish; an event that serves alcohol without a licence confirmation goes to human review rather than live. No alcohol-brand creative may target the family category, and ad targeting must exclude 18+-restricted categories from any surface reachable by unverified accounts.

Moderation path for restricted categories: classifier pass, then a category-specific human check before publication (not after), a standing rule that a nightlife event reported twice for underage access is hidden pending review, and a hard block on any event that advertises "no ID" or "any age" alongside alcohol. Record every restricted-category decision in the same transparency log used for DSA decisions, because "we hid it because of age" is a restriction of visibility and is in scope for a statement of reasons.

## 13. Owner supply checklist

Everything Steve must produce before build starts, each with what it unblocks.

| Item | Type | Unblocks |
|---|---|---|
| Entity decision: US LLC vs EU/ES entity, and whether to register for IGIC | Legal | VAT model, DSA respondent, consumer enforcement posture |
| Article 27 EU representative appointed in Spain | Legal | Privacy notice, lawful EU-facing operations |
| Stripe account + onramp application approved | Account | Card checkout (primary rail) |
| Transak account + KYB approved | Account | Fallback rail behind feature flag |
| EUR operating account + IBAN for outbound transfers | Bank | Refunds, manual payouts, runbook |
| Merchant descriptor and MCC agreed with provider | Ops | Chargeback defence, statement clarity |
| Creator payout agreement (assignment of USDC claim, set-off rights) | Legal | Payouts, chargeback recovery |
| Advertiser terms + insertion order template | Legal | Ad escrow, invoicing model |
| Consumer terms, checkout disclosures, withdrawal-acknowledgement text | Legal | Checkout, REQ-070 defaults |
| Tax opinion: agency vs principal, IGIC rate, invoice fields | Counsel | Invoicing, price display |
| MiCA/PSD2 opinion on escrow operation and manual fiat payout | Counsel | Whole payout design |
| DSA legal review: notice form, statement-of-reasons template, Art. 11 text | Counsel | REQ-025/026/067 |
| ROPA, DPIA, DPA templates, processor register | Legal | Launch, enterprise sales |
| Accessibility audit vendor selected and booked | Vendor | EAA posture, launch gate |
| Age policy + alcohol/nightlife moderation playbook | Ops | Category launch |
| Accounting chart of accounts mapped to the ledger | Finance | Reconciliation, month-end |
| KYB/sanctions screening provider for creators | Vendor | Payout runbook day 0 |
| abuse@ and privacy@ mailboxes with ticket routing | Ops | DSA SLA, DSAR clock |

## 14. Gaps found in the PRD

### 14.1 Buyer cannot be charged card or FX fees

Quoted: "the buyer bears card/onramp fees and FX at purchase, and the creator bears any manual-transfer/offramp cost deducted from the fiat payout" (REQ-035). Under the Consumer Rights Directive the displayed price must be the total price including all charges; PSD2 caps any charge at the cost actually borne by the payee, and the Interchange Fee Regulation prohibits surcharging consumer debit and credit cards. Resolution: the onramp fee and FX spread are absorbed into the organizer-set EUR price; the platform's cost model must budget 1.5–3.5% of gross as cost of sale, and the pricing UI must never add a fee line at checkout. Creator-side deduction of transfer cost is fine and should be shown as a separate line.

### 14.2 The protocol fee cannot both "route at purchase" and be "included" in cancellation refunds

Quoted: "protocol fee routes at purchase via fee-split (default. 1% minimal" and "all buyers are auto-refunded full face value from ticket escrow within 7 days, protocol ticket fee included (no fee kept on cancelled events)" (REQ-035, REQ-069). Resolution: fee accrues inside escrow as a pending tranche and sweeps to treasury only on clean completion; cancellation returns the full deposit. Requires a D.3 contract amendment and a FeeSplit parameter, not a new contract.

### 14.3 Two contradictory funding mechanisms in one requirement

Quoted: "fiat/card intake settles via a founding-entity bank account (manual, no automated offramp)" immediately followed by "a third-party onramp provider converts the payment and lands native USDC into the on-chain ticket escrow" (REQ-035). Resolution: onramp delivers USDC to the buyer's smart wallet, a sponsored call deposits it into escrow, and the founding-entity bank account is used only for outbound fiat. Delete the "intake settles via a founding-entity bank account" clause.

### 14.4 Advertisers both bid and pay a fixed price

Quoted: "maxBidUSDC: integer, budgetUSDC: integer" and "fixed price = platform costs + 200% markup ... auction clearing comes later via the same admin switch" (REQ-015, REQ-017). Resolution: MVP prices at the fixed price; maxBid is a ceiling and a bid below the fixed price loses. Keep one pricing engine, expose maxBid in the API but document it as a cap.

### 14.5 "Zero friction" contradicted by mandatory KYC

Quoted: "RSVP in <60 seconds with zero crypto concepts exposed" and "card and fiat-onramp where available" (Goals, REQ-035). An EU onramp requires identity verification for most card purchases. Resolution: state in checkout copy that the payment provider verifies identity, use the provider's lowest-KYC tier for small tickets, and instrument abandonment at the KYC step as a first-class funnel metric.

### 14.6 Seven-day refund promise versus card scheme reality

Quoted: "auto-refunded full face value from ticket escrow within 7 days" (REQ-069). The platform can initiate within seven days; the card issuer controls when the buyer sees it. Resolution: reword to "refund initiated within 7 days, credited per the card scheme's timeline (typically 5–10 business days)".

### 14.7 Seven-year retention without a lawful basis

Quoted: "event metadata retained ≥7 years for dispute/ad-evidence (assumption)" (§7). Spanish commercial law requires six years and tax four; seven is longer than any obligation. Resolution: six years for financial records, three years for non-financial event metadata, longer only under a specific dispute hold.

### 14.8 No named EU contact for authorities

Quoted: "the named respondent is the founding entity [PLACEHOLDER — Steve to confirm: Option A Mariani Studios LLC (Wyoming LLC) vs Option B EU/ES entity" (REQ-025). Article 12 DSA and Article 27 GDPR both assume a reachable EU presence; enforcement notices served on a Wyoming address in Spanish are a practical failure mode. Resolution: appoint an EU representative and a Spanish service address now, regardless of which entity is the long-term seller.

### 14.9 Refund policy immutability is not enforceable as written

Quoted: "the rule is shown pre-purchase and immutable after first sale" (REQ-070). Immutability after first sale is a data-model promise, not a legal one; a stricter term introduced after a sale cannot bind earlier buyers, and an organizer who wants to loosen it should be able to (loosening is always lawful). Resolution: version the policy per tier, bind each ticket to the version at purchase, allow only loosening after first sale, and show the version id on the ticket.

### 14.10 Escrow refund signature ambiguity

Quoted: "refund() is pull-only for unspent escrow with no oracle signature required" (D.3). Applied literally, a ticket refund would need no authorisation, which either blocks legitimate refunds on cancelled events or opens the escrow. Resolution: two refund paths — event-cancelled refunds gated on the on-chain cancel flag, and attendee-cancelled refunds gated on an oracle signature with an event-start expiry; both read the deposit record, never a caller-supplied amount.

### 14.11 Onramp delivery to a contract address would strand funds

Quoted: "a third-party onramp provider converts the payment and lands native USDC into the on-chain ticket escrow (EscrowVault)" (REQ-035). Onramps deliver plain transfers to an address; a contract without a deposit entry point will strand the USDC. Resolution: deliver to the buyer's smart wallet, then a sponsored deposit call into escrow. Cost is one extra sponsored transaction per ticket (sub-cent on Base).

### 14.12 No disclosure of who the seller is

Not stated anywhere in the PRD, but required by the marketplace information duties added to the Consumer Rights Directive by Directive 2019/2161. Resolution: checkout names the organizer as the seller, names the platform as the technical operator, and the invoice follows the same split.

## Amendment A1 — owner decisions of 2026-12-02

This amendment supersedes 2.2, 2.3, 3 and the payout rail in 4.

The fiat rail is Stripe on the existing Mariani Studios LLC account, which already exists alongside a Wise account (PRD OD-1, R-19). The buyer pays by card in EUR; Stripe settles to the operator; the platform deposits the USDC equivalent into escrow from its own float. No onramp vendor is integrated in the MVP. Section 2.1 stays as the evaluation record and as the post-MVP option.

Crypto rail: USDC on Base transferred from a non-custodial wallet directly into escrow, with the buyer paying gas. No smart-wallet requirement and no paymaster sponsorship on this path.

Refunds follow the rail used: Stripe refund for card orders, on-chain transfer to the paying address for crypto orders. Mixed events refund each buyer on that buyer's rail, and the refund matrix in section 4 keeps its tiers.

FX and float: the operator carries EUR to USDC exposure between card settlement and deposit, so the rate card includes a 1 percent buffer, and the estimate shows a 15 minute quote that is refreshed rather than stored as a promise.

Custody position: the platform holds no user crypto and no user keys. Card funds are the operator's own money from a completed ticket sale, not client deposits, which keeps custody licensing out of scope; counsel to confirm that characterisation before launch.

Payout: creators receive USDC to an address they control. Fiat payout through Wise stays manual and stays a later step.
