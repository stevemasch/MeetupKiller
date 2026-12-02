# 05 — UX Screen Build Specification (MVP v1.1)

| Field | Value |
|---|---|
| Owner | Design (screen-level spec for the build agent) |
| Status | v1.1 — extends PRD v2.1 §8A route inventory from 10 to 27 routes |
| Scope | Responsive PWA, 390 px phone-first, ES / EN / DE |
| Companions | PRD v2.1 §4, §7.2, §8A, §9, §10, Appendix G · design/ux-01/02/03 · design/flows-01/02/03 · design/design-guide.html |

This document is the screen-level contract between the PRD and the implementation. Every route below is buildable as written: the data it shows, the actions it offers, the copy intent of every state, and what the user can do next. Where the PRD states a rule in protocol terms (escrow, attestation, paymaster), this document states the user-facing equivalent and keeps the mechanism in a builder note, never in the interface.

## 1. Route inventory

### 1.1 Master inventory

The MVP ships 27 routes. Ten come from PRD §8A; the remainder close gaps the PRD names in requirements but not in routes: authentication, the participant profile and wallet, follow alerts, group administration, ticket detail, the organizer door scanner, campaign detail, moderation item detail with appeals, the DSA legal intake, and the two error surfaces.

<TABLE>
| Route | Purpose | Access | Requirements |
| `/` | Map and list discovery: viewport, radius 1/5/25/50 km, keyword, category, date | Public | REQ-002, REQ-003, REQ-044, REQ-047 |
| `/e/[id]` | Event detail: facts, pin, host, attendee count, ad slot, RSVP Yes/No | Public (RSVP needs user or guest token) | REQ-003, REQ-004, REQ-007, REQ-028, REQ-034 |
| `/e/[id]/checkout` | Paid ticket purchase: tier, price, fees, refund rule, payment | Public, email required at pay | REQ-035, REQ-037, REQ-069, REQ-070 |
| `/e/[id]/manage` | Organizer RSVP list, waitlist, removal, check-in entry | Organizer (owner or co-organizer with check-in scope) | REQ-010, REQ-014, REQ-036, REQ-037 |
| `/e/[id]/chat` | Event thread, text only, muted by default | Attending user | REQ-041 |
| `/s/[token]` | Guest RSVP from a share link, no account, no install | Guest token | REQ-040, REQ-034 |
| `/tickets` | Ticket wallet: upcoming, past, offline availability | User or guest token | REQ-034, REQ-036 |
| `/tickets/[id]` | Single ticket: QR, tier, price paid, refund rule, wallet passes | Owner of ticket or guest token | REQ-034, REQ-035, REQ-070 |
| `/login` | Email or social sign-in, 6-digit code step, wallet provisioned invisibly | Public | REQ-001, REQ-073 |
| `/auth/callback/[provider]` | OAuth return handler: exchange code, set session, redirect | Public (state-checked) | REQ-001 |
| `/me` | Profile: reputation, history, settings tab, data export entry | User | REQ-006, REQ-012, REQ-046, REQ-048, REQ-073 |
| `/me/wallet` | Wallet export and recovery: passkey, linked devices, recovery email | User | REQ-001, Appendix G (wallets) |
| `/alerts` | Follow rules: keyword + radius + category, channels, unsubscribe | User | REQ-044, REQ-022 |
| `/g/[id]` | Group page: about, next events, member count, follow | Public | REQ-009, REQ-041, REQ-053 |
| `/g/[id]/settings` | Group identity, visibility, co-organizer roles, export | Group admin | REQ-014, REQ-046, REQ-053 |
| `/g/[id]/members` | Roster with roles, invite co-organizer, remove, CSV export | Group admin | REQ-010, REQ-014, REQ-045 |
| `/create` | Two-step creation: group then event, template-first, 5 fields each | User | REQ-009, REQ-011, REQ-039, REQ-042 |
| `/scan` | Organizer door scanner: camera QR, manual code, offline validation | Organizer with check-in scope | REQ-005, REQ-010, REQ-036 |
| `/ads` | Ads Manager: campaign list, builder, report summary | Advertiser (allowlist) | REQ-015, REQ-019, REQ-020 |
| `/ads/[id]` | Campaign detail: budget, funding, pause, withdraw, full report | Advertiser (owner) | REQ-016, REQ-020, REQ-021, REQ-022 |
| `/moderation` | Four queues: classifier flags, reports, legal takedowns, appeals | Staff moderator | REQ-066, REQ-067, REQ-068 |
| `/moderation/[id]` | Item detail: evidence, decision, reason code, appeal thread | Staff moderator | REQ-067, REQ-068, REQ-025 |
| `/legal/terms` | Terms of service, localized, versioned | Public | REQ-025, REQ-055 |
| `/legal/privacy` | Privacy notice, GDPR rights, deletion scope | Public | REQ-025, §7 privacy rules |
| `/legal/notice` | DSA/DMCA notice-and-action intake, tracking ID | Public | REQ-025, REQ-026 |
| `/404` | Not found, with recovery links | Public | — |
| `/offline` | Offline fallback served by the service worker | Public | REQ-036, §7.2 |
</TABLE>

### 1.2 Screen ids and board placement

Every storyboard frame carries a screen id. The id is stable and is the join key between this document, the boards, the flow notes and the analytics events.

<TABLE>
| Screen id | Route | Board | Frame |
| `p-map` | `/` | ux-01 | 01 Discover map |
| `p-list` | `/` | ux-01 | 02 Results list |
| `p-detail` | `/e/[id]` | ux-01 | 03 Event detail |
| `p-login` | `/login` | ux-01 | 04 Sign in |
| `p-guest` | `/s/[token]` | ux-01 | 05 Guest SMS RSVP |
| `p-checkout` | `/e/[id]/checkout` | ux-01 | 06 Paid checkout |
| `p-wallet` | `/tickets` | ux-01 | 07 Ticket wallet |
| `p-ticket` | `/tickets/[id]` | ux-01 | 08 Ticket detail |
| `p-checkin` | `/tickets/[id]?state=checked-in` | ux-01 | 09 Check-in confirmation |
| `p-empty` | `/` (empty result) | ux-01 | 10 Empty results |
| `p-loading` | `/` (loading) | ux-01 | 11 Loading skeleton |
| `p-error` | `/e/[id]` (queued write) | ux-01 | 12 Error and offline queue |
| `p-full` | `/e/[id]` (at capacity) | ux-01 | 13 Event full + waitlist |
| `p-404` | `/404` | ux-01 | 14 Not found |
| `p-offline` | `/offline` | ux-01 | 15 Offline fallback |
| `c-login` | `/login` | ux-02 | 01 Login, wallet invisible |
| `c-group` | `/create` (step 1) | ux-02 | 02 Create group (5 fields) |
| `c-event` | `/create` (step 2) | ux-02 | 03 Publish event (5 fields) |
| `c-pending` | `/create` (pending review) | ux-02 | 04 Pending review |
| `c-group-home` | `/g/[id]` | ux-02 | 05 Group page |
| `c-rsvp` | `/e/[id]/manage` | ux-02 | 06 RSVP list + waitlist |
| `c-scan` | `/scan` | ux-02 | 07 Door scan check-in |
| `c-scan-dupe` | `/scan` (duplicate, offline) | ux-02 | 08 Duplicate rejected offline |
| `c-tiers` | `/e/[id]/manage#tiers` | ux-02 | 09 Tiers, dues, payout |
| `c-offline` | `/e/[id]/manage` (offline) | ux-02 | 10 Offline queue |
| `c-paid` | `/e/[id]` (published) | ux-02 | 11 Published + promoted |
| `c-settings` | `/g/[id]/settings` | ux-02 | 12 Group settings + roles |
| `c-members` | `/g/[id]/members` | ux-02 | 13 Members + co-organizers |
| `c-chat` | `/e/[id]/chat` | ux-02 | 14 Event chat |
| `a-build` | `/ads` | ux-03 | 01 Campaign builder + quote |
| `a-report` | `/ads` | ux-03 | 02 Reports, no PII |
| `a-detail` | `/ads/[id]` | ux-03 | 03 Campaign detail |
| `a-fund` | `/ads/[id]#fund` | ux-03 | 04 Fund the budget |
| `a-broke` | `/ads/[id]` (budget out) | ux-03 | 05 Budget exhausted |
| `m-queue` | `/moderation` | ux-03 | 06 Moderator review queue |
| `m-item` | `/moderation/[id]` | ux-03 | 07 Moderation item + appeal |
| `m-report` | modal on `/e/[id]` | ux-03 | 08 Report event or ad |
| `m-notice` | `/legal/notice` | ux-03 | 09 Legal notice intake |
| `u-profile` | `/me` | ux-03 | 10 Profile + reputation |
| `u-settings` | `/me?tab=settings` | ux-03 | 11 Settings |
| `u-wallet` | `/me/wallet` | ux-03 | 12 Wallet export + recovery |
| `u-alerts` | `/alerts` | ux-03 | 13 Follow + alerts |
| `l-terms` | `/legal/terms` | ux-03 | 14 Terms |
| `l-privacy` | `/legal/privacy` | ux-03 | 15 Privacy |
</TABLE>

