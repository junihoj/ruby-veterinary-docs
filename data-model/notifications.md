# Notifications Data Model

> **ruby-veterinary Documentation**
>
> **Document:** Notifications Data Model
>
> **Version:** 1.0.0
>
> **Status:** Living Document
>
> **Owner:** Notifications Bounded Context
>
> **Classification:** Supporting Domain
>
> **Schema:** `notifications`

---

# Purpose

Defines the tables behind the delivery layer: durable email deliveries with retry state, marketing suppressions, and the legacy notification/alert tables retained for compatibility. Notifications is a leaf schema — nothing depends on its availability for core flows.

---

# Responsibilities

The Notifications context owns:

- Durable email delivery rows, attempts, leases, and retry state (M9)
- Marketing suppression addresses (M9)
- Rendering and transport of transactional and marketing email
- Legacy notification rows and alert subscriptions retained from the original model
- Form-alert routing state created through Care Coordination

It does **not** own the business objects it reports on (orders, prescriptions, submissions). Templates reference those objects by id and type.

---

# Aggregate Roots

| Aggregate | Root | Notes |
|-----------|------|-------|
| NotificationDelivery | `deliveries` | One rendered email intent; retry state and provider proof move with it (M9) |
| Suppression | `suppressions` | One marketing-suppressed address (M9) |
| Notification | `notifications` | Legacy intent row; retained unchanged |

---

# Entities

## deliveries

M9's durable email delivery record. The row is created before any transport call and is the admin/ops source of truth.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `dlv_…` |
| template_id | text | no | Registry id, e.g. `newsletter-confirm` |
| to_address | citext | no | Lower-cased recipient |
| subject | text | no | Rendered subject at enqueue time |
| status | text | no | `queued` \| `sending` \| `failed` \| `sent` \| `dead` \| `suppressed` |
| attempts | integer | no | Incremented atomically on claim |
| next_attempt_at | timestamptz | no | Due time; also carries the worker lease while `sending` |
| provider_message_id | text | yes | Nodemailer message id after a successful send |
| last_error | text | yes | Last transport/render/suppression reason, truncated |
| correlation_type | text | yes | e.g. `form_submission_alert` |
| correlation_id | text | yes | Owning business id or alert row id |
| event_id | uuid | yes | Event or alert id used for idempotency; nullable for direct sends |
| context_json | jsonb | yes | Internal render context used by admin retry |
| created_at | timestamptz | no | |
| sent_at | timestamptz | yes | Set only after transport success |

**Indexes**

- `uq_notification_deliveries_event` unique on `(event_id, template_id, to_address)`
- `ix_notification_deliveries_due` on `(status, next_attempt_at)`
- `ix_notification_deliveries_template` on `(template_id, created_at desc)`
- `ix_notification_deliveries_correlation` on `(correlation_type, correlation_id)`

**Invariants**

- A row is created before the adapter is called; `queued` never means delivered
- Only a transport success sets `sent`, `provider_message_id`, and `sent_at`
- Retries are bounded; a terminal failure becomes `dead` and raises `AlertRaised`
- Marketing suppression is rechecked by the worker before sending
- Admin retry resets attempts and re-renders from `context_json`
- Render failures persist a terminal `failed` row rather than throwing before persistence

## suppressions

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| address | citext | no | PK; lower-cased address |
| reason | text | no | e.g. `newsletter_unsubscribe` |
| created_at | timestamptz | no | |

**Invariants**

- Suppression applies to marketing mail only
- Transactional mail (for example a requested newsletter confirmation) bypasses it
- Unsubscribe upserts the suppression even when the subscriber row is already `unsubscribed`

## notifications (legacy)

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `ntf_…` |
| type | text | no | e.g. `appointment_received`, `prescription_approved`, `order_paid`, `newsletter`, `alert_form`, `alert_escalation` |
| subject | text | no | |
| body_text | text | no | Plain-language body; fallback copy is mandatory |
| audience | text | no | `owner` \| `staff` \| `public_subscriber` |
| recipient_user_id | uuid | yes | Cross-schema ref by id |
| recipient_email | citext | yes | For email channel |
| recipient_phone | text | yes | For WhatsApp template channel |
| source_type | text | no | Owning context type |
| source_id | uuid | no | Id of originating business object |
| priority | text | no | `normal` \| `high` \| `critical` |
| status | text | no | `pending` \| `partially_delivered` \| `delivered` \| `failed` \| `suppressed` |
| created_at | timestamptz | no | |
| delivered_at | timestamptz | yes | |

**Indexes**

- `ix_notifications_source` on `(source_type, source_id)`
- `ix_notifications_pending` on `(status, created_at)` where `status = 'pending'`
- `ix_notifications_recipient` on `(recipient_user_id, created_at desc)`

**Invariants**

- Owner-facing notifications never contain another client's data
- `critical` priority alerts always attempt at least dashboard + one external channel
- Suppression (newsletter unsubscribe) sets `suppressed` and does not retry

