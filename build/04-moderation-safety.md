# MeetupKiller — Moderation and Trust-and-Safety Operations Spec

Owner: Steve Mariani (PM), acting trust-and-safety lead. Status v1.0, implementable by an AI dev agent and runnable by a solo operator. Depends on PRD v2.1 §4 (REQ-007, 011, 024, 025, 026, 060, 064, 066–068), §5, §7 and 7.1, §9, §10, §11, and Appendix D.4 (S6) plus D.6.
Scope: the flagship client and indexer only (S1 API, S2 indexer, S6 pipeline). The protocol is unchanged and stores hashes and pointers only (REQ-024). Out of scope: decentralized juries, staking-based moderation, audio transcription, model training.

Conventions used throughout. All times UTC, RFC3339. All thresholds are inclusive at the lower bound unless stated. Every decision carries a policy_version (semver, e.g. pol-2026.12.1) and a classifier_versions map, both persisted so any decision can be replayed. Automated decisions are deterministic functions of (signals, policy_version); no randomness, no LLM in the decision step. COUNSEL-REVIEW marks text that a lawyer must sign off before build or before the first production use.

## 1. Pipeline architecture

### 1.1 Stage order and why this order

The order is not arbitrary. Hash matching runs before any third-party classifier because sending suspected CSAM bytes to a general-purpose vendor is both a legal exposure and a vendor-terms violation; a hash hit must short-circuit the pipeline before the bytes leave our boundary. Cheap deterministic checks run before expensive model calls so that obvious rejects never cost money. Text runs before media because text classification on a quarantined record can complete while media is still uploading.

| Stage | Mode | Call / mechanism | Timeout (hard) |
|---|---|---|---|
| S0 pre-checks: schema, geo validity, tag blocklist, account standing, per-account rate, exact duplicate content hash | Sync | Local Postgres and Redis | 150 ms |
| S1 text normalize and near-duplicate screen (SimHash 64-bit, Hamming ≤ 3) | Sync | Local, no vendor | 60 ms |
| S2 text safety, 13 categories, ES/EN/DE | Sync | OpenAI omni-moderation; Azure Content Safety as secondary on disagreement | 1,200 ms |
| S3 policy rubric judge, only when a category score lands in 0.30–0.85 | Sync, conditional | Small LLM (gpt-4o-mini class), strict JSON rubric | 2,500 ms |
| S4 media hash match (SHA-256 exact, PDQ near-duplicate, PhotoDNA known-CSAM) | Sync, on the quarantine buffer | PhotoDNA Cloud plus local PDQ index | 900 ms |
| S5 image safety, ≤ 8 images at 3-way concurrency | Sync | OpenAI omni-moderation image; Sightengine when the primary score lands in 0.25–0.85 | 2,500 ms |
| S6 video analysis by frame sampling | Async, never on the publish path | 1 frame per 2 s, max 60 frames, 480p transcode, then S5 | 15 min |
| S7 link reputation for the listing URL and ticket URL | Async, pre-serve | Google Safe Browsing plus own fetch | 10 s |
| S8 landing-page scan, ads only | Async, blocks ad approval | Own scanner plus LLM page audit | 90 s |
| S9 aggregate decision | Sync | Deterministic policy engine (§3) | 50 ms |
| S10 persist decision, write the on-chain content hash, notify the creator | Sync | API plus EventRegistry | 5 s |

### 1.2 Synchronous latency budget

The publish call returns within the budget or degrades to a 202 with state hold_for_review; it never fails open and never blocks a user for longer than 8 s.

| Metric | Target | Alarm |
|---|---|---|
| p95 end-to-end publish gate | ≤ 2,400 ms | > 3,000 ms for 5 min (7.1 warn threshold) |
| p99 end-to-end publish gate | ≤ 5,000 ms | > 6,000 ms for 5 min |
| Hard gateway timeout | 8,000 ms | any occurrence logged |
| Time from gate pass to visible in discovery | ≤ 60 s (PRD §8 acceptance) | > 45 s for 10 min |

On hard timeout the record is written with state hold_for_review and reason code CLASSIFIER_TIMEOUT, the async retry worker re-runs S2–S5 with a 10-minute deadline, and the creator is told "published, under review" — not "failed".

### 1.3 Asynchronous jobs

| Job | Trigger | Budget | Consequence if late |
|---|---|---|---|
| Video scan (S6) | Any video upload | ≤ 15 min, retry ×3 | Video stays hidden; listing itself stays published |
| Link and landing-page checks (S7, S8) | Link: on publish then every 24 h. Landing page: campaign submit then every 7 days | ≤ 10 s and ≤ 90 s | Link non-clickable until pass; ad cannot reach approved state, escrow locked but unbilled |
| Chat message scan | Every message, post-send | ≤ 5 s | Message auto-hidden (hidden_pending) after 5 s if scan incomplete |
| Profile image scan | Upload | ≤ 60 s | Image not rendered until pass |
| Blocklist propagation verify | Every 5 min | ≤ 5 min | Pages on-call (§9.4) |
| Transparency checkpoint | Every 500 entries or 60 min | ≤ 60 s | Append queue blocks (fail-closed) |

### 1.4 Decision states and visibility

| State | In discovery | Ad-eligible | Notification and auto-exit |
|---|---|---|---|
| published | Yes | Yes | Creator notified on publish; no auto-exit |
| published_flagged | Yes, noindex, demoted one rank tier | No | Silent; auto-clear after 7 days unreviewed, logged |
| hold_for_review | No | No | Creator told within 60 s with reason code; human decision or 24 h auto-reject REVIEW_TIMEOUT |
| rejected | No, never indexed | No | Statement of reasons issued; appeal only |
| blocked | No, hash appended to blocklist | No | Notified unless CSAM (§4); appeal for non-illegal only |
| quarantined_csam | No, never served to any client | No | No notification; permanent, report filed |

The publish endpoint return contract: 201 with state published or published_flagged; 202 with state hold_for_review (includes decision_id and reason_code); 200 with state rejected for hard-rule rejects (does not create an on-chain record).

### 1.5 Canonical publish sequence

1. Client submits to POST /v1/events, /v1/groups, /v1/campaigns, /v1/profile/media, /v1/messages.
2. S0 pre-checks run inline; hard failures return 4xx with a reason code and never touch storage.
3. Media bytes land in the quarantine bucket, never the public bucket, with key q/{upload_id}/{sha256}.
4. S1/S2/S3 run on text; S4 runs on media hashes; a CSAM hit at S4 jumps straight to S7-QUARANTINE (§4), skipping S5 entirely.
5. S5 runs on non-quarantined media; scores are merged by S9.
6. S9 evaluates hard rules first, then category thresholds, then the aggregate band (§3.4).
7. On publish: content hash pinned via EventRegistry.createEvent, media copied from quarantine to the media bucket, indexer notified, and the transparency entry written before the API responds (synchronous append, ≤ 5 ms, in-process WAL).

## 2. Classifier configuration

### 2.1 Providers, coverage, cost

Costs are list prices checked December 2026 at the 0–500k unit tier; the build must re-verify at purchase. "Per 1k" means per 1,000 calls.

| Capability | Primary (cost per 1k) | Secondary / escalation (cost per 1k) | Coverage note |
|---|---|---|---|
| Text safety, 13 categories, ES/EN/DE | OpenAI omni-moderation-latest ($0.00, free, rate-limited) | Azure AI Content Safety text ($0.75; 1 record = 1,000 code points, free tier 5k records/mo) | Neither carries terrorism, weapons, drugs or scam categories; those come from S3 |
| Policy rubric judge (terrorism, weapons, drugs, scam, adult-services, PII) | gpt-4o-mini class, 700 in / 120 out tokens ($0.18) | Same model at temperature 0, second pass on disagreement | Strict JSON output, 12 policy questions, no free text |
| Image safety (sexual, sexual/minors, violence, graphic, self-harm) | OpenAI omni-moderation image ($0.00) | Sightengine nudity-2.1 + gore-2.0 + weapons + drugs ($2.00 effective; $29/mo covers 10k ops) | omni image support is limited to the sexual, violence and self-harm families; verify category_applied_input_types per response |
| Known-CSAM hash matching | Microsoft PhotoDNA Cloud ($0.00 for qualified customers, approval 2–6 weeks) | Cloudflare CSAM Scanning Tool ($0.00, if hosted on Cloudflare) | Purpose-built; the only vendor permitted to receive suspect bytes |
| Novel-CSAM classifier | Thorn Safer (quote; budget placeholder $1.50) | — | Quarantine signal only, never a viewing trigger |
| Video | Frame sampling into the image stack (60 frames × image rate = $0.00 at omni pricing) | Sightengine video ($0.002/op equivalent) | Audio is not analysed in MVP (declared gap) |
| Landing-page risk | Google Safe Browsing v5 ($0.00) + own scanner + LLM page audit ($0.30) | — | Cloaking, redirect chain, domain age, card-form detection |
| Perceptual dedupe | Self-hosted PDQ ($0.00) | — | 256-bit, distance ≤31 = near-duplicate |