`p-checkin` and `p-404`/`p-offline` are states of a route rather than separate routes; they keep distinct screen ids because they are distinct renderings with their own copy and analytics.

### 1.3 Access boundaries

Five gates exist, and every route declares one. Public routes render server-side for SEO (REQ-047) and never block on a session. Guest routes accept a signed share token in place of a session and may not create a persistent account. User routes require a session; an unauthenticated hit redirects to `/login?next=<path>` and returns to the path after sign-in. Organizer routes additionally check group membership and scope: `publish`, `check-in`, or neither — a co-organizer without check-in scope gets the permission-denied state, not a hidden button. Advertiser routes require an allowlisted account (REQ-019); a non-allowlisted account sees an application status page, never a broken form. Staff routes require the moderator role and are excluded from the PWA manifest, the service worker precache and the sitemap.

<TABLE>
| Gate | Unauthenticated behaviour | Insufficient role behaviour |
| Public | Renders | Renders read-only; actions prompt sign-in |
| Guest token | Bad token → 404 with recovery copy | Expired token → resend link form |
| User | 302 to `/login?next=` | n/a |
| Organizer | 302 to `/login?next=` | 403 screen with the missing scope named |
| Advertiser | 302 to `/login?next=` | Application-status screen, not a 403 |
| Staff | 302 to `/login?next=` | 404, deliberately indistinguishable from a missing page |
</TABLE>

## 2. Per-screen specification

The state matrix uses one shape everywhere: **State — what is on screen — copy intent — what the user can do next**. Copy lines are the English source strings; ES and DE are translated from them (see §5). Any state not listed for a route does not apply to it.

### 2.1 `/` — Discovery (p-map, p-list)

**Data shown.** Map centred on the user's location or the last city, radius selector, category chips (20 canonical categories, ES label primary), date filter, result count, one ad slot after the third result in list mode (REQ-017). Pins are fuzzy to roughly 100 m until the user RSVPs (OQ-5 default). Each result shows title, start time, distance, attendee count and group name; aggregated listings additionally show the source name (REQ-028).

**Actions.** Pan and zoom, change radius, type a keyword, pick a category or date, switch map/list, tap a pin or card to open `/e/[id]`, follow the search as an alert when results are thin (REQ-044), switch locale.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Map with pins, radius circle, result count | "12 events within 5 km" — location confidence | Tap a pin, or switch to list |
| Empty | Illustration, the active filters in words | "Nothing within 5 km for hiking this weekend" — name the exact filter that emptied it | Widen to 25 km, clear filters, create an alert |
| Loading | Skeleton map frame plus three skeleton cards | No text; layout must not jump | Wait, or switch to list |
| Error | Inline panel above the map, map keeps last tiles | "We could not load events. Your map still works." — separate read failure from map failure | Retry, or use the cached results |
| Offline | Amber banner, cached results, "Showing your last results from 14:02" | "You are offline. These results are saved." — no silent staleness | Retry, open a cached event |
| Rate-limited | Banner with a countdown | "Too many searches. Try again in 20 seconds." — the wait is finite and named | Wait, or browse the last results |
| Permission-denied | Location prompt card, map defaults to the city centre | "Allow location for events near you, or pick a city." — never a dead end | Allow, or pick Santa Cruz, Puerto de la Cruz, Adeje |
</TABLE>

### 2.2 `/e/[id]` — Event detail (p-detail)

**Data shown.** Title, category, start and end in the event timezone, group and host with reputation, attendee count and faces, description, map with fuzzy pin and neighbourhood until RSVP then exact address, ticket tiers and price band when ticketed, source attribution and outbound link when aggregated, one ad slot between description and attendee count, reports entry in the overflow menu.

**Actions.** RSVP Yes, RSVP No, cancel an existing RSVP until start, share (which produces `/s/[token]`), add to calendar, open `/e/[id]/checkout` for paid events, join the waitlist when full, report, open the group, open the thread once attending.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Facts, description, RSVP pair, price or "Free" | "Free · one tap · cancel free until start" — cost and reversibility before the tap | RSVP Yes |
| Empty (description blank) | Facts only, no empty block | Absence is not an error; nothing to say | RSVP, share |
| Loading | Skeleton header, map placeholder, disabled RSVP | RSVP disabled rather than hidden — the action exists, it is just not ready | Wait |
| Error | Panel replacing the RSVP row | "We could not open this event. It may have been removed." plus "Retry" | Retry, back to discovery |
| Offline | Cached detail, RSVP queued on tap | "Saved for offline. Your RSVP will send when you are back." | Queue the RSVP, view ticket |
| Rate-limited | RSVP disabled with reason | "Too many RSVPs from this device. Try again in a minute." | Wait |
| Permission-denied (private event) | Title and host only, gated block | "This is a private event. Ask the host for an invite link." | Request access, back |
| Event full | Count at cap, waitlist call to action | "60 of 60 spots taken. Join the waitlist — you are 4th." — position is concrete | Join waitlist, find similar |
| Waitlisted | Amber panel with position and hold rule | "You are 4th. If a spot opens you get 30 minutes to claim it." | Leave waitlist |
| Cancelled | Rose panel, refund line when paid | "The host cancelled. Paid tickets are refunded in full within 7 days." (REQ-069) | Find similar, view refund |
| Aggregated listing | Source strip above the fold, outbound button | "Listed by [source]. RSVP happens on their site." (REQ-028) | Continue to source |
</TABLE>

### 2.3 `/e/[id]/checkout` — Paid checkout (p-checkout)

**Data shown.** Tier name and remaining supply, face price, card or rail fee passed through and disclosed (REQ-035), total charged, refund rule for that tier in one sentence, event date and venue, buyer email, payment method. The protocol share is never itemized as a separate user-facing fee on a ticket; the price is the price.

**Actions.** Choose tier, apply a promo code if the organizer enabled one, pay by card or wallet balance, accept the refund rule, complete purchase, receive the ticket.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Order summary, fee line, refund rule, pay button | "Total €12.40 — €12.00 ticket + €0.40 card fee" and "Full refund until 48 h before start" | Pay |
| Empty (sold out) | Tier list with sold-out rows, waitlist offer | "Standard is sold out. Join the waitlist for a released ticket." | Join waitlist |
| Loading (payment) | Button spinner, form locked, "Do not close this page" | Uncertainty is named, not hidden | Wait |
| Error (card declined) | Rose panel above the button, form preserved | "Your bank declined the card. Nothing was charged. Try another card." | Retry with another method |
| Error (payment unclear) | Amber panel with reference id | "We are checking this payment. Reference MK-7F31. Do not pay again." | Check status, contact support |
| Offline | Pay disabled with explanation | "You need a connection to pay. Your place is not held." | Retry when online |
| Rate-limited | Pay disabled, countdown | "Too many attempts. Try again in 60 seconds." | Wait |
| Permission-denied (tier restricted) | Tier greyed with reason | "This tier is for group members. Join the group first." | Join group |
| Sold out mid-flow | Inline notice, no charge | "This tier sold out while you were paying. You were not charged." | Pick another tier |
</TABLE>

### 2.4 `/s/[token]` — Guest RSVP (p-guest)

**Data shown.** Event card (title, time, place at neighbourhood level), host name, what the guest gets (ticket link, calendar file), identity field (phone or email), verification code step, consent line, upgrade nudge after success only.

**Actions.** Choose phone or email, request a code, enter the 6-digit code, confirm RSVP, add to calendar, open the ticket, later create a full account.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Event summary, phone/email toggle, "Text me the code" | "No app, no account. We only use this to send your ticket." | Request code |
| Empty (invalid token) | Neutral page with search entry | "This invite link is no longer active. The event may have ended." | Search events |
| Loading (code sent) | Code field focused, resend timer | "Code sent to +34 6•• ••• •••. It expires in 10 minutes." | Enter code |
| Error (wrong code) | Field error, attempts left | "That code is not right. 3 tries left." | Retry, resend |
| Error (delivery failed) | Channel switch offered | "The SMS did not arrive. Try email instead." | Switch channel |
| Offline | Form disabled with explanation | "You need a connection to verify. Nothing was lost." | Retry |
| Rate-limited | Countdown on resend | "Too many codes. Try again in 10 minutes." | Wait |
| Permission-denied (event private) | Gated message | "The host made this event private. Ask them for a new link." | Contact host |
| Event full | Waitlist offer after verification | "This event is full. Join the waitlist and we will text you." | Join waitlist |
| Success | Green panel, ticket button, calendar button, upgrade nudge | "You are in. Your ticket is ready — no app needed." | Open ticket, add to calendar |
</TABLE>

