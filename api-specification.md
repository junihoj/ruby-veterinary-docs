# api-specification.md

> **ruby-veterinary Product Requirements Specification (PRS)**
>
> **Document:** API Specification
>
> **Version:** 1.1.0
>
> **Status:** Living Specification
>
> **Owner:** ruby-veterinary
>
> **Classification:** API Contract

---

# Purpose

This document defines the REST contract between `ruby-veterinary-web-frontend` and `ruby-veterinary-api`, and the inbound webhooks the API accepts from third parties.

It is the source of truth for resources, endpoints, payloads, authentication, and error behaviour. Engineering standards live in `engineering-guidelines.md`; machine-readable definitions are generated into `openapi/`.

---

# API Design Principles

- Consistent regardless of which bounded context owns the resource
- Predictable: plural nouns, standard verbs, standard envelopes
- Secure: least privilege by default, no secrets in URLs, no card data ever accepted
- Versioned: `/api/v1` prefix; breaking changes require a new major prefix
- Backward compatible: fields are added, never repurposed, within a version
- Fast: every public read must be cacheable and well within the sub-3s page budget

# Versioning Strategy

| Element | Rule |
|---------|------|
| Base path | `/api/v1` |
| Additive change | Same version; unknown response fields must be ignored by clients |
| Breaking change | New version prefix; old version supported for one release cycle |
| Deprecation | `Deprecation` and `Sunset` headers before removal |

# Authentication

| Surface | Mechanism |
|---------|-----------|
| Public reads (services, staff, hours, articles, catalog) | No authentication |
| Client actions (intake, orders, subscriptions) | `Authorization: Bearer <access token>` with client role claim |
| Staff back office, prescription decisions, catalog writes | Bearer token with additive staff role claims |
| Inbound webhooks (Telegram, payments) | Provider signature verification, not bearer tokens |
| Chat sessions (web widget) | HttpOnly cookie (`rv_chat_session`), set by `POST /chat/session` |
| Chat sessions (mobile) | `Authorization: Bearer <access token>` (30 min JWT), refreshable |
| Chat WebSocket | Cookie (web) or `auth.token` (mobile); validated on connection |
| Emergency surface | Must function with no session; never redirect to login |

Tokens: short-lived access token plus rotating refresh token (ADR-0011). Public browsing never requires a session.

# Common Response Format

```json
{
  "data": { "id": "apt_01H...", "status": "received" },
  "meta": { "requestId": "req_01H...", "timestamp": "2026-10-06T10:00:00Z" }
}
```

| Convention | Rule |
|------------|------|
| Collections | `data` is an array; pagination under `meta.pagination` (`limit`, `cursor` or `total`) |
| Creation | `201` with the created resource |
| No content | `204` with empty body |
| Idempotent retries | Same response as the original success |
| Identifiers | Prefixed opaque strings (`ord_`, `pet_`, `rx_`), never sequential integers |

# Error Model

```json
{
  "error": {
    "code": "PRESCRIPTION_REQUIRED",
    "message": "This order requires veterinary authorisation.",
    "details": [{ "field": "items.0.productId", "issue": "rx_only" }],
    "requestId": "req_01H..."
  }
}
```

| HTTP | `code` Examples | Meaning |
|------|-----------------|---------|
| `400` | `VALIDATION_FAILED`, `INVALID_TOKEN` | Input failed schema/field validation; or an invalid, expired, reused, or wrong-purpose account token (M14) |
| `401` | `TOKEN_EXPIRED`, `INVALID_CREDENTIALS`, `INVALID_SIGNATURE` | Missing or invalid authentication |
| `403` | `STAFF_ONLY`, `PRESCRIBER_REQUIRED`, `DOWNLOAD_NOT_AVAILABLE` | Authenticated but not permitted for this action |
| `404` | `RESOURCE_NOT_FOUND` | Absent or hidden from this caller |
| `409` | `IDEMPOTENCY_CONFLICT`, `STATE_CONFLICT`, `STOCK_CHANGED`, `EMAIL_TAKEN`, `ARTICLE_PUBLISHED`, `CATEGORY_IN_USE`, `TAG_IN_USE` | State conflict; safe to re-read and retry (M14 deletes carry usage counts in `details`) |
| `413` | `UPLOAD_TOO_LARGE` | Upload exceeds size limits |
| `422` | `PRESCRIPTION_PENDING`, `PRIMARY_VET_REQUIRED`, `PET_REQUIRED_FOR_PRESCRIPTION`, `EMAIL_VERIFICATION_REQUIRED` | Business rule blocks completion (Rx hold; missing pet/vet link; unverified email on a gated commerce action) |
| `429` | `RATE_LIMITED` | Throttled; `Retry-After` header set |
| `500` | `INTERNAL_ERROR` | Unexpected; request id logged for correlation |
| `503` | `DEPENDENCY_UNAVAILABLE` | External provider down; graceful fallback applies |

Error `code` values are stable API surface: clients branch on `code`, never on `message`.

---

# API Domains

## Auth API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `POST` | `/api/v1/auth/register` | Public | Create a client account |
| `POST` | `/api/v1/auth/login` | Public | Issue access + refresh tokens |
| `POST` | `/api/v1/auth/refresh` | Refresh token | Rotate tokens |
| `POST` | `/api/v1/auth/logout` | Bearer | Revoke refresh token |
| `GET` | `/api/v1/auth/me` | Bearer | Current identity and roles |
| `POST` | `/api/v1/auth/password/forgot` | Public, throttled | Validate email, always neutral `202 { status: 'accepted' }`; eligible active password user gets reset token + `PasswordResetRequested` |
| `POST` | `/api/v1/auth/password/reset` | Public, throttled | `204`; body `{ token, newPassword }`; single-use signed/hashed expiring token; bumps token version, revokes all sessions, emits `PasswordChanged` |
| `POST` | `/api/v1/auth/email/verify` | Public, throttled | `200 { status: 'verified' }`; body `{ token }`; consumes token, marks verified, emits `ClientEmailVerified` |
| `POST` | `/api/v1/auth/email/resend` | Bearer, throttled | `202 { status: 'accepted' }` neutral; replaces outstanding token for unverified client and emits `EmailVerificationRequested`; no-op when verified/staff |
| `GET` | `/api/v1/auth/me/data-export` | Bearer, throttled | `202 { status: 'queued' }`; creates or returns active export request and enqueues `identity.data-export` |
| `POST` | `/api/v1/auth/me/deletion-request` | Bearer, throttled | `202 { status: 'requested' }`; idempotent request, immediate disable/session revocation/token bump + `AccountDeletionRequested` |

Auth responses (`register`, `login`, `me`) include additive `emailVerified: boolean`. Registration remains non-blocking: unverified clients may log in, browse, and add items to cart, but Rx checkout and subscription creation are gated when `REQUIRE_VERIFIED_EMAIL_FOR` includes them (default `rx,subscription`, empty disables gating). Gated calls return `422 EMAIL_VERIFICATION_REQUIRED`. Existing service, non-Rx checkout, and renewals are unaffected.

Auth failure semantics (stable `code` surface):

- `401 TOKEN_EXPIRED` — access token past its TTL, or refresh session past `expires_at`.
- `401 INVALID_CREDENTIALS` — wrong password, unknown email, revoked or reused refresh token, or a deleted/disabled account.
- `400 INVALID_TOKEN` — invalid, expired, reused, or wrong-purpose password reset / email verification token.
- `409 EMAIL_TAKEN` — register with an email that already has an account.
- Refresh-token reuse (a revoked/rotated token presented again) is treated as compromise: **all of that user's sessions are revoked** and the request fails `401 INVALID_CREDENTIALS`.
- Password reset consumes the token once, updates the password hash, bumps `token_version` (immediately invalidating existing access tokens), and revokes all refresh sessions. Forgot responses are neutral for unknown, inactive, or passwordless accounts.
- Self-service auth, export, and deletion endpoints are `Cache-Control: no-store`; logs and audit never contain passwords, raw tokens, token hashes, reset/verification URLs with tokens, or exported archive data.