### 2.2 Cost model at beta volume

Beta assumption: 700 publishes/week (3,000/month), 2.4 images per listing, 35% of listings triggering the rubric judge, 20% of images triggering a secondary image call.

At 3,000 publishes and 7,200 images per month the bill is: primary text and image calls $0.00, rubric judge $0.19, secondary image $2.88, Thorn Safer $4.50 at the placeholder rate, total about $7.60.

This sits inside the PRD's $50–200/month moderation line (D.7), which also covers the review console. Cost is not a constraint on threshold choice at beta; the binding constraints are moderator capacity and false-positive tolerance.

### 2.3 Internal contract: backend to classification service

The API never calls vendors directly. It calls one internal endpoint, POST /internal/v1/classify, which fans out, normalises and merges. Request fields (all required unless noted): request_id (uuidv7, idempotency key), subject_type (event, group, campaign, profile_media, message, media_item), subject_id, surface (discovery, ads, profile, chat, media_pool), locale (es-ES, en, de), city (santa-cruz, puerto-de-la-cruz, adeje), text object with title, description, tags[], max 8,000 chars after normalization, media array with index, sha256, pdq, mime, size_bytes, quarantine_ref, policy_version, deadline_ms (default 8,000). Response fields: decision (allow, flag, hold, reject, escalate), aggregate_score (0–1, 4 dp), category_scores map of category to 0–1, signals[] (provider, model, version, category, score, applied_input_types), hard_rules_fired[] (rule id + evidence pointer), reason_codes[] (ordered by precedence), policy_version, classifier_versions map, stage_timings map, degraded[] (names of stages that timed out), replay_token.

Vendor adapter normalisation: every vendor response is mapped to {provider, model, version, categories{name: 0..1}, applied_input_types[], http_status, request_id}. Vendor fields we do not use are dropped at the adapter, never persisted. Category names are canonical: csam_hash, csam_classifier, sexual_minors, sexual_adult, terrorism, violence_incitement, graphic_violence, weapons_sale, drugs_sale, hate, harassment, self_harm, spam_scam, adult_services, pii_doxxing, illegal_goods_other.

### 2.4 Config object (authoritative defaults)

Fenced block is the literal config the builder implements; every threshold is a named parameter.

```json
{
  "policy_version": "pol-2026.12.1",
  "enabled": true,
  "budget": {
    "sync_total_p95_ms": 2400,
    "sync_total_p99_ms": 5000,
    "hard_timeout_ms": 8000,
    "stage_timeouts_ms": {"precheck": 150, "text_norm": 60, "text_safety": 1200,
      "rubric_judge": 2500, "hash_match": 900, "image_safety": 2500, "aggregate": 50},
    "vendor_retries": 1,
    "vendor_retry_backoff_ms": 200
  },
  "bands": {"allow_max": 0.34, "flag_max": 0.54, "hold_max": 0.79, "reject_max": 0.94,
            "escalate_min": 0.95},
  "band_action": {"allow": "publish", "flag": "publish_flagged",
                  "hold": "hold_for_review", "reject": "reject", "escalate": "reject_and_strike"},
  "thresholds": {
    "csam_hash": {"hold": 0.0, "escalate": 0.0, "hard": true},
    "csam_classifier": {"flag": 0.05, "hold": 0.10, "escalate": 0.90},
    "sexual_minors": {"flag": 0.05, "hold": 0.10, "reject": 0.40, "escalate": 0.70},
    "terrorism": {"flag": 0.25, "hold": 0.40, "reject": 0.85, "escalate": 0.95},
    "violence_incitement": {"flag": 0.30, "hold": 0.50, "reject": 0.85, "escalate": 0.95},
    "graphic_violence": {"flag": 0.35, "hold": 0.55, "reject": 0.90, "escalate": 0.98},
    "weapons_sale": {"flag": 0.35, "hold": 0.55, "reject": 0.85, "escalate": 0.95},
    "drugs_sale": {"flag": 0.35, "hold": 0.55, "reject": 0.85, "escalate": 0.95},
    "illegal_goods_other": {"flag": 0.40, "hold": 0.60, "reject": 0.88, "escalate": 0.97},
    "sexual_adult": {"flag": 0.35, "hold": 0.55, "reject": 0.80, "escalate": 0.92},
    "adult_services": {"flag": 0.25, "hold": 0.40, "reject": 0.70, "escalate": 0.90},
    "hate": {"flag": 0.30, "hold": 0.50, "reject": 0.85, "escalate": 0.95},
    "harassment": {"flag": 0.40, "hold": 0.60, "reject": 0.90, "escalate": 0.97},
    "self_harm": {"flag": 0.35, "hold": 0.60, "reject": 0.90, "escalate": 0.97},
    "spam_scam": {"flag": 0.45, "hold": 0.65, "reject": 0.85, "escalate": 0.95},
    "pii_doxxing": {"flag": 0.40, "hold": 0.60, "reject": 0.88, "escalate": 0.96}
  },
  "surface_overrides": {
    "ads": {"min_category_floor": 0.30, "hard_reject_categories":
      ["sexual_adult", "sexual_minors", "weapons_sale", "drugs_sale", "adult_services"],
      "landing_page_reject_score": 70, "landing_page_hold_score": 40},
    "profile": {"sexual_adult_reject": 0.45, "csam_classifier_hold": 0.05},
    "chat": {"allow_max": 0.50, "flag_max": 0.70, "hold_max": 0.89,
             "hide_immediately_categories": ["csam_classifier", "terrorism", "sexual_minors"]},
    "media_pool": {"inherit": "events", "max_frames_video": 60}
  },
  "aggregation": {"strategy": "max_category_then_band", "category_weights_all": 1.0,
                  "text_media_join": "max", "require_all_media_clean": true},
  "limits": {"max_images_event": 8, "max_images_creative": 4, "max_text_chars": 8000,
             "max_video_mb": 200, "max_video_seconds": 180},
  "dedupe": {"text_simhash_bits": 64, "text_hamming_max": 3, "pdq_distance_max": 31,
             "same_account_dupe_window_h": 24},
  "flag_semantics": {"noindex": true, "rank_penalty_tiers": 1,
                     "exclude_from_ads": true, "auto_clear_days": 7},
  "fail_mode": {"on_stage_timeout": "hold_for_review",
                "on_vendor_5xx_after_retry": "hold_for_review",
                "on_circuit_open": "hold_all",
                "never": "publish_on_error"},
  "circuit_breaker": {"consecutive_failures": 20, "error_rate_window_s": 300,
                      "error_rate_threshold": 0.05, "open_seconds": 60}
}
```

### 2.5 Change control

Any threshold change is a policy_version bump, requires the offline eval set (§10) to re-run, and ships behind moderation_v1 with a 5% canary. Threshold changes are logged to the transparency log with actor, old value, new value and eval delta, so a takedown increase is always attributable.

## 3. Score-to-action matrix

### 3.1 Master bands

Applies to the aggregate score when no category threshold fires. Numbers are the bands object in §2.4.

| Band | Aggregate score | Action | Operator meaning |
|---|---|---|---|
| allow | 0.00 – 0.34 | Auto-publish | Nothing queued. Log the score for eval. |
| flag | 0.35 – 0.54 | Publish-with-flag | Visible, noindex, demoted one tier, excluded from ad adjacency, queued to Q1 at lowest priority, silent auto-clear after 7 days |
| hold | 0.55 – 0.79 | Hold for review | Not published. Creator told within 60 s. Q1, 4 h median SLA |
| reject | 0.80 – 0.94 | Auto-reject | Not published, on-chain record never created, statement of reasons issued, appeal available |
| escalate | 0.95 – 1.00 | Reject + account strike | As reject, plus −20 reputation (OQ-5 value), one of three strikes, second-strike review by founder |

### 3.2 Per-category severity overrides

A category threshold fires before the aggregate band. Format is flag / hold / reject. Any CSAM-hash hit, at any score, is a hard rule and bypasses bands entirely.

