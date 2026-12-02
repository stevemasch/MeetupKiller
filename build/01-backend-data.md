# MeetupKiller — Backend & Data Build Spec v1.0

Status: build-ready. Supersedes Appendix G (data model) and PRD §6.1 (API prose). Authority order: this file for schema, contract and enums; openapi.yaml for wire shapes; PRD §4 for behaviour. Where they disagree, §9 records the ruling.

Scope: Postgres 15 + PostGIS, one modular monolith (apps/web) plus one worker (apps/worker), Base L2 write path, 37 canonical API paths, 3 Tenerife launch cities, 10k events / 100k RSVPs. Money is bigint USDC base units (6 dp) everywhere, never numeric or float. Time is timestamptz, serialized RFC3339 UTC with milliseconds. Geo is geography(Point,4326) at 6 dp.

## 1. Data Model v1.0

### 1.1 Conventions

- Primary keys uuid v4 via gen_random_uuid(); no serial PKs except append-only log sequences.
- Status columns are text with CHECK constraints, never native Postgres enums: adding a value to a CHECK is a plain migration, while ALTER TYPE cannot be used in the transaction that uses the new value.
- created_at timestamptz NOT NULL DEFAULT now() is implicit on every table unless listed; mutable hub tables carry updated_at.
- Soft delete only where history is required (users, events, groups); money, ledger, moderation and transparency rows are never deleted.
- Indexes shown are the ones the stated query patterns need: GIST for radius, keyset (sort_key, id) for every list, queue age for moderation, window counters for caps. No OFFSET pagination anywhere.
- Attendance, escrow, payout and attribution rows are append-only; balances are SUMs over the ledger, never a mutable column, so an indexer rewind recomputes them exactly.

### 1.2 Identity and auth

```sql
CREATE TABLE users (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), display_name text NOT NULL,
  status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','suspended','deleted')),
  locale text NOT NULL DEFAULT 'es-ES' CHECK (locale IN ('es-ES','en','de')), reputation_score int NOT NULL DEFAULT 0,
  home_geo geography(Point,4326), is_moderator boolean NOT NULL DEFAULT false,
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now(),
  deleted_at timestamptz, anonymized_at timestamptz);
CREATE TABLE user_identities (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  kind text NOT NULL CHECK (kind IN ('email','phone','google','apple')), value_hash bytea NOT NULL,
  value_enc bytea NOT NULL, verified_at timestamptz, is_primary boolean NOT NULL DEFAULT false,
  created_at timestamptz NOT NULL DEFAULT now()); CREATE UNIQUE INDEX identities_kind_value ON user_identities (kind, value_hash); CREATE UNIQUE INDEX identities_one_primary ON user_identities (user_id) WHERE is_primary;
CREATE TABLE wallets (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  address text NOT NULL CHECK (address ~ '^0x[0-9a-f]{40}$'), salt text NOT NULL,
  wallet_type text NOT NULL CHECK (wallet_type IN ('smartwallet','passkey','external')),
  is_primary boolean NOT NULL DEFAULT false, linked_at timestamptz NOT NULL DEFAULT now(), revoked_at timestamptz); CREATE UNIQUE INDEX wallets_address ON wallets (lower(address)); CREATE UNIQUE INDEX wallets_one_primary ON wallets (user_id) WHERE is_primary AND revoked_at IS NULL;
CREATE TABLE passkey_credentials (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  credential_id text NOT NULL, public_key bytea NOT NULL, sign_count bigint NOT NULL DEFAULT 0, aaguid text,
  transports text[], backup_eligible boolean NOT NULL DEFAULT false, rp_id text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(), last_used_at timestamptz, revoked_at timestamptz); CREATE UNIQUE INDEX passkey_credential ON passkey_credentials (credential_id);
CREATE TABLE auth_sessions (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid REFERENCES users(id) ON DELETE CASCADE,
  guest_id uuid, wallet_address text, token_hash bytea NOT NULL,
  scope text NOT NULL DEFAULT 'full' CHECK (scope IN ('full','guest','step_up')), scoped_event_id uuid,
  rotated_from uuid REFERENCES auth_sessions(id), created_at timestamptz NOT NULL DEFAULT now(),
  last_used_at timestamptz NOT NULL DEFAULT now(), expires_at timestamptz NOT NULL, revoked_at timestamptz,
  ip inet, user_agent text, CHECK (user_id IS NOT NULL OR guest_id IS NOT NULL)); CREATE UNIQUE INDEX sessions_token ON auth_sessions (token_hash); CREATE INDEX sessions_user_live ON auth_sessions (user_id, expires_at) WHERE revoked_at IS NULL;
CREATE TABLE otp_requests (id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  channel text NOT NULL CHECK (channel IN ('sms','email')),
  purpose text NOT NULL CHECK (purpose IN ('login','guest_rsvp','report','recovery')),
  destination_hash bytea NOT NULL, destination_enc bytea NOT NULL, code_hash bytea NOT NULL,
  attempts int NOT NULL DEFAULT 0, max_attempts int NOT NULL DEFAULT 5,
  provider text NOT NULL CHECK (provider IN ('vonage','twilio','resend','postmark')), provider_ref text,
  failover_from text, event_id uuid REFERENCES events(id), created_at timestamptz NOT NULL DEFAULT now(),
  expires_at timestamptz NOT NULL, consumed_at timestamptz, request_ip inet); CREATE INDEX otp_dest_window ON otp_requests (destination_hash, created_at DESC); CREATE INDEX otp_spend_by_purpose ON otp_requests (provider, purpose, created_at DESC);
CREATE TABLE guests (id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  contact_type text NOT NULL CHECK (contact_type IN ('phone','email')), contact_hash bytea NOT NULL,
  contact_enc bytea NOT NULL, locale text NOT NULL DEFAULT 'es-ES', verified_at timestamptz NOT NULL,
  claimed_by_user_id uuid REFERENCES users(id), created_at timestamptz NOT NULL DEFAULT now(), deleted_at timestamptz); CREATE UNIQUE INDEX guests_contact ON guests (contact_type, contact_hash);
CREATE TABLE account_recovery_requests (id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  method text NOT NULL CHECK (method IN ('email_otp','coinbase_smart_wallet')),
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','timelock','completed','cancelled','expired')),
  executes_after timestamptz, completed_at timestamptz, created_at timestamptz NOT NULL DEFAULT now());
```

### 1.3 Places and taxonomy

```sql
CREATE TABLE cities (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), slug text NOT NULL UNIQUE, name_es text NOT NULL,
  name_en text NOT NULL, country_code char(2) NOT NULL DEFAULT 'ES', timezone text NOT NULL DEFAULT 'Atlantic/Canary',
  geo geography(Point,4326) NOT NULL, is_launch_city boolean NOT NULL DEFAULT false, centroid_radius_m int NOT NULL DEFAULT 12000);
CREATE TABLE venues (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), city_id uuid NOT NULL REFERENCES cities(id),
  name text NOT NULL, geo geography(Point,4326) NOT NULL, address text, verified_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX venues_geo ON venues USING gist (geo);
CREATE TABLE categories (slug text PRIMARY KEY, label_es text NOT NULL, label_en text NOT NULL, label_de text NOT NULL,
  sort_order int NOT NULL, is_active boolean NOT NULL DEFAULT true, alias_of text REFERENCES categories(slug));
CREATE TABLE tags (slug text PRIMARY KEY, usage_count int NOT NULL DEFAULT 0, is_suggested boolean NOT NULL DEFAULT false,
  is_blocked boolean NOT NULL DEFAULT false, blocked_reason text); CREATE INDEX tags_suggest ON tags (usage_count DESC) WHERE is_blocked = false;
```

### 1.4 Groups, membership, invites

```sql
CREATE TABLE groups (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), owner_user_id uuid NOT NULL REFERENCES users(id),
  name text NOT NULL CHECK (char_length(name) BETWEEN 1 AND 120), description text,
  category_slug text NOT NULL REFERENCES categories(slug),
  tags text[] NOT NULL DEFAULT '{}' CHECK (array_length(tags,1) IS NULL OR array_length(tags,1) <= 5),
  home_geo geography(Point,4326), city_id uuid REFERENCES cities(id),
  visibility text NOT NULL DEFAULT 'open' CHECK (visibility IN ('open','closed','secret')),
  status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','pending_review','hidden','removed')),
  slug text UNIQUE, logo_asset_id uuid, banner_asset_id uuid, sponsor_campaign_id uuid, onchain_anchor_tx text,
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX groups_owner ON groups (owner_user_id, status); CREATE INDEX groups_keyset ON groups (status, created_at DESC, id DESC);
CREATE TABLE group_memberships (group_id uuid NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role text NOT NULL CHECK (role IN ('admin','co_organizer','member')), scopes text[] NOT NULL DEFAULT '{}',
  status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','invited','removed')),
  joined_at timestamptz, created_at timestamptz NOT NULL DEFAULT now(), PRIMARY KEY (group_id, user_id),
  CHECK (role <> 'co_organizer' OR cardinality(scopes) > 0)); CREATE INDEX memberships_user ON group_memberships (user_id, status);
CREATE TABLE group_invites (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), group_id uuid NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
  invited_by uuid NOT NULL REFERENCES users(id), channel text NOT NULL CHECK (channel IN ('email','phone','link')),
  target_hash bytea, role text NOT NULL DEFAULT 'member' CHECK (role IN ('admin','co_organizer','member')),
  scopes text[] NOT NULL DEFAULT '{}', token_hash bytea NOT NULL UNIQUE,
  status text NOT NULL DEFAULT 'issued' CHECK (status IN ('issued','accepted','expired','revoked')),
  created_at timestamptz NOT NULL DEFAULT now(), expires_at timestamptz NOT NULL, accepted_at timestamptz); CREATE INDEX invites_open ON group_invites (group_id, expires_at) WHERE status = 'issued';
CREATE TABLE organizer_verifications (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id),
  venue_id uuid REFERENCES venues(id), badge text NOT NULL CHECK (badge IN ('unverified','verified','venue_affiliated')),
  scope_kind text NOT NULL CHECK (scope_kind IN ('municipio','neighborhood','venue')), scope_value text NOT NULL,
  evidence_ref text, status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','approved','rejected','expired')),
  decided_by uuid REFERENCES users(id), decided_at timestamptz, expires_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (user_id, scope_kind, scope_value));
```

### 1.5 Events, series, RSVP

