# Data Retention and Deletion Policy

> **ruby-veterinary Documentation**
>
> **Document:** Data Retention and Account Deletion Policy
>
> **Version:** 1.0.0
>
> **Status:** Living (operational baseline pending legal sign-off)
>
> **Owner:** Identity & Access / Operations
>
> **Classification:** Runbook & Policy

---

# Purpose

This runbook defines how account deletion requests are handled, what each
bounded context retains or anonymises, and which legal/product questions remain
open for the clinic owner. It reconciles with
`../database/backup-and-recovery.md` and the M14 implementation.

---

# Deletion Request Procedure

1. An authenticated client calls `POST /api/v1/auth/me/deletion-request`.
2. The endpoint is idempotent (one `identity.deletion_requests` row per user)
   and returns `202 { status: "requested" }`.
3. In the initial transaction the account is immediately disabled:
   `status = 'deleted'`, `deleted_at` set, `password_hash`, `display_name`, and
   `phone` cleared, `token_version` bumped, all refresh sessions revoked, and
   `TokenVersionStore` invalidated. The email is preserved as a non-reusable
   tombstone pending legal review.
4. `AccountDeletionRequested` is emitted through the transactional outbox with
   `userId` and `requestId`. Consumers apply their own idempotent retention
   actions through integration events; no consumer reads another context's
   tables.
5. A repeat request does not duplicate the row or event. Login, refresh, and
   existing access tokens fail immediately.
6. Export archives can be requested only while the account is active; archive
   objects are deleted after `DATA_EXPORT_URL_TTL_HOURS` (capped at 7 days) by
   `identity.exports.cleanup`, leaving safe request metadata.

---

# Per-Context Retention / Anonymisation Matrix

| Context | On `AccountDeletionRequested` | Retained | Notes |
|---|---|---|---|
| Identity (`identity`) | Disable account, clear password/display name/phone, bump token version, revoke sessions, invalidate token-version store, record deletion request | Email tombstone, roles, timestamps, deletion request metadata, deletion-request event | Email tombstone handling is an open legal question |
| Publishing (`publishing`) | Idempotently mark matching `newsletter_subscribers` row `unsubscribed` by account email; no email addresses in audit diffs | Subscriber row (status `unsubscribed`) and consent history | Supported by `PublishingAccountDeletionHandler` |
| Commerce (`commerce`) | Cancel active/paused subscriptions (`cancelReason = 'Account deletion requested.'`); revoke active `product_download_grants`; retain orders/items/payments/refunds/fulfilments | Orders, payments, refunds, fulfilments, cancelled subscription ledger | Financial retention; no card data is ever stored |
| Client & Patient Records (`clients`) | Anonymise contact profile (`Deleted user`, email null, phone `redacted`, null address, status `deleted`); delete medical-history upload binaries from object storage; mark references `deleted/<id>` | Pets and medical-history metadata pseudonymously; clinical history | Binary upload deletion implemented; metadata retained for clinical continuity |
| Care Coordination (`intake`) | Redact contact name/phone/email and address/notes on linked appointment requests and intake submissions; delete intake history upload binaries and mark references `deleted/<id>` | Appointment/intake clinical context (pet, reason, status, upload metadata) | Upload objects removed; metadata retained |
| Care Messaging (`messaging`) | Delete user-linked conversations and dependent client-visible/internal messages, sessions, handoffs, provider threads, menu states in one transaction | None for user-linked chat conversations | Supports export with `visibility='client'` messages only and internal notes excluded |
| Pharmacy Authorisation (`pharmacy`) | Retain clinical/pharmacy records; context has no contact columns of its own | Prescription requests, decisions, responses, audit rows, patient associations | Append-only decision/audit triggers unchanged |
| Notifications (`notifications`) | No direct deletion consumer in M14; transactional delivery rows are retained for operational audit; marketing suppression remains authoritative | Delivery metadata and suppressions | Open question: retention period for email delivery metadata |
| Operations (`operations`) | No direct deletion consumer; audit rows and outbox/consumption records follow retention policy | Append-only audit trail, outbox/dead-letter history | Audit rows retained where policy requires |
| Object storage (SeaweedFS) | Medical-history and intake upload objects deleted on account deletion; expired export archive objects deleted by cleanup job | Backups age out per backup schedule | Backups may retain deleted objects until expiry |

---

# Housekeeping Jobs and Configuration

| Job | Schedule | Effect | Config |
|---|---|---|---|
| `operations.idempotency.retention` | Daily `0 3 * * *` | Purges idempotency keys older than retention window | `IDEMPOTENCY_RETENTION_HOURS` |
| `identity.sessions.retention` | Daily `15 3 * * *` | Deletes refresh sessions past `expires_at` | — |
| `identity.auth_tokens.retention` | Daily `20 3 * * *` | Deletes expired/used password-reset and email-verification tokens | `PASSWORD_RESET_TTL_MINUTES`, `EMAIL_VERIFICATION_TTL_HOURS` |
| `identity.exports.cleanup` | Daily `30 3 * * *` | Deletes expired export archive objects and clears object keys | `DATA_EXPORT_URL_TTL_HOURS` |
| `messaging.chat.retention` | Daily `45 3 * * *` | Purges old closed/inactive conversations and dependents in bounded batches, preserving active sessions, open handoffs, and newer rows | `CHAT_RETENTION_DAYS` (default 30) |

Jobs register `work`/`schedule` only when `JOBS_ENABLED=true`; tests call their
deterministic `purge(now?)` methods directly.

---

# Data Export Contents

`GET /api/v1/auth/me/data-export` queues `identity.data-export`, which assembles
a gzipped JSON archive by facade reads from owning contexts:

- Identity profile, roles, verification metadata, created/last-login timestamps.
- Client profile, pets, medical-history metadata.
- Care Coordination appointments/intake submissions.
- Commerce orders, subscriptions, payments/refunds, download grant metadata.
- Pharmacy prescription requests/decisions/owner responses.
- Care Messaging user-linked conversations and client-visible messages.
- Publishing newsletter state matching the account email.

Excluded: password hashes, token rows/hashes, raw tokens, session secrets, card
data, and internal staff notes. Binary files are not embedded in v1.

---

# Open Legal / Product Questions for the Owner

1. **Retention periods:** exact retention period for medical records, tax
   records, chat transcripts, notification delivery metadata, and audit rows.
2. **Tax and clinical obligations:** whether local veterinary/consumer law
   requires longer retention of clinical notes, prescriptions, invoices, or
   pharmacy review records.
3. **Backup aging:** whether deletion requests require proactive backup
   rewriting/expiry confirmation beyond documented backup rotation.
4. **Email tombstone handling:** whether email addresses must be erased from
   `identity.users` after a cooling-off period or retained indefinitely to
   prevent re-registration impersonation; also whether a hashed tombstone is
   acceptable.
5. **Binary attachments in exports:** whether uploaded medical-history/PDF
   binaries must be included in data-export v1 (currently metadata only).
6. **Medical-history binary retention:** confirm whether deleting upload
   binaries while retaining metadata satisfies clinical retention obligations,
   or whether a legal hold/copy is required.
7. **Legal hold / exceptions:** process for suspending deletion when litigation,
   fraud investigation, or regulatory retention applies.

---

# Related Documents

- `../database/backup-and-recovery.md`
- `../data-model/identity.md`
- `../data-model/publishing.md`
- `../data-model/care-messaging.md`
- `../api-specification.md`
- `../implementations/m14.md`