Cache policy: public reads (clinic content, catalog, publishing) answer `Cache-Control: public, max-age=60`; all auth responses and staff reads/writes answer `Cache-Control: no-store`. `GET /articles/redirects` and article `301` redirects are cacheable (`public, max-age=60`). Admin newsletter list/export are `no-store`. M15 adds stale-on-error only for the allowlisted anonymous public reads (catalog, published articles, categories/tags, clinic content, excluding signed document-download URLs, `301` redirects, health, metrics, and all personalised/admin routes): after freshness expires, a database/connectivity failure may serve the cached copy with `X-Cache: stale` and `Cache-Control: public, max-age=0, stale-if-error=<STALE_IF_ERROR_SECONDS>`. Domain errors are never masked. The cache is process-local, so multi-instance deployments can briefly disagree and restarts lose stale copies.

## Clinic Content API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/api/v1/clinic/hours` | Public | Standard and holiday hours |
| `GET` | `/api/v1/clinic/contact` | Public | Phone, address, emergency numbers |
| `GET` | `/api/v1/services` | Public | Service catalog with baseline pricing |
| `GET` | `/api/v1/services/:slug` | Public | Single service page |
| `GET` | `/api/v1/staff` | Public | Staff profiles grid |
| `GET` | `/api/v1/staff/:slug` | Public | Published staff profile by SEO slug |
| `GET` | `/api/v1/documents` | Public | Downloadable care sheets, waivers, travel certificates |
| `GET` | `/api/v1/documents/:id` | Public | Signed download link |

## Intake & Appointments API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `POST` | `/api/v1/appointment-requests` | Optional | Submit intake form; email routing fires |
| `POST` | `/api/v1/clients/intake` | Public or Bearer | New-client registration with history files |
| `POST` | `/api/v1/uploads/sign` | Bearer | Issue signed upload URL for PDF/JPEG history (`medical_history` records an `upl_…` row); owner-local media library flows live under `/admin/media` (M13) |
| `GET` | `/api/v1/clients/intake/:id/status` | Bearer | Submission status |
| `GET` | `/api/v1/admin/appointment-requests` | Staff (`care:write`) | Triage queue, status filter |
| `PATCH` | `/api/v1/admin/appointment-requests/:id` | Staff (`care:write`) | Triage: `received → triaged → scheduled \| declined` (`409 STATE_CONFLICT` on invalid transitions) |
| `GET` | `/api/v1/admin/clients/intake` | Staff (`care:write`) | Intake queue |
| `PATCH` | `/api/v1/admin/clients/intake/:id` | Staff (`care:write`) | Move to `in_review` or `rejected` |
| `POST` | `/api/v1/admin/clients/intake/:id/accept` | Staff (`care:write`) | File the Client + Pets through the Clients context module (Flow 2); `422 INTAKE_NOT_ACCEPTABLE` when `existingClient` lacks `clientId` |
| `GET` | `/api/v1/admin/uploads` | Staff (`care:write`) | Upload review queue |
| `GET` | `/api/v1/admin/uploads/:id/url` | Staff (`care:write`) | Signed download URL (ADR-0016) |
| `PATCH` | `/api/v1/admin/uploads/:id` | Staff (`care:write`) | Finalise (object must exist — `422 UPLOAD_MISSING`) or reject with reason |

`POST` bodies are idempotency-safe: retries with an `Idempotency-Key` header return the original result.

Form submissions route through `EmailPort` (console adapter until an SMTP provider is chosen, ADR-0013): each request records dashboard + email alert rows and attempts delivery — an alert failure never fails the owner's submission. Submission publishes `AppointmentRequested` / `IntakeSubmitted`; acceptance publishes `IntakeComplete`; upload finalisation publishes `HistoryUploadReceived`.

## Client & Patient Records API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/api/v1/pets` | Bearer | The caller's pets (pet-claim surface for commerce prefill; empty list until an intake is accepted) |
| `GET`/`POST` | `/api/v1/admin/clients` | Staff (`care:write`) | Client list (`q` over name/phone) and create (`409 ALREADY_LINKED` on a second active user link) |
| `GET`/`PATCH` | `/api/v1/admin/clients/:id` | Staff (`care:write`) | Client record (GET includes pets); soft-delete via status |
| `GET`/`POST` | `/api/v1/admin/clients/:id/pets` | Staff (`care:write`) | List and add pets |
| `GET`/`PATCH` | `/api/v1/admin/pets/:id` | Staff (`care:write`) | Pet record; `status: deceased` keeps history queryable |
| `GET`/`POST` | `/api/v1/admin/pets/:id/medical-history` | Staff (`care:write`) | History records (reference objects, ADR-0016); POST creates the row and returns a presigned PUT |
| `GET`/`POST` | `/api/v1/admin/pets/:id/primary-vet` | Staff (`care:write`) | Primary-vet link history; POST starts a new current link and closes the previous one in the same transaction (`422 NOT_A_VETERINARIAN` unless the target holds the veterinarian role) |

The one-current-primary-vet-per-pet partial unique index is the pharmacy guardrail (M5) — link changes must preserve it. `care:write` is granted to every staff role; client identities are 403 `STAFF_ONLY` on all `/admin` routes.

## Publishing API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/api/v1/articles` | Public | List with category/tag filters and pagination (`published_at desc`) |
| `GET` | `/api/v1/articles/redirects` | Public | Cacheable deterministic `oldSlug -> canonicalSlug` mappings for published articles; registered before `/articles/:slug` |
| `GET` | `/api/v1/articles/:slug` | Public | Current published article (`200` envelope); historical published slug returns raw `301 { canonicalSlug }` with `Location: /api/v1/articles/{canonicalSlug}`; otherwise `404` |
| `POST` | `/api/v1/articles` | Staff (`content:write`) | Create draft; slug checked against current and historical slugs |
| `PATCH` | `/api/v1/articles/:id` | Staff (`content:write`) | Edit content and metadata (title, excerpt, body, cover, category, tags, author, related, SEO); no `status` field; a changed slug records history in the same transaction |
| `POST` | `/api/v1/articles/:id/publish` | Staff (`content:publish`) | `draft -> published`; runs the publish gate and raises `ArticlePublished` exactly once; already published is a no-op; archived returns `409 STATE_CONFLICT` |
| `POST` | `/api/v1/articles/:id/unpublish` | Staff (`content:publish`) | `published -> draft`; raises `ArticleUnpublished` with reason `draft`; draft is a no-op; archived returns `409 STATE_CONFLICT` |
| `POST` | `/api/v1/articles/:id/archive` | Staff (`content:publish`) | `draft|published -> archived`; raises `ArticleUnpublished` with reason `archived` only when leaving published; archived is a no-op |
| `POST` | `/api/v1/articles/:id/restore` | Staff (`content:publish`) | `archived -> draft`; never auto-publishes; draft is a no-op; published returns `409 STATE_CONFLICT` |
| `DELETE` | `/api/v1/admin/articles/:id` | Staff (`content:delete`) | Hard-delete only never-published (`publishedAt === null`) drafts; published/archived return `409 ARTICLE_PUBLISHED`; audited |
| `GET` | `/api/v1/admin/articles` | Staff (`content:write`) | Draft read: every status, `q` over title/slug, `updated_at desc` |
| `GET` | `/api/v1/admin/articles/:id` | Staff (`content:write`) | Staff detail including drafts and archives |
| `GET` | `/api/v1/categories`, `/api/v1/tags` | Public | Taxonomy lists |
| `POST`/`PATCH` | `/api/v1/categories`, `/api/v1/tags` | Staff (`content:write`) | Taxonomy maintenance |
| `DELETE` | `/api/v1/admin/categories/:id?reassignTo=...` | Staff (`content:delete`) | Unused delete or transactional reassignment; used without `reassignTo` returns `409 CATEGORY_IN_USE` with usage counts in `error.details`; audited |
| `DELETE` | `/api/v1/admin/tags/:id?reassignTo=...` | Staff (`content:delete`) | Unused delete or transactional reassignment with duplicate tag-link dedupe; `409 TAG_IN_USE` with counts; audited |
| `POST` | `/api/v1/newsletter/subscribe` | Public | Start double opt-in; always neutral (rate limited) |
| `GET` | `/api/v1/newsletter/confirm` | Public | Verify signed token, confirm pending subscriber, `302` redirect |
| `POST` | `/api/v1/newsletter/confirm` | Public | Confirm with a signed token from the body or query; returns JSON |
| `GET` | `/api/v1/newsletter/unsubscribe` | Public | Verify signed token, unsubscribe, `302` redirect |
| `POST` | `/api/v1/newsletter/unsubscribe` | Public | RFC 8058 one-click unsubscribe; token from the signed URL query |

