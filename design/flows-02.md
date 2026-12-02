# Flows 02 — Creator side (organizer operations)

Source: PRD v2.0 (REQ-001, REQ-009–014, REQ-035, REQ-037, REQ-039, REQ-042). Owner directive: idea -> published in <=2 min, <=5 required fields. Same tokens as Track 1.

## Journey map (happy path)

1. Login (c-login): email/social, invisible passkey wallet, no seed phrase (REQ-001). 30-day sliding session.
2. Create group (c-group): name, description, category/tags, home geo — 5 fields max, template-assisted (one-off, series, fixture, class, fiesta) (REQ-009, REQ-039).
3. Publish event (c-event): title, description, lat/lng+address, start/end, capacity — 5 fields max; media off-chain, hash pinned (REQ-009, REQ-024). Live in discovery ~60 s when classifiers pass.
4. RSVP list (c-rsvp): view, cap/waitlist, remove spammers; counts <5 s (REQ-010, REQ-004).
5. Door scan (c-scan): QR or code, offline-capable signed validation, duplicates rejected, window start-30m to end+60m (REQ-010, REQ-036).
6. Tiers/dues (c-tiers): early-bird/standard, per-tier capacity, transfer/refund rules; dues + waiver at RSVP; waitlist auto-promotes with expiring hold (REQ-037, REQ-042). Protocol share 1% minimal on paid tickets, adjustable per OQ-1/OQ-2.

## States

- Pending review (c-pending): flagged -> human queue (median <4 h), never auto-published; appeal path; fail-closed (REQ-011).
- Offline queue (c-offline): writes queue with idempotency keys, replay on recovery; reads cached with staleness banner; zero silent loss.
- Published + optional boost (c-paid): creator keyword/geo boost on advertiser rails (REQ-013); publishing itself always free (REQ-055 guarantee).

## Friction killers

- Two-step create (group -> event), templates prefill, geo pick from map pin.
- Escrow-hold messaging in plain words: money releases after event minus 1%; refunds per tier rules.
- Reputation: verified event with >=1 check-in adds points; spam/violation removal subtracts (REQ-012).

## Validation hooks

- Median first-time creation <2 min; required fields <=5; >=5 template types.
- p99 RSVP confirm <3 s; discovery p99 <1.5 s at 10k events / 100k RSVPs.
