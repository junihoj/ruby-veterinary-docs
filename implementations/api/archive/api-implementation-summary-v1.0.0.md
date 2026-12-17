# API Implementation Summary

> **ruby-veterinary Documentation**
>
> **Document:** API Implementation Summary
>
> **Version:** 1.0.0
>
> **Status:** Implementation Summary
>
> **Owner:** API / Platform
>
> **Classification:** Implementation Coverage
>
> **Last updated:** 2026-11-24

---

# 1. Document Control

| Item | Value |
|---|---|
| API repository | `ruby-veterinary-api` |
| API revision reviewed | `a2d7fe2` - `feat(api): milestone 7 - content path` |
| Docs revision reviewed | `77e13df` - `feat(docs): m7 contract - publishing content path` |
| Parent repository revision | `dcf4ca1` - `chore: bump api + docs for M7 content path` |
| Runtime shape | NestJS 11 modular monolith, PostgreSQL/Prisma, S3-compatible storage |
| API prefix | `/api/v1` |
| Live operation count | **93** operations across **75** paths and **16** tags |
| Documentation contract count | **98** unique operations across `openapi/*.yaml` |
| Implemented context count | **9** functional contexts plus health |
| Stub contexts | **2**: Notifications, Operations |
| Scope of this document | API implementation only; web front end and deployment are out of scope |

This document describes the API as it exists at the M7 close-out commit. It is
not a specification. Where this document and `api-specification.md`,
`openapi/*.yaml`, or the code disagree, the contract wins and this summary is
corrected.

---

# 2. Executive Summary

`ruby-veterinary-api` is **implemented through Milestone 7** of the roadmap in
`implementations/api-plan.md`. The API has live public reads, client identity,
the commerce path, care coordination, pharmacy authorisation, hybrid web chat
with AI and Telegram handoff, and the M7 publishing/content path.

The implementation is **feature-complete against the milestone plan through
M7**, but it is **not feature-complete against the full PRD**. The largest
remaining gaps are:

1. **Notifications and Operations remain M1 stubs.** There is no SMTP delivery,
   no admin alert read API, no admin shared-inbox API, and no dashboard snapshot
   API. This is a planned post-MVP deferral, not an accidental omission.
2. **External commercial integrations are still adapters or placeholders.**
   Payments use a deterministic mock gateway. WhatsApp has no live adapter or
   webhook implementation.
3. **The PRD's no-code back office is only partially supported.** The API has
   content authoring and a product shell, but no variant creation, product
   media, composite/grouped setup, category admin, clinic-content admin, or
   staff-account administration.
4. **Physical fulfilment has no staff progression API.** Orders and fulfilments
   are persisted, but staff cannot move a fulfilment from `pending` to ready,
   shipped, or delivered through the API.
5. **The machine-readable contract is behind the human-readable contract.**
   The live OpenAPI export is operation/status-complete for the implemented
   routes, but it is not schema-complete and does not carry accurate security
   metadata. The documented OpenAPI files also contain operations that do not
   exist live.

M7 itself is complete and committed. It added publishing, taxonomy, SEO,
publish events, related-article fallback, staff draft reads, and newsletter
subscription. It required **no Prisma migration**. The web blog/CMS UI is a
separate front-end plan and was not part of M7.

---

# 3. Scope and Sources

This summary is based on:

| Source | Use |
|---|---|
| `functional-requirements.md` | Feature intent and PRD checklist |
| `non-functional-requirements.md` | Security, performance, accessibility, reliability, scalability expectations |
| `prd.md` | Product scope, modules, phases, and external dependencies |
| `api-specification.md` | Human-readable API contract and documented deferrals |
| `openapi/*.yaml` | Committed machine-readable API contract |
| `implementations/api-plan.md` | Milestone sequence, exit criteria, and deferrals |
| `implementations/m7.md` | M7 decisions, scope, tests, and gates |
| `implementations/product-coverage.md` | Product-creation coverage and catalog gaps |
| `ruby-veterinary-api` source | Actual controllers, handlers, guards, adapters, and tests |
| `ruby-veterinary-api/dist/openapi.json` | Live Swagger export at `a2d7fe2` |

The review was read-only. No API code, contract, or migration was changed to
produce this document.

### What "implemented" means here

"Implemented" means the route, handler, validation, persistence, and tests
exist in the API at the reviewed commit. It does **not** mean:

- a third-party production service is connected;
- the web UI exists;
- the deployment topology is production-ready;
- every NFR has been load-tested or audited;
- every operation in the documentation contract is live.

---

# 4. Runtime Architecture

## 4.1 Shape

The API is a NestJS modular monolith. Each bounded context owns its schema,
application handlers, repositories, and presentation layer. Cross-context
access goes through facade ports; direct imports of another context's
internals are forbidden by the lint boundaries.

Key infrastructure:

| Concern | Implementation |
|---|---|
| HTTP | NestJS 11 controllers, global validation pipe, global exception filter |
| Persistence | Prisma 7 with PostgreSQL; domain schemas plus a separate AI KB database |
| Auth | JWT access tokens, rotating opaque refresh tokens, Argon2id password hashing |
| Authorisation | Default-deny global auth guard plus additive role/permission claims |
| Response envelope | Global `EnvelopeInterceptor` adds `{ data, meta: { requestId, timestamp } }` |
| Idempotency | DB-backed `operations.idempotency_keys` plus route-scoped interceptor |
| Rate limiting | Global throttler, 120 requests/min per IP by default; auth routes tighter |
| Object storage | S3-compatible SeaweedFS adapter behind `ObjectStoragePort`; signed URLs |
| Realtime chat | Socket.IO gateway, namespace `/chat`, cookie or bearer session auth |
| AI | OpenAI adapters behind `LlmPort` / `EmbeddingPort`, with deterministic offline fallbacks |
| Staff handoff | Telegram provider adapter behind `MessagingProviderPort` |
| Events | In-process `@nestjs/cqrs` event bus behind `IntegrationEventPublisher` |
| Health | `/health/live` and `/health/ready` |

## 4.2 Context status

| Context | Status | Notes |
|---|---|---|
| Identity | Implemented | Client registration/login/refresh/logout/me; roles and permissions |
| Clinic Content | Implemented | Public hours, contact, services, staff, documents |
| Publishing | Implemented in M7 | Articles, taxonomy, SEO, related feed, newsletter subscribe |
| Care Coordination | Implemented | Appointment requests, intake, uploads, form alerts |
| Client & Patient Records | Implemented | Owner pet read, staff client/pet CRUD, history, primary vet |
| Commerce | Implemented | Catalog reads, product shell, cart, quote, checkout, orders, subscriptions, downloads |
| Pharmacy Authorisation | Implemented | Review queue, decisions, audit, Rx hold release |
| AI Assistant | Implemented | Document ingestion, PII scan, approval, RAG retrieval, admin endpoints |
| Care Messaging | Implemented | Web/mobile chat, safety classifiers, Socket.IO, Telegram handoff |
| Health | Implemented | Liveness and readiness |
| Notifications | **Stub only** | Facade shape only; no delivery, no adapters, no controllers |
| Operations | **Stub only** | Facade shape only; no alerts, inbox, or dashboard API |

