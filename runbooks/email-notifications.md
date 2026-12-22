# Email Notifications Runbook

> **ruby-veterinary Documentation**
>
> **Document:** Transactional Email & Newsletter — Operations Runbook
>
> **Version:** 1.0.0
>
> **Status:** Living
>
> **Owner:** Notifications / Platform
>
> **Classification:** Operations

---

# Purpose

This runbook covers the M9 email path: SMTP configuration, local Mailpit,
Handlebars templates, queued delivery and retries, admin visibility, newsletter
double opt-in, health reporting, and production checks.

The API is **not** an MTA. It sends through a transactional email provider's
SMTP relay using Nodemailer. Production boot refuses the development console/JSON
transports and requires complete SMTP credentials.

---

# Environment Matrix

| Setting | Development | Test / CI | Production |
|---|---|---|---|
| `EMAIL_TRANSPORT` | `smtp` (Mailpit) or `console` | `json` | `smtp` only |
| SMTP host | `localhost:1025` | none | provider relay host |
| SMTP auth | none | none | `SMTP_USER` + `SMTP_PASS` required |
| `EMAIL_FROM_ADDRESS` | `no-reply@ruby-veterinary.example.com` | same | verified sender/domain |
| DKIM | optional | unset | recommended, all three values together |
| Newsletter token secret | dev default | CI secret | unique long random value |
| Auth token secret (`AUTH_TOKEN_SECRET`) | dev default | CI secret | unique long random value; default rejected in production |
| Jobs | `JOBS_ENABLED=true` | `false` (inline) | `true` |
| Mailpit | `http://localhost:8025` | not used | never used |

`EMAIL_TRANSPORT=console` prints rendered mail instead of sending it.
`EMAIL_TRANSPORT=json` uses Nodemailer's JSON transport and is for tests and
local inspection only. Both are rejected when `NODE_ENV=production`.

---

# Local Setup with Mailpit

The parent repository's development compose file starts Mailpit with the rest
of the infrastructure:

```bash
# from the repository root
docker compose -f infrastructure/docker-compose.dev.yml up -d
docker compose -f infrastructure/docker-compose.dev.yml ps
```

Mailpit endpoints:

- SMTP: `localhost:1025` (no authentication)
- Web inbox: <http://localhost:8025>
- Health: `/livez` and `/readyz`

Copy `ruby-veterinary-api/.env.example` to `.env` and confirm:

```dotenv
EMAIL_TRANSPORT=smtp
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_SECURE=false
SMTP_USER=
SMTP_PASS=
EMAIL_FROM_ADDRESS=no-reply@ruby-veterinary.example.com
APP_PUBLIC_URL=http://localhost:3001
API_PUBLIC_URL=http://localhost:3000
NEWSLETTER_TOKEN_SECRET=dev-newsletter-token-secret-change-me
NEWSLETTER_CONFIRM_REDIRECT_URL=http://localhost:3001/newsletter/confirm
NEWSLETTER_UNSUBSCRIBE_REDIRECT_URL=http://localhost:3001/newsletter/unsubscribe
AUTH_TOKEN_SECRET=dev-auth-token-secret-change-me
PASSWORD_RESET_TTL_MINUTES=30
EMAIL_VERIFICATION_TTL_HOURS=24
DATA_EXPORT_URL_TTL_HOURS=24
```

`AUTH_TOKEN_SECRET` signs password-reset and email-verification tokens; the
production boot rejects the development default. `DATA_EXPORT_URL_TTL_HOURS` is
capped at 7 days (168 hours).

Generate a flow (appointment request, intake, prescription decision, or
newsletter subscribe) and open Mailpit. The confirmation email contains the
signed link used to finish double opt-in.

To inspect every template without running a flow:

```bash
cd ruby-veterinary-api
pnpm email:preview
```

Previews are written to `dist/email-previews/<template-id>/` with subject, HTML,
text, and any headers. There are 35 templates; flows with an existing source
event are wired (including the M14 identity/account lifecycle templates listed
below).

---

# Production SMTP Checklist