`content:write` is granted to `practice_manager`, `veterinarian`, and `vet_technician`. Public article, detail, category, and tag reads send `Cache-Control: public, max-age=60`; staff article reads and all writes send `no-store`.

Articles are authored by a staff profile: an optional `authorProfileId` must reference a published profile; when omitted the acting user's published profile is used, otherwise the byline is `null`. `relatedArticleIds` replaces the explicit relation set; public detail filters those relations to published articles and, when none remain, falls back to the latest three published articles in the same category.

Publishing is idempotent: `published_at` is set on the first publish and never moves, and a repeated publish raises no second event. Only the dedicated `publish`, `unpublish`, `archive`, and `restore` endpoints change lifecycle state (all require `content:publish`); `PATCH` rejects `status` (`400 VALIDATION_FAILED`). Archiving a published article raises `ArticleUnpublished` with reason `archived`; restoring an archived article always lands in `draft` and preserves slug history. Slugs remain editable after publish: every changed slug is stored in `publishing.article_slug_history` (globally unique) in the update transaction. New/updated slugs collide against current article slugs and other articles' history with `400 VALIDATION_FAILED`; reclaiming the same article's own historical slug removes that history row. Historical slugs for published articles return raw `301 { canonicalSlug }` with `Location: /api/v1/articles/{canonicalSlug}`; historical slugs for draft/archived articles remain `404`. The `301` intentionally bypasses the success envelope; the `200` path keeps it. `GET /articles/redirects` returns published old→current mappings only, excluding self/stale rows, and is cacheable.

Newsletter capture is double opt-in (M9): new and reactivated addresses are stored `pending` with `consented_at` set and receive a signed confirmation link. Duplicate submissions return a neutral `201` without revealing subscriber state; unsubscribed addresses return to `pending` and must confirm again. Confirmation moves `pending` → `confirmed` and raises `NewsletterSubscribed` only on the real transition. Confirmation and unsubscribe links are single-purpose, HMAC-signed, expiring, and rejected when tampered or used for the wrong purpose; GET links redirect to the configured front-end pages, including neutral redirects for invalid tokens. Unsubscribe also supports RFC 8058 one-click POST with `List-Unsubscribe` headers and immediately upserts the Notifications marketing suppression.

Admin newsletter administration (M14) adds `GET /api/v1/admin/newsletter/subscribers` (filters `status`, `q`, `source`, `from`, `to`, `limit`, `cursor`; cursor pagination with `meta.counts` for pending/confirmed/unsubscribed/total) and `GET /api/v1/admin/newsletter/subscribers/export` (same filters; RFC 4180 CSV, formula-prefix neutralisation, `text/csv; charset=utf-8` attachment `newsletter-subscribers.csv`). Both require `content:write` (no new permission) and return `no-store`. The export is audited as `newsletter.subscribers.export` with filters (email search redacted), row count, actor, and request id only — subscriber emails are never written to audit diffs.

## Catalog & Commerce API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/api/v1/products` | Public | Filter by pet type, life stage, condition; category facets |
| `GET` | `/api/v1/products/:slug` | Public | Product detail; payload varies by type: variants (simple/variable), members (grouped), slots + options (composite), external URL/button (external), virtual/downloadable flags |
| `GET`/`POST`/`PATCH`/`DELETE` | `/api/v1/cart`, `/api/v1/cart/items` | Bearer | Persistent cart; composite lines carry a `components` selection |
| `POST` | `/api/v1/checkout/quote` | Bearer | Totals: tax, shipping, pickup; composite lines re-priced from selected options |
| `POST` | `/api/v1/checkout` | Bearer | Place order; Rx carts create an `awaiting_prescription` hold (no payment) |
| `GET` | `/api/v1/orders` | Bearer | Order history with fulfilment state |
| `GET` | `/api/v1/orders/:id` | Bearer | Single order incl. Rx status and download grants |
| `GET` | `/api/v1/orders/:id/downloads` | Bearer | Downloadable files granted on the order, with remaining counts and expiry |
| `POST` | `/api/v1/downloads/:grantId/url` | Bearer | Issue a short-lived signed URL for one granted file (ADR-0016) |
| `POST`/`PATCH`/`DELETE` | `/api/v1/subscriptions` | Bearer | Auto-refill management (physical simple/variable products only) |
| `POST` | `/api/v1/admin/products` etc. | Staff (`catalog:write`) | Catalog maintenance across all seven product types |
| `POST` | `/api/v1/admin/products/:id/download-files` | Staff (`catalog:write`) | Create a downloadable file record and receive a presigned PUT upload URL |

Checkout accepts an `Idempotency-Key`; stock is reserved per variant or composite component (`STOCK_CHANGED` on conflict). `fulfilmentMethod` is `ship`, `pickup`, or `digital` (digital when every line is virtual/downloadable). Quote totals are deterministic from the clinic configuration: `taxTotal` applies `VAT_RATE_PERCENT` to `subtotal`, `shippingTotal` is `SHIPPING_FLAT_AMOUNT` for `ship` and `0` for `pickup`/`digital`, and `grandTotal = subtotal + taxTotal + shippingTotal` in the clinic currency (NGN). Rx lines are accepted at add-to-cart when they name an owned pet; checkout creates the approve-then-pay hold.

Composite lines carry a `components` selection validated against the product's slots (unknown slot/option or a per-slot count outside `minSelect`/`maxSelect` fails `400`); prices are re-read at quote — `fixed` from the parent's default variant, `sum` as the total of selected options with `price_override` substituting the candidate price. Derived flags apply to composite lines: prescription if any selected option product requires one (`422` at add), digital eligibility only when every selected component is virtual/downloadable.

On payment capture the order is paid, component/variant stock settles, a `product_download_grants` row is issued for each paid line whose product is downloadable (idempotent per line), and a fulfilment whose lines are all virtual/downloadable completes immediately. `GET /orders/:id/downloads` lists the grants; `POST /downloads/:grantId/url` answers `404` for unknown or foreign grants and `403 DOWNLOAD_NOT_AVAILABLE` when the grant is revoked, expired, or exhausted.

Subscriptions are physical `simple`/`variable` only (anything else `422`); an in-process timer picks `active` rows whose `next_order_at` is due, places a system order through the same idempotent checkout path (`Idempotency-Key` = `sub:<id>:<due-date>`), auto-captures it via the shared capture path, and advances `next_order_at`; a subscription that cannot reserve stock is paused instead of ordered.