### 2.5 `/tickets` — Ticket wallet (p-wallet)

**Data shown.** Upcoming tickets first, then past; each row shows event, date, venue area, status badge (Going, Waitlisted, Checked in, Refunded), and an offline-availability marker. The QR is not rendered in the list, only on `/tickets/[id]`, to keep the list scannable.

**Actions.** Open a ticket, add to Apple or Google Wallet, open the event, cancel an RSVP, download all as calendar entries.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Two sections, status badges | "2 upcoming" — count is the header | Open ticket |
| Empty | Illustration and one line | "No tickets yet. Find something near you." | Discover events |
| Loading | Three skeleton rows | No text | Wait |
| Error | Panel with retry | "We could not load your tickets. They are still safe." | Retry |
| Offline | Banner plus cached tickets marked "Available offline" | "Offline. Your tickets still open at the door." | Open a cached ticket |
| Rate-limited | Rare; banner with countdown | "Slow down a moment. Try again in 30 seconds." | Wait |
| Permission-denied (expired session) | Sign-in prompt preserving `next` | "Sign in again to see your tickets." | Sign in |
</TABLE>

### 2.6 `/tickets/[id]` — Ticket detail (p-ticket)

**Data shown.** Large QR (signed payload, single-use nonce), human-readable short code, event and tier, price paid and refund rule, checked-in timestamp when used, wallet buttons, transfer entry when the tier allows it (REQ-038, P2 — hidden behind flag).

**Actions.** Brightness up for scanning, add to wallet, add to calendar, open event, request refund within the tier window, transfer where allowed.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | QR, code, tier, time, venue | "Show this at the door. It works without signal." | Present at door |
| Loading | QR frame skeleton, no code | Prevent a half-rendered code being scanned | Wait |
| Error (payload failed) | Rose panel, no QR | "This ticket could not be prepared. Retry — your booking is safe." | Retry |
| Offline | Cached QR plus "Offline pass · last updated 14:02" | "Works offline. Do not screenshot — the code is live." | Present at door |
| Already used | QR dimmed, green check, timestamp | "Checked in at 17:42. This ticket is used." | Back to tickets |
| Refunded | Rose badge, amount and date | "Refunded €12.40 on 3 Dec." | View event |
| Permission-denied | 404-style neutral panel | "This ticket is not on this account." | Sign in with another account |
</TABLE>

### 2.7 `/login` — Sign in (p-login, c-login)

**Data shown.** One field (email or phone), three social buttons, the code step after submission, locale switcher, and one reassurance line about the account being passwordless. No wallet, no key, no chain vocabulary appears anywhere (REQ-001).

**Actions.** Continue with email, Google, Apple; enter the 6-digit code; resend; switch to guest RSVP when arriving from a share link.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Field, social buttons, "No password to remember" | "We email you a 6-digit code. That is the whole login." | Continue |
| Loading | Button spinner, field locked | Nothing else moves | Wait |
| Error (bad code) | Field error, attempts left | "That code is not right. 3 tries left." | Retry |
| Error (delivery) | Channel switch | "The email bounced. Try another address." | Change address |
| Offline | Submit disabled | "You need a connection to sign in." | Retry |
| Rate-limited | Countdown, anti-abuse note | "Too many attempts. Try again in 10 minutes." | Wait |
| Permission-denied (blocked account) | Neutral panel with appeal link | "This account is suspended. You can appeal." | Appeal |
| Callback failure | Panel with retry, no raw error | "That sign-in did not finish. Try again." | Retry with another provider |
</TABLE>

### 2.8 `/auth/callback/[provider]` — OAuth return

No visual design. The route validates the state parameter, exchanges the code, provisions or links the invisible wallet, sets the session cookie and redirects to `next` or `/`. Failures redirect to `/login?error=callback` which renders the callback-failure state above. This route is never prerendered, never cached and never appears in the manifest.

### 2.9 `/me` — Profile (u-profile)

**Data shown.** Display name, reputation score with the rule in words (+10 verified attendance, −5 no-show, floor 0), verified attendance count, no-show count, badges (unverified, verified organizer, venue-affiliated), recent history (event, date, outcome), tabs for Settings and Export.

**Actions.** Edit display name, open history, open `/me/wallet`, open settings, export all data as a file, open an event from history, report a wrong attendance.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Score, counts, three recent rows | "132 · 14 verified · 1 no-show" — the arithmetic is visible | Open history |
| Empty (new user) | Zero state with the first step | "No events yet. Your first check-in starts your score." | Discover |
| Loading | Skeleton score block | No text | Wait |
| Error | Panel with retry | "We could not load your history. Your score is unchanged." | Retry |
| Offline | Cached score with timestamp | "Showing your score from 09:12." | Retry |
| Rate-limited | n/a | n/a | n/a |
| Permission-denied | Sign-in prompt | "Sign in to see your profile." | Sign in |
</TABLE>

### 2.10 `/me/wallet` — Wallet export and recovery (u-wallet)

**Data shown.** A single line naming the wallet as an account feature, not a product: "Your account includes a wallet that signs your RSVPs. You never see keys." Recovery email, passkey status and device list, export button, delete-account entry. Technical identifiers live behind "Advanced" and are copyable, not displayed by default.

**Actions.** Add or change recovery email, add a passkey on this device, remove a device, export account data, copy the wallet address for support, start account deletion.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Recovery status, devices, export | "Recovery is on. We can restore your account with your email." | Change recovery |
| Empty (no recovery set) | Amber panel | "Add a recovery email so you never lose your tickets." | Add email |
| Loading | Skeletons | No text | Wait |
| Error | Panel with retry | "We could not save that. Nothing changed." | Retry |
| Offline | Read-only, actions disabled | "Changes need a connection." | Retry |
| Rate-limited | Countdown on code send | "Too many codes. Try again in 10 minutes." | Wait |
| Permission-denied (step-up) | Re-auth prompt | "Confirm it is you before changing recovery." | Verify |
</TABLE>

### 2.11 `/alerts` — Follow rules (u-alerts)

**Data shown.** Each rule as a row: keyword, radius, category, channel chips (push, email), state toggle, last match time. A rule is created from a search or from this page; the two entry points produce the same object (REQ-044).

**Actions.** Create a rule, edit radius or keyword, toggle a channel, pause, unsubscribe in one tap, open the last matched event, manage push permission.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Rule rows with toggles | "hiking + 10 km · push + email · alerts within 15 min" | Edit, pause |
| Empty | One-line explainer plus builder | "Follow a topic and we tell you within 15 minutes of a match." | Create first alert |
| Loading | Two skeleton rows | No text | Wait |
| Error | Panel with retry | "We could not load your alerts. They are still running." | Retry |
| Offline | Read-only list | "You can edit alerts when you are back online." | Retry |
| Rate-limited | Creation disabled | "You have reached 20 alerts. Remove one to add another." | Remove one |
| Permission-denied (no push permission) | Amber row-level note | "Push is off for this browser. Email still works." | Enable push, or keep email |
</TABLE>

### 2.12 `/g/[id]` — Group page (c-group-home)

**Data shown.** Group name, category, description, member count, home area, verified badge when present, next three events, past events, follow button, chat entry for members, branded header when configured (REQ-053).

**Actions.** Follow or unfollow, open an event, open the group thread, share the group, open settings and members when the viewer is an admin.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Header, about, event list | "Trail Tenerife · 312 members · Santa Cruz" | Follow, open event |
| Empty (no events) | About plus an empty list | "No events scheduled. Follow to hear first." | Follow |
| Loading | Skeleton header | No text | Wait |
| Error | Panel with retry | "We could not open this group." | Retry, back |
| Offline | Cached header and next event | "Showing the last saved version." | Retry |
| Rate-limited | n/a | n/a | n/a |
| Permission-denied (closed group) | Header plus join request | "This group is closed. Ask to join." | Request to join |
</TABLE>

### 2.13 `/g/[id]/settings` — Group settings (c-settings)

**Data shown.** Group identity (name, slug, category, home area, visibility), co-organizer list with scopes (publish, check-in, no delete), locale of the group, export and archive actions. This screen is where REQ-014 becomes concrete: scopes are checkboxes with plain labels.

**Actions.** Rename, change slug with redirect notice, set visibility, invite a co-organizer with scopes, revoke access, export the group, archive it.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Sections with inline save | "Co-organizers can publish and check in. Only you can delete the group." | Change a scope |
| Empty (no co-organizers) | Invite row | "No co-organizers yet." | Invite |
| Loading | Skeletons | No text | Wait |
| Error | Field-level errors plus summary | "That slug is taken. Try another." | Fix and retry |
| Offline | Read-only | "Changes need a connection." | Retry |
| Rate-limited | Invite disabled | "Too many invites this hour. Try again later." | Wait |
| Permission-denied | 403 panel naming the scope | "Only group admins can change settings." | Back to group |
</TABLE>

### 2.14 `/g/[id]/members` — Members (c-members)

