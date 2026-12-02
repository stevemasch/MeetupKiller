# Flows 01 — Participant side (Tenerife MVP)

Source: PRD v2.0 (REQ-001–008, REQ-023, REQ-034–036, REQ-040, REQ-044). Owner directive: minimize friction, hide all complexity. Tokens: light theme, primary #7565B3 (ink #5E4FA3), radius 12px, system fonts, 390px mobile-first, English copy.

## Journey map (happy path)

1. Discover (p-map / p-list): map viewport + radius 1/5/25/50 km, keyword/category/date; ranked distance then start time (REQ-002). Public pins fuzzy ~100 m until RSVP; exact address post-RSVP (OQ-5 default).
2. Event detail (p-detail): one-tap RSVP Yes/No, gasless via paymaster, confirm <3 s p99 (REQ-003). Sponsored slots carry AD label.
3. Guest path (p-guest): share link -> phone/email code -> RSVP, no install, no wallet; ticket by link + .ics; upgrade-to-login nudge later (REQ-040).
4. Ticket wallet (p-wallet): signed QR per RSVP, single-use nonce, in-app + email; offline validation at door (REQ-034/036).
5. Check-in (p-checkin): organizer scan -> attendance verified -> reputation +10 in next batch; no-show without cancel -> -5 (REQ-023, OQ-5 defaults, floor 0).

## States

- Empty (p-empty): widen radius / follow keyword+geo alert (alert <15 min, REQ-044).
- Loading (p-loading): skeleton; cached reads with synced-through banner during indexer lag.
- Error/offline (p-error): writes queue client-side with idempotency keys (24 h), replay on recovery; zero silent loss; fail-closed writes, fail-open reads.
- Event-full (p-full): cap + waitlist with position; auto-promote with expiring ticket hold (REQ-037).

## Friction killers (per owner directive)

- No seed phrase, no gas prompt, no wallet setup (REQ-001 invisible wallet; guests need nothing).
- RSVP <60 s; cancel until start with count <5 s (REQ-004).
- Report path (REQ-007, ack <60 s) reachable from event detail overflow menu (not a separate screen; keeps one-tap).

## Validation hooks

- Guest link->RSVP conversion instrumented; calendar file validates in Google/Apple Calendar.
- RSVP->check-in conversion and no-show rate tracked (section 10 metrics).