## Pharmacy Authorisation API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/api/v1/prescriptions/queue` | Staff (`rx:review`) | Review queue |
| `GET` | `/api/v1/prescriptions/:id` | Staff (`rx:review`) | Request with patient history and prescriber context; appends a `viewed` audit row |
| `GET` | `/api/v1/prescriptions/:id/audit?limit=&cursor=` | Staff (`rx:review`) | Read-only audit trail newest-first (`createdAt desc, id desc`), cursor paginated; never appends a row. Fields: `id`, `prescriptionRequestId`, `actorUserId`, `action`, `details`, `requestId`, `createdAt`; known actions are `viewed`, `decision_recorded`, `queue_claimed`, `exported`, `client_responded` |
| `POST` | `/api/v1/prescriptions/:id/approve` | Staff (`rx:review`) | Approve; raises `PrescriptionApproved`, writes audit row |
| `POST` | `/api/v1/prescriptions/:id/reject` | Staff (`rx:review`) | Reject with reason |
| `POST` | `/api/v1/prescriptions/:id/query` | Staff (`rx:review`) | Request more information |

Owner-facing status is read-only through `GET /orders/:id`. The decision endpoint is the only place an Rx order can be released, and it always writes the append-only audit trail (ADR-0012). The audit endpoint reads the same append-only `pharmacy.rx_audit_log` table without appending; detail reads still append `viewed`.

Pharmacy rules:

1. Requests are created by checkout — one per order + pet + Rx line set — never by a POST. Rx lines require a `petId` (owned by the caller) at add-to-cart (`400 VALIDATION_FAILED` missing, `404` foreign); checkout derives each pet's current primary vet server-side (`422 PRIMARY_VET_REQUIRED` when no current link exists).
2. Queue and detail are readable by any `rx:review` holder; decisions additionally require the veterinarian role (`403 PRESCRIBER_REQUIRED` otherwise).
3. Decisions are append-only (ADR-0012): `pending → approved | rejected | queried`, `queried → approved | rejected`; a decided request answers `409 STATE_CONFLICT`. Optional `Idempotency-Key` replays the original response; a different body under the same key answers `409 IDEMPOTENCY_CONFLICT`.
4. Approval releases the order to `paid` once payment is captured (events, never a direct status write). Rejection cancels the order and releases reserved stock; a captured payment is refunded.

## Care Messaging

Chat sessions are anonymous (no user account required). The real-time
protocol is defined in `messaging-protocol.md`; this section covers the
REST endpoints and the WebSocket endpoint reference.

### Chat Session Endpoints

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `POST` | `/api/v1/chat/session` | Anonymous (`Origin` validated) | Web: sets `rv_chat_session` HttpOnly cookie |
| `POST` | `/api/v1/chat/session/mobile` | Anonymous (`Origin` validated) | Mobile: returns `sessionToken` + `accessToken` + `refreshToken` |
| `POST` | `/api/v1/chat/token/refresh` | `Authorization: Bearer <refreshToken>` | Rotates mobile access token (single-use, rotated) |
| `GET` | `/api/v1/chat/messages?after_seq=` | Cookie or bearer | REST replay fallback for mobile |
| `WS` | `/api/v1/chat/socket.io` (namespace `/chat`) | Cookie (web) or `auth.token` (mobile) | Socket.IO 4, `websocket` transport, frame protocol per `messaging-protocol.md` |

Session contract:

1. `POST /chat/session` sets a `Set-Cookie` header; the browser sends
   the cookie automatically on the WebSocket upgrade. No JavaScript
   access to the token.
2. `POST /chat/session/mobile` returns a 30-minute JWT access token and
   a single-use opaque refresh token. Mobile clients refresh before
   expiry.
3. One `ChatSessionGuard` resolves `ChatSessionContext` from either the
   cookie or the bearer JWT.
4. `Origin` header is validated on session creation and WebSocket
   handshake; cross-origin requests are rejected (`403`).

### WebSocket Protocol (reference)

See `messaging-protocol.md` for the full spec. Summary:

- Frame types: `token`, `citation`, `done`, `error`, `staff_message`, `handoff`, `expired`, `notice`.
- Per-session monotonic `seq` allocated via `UPDATE ... RETURNING last_seq`.
- Replay on reconnect with `last_seen_seq`; server emits missed messages.
- Server-side classifiers run before any LLM call: emergency keywords
  (`EmergencyDetected`) → fixed clinic phone response; private-data intent
  (`PrivateDataDetected`) → handoff prompt + phone/contact/booking links.
- Rate limits: per-IP token bucket, per-session token bucket, daily
  request + token cap; `code: CAP_REACHED` blocks the session for the day.

### Safety Classifiers

| Priority | Trigger | LLM called? | Response |
|----------|---------|-------------|----------|
| 1 | Daily request / token cap hit | No | `error code:CAP_REACHED` |
| 2 | Per-IP or per-session rate limit | No | `error code:RATE_LIMITED` |
| 3 | Emergency keywords (poisoning, seizure, breathing, bloat, trauma, etc.) | No | Fixed safe response with clinic phone `+2348139640640` |
| 4 | Private-data intent (my records/labs/appointment/prescription/refill) | No | Handoff prompt + phone + contact + booking links |
| 5 | Weak retrieval (all scores < threshold) | Yes (retrieval only, no generation) | "I'm not sure, please contact the clinic." |
| 6 | Normal | Yes (full) | Streamed tokens + citations + done |

### Admin AI Document Endpoints

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/api/v1/admin/ai/documents` | Staff (`ai:admin`) | List documents, filter by status/category |
| `POST` | `/api/v1/admin/ai/documents` | Staff (`ai:admin`) | Multipart ingest (file + metadata JSON) |
| `GET` | `/api/v1/admin/ai/documents/:id` | Staff (`ai:admin`) | Single document with findings |
| `PUT` | `/api/v1/admin/ai/documents/:id` | Staff (`ai:admin`) | Update title/category/effective_date |
| `POST` | `/api/v1/admin/ai/documents/:id/approve` | Staff (`ai:admin`) | `pending_review` → `active` |
| `POST` | `/api/v1/admin/ai/documents/:id/reindex` | Staff (`ai:admin`) | Re-chunk + re-embed |
| `POST` | `/api/v1/admin/ai/documents/:id/archive` | Staff (`ai:admin`) | `active` → `archived` |
| `DELETE` | `/api/v1/admin/ai/documents/:id` | Staff (`ai:admin`) | Cascade delete |

Ingestion contract:

1. Documents arrive `pending_review`; PII scan runs at parse time.
2. A human must call `/approve` before chunks enter retrieval.
3. Re-ingesting a document with the same content bumps the version and
   replaces old chunks atomically (`content_hash` deduplication).
4. Archive excludes chunks from retrieval; delete cascades to
   chunks + findings + jobs.
5. Embedding happens off the request path: a DB-backed `ingestion_jobs`
   table + in-process `@nestjs/schedule` tick (matches Locked Decision #7).

### Telegram Webhook

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `POST` | `/api/v1/webhooks/telegram` | `X-Telegram-Bot-Api-Secret-Token` header | Inbound Telegram updates |

Processing contract:

1. Validate `X-Telegram-Bot-Api-Secret-Token` before parsing (`401 INVALID_SECRET`).
2. Deduplicate by `update_id` (at-least-once delivery).
3. Handoff conversations create a forum topic in the staff group; the
   `provider_threads` table maps the topic ID to the conversation.
4. Staff messages in a topic are bridged to the web chat via WebSocket
   (`staff_message` frame).
5. `/claim`, `/close`, `/note` commands update the handover state.
6. Forum topics are archived on handoff close.

## Payments Webhooks

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `POST` | `/api/v1/webhooks/payments` | Signature | Capture confirmations, failures, refunds |

Idempotent by provider event id; maps to `PaymentCaptured` / `PaymentFailed`. Rejections alert Operations.

Signature: the `X-Provider-Signature` header carries the hex HMAC-SHA256 of the raw request body under the shared provider secret; verification happens before parsing, and a mismatch answers `401 INVALID_SIGNATURE`.

## Notifications & Operations API

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/api/v1/admin/alerts` | Staff (`ops:read`) | Operational alerts; filter by status, type, severity, and date; cursor paginated |
| `GET` | `/api/v1/admin/alerts/:id` | Staff (`ops:read`) | Alert detail with safe source payload |
| `POST` | `/api/v1/admin/alerts/:id/acknowledge` | Staff (`ops:alerts`) | Audited; open → acknowledged; 409 when resolved |
| `POST` | `/api/v1/admin/alerts/:id/resolve` | Staff (`ops:alerts`) | Audited; open/acknowledged → resolved; idempotent |
| `GET` | `/api/v1/admin/dashboard` | Staff (`ops:read`) | Live cross-context counts, served from a short-TTL cache (`meta.cached`) |
| `GET` | `/api/v1/admin/notifications/deliveries` | Staff (`ops:read`) | Durable email deliveries; filter by status, template, correlation, and date; cursor paginated |
| `POST` | `/api/v1/admin/notifications/deliveries/:id/retry` | Staff (`ops:read`) | Audited retry; re-renders stored context; no-op for `sent` rows |
| `GET` | `/api/v1/admin/inbox/conversations` | Staff (`ops:read`) | Shared inbox (Telegram today; WhatsApp planned); filter by state, assignee, channel, search, and date |
| `GET` | `/api/v1/admin/inbox/conversations/:id` | Staff (`ops:read`) | Metadata, open handoff, assignee, client link |
| `GET` | `/api/v1/admin/inbox/conversations/:id/messages` | Staff (`ops:read`) | Message stream ordered by `conversation_seq` |
| `POST` | `/api/v1/admin/inbox/conversations/:id/messages` | Staff (`ops:inbox`) | Audited staff reply; broadcast to the widget and mirrored to the provider |
| `POST` | `/api/v1/admin/inbox/conversations/:id/claim` | Staff (`ops:inbox`) | Audited first-claim-wins; 409 `HANDOFF_ALREADY_CLAIMED` |
| `POST` | `/api/v1/admin/inbox/conversations/:id/release` | Staff (`ops:inbox`) | Audited; clears the claim and returns the conversation to `waiting` |
| `POST` | `/api/v1/admin/inbox/conversations/:id/close` | Staff (`ops:inbox`) | Audited; resolves the handoff and closes session + conversation |
| `POST` | `/api/v1/admin/inbox/conversations/:id/notes` | Staff (`ops:inbox`) | Audited internal note (`visibility=internal`, never bridged) |
| `GET` | `/api/v1/admin/audit-log` | Staff (`audit:read`) | Append-only platform audit trail, filterable by actor, action, entity, and time range (M8) |