The modules are all imported by `src/app.module.ts`, including the two stubs, so
the composition root reflects the full architecture even where behaviour is
deferred.

## 4.3 Cross-cutting behaviour

- Every successful HTTP response is wrapped by the envelope interceptor. The
  runtime envelope is real; the live OpenAPI export does not describe it. See
  Contract Drift below.
- Authentication is default-deny. Routes marked `@Public()` bypass the global
  auth guard. Staff routes use `@Requires({ permissions: [...] })`.
- `Cache-Control` headers are set per route: public reads use
  `public, max-age=60`; auth and staff routes use `no-store`.
- Idempotency is applied to checkout, appointment requests, intake submissions,
  and pharmacy decisions.
- The event publisher is in-process only. There is no outbox, broker, or
  durable retry path.

---

# 5. Implementation Status by Milestone

| Milestone | Scope | Status | Notes |
|---|---|---|---|
| M0 | Contract amendment | Complete | Documentation-only phase |
| M1 | Foundation | Complete | App wiring, Prisma schemas, shared kernel, health, stubs |
| M2 | Public reads | Complete | Identity plus Clinic Content public reads |
| M3a | Money path core | Complete | Catalog reads, product shell, cart, checkout, payments mock, orders |
| M3b | Composite and digital | Complete | Composite cart lines, downloadable grants, digital fulfilment, subscriptions |
| M4 | Care path | Complete | Appointment requests, intake, uploads, client/pet records, console email |
| M5 | Pharmacy | Complete | Prescription queue, decisions, audit, events, Rx hold release |
| M6a | Hybrid messaging and AI | Complete | Web/mobile chat, safety classifiers, RAG, AI admin ingestion |
| M6b | Telegram handoff | Complete | Forum topics, webhook secret, dedupe, staff bridge |
| M7 | Content path | Complete | Publishing, taxonomy, SEO, events, newsletter subscribe |
| Post-MVP | Notifications and Operations | **Pending** | Email adapters, alerts, admin inbox, dashboard reads |
| Post-MVP | Real external adapters | **Pending** | Payment provider, WhatsApp, SMTP |
| Separate plan | Web front end / CMS UI | **Out of scope** | Next.js storefront and admin UI |

## 5.1 M1 - Foundation

- NestJS application, config, Prisma, ten schemas, shared kernel, request ID
  middleware, envelope interceptor, exception filter, health endpoints.
- All bounded-context modules exist; Notifications and Operations remain facades
  only.
- Prisma includes the tables needed by later milestones; `dashboard_snapshots`
  is intentionally deferred per `data-model/operations.md`.

## 5.2 M2 - Identity and Clinic Content

- Client registration, login, refresh-token rotation, logout, and current-user
  identity.
- Argon2id password hashing, JWT access tokens, roles and permissions claims.
- Public clinic hours, contact details, services, staff profiles, and documents.
- All public reads are sessionless and cacheable.

## 5.3 M3a - Money Path Core

- Catalog reads for all supported product shapes.
- Admin product shell: create and partial update; variant stock/price update
  by variant id.
- Persistent cart, cart item add/update/remove, quote, and checkout.
- Per-variant stock reservation, idempotent checkout, order and payment rows.
- Deterministic mock payment gateway behind `PaymentGatewayPort`; signed payment
  webhook with idempotent event handling.
- Ship and pickup fulfilment rows.

**Limits:** product creation is shell-only. It does not create variants, SKUs,
prices, stock, images, composite slots, grouped members, or facets. A newly
created product cannot be sold until those records are created out-of-band.
See `implementations/product-coverage.md`.

## 5.4 M3b - Composite and Digital

- Composite cart lines with slot selection, min/max validation, fixed/sum
  pricing, price overrides, component stock reservation, and pick-list data.
- Downloadable products with file records and presigned upload.
- Product download grants issued on payment capture, with remaining-count and
  expiry enforcement.
- Digital fulfilment completes when every line is virtual or downloadable.
- Subscription create, pause/resume, and cancel for physical simple/variable
  products; an in-process scheduler tick processes due subscriptions.

## 5.5 M4 - Care Path

- Appointment request submission and staff triage.
- New-client intake submission with history file references and signed uploads.
- Staff intake list, edit, accept, and upload review.
- Client and pet records: staff CRUD, owner pet list, medical history records,
  primary-veterinarian links.
- Form alerts: every arrived form writes a dashboard alert row and an email alert
  row in `intake.form_submission_alerts`.
- `EmailPort` uses a console adapter. The console adapter reports success, so
  email rows are marked delivered even though no mail leaves the process.

## 5.6 M5 - Pharmacy

- Prescription queue and detail reads.
- Approve, reject, and query decisions, veterinarian-only.
- Append-only audit enforced at database level.
- Patient association and the checkout Rx hold.
- `PrescriptionApproved` releases the held order to `paid`; `PrescriptionRejected`
  cancels and releases.
- M5 lifted the M3a interim rule that blocked Rx items at add-to-cart.

## 5.7 M6a - Hybrid Messaging and AI

- Anonymous web chat session with HttpOnly cookie.
- Mobile chat session with access token plus rotating refresh token.
- Socket.IO transport, monotonic per-session `seq`, reconnect replay.
- Deterministic emergency and private-data classifiers run before any LLM call.
- RAG answer orchestration with citations and fallbacks.
- AI document ingestion: PII scan, human approval gate, chunking, embeddings,
  archive, delete, and idempotent re-indexing.
- OpenAI adapters used when `OPENAI_API_KEY` is configured; deterministic offline
  fallbacks used otherwise. Production quality still depends on the real key.
- Per-IP and per-session rate limits, daily request/token caps.

## 5.8 M6b - Telegram Handoff

- Telegram forum topic per conversation behind `MessagingProviderPort`.
- Webhook with secret header validation and `update_id` deduplication.
- Staff `/claim`, `/close`, and `/note` commands update handover state.
- Staff messages bridge back to web chat over WebSocket.
- 24-hour handoff replay window; expiry emits an `expired` frame with clinic
  contact.
- This is the implemented staff handoff channel. It is **not** the WhatsApp
  shared inbox described in the PRD and `admin-operations.yaml`.

## 5.9 M7 - Content Path

M7 delivers:

- Public article list and detail, filtered by category and tag.
- Staff article create, edit, publish, archive via `PATCH`, and draft list/detail.
- Categories and tags, publicly readable and staff-maintainable.
- Per-article SEO metadata.
- Explicit related articles via `relatedArticleIds`, with a public fallback to
  the latest three published articles in the same category.
- Optional author byline validated against published staff profiles; defaults to
  the acting user's published profile.
- Idempotent publish: `publishedAt` is set once and never moves; repeated publish
  raises no second `ArticlePublished`.
- Withdrawing a published article raises `ArticleUnpublished`.
- Cover images reuse the existing `cms_media` presign; `coverUrl` degrades to
  `null` when signing fails.
- Newsletter subscribe is pending-only, idempotent, and rate-limited. Confirmation
  and unsubscribe email are deferred until Notifications/SMTP ships.
- Editable slugs after publish; automatic redirects are not implemented.
- No Prisma migration was required.

M7 grants `content:write` to `practice_manager`, `veterinarian`, and
`vet_technician`.

Out of scope for M7:

- Web blog pages and CMS screens.
- Newsletter confirmation, unsubscribe, suppression, or delivery.
- `media_assets` registration, image dimensions, and alt-text enforcement.
- Automatic slug redirects.
- Article deletion and category/tag deletion.
- Commenting, social sharing, or syndication.
- Generic operations audit logging.

---

# 6. Implemented Capability Inventory

| Area | Implemented now | Notable limits |
|---|---|---|
| Client identity | Register, login, refresh rotation, logout, current user | No staff account creation or role-grant endpoint |
| Public clinic content | Hours, contact, services, staff, documents | No admin CRUD for any clinic content |
| Publishing | Articles, taxonomy, SEO, related feed, newsletter subscribe | No web/CMS UI, no media library, no redirects, no confirmation email |
| Care intake | Appointment requests, intake, signed uploads, staff triage, accept | Email is console-only; alert rows have no read API |
| Client/patient records | Owner pets, staff client/pet CRUD, history, primary vet | No owner self-service profile editing beyond the documented reads |
| Catalog | Product list/detail for all product shapes, admin product shell, download files | No variant creation, images, composite/grouped setup, facets, categories, or publishing review workflow |
| Cart and checkout | Cart, quote, checkout, stock reservation, idempotency, Rx hold | Physical fulfilment has no staff progression API |
| Payments | Mock capture, signed webhook, refunds/failures per contract | No real payment provider or credentials |
| Orders | Order history/detail, fulfilment state, download grants | No admin order or fulfilment transition endpoints |
| Subscriptions | Create, pause/resume, cancel, in-process due tick | Real billing provider and durable scheduler are not in place |
| Pharmacy | Queue, detail, approve/reject/query, audit, order release | Notifications for decisions are not delivered |
| AI assistant | Ingestion, PII scan, approval, RAG, citations, admin document API | Production uses OpenAI; offline fallback is not production quality |
| Care messaging | Web/mobile chat, Socket.IO, replay, classifiers, caps | WhatsApp adapter and live webhook are not implemented |
| Staff handoff | Telegram forum topics, bridging, commands, 24h replay | No API shared-inbox surface; Telegram is the handoff UI |
| Health | Live and ready probes | Not documented in OpenAPI; path drift in plan/runbook |

---

# 7. Live API Surface

The live export contains **93 operations** on **75 paths**. The counts by tag are:

| Tag | Operations | Representative endpoints |
|---|---:|---|
| Publishing | 14 | `/articles`, `/admin/articles`, `/categories`, `/tags`, `/newsletter/subscribe` |
| Client & Patient Records | 13 | `/pets`, `/admin/clients`, `/admin/pets/{id}`, medical history, primary vet |
| Intake | 12 | `/appointment-requests`, `/clients/intake`, `/uploads/sign`, `/admin/uploads` |
| Admin AI Documents | 8 | `/admin/ai/documents...` |
| clinic | 7 | `/clinic/hours`, `/clinic/contact`, `/services`, `/staff`, `/documents` |
| Cart | 6 | `/cart`, `/cart/items` |
| auth | 5 | `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/me` |
| Catalog | 5 | `/products`, `/products/{slug}`, `/admin/products...` |
| Pharmacy | 5 | `/prescriptions/queue`, `/prescriptions/{id}`, approve/reject/query |
| Orders | 4 | `/orders`, `/orders/{id}`, downloads, signed download URL |
| Subscriptions | 4 | `/subscriptions`, create/update/cancel |
| Chat Sessions | 4 | `/chat/session`, `/chat/session/mobile`, `/chat/token/refresh`, `/chat/messages` |
| health | 2 | `/health/live`, `/health/ready` |
| Checkout | 2 | `/checkout/quote`, `/checkout` |
| Webhooks | 1 | `/webhooks/payments` |
| Telegram Webhook | 1 | `/webhooks/telegram` |

The live export paths omit the `/api/v1` prefix because the prefix is applied at
the application level. External callers use `/api/v1/...`.

### Public versus authenticated surface

- Public: clinic reads, catalog reads, published article/category/tag reads,
  newsletter subscribe, appointment request, intake submission, chat session
  creation, chat token refresh.
- Client bearer: cart, checkout, orders, downloads, subscriptions, owner pets,
  intake status.
- Staff bearer plus permission: admin clients/pets, intake triage, uploads,
  pharmacy, catalog writes, publishing writes, AI documents.
- Custom auth: chat messages use a chat-session guard; payment webhook uses an
  HMAC signature; Telegram uses a secret-token header.

---

# 8. Pending Work and Why

The following items are absent or incomplete at the reviewed commit. "Why" is
the recorded reason or the structural dependency, not a guess.