**Data shown.** Roster with name, join date, role, attendance count, and flags (verified, no-show rate band). Filter by role and by attendance. Bulk actions are deliberate, never hover-revealed.

**Actions.** Search, invite a co-organizer, change a role, remove a member, export CSV (REQ-046), message the group (REQ-045).

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Roster rows with role badges | "312 members · 3 co-organizers" | Search, change role |
| Empty | Invite guidance | "No members yet. Share the group link." | Copy link |
| Loading | Rows skeleton | No text | Wait |
| Error | Panel with retry | "We could not load the roster." | Retry |
| Offline | Cached roster, export queued | "Export will run when you are back online." | Queue export |
| Rate-limited | Bulk actions disabled | "Too many changes at once. Try again in a minute." | Wait |
| Permission-denied | 403 naming scope | "You can check people in, not manage the roster." | Back |
</TABLE>

### 2.15 `/create` — Create group and event (c-group, c-event, c-pending)

**Data shown.** A two-step flow with a template chooser first (one-off, recurring series, sports fixture, class, fiesta). Step 1 is a group: name, category, home area, short description, visibility. Step 2 is the event: title, place (map pin plus address), time, capacity, price or free. Every step shows a live "required fields: 4 of 5" counter, and nothing beyond the fifth field is ever required (REQ-039).

**Actions.** Pick a template, fill five fields, pick a pin, publish, save as draft, duplicate a past event, add media after publishing.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Step header, five fields, live preview card | "Live in about 60 seconds" — the promise is time, not process | Publish |
| Empty (no template) | Template grid | "Start from a template or from scratch." | Pick one |
| Loading (classifier) | Button spinner with progress text | "Checking your event. Usually under 10 seconds." | Wait |
| Error (validation) | Field errors, first invalid focused | "Add a place so people can find you." | Fix |
| Error (publish failed) | Panel with retry, draft preserved | "We could not publish. Your draft is saved." | Retry |
| Offline | Publish disabled, draft saved locally | "You are offline. We saved this draft on your device." | Retry later |
| Rate-limited | Publish disabled | "You have published 10 events today. Try again tomorrow." | Wait |
| Permission-denied | n/a — creation is open to any signed-in user | n/a | n/a |
| Pending review | Amber panel, reason, edit link | "A person needs to check one image. Median time under 4 hours. Nothing is public yet." (REQ-011) | Edit, appeal |
</TABLE>

### 2.16 `/e/[id]/manage` — Organizer console (c-rsvp, c-offline)

**Data shown.** Header with count against cap, tabs for Going, Waitlist, No-shows, and a check-in shortcut. Each row: name, RSVP time, ticket tier, check-in state, reputation signal. Waitlist shows position and hold expiry.

**Actions.** Remove an attendee, promote from waitlist manually, raise or lower the cap, open `/scan`, export the list, message attendees, adjust tiers.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Count, tabs, rows | "58 of 60 going · 6 waiting" | Scan, remove |
| Empty (no RSVPs) | Share prompt | "No RSVPs yet. Share the link or boost the event." | Copy link |
| Loading | Row skeletons | No text | Wait |
| Error | Panel with retry | "We could not load the list. Check-ins at the door still work." | Retry |
| Offline | Amber banner, cached list, queued changes | "You are offline. Check-ins are saved on this device." | Keep scanning |
| Rate-limited | Bulk removal disabled | "Too many changes. Wait a minute." | Wait |
| Permission-denied | 403 with scope | "You do not have check-in access for this event." | Ask the owner |
| Event full | Cap indicator, waitlist auto-on | "Full. New RSVPs go to the waitlist automatically." | Raise cap |
</TABLE>

### 2.17 `/scan` — Door scanner (c-scan, c-scan-dupe)

**Data shown.** Full-bleed camera viewfinder, a torch toggle, a manual code field, the running count ("59 of 60 checked in"), the last result card, and an offline indicator with queue size. The result card is the only thing that speaks; the viewfinder stays quiet.

**Actions.** Scan continuously, enter a code by hand, toggle the torch, switch event when the organizer runs two doors, view the queue, sync manually.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Viewfinder, count, last result | "Point at the guest's code" — one instruction | Scan |
| Valid scan | Green card, name, time, count | "Maria G. · checked in · 59 of 60" | Scan next |
| Duplicate | Rose card, original time | "Already checked in at 17:41. Entry already used." (REQ-036) | Scan next, view record |
| Invalid payload | Amber card | "This code is not for this event." | Try manual code |
| Out of window | Amber card with window | "Too early. Doors open at 17:00." | Scan later, override with reason |
| Offline | Amber strip, queue count, validation still green | "Offline · validation still works · 14 saved" | Keep scanning |
| Camera denied | Permission card with manual fallback | "Camera is blocked. Enter the 4-digit code instead." | Enter code, open settings |
| Loading (syncing) | Progress row | "Syncing 14 check-ins" | Wait |
| Error (sync failed) | Panel with retry and queue intact | "Sync paused. Nothing was lost — 14 check-ins are saved here." | Retry |
| Permission-denied | 403 before the camera opens | "You need check-in access for this event." | Back |
</TABLE>

### 2.18 `/e/[id]/chat` — Event thread (c-chat)

**Data shown.** Messages oldest-last, author name, time, a muted-by-default banner explaining notifications, slow-mode indicator, organizer controls (delete, slow mode) for scoped roles.

**Actions.** Send text, mute or unmute, mention a person, delete own message, organizer delete and slow mode, report a message.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Thread, composer, mute banner | "Only people going can post. Notifications are off by default." | Post |
| Empty | One line | "No messages yet. Say hello." | Post |
| Loading | Bubble skeletons | No text | Wait |
| Error (send failed) | Message with retry affordance | "Not sent. Tap to retry." | Retry |
| Offline | Composer disabled, queued drafts | "Messages send when you are back online." | Retry |
| Rate-limited (slow mode) | Composer countdown | "Slow mode: one message every 30 seconds." | Wait |
| Permission-denied (not attending) | Read-only thread or gate | "Join the event to post." | RSVP |
</TABLE>

### 2.19 `/ads` — Ads Manager (a-build, a-report)

**Data shown.** Campaign list with status, spend against budget, remaining, and a 7-day sparkline; a create button; a summary report strip. Money is shown in the currency the advertiser paid in, with the platform fee folded into the price, not as a separate surprise line.

**Actions.** Create a campaign, open a campaign, pause, duplicate, view the report summary, apply for allowlist access when not yet approved.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Campaign rows plus totals | "€142.50 spent of €200 · 57.50 left" | Open campaign |
| Empty | Explainer plus builder | "No campaigns yet. Reach people searching your category." | Create |
| Loading | Row skeletons | No text | Wait |
| Error | Panel with retry | "We could not load campaigns. Nothing is spending right now." | Retry |
| Offline | Read-only cached rows | "Spend figures update when you reconnect." | Retry |
| Rate-limited | Create disabled | "Too many campaigns created today." | Wait |
| Permission-denied (not allowlisted) | Application status card | "Advertising needs a quick business check. Usually 2 business days." (REQ-019) | Apply, check status |
</TABLE>

### 2.20 `/ads/[id]` — Campaign detail (a-detail, a-fund, a-broke)

**Data shown.** Status, budget and remaining, daily cap, targeting summary in words ("diving, snorkel · 10 km around Santa Cruz"), creative preview with the AD label, full report (impressions, clicks, verified visits, spend, remaining), frequency caps, and the withdrawal control.

**Actions.** Fund or top up, pause, resume, withdraw unspent budget, edit keywords and radius with re-review notice, download a CSV, duplicate.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Budget card, targeting, report, controls | "200 budget · 142.50 spent · 57.50 available" | Pause, top up |
| Awaiting review | Amber card with clock | "Your creative is in review. Nothing spends until it passes." | Wait, edit |
| Rejected | Rose card with reason code in words | "Rejected: the landing page could not be verified. You can fix and resubmit." | Fix, appeal |
| Budget exhausted | Rose panel, paused state | "Budget used up. Your campaign is paused — no partial charges." | Top up, withdraw |
| Loading | Skeleton report tiles | No text | Wait |
| Error | Panel with retry | "Report unavailable. Your budget is untouched." | Retry |
| Offline | Cached figures with timestamp | "Figures from 12:40." | Retry |
| Rate-limited | Withdraw disabled | "A withdrawal is already processing." | Wait |
| Permission-denied | 404-style neutral | "This campaign is not on this account." | Back |
</TABLE>

### 2.21 `/moderation` — Review queue (m-queue)

**Data shown.** Four queues (classifier flags, community reports, legal takedowns, appeals) with counts, age, severity, city and category filters, oldest-first. Each row shows the SLA clock and whether it is inside or past target.

