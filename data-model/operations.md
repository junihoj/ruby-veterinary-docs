# Operations Data Model

> **ruby-veterinary Documentation**
>
> **Document:** Operations Data Model
>
> **Version:** 1.0.0
>
> **Status:** Living Document
>
> **Owner:** Operations Bounded Context
>
> **Classification:** Generic Domain
>
> **Schema:** `operations`

---

# Purpose

Defines the tables behind the staff-facing control surface: admin dashboard preferences and the global audit log. Operations reads every domain through public interfaces; this schema owns almost nothing of the business itself — which is the point.

---

# Responsibilities

The Operations context owns:

- Dashboard view preferences per staff user
- The platform-wide audit log (privileged actions beyond context-local trails)
- Idempotent replay keys for money-moving endpoints and inbound webhook dedupe
- Operational counters/snapshots if later required for dashboard performance

It does **not** own business objects. Orders, prescriptions, articles, and products are never duplicated here. Prescription-specific audit rows live in the Pharmacy schema; this log records cross-cutting administrative actions.

---

# Aggregate Roots

| Aggregate | Root | Notes |
|-----------|------|-------|
| Audit | `audit_log` | Append-only |
| Alert | `alerts` | Deduped operational alert state; single writer (Operations) |
| Dashboard | `dashboard_preferences` | Per-user UI state |
| Idempotency | `idempotency_keys` | Replay + dedupe store |
| Outbox | `outbox_events` | Transactional integration-event queue |
| Consumer dedupe | `event_consumptions` | Per-handler event-id guard |

---

# Entities

## dashboard_preferences

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| staff_user_id | uuid | no | Cross-schema ref by id → `identity.users.id` |
| preferences_json | jsonb | no | Pinned widgets, inbox density, table columns |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `uq_dashboard_prefs_user` unique on `(staff_user_id)`

## alerts

Operational alert state (M10). Business contexts emit facts; Operations raises,
acknowledges, and resolves alerts — no other schema writes this table.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `alr_.` |
| type | text | no | Stable taxonomy (`form_appointment_request`, `bot_emergency`, `payment_failed`, `pharmacy_sla_breach`, `low_stock`, `notification_dead`, `outbox_dead`, ...) |
| severity | text | no | `info`, `warning`, `critical` |
| status | text | no | `open`, `acknowledged`, `resolved` |
| title | text | no | Short staff-facing title |
| summary | text | no | Human-readable latest detail |
| source_type | text | no | Owning resource, e.g. `appointment_request`, `conversation`, `payment` |
| source_id | text | no | Owning business id; no cross-schema FK |
| dedupe_key | text | no | Stable key for the alert condition |
| payload | jsonb | yes | Safe structured detail; never message bodies or secrets |
| repeat_count | integer | no | 0 on insert; incremented on repeats |
| first_seen_at | timestamptz | no | First occurrence |
| last_seen_at | timestamptz | no | Most recent repeat |
| created_at | timestamptz | no | |
| acknowledged_by | uuid | yes | Cross-schema staff user id |
| acknowledged_at | timestamptz | yes | Set with the actor |
| resolved_by | uuid | yes | Cross-schema staff user id |
| resolved_at | timestamptz | yes | Set with the actor |

**Indexes**

- `uq_alerts_open_dedupe` unique on `(dedupe_key)` where `status in ('open','acknowledged')` (partial; raw migration SQL)
- `ix_alerts_status_severity_created` on `(status, severity, created_at desc)`
- `ix_alerts_type_created` on `(type, created_at desc)`
- `ix_alerts_source` on `(source_type, source_id)`
- `ix_alerts_open_created` on `(created_at desc)` where `status in ('open','acknowledged')`

**Invariants**

- A repeat never creates a second open row; it increments `repeat_count`, advances `last_seen_at`, refreshes summary/payload, and escalates severity only upward
- Resolving frees the dedupe key, so a later occurrence opens a fresh alert
- Acknowledging a resolved alert is a conflict; resolving is idempotent
- `payload` never contains message bodies, tokens, card data, or raw webhook bodies

## audit_log

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| actor_user_id | uuid | no | Cross-schema ref by id |
| actor_role | text | yes | Role snapshot at action time |
| action | text | no | e.g. `catalog.price_changed`, `article.published`, `role.granted`, `settings.changed` |
| entity_type | text | no | e.g. `product`, `article`, `user` |
| entity_id | uuid | no | Id of affected object (any schema) |
| before_json | jsonb | yes | Redacted snapshot |
| after_json | jsonb | yes | Redacted snapshot |
| request_id | text | yes | Correlation with API logs |
| ip_hash | text | yes | Salted hash; raw IPs not retained here |
| created_at | timestamptz | no | |

**Indexes**

- `ix_audit_log_actor_time` on `(actor_user_id, created_at desc)`
- `ix_audit_log_entity` on `(entity_type, entity_id, created_at desc)`
- `ix_audit_log_action` on `(action, created_at desc)`