| ID | Pending item | Impact | Why / dependency |
|---|---|---|---|
| P1 | Notifications context | No real email, SMS, template, retry, delivery log, or newsletter mail | Deferred post-MVP; Notifications is an M1 stub; SMTP provider not chosen |
| P2 | Operations context: alerts read API | Staff cannot list form alerts through the API; rows exist only in `intake.form_submission_alerts` | Deferred post-MVP; Operations is an M1 stub |
| P3 | Operations context: admin inbox API | No `/admin/inbox/*` claim/list/message endpoints; staff handoff is Telegram-only | Deferred post-MVP; Telegram handoff shipped instead of WhatsApp inbox |
| P4 | Operations context: dashboard snapshots | No snapshot read model | `dashboard_snapshots` is explicitly deferred in `data-model/operations.md`; no route or read model exists |
| P5 | Real payment provider | Checkout uses `MockPaymentGateway`; no real capture, refund, or provider credentials | Provider and credentials not selected; PCI-DSS scope depends on tokenised provider |
| P6 | WhatsApp adapter and webhook | No live WhatsApp bot, verification handshake, or inbound message handling | M6 deliberately replaced WhatsApp triage with web chat + Telegram because WhatsApp API approval was a delivery risk |
| P7 | Catalog onboarding | No variant creation, SKU/price/stock creation, product images, composite slots/options, grouped members, facets, category admin, or publishing review workflow | Product creation is shell-only; `product-coverage.md` documents the gap |
| P8 | Physical order fulfilment | No staff API to advance `pending` fulfilments to ready/shipped/delivered, set tracking, or complete pickup | No operations/fulfilment milestone; digital fulfilments auto-complete, physical ones remain pending |
| P9 | Clinic content administration | No staff CRUD for services, staff profiles, hours, contact details, or documents | Public reads only; content is seeded or database-managed |
| P10 | Staff account administration | No create-staff, assign-role, or revoke-role endpoint | Identity scope is client auth plus seeded roles; no admin identity surface |
| P11 | CMS media library and alt text | No media asset registration, dimensions, alt-text enforcement, or library UI | M7 deferred `media_assets`; only `cms_media` presign for cover images |
| P12 | Newsletter confirmation and unsubscribe | Newsletter rows remain `pending`; no opt-in confirmation or unsubscribe flow | Waits on Notifications/SMTP |
| P13 | Slug redirects | Editable slugs can break old URLs; no redirect map or automatic redirect | API explicitly leaves redirects to the web front end / operations |
| P14 | Real subscription billing | In-process scheduler and mock gateway only; no durable job runner or real charge | Depends on P5 and production scheduler design |
| P15 | Notification of pharmacy decisions and orders | No approval/rejection/order email or alert delivery | Depends on P1 |
| P16 | Production AI provider | Offline fallback is deterministic and limited; real quality needs OpenAI key and evaluation | `OPENAI_API_KEY` and AI KB database must be configured |
| P17 | Contract gate hardening | Current gate does not compare schemas, security, request bodies, or the full docs set | See Contract Drift; gate is a hand-maintained allowlist |
| P18 | Load, security, and degradation verification | No evidence of 99.9% uptime, sub-3s page budget, WCAG, or provider-failure drills at the API level | Most NFRs belong to deployment/front end; API-specific load and failover tests are still needed |
| P19 | Web front end and CMS UI | No storefront, blog UI, admin screens, cookie consent, privacy page, or visual editor | Separate `ruby-veterinary-web-frontend` plan |

### Why Notifications and Operations are not "forgotten"

`implementations/api-plan.md` explicitly defers the old M6 remainder:

> Notifications + Operations (the old M6 remainder: email adapters, dashboard
> reads, admin inbox, alerts) are deferred to a post-MVP milestone. Their schema
> stubs and seed data remain untouched.

The schemas exist. The facades exist. The behaviour does not.

### Email delivery is especially misleading today

`ConsoleEmailAdapter` prints the message and returns success. `FormAlertService`
then marks the email alert row as delivered. In a production deployment with the
console adapter still bound, the database would say "delivered" while no email
left the process. This should be treated as a **P1 launch blocker**, not a
cosmetic gap.

---

# 9. Contract Drift - Full Detail

This section records where the committed contract, the live export, the code,
and the product documents disagree. It is intentionally detailed because these
gaps are easy to miss in a green test run.

## 9.1 How the comparison was made

I compared:

- every YAML file in `ruby-veterinary-docs/openapi/` at `77e13df`;
- the live export at `ruby-veterinary-api/dist/openapi.json` from `a2d7fe2`;
- the controllers, guards, handlers, adapters, and event classes in the API;
- the claims in `api-specification.md`, `prd.md`,
  `non-functional-requirements.md`, `domain-events.md`, and
  `openapi/README.md`.

Counts:

| Measure | Docs contract | Live export |
|---|---:|---:|
| Unique operations | 98 | 93 |
| Paths | not counted per file | 75 |
| Overlapping operations | 91 | 91 |
| Docs-only operations | 7 | 0 |
| Live-only operations | 0 | 2 |
| OperationIds and status sets that match on overlap | 91 / 91 | 91 / 91 |

The 91 overlapping operations have matching operationIds and matching status
code sets. That is the only part of the contract the current gate really checks.

## 9.2 Operations that exist in the docs but not in the API

There are **7 documented operations with no live route**: 5 Operations
operations across 4 paths, plus 2 WhatsApp future stubs.

| Method | Path | Documented operationId | State | Why / impact |
|---|---|---|---|---|
| `GET` | `/admin/alerts` | `listAdminAlerts` | Missing | Operations is a stub; form alerts are written but never exposed |
| `GET` | `/admin/inbox/conversations` | `listInboxConversations` | Missing | Operations is a stub; staff handoff is Telegram topics |
| `GET` | `/admin/inbox/conversations/{id}/messages` | `listInboxMessages` | Missing | Telegram is the handoff UI; no API inbox read |
| `POST` | `/admin/inbox/conversations/{id}/messages` | `sendInboxMessage` | Missing | Staff reply through Telegram, not this API |
| `POST` | `/admin/inbox/conversations/{id}/claim` | `claimInboxConversation` | Missing | Telegram `/claim` exists; API claim does not |
| `GET` | `/webhooks/whatsapp/verify` | `verifyWhatsAppWebhook` | Missing, marked future | `webhooks.yaml` says these are preserved stubs |
| `POST` | `/webhooks/whatsapp` | `receiveWhatsAppWebhook` | Missing, marked future | No WhatsApp adapter or webhook controller |

The WhatsApp pair is an intentional future contract stub. The Operations pair is
**not** labelled future in the same way; `admin-operations.yaml` reads as a
current Operations API and `api-specification.md` lists the routes without a
"deferred" annotation. That is the more dangerous half of this drift.

Consequences:

- A client generated from the docs will call routes that return `404`.
- The Operations permissions `ops:read` and `ops:inbox` exist in the role map,
  but no route consumes them.
- `receptionist` has `ops:read` but not `ops:inbox`; `practice_manager` has both.
  If the shared inbox is implemented later, the expected multi-receptionist use
  case needs a role review, not just a controller.
- Bot escalations do not create an alert row today. They create a Telegram
  handoff. `/admin/alerts` would therefore not show "bot escalations" even if it
  were wired to the existing form-alert table.
- Form submissions write **two** rows per form: one dashboard row and one email
  row, in `intake.form_submission_alerts`. There is no read model over them.

## 9.3 Operations that exist in the API but not in the OpenAPI contract

There are **2 live operations missing from every committed OpenAPI file**:

| Method | Path | Live operationId | Impact |
|---|---|---|---|
| `GET` | `/health/live` | `HealthController_live` | Probes are undocumented; generated clients cannot discover them |
| `GET` | `/health/ready` | `HealthController_ready` | Readiness contract, including DB status, is undocumented |

`api-specification.md` and `api-plan.md` refer to a health endpoint, but the live
paths are `/health/live` and `/health/ready`. There is no `/health` route in the
controller.