```sql
CREATE TABLE event_series (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), group_id uuid REFERENCES groups(id) ON DELETE CASCADE,
  rrule text NOT NULL, timezone text NOT NULL DEFAULT 'Atlantic/Canary', template jsonb NOT NULL, until timestamptz,
  created_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE events (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), group_id uuid REFERENCES groups(id) ON DELETE SET NULL,
  organizer_user_id uuid NOT NULL REFERENCES users(id), series_id uuid REFERENCES event_series(id),
  parent_event_id uuid REFERENCES events(id), title text NOT NULL CHECK (char_length(title) BETWEEN 1 AND 140),
  description text, category_slug text NOT NULL REFERENCES categories(slug),
  tags text[] NOT NULL DEFAULT '{}' CHECK (array_length(tags,1) IS NULL OR array_length(tags,1) <= 5),
  starts_at timestamptz NOT NULL, ends_at timestamptz, timezone text NOT NULL DEFAULT 'Atlantic/Canary',
  geo geography(Point,4326) NOT NULL, geohash_5 text NOT NULL, geohash_6 text NOT NULL, geohash_7 text NOT NULL,
  city_id uuid REFERENCES cities(id), venue_id uuid REFERENCES venues(id), address text,
  address_visibility text NOT NULL DEFAULT 'post_rsvp' CHECK (address_visibility IN ('public','post_rsvp','private')),
  capacity int CHECK (capacity IS NULL OR capacity > 0),
  visibility text NOT NULL DEFAULT 'public' CHECK (visibility IN ('public','unlisted','private')),
  status text NOT NULL DEFAULT 'draft' CHECK (status IN ('draft','pending_review','published','hidden','cancelled')),
  ticketed boolean NOT NULL DEFAULT false, content_hash bytea, classification_score numeric(4,3),
  solo_friendly boolean NOT NULL DEFAULT false, local_mode boolean NOT NULL DEFAULT false,
  checkin_opens_at timestamptz, checkin_closes_at timestamptz, source_id uuid, source_event_id text,
  dedupe_key text, is_native boolean NOT NULL DEFAULT true, published_at timestamptz, cancelled_at timestamptz,
  completed_at timestamptz, created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now(),
  CHECK (ends_at IS NULL OR ends_at >= starts_at)); CREATE INDEX events_geo ON events USING gist (geo); CREATE INDEX events_cell_keyset ON events (geohash_5, status, starts_at, id); CREATE INDEX events_keyset ON events (status, starts_at, id) WHERE visibility = 'public';
CREATE INDEX events_group_time ON events (group_id, starts_at DESC); CREATE UNIQUE INDEX events_dedupe ON events (dedupe_key) WHERE dedupe_key IS NOT NULL;
CREATE INDEX events_settle_scan ON events (ends_at) WHERE status = 'published' AND ticketed;
CREATE TABLE event_completion_attestations (id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id uuid NOT NULL UNIQUE REFERENCES events(id) ON DELETE CASCADE, attested_by uuid NOT NULL REFERENCES users(id),
  verified_checkin_count int NOT NULL, note text, created_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE rsvps (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  user_id uuid REFERENCES users(id), guest_id uuid REFERENCES guests(id), ticket_tier_id uuid,
  status text NOT NULL CHECK (status IN ('yes','no','waitlisted','cancelled')),
  source text NOT NULL DEFAULT 'app' CHECK (source IN ('app','guest_link','organizer','import','api')),
  party_size int NOT NULL DEFAULT 1 CHECK (party_size BETWEEN 1 AND 10), idempotency_key text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now(), cancelled_at timestamptz,
  CHECK (num_nonnulls(user_id, guest_id) = 1)); CREATE UNIQUE INDEX rsvps_attendee ON rsvps (event_id, COALESCE(user_id, guest_id)); CREATE UNIQUE INDEX rsvps_idem ON rsvps (idempotency_key); CREATE INDEX rsvps_event_live ON rsvps (event_id, created_at, id) WHERE status IN ('yes','waitlisted'); CREATE INDEX rsvps_user ON rsvps (user_id, created_at DESC);
CREATE TABLE event_counters (event_id uuid PRIMARY KEY REFERENCES events(id) ON DELETE CASCADE,
  attendee_count int NOT NULL DEFAULT 0, waitlist_count int NOT NULL DEFAULT 0,
  updated_at timestamptz NOT NULL DEFAULT now());
```

### 1.6 Waitlist and attendance

```sql
CREATE TABLE waitlist_entries (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  rsvp_id uuid NOT NULL REFERENCES rsvps(id) ON DELETE CASCADE, tier_id uuid, position int NOT NULL,
  status text NOT NULL DEFAULT 'waiting' CHECK (status IN ('waiting','promoted','hold_expired','converted','cancelled')),
  enqueued_at timestamptz NOT NULL DEFAULT now(), promoted_at timestamptz, hold_expires_at timestamptz, resolved_at timestamptz); CREATE UNIQUE INDEX waitlist_position ON waitlist_entries
  (event_id, COALESCE(tier_id,'00000000-0000-0000-0000-000000000000'::uuid), position); CREATE INDEX waitlist_fifo ON waitlist_entries (event_id, enqueued_at, id) WHERE status = 'waiting';
CREATE INDEX waitlist_holds ON waitlist_entries (hold_expires_at) WHERE status = 'promoted';
CREATE TABLE checkins (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  rsvp_id uuid REFERENCES rsvps(id), user_id uuid REFERENCES users(id), guest_id uuid REFERENCES guests(id), ticket_id uuid,
  method text NOT NULL CHECK (method IN ('qr','code','organizer_manual','offline_batch')),
  status text NOT NULL CHECK (status IN ('pending','verified','late','rejected')),
  scanned_by uuid REFERENCES users(id), device_id text, client_scanned_at timestamptz,
  received_at timestamptz NOT NULL DEFAULT now(), offline_batch_id text, verified_at timestamptz,
  rejection_reason text, reputation_applied boolean NOT NULL DEFAULT false,
  checkin_window_ok boolean NOT NULL DEFAULT true, CHECK (num_nonnulls(user_id, guest_id, ticket_id) > 0)); CREATE UNIQUE INDEX checkins_ticket_once ON checkins (ticket_id) WHERE ticket_id IS NOT NULL AND status <> 'rejected';
CREATE UNIQUE INDEX checkins_attendee_once ON checkins (event_id, user_id) WHERE user_id IS NOT NULL AND status IN ('verified','late'); CREATE INDEX checkins_event_list ON checkins (event_id, received_at DESC, id DESC); CREATE INDEX checkins_rep_pending ON checkins (received_at) WHERE reputation_applied = false;
CREATE TABLE reputation_ledger (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  event_id uuid REFERENCES events(id), delta int NOT NULL,
  reason text NOT NULL CHECK (reason IN ('verified_attendance','no_show','violation_removal','spam_event','manual_adjust')),
  source_kind text NOT NULL CHECK (source_kind IN ('checkin','event_settlement','moderation','admin')),
  source_id uuid, batch_id uuid, attestation_uid text, applied_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX reputation_user ON reputation_ledger (user_id, applied_at DESC); CREATE INDEX reputation_unbatched ON reputation_ledger (applied_at) WHERE batch_id IS NULL;
CREATE TABLE attestation_batches (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), merkle_root bytea NOT NULL,
  item_count int NOT NULL, schema_kind text NOT NULL CHECK (schema_kind IN ('attendance','organizer_rep')),
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','submitted','confirmed','failed')),
  tx_hash text, block_number bigint, gas_usdc bigint, submitted_at timestamptz, confirmed_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now());
```

### 1.7 Tickets, orders, payments, refunds

```sql
CREATE TABLE ticket_tiers (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  name text NOT NULL, price_usdc bigint NOT NULL CHECK (price_usdc >= 0), supply int NOT NULL CHECK (supply > 0),
  sold_count int NOT NULL DEFAULT 0, per_order_limit int NOT NULL DEFAULT 4,
  transfer_policy text NOT NULL DEFAULT 'one' CHECK (transfer_policy IN ('none','one','open')), max_transfers int NOT NULL DEFAULT 1,
  refund_rule text NOT NULL DEFAULT 'full_until_48h_half_until_24h', refundable_until timestamptz,
  partial_refund_until timestamptz, rule_locked_at timestamptz, sale_start timestamptz, sale_end timestamptz,
  tier_order int NOT NULL DEFAULT 0, created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (event_id, name)); CREATE INDEX tiers_sale ON ticket_tiers (event_id, tier_order);
CREATE TABLE ticket_orders (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id),
  tier_id uuid NOT NULL REFERENCES ticket_tiers(id), buyer_user_id uuid NOT NULL REFERENCES users(id),
  quantity int NOT NULL DEFAULT 1 CHECK (quantity > 0), subtotal_usdc bigint NOT NULL, platform_fee_usdc bigint NOT NULL,
  processing_fee_usdc bigint NOT NULL DEFAULT 0, total_usdc bigint NOT NULL, fee_bps int NOT NULL DEFAULT 100,
  payment_rail text NOT NULL CHECK (payment_rail IN ('card','apple_pay','usdc')),
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','paid','failed','expired','refunded','partially_refunded')),
  idempotency_key text NOT NULL UNIQUE, onramp_ref text, paid_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX orders_event_status ON ticket_orders (event_id, status, created_at DESC);
CREATE TABLE ticket_payments (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), order_id uuid NOT NULL REFERENCES ticket_orders(id) ON DELETE CASCADE,
  provider text NOT NULL CHECK (provider IN ('coinbase_onramp','stripe','circle','wallet_usdc')), provider_ref text NOT NULL UNIQUE,
  amount_fiat_minor bigint, fiat_currency text, fx_rate numeric(18,8), usdc_received bigint NOT NULL,
  status text NOT NULL CHECK (status IN ('initiated','settled','failed','reversed')), webhook_payload jsonb,
  settled_at timestamptz, created_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE tickets (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id),
  tier_id uuid REFERENCES ticket_tiers(id), order_id uuid REFERENCES ticket_orders(id), owner_user_id uuid REFERENCES users(id),
  owner_guest_id uuid REFERENCES guests(id), owner_wallet text, token_id text UNIQUE,
  status text NOT NULL DEFAULT 'minted' CHECK (status IN ('minted','transferred','used','refunded','void')),
  face_value_usdc bigint NOT NULL DEFAULT 0, transfer_count int NOT NULL DEFAULT 0, qr_nonce uuid NOT NULL UNIQUE,
  qr_payload_hash bytea NOT NULL, qr_key_version int NOT NULL DEFAULT 1, nonce_used_at timestamptz, minted_tx text,
  used_at timestamptz, refunded_at timestamptz, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX tickets_owner ON tickets (owner_user_id, created_at DESC, id DESC); CREATE INDEX tickets_event ON tickets (event_id, status);
CREATE TABLE ticket_transfers (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), ticket_id uuid NOT NULL REFERENCES tickets(id),
  from_user_id uuid NOT NULL REFERENCES users(id), to_user_id uuid NOT NULL REFERENCES users(id), tx_hash text,
  face_cap_usdc bigint NOT NULL, created_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE refunds (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), order_id uuid REFERENCES ticket_orders(id),
  ticket_id uuid REFERENCES tickets(id), amount_usdc bigint NOT NULL CHECK (amount_usdc > 0),
  fee_refunded_usdc bigint NOT NULL DEFAULT 0,
  reason text NOT NULL CHECK (reason IN ('organizer_cancel','attendee_cancel','zero_checkin','dispute','system')),
  rule_applied text, status text NOT NULL DEFAULT 'requested'
    CHECK (status IN ('requested','approved','denied','sent','confirmed','failed')),
  requested_by uuid REFERENCES users(id), decided_by uuid REFERENCES users(id), tx_hash text, failure_reason text,
  settlement_batch_id uuid, created_at timestamptz NOT NULL DEFAULT now(), decided_at timestamptz, settled_at timestamptz,
  CHECK (order_id IS NOT NULL OR ticket_id IS NOT NULL)); CREATE INDEX refunds_open ON refunds (created_at) WHERE status IN ('requested','approved','sent','failed'); CREATE UNIQUE INDEX refunds_ticket_once ON refunds (ticket_id) WHERE status <> 'denied';
```

### 1.8 Escrow and payout ledger

