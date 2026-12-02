# Flows 02 — Creator side (organizer operations)

Source: PRD v2.1 (REQ-001, REQ-009–014, REQ-035, REQ-037, REQ-039, REQ-042, REQ-046). Owner directive: idea -> published in <=2 min, <=5 required fields. Same tokens as Track 1. Screen-level spec: `build/05-ux-screens.md` §1.2 and §2.

## Frame list (board ux-02)

| Screen id | Route | Frame | Epic |
|---|---|---|---|
| c-login | `/login` | 01 Login | onboard |
| c-group | `/create` (1 of 2) | 02 Create group | publish |
| c-event | `/create` (2 of 2) | 03 Publish event | publish |
| c-pending | `/create` (pending) | 04 Pending review | publish |
| c-group-home | `/g/[id]` | 05 Group page | publish |
| c-rsvp | `/e/[id]/manage` | 06 RSVP list | operate |
| c-scan | `/scan` | 07 Door scan | operate |
| c-scan-dupe | `/scan` (duplicate, offline) | 08 Duplicate rejected | operate |
| c-tiers | `/e/[id]/manage#tiers` | 09 Tiers, dues, payout | money |
| c-offline | `/e/[id]/manage` (offline) | 10 Offline queue | money |
| c-paid | `/e/[id]` (published) | 11 Published + promoted | publish |
| c-settings | `/g/[id]/settings` | 12 Group settings + roles | operate |
| c-members | `/g/[id]/members` | 13 Members + co-organizers | operate |
| c-chat | `/e/[id]/chat` | 14 Event chat | operate |

Fourteen frames. `c-scan-dupe` is the state that proves offline duplicate rejection: the nonce enters the local used set at scan time, so a second scan fails without a network.

## Journey map (happy path)

1. Login (c-login): email/social, invisible wallet, no key material, 30-day sliding session (REQ-001).
2. Create group (c-group): name, category, home geo, short description, visibility — 5 required fields, template-assisted (one-off, series, fixture, class, fiesta) (REQ-009, REQ-039).
3. Publish event (c-event): title, place, start, capacity, price — 5 required fields; media off-chain, hash pinned (REQ-009, REQ-024). Live in discovery ~60 s when classifiers pass.
4. Group page (c-group-home): identity, next three events, member count, follow (REQ-009/053).
5. RSVP list (c-rsvp): view, cap/waitlist, remove spammers; counts <5 s (REQ-010, REQ-004).
6. Door scan (c-scan, c-scan-dupe): QR or code, offline-capable signed validation, duplicates rejected, window start−30 m to end+60 m (REQ-010, REQ-036).
7. Tiers/dues (c-tiers): early-bird/standard, per-tier capacity, transfer/refund rules; dues + waiver at RSVP; waitlist auto-promotes with an expiring hold (REQ-037, REQ-042). Platform share 1% minimum on paid tickets, adjustable per OQ-1/OQ-2; funds release after clean completion (REQ-069).
8. Group admin (c-settings, c-members): co-organizer scopes — publish, check-in, never delete-group (REQ-014); roster export with consent receipts (REQ-046).
9. Event chat (c-chat): one thread, text only, muted by default, slow mode (REQ-041).

## States

- Pending review (c-pending): flagged -> human queue (median <4 h), never auto-published; appeal path; fail-closed (REQ-011).
- Offline queue (c-offline): writes queue with idempotency keys, replay on recovery; reads cached with a staleness banner; zero silent loss.
- Duplicate scan (c-scan-dupe): rose card with the original check-in time; no second attendance record; conflicts resolved on sync.
- Published + optional boost (c-paid): creator keyword/geo boost on advertiser rails (REQ-013); publishing itself always free (REQ-055).

## Friction killers

- Two-step create (group -> event), templates prefill, geo pick from map pin, a live required-field counter.
- Money in plain words: "funds release to you after the event, minus the 1 percent platform share", refunds per tier rules. The escrow mechanism stays in frame notes and this file, never in UI copy.
- Reputation: verified event with >=1 check-in adds points; spam/violation removal subtracts (REQ-012).

## Validation hooks

- Median first-time creation <2 min; required fields <=5; >=5 template types.
- p99 RSVP confirm <3 s; discovery p99 <1.5 s at 10k events / 100k RSVPs.
- Duplicate rejection holds with the device offline (build spec §3.3).