Related path drift:

- `implementations/api-plan.md` M1 says `GET /api/v1/health` returns DB status.
- `runbooks/telegram-setup.md` checks `https://dev-api.ruby-veterinary.com/health`.
- The actual routes are `/api/v1/health/live` and `/api/v1/health/ready`.

The runbook check will not hit the documented controller unless a proxy rewrites
it.

## 9.4 OpenAPI security drift

This is the largest machine-readable contract problem after the missing
operations.

### 9.4.1 The docs declare 41 authenticated operations as unauthenticated

The following files have operations with no `security` requirement in the YAML,
even though the live export and the runtime require a bearer token:

| File | Operations under-declared | Examples |
|---|---:|---|
| `client-records.yaml` | 13 | `/pets`, `/admin/clients`, `/admin/pets/{id}`, medical history, primary vet |
| `commerce.yaml` | 16 | `/cart`, `/cart/items`, `/checkout`, `/orders`, `/downloads`, `/subscriptions` |
| `intake.yaml` | 10 | `/uploads/sign`, `/clients/intake/{id}/status`, `/admin/appointment-requests`, `/admin/clients/intake`, `/admin/uploads` |
| `auth.yaml` | 2 | `/auth/logout`, `/auth/me` |

That is **41 operations** whose machine-readable definition says "no auth" while
the runtime uses the default-deny auth guard and expects a bearer token. The
live export does carry `bearer` for 38 of the 41; it also omits it for the two
auth routes and for the intake-status route. The docs are wrong even where the
live export is right.

Why this matters:

- Generated clients will not attach an `Authorization` header.
- Security scanners will report these endpoints as public.
- The contract no longer answers "which endpoints need auth?" without reading
  controller source.

### 9.4.2 The live export omits auth for 6 actual-protected operations

The live export has no `security` entry for these routes even though the runtime
enforces authentication or a provider secret:

| Operation | Actual mechanism | Docs state |
|---|---|---|
| `POST /auth/logout` | Bearer via default-deny guard | Docs also omit; both wrong |
| `GET /auth/me` | Bearer via default-deny guard | Docs also omit; both wrong |
| `GET /clients/intake/{id}/status` | Bearer via default-deny guard | OpenAPI also omits; `api-specification.md` says Bearer |
| `GET /chat/messages` | `ChatSessionGuard` (cookie or bearer) | Docs correctly declare chat session/bearer |
| `POST /webhooks/payments` | HMAC `X-Provider-Signature` | Docs correctly declare `webhookSignature` |
| `POST /webhooks/telegram` | `X-Telegram-Bot-Api-Secret-Token` | Docs document the header, not a security scheme |

The live export says these are public. That is false for the runtime. Three of the
six are also wrong in the docs; three are correct in the docs but lost or
under-modeled in the export.

### 9.4.3 Other security metadata problems

- **Scheme name mismatch:** the docs use `bearerAuth`; the live export uses
  `bearer`. Semantically equivalent, but generated client configuration and
  documentation links will differ.
- **Scopes are not represented:** docs mark AI admin routes with `ai:admin`;
  the live export only has a bare bearer requirement. The runtime guard enforces
  the permission, but the machine contract does not.
- **`/chat/token/refresh` contradicts itself:** `messaging.yaml` sets
  `security: []`, while its description says `Authorization: Bearer
  <refreshToken>`. The live export has no security entry. The runtime guard
  accepts a bearer token or cookie. The operation is not public in the way the
  YAML says.
- **Webhook auth is not a bearer scheme:** payments use an HMAC header and
  Telegram uses a secret header. Treating them as ordinary security schemes is
  possible but must be consistent across docs and export.

## 9.5 OpenAPI format and response-schema drift

### 9.5.1 Different OpenAPI versions

- Docs declare **OpenAPI 3.1.0**.
- The live export is **OpenAPI 3.0.0** (NestJS Swagger default).
- The docs also use `nullable`, which is a 3.0 construct, inside a 3.1 document.

This is not cosmetic: schema validators and client generators handle 3.1 and 3.0
differently. The committed contract should pick one version and make the export
match it.

### 9.5.2 The live export has almost no response schemas

At the reviewed commit:

| Measure | Live export |
|---|---:|
| Operations | 93 |
| Responses | 306 |
| Responses with any `content` | 2 |
| Responses with a JSON schema | 2 |
| Operations with any response schema | **1** (`GET /health/ready`) |
| Component schemas | 35, all request DTO names |
| Request bodies with an inline JSON schema | 37 of 38 |

The docs, by contrast, contain 103 component schema entries across the domain
files (with intentional per-file duplication because each file is self-contained)
and describe envelopes, resources, errors, and pagination.

Implication: a client generated from `dist/openapi.json` gets request types but
essentially **no response types** for the entire API. The runtime envelope and
resource shapes exist, but the generated machine contract does not describe
them. This is a real contract gap, even though the API returns the expected
bodies.

### 9.5.3 The drift gate does not check schemas

`scripts/diff-openapi.ts` is a hand-maintained allowlist, not a full diff:

- It checks 91 expected operations.
- It checks operationId equality.
- It checks that expected status codes are present.
- It does **not** compare request bodies, response content, schemas, parameters,
  security, servers, tags, or extra live operations.
- It does **not** read the docs YAML files at all; the expected operations are
  duplicated in TypeScript.
- It ignores extra live operations, which is why the two health routes pass.
- It ignores docs-only operations, which is why the 7 missing routes pass.
- It can be satisfied by an annotation rather than behaviour. For example, the
  stale `422 PRESCRIPTION_PENDING` on `POST /cart/items` remains in the expected
  list because the controller still advertises it.

The docs claim more than the gate delivers:

- `api-specification.md` says generated files are committed and verified in CI
  against the document.
- `openapi/README.md` says CI exports the spec and compares it with these files,
  with drift failing the build.
- In this workspace, `dist/openapi.json` is gitignored and not committed, and no
  `.github/workflows` exists in the API, docs, or parent repositories at the
  reviewed revisions. The gate is a manual `pnpm openapi:diff`.

This is a process contract drift, not just a documentation typo. The gate gives a
green signal for a contract it does not fully compare.

### 9.5.4 The success envelope is real but not in the export

`EnvelopeInterceptor` wraps successful responses as:

```json
{
  "data": {},
  "meta": {
    "requestId": "req_...",
    "timestamp": "2026-11-24T00:00:00.000Z"
  }
}
```

The docs describe this envelope. The live export does not. Generated clients
therefore cannot infer that every successful body is wrapped. This is the most
visible example of the schema gap.

## 9.6 Behavioural contract drift

These are places where the docs describe a different behaviour from the code,
independent of OpenAPI metadata.