**Invariants**

- Insert-only; retention per clinic policy in `../database/backup-and-recovery.md`
- `before_json`/`after_json` never contain passwords, tokens, or card data
- Every write through a privileged admin endpoint emits exactly one row

## idempotency_keys

Replay store behind the `Idempotency-Key` contract (`../api-specification.md`
§Idempotency) and the inbound webhook dedupe requirement. One row per
(scope, key) pair within the replay window.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| scope | text | no | Operation scope, e.g. `checkout:<user uuid>`, `webhook:payments` |
| key | text | no | Client `Idempotency-Key` header or provider event id |
| user_id | uuid | yes | Cross-schema ref by id → `identity.users.id`; null for inbound webhooks |
| request_hash | text | no | SHA-256 of the raw request body |
| response_status | integer | no | HTTP status of the original success |
| response_body | jsonb | yes | Original success body replayed verbatim; null for webhook acks |
| created_at | timestamptz | no | |

**Indexes**

- `uq_idempotency_scope_key` unique on `(scope, key)`
- `ix_idempotency_created` on `(created_at)`

**Invariants**

- Keys replay within 24 hours of `created_at`; older rows are treated as absent and re-created
- Replay requires `request_hash` to match; a conflicting body under the same key returns `409 IDEMPOTENCY_CONFLICT`
- Webhook scopes acknowledge duplicate event ids without re-running side effects
- Rows never contain card data, tokens, or credentials

## outbox_events

Transactional outbox for cross-context integration events (M8). A business
write and its event row commit in the same transaction; a dispatcher claims
pending rows with `FOR UPDATE SKIP LOCKED` and delivers them at least once.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; also the integration event id |
| event_name | text | no | Past-tense event name, e.g. `ArticlePublished` |
| aggregate_type | text | no | Producing aggregate type; falls back to the event name when the event does not declare one |
| aggregate_id | text | yes | Prefixed or raw aggregate id; derived from event metadata or a known payload id |
| payload | jsonb | no | Event payload snapshot |
| occurred_at | timestamptz | no | Domain occurrence time |
| available_at | timestamptz | no | Next delivery attempt, or claim-lease expiry while `processing` |
| status | text | no | `pending` \| `processing` \| `processed` \| `dead` |
| attempts | integer | no | Delivery attempts so far |
| last_error | text | yes | Last handler failure |
| processed_at | timestamptz | yes | Successful delivery time |
| created_at | timestamptz | no | |

**Indexes**

- `ix_outbox_status_available` on `(status, available_at)`
- `ix_outbox_event_time` on `(event_name, occurred_at)`
- `ix_outbox_aggregate` on `(aggregate_type, aggregate_id)`

**Invariants**

- Events are never written directly outside a business transaction
- Delivery is at least once; failures back off exponentially and stop at `dead`
- A consumer never relies on exactly-once delivery; it dedupes by event id

## event_consumptions

Per-handler dedupe guard (M8). The handler runs first and the row is inserted
after success, so a crash may re-run a handler; handlers must remain
database-idempotent.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| event_id | uuid | no | References `outbox_events.id` by id |
| consumer | text | no | Handler identity, e.g. class name |
| created_at | timestamptz | no | |

**Indexes**

- `uq_event_consumption` unique on `(event_id, consumer)`
- `ix_event_consumption_consumer` on `(consumer, created_at)`

**Invariants**

- A duplicate `(event_id, consumer)` is treated as already delivered
- The guard is per consumer, so two handlers may each process the same event once

## dashboard_snapshots (deferred)

Reserved for pre-aggregated daily metrics if dashboard queries ever breach latency budgets. The live dashboard is assembled from public facade reads and cached for `OPS_DASHBOARD_CACHE_SECONDS` (30 by default); no snapshot table exists. Creation is triggered by p95 aggregation latency above 300 ms over a rolling window, or any source table exceeding 100k rows.

---

# Cross-Context References

| Direction | Reference |
|-----------|-----------|
| → All contexts | Reads through public modules only |
| → Identity | `actor_user_id`, `staff_user_id` |
| ← All contexts | Events consumed to raise/refresh alerts (Operations owns alert state) |
| ← Notifications | Dead-letter deliveries raise `notification_dead` |

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `../domain-model.md` | Operations domain |
| `../bounded-context.md` | Operations reads everything, owns almost nothing |
| `../api-specification.md` | Admin alerts and inbox APIs |
| `pharmacy-authorisation.md` | Clinical audit lives there, not here |

---

# Acceptance Criteria

- No business table exists in `operations` that another context owns
- Audit rows are produced for all privileged admin writes
- Dashboard preferences are per-user and fail closed to defaults

---

# Guiding Principle

> **Operations is a mirror, not a warehouse. If the same fact is stored twice, one of the copies will lie.**