**Actions.** Open an item, filter, bulk-triage safe categories, escalate, export a queue snapshot.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Queue tabs with counts and clocks | "12 waiting · oldest 46 min · target 4 h" | Open item |
| Empty | "Queue clear" panel with last decision time | "Nothing waiting. Last decision 11:52." | Review log |
| Loading | Row skeletons | No text | Wait |
| Error | Panel with retry | "Queue unavailable. Safety holds remain in place." | Retry |
| Offline | Refuses to run | "Moderation needs a live connection." | Retry |
| Rate-limited | n/a | n/a | n/a |
| Permission-denied | 404 | Deliberately indistinguishable from a missing page | Back |
</TABLE>

### 2.22 `/moderation/[id]` — Item detail and appeal (m-item)

**Data shown.** The content or a redacted preview, the classifier scores with thresholds, the report thread, prior decisions on the same account, the legal notice when the item came from `/legal/notice`, and the appeal thread with its 48-hour clock.

**Actions.** Approve, reject with a reason code, hide from the flagship, add to the blocked list, escalate to legal, reply with a statement of reasons, decide an appeal, reinstate.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Evidence, decision panel, clock | "Illegal-content items never publish; everything else has a clock." | Decide |
| Empty (item withdrawn) | Neutral panel | "The reporter withdrew this notice." | Close |
| Loading | Skeletons | No text | Wait |
| Error | Panel with retry; decision buttons disabled | "We could not save the decision. Nothing changed." | Retry |
| Offline | Blocked | "Decisions need a connection." | Retry |
| Rate-limited | n/a | n/a | n/a |
| Permission-denied (appeal by creator) | Read-only appeal view | "Your appeal is with a reviewer. Decision within 48 hours." | Add evidence |
</TABLE>

### 2.23 `/legal/terms`, `/legal/privacy` — Legal pages (l-terms, l-privacy)

**Data shown.** Versioned, dated, localized long-form text with an anchored table of contents, a plain-language summary at the top of each major section, the free-organizer guarantee verbatim (REQ-055), the fee schedule, and the named respondent. Privacy additionally states what is stored off-chain, what remains on-chain after deletion, and how to exercise GDPR rights.

**Actions.** Read, jump to a section, switch locale, download a PDF, open `/legal/notice`, contact the DPO.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Summary, contents, body | Plain summary first, legal text second | Jump to section |
| Loading | Server-rendered; no skeleton in practice | n/a | n/a |
| Error | Static fallback with contact address | "This page failed to load. The current version is also available as a PDF." | Download PDF |
| Offline | Precached last version with date | "Version of 1 December 2026, saved on your device." | Read |
| Locale missing | English with a notice | "This page is not yet available in German. Showing English." | Switch locale |
</TABLE>

### 2.24 `/legal/notice` — DSA notice intake (m-notice)

**Data shown.** Language selector (ES, EN, DE), reporter identity and contact (optional for anonymous), content URL or ID, category of alleged illegality, free-text reasons, good-faith statement checkbox, evidence upload, and the abuse@ mailbox as an alternative channel (REQ-025). After submission: a tracking ID and the 24-hour acknowledgement promise.

**Actions.** Submit a notice, submit anonymously, attach evidence, receive a tracking ID, check status by ID, read the statement-of-reasons policy.

<TABLE>
| State | On screen | Copy intent | Next action |
| Default | Form in three languages, email alternative | "We acknowledge every notice within 24 hours, in your language." | Submit |
| Empty (no URL) | Field-level guidance | "Paste the link to the event or ad." | Paste link |
| Loading (upload) | Progress per file | "Uploading 2 of 3" | Wait |
| Error (upload failed) | Row error with retry | "That file did not upload. Photos up to 10 MB." | Retry |
| Offline | Submit disabled, draft kept | "Your draft is saved on this device." | Retry |
| Rate-limited | Countdown | "Too many notices from this address. Try again in an hour." | Wait, use email |
| Permission-denied | n/a — intake is open to everyone | n/a | n/a |
| Success | Receipt panel with tracking ID and copy button | "Received. Your reference is MK-DSA-4F21. We reply within 24 hours." | Copy reference |
</TABLE>

### 2.25 `/404` and `/offline` (p-404, p-offline)

<TABLE>
| State | On screen | Copy intent | Next action |
| `404` default | Short line, search field, three nearby events | "This page moved or never existed." — no blame, no error code | Search, go home |
| `404` from a delisted event | Same page plus a reason when lawful | "This event is no longer available." | Find similar |
| `offline` default | Offline badge, cached tickets and next event, retry | "You are offline. Your tickets still open." | Open ticket, retry |
| `offline` first visit | Explainer with what works | "Tickets and saved events work offline. New content needs a connection." | Retry |
</TABLE>

## 3. Flow specifications

### 3.1 Guest RSVP, step by step (REQ-040)

1. The guest taps a link containing a signed token. `/s/[token]` renders server-side with the event card; no session cookie is required and none is created yet.
2. The guest chooses phone or email. The field is prefilled only if the link carries a hint; otherwise it is empty and focused.
3. `POST /v1/guest/verify` sends a 6-digit code with a 10-minute TTL, maximum 5 attempts per code, and shared anti-abuse counters with login (REQ-040 provider note).
4. The guest enters the code. On success the server issues a guest session scoped to that token and that event only.
5. The guest confirms. The RSVP is written with an idempotency key derived from the token and the channel, a ticket is minted with a signed QR payload and a single-use nonce (REQ-034), and the response carries the ticket link.
6. The success panel shows the ticket, an `.ics` download, and one soft nudge to create a full account. The nudge never blocks and is not repeated in the same session.
7. A reminder is sent at T−24 h through the same channel. The guest can open the ticket link at the door without installing anything.

Failure handling: an expired token renders the invalid-token state with a search entry; a failed SMS offers the email channel immediately rather than after a timeout; a duplicate RSVP on the same token returns the existing ticket instead of minting a second one; a full event converts the confirmation into a waitlist join with the same identity.

### 3.2 Paid checkout, step by step (REQ-035, REQ-069, REQ-070)

1. `/e/[id]` shows the price band and "From €12". Tapping a tier opens `/e/[id]/checkout` with the tier preselected.
2. The order summary shows face price, the pass-through card or rail fee, and the total. The refund rule for that tier appears as one sentence directly above the pay button, and the same rule is repeated on the ticket.
3. The buyer enters an email. If a session exists it is prefilled; a guest may pay without creating an account, and the ticket is delivered to that email plus a link.
4. Payment is authorised. The ticket mints only after the funds settle in the event's hold account; the UI says "Payment received" only at that point, never at authorisation.
5. Success renders `/tickets/[id]` with the QR, the amount paid, the refund rule, and wallet buttons.
6. If the organizer cancels, or the event ends with no verified check-ins and no organizer confirmation, every buyer is refunded in full including the platform fee within 7 days (REQ-069); the ticket flips to Refunded and the buyer is notified by email and push.

Money is described as "held until the event finishes", then "released to the organizer". The words escrow, settlement, on-chain and fee-split do not appear on this path.

### 3.3 Door scan and offline validation (REQ-036)

1. `/scan` opens the camera through `getUserMedia` with `BarcodeDetector` where available and a WASM QR decoder as fallback. The manual code field is always visible; camera denial never blocks check-in.
2. On decode, the client verifies the payload signature against an event-scoped public key cached at scan-session start, then checks the nonce against the local used-nonce set, the event id, and the check-in window (start − 30 min to end + 60 min).
3. Outcomes are decided locally first, so a valid guest is never made to wait for the network: valid, duplicate, wrong event, expired, out of window, invalid signature.
4. A valid scan writes a check-in record to IndexedDB with a client-generated idempotency key and shows the green card immediately.
5. Offline, the same local validation runs against the cached key and nonce set. The nonce is added to the local used set at scan time, which is what makes duplicate rejection work without a server. The queue shows a live count.
6. On reconnect the queue replays in order. The server dedupes on the idempotency key and the nonce, so a scan that was also synced from a second device resolves to one attendance record (PRD §9).
7. A duplicate produces the rose card with the original check-in time and never writes a second record. If the first record came from another device and has not synced, the client resolves it on the next sync and downgrades its own optimistic record with a one-line notice.
8. Out-of-window scans are accepted only with an explicit organizer override and are stored as late or unverified, not as verified attendance.

## 4. Component and token rules

### 4.1 Design tokens (canonical)

These are the only colour values a build may use. The storyboards already implement them; a build that introduces a new hex is a review failure.