### 9.6.1 Prescription items at add-to-cart and checkout

The docs still contain the M3a interim prescription rule:

- `api-specification.md` line 204: checkout "returns `PRESCRIPTION_PENDING` when
  Rx items present."
- `api-specification.md` line 213: "Prescription-only lines are rejected at
  add-to-cart (`422 PRESCRIPTION_PENDING`) until the prescription flow releases
  them."
- `api-specification.md` line 215: composite prescription lines fail `422` at
  add.
- `openapi/commerce.yaml` lists `422` on `POST /cart/items`.
- `cart.controller.ts` still annotates `422 PRESCRIPTION_PENDING` at add-to-cart.

Actual M5+ behaviour:

- An Rx line with a pet is accepted at add-to-cart: `201`.
- Checkout creates an `awaiting_prescription` order and a pending pharmacy
  request: `201`, with `prescriptionStatus: "pending"`.
- If the pet has no current primary-vet link, checkout fails `422
  PRIMARY_VET_REQUIRED` and compensates the order away.
- `422 PRESCRIPTION_PENDING` remains only as a defence for a malformed cart line
  whose Rx data lost its pet; it is not the normal add-to-cart outcome.
- `api-plan.md` already says M5 "lifts the M3a Rx block." The specification was
  not fully updated with it.

This is a high-value drift because the prescription flow is a clinical safety
path. The contract currently tells client developers to expect a rejection that
no longer happens.

### 9.6.2 Catalog administration is described as complete when it is shell-only

`api-specification.md` says:

> `POST /api/v1/admin/products` etc. - Staff (`catalog:write`) - Catalog
> maintenance across all seven product types

The actual admin surface is:

- create a product shell (draft unless `published` is set);
- partial update of the shell;
- update an existing variant's stock/price;
- create a downloadable file and presigned upload URL.

It does **not** create variants, SKUs, prices, stock, images, composite
slots/options, grouped members, facets, categories, or a publishing review
workflow beyond the directly editable `published` flag.
`implementations/product-coverage.md` is explicit: a newly created product cannot
be sold until records are added out-of-band.

### 9.6.3 Admin alerts and bot escalations

`api-specification.md` and `admin-operations.yaml` describe:

- `GET /admin/alerts` for "form submissions and bot escalations";
- a dashboard alert view;
- a shared inbox with claim and agent replies.

Actual:

- form submissions write dashboard and email rows to
  `intake.form_submission_alerts`;
- bot escalations create Telegram handoff topics, not alert rows;
- there is no `/admin/alerts` controller;
- there is no `/admin/inbox/*` controller;
- there is no dashboard snapshot read model.

### 9.6.4 Payment webhook claims

`api-specification.md` says payment webhook events "map to `PaymentCaptured` /
`PaymentFailed`" and "rejections alert Operations."

Actual:

- the payment webhook updates payment/order state directly;
- no `PaymentCaptured` or `PaymentFailed` event class exists;
- no Operations alert is raised;
- the payment gateway is a mock.

### 9.6.5 Graceful degradation claims

`api-specification.md` says:

> catalog and articles serve cached responses, checkout returns `503
> DEPENDENCY_UNAVAILABLE` with a plain-language fallback instruction and the
> clinic phone number, and intake falls back to email-only submission.

Actual:

- checkout has a provider-unavailable path with a clinic-phone fallback;
- public reads set `Cache-Control` headers, but there is no application cache or
  stale-response store;
- intake form alerts use a console email adapter, so "email-only submission" does
  not deliver mail;
- if the database is down, public reads do not serve cached content from the API.

The cache headers are correct. The claimed resilience layer is not implemented.

### 9.6.6 Stale ADR reference

`api-specification.md` line 208 cites ADR-0009 for the signed download URL.
ADR-0009 is superseded by ADR-0016 (SeaweedFS). The upload sections cite
ADR-0016 correctly; the download line is stale.

### 9.6.7 Health path drift

- Plan: `/api/v1/health`.
- Runbook: `/health`.
- Live: `/api/v1/health/live` and `/api/v1/health/ready`.

No `/health` or `/api/v1/health` route exists.

## 9.7 Domain event contract drift

`domain-events.md` is a catalog of **30 events**. The API has **11 event classes
and publishers**:

| Context | Documented events | Emitted in code |
|---|---|---|
| Care Coordination | `AppointmentRequested`, `IntakeSubmitted`, `IntakeComplete`, `HistoryUploadReceived` | All 4 |
| Pharmacy Authorisation | `PrescriptionRequested`, `PrescriptionApproved`, `PrescriptionRejected`, `PrescriptionQueried` | All 4 |
| Publishing | `ArticlePublished`, `ArticleUnpublished`, `NewsletterSubscribed` | All 3 |
| Commerce | `CartAbandoned`, `OrderPlaced`, `PaymentCaptured`, `PaymentFailed`, `OrderFulfilled`, `SubscriptionActivated`, `SubscriptionCancelled` | **None** |
| Care Messaging | `ChatSessionStarted`, `ChatMessageReceived`, `EmergencyDetected`, `PrivateDataDetected`, `HandoffRequested`, `HandoffAccepted`, `HandoffClosed`, `ChatSessionExpired` | **None** |
| Identity | `ClientRegistered`, `StaffRoleGranted` | **None** |
| Notifications | `AlertRaised`, `NotificationDelivered` | **None** |

That leaves **19 documented event names with no publisher class and no
emission**. The behaviour may exist directly (for example, payment capture
updates the order, and Telegram handoff updates conversation state), but the
documented event contract is not satisfied.

This matters because `domain-events.md` says:

> Events are the only sanctioned mechanism for one domain to inform another.

The implementation uses direct facade calls and direct persistence in several
places instead. If event-driven integration is a real requirement, this is an
architectural gap, not just missing telemetry.

Additional event-document issues:

- The catalog names `HandoffRequested`, `HandoffAccepted`, `HandoffClosed`, and
  `ChatSessionExpired`; the publisher/subscriber matrix uses `HandoverRequested`,
  `HandoverAccepted`, and `HandoverClosed`. The names do not match.
- The matrix omits several catalog events, including `CartAbandoned`,
  `OrderFulfilled`, `SubscriptionCancelled`, `ChatSessionStarted`,
  `ChatMessageReceived`, `ChatSessionExpired`, `ArticleUnpublished`,
  `NewsletterSubscribed`, `StaffRoleGranted`, and `NotificationDelivered`.
- The matrix says `OrderPlaced` is the trigger for Pharmacy when Rx items exist.
  The code submits the pharmacy hold directly from checkout; there is no
  `OrderPlaced` event.
- The publisher is in-process only. There is no outbox, broker, or durable retry.
  The document's "consumers must tolerate retries" is not backed by a retryable
  transport.

## 9.8 Product and PRD drift