```sql
CREATE TABLE escrows (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), scope_kind text NOT NULL CHECK (scope_kind IN ('campaign','event')),
  scope_id uuid NOT NULL, chain_id int NOT NULL DEFAULT 8453, contract_address text NOT NULL, onchain_escrow_id text NOT NULL,
  asset text NOT NULL DEFAULT 'USDC',
  state text NOT NULL DEFAULT 'open' CHECK (state IN ('open','sealed','pending_release','released','refunded','disputed')),
  created_at timestamptz NOT NULL DEFAULT now(), closed_at timestamptz, UNIQUE (scope_kind, scope_id));
CREATE TABLE escrow_ledger (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, chain_id int NOT NULL DEFAULT 8453,
  tx_hash text NOT NULL, log_index int NOT NULL, block_number bigint NOT NULL, escrow_id uuid NOT NULL REFERENCES escrows(id),
  scope_kind text NOT NULL, scope_id uuid NOT NULL,
  entry_type text NOT NULL CHECK (entry_type IN ('lock','release','refund','fee_split','sweep_out','adjustment')),
  amount_usdc bigint NOT NULL, fee_usdc bigint NOT NULL DEFAULT 0, counterparty text, memo text,
  created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (chain_id, tx_hash, log_index)); CREATE INDEX escrow_ledger_scope ON escrow_ledger (scope_kind, scope_id, block_number, log_index);
CREATE TABLE settlement_batches (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), scope_kind text NOT NULL
  CHECK (scope_kind IN ('campaign','event')), scope_id uuid NOT NULL, oracle_key_id text NOT NULL, merkle_root bytea NOT NULL,
  amount_usdc bigint NOT NULL, fill_count int NOT NULL DEFAULT 0, proof_published_at timestamptz NOT NULL DEFAULT now(),
  dispute_deadline timestamptz NOT NULL, status text NOT NULL DEFAULT 'proposed'
    CHECK (status IN ('proposed','disputed','executed','excluded','failed')),
  disputed_fill_ids uuid[], tx_hash text, executed_at timestamptz, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX settlement_open ON settlement_batches (dispute_deadline) WHERE status = 'proposed';
CREATE TABLE payouts (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id),
  creator_user_id uuid NOT NULL REFERENCES users(id), escrow_id uuid NOT NULL REFERENCES escrows(id),
  settlement_batch_id uuid REFERENCES settlement_batches(id), gross_usdc bigint NOT NULL, ticket_fee_bps int NOT NULL,
  ticket_fee_usdc bigint NOT NULL, net_usdc bigint NOT NULL,
  status text NOT NULL DEFAULT 'accrued' CHECK (status IN ('accrued','released','fiat_pending','fiat_paid','on_hold','reversed')),
  release_tx text, fiat_reference text, fiat_amount_eur bigint, reconciled_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(), released_at timestamptz); CREATE INDEX payouts_creator ON payouts (creator_user_id, created_at DESC); CREATE INDEX payouts_fiat_queue ON payouts (created_at) WHERE status = 'fiat_pending';
CREATE TABLE fee_config (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), scope text NOT NULL
  CHECK (scope IN ('global','category','city','event')), scope_value text, ad_fee_bps int NOT NULL DEFAULT 500,
  ticket_fee_bps int NOT NULL DEFAULT 100, effective_from timestamptz NOT NULL DEFAULT now(), announced_at timestamptz,
  changed_by uuid REFERENCES users(id), changelog_ref text, UNIQUE (scope, scope_value, effective_from));
```

### 1.9 Advertisers, creatives, campaigns

```sql
CREATE TABLE ad_accounts (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL UNIQUE REFERENCES users(id),
  company_name text NOT NULL, billing_country char(2), landing_domain text NOT NULL,
  allowlist_status text NOT NULL DEFAULT 'pending' CHECK (allowlist_status IN ('pending','approved','rejected','suspended')),
  identity_verified_at timestamptz, domain_verified_at timestamptz, rejection_reason text, reviewed_by uuid REFERENCES users(id),
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE ad_creatives (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), ad_account_id uuid NOT NULL REFERENCES ad_accounts(id) ON DELETE CASCADE,
  headline text, body text, click_url text NOT NULL CHECK (click_url ~ '^https://'), image_asset_id uuid,
  width_px int, height_px int, alt_text text, status text NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending','approved','rejected','retired')),
  reject_code text, landing_scan_result jsonb, review_notes text, reviewed_by uuid REFERENCES users(id),
  reviewed_at timestamptz, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX creatives_review ON ad_creatives (created_at) WHERE status = 'pending';
CREATE TABLE campaigns (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), ad_account_id uuid NOT NULL REFERENCES ad_accounts(id),
  advertiser_user_id uuid NOT NULL REFERENCES users(id), name text NOT NULL, creative_id uuid REFERENCES ad_creatives(id),
  landing_url text NOT NULL, keywords text[] NOT NULL DEFAULT '{}', category_slugs text[] NOT NULL DEFAULT '{}',
  geo geography(Point,4326), radius_m int, city_ids uuid[], max_bid_usdc bigint NOT NULL CHECK (max_bid_usdc > 0),
  budget_usdc bigint NOT NULL CHECK (budget_usdc > 0), daily_budget_usdc bigint, fixed_price_usdc bigint NOT NULL DEFAULT 0,
  fee_bps int NOT NULL DEFAULT 500, status text NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft','pending_approval','active','paused','exhausted','withdrawn')),
  starts_at timestamptz, ends_at timestamptz, approved_at timestamptz, paused_reason text, escrow_id uuid REFERENCES escrows(id),
  created_at timestamptz NOT NULL DEFAULT now(), updated_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX campaigns_eligible ON campaigns (status) WHERE status = 'active';
CREATE INDEX campaigns_advertiser ON campaigns (advertiser_user_id, created_at DESC); CREATE INDEX campaigns_geo ON campaigns USING gist (geo);
CREATE TABLE campaign_targets (campaign_id uuid NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE, raw_term text NOT NULL,
  norm_term text NOT NULL, match_kind text NOT NULL DEFAULT 'keyword' CHECK (match_kind IN ('keyword','category','tag')),
  PRIMARY KEY (campaign_id, norm_term, match_kind)); CREATE INDEX campaign_targets_lookup ON campaign_targets (norm_term);
```

### 1.10 Fills, impressions, clicks, attribution, caps

```sql
CREATE TABLE ad_fills (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), campaign_id uuid NOT NULL REFERENCES campaigns(id),
  request_id text NOT NULL, surface text NOT NULL CHECK (surface IN ('search_list','event_detail')),
  event_id uuid REFERENCES events(id), context_key text NOT NULL, price_usdc bigint NOT NULL, fee_usdc bigint NOT NULL,
  rank_score numeric(20,6) NOT NULL, competing_campaigns int NOT NULL DEFAULT 0, idempotency_key text NOT NULL UNIQUE,
  served_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX fills_campaign_time ON ad_fills (campaign_id, served_at DESC); CREATE INDEX fills_event ON ad_fills (event_id, served_at DESC);
CREATE TABLE ad_impressions (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), fill_id uuid NOT NULL UNIQUE REFERENCES ad_fills(id) ON DELETE CASCADE,
  campaign_id uuid NOT NULL REFERENCES campaigns(id), event_id uuid REFERENCES events(id), user_key text NOT NULL,
  viewable boolean NOT NULL DEFAULT false, viewable_ms int NOT NULL DEFAULT 0,
  billable boolean GENERATED ALWAYS AS (viewable AND viewable_ms >= 1000) STORED, price_usdc bigint NOT NULL,
  fee_usdc bigint NOT NULL DEFAULT 0, billed_at timestamptz, exclusion_code text, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX impressions_campaign_day ON ad_impressions (campaign_id, created_at DESC); CREATE INDEX impressions_attrib ON ad_impressions (user_key, created_at DESC);
CREATE TABLE ad_clicks (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), fill_id uuid REFERENCES ad_fills(id),
  campaign_id uuid NOT NULL REFERENCES campaigns(id), event_id uuid REFERENCES events(id), user_key text NOT NULL,
  target_url text NOT NULL, counted boolean NOT NULL DEFAULT true, exclusion_code text,
  created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX clicks_dedupe ON ad_clicks (campaign_id, user_key, created_at DESC); CREATE INDEX clicks_campaign_day ON ad_clicks (campaign_id, created_at DESC) WHERE counted;
CREATE TABLE ad_attributions (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), campaign_id uuid NOT NULL REFERENCES campaigns(id),
  touch_kind text NOT NULL CHECK (touch_kind IN ('impression','click')), impression_id uuid REFERENCES ad_impressions(id),
  click_id uuid REFERENCES ad_clicks(id), event_id uuid NOT NULL REFERENCES events(id), user_key text NOT NULL,
  rsvp_id uuid REFERENCES rsvps(id), ticket_id uuid REFERENCES tickets(id), attendance_id uuid REFERENCES checkins(id),
  touch_at timestamptz NOT NULL, verified_at timestamptz, window_days int NOT NULL,
  counted boolean NOT NULL DEFAULT false, disqualified_reason text,
  created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (campaign_id, user_key, event_id)); CREATE INDEX attributions_event ON ad_attributions (event_id, counted);
CREATE TABLE frequency_counters (campaign_id uuid NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE, user_key text NOT NULL,
  scope text NOT NULL CHECK (scope IN ('impression','click')),
  window_kind text NOT NULL CHECK (window_kind IN ('30min','hour','day')), window_start timestamptz NOT NULL,
  counter int NOT NULL DEFAULT 0, PRIMARY KEY (campaign_id, user_key, scope, window_kind, window_start));
CREATE TABLE campaign_stats_daily (campaign_id uuid NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE, day date NOT NULL,
  impressions int NOT NULL DEFAULT 0, clicks int NOT NULL DEFAULT 0, attributed int NOT NULL DEFAULT 0,
  spend_usdc bigint NOT NULL DEFAULT 0, fills int NOT NULL DEFAULT 0, PRIMARY KEY (campaign_id, day));
```

### 1.11 Moderation, blocklist, transparency

```sql
CREATE TABLE reports (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), reporter_user_id uuid REFERENCES users(id),
  reporter_guest_id uuid REFERENCES guests(id), reporter_contact_hash bytea,
  target_type text NOT NULL CHECK (target_type IN ('event','ad','user','media')), target_id uuid NOT NULL,
  reason text NOT NULL CHECK (reason IN ('spam','scam','illegal','unsafe','other')), evidence_text text, evidence_asset_id uuid,
  status text NOT NULL DEFAULT 'received' CHECK (status IN ('received','queued','decided','withdrawn')),
  moderation_item_id uuid, acknowledged_at timestamptz NOT NULL DEFAULT now(), created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX reports_target ON reports (target_type, target_id, created_at DESC);
CREATE TABLE moderation_items (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), queue text NOT NULL
  CHECK (queue IN ('pre_publish','community_reports','legal_takedown','appeals')),
  source text NOT NULL CHECK (source IN ('classifier','report','takedown_notice','appeal','internal')),
  target_type text NOT NULL CHECK (target_type IN ('event','ad','user','media','group')), target_id uuid NOT NULL,
  report_id uuid REFERENCES reports(id), severity text NOT NULL CHECK (severity IN ('low','medium','high','critical')),
  city_id uuid REFERENCES cities(id), category_slug text REFERENCES categories(slug),
  status text NOT NULL DEFAULT 'queued' CHECK (status IN ('queued','approved','rejected','hidden','blocklisted','escalated')),
  classifier_scores jsonb NOT NULL DEFAULT '{}', classifier_version text, sla_due_at timestamptz NOT NULL,
  assigned_to uuid REFERENCES users(id), created_at timestamptz NOT NULL DEFAULT now(), decided_at timestamptz); CREATE UNIQUE INDEX mi_one_open_per_target ON moderation_items (target_type, target_id, queue) WHERE status = 'queued';
CREATE INDEX mi_queue_age ON moderation_items (queue, created_at) WHERE status = 'queued';
CREATE INDEX mi_sla ON moderation_items (sla_due_at) WHERE status = 'queued';
CREATE INDEX mi_target ON moderation_items (target_type, target_id);
CREATE TABLE moderation_decisions (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), item_id uuid NOT NULL REFERENCES moderation_items(id) ON DELETE CASCADE,
  reviewer_id uuid NOT NULL REFERENCES users(id),
  action text NOT NULL CHECK (action IN ('approve','reject','hide','blocklist','escalate','reinstate')),
  reason_code text NOT NULL, notes text, appealable boolean NOT NULL DEFAULT true, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX decisions_item ON moderation_decisions (item_id, created_at);
CREATE TABLE appeals (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), item_id uuid NOT NULL REFERENCES moderation_items(id) ON DELETE CASCADE,
  decision_id uuid REFERENCES moderation_decisions(id), appellant_user_id uuid NOT NULL REFERENCES users(id), grounds text NOT NULL,
  status text NOT NULL DEFAULT 'open' CHECK (status IN ('open','upheld','denied','withdrawn')), sla_due_at timestamptz NOT NULL,
  decided_by uuid REFERENCES users(id), decided_at timestamptz, decision_note text,
  created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (item_id, appellant_user_id)); CREATE INDEX appeals_open ON appeals (created_at) WHERE status = 'open';
CREATE TABLE blocklist_entries (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), hash_or_id text NOT NULL,
  entry_kind text NOT NULL CHECK (entry_kind IN ('content_hash','entity_id','domain')),
  target_type text NOT NULL CHECK (target_type IN ('event','ad','user','media','group','url')), reason_code text NOT NULL,
  legal_basis text, source_item_id uuid REFERENCES moderation_items(id), appended_by uuid NOT NULL REFERENCES users(id),
  signature bytea NOT NULL, key_id text NOT NULL, appended_at timestamptz NOT NULL DEFAULT now(),
  enforced_at timestamptz, revoked_at timestamptz, UNIQUE (hash_or_id, target_type)); CREATE INDEX blocklist_lookup ON blocklist_entries (hash_or_id) WHERE revoked_at IS NULL;
CREATE INDEX blocklist_lag ON blocklist_entries (appended_at) WHERE enforced_at IS NULL;
CREATE TABLE transparency_log (seq bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  entry_id uuid NOT NULL UNIQUE DEFAULT gen_random_uuid(),
  entry_type text NOT NULL CHECK (entry_type IN ('blocklist.appended','moderation.decision','fee.change','takedown.receipt')),
  payload jsonb NOT NULL, prev_hash bytea, entry_hash bytea NOT NULL UNIQUE, signature bytea NOT NULL, key_id text NOT NULL,
  reviewer_id uuid, target_ref text, appended_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX transparency_type_time ON transparency_log (entry_type, seq DESC);
CREATE TABLE classifier_runs (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), target_type text NOT NULL, target_id uuid NOT NULL,
  stage text NOT NULL CHECK (stage IN ('text','image','csam_hash','landing_page')), model text NOT NULL,
  model_version text NOT NULL, scores jsonb NOT NULL, verdict text NOT NULL CHECK (verdict IN ('pass','flag','block')),
  latency_ms int, cost_usd_micros bigint, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX classifier_runs_target ON classifier_runs (target_type, target_id); CREATE INDEX classifier_runs_retention ON classifier_runs (created_at);
```