<TABLE>
| Token | Value | Use |
| `--mk-primary` | `#7565B3` | Epic headers, highlights, map radius circle |
| `--mk-ink` | `#5E4FA3` | Primary buttons, top bars, links, active tabs |
| `--mk-accent` | `#2FA39A` | RSVP and success-adjacent journeys, informational accents |
| `--mk-rose` | `#C2496B` | Moderation, money-out, destructive emphasis |
| `--mk-amber` | `#B97F00` | Waitlist, pending, money-in highlights |
| `--mk-bg` | `#F5F4F8` | App background |
| `--mk-text` | `#2A2833` | Primary text |
| `--mk-muted` | `#6F6C7D` | Secondary text, notes, metadata |
| `--mk-border` | `#E4E2EA` | Cards, fields, dividers |
| `--mk-ok` | `#2E7D5B` | Verified, success text |
| `--mk-warn` | `#A86A00` | Waitlist, pending, offline queue text |
| `--mk-err` | `#BE3B4D` | Full, failed, rejected |
| `--mk-ok-ink` | `#1F6B4A` | Text on the green tint (contrast fix, §6) |
| `--mk-warn-ink` | `#8A5600` | Text on amber tints (contrast fix, §6) |
</TABLE>

Shape: radius `12px` on cards, fields, buttons, map frames, QR frames and banners; pills `999px` for badges; 1 px `--mk-border` on white surfaces; no shadows. Type: system stack (`-apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`), 15 px top bar, 14 px titles and primary buttons, 13 px body and fields, 12 px secondary, 11 px notes. Spacing on a 4 px grid, 8 px between related blocks, 12 px card padding. Phone-first at 390 px with a 640 px and 1024 px breakpoint; desktop is a widened phone, not a different product.

### 4.2 Component states

<TABLE>
| Component | States that must exist | Rule |
| Button primary | default, pressed, focus, loading, disabled | One primary per screen; loading keeps the label and adds a spinner; disabled needs a visible reason nearby |
| Button ghost | default, pressed, focus, disabled | Never the only path to a critical action |
| Badge | neutral, ok, warn, err | Text plus colour; never colour alone; max 2 words |
| Ad slot | served, viewable, empty, blocked | Always carries the AD label; 1 px dashed border; static only; min height reserved to prevent layout shift |
| State box | ok, warn, err, info | Icon plus a heading plus one action; the action names the retry |
| Field | default, focus, filled, error, disabled | Error text sits under the field and is linked by `aria-describedby` |
| Map frame | ready, loading, no tiles, error | Fixed aspect ratio so the page never jumps; attribution always present |
| Ticket QR | ready, used, refunded, expired, offline | White quiet zone of 4 modules; never below 160 px |
| Scan result | valid, duplicate, invalid, out-of-window, offline | One card, one colour, announced by a live region |
| Skeleton | static, reduced-motion | Shimmer only when motion is allowed |
</TABLE>

### 4.3 Hard rules

**Five required fields, hard stop.** No creation form may require more than five fields (REQ-039). A group requires name, category, home area, short description, visibility. An event requires title, place, start time, capacity, price-or-free. Everything else — media, tags beyond the canonical category, tiers, waivers, co-organizers — is optional and offered after publish.

**No crypto vocabulary in the interface.** The user never sees the mechanism. The following substitutions are mandatory in every user-facing string, including error messages, empty states and email.

<TABLE>
| Never in UI | Write instead |
| escrow, locked funds, vault | "held until the event finishes", "released to the organizer" |
| paymaster, gasless, gas fee | "free to confirm", "no fee to RSVP", "one tap" |
| attestation, on-chain, mint, token | "verified attendance", "your ticket", "your record" |
| wallet, seed phrase, private key | "your account"; recovery is "recovery email" |
| USDC, L2, block, transaction hash | the currency the buyer paid in (EUR); reference ids only for support |
| blocklist, hash hit, transparency log | "blocked", "removed everywhere", "public decision log" |
</TABLE>

Builder notes, PRD quotes and `notes` fields on the storyboards keep the mechanism wording on purpose: they are read by the build agent, not by a guest.

**Every failure names the retry.** The pattern is fixed: what happened, what we did about it, what you can do now. "Could not confirm your RSVP. We saved it and will retry automatically. Or retry now." A failure with no next action is a defect. Errors never expose status codes, stack traces, provider names or chain identifiers; support reference ids are allowed.

**One primary action per screen.** Secondary actions are ghost buttons or overflow items. Destructive actions are rose and require confirmation that names the consequence ("Remove Maria from the guest list. She is notified.").

## 5. i18n specification

### 5.1 Locales and codes

Three launch locales (REQ-072): `es-ES` (Spanish, default), `en` (English, fallback), `de` (German). Codes are BCP-47 and are stored and emitted exactly as written; the UI never invents `es` or `en-US`. Regional formatting follows the locale: `es-ES` uses comma decimals and `dd/mm/yyyy`, `de` uses comma decimals and `dd.mm.yyyy`, `en` uses point decimals and `d mmm yyyy`.

### 5.2 URL strategy

Recommended: **path prefix**, `/es/...`, `/en/...`, `/de/...`, with Next.js middleware and a preference cookie used only to choose the redirect target.

- `/` responds `307` to the best match: the `mk_locale` cookie if present, else `Accept-Language`, else `es`.
- Every localized page is self-canonical at its prefixed URL; there is no unprefixed content URL, which prevents duplicate indexing (REQ-047).
- The cookie stores the last explicit choice for 12 months and is honoured on every subsequent bare `/` hit; it never overrides an explicit prefix, so a shared `/de/e/123` link always opens in German.
- Redirects preserve query and hash. API routes, `/auth/callback/*` and the service worker scope stay unprefixed.

A cookie-only strategy was rejected: it makes every page one URL, which breaks shareable localized links, hreflang and SEO-indexed event pages, and it makes caching and CDN correctness dependent on a cookie the edge cannot see.

### 5.3 hreflang

Every page emits `link rel="alternate"` for `es-ES`, `en`, `de` and `x-default`. `x-default` points to `/es/...` because Spanish is the launch default. Each locale has its own sitemap section; the sitemap lists the prefixed URLs only. Event pages for user-generated content are emitted in the language of the event, with `hreflang` still pointing at the three localized wrappers of the same event.

### 5.4 String catalogue format and layout

ICU MessageFormat, one JSON file per locale, namespaced by surface. Backticks in copy are literal; interpolation is `{count}` style.

```
messages/
  es-ES.json
  en.json
  de.json
```

Keys are dotted and stable; the namespace matches the route family so a missing key is traceable to a screen.

```json
{
  "common": { "retry": "Reintentar", "cancel": "Cancelar", "ad_label": "Anuncio" },
  "rsvp": {
    "confirm": "Sí, voy",
    "confirmed": "Confirmado. Tu entrada está lista.",
    "waitlist_position": "Estás en el puesto {position} de {total}",
    "spots_left": "{count, plural, one {Queda # plaza} other {Quedan # plazas}}"
  },
  "checkout": { "refund_rule": "Reembolso completo hasta 48 h antes del inicio." }
}
```

### 5.5 Plurals, numbers, dates, currency

Pluralisation uses ICU categories only: Spanish and English need `one`/`other`; German needs `one`/`other`. No string concatenation for counts. Numbers and currency go through `Intl.NumberFormat` with the active locale and `EUR` for buyer-facing prices; ad budgets display the currency the advertiser was charged in. Dates and times go through `Intl.DateTimeFormat` with the event's IANA zone — launch cities are `Atlantic/Canary`, not `Europe/Madrid` — and always show the zone abbreviation when the viewer's device zone differs. Relative times ("in 2 hours") use `Intl.RelativeTimeFormat` with a numeric fallback beyond seven days.

### 5.6 Fallback chain

Resolution order per key: requested locale → `en` → key identifier. A missing key in production renders the English string and fires `i18n_missing_key` once per key per session; it never renders the raw key to a user and never blocks render. A missing whole namespace falls back the same way. Server-rendered pages resolve locale before first byte so there is no flash of the wrong language.

### 5.7 User-generated content stays untranslated

Event titles, descriptions, group names, chat messages, ad creative and organizer terms are never machine-translated in the MVP (REQ-073). They render in the author's language and are wrapped in an element carrying the correct `lang` attribute so screen readers switch voice and hyphenation stays correct. Search folds accents and matches across languages but does not translate. The interface around the content — labels, dates, buttons, category names — is always localized. Category labels are the exception that proves the rule: they are platform taxonomy, so they are translated (ES primary, EN secondary, DE third) while the slug stays ASCII.

## 6. Accessibility

### 6.1 Conformance target

WCAG 2.1 level AA across all routes, with the map, the scanner and modals treated as the three high-risk surfaces. AA is a release gate: a route with an open AA failure does not ship, and the fix is in the component, not in a per-screen exception.

<TABLE>
| Component | Requirement | Criterion |
| Buttons and links | 44 × 44 px minimum, visible focus ring, accessible name | 2.5.5, 2.4.7 |
| Forms | Label above field, error linked by `aria-describedby`, no placeholder-only labels | 1.3.1, 3.3.2 |
| Badges and status | Text plus colour, never colour alone | 1.4.1 |
| Ad slot | `AD` label readable by screen readers before the creative; no motion | 1.4.5, 2.2.2 |
| Map | Equivalent list of results; tiles are decorative | 1.1.1, 2.1.1 |
| Scanner | Result announced in a live region; manual code entry always available | 4.1.3, 2.1.1 |
| Modals | Focus trapped, Esc closes, focus returns to trigger | 2.4.3, 2.1.2 |
| Toasts | `aria-live="polite"`, dismissible, never the only carrier of an error | 4.1.3 |
| Tables and lists | Real semantics; header cells where tabular | 1.3.1 |
</TABLE>