### 9.8.1 WhatsApp

`prd.md` describes:

- a WhatsApp triage bot with human handover;
- a central shared WhatsApp inbox;
- verified WhatsApp Business API for medical context;
- WhatsApp bot response latency.

`non-functional-requirements.md` includes a **WhatsApp Integrity** requirement:
medical context or prescription requests must pass through officially verified
WhatsApp Business APIs.

The implementation:

- uses a web chat widget;
- uses Socket.IO for realtime;
- uses Telegram forum topics for staff handoff;
- has a `MessagingProviderPort` ready for a WhatsApp adapter later;
- has no live WhatsApp webhook or adapter.

This is an intentional substitution recorded in `api-plan.md`, but the PRD and
NFR were not rewritten. As written, the NFR is **not met**. Either the PRD/NFR
must be amended to describe the web-chat/Telegram architecture, or WhatsApp must
ship before the project claims compliance.

### 9.8.2 Shared inbox and alert dashboard

The PRD's Module 5 expects a central shared inbox and an admin alert dashboard.
The API has neither. Telegram topics provide a staff handoff channel, but they
are not the documented inbox API, and they do not expose an admin alert read
model.

### 9.8.3 No-code back office

The PRD positions a no-code back office for non-technical staff. The API provides
content authoring endpoints and a product shell, but:

- there is no web/CMS UI;
- clinic content is public-read only;
- product creation cannot create a sellable product end-to-end;
- staff account and role management have no API;
- media/alt-text management is deferred;
- physical fulfilment has no staff transition API.

The API is a back-end foundation, not a complete no-code back office.

### 9.8.4 Blog/CMS scope

The PRD's blog/CMS module includes a rich-text editor, images, video, links,
social sharing, author profiles, newsletter embed, related articles, and SEO
metadata. The M7 API supports article bodies, SEO metadata, author bylines,
related articles, taxonomy, and a cover-image presign. The web editor, embedded
media, social sharing, and media library remain front-end or future work.

### 9.8.5 Payment and PCI claims

The API has a mock payment gateway behind a port. The PRD's PCI-DSS requirement
depends on a real tokenised gateway. Until a real provider is integrated and
configured, the API cannot claim PCI-DSS compliance or production payment
readiness.

### 9.8.6 Performance, accessibility, and reliability

The NFRs include page load time, WebP image optimisation, WCAG 2.1 AA, cookie
consent, privacy policy, 99.9% uptime, and graceful degradation. Most belong to
the web front end, hosting, CDN, or deployment. The API contributes cache
headers, rate limits, health probes, and some fallbacks, but there is no evidence
of:

- API load testing;
- 99.9% availability measurement;
- WCAG testing;
- image optimisation;
- provider-failure drills;
- stale-cache serving.

The NFR checkboxes should not be treated as implementation status.

## 9.9 Documentation and process drift

| Item | Drift |
|---|---|
| `api-specification.md` | Claims CI OpenAPI drift enforcement; the actual gate is manual and narrower |
| `openapi/README.md` | Says CI compares all files and fails on drift; no such workflow exists in the checked repositories |
| `api-specification.md` | Prescription add-to-cart/checkout wording is pre-M5 |
| `api-specification.md` | `cms_media` is described as "reserved for M7"; M7 now uses it for cover images |
| `api-specification.md` | Catalog admin claim is broader than the implemented shell |
| `api-specification.md` | Payment webhook claims events and Operations alerts that do not exist |
| `api-specification.md` | Graceful degradation claim exceeds the cache/email implementation |
| `api-specification.md` | ADR-0009 reference is stale; ADR-0016 supersedes it |
| `api-plan.md` | Health path is `/health`, not the live `/health/live` and `/health/ready` |
| `telegram-setup.md` | Health check uses `/health`, which has no route |
| `admin-operations.yaml` | Describes a "shared WhatsApp inbox"; implementation uses Telegram |
| `domain-events.md` | Handoff vs Handover naming; matrix incomplete; 19 events have no publisher |
| `openapi/*.yaml` | 98 operations vs 93 live; 7 docs-only, 2 live-only |
| OpenAPI version | Docs 3.1.0, live 3.0.0; docs use 3.0 `nullable` |
| OpenAPI security | 41 docs operations under-declared; 6 live operations under-declared |
| OpenAPI responses | 1 of 93 live operations has a response schema; docs have 103 schema entries |
| OpenAPI servers/tags | Docs have server URLs; live export has no `servers` and no top-level tags |
| `implementations/m7.md` | Release checklist still shows commits/push/bump unchecked, though the commits exist |

## 9.10 Severity ranking

### High

1. **Docs-only Operations endpoints** create a false impression that admin
   alerts, inbox, and claim/reply are available.
2. **Auth under-declaration** affects 41 documented operations; generated clients
   and security reviews will be wrong.
3. **Response schemas are absent from the live export**; generated clients cannot
   type responses.
4. **The OpenAPI gate is not a real diff**; it cannot catch the first three.
5. **The prescription flow documentation is pre-M5**; clinical-path client code
   would expect the wrong behaviour.
6. **19 documented domain events have no publisher**, while the event catalog
   claims events are the only sanctioned cross-domain mechanism.
7. **WhatsApp NFR is unmet as written**; the PRD and implementation disagree.

### Medium

8. Catalog admin is shell-only, not the "all seven product types" maintenance
   described in the API specification.
9. Physical fulfilment has no staff progression API.
10. Clinic content and staff account administration are absent.
11. Real payment, SMTP, and WhatsApp providers are not connected.
12. Newsletter confirmation/unsubscribe is deferred.
13. Email rows can be marked delivered while using the console adapter.

### Low

14. Health path drift in plan/runbook.
15. ADR-0009 stale reference.
16. OpenAPI 3.0 vs 3.1 and scheme-name mismatch.
17. Docs-only WhatsApp stubs not separated from the live contract.
18. M7 release checkboxes not updated.

---

# 10. API Out of Scope

The following work is explicitly outside this API implementation summary and
should not be counted as an API defect:

- Next.js storefront, blog pages, CMS screens, and admin UI.
- Cookie consent banner, privacy policy page, and visual accessibility work.
- CDN configuration, TLS certificates, DNS, hosting, and 99.9% uptime.
- Image conversion to WebP and responsive image delivery.
- Social sharing buttons and Open Graph rendering in the web front end.
- SEO redirects for changed slugs, sitemap generation, and canonical URL routing
  at the edge/front end.
- Real payment provider account, credentials, and PCI-DSS attestation.
- Real WhatsApp Business API account and Meta approval.
- Real SMTP provider selection and transactional email templates.
- Outbound webhooks to practice-management partners; explicitly deferred.
- Monitoring, alerting, backups, and incident response runbooks.