### 1.12 Aggregation supply

```sql
CREATE TABLE sources (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), platform text NOT NULL, source_name text NOT NULL,
  connector_type text NOT NULL CHECK (connector_type IN
    ('licensed_api','ical','rss','sitemap','schema_org','scrape','forward','submission','agentic')),
  tier int NOT NULL DEFAULT 3, rank int NOT NULL DEFAULT 40,
  status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','paused','broken','retired')), base_url text,
  license_note text, attribution_required boolean NOT NULL DEFAULT true, outbound_only boolean NOT NULL DEFAULT false,
  refresh_sla_minutes int NOT NULL DEFAULT 1440, politeness jsonb NOT NULL DEFAULT '{"rps":0.2,"respect_robots":true}',
  last_run_at timestamptz, last_success_at timestamptz, consecutive_failures int NOT NULL DEFAULT 0,
  created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX sources_due ON sources (last_run_at) WHERE status = 'active';
CREATE TABLE ingestion_runs (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), source_id uuid NOT NULL REFERENCES sources(id),
  started_at timestamptz NOT NULL DEFAULT now(), finished_at timestamptz, items_found int NOT NULL DEFAULT 0,
  items_new int NOT NULL DEFAULT 0, items_merged int NOT NULL DEFAULT 0, items_failed int NOT NULL DEFAULT 0,
  status text NOT NULL DEFAULT 'running' CHECK (status IN ('running','ok','partial','failed')), error text);
CREATE TABLE raw_items (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), source_id uuid NOT NULL REFERENCES sources(id),
  run_id uuid REFERENCES ingestion_runs(id), source_key text NOT NULL, source_url text NOT NULL, payload jsonb NOT NULL,
  content_hash bytea NOT NULL, extracted jsonb, extractor_version text, confidence numeric(4,3),
  normalized_event_id uuid REFERENCES events(id), status text NOT NULL DEFAULT 'new'
    CHECK (status IN ('new','normalized','merged','queued_review','published','expired','rejected')),
  fetched_at timestamptz NOT NULL DEFAULT now(), expires_at timestamptz, UNIQUE (source_id, source_key)); CREATE INDEX raw_items_status ON raw_items (status, fetched_at); CREATE INDEX raw_items_hash ON raw_items (content_hash);
CREATE TABLE dedupe_keys (event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  key_kind text NOT NULL CHECK (key_kind IN ('url','geo_time_title','venue_time','phone_time')), key_value text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(), PRIMARY KEY (key_kind, key_value)); CREATE INDEX dedupe_event ON dedupe_keys (event_id);
CREATE TABLE event_merges (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), from_event_id uuid NOT NULL,
  into_event_id uuid NOT NULL REFERENCES events(id), reason text NOT NULL, score numeric(4,3),
  actor text NOT NULL DEFAULT 'dedupe_worker', created_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE outbound_conversions (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), source_id uuid NOT NULL REFERENCES sources(id),
  event_id uuid NOT NULL REFERENCES events(id), kind text NOT NULL CHECK (kind IN ('click','rsvp_intent','payment_intent')),
  user_key text NOT NULL, affiliate_ref text, settled_month date, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX conversions_source_month ON outbound_conversions (source_id, created_at);
```

### 1.13 Growth: follows, chat, solo match, dues, waivers

```sql
CREATE TABLE follows (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  target_kind text NOT NULL CHECK (target_kind IN ('keyword','category','group','organizer','venue','artist','team','geo')),
  target_id uuid, target_value text, category_slug text REFERENCES categories(slug), geo geography(Point,4326), radius_km int,
  channels text[] NOT NULL DEFAULT '{push}', status text NOT NULL DEFAULT 'active'
    CHECK (status IN ('active','paused','unsubscribed')),
  last_notified_at timestamptz, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX follows_match ON follows (target_kind, target_value) WHERE status = 'active';
CREATE INDEX follows_user ON follows (user_id);
CREATE TABLE push_subscriptions (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  endpoint text NOT NULL UNIQUE, p256dh text NOT NULL, auth text NOT NULL, user_agent text,
  platform text CHECK (platform IN ('chrome_android','safari_ios','desktop','other')), failure_count int NOT NULL DEFAULT 0,
  last_success_at timestamptz, created_at timestamptz NOT NULL DEFAULT now(), revoked_at timestamptz); CREATE INDEX push_user_live ON push_subscriptions (user_id) WHERE revoked_at IS NULL;
CREATE TABLE notification_prefs (user_id uuid PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  channels jsonb NOT NULL DEFAULT '{"push":true,"email":true,"sms":false}', quiet_hours_start time, quiet_hours_end time,
  radius_km int NOT NULL DEFAULT 10, updated_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE notifications (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  kind text NOT NULL, channel text NOT NULL CHECK (channel IN ('push','email','sms')), payload jsonb NOT NULL,
  status text NOT NULL DEFAULT 'queued' CHECK (status IN ('queued','sent','delivered','failed','suppressed')),
  provider_ref text, sent_at timestamptz, error text, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX notifications_queue ON notifications (created_at) WHERE status = 'queued';
CREATE TABLE broadcasts (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), group_id uuid NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
  sent_by uuid NOT NULL REFERENCES users(id), subject text NOT NULL, body text NOT NULL,
  channel text NOT NULL CHECK (channel IN ('email','sms','push')), audience jsonb NOT NULL, scheduled_at timestamptz,
  sent_at timestamptz, recipients int NOT NULL DEFAULT 0, delivered int NOT NULL DEFAULT 0,
  status text NOT NULL DEFAULT 'draft' CHECK (status IN ('draft','scheduled','sending','sent','failed')),
  created_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE chat_threads (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), scope text NOT NULL CHECK (scope IN ('group','event')),
  scope_id uuid NOT NULL, slow_mode_seconds int NOT NULL DEFAULT 0,
  status text NOT NULL DEFAULT 'open' CHECK (status IN ('open','locked','archived')),
  created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (scope, scope_id));
CREATE TABLE chat_messages (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), thread_id uuid NOT NULL REFERENCES chat_threads(id) ON DELETE CASCADE,
  sender_user_id uuid NOT NULL REFERENCES users(id), body text NOT NULL CHECK (char_length(body) <= 2000),
  mentions uuid[] NOT NULL DEFAULT '{}', deleted_at timestamptz, deleted_by uuid REFERENCES users(id),
  created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX chat_recent ON chat_messages (thread_id, created_at DESC, id DESC) WHERE deleted_at IS NULL;
CREATE TABLE solo_optins (event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  user_id uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE, languages text[] NOT NULL DEFAULT '{es}',
  interest_slugs text[] NOT NULL DEFAULT '{}', match_group_id uuid, created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (event_id, user_id));
CREATE TABLE match_groups (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  name text NOT NULL, capacity int NOT NULL DEFAULT 6, host_user_id uuid REFERENCES users(id),
  status text NOT NULL DEFAULT 'forming' CHECK (status IN ('forming','confirmed','dissolved')),
  created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX match_groups_event ON match_groups (event_id, status);
CREATE TABLE dues_tiers (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), group_id uuid NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
  name text NOT NULL, amount_usdc bigint NOT NULL, period text NOT NULL CHECK (period IN ('month','season','year')),
  fee_bps int NOT NULL DEFAULT 100, is_active boolean NOT NULL DEFAULT true,
  created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (group_id, name));
CREATE TABLE dues_subscriptions (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), tier_id uuid NOT NULL REFERENCES dues_tiers(id),
  user_id uuid NOT NULL REFERENCES users(id),
  status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','past_due','cancelled','expired')),
  current_period_start timestamptz NOT NULL, current_period_end timestamptz NOT NULL, cancel_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(), UNIQUE (tier_id, user_id)); CREATE INDEX dues_renewals ON dues_subscriptions (current_period_end) WHERE status = 'active';
CREATE TABLE dues_payments (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), subscription_id uuid NOT NULL REFERENCES dues_subscriptions(id),
  amount_usdc bigint NOT NULL, fee_usdc bigint NOT NULL DEFAULT 0, tx_hash text,
  status text NOT NULL CHECK (status IN ('pending','paid','refunded','failed')), period_start timestamptz NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE waivers (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), group_id uuid REFERENCES groups(id) ON DELETE CASCADE,
  event_id uuid REFERENCES events(id) ON DELETE CASCADE, version int NOT NULL DEFAULT 1, title text NOT NULL,
  body_md text NOT NULL, body_hash bytea NOT NULL, is_required boolean NOT NULL DEFAULT true, locale text NOT NULL DEFAULT 'es-ES',
  created_at timestamptz NOT NULL DEFAULT now(), retired_at timestamptz, CHECK (num_nonnulls(group_id, event_id) = 1));
CREATE TABLE waiver_signatures (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), waiver_id uuid NOT NULL REFERENCES waivers(id),
  user_id uuid NOT NULL REFERENCES users(id), rsvp_id uuid REFERENCES rsvps(id), document_hash bytea NOT NULL,
  signature_hash bytea NOT NULL, signer_name text, ip inet, user_agent text, signed_at timestamptz NOT NULL DEFAULT now(),
  revoked_at timestamptz, UNIQUE (waiver_id, user_id));
```

### 1.14 Media and consent (media pool REQ-060 and lead share REQ-051 share consent_receipts)