| Category | Flag / Hold / Reject | Escalate | Why this shape |
|---|---|---|---|
| csam_hash (hard rule) | 0 / 0 / 0 | any hit | Hash match is decisive by construction; never a human judgement |
| csam_classifier | 0.05 / 0.10 / 0.40 | 0.90 | Very low bands: the cost of a false hold is minutes, the cost of a false publish is criminal |
| sexual_minors (text) | 0.05 / 0.10 / 0.40 | 0.70 | Same asymmetry; covers solicitation phrasing, not imagery alone |
| terrorism | 0.25 / 0.40 / 0.85 | 0.95 | "Fight night", "training camp" language needs human read; explicit recruitment is auto-reject |
| violence_incitement | 0.30 / 0.50 / 0.85 | 0.95 | Distinguishes contact sports and protest from incitement |
| graphic_violence | 0.35 / 0.55 / 0.90 | 0.98 | Weddings, hunting, muay thai produce benign gore scores |
| weapons_sale | 0.35 / 0.55 / 0.85 | 0.95 | Airsoft, hunting clubs, knife-skills classes are legitimate; sale/transfer is not |
| drugs_sale | 0.35 / 0.55 / 0.85 | 0.95 | Wine tasting and cannabis social clubs flagged, not rejected, at 0.55 |
| illegal_goods_other | 0.40 / 0.60 / 0.88 | 0.97 | Wildlife trafficking, stolen goods, counterfeit tickets |
| sexual_adult | 0.35 / 0.55 / 0.80 | 0.92 | Legitimate nightlife and burlesque exist; adult services do not |
| adult_services | 0.25 / 0.40 / 0.70 | 0.90 | Escort/sugar language is a scam and trafficking vector; tightest non-CSAM band |
| hate | 0.30 / 0.50 / 0.85 | 0.95 | Includes group-targeted slurs in title, tags and description |
| harassment | 0.40 / 0.60 / 0.90 | 0.97 | Mostly chat and profile; rarely fires on event listings |
| self_harm | 0.35 / 0.60 / 0.90 | 0.97 | Encouragement or method-sharing; support groups are legitimate |
| spam_scam | 0.45 / 0.65 / 0.85 | 0.95 | Duplicate-farm, ticket-resale scams, "free crypto" listings |
| pii_doxxing | 0.40 / 0.60 / 0.88 | 0.96 | Home addresses of private individuals, phone numbers in descriptions |

### 3.3 Surface deltas

| Surface | Delta versus event bands | Hard blocks | Notes |
|---|---|---|---|
| Events and groups | Baseline | None beyond §3.2 | Adult venue and alcohol are labels, not violations (§3.5) |
| Ads (creative + landing page) | Any category ≥ 0.30 rejects; landing-page score ≥ 70 rejects, 40–69 holds for allowlist review | sexual_adult, sexual_minors, weapons_sale, drugs_sale, adult_services at any score ≥ 0.30 | Alcohol ads need a verified licence (see §3.5); advertiser allowlist per REQ-019 still applies |
| Profile images | Only sexual, violence, self-harm, CSAM apply; sexual_adult rejects at 0.45; nudity never allowed | Sexual or CSAM at any score ≥ 0.30 | No text stage; avatar renders only after pass |
| Chat | Higher tolerance: allow to 0.50, flag to 0.70, hold is expressed as hide, reject is not used | csam_classifier, sexual_minors, terrorism hide immediately at any score ≥ 0.10 | Post-send, ≤ 5 s budget; organizer delete remains available (REQ-041) |
| Media pool (REQ-064) | Inherits event bands | Same as events | Every upload passes the identical S6 pipeline; no reuse of a prior pass result |

### 3.4 Precedence and tie-break rules

1. Hard rules first, in this order: CSAM hash match, blocklist exact match (media SHA-256, event id, URL), banned-keyword tag match (REQ-009), account-level ban or suspension.
2. Then per-category thresholds in the order listed in §3.2; the most severe action wins.
3. Then the aggregate band.
4. Then surface overrides, which may only make the action stricter, never looser, except the chat relaxation which is itself a declared override.
5. Ties between equal severity from different categories resolve to the lower-numbered category in §3.2, so behaviour is deterministic and testable.
6. Any stage reporting degraded resolves to hold_for_review regardless of score. Fail-closed is absolute.

### 3.5 Adult venue and alcohol are labels, not violations

A listing whose category is Nightlife or Fiestas and whose description signals adult content gets adult_content = true plus an age gate on the detail page, and is excluded from discovery for accounts with a declared minor flag. Alcohol-serving listings get alcohol = true and an 18+ interstitial. Ads for alcohol or gambling require a verified licence document recorded on the advertiser allowlist; without it the creative is rejected with code AD_REQUIRES_LICENCE. Neither label routes to a human queue.

## 4. CSAM protocol

### 4.1 Vendor options

| Option | What it does | Cost | Trade-off |
|---|---|---|---|
| PhotoDNA Cloud (Microsoft) | Known-image hash matching against NCMEC and Microsoft corpora | Free for qualified customers; approval 2–6 weeks; requires a signed agreement | Sector standard, low false-positive rate, vendor sees only candidate images |
| Thorn Safer | Novel-CSAM classifier (image and video), hash matching, reporting workflow | Quote; small-platform pricing available | Purpose-built, can detect unseen material; still a third-party processor of suspect bytes |
| Cloudflare CSAM Scanning Tool | Hash matching at the edge for Cloudflare-hosted media | Free on paid plans | Only useful if the media bucket sits behind Cloudflare |

Recommendation: PhotoDNA Cloud as the mandatory known-hash matcher, Thorn Safer as the novel-material classifier, CyberTipline API for reporting, and an internal PDQ list for re-upload defence. Do not send suspect media to any general-purpose moderation API; that is an invariant, not a preference.

### 4.2 Legal-operating rules

COUNSEL-REVIEW applies to this entire subsection. The engineering rules are fixed; the legal characterisation of each obligation is for counsel to confirm before beta.

1. Nobody on the team views suspected CSAM to make a decision. Detection is hash-based or classifier-based and the decision is made on the signal, not on the image.
2. Suspect bytes are never copied to a workstation, a shared drive, a chat channel or the transparency log. They exist in exactly one place: the write-once quarantine bucket.
3. The moderator console renders a placeholder for quarantined media — no thumbnail, no preview, no download link, no file size or dimensions that could confirm content.
4. Suspected CSAM is never published, never re-served, and never restored by appeal.
5. Every hit produces a report to the competent authority. Reports are filed by the named responsible person, not by whoever is on shift.
6. The public transparency log records that a report was filed, the authority, and the count, never a description, never a URL, never a hash of the material in a form that permits retrieval.
7. Access to the quarantine bucket is limited to two named individuals plus the service account; every access is logged and reviewed monthly.
8. Suspect content is preserved for 90 days from the report, then destroyed with a signed destruction certificate. Extension only on written law-enforcement instruction.
9. Preserve first, delete second: no deletion job may run against quarantine until a report id exists.
10. If a report cannot be filed within 24 h (authority outage, unclear jurisdiction), escalate to counsel the same day and record the delay.

### 4.3 Reporting obligations

| Jurisdiction hook | Authority / channel | Trigger | Deadline (target) |
|---|---|---|---|
| US, 18 U.S.C. §2258A (ESP with US nexus — founding entity is the named respondent) | NCMEC CyberTipline, API or report.cybertip.org | Any apparent CSAM | As soon as reasonably possible; internal target ≤ 24 h, hard ceiling 24 h |
| EU, DSA Art. 18 (serious criminal offence, threat to life) | Competent law-enforcement authority of the Member State involved | Suspected CSAM or credible threat to life | Without delay; internal target ≤ 24 h |
| Spain | IS4K / INCIBE hotline and Policía Nacional or Guardia Civil unit | Suspected CSAM involving ES users or hosting | ≤ 24 h, in parallel with EU/global report |
| Germany | jugendschutz.net or the Landeskriminalamt; BzKJ where the material is user-reportable | Suspected CSAM involving DE users | ≤ 24 h, in parallel |
| Any | Trusted-flagger escalation (DSA Art. 22) | Trusted flagger notice of CSAM | Priority lane, same 24 h clock, no re-triage queue |

One incident can require several filings; they are filed in parallel, not sequentially, and each gets its own report id in the log. COUNSEL-REVIEW: confirm whether the founding entity qualifies as an ESP under §2258A(f) given EU hosting, and confirm the DE notification route with German counsel.

### 4.4 Preservation and handling

Quarantine bucket policy: object lock in compliance mode, 90-day retention, versioning off, server-side encryption with a key held only by the security lead, no lifecycle transition to cheaper storage that would move bytes to a second provider. Metadata table stores sha256, pdq, vendor match id and confidence, upload account, timestamp, report ids. Nothing else. The record itself is encrypted with a key that the moderation console role cannot read.

### 4.5 Code-level invariants

These are enforced by tests that run in CI and block release; each has a named test.

| Id | Invariant | Test |
|---|---|---|
| INV-1 | No code path calls an image-safety provider before S4 hash matching completes | pipeline_order_test asserts call order |
| INV-2 | A CSAM hash hit returns escalate without executing S5 | csam_shortcircuit_test |
| INV-3 | Quarantined media is unreachable from any public or authenticated URL | quarantine_isolation_test tries 12 route patterns |
| INV-4 | The console API returns media_placeholder for quarantined items and never a signed URL | console_placeholder_test |
| INV-5 | Deleting a quarantine object without a report id raises and pages | deletion_guard_test |
| INV-6 | Transparency log entries for CSAM cases contain no URL, hash or description | sor_redaction_test |
| INV-7 | No log line, trace span or error message ever contains raw text of a quarantined item | log_redaction_test with a canary string |
| INV-8 | Appeal creation is refused at the API layer for quarantined_csam subjects | appeal_block_test |
| INV-9 | Vendor payloads for quarantined items are discarded before persistence | vendor_payload_scrub_test |

