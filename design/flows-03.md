# Flows 03 — Ads + moderation + profile

Source: PRD v2.1 (REQ-015–022, REQ-025–026, REQ-006–007, REQ-044, REQ-046, REQ-048, REQ-066–068). Same tokens and friction directive. Advertiser pre-approved via allowlist (assumption). Screen-level spec: `build/05-ux-screens.md` §1.2 and §2.

## Frame list (board ux-03)

| Screen id | Route | Frame | Epic |
|---|---|---|---|
| a-build | `/ads` | 01 Campaign builder | ads |
| a-fund | `/ads/[id]#fund` | 02 Fund the budget | ads |
| a-report | `/ads` | 03 Reports, no PII | ads |
| a-detail | `/ads/[id]` | 04 Campaign detail | ads |
| a-broke | `/ads/[id]` (budget out) | 05 Budget exhausted | ads |
| m-queue | `/moderation` | 06 Review queue | trust |
| m-item | `/moderation/[id]` | 07 Moderation item + appeal | trust |
| m-report | `/e/[id]` (modal) | 08 Report event or ad | trust |
| m-notice | `/legal/notice` | 09 Legal notice intake | trust |
| u-profile | `/me` | 10 Profile + reputation | me |
| u-settings | `/me?tab=settings` | 11 Settings | me |
| u-wallet | `/me/wallet` | 12 Wallet export + recovery | me |
| u-alerts | `/alerts` | 13 Follow + alerts | me |
| l-terms | `/legal/terms` | 14 Terms | trust |
| l-privacy | `/legal/privacy` | 15 Privacy | trust |

Fifteen frames across three epics. Legal pages live in the `trust` epic because they close the DSA loop (REQ-025) rather than being footer decoration.

## Journey map (happy path)

1. Campaign builder (a-build): name, landing URL, creative, keywords, geo radius/tags, max bid, budgets (REQ-015). A fixed quote appears before funding: one price, 5 percent platform share folded in, no surprise line.
2. Funding (a-fund): budget is held until it is spent; deterministic keyword/geo clearing, highest eligible bid wins; auditable per (context, block-N) (REQ-016–018). Withdraw any time, back in about a minute (REQ-021).
3. Reports (a-report, a-detail): impressions, clicks, verified attendances, spend, remaining — aggregate only, zero attendee PII (REQ-020). A billable impression needs ≥50% of the banner in view for ≥1 s. Frequency caps per REQ-022.
4. Moderation (m-report -> m-queue -> m-item): participant report (reason + evidence, ack <60 s) -> classifier flags + legal takedowns -> human queue -> decision with reason code -> appeal. Binding hide SLA 1 h max, median target 15 min; signed append-only blocklist + public transparency log (REQ-011, REQ-025–026, REQ-066–068, OQ-4 proposal). Creatives pass allowlist + banned-list + landing scan (REQ-019).
5. Legal notice (m-notice): ES/EN/DE intake, identity optional, good-faith statement, tracking ID within 24 h, routed to the legal queue (REQ-025).
6. Profile (u-profile, u-settings, u-wallet): reputation (+10 verified, −5 no-show, −20 spam/violation, floor 0 — OQ-5 proposed), history, badges, locale and quiet hours, recovery and export. One-click portable export with consent receipts; third-party indexers verify without the flagship API (REQ-006, REQ-012, REQ-046, REQ-048, REQ-073).
7. Alerts (u-alerts): follow keyword + radius + category; push/email <15 min on a matching publish or ingestion; one-tap unsubscribe; rate-limited (REQ-044).

## States

- Insufficient budget (a-broke): atomic balance check; overdrawn bids return insufficient_escrow, no partial fills; add budget or pause+withdraw paths.
- Review SLA states: pending -> hidden within 1 h of blocklist append; classifier backlog sheds by holding unpublished (fail-closed).
- Legal intake: draft kept offline, receipt with tracking ID, anonymous notices accepted but follow-up limited.
- Moderation item: appeal clock 48 h, upheld appeal enforced within 1 h; emergency illegal-content decisions not reversible (REQ-026).

## Friction killers

- Quote before funding; one plain-words fee line (5% ads / 1% tickets, adjustable per OQ-1 timelock rules).
- No PII in reports — stated on the screen to earn advertiser trust and attendee trust at once.
- Free-organizer guarantee visible (REQ-055): publishing, RSVP, reach carry no fee.

## Validation hooks

- Fee-split reconciliation: 100% of fills route exactly the parameterized % (ads 5%, tickets 1% minimum).
- Zero raw illegal blobs on-chain (hashes/pointers only) — record audit.
- Report ack <60 s; blocklist hide <=1 h; alert delivery <15 min; legal notice receipt <24 h.