1. Choose a transactional provider and create a sending domain/API key.
2. Verify the sending domain and add SPF, DKIM, and DMARC records.
3. Set `EMAIL_TRANSPORT=smtp`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`,
   `SMTP_USER`, and `SMTP_PASS` in the VPS environment (never in the repo).
4. Set a verified `EMAIL_FROM_ADDRESS`; optionally set `EMAIL_REPLY_TO`.
5. Set `APP_PUBLIC_URL` to the public frontend origin (account, reset,
   verification and staff links) and `API_PUBLIC_URL` to the public API origin
   (newsletter confirm/unsubscribe links).
6. Generate a unique `NEWSLETTER_TOKEN_SECRET`; the development default is
   rejected at boot.
7. Set `NEWSLETTER_CONFIRM_REDIRECT_URL` and
   `NEWSLETTER_UNSUBSCRIBE_REDIRECT_URL` to public front-end pages
   (`/newsletter/confirm` and `/newsletter/unsubscribe`).
8. Leave all DKIM values empty or set `EMAIL_DKIM_DOMAIN`,
   `EMAIL_DKIM_SELECTOR`, and `EMAIL_DKIM_PRIVATE_KEY` together.
9. Start the API and check `GET /api/v1/health/ready`.
10. Send one real message to a monitored inbox and verify SPF/DKIM/DMARC pass.

Production boot fails fast when transport or SMTP credentials are incomplete.
An unreachable SMTP server does **not** fail boot or readiness; the email check
reports `degraded` and queued deliveries retry.

---

# Delivery Lifecycle

`notifications.deliveries` is the source of truth.

| State | Meaning |
|---|---|
| `queued` | Persisted and waiting; never means delivered |
| `sending` | Claimed by a worker with a lease in `next_attempt_at` |
| `failed` | Attempt failed; retry scheduled with backoff |
| `sent` | Transport returned a message id; `sent_at` is set |
| `dead` | Attempts exhausted; `AlertRaised` is published |
| `suppressed` | Marketing mail blocked by a suppression |

- Work is queued through pg-boss job `notification.deliver` with a per-delivery
  singleton key.
- A sweeper runs every 30 seconds and re-enqueues due rows and expired `sending`
  leases. It is safe across instances.
- Backoff is exponential with up to 25% jitter, capped by
  `EMAIL_RETRY_MAX_MS`. `EMAIL_MAX_ATTEMPTS` defaults to 5.
- The worker rechecks marketing suppression immediately before sending.
- Render failures persist a terminal `failed` delivery row rather than throwing
  before persistence.
- `NotificationDelivered` is emitted only after a transport result or terminal
  state. Care Coordination flips a form-alert email row to `delivered` only when
  the event status is `sent`.

When `JOBS_ENABLED=false`, delivery runs inline on the same code path. This is
used by tests and is not a production configuration.

---

# Templates

Templates live in
`ruby-veterinary-api/src/modules/notifications/templates/emails/<template-id>/`.
Each has `subject.hbs`, `html.hbs`, and `text.hbs`. Layouts and partials live in
the sibling `layouts/` and `partials/` directories.

Rules:

- Handlebars strict mode is enabled; a missing property fails the render.
- HTML is escaped by default. Do not use triple braces for user-provided data.
- Subjects and header values are CR/LF-sanitized to prevent header injection.
- CSS is inlined with `juice` (pinned to 11.x because 12.x is ESM-only).
- Optional context keys are normalized to `null`; clinic name/address/email/logo
  are normalized to strings so `#if` does not throw.
- Per-template snapshots and strict/escaping/missing-variable tests gate changes.

To add or change a template, update the context type, registry, fixture, and
snapshot together. Never render a template from an ad-hoc object in a handler.

---

# Admin Delivery Visibility

Both endpoints require `ops:read`; retry is audited as
`notification.delivery.retry` against `notification_delivery`.

```http
GET /api/v1/admin/notifications/deliveries
  ?status=failed
  &template=newsletter-confirm
  &correlationType=form_submission_alert
  &correlationId=<uuid>
  &createdFrom=2026-12-01T00:00:00Z
  &createdTo=2026-12-31T23:59:59Z
  &limit=50
  &cursor=dlv_...
```

```http
POST /api/v1/admin/notifications/deliveries/:id/retry
```

Retry resets `failed`, `dead`, or `suppressed` rows to `queued`, clears the
provider id/error/sent time, re-renders from stored `context_json`, and
re-enqueues. Retry is a no-op for `queued`, `sending`, and `sent` rows; it never
sends an already-sent delivery twice. Unknown templates/statuses and malformed
ids return `400`; an unknown delivery returns `404`.

Use retry only after fixing the cause (SMTP outage, template bug, bad recipient).
A dead row already raised `AlertRaised`; M10 owns the operations dashboard.

---

# Newsletter Double Opt-In

1. `POST /api/v1/newsletter/subscribe` stores a `pending` subscriber and emits
   `NewsletterSubscriptionRequested`.
2. Notifications sends `newsletter-confirm` with signed confirm and unsubscribe
   links. This message is transactional and bypasses marketing suppression.
3. `GET /api/v1/newsletter/confirm?token=...` verifies the token, moves
   `pending` → `confirmed`, emits `NewsletterSubscribed`, and redirects with
   `?status=confirmed`. Invalid, expired, or tampered tokens redirect with
   `?status=invalid`.
4. `NewsletterSubscribed` triggers the `newsletter-welcome` marketing message.
5. Unsubscribe works through the signed GET link and RFC 8058 one-click
   `POST /api/v1/newsletter/unsubscribe?token=...`. Both redirect/return
   neutrally and upsert the marketing suppression.