Alert state is Operations-owned. Raises are deduped by `dedupe_key` while the
alert is `open` or `acknowledged`: a repeat increments `repeat_count`, advances
`last_seen_at`, and escalates severity only upward. Alert types cover form
arrivals, bot emergency/private-data/handoff signals, payment failures and
rejected webhooks, pharmacy SLA breaches, low stock, dead email deliveries,
dead outbox events, and failed subscription renewals. `ops:alerts` is granted to
`receptionist` and `practice_manager`; `ops:read` remains the read grant.

The dashboard aggregates live facade reads for alerts, intake, pharmacy, orders,
inventory, inbox, notifications, and newsletter, cached under
`ops:dashboard:v1` for `OPS_DASHBOARD_CACHE_SECONDS` (30 by default). No
snapshot table exists; the deferral trigger is p95 aggregation latency above
300 ms or any source table above 100k rows.

Inbox admin state is derived: `bot` (no open handoff), `waiting` (open handoff
`requested`), `claimed` (open handoff `claimed` or `human_active`), and
`closed` (closed/blocked, with the raw status exposed separately). `web_chat`
is presented as `web`; filters accept both. Staff replies and notes share one
`conversation_seq` allocator with inbound chat, so REST and Telegram observe the
same ordering. Telegram `/claim`, `/close`, and `/note` call the same
application handlers as the REST API.

Every successful or failed staff write is recorded in `operations.audit_log`
with the actor, role snapshot, action, entity, request id, salted IP hash, and a
redacted result snapshot. Request bodies and credentials are never stored. The
pharmacy `rx_audit_log` remains the clinical decision trail and is not replaced.

Email delivery status is truthful: a row starts `queued` and only becomes `sent`
after Nodemailer returns a message id. Transport failures retry with exponential
backoff and jitter up to `EMAIL_MAX_ATTEMPTS`, then become `dead` and raise
`AlertRaised`. Marketing suppressions become `suppressed`; transactional mail
(for example a requested newsletter confirmation) bypasses the suppression list.
Readiness reports the email check as `ok`, `degraded`, or `disabled`, but an SMTP
outage never makes the API unready.

`GET /api/v1/metrics` is a Prometheus scrape endpoint outside the JSON
contract. It is disabled by `METRICS_ENABLED=false`; when `METRICS_TOKEN` is set
the token is required, otherwise only loopback clients may scrape it.

---

# Rate Limits

| Surface | Limit | Behaviour |
|---------|-------|-----------|
| Public reads | 120 req/min per IP | Cached upstream; `429` with `Retry-After` beyond. `THROTTLE_STORE=memory` is dev/test only; multi-instance production uses `THROTTLE_STORE=redis` + `REDIS_URL` (fail-closed 503 on Redis errors). |
| Form and newsletter submits | 5 per 10 min per IP | Spam control |
| Auth endpoints | 10 per 10 min per IP | Brute-force control |
| Chat sessions (per IP) | 20 msg/min per IP | Inspects `X-Forwarded-For`; `429` with `Retry-After` |
| Chat sessions (per session) | 10 msg/min per session | In-memory token bucket; `error code:RATE_LIMITED` on WebSocket |
| Webhooks | Provider retry schedule | Deduplicated, never rate-limited into data loss; invalid signatures are alerted and abuse-controlled separately |
| Staff writes | Generous | Throttled only to protect shared inboxes |

# Idempotency

Every money-moving or record-creating POST (`checkout`, `checkout/quote` is read-only, `prescriptions/:id/approve`, intake submissions) accepts an `Idempotency-Key` header. Replayed keys within 24 hours return the original response; conflicting bodies under the same key return `409 IDEMPOTENCY_CONFLICT`.

# File Upload API

Uploads (medical history PDF/JPEG, CMS media) use signed direct-to-object-storage URLs:

1. `POST /api/v1/uploads/sign` returns a short-lived signed URL and object key
2. Client uploads directly to object storage (ADR-0016)
3. A `medical_history` sign records a pending upload row, linked to the submission at intake time and finalised (object existence verified) or rejected by staff

No file bytes pass through the API process. Accepted types: `application/pdf`, `image/jpeg`; default size cap 10 MB.

# Webhooks (Outbound, Future)

Outbound webhooks for future partners (practice management systems) are deferred. When introduced they will follow the same signature, retry, and idempotency contract as inbound webhooks.

# OpenAPI

Machine-readable specifications are generated from the NestJS controllers with Swagger and exported to `openapi/`. `openapi/openapi.json` is the canonical contract; the per-domain YAML files are generated documentation views. Generated files are committed and verified in CI against the live contract; a drift check, response-envelope check, security-consistency check, and Spectral lint fail the build.

# Graceful Degradation Contract

When an external dependency fails, endpoints degrade safely rather than exposing internals or leaving half-created state:

- Allowlisted public reads serve a stale cached copy with `X-Cache: stale` and `stale-if-error` when the DB is unavailable and the stale window has not expired; cache misses/non-cacheable reads return `503 DEPENDENCY_UNAVAILABLE` with a safe message.
- Checkout returns `503 DEPENDENCY_UNAVAILABLE` with a plain-language fallback and clinic phone when available; the committed order is compensated/cancelled, stock reservations released, and no pending payment remains.
- Intake and forms persist first, then notify through the retryable notification queue; there is no email-only intake path. If SMTP is down, deliveries retry/dead-letter and staff alerts remain visible on the dashboard.
- AI provider failures return a fixed safe reply (assistant unavailable, a team member will follow up) with the clinic phone; the final WebSocket `done` frame includes `offerHandoff: true` so the client can offer staff handoff. No tokens are charged and an hourly-deduped Operations alert is raised.
- Storage failures leave uploads pending/not ready and fail synchronous confirmations with a safe dependency error; no ready asset or export email is produced.