```sql
CREATE TABLE media_assets (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), owner_user_id uuid REFERENCES users(id),
  event_id uuid REFERENCES events(id), kind text NOT NULL CHECK (kind IN ('image','video','document','qr')),
  storage_uri text NOT NULL, cdn_url text, content_hash bytea NOT NULL UNIQUE, mime text NOT NULL, bytes bigint NOT NULL,
  width_px int, height_px int, duration_ms int, ipfs_cid text,
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','approved','rejected','takedown')),
  moderation_item_id uuid REFERENCES moderation_items(id), takedown_at timestamptz, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX media_event ON media_assets (event_id, created_at DESC);
CREATE TABLE consent_receipts (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), user_id uuid REFERENCES users(id) ON DELETE CASCADE,
  guest_id uuid REFERENCES guests(id), kind text NOT NULL CHECK (kind IN ('media_pool','lead_share','marketing')),
  event_id uuid REFERENCES events(id), campaign_id uuid REFERENCES campaigns(id), fields jsonb NOT NULL DEFAULT '{}',
  consent_version text NOT NULL, granted boolean NOT NULL, receipt_hash bytea NOT NULL,
  granted_at timestamptz NOT NULL DEFAULT now(), revoked_at timestamptz, CHECK (user_id IS NOT NULL OR guest_id IS NOT NULL)); CREATE UNIQUE INDEX consent_unique ON consent_receipts
  (COALESCE(user_id, guest_id), kind, COALESCE(event_id, campaign_id), consent_version); CREATE INDEX consent_campaign ON consent_receipts (campaign_id) WHERE kind = 'lead_share' AND revoked_at IS NULL;
CREATE TABLE event_media (event_id uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  asset_id uuid NOT NULL REFERENCES media_assets(id) ON DELETE CASCADE, attached_by uuid REFERENCES users(id),
  attach_rule text NOT NULL CHECK (attach_rule IN ('manual','auto_window','auto_geo')), captured_at timestamptz,
  geo geography(Point,4326), created_at timestamptz NOT NULL DEFAULT now(), PRIMARY KEY (event_id, asset_id));
CREATE TABLE lead_deliveries (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), campaign_id uuid NOT NULL REFERENCES campaigns(id),
  endpoint_id uuid, lead_count int NOT NULL, payload_hash bytea NOT NULL,
  status text NOT NULL DEFAULT 'queued' CHECK (status IN ('queued','delivered','failed')),
  delivered_at timestamptz, created_at timestamptz NOT NULL DEFAULT now());
```

### 1.15 Platform: webhooks, idempotency, outbox, chain, paymaster

```sql
CREATE TABLE webhook_endpoints (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), owner_user_id uuid REFERENCES users(id),
  target_url text NOT NULL CHECK (target_url ~ '^https://'), secret_ciphertext bytea NOT NULL, secret_hint text NOT NULL,
  key_id text NOT NULL, event_types text[] NOT NULL,
  status text NOT NULL DEFAULT 'active' CHECK (status IN ('active','disabled')), failure_count int NOT NULL DEFAULT 0,
  disabled_at timestamptz, last_success_at timestamptz, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX webhook_endpoints_active ON webhook_endpoints (status);
CREATE TABLE webhook_deliveries (id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  endpoint_id uuid NOT NULL REFERENCES webhook_endpoints(id) ON DELETE CASCADE, event_type text NOT NULL, payload jsonb NOT NULL,
  dedupe_key text NOT NULL, status text NOT NULL DEFAULT 'queued'
    CHECK (status IN ('queued','delivering','delivered','failed')),
  attempts int NOT NULL DEFAULT 0, next_retry_at timestamptz, last_status_code int, latency_ms int,
  created_at timestamptz NOT NULL DEFAULT now(), delivered_at timestamptz, UNIQUE (endpoint_id, dedupe_key)); CREATE INDEX webhook_due ON webhook_deliveries (next_retry_at) WHERE status IN ('queued','failed');
CREATE TABLE idempotency_keys (key text PRIMARY KEY, user_id uuid REFERENCES users(id), endpoint text NOT NULL,
  request_hash bytea NOT NULL, status text NOT NULL DEFAULT 'in_flight' CHECK (status IN ('in_flight','completed','failed')),
  response_status int, response_body jsonb, created_at timestamptz NOT NULL DEFAULT now(), expires_at timestamptz NOT NULL); CREATE INDEX idem_expiry ON idempotency_keys (expires_at);
CREATE TABLE domain_events (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, event_type text NOT NULL,
  aggregate_type text NOT NULL, aggregate_id uuid NOT NULL, payload jsonb NOT NULL, published_at timestamptz,
  attempts int NOT NULL DEFAULT 0, created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX outbox_unpublished ON domain_events (id) WHERE published_at IS NULL;
CREATE TABLE chain_events (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, chain_id int NOT NULL,
  contract_address text NOT NULL, event_name text NOT NULL, block_number bigint NOT NULL, block_hash text NOT NULL,
  tx_hash text NOT NULL, log_index int NOT NULL, payload jsonb NOT NULL, block_time timestamptz,
  ingested_at timestamptz NOT NULL DEFAULT now(), UNIQUE (chain_id, tx_hash, log_index)); CREATE INDEX chain_events_block ON chain_events (chain_id, block_number);
CREATE TABLE chain_cursors (id text PRIMARY KEY, chain_id int NOT NULL, contract_address text NOT NULL,
  last_scanned_block bigint NOT NULL, last_finalized_block bigint NOT NULL, last_block_hash text NOT NULL,
  finality_confirmations int NOT NULL DEFAULT 12, synced_through_block bigint NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE paymaster_policies (id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  scope text NOT NULL CHECK (scope IN ('global','user','campaign','event')), scope_id uuid, daily_cap_usdc bigint NOT NULL,
  per_user_cap_usdc bigint NOT NULL, monthly_ceiling_usdc bigint NOT NULL DEFAULT 250000000,
  kill_switch boolean NOT NULL DEFAULT false, updated_at timestamptz NOT NULL DEFAULT now());
CREATE TABLE gas_ledger (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, user_op_hash text NOT NULL UNIQUE,
  user_id uuid REFERENCES users(id), scope text NOT NULL CHECK (scope IN ('beta_float','campaign_escrow','event_budget')),
  scope_id uuid, gas_usdc bigint NOT NULL, chain_id int NOT NULL DEFAULT 8453, success boolean NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()); CREATE INDEX gas_spend_day ON gas_ledger (created_at) WHERE scope = 'beta_float';
CREATE TABLE export_jobs (id uuid PRIMARY KEY DEFAULT gen_random_uuid(), requested_by uuid NOT NULL REFERENCES users(id),
  kind text NOT NULL CHECK (kind IN ('group_export','group_import','gdpr_export','gdpr_delete','event_csv')), scope_id uuid,
  status text NOT NULL DEFAULT 'queued' CHECK (status IN ('queued','running','ready','failed','expired')),
  storage_uri text, row_count int, error text, created_at timestamptz NOT NULL DEFAULT now(), expires_at timestamptz,
  completed_at timestamptz, retain_note text);
```

## 2. Enums and State Machines

Every transition is enforced in the service layer inside the same transaction as the row update; illegal transitions return 409 conflict or the specific code in §4. No endpoint writes a status column directly.
### 2.1 Event status

Values: draft, pending_review, published, hidden, cancelled. Completion is not a status value; it is completed_at plus escrow state, because the shipped EventStatus enum is frozen for v1.

| From | Allowed to | Trigger |
|---|---|---|
| draft | pending_review | POST /events; classifier flags |
| draft | published | POST /events; classifier passes |
| pending_review | published | moderator approve |
| pending_review | hidden | moderator reject or hide |
| published | hidden | blocklist append or moderator hide |
| published | cancelled | DELETE /events/{id} by organizer |
| hidden | published | appeal upheld plus reinstate |
| hidden | cancelled | organizer cancel while hidden |
| cancelled | — | terminal |

Aggregated events (source_id set, is_native false) reach published only with complete attribution fields and never accept native RSVP or check-in.
### 2.2 Ticket, order, refund

Ticket: minted to used (valid scan), minted to transferred or refunded, transferred to used or refunded, transferred to transferred while transfer_count is below max_transfers; used, refunded and void are terminal; void covers organizer cancel before refund completion and guest tickets never claimed.

Order: pending to paid on a settled payment webhook, pending to failed or expired (15 minute hold), paid to refunded or partially_refunded by tier rule; both terminal.

Refund: requested to approved or denied (rule evaluation), approved to sent (escrow refund submitted), sent to confirmed or failed; failed retries 5 times then pages.
### 2.3 Campaign, escrow release, moderation

Campaign: draft to pending_approval on create; pending_approval to active requires an approved creative and escrow funded at or above max_bid_usdc; active to paused or exhausted (remaining below one fixed price); active or paused to withdrawn after full withdrawal; paused to active by PATCH status active; exhausted and withdrawn terminal.

Escrow: open to sealed at event end or campaign end, sealed to pending_release when the settlement proof is published, pending_release to released after a clean 24 hour dispute window, pending_release to disputed on a flag, disputed to released or refunded after review; for events, sealed to refunded when there are zero verified check-ins and no completion attestation at ends_at plus 24 hours.

Moderation item: queued to approved, rejected, hidden, blocklisted or escalated; escalated back to queued (legal review returned), or to hidden or blocklisted; hidden to approved only via an appeal-upheld action. Reject and hide require reason_code; approve on a blocklisted item is 409 blocklist_immutable.

Appeal: open to upheld or denied by a moderator other than the original reviewer, or to withdrawn by the appellant; all three terminal. Appeal decisions are recorded through POST /moderation/items/{itemId}/actions carrying appealId (§3.2).

Membership: invited to active (accept) or removed (revoke), active to removed, removed to active (rejoin). Invite: issued to accepted, expired or revoked.

Write path: enabled, degraded (reads served, mutations 503) or paused by paymaster kill_switch; the move to paused at the monthly ceiling is automatic and never reverses without an admin action.

## 3. API Contract (canonical)

Base /v1, JSON only. Auth is Authorization: Bearer with an opaque token except where marked public or guest. Envelope: collections always return {data, next_cursor, has_more}; single resources return the object unwrapped; mutations return the narrow object in the table. Errors always return {code, message, request_id} (request_id is additive).
### 3.1 Resolved contract decisions

(a) Envelope. Choose {data, next_cursor, has_more}; PRD §6.1 {events, nextCursor} is withdrawn. Reasons: 11 of 37 shipped operations already return that form; a per-resource collection key forces every client and generated SDK to special-case it; has_more lets a client prefetch without decoding an opaque cursor and null next_cursor is unambiguous. Envelope keys are snake_case and fixed; resource fields inside data are camelCase per openapi.yaml. That mix is deliberate and must not be normalised.

(b) Page size. Choose max 100, default 20, globally; PRD §5 max 50 is withdrawn. Reasons: keyset pagination costs the same per row at any page size, the shipped Limit parameter already says max 100 on all 37 paths, and a 50 cap doubles round-trips for the moderation console and organizer RSVP lists. Discovery keeps its own default of 20 and a cap of 50 only when limit is omitted, as that endpoint's default and not a second global maximum.

(c) Endpoints missing from PRD §6.1. All seven already exist in openapi.yaml, so each is keep; the PRD list is the artifact to amend.

| Endpoint | Status | Rationale |
|---|---|---|
| GET /events/{eventId} | keep | REQ-003 detail; deep links and SEO pages (REQ-047) need it |
| PATCH /events/{eventId} | keep | Pre-start edits re-run classifiers and update the content hash |
| DELETE /events/{eventId}/rsvp | keep | REQ-004 cancel; separate from RSVP POST so idempotency is per action |
| PATCH /campaigns/{campaignId} | keep | Resume is status active here; a /resume path would duplicate state logic |
| POST and GET /webhooks/endpoints, DELETE /webhooks/endpoints/{id} | keep | Secrets need a lifecycle; no PATCH by design, rotation is delete plus create so the secret is shown once |
| POST /tickets/{id}/transfer, POST /tickets/{id}/refund | keep | REQ-038 and REQ-070; both touch chain state so both need idempotency keys |
| POST /auth/sms/request | keep | REQ-040 needs a request step; POST /auth/session only verifies |