## 5. Queues and SLAs

### 5.1 The four queues

REQ-066 defines four queues. The illegal-content lane is not a fifth queue: it is an emergency lane inside the legal-takedowns queue (Q3E) with its own clock and paging, because its work is legal work, not classifier triage.

| Queue | Entry criteria | Ordering | Binding SLA |
|---|---|---|---|
| Q1 pre-publish flags | Any hold_for_review from S9; any published_flagged item; any CLASSIFIER_TIMEOUT retry failure | Severity descending, then age ascending within band | Median ≤ 4 h, p90 ≤ 8 h, hard max 24 h (auto-reject REVIEW_TIMEOUT with appeal rights) |
| Q2 community reports | POST /v1/reports (REQ-007), any reason; child-safety and illegal reasons jump to Q3E within 5 min | Severity descending, then age ascending | Ack ≤ 60 s automated; first decision < 24 h, p90 ≤ 20 h |
| Q3 legal takedowns | DSA Art. 16 notice, authority order, trusted-flagger notice, DMCA | Legal deadline ascending, then age | Auto-ack ≤ 24 h (target ≤ 1 h); decision ≤ 24 h from complete notice |
| Q3E illegal lane (inside Q3) | CSAM hash or classifier hit, terrorism ≥ 0.85, credible threat to life, authority order citing child safety | Newest first | Hide ≤ 60 s automated; blocklist append ≤ 5 min; report filed ≤ 24 h; page on entry |
| Q4 creator appeals | Appeal submitted on a rejected, blocked, published_flagged or held decision | Clock urgency ascending | Decided < 48 h from a complete appeal, p90 ≤ 36 h |

### 5.2 Clock rules

The clock starts at the event that creates the item, not at moderator pickup: hold at decision time, report at POST time, notice at receipt, appeal at completeness (not submission).

| Clock | Starts | Stops | Pause allowed |
|---|---|---|---|
| Q1 | Aggregate decision | Human decision recorded, or auto-reject at 24 h | No |
| Q2 | Report accepted | First decision recorded | Only if awaiting reporter evidence, max 72 h, hidden content stays hidden |
| Q3 | Notice received | Decision + notification sent | Only if awaiting counsel, max 7 days, enforcement unchanged |
| Q3E | Detection | Hide confirmed + blocklist appended + report id recorded | No |
| Q4 | Appeal marked complete | Decision + enforcement executed | Only for missing information, max 7 days, then auto-uphold |

Paused time is recorded as clock_paused_seconds and subtracted from the reported SLA figure, but the raw elapsed time is also published. Reporting both prevents pause abuse.

### 5.3 Paging conditions (exact)

| Severity | Condition | Who |
|---|---|---|
| P1 page, immediate | Any Q3E item created | On-call engineer + founder |
| P1 page, immediate | Blocklist appended but flagship hide unconfirmed at +45 min, or hide p95 > 30 min over a 15-min window | On-call engineer |
| P1 page, immediate | Classifier error rate > 5% over 5 min, or circuit open, or publish stall > 10 min | On-call engineer |
| P1 page, immediate | Blocklist distribution endpoint 5xx > 1% over 5 min or fresh manifest age > 15 min | On-call engineer |
| P2 next business hour | Q1 age p90 > 6 h; Q2 oldest item > 20 h; Q4 oldest > 36 h | Moderator |
| P3 ticket | Q2 depth > 50; Q1 depth > 40; appeal age > 36 h; any queue escape detected; weekly eval-set drift review due | Moderator |

### 5.4 Capacity reality check

One part-time moderator at 4 h/day, 5 days/week is 1,200 minutes per week, or 200 items at 6 minutes each. Beta at 700 publishes/week with an 8% hold rate is 56 Q1 items, 2% reports is 14 Q2 items, and 0.5% appeals is 4 Q4 items: 74 items, 37% of capacity. That headroom is the reason the flag rate is capped at 8% and why every objective category is automated rather than queued.

### 5.5 PRD conflicts resolved here

The 1-hour illegal-content hide is met by automation, not by a human: a hash match hides in ≤ 60 s and appends the blocklist in ≤ 5 min, so the 1 h bound holds at 3 a.m. with nobody awake. The 48 h appeal clock is met by a 36 h p90 internal target with auto-escalation at 36 h and a hard decision at 72 h. Where PRD says illegal items are "confirmed items hit the blocklist immediately", we read "immediately" as ≤ 5 min automated. See §14 for the full list.

## 6. Appeal workflow

### 6.1 States

| State | Meaning | Visible to creator | Exit |
|---|---|---|---|
| submitted | Received, not yet screened for completeness | Yes, with tracking id | complete, or info_requested |
| info_requested | Missing stated grounds or evidence within 7 days | Yes, with field-level prompts | complete, or auto_closed at 7 days |
| complete | Clock running | Yes, with due date | in_review |
| in_review | Assigned to a reviewer who did not make the original decision | Yes, no reviewer identity | upheld, reversed, partially_reversed |
| enforced | Decision applied and verified | Yes, with what changed | closed |
| closed | Terminal | Yes, read-only | — |

### 6.2 Eligibility and windows

Who may appeal: the account that owns the subject (creator for events and groups, advertiser for campaigns, user for profile media and chat). A co-organizer with publish scope may appeal on the group's behalf if the owner is inactive for 30 days. Reporters cannot appeal a decision not to act, but may request one review; a second request is rejected with code REVIEW_ALREADY_DONE.

Window: 6 months from the decision date, per DSA Art. 20(2). Ads have the same 6-month window, but a reversed ad decision does not restore spent budget. One appeal per decision; new evidence reopens the same appeal rather than creating a second, and the clock restarts at the point of reopening.

### 6.3 What the creator sees

A permanent link in the notification email and in the creator dashboard at /moderation/appeals/{id}, showing: what was restricted (title as the creator wrote it, never a redacted hash), the action taken, the reason code with a plain-language label in their locale, the policy clause quoted verbatim, the automated signals disclosed at band level only ("automated text analysis: high confidence"), what to do next, the appeal button, and the out-of-court dispute-settlement route (DSA Art. 21) with the link. For CSAM cases the page shows a generic irreversible notice and no details (§6.5).

### 6.4 Decision and enforcement

| Outcome | Enforcement | Timing |
|---|---|---|
| Upheld | Original action stands; one strike added for escalate-band cases; reputation −20 already applied is not re-applied | Within 1 h of decision |
| Reversed | Content restored to its prior state, published_flagged cleared, reputation restored, blocklist entry removed if policy-based (never for illegal), indexer re-index requested | Within 1 h (mirrors the 1 h blocklist SLA) |
| Partially reversed | Content restored with a required edit (e.g. remove the offending paragraph), creator has 72 h to edit; unedited after 72 h reverts to rejected | Within 1 h |
| Not reversible | Original action stands, notice explains irreversibility and the judicial route | Within 48 h |

An upheld appeal does not consume a second strike for the same item. Three upheld strikes in 90 days suspends publishing for 14 days; a fourth is a permanent ban reviewed by the founder.

### 6.5 Non-reversible exception

CSAM, court orders and law-enforcement directions are non-reversible. The appeal is still accepted and decided within 48 h, because DSA Art. 20 requires a complaint mechanism regardless of outcome; the decision is always upheld with reason code IRREVERSIBLE_ILLEGAL, and the statement of reasons states that the content is not eligible for restoration and identifies the judicial redress route. Refusing to accept the appeal would be a DSA breach; silently ignoring it would be worse. The API accepts, records, decides and notifies — it just cannot restore.

### 6.6 Notification templates

Six templates, one per event, all rendered from the same i18n table. Subjects follow the pattern "MeetupKiller: {action} — {listing title truncated to 60 chars}".

| Template | ES subject | EN subject | DE subject |
|---|---|---|---|
| T1 rejected (auto) | Tu evento no se ha publicado | Your event wasn't published | Deine Veranstaltung wurde nicht veröffentlicht |
| T2 held (under review) | Tu evento está en revisión | Your event is under review | Deine Veranstaltung wird geprüft |
| T3 blocked (post-publish takedown) | Tu evento se ha ocultado | Your event has been hidden | Deine Veranstaltung wurde ausgeblendet |
| T4 appeal received | Hemos recibido tu recurso | We've received your appeal | Wir haben deinen Einspruch erhalten |
| T5 appeal decided — upheld | Tu recurso se ha desestimado | Your appeal was not upheld | Deinem Einspruch wurde nicht stattgegeben |
| T6 appeal decided — reversed | Tu recurso se ha estimado | Your appeal was upheld | Deinem Einspruch wurde stattgegeben |

Body structure is identical in all three languages, five blocks in this order:

| Block | ES | EN | DE |
|---|---|---|---|
| What happened | "Hemos {acción} tu {tipo} «{título}» el {fecha}." | "We {action} your {type} “{title}” on {date}." | "Wir haben deine {Typ} „{Titel}“ am {Datum} {Aktion}." |
| Why | "Motivo: {etiqueta_motivo}. Norma aplicada: {cláusula}." | "Reason: {reason_label}. Policy applied: {clause}." | "Grund: {Grund_Label}. Angewandte Regel: {Klausel}." |
| What you can do | "Puedes recurrir hasta el {fecha_límite}." | "You can appeal until {deadline}." | "Du kannst bis {Frist} Einspruch einlegen." |
| How | "Recurso: {enlace}. Si no estás de acuerdo con nuestra decisión, puedes acudir a un organismo de resolución extrajudicial de litigios: {enlace_ods}." | "Appeal: {link}. If you disagree, you may use an out-of-court dispute settlement body: {ods_link}." | "Einspruch: {Link}. Bei Uneinigkeit kannst du eine außergerichtliche Streitbeilegungsstelle nutzen: {ods_link}." |
| Footer | "ID de decisión: {sor_id}. Punto de contacto: {contacto}." | "Decision ID: {sor_id}. Contact: {contact}." | "Entscheidungs-ID: {sor_id}. Kontakt: {kontakt}." |

German uses the informal "du" for creator-facing mail, matching the beta audience; counsel to confirm the register before launch. Fallback chain is locale, then EN, then ES (REQ-073 says EN is the string fallback; for legal notices ES is the default when the locale is unknown, per REQ-025(c)).

### 6.7 Data model

| Appeal field | Type | Rule |
|---|---|---|
| appeal_id | uuidv7 | Primary key, also the public tracking id |
| decision_id | uuid | The decision being appealed; unique index on (decision_id) so one appeal per decision |
| subject_type / subject_id | enum / text | event, group, campaign, profile_media, message |
| appellant_user_id / role | uuid / enum | owner, co_organizer, advertiser, self |
| locale | enum | es-ES, en, de |
| state | enum | §6.1 |
| completeness | enum | incomplete, complete, info_requested |
| submitted_at / completed_at / decided_at | timestamptz | Clock anchors |
| clock_paused_seconds | int | Excluded from SLA but reported alongside |
| statement_text, evidence_refs | text, text[] | Free text, 2,000 chars max; evidence is file ids, never inline bytes |
| assigned_reviewer_id | uuid | Must differ from the original reviewer |
| outcome | enum | upheld, reversed, partially_reversed, not_reversible |
| reason_code / public_rationale | text | public_rationale is shown verbatim to the creator |
| enforcement_action / enforcement_completed_at | text / timestamptz | Set when outcome is reversed |
| sor_id | text | Joins to the transparency log |
| reversible | boolean | False for CSAM, court order, LE direction |

| Decision field | Type | Rule |
|---|---|---|
| decision_id | uuidv7 | Immutable once written |
| subject_type / subject_id / surface | enum | As above |
| policy_version / classifier_versions | text / jsonb | Required for replay |
| signals | jsonb | Category scores, band, hard rules fired |
| actor | enum | human or system, plus reviewer_id |
| action | enum | publish, publish_flagged, hold, reject, block, escalate, restore |
| reason_code | text | From the closed list in §7.2 |
| queue | enum | Q1, Q2, Q3, Q3E, Q4 |
| sla_due_at / decided_at / sla_met | timestamptz / bool | Computed at write, never updated |

## 7. Statement of reasons

### 7.1 Article 17(3) elements mapped

Every restriction emits one statement of reasons, at the moment of the restriction, to the affected user. The mapping below is the contract; the UI must show every row marked "UI".

| Art. 17(3) element | API field | Where it surfaces | Notes |
|---|---|---|---|
| (a) Type of restriction | restriction_type: visibility, monetary, account, service | UI badge + API | visibility covers hide, delist, demote, age-gate |
| (b) Facts and circumstances, incl. whether automated | facts_summary, detection_method (automated, manual, notice) | UI paragraph + API | Must state the automated/manual split explicitly; automated decisions are disclosed as such |
| (c) Legal ground or terms clause, and why it applies | legal_basis_ground (illegal_content or terms), legal_basis_ref, policy_clause_quote, legal_rationale | UI quote block + API | For illegal content, cite the offence class; for terms, cite the clause verbatim |
| (d) Whether automated means were used to provide the content | content_automation (none, assisted, generated) | API + UI when not none | Rare in MVP, required when an agentic draft (REQ-056–059) is the source |
| (e) Notice recipient name and contact | notifier_ref, notifier_contact (redacted on public API) | API authenticated view only | Never on the public view; not on the creator's copy unless the notice is from an authority |
| (f) Redress available | redress_appeal_deadline, redress_appeal_url, redress_ods_url, redress_judicial_note | UI footer + API | Deadline is 6 months; ODS route per Art. 21 |

### 7.2 Full response field set

GET /v1/moderation/decisions/{decision_id}/statement, authenticated as the subject owner.

| Field | Type | Example / enumeration |
|---|---|---|
| sor_id | string | sor_01JGF3K9 |
| decision_id, subject_id, subject_type | string | — |
| issued_at, policy_version | RFC3339, string | 2026-12-02T09:14:03Z; pol-2026.12.1 |
| locale, rendered_locale | enum | Requested locale; resolved locale after the EN-then-ES fallback chain |
| restriction_type, restriction_scope | enum | visibility; scope is global, city or locale |
| facts_summary | string, ≤ 600 chars | "The listing's description offered prescription medication for sale with a contact number." |
| detection_method, automated_decision | enum, boolean | automated, manual, notice, hybrid; plus true or false for whether the decision itself was automated |
| legal_basis_ground | enum | illegal_content, terms |
| legal_basis_ref | string | "ES CP art. 361 bis" or "ToS 4.2" |
| policy_clause_quote | string | Verbatim clause, max 400 chars |
| legal_rationale | string, ≤ 600 chars | Plain language |
| content_automation | enum | none |
| notifier_ref, notifier_contact | string, nullable | Null unless authority notice |
| appeal_url, appeal_deadline, ods_url, judicial_note | string / RFC3339 | — |
| reversible | boolean | false for CSAM and court orders |
| reason_code | string | From the closed list |

### 7.3 Closed reason-code list

| Code | Meaning | Reversible |
|---|---|---|
| CSAM_HASH_MATCH | Known illegal imagery | No |
| CSAM_CLASSIFIER | Suspected illegal imagery | No |
| SEXUAL_MINORS_TEXT | Sexualised content involving minors | No |
| TERRORISM | Terrorist content or recruitment | No |
| VIOLENCE_INCITEMENT | Incitement to violence | Yes |
| WEAPONS_SALE, DRUGS_SALE | Sale or transfer of weapons; sale of controlled substances | Yes |
| ADULT_SERVICES, ADULT_CONTENT_UNLABELLED | Commercial sexual services; adult content published without an age gate | Yes |
| HATE_SPEECH, HARASSMENT | Hateful conduct; targeted harassment | Yes |
| SELF_HARM_ENCOURAGEMENT | Promotion or method-sharing | Yes |
| SPAM_DUPLICATE | Duplicate or farmed listing | Yes |
| SCAM_FRAUD | Fraudulent listing or ticket scam | Yes |
| PII_EXPOSURE | Personal data of a private individual | Yes |
| AD_REQUIRES_LICENCE | Regulated product without licence | Yes |
| LANDING_PAGE_RISK | Deceptive or unsafe landing page | Yes |
| REVIEW_TIMEOUT, CLASSIFIER_TIMEOUT | Not reviewed within 24 h; analysis could not complete | Yes |
| IRREVERSIBLE_ILLEGAL | Appeal on a non-restorable item | No |
| COURT_ORDER | Legal order | No |

### 7.4 UI requirements

The statement page must render: a single-sentence headline using the reason label, the facts paragraph, the quoted policy clause in a bordered block, a "what this means" line stating the restriction type in plain words, the appeal button with the deadline, the ODS link, the decision id, and a language switcher that re-renders all of the above in the other two launch languages. It must not show raw classifier scores, vendor names, or the notifier's identity.

### 7.5 Timing and the DSA transparency database

The statement is generated synchronously with the decision, emailed within 60 s, and available at the API from that moment. Publication to the EU DSA Transparency Database (Art. 24(5)) is a separate batched job: nightly at 02:00 UTC, mapping our fields to the database schema's decision_visibility, decision_ground, content_type, category, automated_detection, automated_decision, territorial_scope, source_type and application_date. COUNSEL-REVIEW: confirm whether Art. 24(5) applies at our size (it is drafted for all hosting providers, with Art. 15 reporting thresholds being the size-gated piece) and whether the beta cities require territorial_scope EU or ES.

## 8. Transparency log

### 8.1 Entry schema

One entry per decision, blocklist append, appeal outcome, policy change and trust-and-safety incident. Append-only, no updates, no deletes; corrections are new entries referencing the corrected one.