Production boot fails closed through `assertProductionConfig()` for unsafe integration settings, including missing AI provider credentials (`OPENAI_API_KEY` for chat and `LLM_EMBEDDING_MODEL_API_KEY` for hosted embeddings; local TEI needs no key) unless `AI_REQUIRED=false` is explicitly set for a logged degraded rollout. Request bodies over `REQUEST_BODY_LIMIT_BYTES` return `413 PAYLOAD_TOO_LARGE`. Helmet headers and strict CORS from `CORS_ORIGINS` are applied. See `runbooks/resilience-and-performance.md` and `security/threat-model.md`.

---

# M11 — Commerce Correctness (NGN, Paystack, refunds, fulfilment, subscriptions)

## Currency and payment provider

- New money is denominated in `CLINIC_CURRENCY` (default `NGN`); amounts are decimal strings with two places.
- Payment is hosted checkout via Paystack in production; the API never receives card data. `PAYMENT_PROVIDER=mock` is dev/test only and refused at production boot.
- Historical GBP orders/payments are returned with their stored currency; they are never rewritten.
- `POST /checkout` with Rx lines returns `awaiting_prescription` and **no `paymentUrl`**; the link is issued after approval (`awaiting_payment`).

## Order statuses

`pending_payment | awaiting_prescription | awaiting_payment | paid | fulfilling | fulfilled | cancelled | refunded`

`prescriptionStatus` on an order is `pending | queried | approved | rejected | null`.
`fulfilment.status` is `pending | packed | shipped | delivered | ready_for_pickup | picked_up | cancelled`.

## Endpoints

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api/v1/admin/orders` | `orders:read` | Filters: status, fulfilmentStatus, method, paymentStatus, userId, hasRx, hasRefunds, from, to; cursor-paginated |
| GET | `/api/v1/admin/orders/{id}` | `orders:read` | Items, payment, refunds, fulfilments, fulfilment events, prescription status |
| POST | `/api/v1/admin/orders/{id}/cancel` | `orders:write` | Body `{ reason, restock? }`; `409 ORDER_NOT_CANCELLABLE` for fulfilled orders; audited |
| POST | `/api/v1/admin/orders/{id}/refunds` | `orders:write` | Body `{ amount?, reason, restock? }`; **`Idempotency-Key` required**; `422 REFUND_EXCEEDS_CAPTURED` / `PAYMENT_NOT_CAPTURED`; `503 DEPENDENCY_UNAVAILABLE` keeps the ledger row `failed`; audited |
| GET | `/api/v1/admin/fulfilments` | `orders:read` | Queue filters: status, method, orderStatus; includes composite pick lists |
| POST | `/api/v1/admin/fulfilments/{id}/transitions` | `orders:write` | Body `{ to, carrier?, trackingNumber?, trackingUrl?, collectedBy?, pickupVerified?, note? }`; `409 INVALID_FULFILMENT_TRANSITION`; audited |
| POST | `/api/v1/prescriptions/{id}/responses` | authenticated owner | Body `{ body }`; only while `queried`; foreign/unknown → `404`; not queried → `409`; audited `client_responded` |

## Subscription changes

`POST /subscriptions` accepts `{ variantId, frequency, petId?, sourceOrderId?, consent? }`:

- `422 SUBSCRIPTION_NOT_ALLOWED_FOR_RX` for prescription products (never auto-refilled).
- `422 PAYMENT_METHOD_REQUIRED` when no stored authorization can be established (production requires a paid source order with a provider authorization; the mock accepts a deterministic test authorization).
- `PATCH /subscriptions/{id}` resume requires a stored authorization and schedules a future order.

## Webhook behaviour

`POST /api/v1/webhooks/payments`:

- Signature verification is adapter-specific (Paystack HMAC-SHA512 / mock HMAC-SHA256). Failure → `401 INVALID_SIGNATURE`.
- Malformed bodies are acknowledged and ignored; unknown references are acknowledged and raise an Operations alert (`unknown_reference`).
- A provider amount/currency mismatch is **never applied**; it is acknowledged and raised as `amount_mismatch` (critical).
- Duplicate provider event ids acknowledge without replaying side effects.

## Permissions matrix (M11)

| Permission | practice_manager | receptionist | veterinarian | vet_technician |
|---|---|---|---|---|
| `orders:read` | ✓ | ✓ | ✓ | ✓ |
| `orders:write` | ✓ | ✓ | — | ✓ |

`catalog:publish` and `staff:admin` remain deferred to M12/M13.

## Contract corrections

- `POST /cart/items` for an Rx line without its pet is `422 PET_REQUIRED_FOR_PRESCRIPTION` (not a generic 400).
- `OrderResponse` adds `paymentUrl`, `hasRxLines`, `reservationExpiresAt`, `refundedTotal`; `PaymentResponse` adds `checkoutUrl`, `refundedAmount`; `FulfilmentResponse` adds tracking/pickup timestamps; `QuoteResponse` adds advisory `checkoutBlockers`.

---

# M12 — Catalog Onboarding

Catalog administration is permission-gated and audited. `catalog:write` covers
draft creation and maintenance; `catalog:publish` covers publish/unpublish/
archive; `catalog:restore` covers restoring an archived product. Default holder
for all three is `practice_manager`; the checks are permissions, so roles can be
granted later without code changes.

## Admin product reads and workflow

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/api/v1/admin/products` | `catalog:write` | Drafts, filters, `blockerCount` |
| GET | `/api/v1/admin/products/sellability-report` | `catalog:write` | Read-only published debt report |
| GET | `/api/v1/admin/products/{id}` | `catalog:write` | Full detail + blockers |
| POST | `/api/v1/admin/products` | `catalog:write` | Create always starts as a draft (`published: false`, `catalogStatus: draft`); `published` is rejected (`400 VALIDATION_FAILED`); returns `ProductDetailDto` |
| PATCH | `/api/v1/admin/products/{id}` | `catalog:write` | Edit shell fields only; no `published` alias or status transition (`400 VALIDATION_FAILED`); returns `ProductDetailDto` |
| POST | `/api/v1/admin/products/{id}/submit-review` | `catalog:write` | `draft → in_review`; already `in_review` is a no-op; other states `409 INVALID_CATALOG_TRANSITION` |
| POST | `/api/v1/admin/products/{id}/publish` | `catalog:publish` | Already published returns `{ product, blockers: [] }`; archived and (when review is required) draft return `409 INVALID_CATALOG_TRANSITION`; checklist failure returns `422 PRODUCT_NOT_SELLABLE`; otherwise publishes |
| POST | `/api/v1/admin/products/{id}/unpublish` | `catalog:publish` | `published → draft`; any other state `409 INVALID_CATALOG_TRANSITION` |
| POST | `/api/v1/admin/products/{id}/archive` | `catalog:publish` | Any non-archived state `→ archived`; already archived is a no-op |
| POST | `/api/v1/admin/products/{id}/restore` | `catalog:restore` | `archived → draft`; any other state `409 INVALID_CATALOG_TRANSITION` |

`CATALOG_REVIEW_REQUIRED` (default `false`) controls whether `draft` must pass
through `in_review` before publish; when it does, publishing from `draft`
returns `409 INVALID_CATALOG_TRANSITION` (there is no separate
`CATALOG_REVIEW_REQUIRED` error code). The checklist runs only on
publish/re-publish transitions; routine edits to a published product are not
blocked by unrelated checklist gaps. Publish blockers are returned in
`error.details[]` with stable `code`/`field`/`issue` members.