### 6.2 Contrast pairs

Measured on the canonical tokens. Ratios are computed, not estimated.

<TABLE>
| Pair | Ratio | Verdict |
| Ink `#5E4FA3` on white | 6.72:1 | AA text, AA large, AAA large |
| White on ink `#5E4FA3` | 6.72:1 | Primary button passes |
| Text `#2A2833` on bg `#F5F4F8` | 13.23:1 | AAA |
| Muted `#6F6C7D` on white | 5.10:1 | AA text |
| Muted `#6F6C7D` on bg `#F5F4F8` | 4.66:1 | AA text, minimal margin |
| Primary `#7565B3` on white | 4.92:1 | AA text; do not use below 14 px |
| Ink on badge tint `#ECE9F7` | 5.62:1 | AA text |
| Error `#BE3B4D` on rose tint `#FBE7EA` | 4.52:1 | AA text, minimal margin |
| OK `#2E7D5B` on green tint `#E2F2EA` | 4.31:1 | Fails AA text; use `#1F6B4A` (5.56:1) |
| Warn `#A86A00` on amber tint `#FFF0D6` | 3.95:1 | Fails AA text; use `#8A5600` (5.48:1) |
| Amber `#B97F00` on ad tint `#FFF8E6` | 3.25:1 | Non-text only; labels use ink or `#8A5600` |
| Teal `#2FA39A` on white | 3.08:1 | Non-text decoration only, never body text |
</TABLE>

The two failures are token-level, not screen-level: the build uses `--mk-ok-ink` and `--mk-warn-ink` for text inside tinted boxes and badges, keeping the tinted backgrounds identical. The storyboards keep the original tint text because they illustrate layout, not production colour; the divergence is recorded here so it is not mistaken for drift.

### 6.3 Focus order

Focus follows the visual order of the DOM, which is: skip link, top bar and locale switcher, primary navigation, page heading, primary content, primary action, secondary actions, footer. Screens that break the pattern are named here so they are not improvised: on `/e/[id]` the primary action (RSVP) receives focus after the description, not before the map; on `/scan` focus starts on the manual code field, not the camera; on `/tickets/[id]` focus starts on the QR container with an accessible name that includes the code, so a screen-reader user can read the code aloud to staff.

### 6.4 Map, scanner and modals

**Map.** The Leaflet canvas is `aria-hidden="true"`; the accessible equivalent is the result list, reachable by a "List view" toggle that is always present and never hidden behind the map. Pins exist as list items with title, time, distance and a link. Keyboard panning is available only when the map has explicit focus and is announced ("Map. Arrow keys pan. Press L for list view."), so arrow keys never hijack page scroll. Zoom controls are real buttons with names, not icons in a canvas.

**Scanner.** The video element is decorative; the result card is the interface. Results are announced through `role="status"` (valid) and `role="alert"` (duplicate, invalid), with a short sentence rather than a beep alone. Haptic and audio feedback are optional and respect the silent switch. The manual code field is first in the tab order and works without the camera. The viewfinder never traps focus and never opens a permission dialog on page load — it opens on an explicit "Start scanning" button.

**Modals.** Every modal is `role="dialog"` with `aria-modal="true"` and `aria-labelledby` pointing at its title. Focus moves to the first interactive element (or the dialog itself when the content is text), is trapped inside, and returns to the invoking control on close. Escape and the backdrop both close, except for the destructive confirmation, where the backdrop is inert. Background scroll is locked. Native `<dialog>` is preferred; a custom implementation must reproduce all of the above.

### 6.5 Motion and reduced motion

`prefers-reduced-motion: reduce` disables skeleton shimmer, sheet slide-ins, map fly-to animations (`fadeAnimation: false`, instant `setView`), auto-advancing carousels and any confetti or pulse. Transitions become opacity-only at 100 ms or less. Nothing loops. The preference is read at runtime and re-read on change; it is never cached into the user profile.

## 7. PWA specification

### 7.1 Manifest

`/manifest.webmanifest`, served with `Content-Type: application/manifest+json`, `id: "/"`, `scope: "/"`, `start_url: "/?source=pwa"`.

<TABLE>
| Field | Value |
| `name` | `Meetup Killer` |
| `short_name` | `MeetupKiller` |
| `description` | `Find events near you, RSVP in one tap, keep your tickets offline.` |
| `display` / `display_override` | `standalone` / `["standalone", "minimal-ui"]` |
| `background_color` / `theme_color` | `#F5F4F8` / `#5E4FA3` |
| `orientation` | `portrait-primary` |
| `lang` / `dir` | `es-ES` / `ltr` |
| `categories` | `["social", "events", "lifestyle"]` |
| `prefer_related_applications` | `false` |
| `shortcuts` | Scan tickets → `/scan`, My tickets → `/tickets`, Alerts → `/alerts` |
</TABLE>

The default manifest is Spanish because the default locale is Spanish; the manifest link is rewritten per locale (`/en/manifest.webmanifest`) so an English install shows English strings. Staff routes are not listed in shortcuts.

### 7.2 Icon set

`192×192` and `512×512` PNG any-purpose, plus `192` and `512` maskable with the mark inside a 20% safe zone (the ink square, not the full logo). Provide `48`, `72`, `96`, `128`, `144`, `256`, `384` for older Android launchers, `apple-touch-icon` at `180×180` with an opaque background (iOS does not support transparency), and a monochrome SVG for the notification badge. The icon mark is the purple rounded square with the white pin glyph; the maskable variant drops the border radius.

### 7.3 Service worker caching by route

The worker is built with Workbox. Precache: the shell, the offline page, the manifest, the icon set and the locale JSON for the active locale only.

<TABLE>
| Route | Strategy | Cache | Runtime rule |
| `/` and `/e/[id]` | Network-first, 3 s timeout then cache | `mk-pages-v1` | Max 40 entries, 7-day expiry; stale response gets the "saved at" banner |
| `/tickets`, `/tickets/[id]` | Cache-first, revalidate in background | `mk-tickets-v1` | Never evicted by size; refreshed on every online visit; includes QR payload and event detail |
| `/s/[token]` | Network-only | — | Guest RSVP must never be served stale; falls back to `/offline` |
| `/scan` | Precache shell, network-only data | `mk-shell-v1` | Key material and nonce set cached per scan session, not per page |
| `/me`, `/alerts`, `/ads`, `/moderation` | Network-only | — | Personal and money surfaces never cached; fall back to `/offline` |
| `/legal/*` | Stale-while-revalidate, 30 days | `mk-legal-v1` | Last version readable offline with its date |
| Static assets | Cache-first, content-hashed | `mk-static-v1` | Immutable, 1 year |
| API `GET /v1/events/*`, `/v1/search` | Network-first, 5 s timeout | `mk-api-v1` | Only public discovery payloads; never authenticated responses |
| API writes | Background sync queue | IndexedDB | Idempotency key per write, 24 h retention, ordered replay |
</TABLE>

Authenticated API responses are never written to the Cache API. The ticket cache is keyed by ticket id and user id and is cleared on sign-out.

### 7.4 Offline fallback

`/offline` is precached at install and is the navigation fallback for any uncached document. It shows: an offline badge, the next upcoming ticket with a working QR link, the next event, a "Try again" button, and one line explaining what works offline. `navigationPreload` is enabled so a slow network is not mistaken for an offline one. A `503`-style offline response is never shown for an API call that the UI can render from cache.

### 7.5 Push subscription (VAPID)

1. The service worker registers on first load, but permission is requested only after a value moment: the first RSVP confirmation, or the first alert creation. Never on first visit.
2. The client checks support: `'serviceWorker' in navigator && 'PushManager' in window`. On iOS Safari before 16.4 this is false and the UI falls back to email and SMS alerts.
3. On iOS 16.4+ web push exists **only** in a home-screen web app. The client detects standalone with `matchMedia('(display-mode: standalone)')` or `navigator.standalone`. If not installed, the push row is replaced by an "Add to Home Screen" sheet: Share icon → "Add to Home Screen" → open from the icon, with a screenshot of the share sheet. The sheet is shown at most twice, never blocking.
4. On permission grant, `pushManager.subscribe({ userVisibleOnly: true, applicationServerKey: <VAPID public key> })` produces the subscription; `POST /v1/push/subscribe` stores endpoint, `p256dh`, `auth`, locale, timezone and platform.
5. Permission denial is respected permanently: the row becomes "Push is off for this browser. Email still works." with a link to browser settings, and never re-prompts.
6. Key rotation: subscriptions are re-registered when `applicationServerKey` changes; a `410 Gone` from the push service deletes the subscription server-side.
7. All push payloads carry a `url` that deep-links to the relevant screen and are localized to the subscriber's locale.