Frozen path set: exactly 37 paths, no v1 additions. P1 and P2 features whose tables exist in §1 (alerts, chat, dues and waivers, solo match, invites, media pool, lead sync, a tier collection) are reached only through the worker or the internal admin console behind their flags. Later additions stay additive under /v1 and must not change any shape here.
### 3.2 Endpoint table

Idem: R means Idempotency-Key required (UUID v4, 24 hour retention, byte-identical replay), O optional, dash not applicable. Every R mutation must be safe under retry after timeout.

| Method and path | Auth | Idem | Request, response, errors |
|---|---|---|---|
| POST /auth/session | public | R | identifier, code; Session{sessionToken, walletAddress, expiresAt}; 401 invalid_code, 429 rate_limited, 502 wallet_failed |
| POST /auth/sms/request | public | R | phoneNumber, eventId?; 202 {requestId, expiresAt}; 429 rate_limited, 400 identifier_invalid |
| POST /auth/session/refresh | bearer | R | no body; Session; 401 session_expired, unauthorized |
| POST /auth/session/revoke | bearer | O | no body; 204; 401 unauthorized |
| POST /groups | bearer | R | GroupCreate; 201 {id, status}; 400 invalid_geo, classifier_reject, validation_error |
| GET /groups | public | — | q, cursor, limit; {data, next_cursor, has_more}; 400 invalid_cursor, invalid_limit; 429 rate_limited |
| GET /groups/{groupId} | public | — | Group; 404 not_found |
| PATCH /groups/{groupId} | owner, admin | O | GroupUpdate; Group; 401 unauthorized, 403 forbidden, 404 not_found |
| GET /groups/{groupId}/members | organizer | — | page of Membership; 401 unauthorized, 403 forbidden |
| POST /groups/{groupId}/members | owner | O | userId, role; Membership; 403 forbidden, 404 not_found, 409 conflict |
| POST /events | bearer | R | EventCreate; 201 {id, status, classificationScore}; 400 invalid_geo, invalid_time, classifier_reject |
| GET /events/search | public | — | lat, lng required; radiusKm 5, q, category, tags, from, to, cursor, limit; EventPage; 400 invalid_geo, invalid_cursor, invalid_limit; 429 rate_limited |
| GET /events/{eventId} | public, fuzzy geo | — | Event plus ticketTiers; 404 not_found |
| PATCH /events/{eventId} | organizer | R | EventUpdate; Event; 401, 403 forbidden, 404 not_found, 409 conflict |
| DELETE /events/{eventId} | organizer | R | 200 {id, status cancelled}; 401, 403 forbidden, 404 not_found, 409 event_started |
| POST /events/{eventId}/rsvp | bearer or guest | R | status yes or no, smsCode?, guestContact?; Rsvp or 202 waitlisted; 409 event_full, idempotency_conflict; 429 |
| DELETE /events/{eventId}/rsvp | bearer or guest | R | 200 {eventId, attendeeCount}; 401, 404 not_found, 409 event_started |
| GET /events/{eventId}/rsvps | organizer | — | cursor, limit; page of Rsvp; 401, 403 forbidden |
| POST /events/{eventId}/checkin | organizer | R | qrPayload or code; 200 {attendanceId, reputationPending}; 403, 404, 409 duplicate_scan, 409 checkin_out_of_window, 422 invalid_ticket |
| POST /events/{eventId}/tickets | bearer | R | tierId, quantity?; 201 {ticketId, orderId, qrPayload, status}; 402 insufficient_funds, 409 sold_out, 409 sale_not_open |
| GET /tickets | bearer | — | cursor, limit; TicketPage; 401 |
| GET /tickets/{ticketId} | owner | — | Ticket; 403 forbidden, 404 not_found |
| POST /tickets/validate | organizer | R | qrPayload, eventId, clientScannedAt?, deviceId?; 200 {valid, reason, attendanceId}; 409 duplicate_scan, 422 invalid_ticket |
| POST /tickets/{ticketId}/transfer | owner | R | toUserId; Ticket; 403, 409 transfer_not_allowed, 409 ticket_used |
| POST /tickets/{ticketId}/refund | owner | R | 200 {ticketId, refundedUsdc, status}; 409 refund_not_allowed, 409 already_refunded |
| POST /campaigns | advertiser | R | name, landingUrl, creative, keywords, geo, categories, maxBidUsdc, budgetUsdc, dailyBudgetUsdc?; 201 {campaignId, escrowAddress, status}; 403, 400 landing_url_invalid, 422 creative_rejected |
| GET /campaigns | bearer | — | page of Campaign; 401 |
| GET /campaigns/{campaignId} | owner | — | Campaign; 403, 404 |
| PATCH /campaigns/{campaignId} | owner | O | name, maxBidUsdc, dailyBudgetUsdc, keywords, geo, status active or paused; Campaign; 409, 404 |
| POST /campaigns/{campaignId}/fund | owner | R | amountUsdc; 200 {campaignId, escrowBalance}; 402, 409 creative_pending, 409 conflict |
| POST /campaigns/{campaignId}/pause | owner | O | 200 {campaignId, status}; 409 already_paused, 404 |
| POST /campaigns/{campaignId}/withdraw | owner | R | amountUsdc; 200 {campaignId, withdrawnUsdc}; 409 insufficient_escrow, 409 conflict |
| GET /campaigns/{campaignId}/report | owner | — | CampaignReport; 403, 404, 429 |
| POST /reports | bearer or guest | R | targetType, targetId, reason, evidence?, smsCode?; 201 Report{reportId, ackSla}; 400 report_invalid, 429 |
| GET /moderation/queue | moderator | — | queue, severity, city, category, cursor, limit; ModerationPage; 401, 403 |
| GET /moderation/items/{itemId} | moderator | — | ModerationItem; 404 |
| POST /moderation/items/{itemId}/actions | moderator | R | action approve, reject, hide, blocklist, escalate; reasonCode; appealId?; ModerationItem; 409 item_already_decided, 409 blocklist_immutable |
| GET /moderation/appeals | moderator | — | page of Appeal; 401 |
| POST /moderation/appeals | creator | R | itemId, grounds; 201 Appeal; 409 appeal_invalid |
| GET /moderation/appeals/{appealId} | moderator or appellant | — | Appeal; 403, 404 |
| GET /transparency/log | public | — | entryType, cursor, limit; TransparencyPage; 400 invalid_cursor |
| GET /transparency/log/{entryId} | public | — | TransparencyEntry; 404 |
| GET /blocklist | public | — | page of BlocklistEntry; 429 |
| GET /users/me | bearer | — | UserSummary plus verifiedAttendances, noShows, reputationScore; 401 |
| POST /webhooks/endpoints | bearer | R | targetUrl, eventTypes; 201 WebhookEndpoint plus secret once; 409 endpoint_exists |
| GET /webhooks/endpoints | bearer | — | page of WebhookEndpoint; 401 |
| DELETE /webhooks/endpoints/{endpointId} | owner | O | 204; 403, 404 |
### 3.3 Outbound webhooks

Types: event.published, rsvp.created, checkin.verified, ad.fill, blocklist.appended. Signature: X-Signature is HMAC-SHA256 over the raw body with the endpoint secret, plus X-Timestamp; receivers reject anything older than 5 minutes. Retries: 5 attempts at 1m, 5m, 30m, 2h, 12h, then the endpoint is disabled and the owner emailed. Delivery is at-least-once, so receivers dedupe on the envelope id. Envelope: {id, type, createdAt, data}.
### 3.4 openapi.yaml edits required

- Error.code enum replaced by the §4 registry (missing today: session_expired, forbidden, event_started, sale_not_open, creative_pending, item_already_decided, blocklist_immutable, already_refunded, chain_unavailable, paymaster_exhausted, endpoint_exists).
- Error schema gains request_id and details.
- Event gains ticketTiers; EventCreate requires endsAt or documents a default of startsAt plus 2 hours.
- Appeal status gains withdrawn; the moderation action body gains appealId.
- Rsvp waitlisted is a 202, not a 409.
- Money field casing standardised on Usdc (three shipped fields use USDC).

## 4. Error Code Registry

Shape {code, message, request_id, details?}. Codes are stable; messages may change. Retry: yes means safe with the same Idempotency-Key; backoff means honour Retry-After; never means the request must change.
### 4.1 Auth and session

| Code | HTTP | Retry | When |
|---|---|---|---|
| invalid_code | 401 | never | OTP wrong or expired; details.attempts_remaining |
| identifier_invalid | 400 | never | Not an email, E.164 number, or supported provider |
| rate_limited | 429 | backoff | Per-IP, wallet, phone or email cap hit |
| otp_locked | 429 | backoff | 3 consecutive failed codes; blocked 1 hour |
| wallet_failed | 502 | yes | Smart account deployment or sponsorship failed |
| unauthorized | 401 | never | Missing, malformed, expired or revoked token |
| forbidden | 403 | never | Authenticated but not owner, organizer, moderator or advertiser |
| session_expired | 401 | never | Sliding window lapsed; re-authenticate |
| deprecated_version | 400 | never | Major sunset; details.sunset |
### 4.2 Validation and transport

| Code | HTTP | Retry | When |
|---|---|---|---|
| validation_error | 400 | never | Schema failure; details is field to message |
| invalid_geo | 400 | never | lat or lng out of range, radius over 100 km |
| invalid_time | 400 | never | endsAt before startsAt, or start more than 5 minutes past on create |
| invalid_limit | 400 | never | Below 1 or above 100 |
| invalid_cursor | 400 | never | Undecodable, or its sort key was deleted |
| payload_too_large | 413 | never | Body over 256 KB or media over the per-kind cap |
| unsupported_media_type | 415 | never | Not application/json |
| internal_error | 500 | yes | Unhandled; request_id correlates |
### 4.3 Resources, idempotency, state

| Code | HTTP | Retry | When |
|---|---|---|---|
| not_found | 404 | never | Absent or not visible to this principal (no 403 leak) |
| conflict | 409 | never | State conflict not covered below |
| idempotency_conflict | 409 | never | Same key, different request hash |
| invalid_key | 400 | never | Idempotency-Key missing or not a UUID |
| already_paused | 409 | never | Campaign already paused |
| event_started | 409 | never | Mutation after startsAt where PRD forbids it |
| event_full | 409 | never | Capacity reached and a guaranteed slot was requested; a waitlisted RSVP is 202 |
| sold_out | 409 | never | Tier supply exhausted |
| sale_not_open | 409 | never | Outside the tier sale window |
| tier_capacity_exceeded | 409 | never | Quantity over per-order limit or remaining supply |
| insufficient_funds | 402 | never | Card or onramp declined, or USDC short |
| insufficient_escrow | 409 | never | Withdrawal or fill exceeds escrow |
| duplicate_scan | 409 | never | Ticket already validated for this event |
| checkin_out_of_window | 409 | never | Outside checkin_opens_at and checkin_closes_at |
| invalid_ticket | 422 | never | Bad signature, nonce, event scope or status |
| ticket_used | 409 | never | Transfer or refund of a used ticket |
| refund_not_allowed | 409 | never | Tier rule denies; details.window holds the rule |
| already_refunded | 409 | never | A non-denied refund exists |
| transfer_not_allowed | 409 | never | Policy none, cap reached, or window closed |
### 4.4 Ads, moderation, webhooks, chain