> **Legacy:** The three tables below predate M9 and are retained unchanged. New
> email work uses `deliveries` and `suppressions`; the legacy tables remain
> documented until a later cleanup migration.

## delivery_channels (legacy)

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| code | text | no | Unique: `email`, `whatsapp_template`, `in_app_dashboard` |
| adapter | text | no | Outbound adapter binding name |
| active | boolean | no | |
| config_json | jsonb | yes | Non-secret config only (from address, template ids) |

**Invariants**

- Secrets (SMTP creds, API tokens) live in the VPS environment, never in `config_json`

## delivery_attempts (legacy)

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| notification_id | uuid | no | FK → `notifications.id` |
| channel_id | uuid | no | FK → `delivery_channels.id` |
| status | text | no | `queued` \| `sent` \| `delivered` \| `failed` \| `bounced` |
| provider_ref | text | yes | Message id from provider |
| error_code | text | yes | |
| error_message | text | yes | Truncated |
| attempt_number | smallint | no | Starts at 1 |
| created_at | timestamptz | no | |
| completed_at | timestamptz | yes | |

**Indexes**

- `ix_delivery_attempts_notification` on `(notification_id, created_at)`

**Invariants**

- Retry policy is bounded; permanent failures surface in the admin alert dashboard
- Provider webhook status callbacks update attempts by `provider_ref`

## alert_subscriptions (legacy)

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| staff_user_id | uuid | no | Cross-schema ref by id |
| alert_type | text | no | `form_submission`, `bot_escalation`, `rx_queue`, `payment_failure`, `backup_failure` |
| channel | text | no | `dashboard`, `email`, `whatsapp` |
| active | boolean | no | |
| created_at | timestamptz | no | |

**Indexes**

- `uq_alert_subs` unique on `(staff_user_id, alert_type, channel)`

---

# M9 Implementation Notes

- Email transport is Nodemailer behind `EmailPort`; production boot requires
  `EMAIL_TRANSPORT=smtp`, a host, from address, and SMTP credentials. Console
  and JSON transports are development/test only.
- Templates are strict Handlebars with layouts, partials, HTML escaping,
  required-context validation, CSS inlining, and per-template snapshots. All 32
  templates exist; only the flows whose source events exist are wired.
- Delivery work is queued through pg-boss (`notification.deliver`) and claimed
  with a `sending` lease stored in `next_attempt_at`. When jobs are disabled in
  tests the same processing path runs inline.
- Backoff is exponential with jitter, capped by `EMAIL_RETRY_MAX_MS`. A
  delivery becomes `dead` at `EMAIL_MAX_ATTEMPTS`.
- Dead deliveries publish `NotificationDelivered` with status `dead` and a
  durable `AlertRaised`; M10 owns the operations dashboard.
- Form alerts create one dashboard row and one queued email row per resolved
  staff recipient. Care Coordination flips an email row to `delivered` only
  after `NotificationDelivered` with status `sent`.
- Staff recipient precedence is `STAFF_ALERT_RECIPIENTS`, then active staff with
  `ops:read`, then legacy `FORM_ALERT_EMAIL` outside production.
- SMTP readiness is reported as `ok`, `degraded`, or `disabled` and never makes
  the API unready.
- Admin delivery list and retry endpoints require `ops:read`; retry is audited.

---

# Cross-Context References

| Direction | Reference |
|-----------|-----------|
| ← All contexts | Raise notifications via events; never call Notifications inside a critical transaction |
| ← Care Coordination | Creates one dashboard alert plus queued email alert rows per staff recipient |
| ← Publishing | `NewsletterSubscriptionRequested` and `NewsletterSubscribed` drive confirmation and welcome mail |
| → Operations | `AlertRaised` and `NotificationDelivered` feed the future M10 operations dashboard |
| → Care Coordination | `NotificationDelivered` with status `sent` is the only proof that flips an email alert row |

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `../domain-model.md` | Notifications domain |
| `../domain-events.md` | `NotificationDelivered`, `AlertRaised`, and event subscribers |
| `../api-specification.md` | Admin delivery list/retry API |
| `../runbooks/email-notifications.md` | SMTP, Mailpit, template, retry, and newsletter operations |
| `../engineering-guidelines.md` | Outbound adapter patterns |

---

# Acceptance Criteria

- Owner notifications and staff alerts are distinguishable by `audience`
- A queued delivery never claims success; only transport success sets `sent`
- Failed deliveries raise alerts without failing the originating user request
- Newsletter suppression is immediate and applies to marketing mail only
- Newsletter confirm/unsubscribe tokens are single-purpose, signed, expiring, and rejected when tampered
- No secrets appear in delivery, suppression, or alert rows
- Admin retry is bounded, audited, and idempotent for already-terminal rows

---

# Guiding Principle

> **Tell the right person the right thing, then get out of the way. If delivery fails, visibility of the failure matters more than another blind retry.**