Some of these need API support when they ship. For example, the front end will
need an admin media library, variant creation, fulfilment transitions, and a
shared-inbox API. They are not present today.

---

# 11. Verification Evidence

## 11.1 M7 close-out gates

The M7 implementation recorded these gates as passing:

| Gate | Result |
|---|---|
| `pnpm lint` | Passed |
| `pnpm build` | Passed |
| `pnpm test` | 29 suites, 168 tests |
| `pnpm test:e2e -- --testPathPatterns "publishing" --runInBand` | Passed |
| `pnpm test:e2e -- --runInBand` | 13 suites, 180 tests |
| `pnpm openapi:export` | Passed |
| `pnpm openapi:diff ..\ruby-veterinary-docs` | Passed |
| `pnpm prisma migrate deploy` against the test database | Passed |
| Re-seed and smoke-test public list/detail | Passed |

These gates prove the implemented happy and rejection paths for the milestones.
They do **not** prove:

- the docs-only Operations/WhatsApp routes exist;
- the live OpenAPI has response schemas or correct security;
- external providers are production-ready;
- the full PRD is satisfied;
- NFR load, availability, or accessibility targets are met.

## 11.2 Read-only comparison performed for this summary

| Check | Result |
|---|---|
| Live operations | 93 |
| Live paths | 75 |
| Docs unique operations | 98 |
| Overlapping operations | 91 |
| OperationId/status match on overlap | 91/91 |
| Docs-only operations | 7 |
| Live-only operations | 2 (health) |
| Docs auth under-declaration | 41 operations |
| Live auth under-declaration | 6 actual-protected operations |
| Live responses with content | 2 of 306 |
| Live operations with response schema | 1 of 93 |
| Live component schemas | 35 request DTOs |
| Documented event names | 30 |
| Event classes with publishers | 11 |
| Documented events with no publisher | 19 |

## 11.3 Environment

- Docker PostgreSQL runs on `localhost:5433`.
- There is no system PostgreSQL on `5432`.
- Test database:
  `postgresql://ruby:ruby_dev@localhost:5433/ruby_veterinary_test`.
- AI KB database is configured separately through `AI_KB_DATABASE_URL`; see
  `.env.example` for the local role and database convention.
- Repositories reviewed were clean and synced with `origin/main` at the stated
  commits.

---

# 12. Recommended Next Sequence

The order below reflects dependency and risk, not the order the features were
originally planned.

## 12.1 Fix the contract before adding more surface

1. **Split current and future specs.** Move `admin-operations.yaml` and the
   WhatsApp paths to a clearly marked `future/` contract, or add an explicit
   `x-status: deferred` and remove them from the current generated client
   surface.
2. **Fix auth in the docs.** Add `security` to the 39 client/commerce/intake
   operations and to `/auth/logout` and `/auth/me`.
3. **Fix auth in the export.** Add `@ApiBearerAuth()` to auth logout/me; add
   explicit OpenAPI security for chat, payment signature, and Telegram secret.
4. **Add response schemas to controllers.** Use typed `@ApiOkResponse` /
   `@ApiCreatedResponse` with response DTOs, or generate the docs from the
   controllers and stop hand-maintaining two contracts.
5. **Make the gate bidirectional.** Read every YAML file, compare paths,
   operationIds, statuses, security, parameters, request bodies, and response
   schemas, and fail on both docs-only and live-only operations (with an explicit
   allowed-future list).
6. **Add the health operations to the contract** and fix the plan/runbook paths.

## 12.2 Correct the dangerous behaviour claims

7. Rewrite the prescription add-to-cart/checkout text to the M5+ flow:
   acceptance at add, hold at checkout, `201 awaiting_prescription`, and
   `422 PRIMARY_VET_REQUIRED` when the pet has no primary vet.
8. Remove or qualify the "catalog maintenance across all seven product types"
   claim until variant/media/composite/category admin exist.
9. Mark `/admin/alerts` and `/admin/inbox/*` as deferred and state that Telegram
   is the current handoff channel.
10. Remove "rejections alert Operations" and "maps to `PaymentCaptured` /
    `PaymentFailed`" until those events/alerts exist.
11. Narrow the graceful-degradation claim to what the API actually does.

## 12.3 Reconcile product requirements

12. Decide whether WhatsApp is still a requirement:
    - If yes, schedule the WhatsApp adapter and webhook and keep the NFR.
    - If no, amend `prd.md` and `non-functional-requirements.md` to the
      web-chat/Telegram architecture.
13. Reconcile the shared-inbox and alert-dashboard requirements with the
    Telegram handoff design.
14. Reconcile the no-code back-office requirement with the current API and
    front-end plan.

## 12.4 Build the next operational layer

15. **Notifications:** SMTP adapter, templates, delivery attempts, retry,
    suppression, and real newsletter confirmation/unsubscribe.
16. **Operations:** `/admin/alerts`, `/admin/inbox/*`, claim/reply, and dashboard
    reads; review the receptionist `ops:inbox` permission.
17. **Catalog onboarding:** variant creation, images, composite/grouped setup,
    facets, categories, and a publishing review workflow.
18. **Fulfilment:** staff transitions and tracking for physical orders.
19. **Clinic content and staff administration:** staff CRUD for services,
    profiles, hours, contact, documents, and staff accounts/roles.
20. **Real payment provider:** adapter, credentials, sandbox, reconciliation, and
    PCI scope.

## 12.5 Verification before launch

21. Add API load tests for catalog, article, cart, and checkout paths.
22. Add provider-failure drills for payment, storage, Telegram, and AI.
23. Verify the console email adapter cannot be bound in production, or make
    `EmailPort` fail closed.
24. Add a real CI workflow for lint, build, unit, e2e, OpenAPI export/diff, and
    schema validation.
25. Re-measure the NFRs against a deployed environment, not just unit/e2e tests.

---

# 13. Bottom Line

- **M7 is complete.** Publishing, taxonomy, SEO, events, related feed, staff
  drafts, and newsletter subscribe are implemented, tested, and committed.
- **The API is a strong milestone-complete implementation**, not a
  PRD-complete product.
- **The biggest functional gaps** are Notifications/Operations, real external
  providers, catalog onboarding, physical fulfilment, and clinic/staff admin.
- **The biggest contract gaps** are the 7 docs-only operations, 41
  under-declared auth operations, the absent response schemas in the live export,
  and the fact that the OpenAPI gate does not detect any of them.
- **The most misleading documentation claims** are the pre-M5 prescription
  behaviour, the "all seven product types" catalog maintenance, the Operations
  endpoints, the payment-event/alert mapping, the graceful-degradation story, and
  the CI drift enforcement claim.

The safest next move is to fix the contract and the gate before adding more
surface. Otherwise every new milestone will add code that passes the current gate
while widening the gap between what the docs promise and what the API actually
does.
