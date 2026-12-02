# Flows 01 — Participant side (Tenerife MVP)

Source: PRD v2.1 (REQ-001–008, REQ-023, REQ-034–036, REQ-040, REQ-044). Owner directive: minimize friction, hide all complexity. Tokens: light theme, primary #7565B3 (ink #5E4FA3), radius 12px, system fonts, 390px mobile-first, English copy. Screen-level spec: `build/05-ux-screens.md` §1.2 and §2.

## Frame list (board ux-01)

| Screen id | Route | Frame | Epic |
|---|---|---|---|
| p-map | `/` | 01 Discover map | discover |
| p-list | `/` | 02 Results list | discover |
| p-detail | `/e/[id]` | 03 Event detail | rsvp |
| p-login | `/login` | 04 Sign in | account |
| p-guest | `/s/[token]` | 05 Guest SMS RSVP | rsvp |
| p-checkout | `/e/[id]/checkout` | 06 Paid checkout | rsvp |
| p-wallet | `/tickets` | 07 Ticket wallet | ticket |
| p-ticket | `/tickets/[id]` | 08 Ticket detail | ticket |
| p-checkin | `/tickets/[id]` (checked in) | 09 Check-in confirmation | ticket |
| p-empty | `/` (empty result) | 10 Empty results | states |
| p-loading | `/` (loading) | 11 Loading skeleton | states |
| p-error | `/e/[id]` (queued write) | 12 Error + offline queue | states |
| p-full | `/e/[id]` (at capacity) | 13 Event full + waitlist | states |
| p-404 | `/404` | 14 Not found | states |
| p-offline | `/offline` | 15 Offline fallback | states |

Fifteen frames, four journey epics plus `account`. Every id appears in the route inventory; every route in the participant path has a frame.

## Journey map (happy path)

1. Discover (p-map / p-list): map viewport + radius 1/5/25/50 km, keyword/category/date; ranked distance then start time (REQ-002). Public pins fuzzy ~100 m until RSVP; exact address post-RSVP (OQ-5 default). One ad slot after the third result, AD label (REQ-017).
2. Event detail (p-detail): one-tap RSVP Yes/No, confirm under 3 s p99, no fee and no wallet screen (REQ-003). Sponsored slots carry the AD label.
3. Sign in (p-login): email or social plus a 6-digit code; the account wallet is provisioned behind the screen and never surfaces (REQ-001).
4. Paid path (p-checkout): face price + pass-through card fee + total, refund rule above the pay button (REQ-035, REQ-070). Funds are held until the event finishes; a cancelled event refunds every buyer in full within 7 days (REQ-069).
5. Guest path (p-guest): share link -> phone/email code -> RSVP, no install, no account; ticket by link + .ics; upgrade-to-login nudge after success only (REQ-040).
6. Ticket wallet (p-wallet) and ticket detail (p-ticket): signed QR per RSVP, single-use nonce, in-app + email; offline validation at the door (REQ-034/036).
7. Check-in (p-checkin): organizer scan -> attendance verified -> reputation +10 in the next batch; no-show without cancel -> −5 (REQ-023, OQ-5 defaults, floor 0).

## States

- Empty (p-empty): name the filter that emptied the result, then widen radius or follow a keyword+geo alert (alert <15 min, REQ-044).
- Loading (p-loading): skeleton; cached reads with a synced-through banner during indexer lag.
- Error/offline (p-error): writes queue client-side with idempotency keys (24 h), replay on recovery; zero silent loss; fail-closed writes, fail-open reads.
- Event-full (p-full): cap + waitlist position + a concrete 30-minute hold on promotion (REQ-037).
- Offline page (p-offline): next ticket still opens and still scans; new content needs a connection.
- Not found (p-404): search field plus three nearby events; no error code, no blame.

## Friction killers (per owner directive)

- No seed phrase, no fee prompt, no wallet setup (REQ-001; guests need nothing).
- RSVP <60 s; cancel until start with count <5 s (REQ-004).
- Guest path completes with zero auth prerequisite; the calendar file validates in Google/Apple Calendar.
- Report path (REQ-007, ack <60 s) reachable from the event overflow menu (not a separate screen; keeps one tap).

## Validation hooks

- Guest link->RSVP conversion instrumented; calendar file validates in Google/Apple Calendar.
- RSVP->check-in conversion and no-show rate tracked (PRD §10; events in build spec §8).
- Checkout disclosure: the refund rule is visible before the pay tap on every paid tier.