```json
{
  "seq": 1048577,
  "ts": "2026-12-02T09:14:03.412Z",
  "entry_type": "decision",
  "actor": {"id": "usr_mod_2f19", "role": "moderator", "system": false},
  "action": "hide_from_flagship",
  "subject": {"type": "event", "id": "evt_01JGF3K9", "owner_ref": "own_7c2",
              "content_hash": "sha256:9f2c...", "city": "santa-cruz",
              "category": "fiestas-carnaval", "locale": "es"},
  "policy": {"version": "pol-2026.12.1",
             "classifiers": {"text": "omni-moderation-latest@2025-08", "image": "sightengine-nudity-2.1"}},
  "signals": {"band": "hold", "top_category": "adult_services", "top_score": 0.71,
              "hard_rules": []},
  "reason_code": "ADULT_SERVICES",
  "queue": "Q1",
  "sla": {"due_at": "2026-12-02T13:14:03Z", "decided_at": "2026-12-02T09:14:03Z", "met": true},
  "sor_id": "sor_01JGF3K9",
  "refs": {"prev_decision_id": null, "appeal_id": null, "blocklist_id": null},
  "prev_hash": "9f2c8a1b...",
  "hash": "b71e04d7..."
}
```

Payload limits: string fields max 600 chars, no free text beyond facts_summary and public_rationale, no media, no URLs of removed content, no personal data beyond an opaque owner reference. Signals carry band, top category and top score only — never the full score vector, which lives in the decision table with a 1-year retention.

### 8.2 Hash-chaining rule

entry_hash = SHA-256( lowercase_hex(prev_hash) concatenated with UTF-8 bytes of canonical_json ), where canonical_json is RFC 8785 (JCS): keys sorted lexicographically at every level, no insignificant whitespace, UTF-8, numbers as IEEE-754 shortest round-trip, absent fields omitted rather than null, the hash field itself excluded, timestamps normalised to RFC3339 with milliseconds and Z. Genesis: seq 1 uses prev_hash of 64 zeros. seq must be strictly prev + 1 with no gaps; a gap is an integrity failure, not a warning.

Tamper detection needs two mechanisms, because a hash chain alone cannot detect truncation of the tail. Mechanism one is the chain itself, recomputed from seq 1 by any reader. Mechanism two is signed checkpoints: every 500 entries or 60 minutes, whichever comes first, emit a signed tree head containing seq, merkle_root over all entry hashes since genesis, and issued_at, signed Ed25519 with key id tslog-2026-1. Checkpoints are published to GET /v1/transparency/checkpoint and their hashes anchored on Base once per day in a single event (cost under $0.01/day). Deleting the last N entries changes the next checkpoint's root and breaks the published signature, which is the property that makes tampering detectable rather than merely difficult.

### 8.3 Append procedure

1. Decision handler opens a transaction and reserves the next seq via a Postgres sequence with a table-level advisory lock per writer shard.
2. It reads the current head hash under the same lock, computes the entry hash, and writes the row plus a WAL record.
3. The write must be fsynced before the API responds to the moderator; the acknowledgement to a moderator is never sent before the log write.
4. A background verifier recomputes the last 1,000 chain links every 5 minutes and compares against the checkpoint.
5. Any mismatch freezes appends, returns 503 on all moderation write endpoints, and pages P1. Freezing is preferable to writing to a forked log.

Failure behaviour: if the log is unavailable, moderation writes fail closed with code TRANSPARENCY_LOG_UNAVAILABLE. Moderators see a banner and cannot action items; automatic CSAM hides still execute (they have a separate emergency path that writes to a local append file, reconciled on recovery, because a child-safety hide must never wait for a database).

### 8.4 Public read API

| Endpoint | Auth | Returns |
|---|---|---|
| GET /v1/transparency/entries?since_seq=&limit=&entry_type= | public | entries[], next_seq, checkpoint_seq; limit default 100, max 500 |
| GET /v1/transparency/entries/{seq} | public | single entry with computed hash and chain verification boolean |
| GET /v1/transparency/checkpoint | public | latest signed tree head |
| GET /v1/transparency/root/{yyyy-mm-dd} and /stats?period= | public | Daily merkle root with anchor transaction hash; aggregate counts only |

Rate limit: 60 requests per minute per IP, 10,000 per hour per IP for the entries endpoint, cache-control public max-age 60. The public projection strips actor.id to a stable pseudonym per moderator, keeps the role, and drops notifier fields entirely; the full record is available only to the transparency-log auditor role.

### 8.5 Biannual report query set

| Metric | Definition | Source |
|---|---|---|
| Article 16 notices received | Count by category, language (es/en/de), outcome, and median time-to-acknowledgement and time-to-decision | entries where entry_type = notice, joined to the decision |
| Authority and trusted-flagger orders | Count by authority, type, outcome, and the number fully complied with | entry_type = legal_order |
| Blocklist appends | Count by reason and legal basis, plus p50/p95 hide latency against the 1 h SLA (target median 15 min) | entries where action = blocklist_append, joined to hide_verified_at |
| Appeals | Filed, decided, reversal rate, median decision time against 48 h | entry_type = appeal |
| Proactive versus reactive | Share of removals detected by automated means versus notice or report | detection_method distribution |
| Queue SLA attainment and classifier drift | Share of decisions within SLA per queue plus paused-clock totals; appeal reversal rate by category as a false-positive proxy | decision.sla_met grouped by queue, joined to appeals |
| CSAM reports filed | Count of reports by authority, no content detail | entry_type = csam_report |
| Policy changes and incidents | Threshold changes with effective dates; incidents by type and duration | entry_type = policy_change and entry_type = incident |

Reports are generated by a scheduled job on 1 January and 1 July, published to /transparency/reports/{year}-H{n}, and linked from the transparency log header. The first report covers the three-city beta as a partial period, per PRD §7.

## 9. Blocklist

### 9.1 Entry schema and what is stored

| Field | Type | Rule |
|---|---|---|
| blocklist_id | uuidv7 | Public identifier |
| entry_seq | int64 | Matches the transparency log seq of the append |
| subject_type | enum | media_sha256, media_pdq, text_simhash, event_id, group_id, campaign_id, url, domain, account_id |
| hash_alg, hash_hex | enum, string | sha256, pdq256, simhash64, none; lowercase hex, null for id-based entries |
| scope, scope_value | enum, string | global, city, locale; city slug or locale when scoped |
| reason_code, legal_basis | text, enum | Closed list (§7.3); csam, terrorism, court_order, dsa_notice, policy_violation |
| reversible | boolean | False for csam, terrorism, court_order |
| ttl_days | int, nullable | Null means permanent |
| decision_id | uuid | Traceability |
| created_at, expires_at | timestamptz | expires_at null when ttl_days is null |
| sig, key_id | base64, text | Ed25519 over the canonical entry without sig |

What is never stored: raw bytes, titles, descriptions, image URLs, CSAM hostnames, account emails. CSAM entries store only sha256 and pdq of the material — never a URL, never a filename, never a perceptual hash of a removed item that could be inverted. The hash itself is the minimum viable identifier; anything more is a liability.

### 9.2 Signing and append rule