### 7.6 Install prompt timing

No install prompt on first visit, on the discovery screen, or during checkout. The custom prompt appears once the user has completed one meaningful action (RSVP confirmed, ticket opened, or alert created), as a dismissible bottom sheet after the success state has been read — never on top of it. Rules: at most once per 30 days; a dismissal suppresses it for 90 days; if the app is already installed, the prompt never renders; `beforeinstallprompt` is captured and deferred, never called on load. On iOS the sheet teaches the Share-sheet path instead of pretending a native prompt exists.

## 8. Analytics events

### 8.1 Envelope and naming

Every event is `snake_case`, `object_action`, fired client-side through one wrapper with `{ event, ts, session_id, user_key (hashed), locale, route, screen_id, app_version, platform }`. No event carries an email, phone, name, precise coordinates or ticket payload. Event names are stable; properties are additive only.

<TABLE>
| Event | Fires when | Key properties |
| `discovery_view` | Discovery renders | `surface` (map/list), `radius_km`, `category`, `result_count`, `has_location` |
| `search_submitted` | Keyword or filter applied | `query_length`, `category`, `date_range`, `result_count` |
| `event_card_tap` | A result is opened | `event_id`, `position`, `surface`, `is_ad_slot_above` |
| `event_view` | Event detail renders | `event_id`, `ticketed`, `price_band`, `source_type` (native/aggregated) |
| `rsvp_started` | RSVP tapped | `event_id`, `path` (member/guest), `waitlisted` |
| `rsvp_confirmed` | RSVP persisted | `event_id`, `latency_ms`, `queued`, `waitlist_position` |
| `rsvp_cancelled` | RSVP cancelled | `event_id`, `hours_before_start` |
| `guest_link_viewed` | `/s/[token]` renders | `event_id`, `channel` (sms/email/unknown), `logged_in` |
| `guest_otp_requested` / `guest_otp_verified` | Code sent / accepted | `channel`, `attempts`, `provider` |
| `guest_rsvp_confirmed` | Guest RSVP persisted | `event_id`, `seconds_since_view`, `channel` |
| `guest_upgrade_shown` / `guest_upgrade_done` | Upgrade nudge | `event_id`, `result` |
| `calendar_added` | `.ics` downloaded | `event_id`, `surface` |
| `checkout_started` | Checkout renders | `event_id`, `tier_id`, `face_price`, `fee_amount`, `currency` |
| `refund_rule_viewed` | Rule scrolled into view | `event_id`, `tier_id`, `rule_code` |
| `checkout_paid` / `checkout_failed` | Payment settles / fails | `event_id`, `amount`, `currency`, `reason_code`, `latency_ms` |
| `ticket_viewed` | Ticket detail renders | `ticket_id`, `offline`, `source` (wallet/link/email) |
| `wallet_pass_added` | Apple or Google pass | `ticket_id`, `kind` |
| `scan_session_started` | Scanner opens | `event_id`, `offline`, `camera_granted` |
| `scan_result` | Every decode outcome | `event_id`, `result` (valid/duplicate/invalid/expired/out_of_window), `latency_ms`, `offline` |
| `scan_queue_flushed` | Offline queue syncs | `event_id`, `count`, `lag_s`, `conflicts` |
| `waitlist_joined` / `waitlist_promoted` | Waitlist transitions | `event_id`, `position`, `hold_minutes` |
| `alert_created` | Rule saved | `keyword`, `radius_km`, `category`, `channels` |
| `alert_delivered` | Push or email sent | `alert_id`, `channel`, `lag_s` |
| `alert_unsubscribed` | Rule removed | `alert_id`, `age_days` |
| `ad_impression` | Banner rendered | `campaign_id`, `slot` (list/detail), `position`, `viewable`, `billed` |
| `ad_click` | Banner tapped | `campaign_id`, `slot`, `dedupe_window_min` |
| `campaign_created` / `campaign_funded` | Builder submit / funds locked | `budget`, `currency`, `keywords`, `radius_km` |
| `campaign_paused` / `campaign_withdrawn` | Status change | `campaign_id`, `amount_withdrawn`, `spend_to_date` |
| `report_submitted` | Report sent | `target_type`, `reason`, `has_evidence`, `ack_ms` |
| `legal_notice_submitted` | DSA form sent | `language`, `anonymous`, `category`, `tracking_issued` |
| `moderation_decision` | Reviewer decides | `queue`, `action`, `reason_code`, `age_minutes` |
| `auth_started` / `auth_completed` | Sign-in | `method` (email/google/apple), `latency_ms` |
| `pwa_installed` | App installed | `platform`, `entry_route`, `days_since_first_visit` |
| `push_permission` | Prompt answered | `result`, `platform`, `installed` |
| `offline_view` | `/offline` or cached render | `route`, `cache_age_s` |
| `error_shown` | Any error state | `route`, `code`, `retry_offered`, `was_queued` |
</TABLE>

### 8.2 Mapping to PRD §10

**Guest RSVP funnel (REQ-040, §10 instrumentation).** `guest_link_viewed` → `guest_otp_requested` → `guest_otp_verified` → `guest_rsvp_confirmed`, with `guest_upgrade_shown`/`done` as the downstream pair. Conversion is `guest_rsvp_confirmed / guest_link_viewed`, segmented by channel, locale and whether the viewer was signed in.

**RSVP to check-in (no-show loop, REQ-023/036).** Join `rsvp_confirmed` with `scan_result{result=valid}` per hashed user key and event within the check-in window. No-show rate is the complement over events whose end time has passed. Scans tagged `offline` count as valid once `scan_queue_flushed` confirms them, and the flush event records any conflicts so the metric is not inflated by optimistic local records.

**Ad impressions, clicks and viewability (REQ-017/020).** `ad_impression` fires on render with `viewable` decided by the IntersectionObserver rule (≥50% of banner pixels for ≥1 continuous second). `billed` is true only for viewable impressions; non-viewable renders log `viewable:false, billed:false` and never debit. `ad_click` dedupes per user per campaign per 30 minutes. Attribution joins a billed impression or countable click to an RSVP and a valid scan inside the 7- and 14-day windows defined in REQ-020, exported only as counts.

**Alert subscription (REQ-044).** `alert_created` per rule, `alert_delivered` with lag, `alert_unsubscribed` with rule age, giving subscription rate, delivery latency against the 15-minute promise, and 7-day retention per rule.

**PWA gates (§7.2).** `pwa_installed` and `push_permission` supply install rate and opt-in by platform; `scan_result.latency_ms` supplies the door-scan p95; `ticket_viewed{offline:true}` counts offline renders.

## 9. Storyboard delta

### 9.1 ux-01 Participant

Ten frames became fifteen. Added `p-login` (`/login`, shared entry), `p-checkout` (`/e/[id]/checkout`, with the fee line, the refund rule above the pay button and the "not charged if the tier sells out" state), `p-ticket` (`/tickets/[id]`, QR plus code plus refund line), `p-offline` (`/offline`) and `p-404` (`/404`). `p-detail` copy changed from "gasless confirm" to "one tap to confirm" so no crypto vocabulary reaches a guest. Every title now carries its route, and the waitlist state on `p-full` gained the hold duration so the promise is concrete.

### 9.2 ux-02 Creator

Nine frames became fourteen. Added `c-group-home` (`/g/[id]`), `c-settings` (`/g/[id]/settings`, co-organizer scopes per REQ-014), `c-members` (`/g/[id]/members`, roster plus CSV export per REQ-045/046), `c-scan-dupe` (`/scan`, duplicate rejected while offline, which is the state that proves offline validation works) and `c-chat` (`/e/[id]/chat`). The tiers frame dropped "escrow" from its title and body: the payout is now described as "funds release after the event minus the 1 percent share", with the escrow mechanism kept in the frame note for builders.

### 9.3 ux-03 Ads, trust and me

Eight frames became fifteen. Added `a-detail` (`/ads/[id]`), `m-item` (`/moderation/[id]`, decision plus 48-hour appeal clock), `m-notice` (`/legal/notice`, DSA intake with the 24-hour receipt), `l-terms`, `l-privacy`, `u-settings` and `u-wallet`. Money copy moved from USDC and "on-chain escrow" to "€200 charged once at launch, includes the 5 percent platform fee", with the funding mechanism retained in the notes. "HASH HIT" became "BLOCKED IMAGE" and the report copy now says "blocked everywhere" instead of describing the signed blocklist.

### 9.4 Flow notes and design guide

`flows-01/02/03.md` each gained a frame list table at the top mapping screen id, route, title and epic, so the notes and the boards can be diffed mechanically. `design-guide.html` gained the route inventory, the state-matrix rule, the i18n rule, the accessibility section with measured contrast pairs, and the analytics event list, while keeping its links to the PRD and the three boards.