Tokens are HMAC-signed, single-purpose, expiring, and bound to the subscriber id,
address, consent version, and purpose. A confirm token cannot unsubscribe and an
unsubscribe token cannot confirm. Confirm links expire after
`NEWSLETTER_CONFIRM_TTL_HOURS` (default 48); unsubscribe links after
`NEWSLETTER_UNSUBSCRIBE_TTL_HOURS` (default 720).

`List-Unsubscribe` and `List-Unsubscribe-Post: List-Unsubscribe=One-Click`
headers are emitted on marketing mail. Suppression applies to marketing mail
only.

Admin newsletter administration (M14):
- `GET /api/v1/admin/newsletter/subscribers` (`content:write`, `no-store`)
  supports `status`, `q`, `source`, `from`, `to`, `limit`, `cursor` and returns
  `meta.counts` (`pending`, `confirmed`, `unsubscribed`, `total`).
- `GET /api/v1/admin/newsletter/subscribers/export` (`content:write`, `no-store`)
  applies the same filters and returns a `text/csv; charset=utf-8` attachment
  (`newsletter-subscribers.csv`) with RFC 4180 quoting and formula-prefix
  neutralisation. The export is audited as `newsletter.subscribers.export`
  with redacted filters and row count only; subscriber emails are never written
  into audit diffs.

M14 account templates and links:
- `account-welcome` — `ClientRegistered`
- `email-verification` — `EmailVerificationRequested`; link is
  `{APP_PUBLIC_URL}/verify-email?token=...` (TTL `EMAIL_VERIFICATION_TTL_HOURS`,
  default 24)
- `password-reset` — `PasswordResetRequested`; link is
  `{APP_PUBLIC_URL}/reset-password?token=...` (TTL `PASSWORD_RESET_TTL_MINUTES`,
  default 30)
- `password-changed` — `PasswordChanged`
- `data-export-ready` — `DataExportReady`; signed download URL with expiry from
  `DATA_EXPORT_URL_TTL_HOURS` (default 24, capped at 7 days)

Self-service auth endpoints are throttled at 10 per 10 minutes per IP; logs,
audit diffs, and email contexts never include passwords, raw tokens, token
hashes, or exported data. `AccountDeletionRequested` unsubscribes matching
newsletter subscribers.

---

# Health and Metrics

`GET /api/v1/health/ready` includes an `email` check:

| `smtpStatus` | Meaning |
|---|---|
| `ok` | SMTP connection/verification succeeded |
| `degraded` | SMTP is configured but unreachable or failing |
| `disabled` | Console/JSON transport is active (development/test) |

The email check always reports `up`; SMTP failure never makes the API unready.
Alert on `smtpStatus=degraded` and on dead-delivery growth.

Metrics:

- `notification_sent_total`
- `notification_failed_total`
- `notification_dead_total`
- `notification_suppressed_total`

---

# Troubleshooting

| Symptom | Check |
|---|---|
| API refuses to boot in production | `EMAIL_TRANSPORT=smtp`; host/from/user/pass set; newsletter and auth token secrets changed from defaults; DKIM values all-or-none |
| Mailpit inbox stays empty | API `.env` points at `localhost:1025`, `SMTP_SECURE=false`, Mailpit healthy |
| `degraded` readiness | DNS, firewall, provider credentials, sender verification |
| Delivery stuck `sending` | Lease expires after `EMAIL_LEASE_SECONDS`; the 30s sweeper requeues it |
| Delivery `dead` | Inspect `last_error`, fix cause, then admin retry; confirm `AlertRaised` exists |
| Confirmation link always invalid | `NEWSLETTER_TOKEN_SECRET` changed after link issued, link expired, or `API_PUBLIC_URL` points at the wrong host |
| Confirm redirects but no welcome mail | Welcome is marketing; check suppression, then delivery list |
| One-click unsubscribe does nothing | The POST must target the signed unsubscribe URL (token in query); inspect provider logs and suppression row |
| Strict render error | Missing required context key; update the event/context/fixture, not the template with a fallback |

---

# Security Notes

- Never commit SMTP credentials, DKIM private keys, or token secrets.
- Never log full message bodies or tokens; delivery `last_error` is truncated.
- Suppression addresses are lower-cased; confirmation is neutral to avoid
  subscriber enumeration.
- Newsletter confirmation is transactional; welcome and campaigns honour
  suppression.
- Use a dedicated sending subdomain so clinic mail reputation is isolated.

---

# Related Documents

| Document | Relationship |
|---|---|
| `../data-model/notifications.md` | Delivery and suppression tables |
| `../data-model/publishing.md` | Newsletter subscriber state and tokens |
| `../domain-events.md` | `NewsletterSubscriptionRequested`, `NewsletterSubscribed`, `NotificationDelivered`, `AlertRaised` |
| `../api-specification.md` | Newsletter and admin delivery endpoints |
| `../architectural-decision-record.md` | ADR-0013 transactional email |
| `telegram-setup.md` | Staff handoff channel (unchanged by M9) |