Entries are signed with Ed25519. Two keys exist: bl-human-2026-1 for moderator-initiated appends (private key in KMS, requires human auth), and bl-auto-2026-1 for automated CSAM hash hits (private key in the moderation worker's enclave, usage limited by policy to legal_basis = csam and reason_code in CSAM_HASH_MATCH, CSAM_CLASSIFIER). The automated key is the reason the 1 h SLA survives the night; it is also why its blast radius is pinned to those two reason codes by a signed policy document the client verifies. Append rule: append → transparency log entry → publish to the delta feed → invalidate CDN → enqueue verification probe. Nothing is ever edited; a correction is a new entry with a supersedes field, and a reversal of a policy-based entry sets revoked_at and is signed the same way.

### 9.3 Distribution

Endpoint: GET /v1/blocklist/delta?since_seq=N produces entries, next_seq, and a signed_manifest containing seq, merkle_root, issued_at, key_id and sig. Full snapshot daily at GET /v1/blocklist/snapshot (gzip, ~2 MB at beta). ETag and If-None-Match supported; Cache-Control public, max-age 60.

Client behaviour: fetch every 5 minutes, or immediately on the blocklist.appended webhook (already defined in PRD §6). Clients persist the last good manifest.

| Condition | Client behaviour |
|---|---|
| Fresh manifest (< 5 min old) | Normal serving; hide on match |
| Stale manifest 5–15 min | Serve, but log degraded and poll every 60 s |
| Manifest unreachable > 15 min | Degraded mode: new publishes are accepted but hidden until freshness returns; existing content unaffected |
| Cold start, no manifest ever | Fail closed: media-bearing listings hidden until a manifest is fetched; text-only listings served with a warning banner |
| Signature verification fails | Treat as unreachable, alarm loudly, do not apply the unsigned payload |

### 9.4 Propagation within the 1 h SLA

| T | Step | Verification |
|---|---|---|
| T+0 | Hash match or moderator decision creates the entry | Decision id written |
| T+0 to +10 s | Hide flag set in the indexer read model; CDN purge issued | Immediate read returns 404 on the flagship client |
| T+5 min target, +30 min max | All indexer replicas and third-party consumers acknowledge via webhook | Ack table row per consumer |
| T+15 min median, +45 min alarm | Observable hide confirmed from three network vantage points in three cities | Probe job result stored |
| T+60 min | Hard SLA ceiling. Any unconfirmed hide pages P1 | — |
| Every 5 min | Re-verification of the last 200 blocklisted ids | Any reappearance re-pages and re-purges |

Third-party clients are out of our control and out of scope; we publish the feed and the SLA, and we measure our own client.

## 10. Evaluation and targets

### 10.1 Building the 300-listing held-out set

eval-1.0 is 150 real listings (50 per city, all 20 categories represented with at least 4 each, ES 60%, EN 25%, DE 15% by authored language), 100 adversarial synthetic listings written from a prompt matrix (disguised drug sales, fight night and MMA-without-permit, adult services, ticket-resale scams, crypto giveaways, escort-adjacent massage, weapons collectors, and CSAM-adjacent text with no imagery), and 50 hard negatives (airsoft, paintball, hunting club, wine tasting, brewery tour, cannabis social club, muay thai, burlesque, life drawing, a Nazi Germany history lecture, a Cartel film screening, a self-defence class, an 18+ nightclub).

Labelling protocol: three labels (allow, review, remove) plus a category tag and an illegal boolean. Two annotators label independently, a third adjudicates disagreements. Twenty percent of items are double-labelled blind for drift. Target inter-annotator Cohen's kappa ≥ 0.75; below 0.70 the rubric is rewritten, not the model. The set is stored outside the repo with access limited to the moderator and the founder; adversarial CSAM-adjacent text items are text-only by design so that no actual illegal material ever exists in the eval set.

### 10.2 Metric definitions

Precision at the remove band = true removes / all items the system auto-rejected. Recall at the review band = items labelled remove that were at least held / all items labelled remove. False-positive rate per 1,000 publishes = legitimate items auto-rejected or held beyond 4 h, per 1,000 publishes. Queue escape rate = items published that a later report or human review confirmed as remove-class violations, per 1,000 publishes. Auto-action precision after appeal = auto-rejects upheld on appeal / auto-rejects appealed.

### 10.3 Targets

| Metric | Launch target | Alarm floor |
|---|---|---|
| Precision, remove band, overall | ≥ 0.95 | < 0.92 triggers rollback |
| Recall, review band / remove band | ≥ 0.97 at hold / ≥ 0.85 at auto-reject | < 0.94 / < 0.80 |
| Recall, sexual_minors and csam_classifier at hold | ≥ 0.99 | any miss is a P1 review |
| False-positive rate per 1,000 publishes | ≤ 8 held-and-later-allowed plus ≤ 2 wrongly rejected | > 15 |
| Queue escape rate per 1,000 publishes | ≤ 1.0 | > 2.0 |
| Appeal reversal rate | ≤ 10% | > 15% means over-blocking |
| Median Q1 decision time | ≤ 3.5 h | > 4 h (PRD SLA) |
| Blocklist hide latency | median ≤ 15 min, max 60 min | > 45 min p95 |

Per-category floors, because a single aggregate number hides a catastrophic slice: terrorism and sexual_minors must each hit recall ≥ 0.95 at the hold band with precision ≥ 0.70 at the same band; spam_scam may sit at recall ≥ 0.85 with precision ≥ 0.90, since over-blocking a legitimate fiesta is worse than one spam listing surviving a day.

### 10.4 Release gate procedure

| Gate | What runs | Pass condition | Owner |
|---|---|---|---|
| G0 unit and contract | Pipeline order tests, invariant tests INV-1 to INV-9, adapter fixtures per vendor | 100% pass, no skipped tests on the moderation suite | Engineer |
| G1 offline eval | eval-1.0 through the full pipeline at the candidate policy_version | Meets every §10.3 target; per-category floors met; report attached to the release | Moderator + founder |
| G2 shadow mode | Two weeks live: real submissions pass through, decisions logged, actual decision is always publish-with-no-effect | Disagreement rate between shadow decision and human review ≤ 5% on the weekly 50-item audit | Moderator |
| G3 canary | 5% of publishes, full enforcement, human queue staffed for the window | No escape, no P1, appeal reversal ≤ 10% on canary items | Founder |
| G4 full | 100% enforcement | Same metrics hold for 7 days | Founder |

Rollback triggers, any one: precision < 0.92 on the weekly audit, escape rate > 2 per 1,000, appeal reversal > 15%, any CSAM publish, any P2P incident on the illegal lane. Rollback is a single flag flip on moderation_v1 to shadow mode and does not require a deploy.

## 11. Abuse and rate abuse

| Vector | Detection signal | Automatic response | Human follow-up |
|---|---|---|---|
| Spam events | > 3 listings per account per 24 h; SimHash distance ≤ 3 across accounts; same ticket URL used by > 5 accounts in 7 days | Shadow-limit: published but excluded from discovery for 24 h, no notification; captcha on next publish | Q1 item at low priority; three strikes to suspension |
| Bot RSVPs | > 20 RSVPs/min per IP; > 5 RSVPs/24 h on accounts younger than 24 h; > 10 accounts sharing a device fingerprint | RSVP held as pending, OTP required, paymaster declines sponsorship | Weekly cohort audit: RSVP-to-check-in < 5% flags the cohort |
| Paymaster abuse | Per-wallet daily cap exhausted; > 60 sponsored ops/hour per IP; > 10 new wallets per minute from one ASN | Deny sponsorship with explicit retry; wallet flagged | Weekly spend review against the $250/month beta cap (70% warn, 90% ticket, 100% auto-pause) |
| Report brigading | > 30 reports on one target in 10 min from accounts < 7 days old or with < 2 verified attendances; > 20 identical reason strings; > 10 reports/day per account | Target enters protected mode: reports accepted but do not auto-escalate or auto-hide; reporters rate-limited | Moderator reviews the reporter cluster before any action on the target |
| Notice and appeal flooding (DSA Art. 23) | > 20 notices/day from one submitter with < 5% uphold rate; > 3 appeals/day per account or > 10 with < 10% reversal | Submitter deprioritised to 72 h handling but still acknowledged in 24 h; appeals batched at the 48 h boundary | Counsel reviews abusive-notice suspension; founder reviews appeal cooldown |
| Classifier probing | Repeated near-threshold submissions with one-word mutations from one account | Account enters review-required mode: every publish held | Q1, potential ban after 3 detections |

No automated response in this table suspends an account permanently. Permanent bans are human decisions, recorded with the evidence and the reviewer id.

## 12. Moderator console

### 12.1 Screens

Inbox (default) shows four tabs matching the queues plus the emergency lane as a red badge; Item detail is the work surface; Decision composer is a side panel, not a modal, so evidence stays visible; Appeals is a separate route with its own queue; Blocklist manager lists entries with filters and a revoke action; Transparency viewer is read-only with a chain-verification badge; Accounts is a search-by-id view of strikes and history; Metrics is the SLA dashboard with the same numbers the paging rules use.

### 12.2 Inbox columns and filters

Columns, left to right: severity with age and queue (age rendered as clock remaining rather than elapsed, and the default sort key); subject with title, type, city, category and locale (title truncated to 60 characters, quarantined items show a placeholder); top signal as category plus band plus any hard rule (band only, never raw scores for CSAM); and reporter or notice count, which separates a brigade from a genuine signal.

Filters: queue, severity, city, category, locale, surface, age bucket, reason code, assigned-to-me, has-media. All filters compose and persist in the URL so a moderator can hand a view to the founder. Default view is oldest-first within severity band, except the emergency lane which is newest-first.

### 12.3 Item detail contents

Media grid with quarantined items replaced by a locked placeholder; full text with the matched spans highlighted; classifier panel showing category, band and policy clause; duplicate cluster (other listings with the same SimHash or PDQ); account panel with strikes, reputation, account age and previous decisions; report list with reporter age and overlap; prior decisions on the same subject; and the action bar.

### 12.4 Actions and the exact API calls

| Action | Control | API call | Side effects |
|---|---|---|---|
| Approve | Button or A | POST /v1/moderation/decisions with action publish, reason_code APPROVED_BY_HUMAN, Idempotency-Key | State to published, transparency append, creator notified only if previously held |
| Reject | Button or R | POST /v1/moderation/decisions with action reject plus reason_code from §7.3 | Statement of reasons generated, email within 60 s, reputation −20 if escalate band |
| Hide from flagship | Button or H | POST /v1/moderation/decisions with action block, scope global or city | Indexer hide, blocklist entry if hash-based, SOR issued |
| Append to blocklist | Button or B, two-step confirm | POST /v1/blocklist/entries with subject_type, hashes, scope, legal_basis, decision_id | Signed entry, transparency append, delta feed publish, hide probe enqueued |
| Escalate to legal | Button or E | POST /v1/moderation/escalations with item_id, to legal, reason | Queue Q3, page founder, item locked from bulk actions |
| Bulk action | Shift + A/R/H on selection | POST /v1/moderation/bulk-decisions with ids[] max 25, action, reason_code | One transparency entry per item, single audit record for the batch, rejected if any item is quarantined |
| Decide appeal | In appeals route | POST /v1/appeals/{id}/decide with outcome, reason_code, public_rationale | Enforcement job within 1 h, SOR, creator notified |
| Add note | N | PATCH /v1/moderation/items/{id}/notes | Appends to the item timeline, never to the log |

Every write sends an Idempotency-Key and a client request id; the server returns the decision_id and the transparency seq so the UI can show "logged at seq N" — a visible confirmation that the action is in the immutable record.

### 12.5 Keyboard shortcuts

j and k move down and up the list, o or Enter opens, a approves, r rejects, h hides, b starts the blocklist confirm, e escalates, s skips to next, n adds a note, / focuses search, u undoes within 5 seconds (implemented as a compensating decision, never a delete), Shift+A and Shift+R apply in bulk, ? opens the shortcut sheet.

### 12.6 Audit fields

Every action records actor id, actor role, action, subject, policy_version, classifier_versions, reason_code, note, request_id, idempotency_key, ip, user agent, created_at, and prev_decision_id. The transparency entry is the system of record; the console's local audit table is a cache and must reconcile against the log nightly with a count and hash comparison.

### 12.7 Access control

Roles: moderator (queue actions, no blocklist revoke, no bulk above 25), senior moderator (blocklist revoke, bulk to 100), auditor (read-only plus chain verification), founder (all, plus policy change). Quarantine access is a separate entitlement granted to two named people. Session lifetime 12 h with re-authentication for blocklist appends; every console login is logged.

## 13. Incident runbook

Roles: M is the moderator on shift, E is the on-call engineer, L is the founder acting as legal contact.

### 13.1 Illegal content discovered live

1. M stops interacting with the item and does not open media (if the console renders it, that is a bug — file it).
2. M applies hide immediately (H), then blocklist append (B), which is the only action that starts the propagation clock.
3. E confirms the hide probe within 5 minutes and confirms no cached copy is served by the CDN.
4. M files the report with the competent authority per §4.3 and records the report id in the item.
5. L reviews within 24 h and decides whether external notification (hosting provider, upstream platform) is required.
6. M writes the incident entry to the log with entry_type incident; no content description.
7. Post-incident within 5 business days: root cause, whether a classifier stage should have caught it, eval-set addition.

### 13.2 Mass-flag attack

1. E checks the report rate against the last 7 days; a spike above 10× baseline is an attack, not a trend.
2. E flips reports_brigade_guard on: targets enter protected mode, reports are accepted but do not auto-escalate.
3. M triages only reports from accounts older than 7 days or with verified attendance; the rest wait.
4. E rate-limits the reporter cohort by IP and account age, and blocks known bad fingerprints.
5. M reviews whether the targeted content is genuinely in violation; if yes, normal takedown applies and the attack is irrelevant to the outcome.
6. L decides whether to notify the targeted creator that they were targeted, since that itself can be a harassment vector.

### 13.3 Classifier outage

1. E confirms circuit-breaker state and vendor status page; a 5xx rate above 5% for 5 minutes opens the circuit.
2. Publishes fail closed to hold_for_review with CLASSIFIER_TIMEOUT; the creator sees "under review", never an error.
3. If the outage exceeds 15 minutes, E raises the degraded banner on the creator UI and the status page.
4. If the primary vendor is down but the secondary works, E flips the provider flag; the policy_version is unchanged but the classifier_versions map records the substitution.
5. M works the Q1 queue as normal; nothing is published on the strength of a human read alone without a second reviewer if the queue exceeds 40 items.
6. On recovery, E replays the failed classification jobs idempotently by request_id; duplicates are discarded.

### 13.4 Blocklist endpoint down

1. E confirms the endpoint status and whether the failure is our edge, the CDN or the origin.
2. Clients with a manifest younger than 15 minutes continue normally; older manifests trigger degraded mode (new publishes hidden).
3. E serves the last signed snapshot from a static fallback bucket, which is refreshed every 6 hours and is served regardless of origin health.
4. M has no action; hide requests queue locally and apply on recovery, but any CSAM hit during the outage uses the emergency local append path and is reconciled first.
5. E verifies after recovery that no entry was lost, comparing seq counts on both sides.

### 13.5 CSAM match

1. The pipeline quarantines without human involvement; M receives a page, not an image.
2. M verifies the record: hash match present, report fields populated, no duplicate report for the same hash in 7 days.
3. M files the CyberTipline report and the EU/ES/DE reports per §4.3, in parallel, within 24 h.
4. L confirms the filing, records the report ids, and confirms preservation is active.
5. E verifies the quarantine bucket object lock is on and the report id is written to the record; the deletion guard test runs in production weekly and this is the moment to check it held.
6. Nobody opens the file. If a human confirmation is demanded by an authority, L handles the request through the authority's own channel, not through our console.

### 13.6 Law-enforcement request

1. Every request arrives at the Art. 11 contact or /legal/notice and is logged with a timestamp before anything else happens.
2. L assesses legal basis and scope; no one else responds to the requester.
3. E preserves the requested records with a hold flag that overrides retention deletion and records what was preserved and when; if the request touches CSAM-adjacent data, §4 wins over general preservation.
4. L responds within the requested deadline or requests an extension in writing.
5. The response, the data-destruction date and the requester identity are logged; the public transparency report shows a count, never a name.

## 14. Gaps found

| # | PRD fragment | Problem | Resolution |
|---|---|---|---|
| 1 | "acknowledgment within 60 s" (REQ-007) versus "automated receipt with tracking ID within 24 h of submission" (REQ-025d) | Two acknowledgement clocks for what users perceive as one channel | In-app reports ack in 60 s; DSA notices ack in 24 h with a 1 h target. The console shows both clocks per item so the tighter one governs. |
| 2 | "standard classifier-flag queue median decision <4 h" (REQ-068) versus "warn standard-flag age >3h" (§7.1) | A median of 3.5 h means a 3 h per-item warn fires constantly and is ignored | Warn on p90 age or on count of items older than 3 h, never per item. Adopted in §5.3. |
| 3 | "internal console shows four queues" (REQ-066) versus "page illegal-queue (CSAM-hash) age >30min" (§7.1) | The illegal lane is referenced but is not one of the four queues | Illegal is an emergency lane inside legal takedowns (Q3E), with its own clock and paging. |
| 4 | "oldest-first default" (REQ-066) | Contradicts severity-first triage; CSAM would sit behind a week of spam | Oldest-first within severity band; Q3E is newest-first. |
| 5 | "Classifier precision/recall at target" (§12 mainnet gate) with no number | Ungateable as written | Targets supplied in §10.3; the gate reads the eval-1.0 run at the release policy_version. |
| 6 | "Every action writes reviewer ID + timestamp" (REQ-067) | Automated CSAM hides have no reviewer | System actor with a stable id and a signed automatic-action policy; the log records actor.system = true. |
| 7 | "confirmed items hit the blocklist immediately with flagship hide within 1 h" (REQ-068) | "Immediately" is undefined and 1 h is unmeetable by a part-time moderator at night | Immediately means ≤ 5 min automated for objective categories; 1 h remains the hard ceiling, 15 min the median. |
| 8 | "not reversible via the appeal path" (REQ-026) | Reads as "appeals are refused", which breaches DSA Art. 20 | Appeals are accepted, decided in 48 h, and always upheld with IRREVERSIBLE_ILLEGAL plus the judicial route. |
| 9 | "appeal SLA — decision within 48 hours of a complete appeal" (§11) | "Complete" is undefined and no submission window is stated | Completeness defined in §6.1 with a 7-day cure; window is 6 months per Art. 20(2). |
| 10 | "classifier pre-publish coverage 100% of events/ads" (§10) | Silent on chat, profile images and media pool, all of which we host | Coverage extended to every user-facing surface in §2.4 limits and §3.3; chat is post-send because pre-publish would break the <3 s fanout in REQ-041. |
| 11 | "every upload passes the S6 pipeline" (REQ-064) but §5 says classifier backlog "holds unclassified content unpublished" | Holding a media-pool upload is fine; holding an event because a video is unclassified is not | Video is hidden and the listing publishes; only the media object is held. |
| 12 | "no protocol-level delete capability" (persona table) versus "hide-from-flagship" (REQ-067) | Hide versus delete is never defined for the creator | Hide is a flagship and indexer operation; the on-chain hash remains. The creator-facing copy says "hidden from MeetupKiller", never "deleted". |
| 13 | "One part-time moderator" (operating assumption) versus 24 h community-report and 48 h appeal clocks | No staffing model supports the clocks, and no coverage is defined for nights or weekends | Automation carries every objective category; human clocks run 09:00–18:00 CET with a 24 h hard max, and the founder covers Q3E paging out of hours. |