## Variants, options, stock, media, structures

| Method | Path | Permission | Notes |
|---|---|---|---|
| POST | `/api/v1/admin/products/{id}/variants` | `catalog:write` | SKU unique; price/stock/options |
| PATCH | `/api/v1/admin/variants/{id}` | `catalog:write` | Partial; option values |
| POST | `/api/v1/admin/variants/{id}/deactivate` | `catalog:write` | Refuses last active variant of a published product |
| POST | `/api/v1/admin/variants/{id}/stock-adjustments` | `catalog:write` | `{ mode: delta\|absolute, quantity, reasonCode, note? }`; writes ledger |
| GET | `/api/v1/admin/variants/{id}/stock-movements` | `catalog:write` | Append-only ledger |
| PUT | `/api/v1/admin/products/{id}/options` | `catalog:write` | Replace option definitions/values |
| POST | `/api/v1/admin/media/presign` | `catalog:write` | Presigned PUT for a product image |
| POST | `/api/v1/admin/products/{id}/media` | `catalog:write` | Register uploaded image; alt required |
| PATCH/DELETE | `/api/v1/admin/products/{id}/media/{mediaId}` | `catalog:write` | Alt/order/primary; soft delete |
| GET | `/api/v1/media/{id}` | Public | Short-lived image URL |
| GET | `/api/v1/product-categories` | Public | Category tree with published counts |
| GET/POST | `/api/v1/admin/product-categories` | `catalog:write` | Tree / create |
| PATCH/DELETE | `/api/v1/admin/product-categories/{id}` | `catalog:write` | Cycle/delete/reassign guards |
| GET/POST | `/api/v1/admin/catalog-facets` | `catalog:write` | Facet definitions |
| PATCH/DELETE | `/api/v1/admin/catalog-facets/{id}` | `catalog:write` | Refused while linked |
| PUT | `/api/v1/admin/products/{id}/facets` | `catalog:write` | Replace product facets |
| POST | `/api/v1/admin/products/{id}/slots` | `catalog:write` | Composite slot |
| PATCH/DELETE | `/api/v1/admin/slots/{id}` | `catalog:write` | Slot maintenance |
| POST | `/api/v1/admin/slots/{id}/options` | `catalog:write` | Slot option |
| PATCH/DELETE | `/api/v1/admin/slot-options/{id}` | `catalog:write` | Option maintenance |
| PUT | `/api/v1/admin/products/{id}/members` | `catalog:write` | Grouped members + quantities |
| GET | `/api/v1/admin/products/{id}/download-files` | `catalog:write` | Active files |
| PATCH/DELETE | `/api/v1/admin/download-files/{id}` | `catalog:write` | Rename/reorder/soft delete |

## M12 error codes

| Code | Status | When |
|---|---|---|
| `PRODUCT_NOT_SELLABLE` | 422 | Publish checklist failed; `details[]` carries blockers |
| `INVALID_CATALOG_TRANSITION` | 409 | Illegal publish/unpublish/archive/restore transition |
| `SKU_ALREADY_EXISTS` | 409 | Duplicate variant SKU |
| `VARIANT_COMBINATION_EXISTS` | 422 | Duplicate option combination |
| `VARIANT_OPTIONS_IN_USE` | 422 | Option replace would orphan variants |
| `LAST_ACTIVE_VARIANT` | 409 | Deactivating the last active variant of a published product |
| `STOCK_ADJUSTMENT_INVALID` / `STOCK_BELOW_RESERVED` | 422 | Invalid stock result |
| `CATEGORY_CYCLE` | 422 | Parent would create a cycle |
| `CATEGORY_NOT_EMPTY` | 409 | Delete with dependents and no reassign target |
| `FACET_IN_USE` | 409 | Delete a linked facet |
| `MEDIA_ALT_TEXT_REQUIRED` / `MEDIA_TYPE_NOT_ALLOWED` / `MEDIA_NOT_UPLOADED` | 422 | Image validation |
| `ITEM_UNAVAILABLE` | 409 | Cart/checkout line product unpublished or variant inactive |

## M12 permissions matrix

| Permission | practice_manager | receptionist | veterinarian | vet_technician |
|---|---|---|---|---|
| `catalog:write` | ✓ | — | — | — |
| `catalog:publish` | ✓ | — | — | — |
| `catalog:restore` | ✓ | — | — | — |

---

# Acceptance Criteria

- Every resource in `domain-model.md` has documented endpoints or is explicitly internal
- Every endpoint specifies method, path, auth, and error codes
- Every money-moving endpoint specifies idempotency behaviour
- OpenAPI generation is enforced by CI against this document
- The emergency path works with no session and no third-party dependency

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `domain-model.md` | Resources these endpoints expose |
| `domain-events.md` | Facts raised when mutations succeed |
| `bounded-context.md` | Context boundaries behind each route group |
| `architectural-decision-record.md` | REST-first decision (ADR-0006) and tokenisation (ADR-0007) |
| `engineering-guidelines.md` | Implementation standards for these contracts |

# Guiding Principle

> **The API is a promise made to code you have not written yet. Be boring, be explicit, and never break a promise without a new version.**

---

# M13 — Back-office administration

All routes are under `/api/v1`, Bearer-authenticated, and permission-gated.
Public reads keep their existing paths and cache headers.

## Permissions

| Permission | practice_manager | receptionist | veterinarian | vet_technician |
|---|---|---|---|---|
| `content:write` | ✓ | — | ✓ | ✓ |
| `content:publish` | ✓ | — | — | — |
| `content:delete` | ✓ | — | — | — |
| `staff:admin` | ✓ | — | — | — |
| `audit:read` | ✓ | — | — | — |

`content:write` covers create/edit, owner media upload/confirm, and newsletter
list/export. `content:publish` covers publish/unpublish/archive/restore.
`content:delete` covers deletes. Neither is implied by `content:write`.
`staff:admin` gates every `/admin/staff-accounts*` route. Media endpoints use
the owner's permission. `rx:review` is held by `practice_manager` and
`veterinarian`; prescription decisions additionally require the veterinarian
role (`403 PRESCRIBER_REQUIRED`).

## Clinic content admin (`content:write` / `content:publish` / `content:delete`)
- `GET/POST/PATCH /admin/services`, `/admin/services/{id}`
- `POST /admin/services/{id}/publish|unpublish|archive`
- `DELETE /admin/services/{id}`
- `GET/POST/PATCH /admin/staff-profiles`, `/admin/staff-profiles/{id}`
- `POST /admin/staff-profiles/{id}/publish|unpublish|archive`
- `DELETE /admin/staff-profiles/{id}`
- `GET/PUT /admin/clinic/hours`
- `GET/POST/PATCH/DELETE /admin/clinic/hour-exceptions[/{id}]`
- `GET/PATCH /admin/clinic/contact`
- `GET/POST/PATCH/DELETE /admin/documents`, `POST /admin/documents/presign`,
  `POST /admin/documents/{id}/replace`, `GET /admin/documents/{id}/versions`
- `POST /admin/documents/{id}/publish|unpublish`

Create/update DTOs for services, staff profiles, and documents accept no
`published` field (`400 VALIDATION_FAILED`); new documents always start
unpublished. `POST /admin/services/{id}/archive` and
`POST /admin/staff-profiles/{id}/archive` are unpublish aliases with no archived
state or restore endpoint. Document publish/unpublish are idempotent, audited,
and return the full admin document; replacing a document file preserves its
publication state.

## Owner-local media
- Product (`catalog:write`): `POST /admin/products/{id}/media/request-upload`,
  `POST /admin/products/{id}/media/{mediaId}/confirm`,
  `PATCH/DELETE /admin/products/{id}/media/{mediaId}`.
  M12 `POST /admin/products/{id}/media` and `/media/{id}` remain deprecated but
  functional for one release.