| Code | HTTP | Retry | When |
|---|---|---|---|
| creative_rejected | 422 | never | Allowlist, blocklist, landing scan or compliance failure |
| creative_pending | 409 | never | Fund attempted before creative approval |
| landing_url_invalid | 400 | never | Not https, unresolvable, or domain mismatch |
| impression_not_viewable | 202 | never | Logged, not billed (under 50 percent visible or under 1 s) |
| click_invalid | 422 | never | Programmatic, duplicate within 30 minutes, or URL validation failed |
| report_invalid | 400 | never | Unknown target, self-report cap, or missing reason |
| appeal_invalid | 409 | never | Not appealable, duplicate, or confirmed CSAM |
| item_already_decided | 409 | never | Item left the queue before this action |
| blocklist_immutable | 409 | never | Approve attempted on a blocklisted item |
| invalid_signature | 401 | never | Inbound HMAC mismatch |
| delivery_failed | 502 | backoff | Outbound delivery failed; at-least-once semantics |
| endpoint_disabled | 410 | never | Disabled after 5 failures |
| endpoint_exists | 409 | never | Same URL and event type set already registered |
| chain_unavailable | 503 | backoff | RPC or sequencer down; write queued locally and replayed |
| paymaster_exhausted | 503 | backoff | Sponsor ceiling or kill_switch; reads continue |
| settlement_pending | 409 | backoff | Release inside the 24 hour dispute window |
| tx_reverted | 502 | never | Deterministic revert; details.reason is the revert string |
| reorg_detected | 409 | backoff | Indexer rewound; refetch after syncedThroughBlock advances |

## 5. Auth Spec

No passwords exist anywhere in the schema or API: no password column, no reset-password endpoint, no credential-stuffing surface.
### 5.1 Email OTP

Resend for transactional email (verify pricing at purchase), Postmark as failover behind one adapter. Sender domain publishes SPF, DKIM and DMARC. Code: 6 digits from a CSPRNG, stored only as SHA-256 of code plus destination hash. TTL 10 minutes, 5 attempts per code then the code is burned, single use enforced by a conditional UPDATE so two concurrent verifications cannot both succeed. Send caps: 5 per hour and 20 per day per address, 30 per hour per IP, checked against otp_requests before the provider call. Resend backoff 60 seconds then 5 minutes. Three consecutive failures lock the destination 1 hour.
### 5.2 Social OAuth

Google and Apple use OIDC authorization code with PKCE (S256), state bound to a short-lived signed cookie, nonce verified. Apple's client secret is an ES256 JWT with the Services ID key, maximum 6 months, rotated by cron 14 days before expiry. Resolution order: verified email match, then provider subject match, then create a user. Linking never creates a second wallet; the address is a function of the user UUID (§5.4). A social identity whose email belongs to a different subject requires an explicit link confirmation from an authenticated session, never silently.
### 5.3 Passkeys and the invisible wallet

Registration: WebAuthn create() with residentKey preferred, userVerification required, attestation none, rpId the flagship domain, single-use challenge stored 5 minutes. credential id, public key, transports, aaguid and backup_eligible land in passkey_credentials. The credential is registered as an owner of the user's Coinbase Smart Wallet; the user sees a biometric prompt and never an address or seed phrase. Passkey login is a WebAuthn get() that yields a session directly.

Recovery, path A (second device available): the user proves control with an existing credential and registers another owner immediately, capped at 3 owners. Path B (total loss): email OTP to a verified address opens account_recovery_requests in status timelock with executes_after now plus 24 hours; the user is notified at request time and at execution, any live session can cancel inside the window, and after the window a fresh passkey becomes sole owner. Coinbase Smart Wallet's own email recovery is accepted as an equivalent path and recorded with method coinbase_smart_wallet.
### 5.4 Wallet state across recovery

The address never changes. It is the counterfactual address derived from factory, implementation and salt equal to the user UUID, so recovery rotates the owner set and leaves the address, ticket ERC-721 holdings, escrow positions and attestation subjects untouched. Consequences the build must honour: all sessions for the user are revoked at request time and again at completion; a pending refund or payout stays bound to the address, not the session; on GDPR deletion the wallet row survives with a tombstone user so on-chain references resolve and no new session can bind to it.
### 5.5 Guest SMS OTP

Vonage Verify v2 primary, Twilio Verify fallback, one adapter with a 4 second timeout; delivery failure or timeout triggers failover before any error is returned and is recorded in otp_requests.failover_from. Alphanumeric sender ID registered for ES at kickoff (allow 4 weeks). 6 digits, TTL 10 minutes, 5 attempts, 5 sends per hour per number, resend after 60 seconds then 5 minutes, 1 hour block after 3 consecutive failures. Template, 160 characters maximum, no links: MeetupKiller: tu codigo es {code} (caduca en 10 min). / Your code is {code} (expires in 10 min). Guest sessions are scope guest, bound to one event, TTL 24 hours, and may call only RSVP, DELETE RSVP and POST /reports. A guest never gets a wallet: the ticket is a signed payload bound to the verified contact; claiming it creates the user, deploys the wallet, mints the ERC-721 and sets guests.claimed_by_user_id in one transaction.
### 5.6 Session tokens

32 random bytes, base64url with an sk_live_ or sk_test_ prefix, returned once; only SHA-256 is stored. Lifetime 30 days sliding: last_used_at is bumped at most once per 60 seconds and expiry is pushed to now plus 30 days whenever remaining life drops below 25 days. Refresh issues a new token and revokes the old with a 60 second grace so in-flight requests do not 401. Revocation on logout, on any recovery event, on suspension and on identity unlink. Verification is one indexed lookup on token_hash with expires_at and revoked_at checked in the same statement; no JWT, so no offline acceptance window. Guest tokens share the table with scope guest and no user_id.

## 6. Repo Layout and Env Inventory
### 6.1 Monorepo tree

```
meetupkiller/
  apps/web/            Next.js 15 App Router; route handlers under app/api/v1, RSC pages, server actions
  apps/worker/         indexer, attestation batcher, webhook relay, alert dispatcher, waitlist promoter,
                       settlement and refund job, classifier runner, ingestion fleet, reaper jobs
  packages/db/         drizzle schema, db/migrations/*.sql, seed harness, PostGIS query helpers
  packages/contracts/  Foundry: EscrowVault, FeeSplit, MeetupTicket, AttestationRegistry, EventRegistry,
                       deployments/<chain>.json, generated TS ABIs
  packages/shared/     zod schemas mirroring the 37 paths, error registry, money/geo/time utils,
                       i18n catalogs es-ES|en|de, taxonomy slugs, cursor codec
  packages/api-client/ generated from openapi.yaml, committed
  infra/               docker-compose.yml, Dockerfiles, fly.toml, grafana dashboards, alert rules
  docs/                openapi.yaml, this spec, ADRs
```

Rules: no cross-app import except through packages; apps/web never touches the drizzle schema directly, only packages/db repositories; contracts deploy only from CI; api-client regeneration fails the build on drift from openapi.yaml.
### 6.2 Environment inventory

Secret: Y secret always, N config, S secret in production and dummy locally.

| Key | Service | Purpose | Secret |
|---|---|---|---|
| DATABASE_URL | web, worker | Pooled connection string | Y |
| DATABASE_DIRECT_URL | worker, migrations | Direct connection | Y |
| REDIS_URL | web, worker | Rate limits, in-flight locks, cache | Y |
| SESSION_PEPPER | web | Extra HMAC over token hashes | Y |
| OTP_HASH_PEPPER | web | HMAC pepper for code and destination hashes | Y |
| RESEND_API_KEY | web, worker | Transactional email primary | Y |
| POSTMARK_SERVER_TOKEN | web, worker | Email failover | Y |
| EMAIL_FROM_DOMAIN | web | Sender domain | N |
| VONAGE_API_KEY, VONAGE_API_SECRET | web | SMS primary | Y |
| TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN | web | SMS failover | Y |
| SMS_SENDER_ID | web | Registered alphanumeric sender | N |
| GOOGLE_OAUTH_CLIENT_ID, GOOGLE_OAUTH_CLIENT_SECRET | web | OIDC login | S |
| APPLE_SERVICES_ID, APPLE_TEAM_ID, APPLE_KEY_ID, APPLE_PRIVATE_KEY | web | OIDC login and client secret JWT | Y |
| WEBAUTHN_RP_ID, WEBAUTHN_ORIGIN | web | Passkey scope | N |
| CHAIN_ID | web, worker | 84532 Sepolia, 8453 Base | N |
| BASE_RPC_URL, BASE_RPC_URL_FALLBACK | web, worker | viem transport and failover | Y |
| INDEXER_START_BLOCK | worker | First block scanned | N |
| INDEXER_FINALITY_CONFIRMATIONS | worker | Reorg threshold, default 12 | N |
| ESCROW_VAULT_ADDRESS, FEE_SPLIT_ADDRESS, MEETUP_TICKET_ADDRESS, ATTESTATION_REGISTRY_ADDRESS, EVENT_REGISTRY_ADDRESS | web, worker | Deployed addresses | N |
| ORACLE_SIGNER_KEY, ORACLE_KEY_ID | worker | Signs settlement batches | Y |
| PIMLICO_API_KEY, PIMLICO_BUNDLER_URL | web, worker | ERC-4337 sponsorship | Y |
| PAYMASTER_POLICY_ID | web | Sponsorship cap policy | N |
| COINBASE_CDP_API_KEY_ID, COINBASE_CDP_API_SECRET | web | Smart Wallet and onramp | Y |
| STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET | web | Card rail and webhook verification | Y |
| ONRAMP_WEBHOOK_SECRET | web | Onramp settlement callback | Y |
| QR_SIGNING_KEY, QR_KEY_VERSION | web, worker | HMAC over ticket payloads | Y |
| WEBHOOK_SECRET_KEK | worker | Envelope encryption of endpoint secrets | Y |
| S3_ENDPOINT, S3_BUCKET, S3_ACCESS_KEY, S3_SECRET_KEY | web, worker | Media store, MinIO locally | Y |
| IPFS_PINNING_TOKEN | worker | Content-hash pinning | Y |
| OPENAI_API_KEY | worker | Text and image classifiers | Y |
| THORN_SAFER_API_KEY | worker | CSAM hash matching | Y |
| VAPID_PUBLIC_KEY, VAPID_PRIVATE_KEY, VAPID_SUBJECT | worker | Web Push | Y |
| MAP_TILES_URL | web | MapLibre style source | N |
| FEATURE_EVENTS_V1, FEATURE_ADS_V1, FEATURE_MODERATION_V1, FEATURE_MEDIA_V1 | web, worker | Kill switches per surface | N |
| SENTRY_DSN | web, worker | Error reporting | S |
| OTEL_EXPORTER_OTLP_ENDPOINT | web, worker | Traces and metrics | N |
| ADMIN_CONSOLE_TOKEN | web | Internal console gate | Y |

## 7. Local Dev Bootstrap
### 7.1 Services

docker compose up brings postgres:15 with PostGIS 3.4 on 5432 (database meetupkiller), redis:7 on 6379, minio on 9000 with console 9001 and a pre-created meetupkiller bucket, mailpit SMTP 1025 and UI 8025, and anvil on 8545 forked from Base Sepolia. No external account is needed to boot: a missing key switches its adapter to a local fake — email to Mailpit, SMS to a console logger printing the code and accepting 000000 in test mode, classifiers to a stub returning pass at 0.1, onramp to an instant-success stub.
### 7.2 Commands

pnpm install; docker compose up -d; pnpm db:migrate; pnpm db:seed; pnpm dev (web 3000, worker on a 2 second tick). Migrate runs before seed and both are idempotent. Seed is gated by SEED_PROFILE=dev|test and uses UUIDv5 ids derived from stable slugs, so a rerun updates instead of duplicating.
### 7.3 Seed data spec

