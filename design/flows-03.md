# Flows 03 — Ads + moderation + profile

Source: PRD v2.0 (REQ-015–022, REQ-025–026, REQ-006–007, REQ-044, REQ-046, REQ-048). Same tokens and friction directive. Advertiser pre-approved via allowlist (assumption).

## Journey map (happy path)

1. Campaign builder (a-build): name, landing URL, creative, keywords, geo radius/tags, max bid, daily/total USDC budgets (REQ-015). Fixed-price quote shown before funding: protocol 5% share disclosed, remainder to creator/host (OQ-3).
2. Escrow funding (a-fund): USDC locks on Base; deterministic keyword/geo clearing, highest eligible bid wins; auditable per (context, block-N) (REQ-016–018).
3. Reports (a-report): impressions, clicks, verified attendances, spend, remaining — aggregate only, zero attendee PII (REQ-020). Pause/withdraw unspent anytime, settles in one L2 window (REQ-021). Frequency caps per REQ-022.
4. Moderation (m-report -> m-queue): participant report (reason + evidence, ack <60 s) -> classifier flags + legal takedowns -> human queue. Binding hide SLA 1 h max, median target 15 min; signed append-only blocklist + public transparency log (REQ-011, REQ-025–026, OQ-4 proposal). Creatives pass allowlist + banned-list + landing scan; rejections carry reason codes (REQ-019).
5. Profile (u-profile): reputation (verified +10, no-show -5, spam/violation -20, floor 0 — OQ-5 proposed), history, badges (unverified/verified/venue-affiliated), one-click portable export with consent receipts; third-party indexers verify without flagship API (REQ-006, REQ-012, REQ-046, REQ-048).
6. Alerts (u-alerts): follow keyword + radius + category; push/email <15 min on matching publish or ingestion; one-tap unsubscribe; rate-limited (REQ-044).

## States

- Insufficient escrow (a-broke): atomic balance check; overdrawn bids return insufficient_escrow, no partial fills; top-up or pause+withdraw paths.
- Review SLA states: pending -> hidden within 1 h of blocklist append; classifier backlog sheds by holding unpublished (fail-closed).

## Friction killers

- Quote before lock; plain-words fee line (5% ads / 1% tickets, adjustable per OQ-1 timelock rules).
- No PII in reports — stated on the screen to earn advertiser trust and attendee trust at once.
- Free-organizer guarantee visible (REQ-055): publishing, RSVP, reach carry no fee.

## Validation hooks

- Fee-split reconciliation: 100% of fills route exactly the parameterized % (ads 5%, tickets 1% minimal).
- Zero raw illegal blobs on-chain (hashes/pointers only) — record audit.
- Report ack <60 s; blocklist hide <=1 h; alert delivery <15 min.