- Service (`content:write`): `request-upload`, `confirm`, `PATCH`, `DELETE`
  under `/admin/services/{id}/image`.
- Staff photo (`content:write`): `request-upload`, `confirm`, `PATCH`,
  `DELETE` under `/admin/staff-profiles/{id}/photo`.
- CMS article (`content:write`): `GET /admin/articles/{id}/images`,
  `request-upload`, `{imageId}/confirm`, `PATCH`, `DELETE`.

## Staff accounts (`staff:admin`)
- `GET/POST /admin/staff-accounts`, `GET/PATCH /admin/staff-accounts/{id}`
- `PATCH /admin/staff-accounts/{id}/roles`
- `POST /admin/staff-accounts/{id}/resend-invitation|deactivate|reactivate`
- `POST /auth/staff/accept-invitation` (public; token + password)

## Errors
- `401 INVALID_INVITATION` — invalid, expired, used, or revoked invitation.
- `403 SELF_ROLE_CHANGE_FORBIDDEN`
- `409 LAST_PRACTICE_MANAGER`
- `422 MEDIA_ALT_TEXT_REQUIRED`, `MEDIA_NOT_READY`,
  `MEDIA_TYPE_NOT_ALLOWED`, `MEDIA_TOO_LARGE`, `HOUR_EXCEPTION_OVERLAP`.

## Hours semantics
Exceptions use inclusive date ranges; overlapping ranges for the same clinic
are rejected. `openNow` and `effectiveToday` are computed in the clinic—s IANA
timezone. The public response keeps `standard`/`holidays` and adds
`exceptions`, `effectiveToday`, and `upcomingExceptions`.

## Audit
`GET /admin/audit-log` remains `audit:read`. Every M13 write uses `@Audited`.

---

# M14 — Publishing completion and identity extras

## Permissions
No new permissions are added. M13 remains authoritative: `content:write` covers
content edits and newsletter admin list/export; `content:delete` covers article,
category, and tag deletion/reassignment; `staff:admin` remains for staff
accounts. Self-service auth, export, and deletion endpoints are user actions
(not staff writes) and never audit passwords, raw tokens, token hashes, reset/
verification URLs with tokens, or exported data.

## Publishing completion
- `GET /articles/redirects` (`public, max-age=60`) returns deterministic
  published `oldSlug → canonicalSlug` mappings, registered before
  `/articles/:slug`.
- `GET /articles/:slug` returns `200` envelope for the current published slug;
  a historical published slug returns raw `301 { canonicalSlug }` with
  `Location: /api/v1/articles/{canonicalSlug}` (documented separately in
  OpenAPI); otherwise `404`.
- Slug history, collision rules (including same-owner reclaim), and
  `DELETE /admin/articles/{id}` (`204` only when `publishedAt === null`;
  otherwise `409 ARTICLE_PUBLISHED`) are specified in Publishing API above.
- `DELETE /admin/categories/{id}` and `DELETE /admin/tags/{id}` accept
  `?reassignTo=`; used without a target returns `409 CATEGORY_IN_USE` /
  `TAG_IN_USE` with usage counts in `error.details`; invalid/self target is
  `400 VALIDATION_FAILED`; deletes/reassignments are audited.
- `GET /admin/newsletter/subscribers` and
  `GET /admin/newsletter/subscribers/export` are `content:write`, `no-store`;
  the CSV export is audited without subscriber emails in the audit diff.

## Identity endpoints
| Method | Path | Auth | Behaviour |
|---|---|---|---|
| `POST` | `/api/v1/auth/password/forgot` | Public, throttled | Validate email format (`400`), always neutral `202 { status: 'accepted' }`; eligible active password user gets token + `PasswordResetRequested` |
| `POST` | `/api/v1/auth/password/reset` | Public, throttled | `204`; `{ token, newPassword }`; single-use signed/hashed expiring token; bumps `token_version`; revokes all sessions; invalidates token-version store; emits `PasswordChanged`; bad/reused/expired/wrong-purpose token `400 INVALID_TOKEN` |
| `POST` | `/api/v1/auth/email/verify` | Public, throttled | `200 { status: 'verified' }`; `{ token }`; consumes token, marks verified, emits `ClientEmailVerified` |
| `POST` | `/api/v1/auth/email/resend` | Bearer, throttled | `202 { status: 'accepted' }` neutral; replaces token for unverified client and emits `EmailVerificationRequested`; no-op when verified/staff |
| `GET` | `/api/v1/auth/me/data-export` | Bearer, throttled | `202 { status: 'queued' }`; creates/returns active request and enqueues export job |
| `POST` | `/api/v1/auth/me/deletion-request` | Bearer, throttled | `202 { status: 'requested' }`; idempotent, immediate disable/revocation, retention-aware event process |

Auth responses (`register`, `login`, `me`) add `emailVerified: boolean`.
Registration issues a verification token/email transactionally and remains
usable before verification; gated commerce actions return
`422 EMAIL_VERIFICATION_REQUIRED` per `REQUIRE_VERIFIED_EMAIL_FOR` (default
`rx,subscription`; empty disables). Gating reads go through
`IdentityFacadePort`. All auth routes share the 10-per-10-min auth throttle and
`no-store`; logs and audits never contain secrets/tokens/exported data.

## Identity environment/config keys
`AUTH_TOKEN_SECRET` (dev default rejected in production),
`PASSWORD_RESET_TTL_MINUTES=30`, `EMAIL_VERIFICATION_TTL_HOURS=24`,
`REQUIRE_VERIFIED_EMAIL_FOR=rx,subscription`, `DATA_EXPORT_URL_TTL_HOURS=24`
(capped at 168h), `CHAT_RETENTION_DAYS=30`. `IDEMPOTENCY_RETENTION_HOURS` is
reused for idempotency cleanup.

## Retention and deletion
See `runbooks/data-retention-and-deletion.md` for the per-context deletion and
anonymisation matrix, backend housekeeping jobs, export contents, and open legal
questions. Account deletion is documented/idempotent and immediately disables
the account; clinical/financial records are retained or anonymised per that
policy rather than hard-deleted where retention law applies.


---

# M15 ? Resilience, Performance, and Verification

- Public read stale-if-error allowlist and headers as described in the Cache policy and Graceful Degradation Contract.
- New error mapping: unhandled DB/provider connectivity failures -> `503 DEPENDENCY_UNAVAILABLE`; oversized request bodies -> `413 PAYLOAD_TOO_LARGE`; Redis throttler storage outage -> `503 DEPENDENCY_UNAVAILABLE`.
- AI provider failure returns the fixed safe reply and `done.offerHandoff: true`; metric `ai_provider_failures_total`; event `AiProviderUnavailable` raises an hourly-deduped `ai_provider_unavailable` operations alert.
- New configuration: `STALE_IF_ERROR_SECONDS=86400`, `THROTTLE_STORE=memory|redis`, `REDIS_URL`, `AI_REQUIRED=true`, `REQUEST_BODY_LIMIT_BYTES=1048576`.
- Verification tooling: `pnpm perf:seed`, `pnpm perf:smoke`, `pnpm perf:full` (k6 under `perf/`), `pnpm ai:eval`, `pnpm audit:check` (allowlist in `security/audit-allowlist.json`), Helmet/CORS/body-limit tests, provider-failure unit/e2e coverage, and CI secret scanning.
- Upload/media confirmation calls `MalwareScannerPort` before an asset becomes ready; default is an explicit no-op hook (not AV protection).
- Documentation reconciliation: health paths are `/api/v1/health/live` and `/api/v1/health/ready`; WhatsApp remains deferred (web chat + Telegram is current); shared inbox and alert dashboard are delivered by the Operations API; see `runbooks/resilience-and-performance.md`, `security/threat-model.md`, and `implementations/api/api-implementation-summary.md` v2.0.0.