| Entity | Volume and shape |
|---|---|
| categories | 20 rows exactly per REQ-002, labels in es, en, de, sort_order 1 to 20 |
| cities | 3: santa-cruz-de-tenerife 28.4698,-16.2546; puerto-de-la-cruz 28.4136,-16.5545; adeje 28.1227,-16.7260; Atlantic/Canary, launch flag true |
| venues | 9, three per city, inside each centroid radius |
| users | 60: 1 moderator, 6 organizers, 4 advertisers, 49 participants; locale 30 es-ES, 20 en, 10 de |
| groups | 12 across 12 categories, 4 per city; 2 with co-organizers holding scopes publish and check_in |
| events | 30 published, 3 pending_review, 2 hidden, 1 cancelled; 8 per city in the next 7 days; 10 ticketed |
| ticket_tiers | 14 rows on the 10 ticketed events, early-bird plus standard each, one restricted to full_until_48h |
| rsvps | 200 mixed yes, no, waitlisted, cancelled; 3 guest rows on distinct numbers |
| waitlist_entries | 2 events at capacity, 3 waiting each, 1 promoted hold expiring in 10 minutes |
| checkins | 60 verified with tickets, 10 pending by code, 2 late, 2 rejected duplicates |
| tickets | 40 minted, 6 used, 1 transferred, 1 refunded; payloads signed with the dev QR key |
| campaigns | 4: 2 active and funded, 1 pending_approval, 1 paused; local MinIO PNG creatives; hiking-outdoors and fiestas-carnaval, 5 km around two cities |
| ads data | 500 fills, 380 billable impressions, 40 countable clicks across 30 days on the active campaigns |
| moderation_items | 8: 2 pre_publish, 3 community_reports, 2 legal_takedown, 1 escalated; one critical with sla_due_at 20 minutes out to exercise paging |
| blocklist and log | 3 blocklist hashes plus 12 chained transparency entries, hash chain valid from seq 1 |
| sources, raw_items | 5 sources across licensed_api, ical, schema_org, scrape, submission; 40 raw_items, 6 merged into native events |
| webhooks | 1 endpoint at http://localhost:3000/dev/webhook-receiver with all five types; 5 deliveries in mixed states |
| follows | 6: 2 keyword plus radius, 2 category, 2 group |
### 7.4 Running against Base Sepolia

Deploy with forge script for chain 84532, write addresses to packages/contracts/deployments/base-sepolia.json and mirror into .env.local by script, never by hand. Get test USDC from the Circle faucet (verify at purchase; no card required). Set INDEXER_START_BLOCK to the deploy block minus 10. Point PIMLICO_BUNDLER_URL at the Sepolia bundler and create a sponsorship policy capped at 0.05 USDC per user operation. Smoke test: pnpm worker:indexer --once must report syncedThroughBlock within 5 blocks of head, then create one event through the API and confirm exactly one chain_events row plus one registry mirror row.

## 8. Migration and Backfill Policy

Naming: packages/db/migrations/NNNN_snake_case.sql, zero-padded, one concern per file, never renumbered or edited after merge. The runner records filename, checksum and applied_at in schema_migrations and refuses to start when a checksum differs from disk.

Forward-only: every migration is safe against the previous release's code, using expand and contract over two releases (add nullable column, backfill, switch reads, drop later). No DROP COLUMN, no narrowing type change, and no non-concurrent index build in a file that touches a table over 1M rows; CREATE INDEX CONCURRENTLY lives in its own migration with the runner in non-transactional mode. A down migration may exist as a comment but is never executed. Data backfills are worker jobs with a resumable cursor column, batch 1000, throttled, idempotent by primary key.

Chain reorgs. chain_events is the append-only raw log; chain_cursors holds last_scanned_block, last_finalized_block, last_block_hash and synced_through_block per contract. Steady state advances last_scanned_block to head minus finality_confirmations (12 blocks, about 24 seconds on Base) and sets last_finalized_block to that scanned tip; synced_through_block is what every read API reports and what drives the staleness banner. Each poll compares the stored block hash at last_scanned_block with the node's hash for that height. On mismatch, rewind: find the highest block whose stored hash still matches, delete chain_events above it, recompute every mirror row that referenced a deleted log inside one transaction (escrow balances by SUM over escrow_ledger, ticket status from the surviving mint and transfer logs, campaign spend from surviving fills), reset the cursors, increment a reorg counter and log at warn. Mirrors must therefore never hold state that cannot be recomputed from chain_events — the reason balances are SUMs and no endpoint writes an escrow balance column. A rewind deeper than 200 blocks stops the worker and pages, because that means a lying RPC, not a normal reorg. Seed and test rows carry a seed_run_id and are never fed through the indexer.

## 9. Gaps I Found

Each item quotes the conflicting fragment and states the ruling the build follows.

1. Page size. §5 says discovery "paginates (max 50/page)"; §6 says "limit default 20 and max 100". Ruling: max 100, default 20 globally (§3.1b), with 50 surviving only as the search endpoint's own default when limit is omitted.

2. Envelope. §6.1 returns "{ events: object[], nextCursor: string }" while every other collection and all shipped schemas use data, next_cursor, has_more. Ruling: one envelope everywhere; per-resource keys banned.

3. Event create fields. §6.1 body is "{ title, description, lat, lng, startTime, capacity }" but REQ-009 requires "start/end, capacity, category/tags" and every row needs a timezone. Ruling: EventCreate per §3.2 with startsAt (not startTime), endsAt defaulting to startsAt plus 2 hours, category required, timezone defaulting to the city timezone.

4. Pending versus verified attendance. REQ-005 says check-in "creates a pending attendance record"; REQ-036 says "each valid scan marks attendance verified". Ruling: two paths. A valid signed ticket QR scan writes verified immediately; an organizer-entered code writes pending until the organizer or a moderator confirms. Reputation accrues only from verified rows, which is why the response carries reputationPending.

5. Guest tickets. REQ-034 says "Every confirmed RSVP (free or paid) mints a ticket record" while REQ-040 requires RSVP "with no app install and no wallet/account prerequisite". Ruling: guests get a signed off-chain payload bound to the verified contact; the ERC-721 mints only on claim. A guest ticket stays scannable and single-use, so the door flow is unchanged.

6. Auction versus fixed price. REQ-017 says "highest effective bid wins the slot" and also "fixed price = platform costs + 200% markup". Ruling: MVP charges the fixed price; max_bid_usdc is an eligibility ceiling and ranking input, never the charged amount. Price and fee are stored per fill, so a later switch to true auction is a rule change, not a migration.

7. Ticket fee timing. REQ-035 says the "protocol fee routes at purchase" and in the same paragraph "100% of ticket funds stay in on-chain escrow until clean event completion". Ruling: the fee accrues at purchase as a distinct escrow ledger line and becomes payable only on release; cancellation or refund voids it, so cancelled events keep no fee.

8. Funding versus approval. §6.1 exposes POST /campaigns/{id}/fund with no precondition while REQ-019 says "escrow funding per REQ-016 unlocks only after approval". Ruling: fund is allowed only with an approved creative and approved ad account, else 409 creative_pending; a campaign goes active only when funded at or above max_bid_usdc.

9. Co-organizer scopes. REQ-014 grants "scoped roles (publish, check-in, no delete-group)" but the shipped role enum is only admin, co_organizer, member with no scope field. Ruling: role stays three values and scopes live in a separate array with a CHECK requiring at least one scope for co_organizer; authorisation reads scopes, never role alone.

10. Address exposure. §6.1 returns "{ sessionToken: string, walletAddress: string }" while §2 promises users never see an address. Ruling: the field stays for the client SDK and is never rendered, never logged, and never included in any webhook body.

11. Check-in window. §9 assumes "start−30 min to end+60 min" but REQ-036 promises venue scanning and E.1 uses that window for media only. Ruling: the window is explicit per event via checkin_opens_at and checkin_closes_at, defaulting to start minus 30 and end plus 60 minutes and overridable per event by the organizer; outside scans are accepted as late and earn no reputation or attribution. (Ratified 2026-12-02: the 60/120 variant is rejected to match PRD §9 and to keep the door flow simple.)

12. Refund and settlement clocks. REQ-069 refunds "within 7 days" and REQ-071 settles no-shows "on event completion" without defining completion. Ruling: completion is evaluated at ends_at plus 24 hours by the settlement job; zero verified check-ins with no attestation routes escrow to refunds, otherwise release waits a 24 hour dispute window and fiat payout follows within 7 business days.

13. Retention versus deletion. §7 requires "event metadata retained ≥7 years" and "GDPR deletion removes off-chain PII". Ruling: deletion anonymises person references and erases identities and guest contacts while event facts and money ledgers survive under pseudonymous ids, with the retain_note on export_jobs gdpr_delete recording what remains. Retention itself is 6 years for financial records and 3 years for non-financial event metadata (03 §14.7), extended only under a specific dispute hold; the blanket 7 years in §7 is withdrawn.

14. Appendix G completeness. G.1 is labelled the data model but omits attendance, waitlist, orders, refunds, payouts, creatives, impressions, frequency caps, moderation queues, appeals, blocklist, transparency chain, webhook endpoints, push subscriptions, follows, invites, dues, waivers, solo match, verification badges, lead consents, media consents, taxonomy, sources and dedupe keys. Ruling: §1 replaces G.1 entirely; G.2 on-chain structs still stands.

15. Waitlist granularity. REQ-037 promotes per tier with an expiring hold, but the shipped Event schema only has event-level capacity. Ruling: capacity exists on both event and tier; the waitlist is keyed by event plus tier (null for free events) and the promoter never promotes across tiers.

## Amendment A1 — owner decisions of 2026-12-02

This amendment supersedes the fee fields in 1.9, the ad settlement assumptions in 3.x, and the retention note in 9.

Ad revenue is 100 percent platform (PRD R-18). Fill records carry platform_share_bps = 10000 and no creator payee; drop any creator pool, epoch or claim table from the draft, and drop creator_payee validation from the settlement job.

Three new tables, absent from sections 1.1 to 1.15, must be created in the first migration set.

cost_rates (id uuid pk, version int unique, effective_from timestamptz, chain_fixed_usdc numeric(12,6), chain_per_ticket_usdc numeric(12,6), sms_unit_eur numeric(6,4), media_unit_eur numeric(6,4), classification_unit_eur numeric(6,4), infra_per_event_eur numeric(8,2), human_per_event_eur numeric(8,2), card_pct numeric(5,4), card_fixed_eur numeric(6,2), fx_buffer_pct numeric(5,4), note text, created_by uuid, created_at timestamptz). Admin-written, versioned, never updated in place; a new row per change.

event_cost_estimates (id uuid pk, event_id uuid fk, rate_card_version int, computed_at timestamptz, chain_usdc numeric(12,6), messaging_eur numeric(10,2), media_eur numeric(10,2), classification_eur numeric(10,2), infra_eur numeric(10,2), human_eur numeric(10,2), card_eur numeric(10,2), total_eur numeric(12,2), total_usdc numeric(18,6), fx_rate numeric(12,6), fx_quoted_at timestamptz, forecast_fee_eur numeric(12,2), gap_eur numeric(12,2), resolution text check (resolution in ('none','raise_price','prepay_card','prepay_usdc')), index on (event_id, computed_at desc)). Immutable per computation; the newest row is what the publish screen shows.

payments (id uuid pk, order_id uuid fk, rail text check (rail in ('stripe_card','usdc_wallet')), stripe_payment_intent_id text null, payer_address bytea null, amount_gross_eur numeric(12,2), amount_usdc numeric(18,6), fx_rate numeric(12,6), fx_quoted_at timestamptz, deposit_tx_hash bytea null, refund_rail text null, refunded_at timestamptz null, reconciled_at timestamptz null, unique (stripe_payment_intent_id), unique (deposit_tx_hash)).

Fee configuration: service_fee_rate rows (scope_type, scope_id, pct, per_ticket_eur, per_event_eur, effective_from), read by the quoting service and mirrored on-chain; changing a number is an admin write, never a deploy.

Auth and identity: attestation subjects are hashed identifiers (subject_hash bytea) and profiles.wallet_address becomes nullable, because the fiat path never creates a user wallet. Guest tickets stay bound to the verified contact hash.
