# architectural-decision-record.md

> **ruby-veterinary Product Requirements Specification (PRS)**
>
> **Document:** Architecture Decision Records
>
> **Version:** 1.1.0
>
> **Status:** Living Document
>
> **Owner:** ruby-veterinary
>
> **Classification:** Architecture Standard

---

# Purpose

This document records the architectural decisions that shape ruby-veterinary: what was decided, what was considered instead, and why. Decisions are recorded once, here, and never re-argued informally.

Together with `bounded-context.md` (boundaries) and `api-specification.md` (contracts), this is the technical source of truth for the implementation repositories.

---

# ADR Principles

- ADRs are immutable once accepted: supersede them with a new ADR rather than editing history
- Every ADR states context, decision, alternatives, rationale, and consequences
- Decisions with measurable reversal conditions state when to revisit them
- Product-level trade-offs belong in `prd.md`; ADRs are for technical shape

# ADR Status Definitions

| Status | Meaning |
|--------|---------|
| **Proposed** | Written, awaiting confirmation |
| **Accepted** | In force; implementation must follow |
| **Superseded** | Replaced by a later ADR (reference it) |
| **Deprecated** | No longer applicable, not yet replaced |

# ADR Template

```
# ADR-NNNN: <Decision Title>

## Context
## Decision
## Alternatives Considered
## Rationale
## Consequences
## Revisit When
```

---

# ADR Index

## ADR-0001 - Record Architecture Decisions

**Status:** Accepted

- **Decision:** Significant architecture choices are recorded as ADRs in this file using the template above.
- **Rationale:** The clinic site has a long life and will outlive the people who built it; decisions must remain explainable.

## ADR-0002 - Modular Monolith as Initial Architecture

**Status:** Accepted

- **Decision:** The API is a single NestJS application whose bounded contexts are enforced as internal modules with hard import boundaries. No microservices.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Microservices | Operational cost and distributed failure modes are unjustified for a single clinic |
| Serverless functions only | Prescription and order flows need transactional consistency across contexts |
| Monolith without module rules | Boundaries erode; extraction later becomes a rewrite |

- **Rationale:** A single deployable meets the 99.9% uptime goal with the least moving parts, while module boundaries preserve the option to split later.
- **Consequences:** All contexts share one process and one database; schema namespaces and module ownership rules in `bounded-context.md` must be enforced by lint and review.
- **Revisit When:** A context's scaling needs measurably diverge from the rest, or a module requires an independent release cadence.

## ADR-0003 - PostgreSQL 16+ as the Primary Database

**Status:** Accepted

- **Decision:** PostgreSQL 16 or later is the single system of record, with one database and per-context schema namespaces.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| MySQL | Fine technically; PostgreSQL chosen for JSONB flexibility, row-level locking, and consistency with the team's existing platform |
| SQLite | No concurrent write safety for a live storefront |
| Document store | Client, pet, order, and prescription data is relational by nature |

- **Rationale:** Relational integrity is a clinical safety requirement (pet to owner to prescriber to order), and PostgreSQL provides strong consistency for commerce plus room for JSONB where documents vary.
- **Consequences:** Migrations are version-controlled (see `database/migrations.md`); cross-context foreign keys are prohibited by convention.

## ADR-0004 - TypeORM with Repository Pattern

**Status:** Superseded by ADR-0015

- **Decision:** TypeORM is the data access layer, used only through domain repositories injected by interface (`{ provide: 'ClientRepository', useClass: TypeOrmClientRepository }`). Entities never leak past a context boundary.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Prisma | Strong DX, but the repository/injectable pattern maps more naturally onto NestJS modules and keeps SQL control for performance-critical catalog queries |
| Raw SQL | Loses type safety and migration tooling |
| Sequelize | Weaker NestJS integration |

- **Rationale:** Aligns with the existing NestJS house style already used across the organisation's services, and repository interfaces keep domains swappable.
- **Consequences:** Repositories are the only place TypeORM is imported; direct `Repository<T>` injection outside a module's own repository classes is a review failure.

## ADR-0005 - Next.js App Router on the Front End

**Status:** Accepted

- **Decision:** `ruby-veterinary-web-frontend` uses Next.js 16 App Router with React 19, Tailwind CSS 4, and TypeScript, served from the single VPS behind the Cloudflare CDN (ADR-0014). Marketing and service pages are statically rendered and cached at the edge; authenticated and commerce routes render dynamically.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| SPA only (Vite/React) | Loses SEO for the blog and service catalog, and worsens the under-3s budget on 4G |
| Separate admin SPA + public site | Doubles the build and design surface for a single clinic |

- **Rationale:** Static caching is the cheapest way to hold the sub-3s page budget, and one codebase serves public site, storefront, and staff back office.
- **Consequences:** Client-side code must never hold secrets; all privileged operations call the API with a bearer token.

## ADR-0006 - REST API First

**Status:** Accepted

- **Decision:** The front end and any future clients integrate through versioned REST endpoints over HTTPS with JSON bodies. Contracts are described in `api-specification.md` and eventually `openapi/`.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| GraphQL | Query flexibility is unnecessary; adds caching and authorisation complexity |
| tRPC | Couples the client to the framework; REST keeps third-party integrations (webhooks, future partners) simple |

- **Rationale:** REST is the lowest-friction contract for a two-consumer system and is trivially documented for external integrators.
- **Consequences:** Error model, pagination, and idempotency conventions are mandatory (defined in `api-specification.md`).

## ADR-0007 - Tokenised Payment Gateway, No Card Data On Our Side

**Status:** Accepted

- **Decision:** Checkout uses a mainstream tokenised gateway (Stripe or PayPal class) with hosted or SDK-based card collection. Card numbers never touch clinic infrastructure, keeping the platform at PCI-DSS SAQ-A scope.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Self-hosted card form posting to our API | Drives PCI-DSS Level 1 scope onto a small clinic's servers |
| Manual phone payment only | Abandons the online revenue objective |

- **Rationale:** Required by `non-functional-requirements.md` (Payment Security) and cheapest to operate safely.
- **Consequences:** Payment intents are created server-side; the API stores gateway references only; webhooks are signature-verified and idempotent.

## ADR-0008 - Verified WhatsApp Business API for Medical Context

**Status:** Accepted

- **Decision:** All WhatsApp messaging that may carry medical context or prescription requests goes through the official verified WhatsApp Business API. A multi-agent shared inbox tool fronts it for receptionists.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Unofficial personal WhatsApp automation | Violates platform terms; risk of number bans mid-emergency |
| SMS only | Loses the menu and conversation experience the requirements specify |

- **Rationale:** Compliance requirement in `non-functional-requirements.md` (WhatsApp Integrity), and the API is what makes webhooks and bot latency targets achievable.
- **Consequences:** Business verification lead time sits on the Phase 6 critical path (tracked in `prd.md` risks).

## ADR-0009 - Object Storage for Uploads and Media

**Status:** Superseded by ADR-0016

- **Decision:** Client medical-history uploads (PDF/JPEG) and CMS media are stored in object storage, uploaded via short-lived signed URLs issued by the API, never through the API's own request body. Object storage runs as MinIO on the single VPS (ADR-0014) behind the S3 API, in private buckets.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| External S3 provider (R2/B2 class) | Monthly cost before launch; MinIO's S3-compatible API keeps this a config change later if scale or compliance demands it |
| Flat files on local disk | No bucket semantics, no signed URLs, retention unenforceable |
| Passing files through the API | Wastes bandwidth and memory; unnecessary attack surface |

- **Rationale:** Signed direct uploads keep large binaries out of the application process and make retention rules enforceable at the bucket level; the S3 API preserves an exit path without code changes.
- **Consequences:** The MinIO volume is part of the off-site backup scope in `database/backup-and-recovery.md`; buckets are private with per-object access control.

## ADR-0010 - Self-Built Staff Back Office Instead of an External CMS

**Status:** Accepted

- **Decision:** The blog CMS, catalog management, pricing tools, and prescription review queue are built as authenticated routes inside the existing Next.js app talking to the NestJS API. Content is stored in PostgreSQL. No third-party headless CMS.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Headless CMS (Sanity, Strapi class) | Recurring cost, another vendor, and prescription/catalog logic does not live there anyway |
| WordPress hybrid | Two stacks, weaker typing, security surface for a clinic |

- **Rationale:** The no-code requirement is about staff UX, not about buying a CMS; one codebase, one deploy, and data stays in the same system of record as orders and patients.
- **Consequences:** Rich text editing, image optimisation (WebP), and SEO fields are features we own and must test ourselves.

## ADR-0011 - JWT Session Tokens with Role Claims

**Status:** Accepted

- **Decision:** Authentication issues short-lived access tokens with role claims (additive staff roles plus a client role) and rotating refresh tokens. Public browsing needs no session at all.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Server-side sessions only | Extra infrastructure for a two-app architecture; acceptable alternative if rotation is complex |
| OAuth social login as primary | Pet owners expect email/password; social login may be added later as secondary |

- **Rationale:** Stateless verification suits a CDN-fronted Next.js app; role claims keep authorisation decisions cheap and centralised.
- **Consequences:** Emergency-facing pages must render without any session; token revocation relies on short lifetimes plus refresh rotation.

## ADR-0012 - Append-Only Audit Trail for Clinical Decisions

**Status:** Accepted

- **Decision:** Every prescription authorisation decision and admin action that alters clinical or financial state is written to an append-only audit log with actor, timestamp, and reference. Audit rows are never updated or deleted.

- **Rationale:** Prescription decisions carry liability; an immutable trail is the cheapest defence and the only honest answer to "who approved this".
- **Consequences:** Audit writes participate in the same transaction as the decision; retention is defined in `database/backup-and-recovery.md`.

## ADR-0013 - Third-Party Transactional Email Delivery

**Status:** Accepted

- **Decision:** All outbound email (form routing, alerts, newsletter) is sent through a dedicated transactional email provider behind the `EmailPort` notification interface. The API uses Nodemailer over the provider's SMTP relay; it is not itself an MTA. Production boot rejects console/JSON/mock transports and requires SMTP host, from address, and credentials.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| SMTP server running on the API host | Deliverability and reputation problems; the API box would own queueing, bounce handling, and abuse controls |
| Provider SDK embedded throughout modules | Couples business modules to one vendor; the port/adapter seam is lost |
| Build our own newsletter platform | Out of scope; embed and dispatch are enough |

- **Rationale:** The notification interface is the seam; the provider remains swappable, satisfying graceful degradation if it fails. Strict Handlebars templates, durable delivery rows, and pg-boss retries make delivery truth observable.
- **Consequences:** Failed deliveries retry with backoff and become `dead` with an `AlertRaised`; they never fail the originating user request. Marketing suppressions are enforced by Notifications, while transactional confirmation mail bypasses them. SMTP readiness degrades visibly but does not make the API unready.

## ADR-0014 - Single VPS with Docker Compose

**Status:** Accepted

- **Decision:** Everything runs on one Ubuntu VPS: Docker Compose orchestrates nginx, the Next.js frontend, the NestJS API, PostgreSQL, and MinIO. Cloudflare fronts the server for DNS, CDN caching, and edge TLS. CI deploys over SSH; PostgreSQL and MinIO volumes are backed up daily to an off-site S3-compatible bucket. Full topology in `deployment-architecture.md`.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Managed PaaS (separate frontend and API platforms) | Per-service pricing is disproportionate for a single clinic; two platforms to secure instead of one |
| Kubernetes | Operational burden with no scaling justification at this scale |
| Multiple VPS / HA pair | Cost and complexity; single-VPS risk is accepted and mitigated by off-site restore instead of failover |
| Serverless-only | Transactional checkout and prescription flows need a persistent, stateful core |

- **Rationale:** One box with self-restarting containers, external monitoring, and proven off-site recovery is the simplest topology that can credibly pursue the 99.9% NFR on a small-team budget.
- **Consequences:** Planned maintenance counts against uptime; a host failure means restore-to-new-VPS (RTO ≤ 4 hours), not automatic failover; secrets live in the VPS `.env`, never in the repository.
- **Revisit When:** Traffic outgrows vertical resizing, or availability requirements demand automatic failover.

## ADR-0015 - Prisma 7 with Driver Adapters (Supersedes ADR-0004)

**Status:** Accepted

**Supersedes:** ADR-0004

## Context

ADR-0004 chose TypeORM with string-token repositories before any API code existed. Since then three facts changed:

1. The organisation's reference platform (`reni-verse-api`) standardised on Prisma with the `@prisma/adapter-pg` driver adapter, and its architecture patterns (module-per-context, CQRS command/query split, context facades, port/adapter for external systems) are the style adopted by `api-architecture.md`.
2. Prisma's `multiSchema` feature reached General Availability (Prisma 6.13.0), so ADR-0003's per-context schema namespaces map directly to `schemas = [...]` in the datasource and `@@schema("...")` on each model — no preview flag.
3. `ruby-veterinary-api` is still a pristine NestJS 11 scaffold with zero persistence code. Switching now is free; after Phase 1 it would be a rewrite.

## Decision

- **Prisma 7** with the **`@prisma/adapter-pg`** driver adapter is the data access layer for `ruby-veterinary-api`.
- One `prisma/schema.prisma` declares **all ten per-context schema namespaces** from ADR-0003 (`schemas = ["identity", "content", "publishing", "intake", "clients", "commerce", "pharmacy", "messaging", "notifications", "operations"]`), with `@@schema(...)` on every model.
- A single `PrismaService` (module `src/prisma/`) owns the client lifecycle and is provided globally.
- **Repositories are concrete `@Injectable` classes wrapping `PrismaService`**, one per repository concern, living in `modules/<ctx>/infrastructure/repositories/`.
- Direct `prisma.*` usage outside a module's own repository classes is a review failure (the Prisma equivalent of ADR-0004's TypeORM rule).
- ADR-0004 is marked **Superseded** by this ADR. ADR-0003 is unchanged and implemented via `@@schema`.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Stay on TypeORM | Honours ADR-0004 literally, but `reni-verse-api` and this decision now share one persistence style; ADR-0004's original "Prisma is weaker" concern was pre-multiSchema-GA, and `ruby-veterinary-api` has no TypeORM code to preserve. ADR immutability is satisfied by superseding, not editing. |
| Drizzle ORM | Less mature NestJS integration; no org experience to build on |
| Raw SQL via `pg` | Loses type safety, migration tooling, and the repository/mapper patterns shared with `reni-verse-api` |
| TypeORM now, Prisma later | Two migrations instead of one; the later one would still be a rewrite |

## Rationale

One persistence stack across the organisation's NestJS services means the repository, mapper, and adapter patterns transfer directly; Prisma's generated client gives end-to-end type safety from schema to handler; `prisma migrate` covers the versioned-migration requirement in `database/migrations.md`; and multi-schema keeps the hard context boundaries of ADR-0002/0003 at the database level.

## Consequences

- The API depends on `prisma`, `@prisma/client`, and `@prisma/adapter-pg`; configuration moves into `prisma.config.ts` plus `DATABASE_URL`.
- Migrations are produced by `prisma migrate` but must still satisfy `database/migrations.md`: versioned, reviewed, never edited after merge, no manual production DDL.
- IDs: the database generates UUIDs (Prisma default); controllers serialise prefixed opaque strings (`usr_`, `ord_`, `rx_`, ...) per `api-specification.md`.
- Cross-context relations must **not** use Prisma `@relation` across schemas; they are plain string id columns per ADR-0003's no-cross-schema-FK rule.
- If a model name collides across schemas, the Prisma model name is disambiguated and mapped to the documented table with `@@map`.
- The string-token provider pattern (`{ provide: 'ClientRepository', ... }`) from ADR-0004 is no longer the convention; repositories are injected as concrete classes, facades and external-system ports keep DI tokens.

## Revisit When

A context needs sustained hand-tuned SQL beyond what `$queryRaw` inside its own repository can express, or a Prisma release regresses driver-adapter or multi-schema behaviour. Either condition warrants a new ADR, not an informal switch.

---

## ADR-0016 - SeaweedFS for Object Storage (Supersedes ADR-0009)

**Status:** Accepted

**Supersedes:** ADR-0009

## Context

ADR-0009 chose MinIO for object storage because it was free, self-hosted, and S3-compatible. Between writing that ADR and starting implementation, MinIO became unusable as a dependency:

1. MinIO, Inc. discontinued the self-hosted Community Edition; the CE repository was archived upstream in February 2026.
2. The container images were deleted from Docker Hub in September 2026 — the `minio/minio` *repository itself* returns 404 from the registry API, so no tag (including `latest`) can be pulled.
3. The official binary downloads at `dl.min.io` return HTTP 410 Gone.
4. Mirror options are dead or frozen: `quay.io/minio/minio` is access-denied, `bitnami/minio` has zero tags, and `bitnamilegacy/minio` froze at August 2025 with no security updates.

This was verified directly against the registry APIs and with the Docker CLI on 2026-10-13 (a bare `docker pull minio/minio` fails with "repository does not exist").

## Decision

- Object storage for uploads and media runs **SeaweedFS** (`chrislusf/seaweedfs`) behind its **S3-compatible API**, replacing MinIO.
- Every architectural invariant from ADR-0009 is unchanged: signed short-lived direct uploads and downloads, no file bytes through the API, private buckets with per-object access control, the object-storage volume inside the off-site backup scope.
- Images are **pinned by tag and digest** in `infrastructure/docker-compose.dev.yml` (e.g. `3.99@sha256:8d5b3239...`) — EOL taught us that a vanished upstream image must not break a fresh clone.
- The application-facing port stays S3-shaped: the `ObjectStoragePort` adapter (M3b) speaks S3 to a configurable endpoint, so the storage implementation remains swappable without code changes — the exit path ADR-0009 wanted, now proven necessary.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| `bitnamilegacy/minio` (Aug-2025 freeze) | No security updates; repeats the same single-vendor trap that just fired |
| Rebuild MinIO from archived source | We become the maintainers of an EOL storage engine; unacceptable risk for clinical uploads |
| External S3 provider (R2/B2 class) | Still the cost-before-launch objection from ADR-0009; remains a later config change via the S3 port |
| Flat files on local disk | Same objection as ADR-0009: no bucket semantics, no signed URLs, retention unenforceable |

## Rationale

SeaweedFS is actively maintained (images pushed same-day, signed, multi-arch), Apache-2.0, and S3-compatible for the operations this system needs: bucket CRUD, presigned PUT/GET, and object deletion. It runs as a single `weed server` process for dev and can scale to master/volume/filer topology on the VPS (ADR-0014) without changing the application contract.

## Consequences

- `infrastructure/docker-compose.dev.yml` carries the SeaweedFS service (S3 API on host port 8333, master UI on 9333) with a named data volume; it becomes part of the daily backup scope wherever the MinIO volume was named in `database/backup-and-recovery.md`.
- Dev compose runs SeaweedFS's S3 endpoint without access keys (anonymous, localhost-only) — fine for development only; the deployment milestone must configure access keys and keep the S3 port off the public network.
- S3 feature coverage is SeaweedFS's, not MinIO's: the M3b signed-upload e2e doubles as the compatibility proof for the exact operations used.
- `api-specification.md` and the `openapi/` contract are unchanged; only the storage vendor behind the same S3 API differs.

## Revisit When

The team outgrows single-process SeaweedFS (needs erasure coding, multi-site replication, or lifecycle policies it lacks), or a trustworthy maintained S3-compatible server becomes the ecosystem default. Either condition warrants a new ADR; the port/adapter boundary means switching is a deploy-time change plus an adapter test, not a rewrite.

---

## ADR-0017 - Hybrid Messaging Channel + AI Assistant

**Status:** Accepted

## Context

M6 originally specified WhatsApp triage only, with the WhatsApp Business API as the single messaging channel. Since then, the clinic's needs have expanded:

1. The clinic wants a **web chat widget** embedded on their own Next.js site so anonymous website visitors can ask questions without leaving the page.
2. A **RAG-powered AI bot** should answer common questions (hours, services, pricing, catalog items) from a curated knowledge base, reducing receptionist load for routine inquiries.
3. The handoff layer must be **provider-swappable**: Telegram first (free, fast to set up), with WhatsApp remaining an optional future provider. The WhatsApp Business verification lead time (tracked in `prd.md` risks) should not block the handoff feature.
4. **Mobile app** support is needed — the same backend must serve web and mobile clients through a unified session model.
5. A single HTTPS channel must support anonymous web visitors, mobile app clients, and staff handoff through the same server-side session model.

## Decision

Replace the WhatsApp-only messaging design with a **hybrid system**:

1. **Web chat widget** embedded in the Next.js frontend, connected via **Socket.IO WebSocket** to the NestJS API. The widget is a lightweight React component that establishes a persistent, authenticated WebSocket tunnel.
2. **RAG AI bot** implemented as an `ai-assistant` module inside the API, using **pgvector** in a dedicated `ai_kb` schema with a least-privilege DB role (`ai_kb_app`). Embeddings use `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions; originally `text-embedding-3-small` at 1536 dimensions, changed 2027-01-02). Each chunk records the embedding model identity so vectors from different models are never mixed. Retrieval is via cosine similarity (`<=>`) with a configurable k-nearest-neighbours limit. See `runbooks/ai-embeddings-and-reindex.md`.
3. **Provider-swappable handoff adapter** via a `MessagingProviderPort` interface; **Telegram first**, with the adapter pattern keeping WhatsApp as a drop-in future provider. Forum topics are the Telegram model; one topic per handoff session.
4. **Unified session model**: web clients use an **HttpOnly cookie** carrying an opaque session token; mobile clients use a **short-lived JWT bearer + refresh token**. One `ChatSessionGuard` consumes both authentication modes. Sessions carry a monotonically increasing sequence number for replay and ordering.
5. **Server-side emergency and private-data classifiers** block LLM calls for safety-critical messages. `bot_rules` (already in the `messaging` schema) provides deterministic keyword-based panic detection. A second classifier scans messages for PII patterns (email, phone, patient IDs, lab values) and falls back to deterministic safe responses with clinic contact info. No message flagged as emergency or containing private data reaches the LLM.
6. **Admin document ingestion endpoint + CLI** for uploading knowledge-base documents. Every ingested document passes through a PII scan and requires **human approval** before its chunks become retrievable (status transitions from `pending_review` to `active`).

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Stay WhatsApp-only | Blocks Telegram handoff and the web chat widget; WhatsApp verification lead time delays delivery |
| Separate AI microservice | Operational cost and latency of a separate deploy; in-process embedding worker with a DB job table keeps the modular monolith (ADR-0002) intact |
| Vector database (Pinecone, Weaviate class) | Another service to operate, pay for, and secure; pgvector is free, in-process, and the data volume (clinic knowledge base) is well within PostgreSQL's capabilities |
| Let the LLM decide emergency classification | Non-deterministic; a missed emergency is a clinical safety failure |
| Prisma for `ai_kb` schema | The `ai_kb` schema is intentionally outside the Prisma-managed set; a dedicated `pg.Pool` with the `ai_kb_app` role provides isolation and avoids accidental cross-schema access |

## Rationale

pgvector keeps the AI feature inside the same PostgreSQL instance — no new service, no new operational surface. The least-privilege `ai_kb_app` role prevents the AI module from ever touching clinical schemas, satisfying the data-safety requirements that make a veterinary system different from a generic chatbot. The provider-swappable adapter (Telegram → WhatsApp later) is the same port/adapter pattern already proven by the SeaweedFS decision (ADR-0016). Deterministic classifiers before the LLM call are the only defensible approach for a medical-adjacent system: the bot must never hallucinate an emergency response.

## Consequences

- **pgvector extension** replaces the `postgres:16-alpine` compose image with `pgvector/pgvector:pg16`; the extension is created via `CREATE EXTENSION vector;` in migrations.
- **`ai_kb` schema** + **`ai_kb_app` restricted role** accessed via a dedicated `pg.Pool` (not Prisma). The role has USAGE on `ai_kb` only, SELECT/INSERT/UPDATE/DELETE on its tables, and zero access to clinical or other schemas.
- **ADR-0008 is amended**: WhatsApp becomes an optional future provider rather than the mandatory messaging channel. The verified Business API remains the path if/when WhatsApp is added.
- **New dependencies**: `@nestjs/websockets`, `socket.io`, `openai`, and ingestion parsers (PDF, text, markdown).
- **In-process embedding worker**: a DB job table (`ai_kb.ingestion_jobs`) polled by a tick-based worker, matching ADR-0015 rule 7 (in-process workers with DB-backed job queues, no external broker).
- **Notifications + Operations integration deferred** to post-MVP: AI chat transcripts and analytics dashboards are not in the initial scope.
- The `care-messaging.md` data model is rewritten to reflect multi-channel sessions, chat sessions, provider threads, and daily usage caps.
- A new `data-model/ai-assistant.md` documents the `ai_kb` schema, embedding pipeline, and ingestion workflow.

## Revisit When

The knowledge base outgrows pgvector's single-instance performance (vector index rebuild times exceed acceptable deployment windows, or retrieval latency breaches the bot response budget). Either condition warrants evaluating a dedicated vector store behind the same adapter pattern. Also revisit when WhatsApp Business verification completes — add the WhatsApp adapter implementing `MessagingProviderPort`.

---

## ADR-0018 - Operations Alerts and a Provider-Neutral Shared Inbox

**Status:** Accepted

## Context

M8 shipped the audit trail, the transactional outbox, and durable jobs. Alert
state was still split: Care Coordination wrote `admin_dashboard` rows into
`intake.form_submission_alerts`, while Notifications emitted a thin `AlertRaised`
event for dead email deliveries. There was no single place to acknowledge or
resolve an operational alert, no live cross-context dashboard, and the Telegram
`/claim` `/close` `/note` commands contained their own repository logic separate
from the REST inbox.

At the same time, Care Messaging needed a provider-neutral inbox model: a single
`conversation_seq` ordering shared by the bot, REST staff, and Telegram; explicit
message visibility so internal notes never reach visitors; and a handoff state
whose naming matches the provider-neutral domain (`HandoffSession`, not
`HandoverSession`).

## Decision

1. **Operations owns alert state.** A single `operations.alerts` table with a
   partial unique index on `dedupe_key` where `status in ('open','acknowledged')`
   provides dedupe. `AlertService.raise` is the only write path: it inserts or
   repeats (`repeat_count`, `last_seen_at`, upward-only severity escalation) and
   publishes `AlertRaised` in the same transaction. A resolved alert frees its
   dedupe key, so recurrence opens a fresh row.
2. **Events are facts; alerts are state.** Business contexts emit domain events
   (`AppointmentRequested`, `EmergencyDetected`, `PaymentFailed`,
   `SubscriptionRenewalFailed`, ...). Operations subscribers map those facts to
   alert types, severities, and dedupe keys. Operations ignores self-emitted
   `AlertRaised` events that already carry an `alertId`; Notifications dead
   letters keep their M9 fields and are mapped to `notification_dead`.
3. **Jobs raise operational alerts.** `pharmacy-sla-scan` and `low-stock-scan`
   run every 15 minutes on the existing pg-boss scheduler, read through public
   facade ports, and raise dedupe-keyed alerts. Signed-in staff acknowledge and
   resolve through `ops:alerts`; reads use `ops:read`.
4. **The dashboard is live and cached, not snapshotted.** `GET /admin/dashboard`
   assembles facade reads for alerts, intake, pharmacy, orders, inventory, inbox,
   notifications, and newsletter, then caches the result under `ops:dashboard:v1`
   for `OPS_DASHBOARD_CACHE_SECONDS` (30 by default) and returns `meta.cached`.
   `operations.dashboard_snapshots` remains deferred until p95 aggregation
   latency exceeds 300 ms or a source table exceeds 100k rows.
5. **One shared inbox implementation for REST and Telegram.** Both surfaces call
   `ClaimHandoffHandler`, `ReleaseHandoffHandler`, `CloseHandoffHandler`,
   `SendStaffMessageHandler`, and `AddInboxNoteHandler`. Claim is one conditional
   update (`WHERE status = 'requested'`); exactly one caller wins and the loser
   receives `409 HANDOFF_ALREADY_CLAIMED`. `conversations.last_message_seq`
   allocates a single `conversation_seq` total order across every writer, and
   `inbox_messages.visibility` (`client` | `internal`) keeps notes staff-only.
6. **Provider-neutral naming.** `messaging.handover_sessions` becomes
   `messaging.handoff_sessions`; the Prisma model, repository, handlers, events,
   and DTOs follow. Telegram remains a provider adapter, not the inbox model.

### Alternatives Considered

| Option | Why Not |
|--------|---------|
| Keep `admin_dashboard` rows as the alert store | Splits state across schemas, has no acknowledge/resolve lifecycle, and cannot dedupe or escalate severity |
| One alert row per occurrence | Floods the dashboard; operations needs "this condition is still true" state with a repeat counter |
| Store dashboard snapshots | Premature; facade counts are cheap at clinic scale, and a 30-second cache covers the read cadence |
| Separate Telegram-only inbox logic | Duplicates claim/close/note rules and drifts from the REST contract |
| Keep `HandoverSession` naming | Telegram and WhatsApp are transports; "handoff" is the provider-neutral domain concept |

## Rationale

A single alert writer with a partial unique index gives exactly-once open state
without a queue, and keeps every producer idempotent under outbox replay. Alert
state belongs to Operations because it is cross-context operational truth, not
clinical truth. The shared handlers make the Telegram and REST surfaces
incapable of diverging on claim races or message ordering, while
`conversation_seq` gives the admin inbox a stable cursor independent of
per-session sequence numbers.

## Consequences

- New `operations.alerts` table, `intake.form_submission_alerts.alert_id` with a
  backfill that deletes legacy `admin_dashboard` rows and preserves the email
  ledger.
- New `ops:alerts` permission for `receptionist` and `practice_manager`;
  `ops:read` and `ops:inbox` keep their existing grants.
- New events registered in the outbox catalogue: chat lifecycle/message/safety,
  handoff lifecycle, payment failure/rejection, subscription renewal failure, and
  `OutboxEventDead`.
- New pg-boss jobs `operations.pharmacy.sla-scan` and
  `operations.inventory.low-stock-scan`.
- `commerce.product_variants.low_stock_threshold` per-variant override.
- `openapi/future/admin-operations.yaml` is retired; `openapi/operations.yaml`
  becomes the live alert/dashboard/inbox contract.

## Revisit When

Dashboard aggregation p95 exceeds 300 ms over a rolling window or any source
table exceeds 100k rows — then introduce pre-aggregated snapshots. Revisit alert
state when escalation/paging or bulk acknowledgement becomes necessary. Add
WhatsApp as another `MessagingProviderPort` adapter without changing the inbox
model.

## ADR-0019 - Approve-Then-Pay, Hosted Paystack Checkout, Refunds, Durable Subscriptions, and Fulfilment State Machine

**Status:** Accepted (M11)

### Context

The M3a/M3b commerce path charged immediately at checkout and treated an Rx
order as "paid but held". That violated the clinical guardrail: money could move
before a veterinarian approved the prescription. It also relied on GBP constants,
an in-process subscription timer, no refund ledger, and a fulfilment status set
that could not express packing, pickup verification, or transition history. The
owner has chosen Paystack and NGN; the catalogue price list, VAT, and shipping
fee remain owner inputs for the release gate.

### Decision

1. **Approve then pay is the only Rx path.** Checkout creates the order
   `awaiting_prescription` with **no payment row and no provider session**. When
   every prescription request on the order is approved, Commerce claims
   `awaiting_prescription → awaiting_payment`, extends the reservation window by
   `RX_PAYMENT_WINDOW_HOURS`, creates a pending payment session, and emits
   `OrderPaymentLinkIssued`. There is no charge before clinical authorisation.
2. **`awaiting_payment` is first-class.** It means "approved, link issued,
   waiting for payment". Both `pending_payment` and `awaiting_payment` are
   payable and expire via the 15-minute order-payment-expiry job.
3. **Hosted checkout only, Paystack/NGN.** `PaymentGatewayPort` has mock and
   Paystack adapters. The API creates sessions server-side, stores provider
   references, and verifies `x-paystack-signature` (HMAC-SHA512) for Paystack or
   the generic `X-Provider-Signature` (HMAC-SHA256) for the mock. Amounts cross
   the boundary in minor units; provider amounts are never trusted and are
   compared with the stored payment. The mock is refused in production; missing
   Paystack config fails boot.
4. **Money is configuration.** Currency (default `NGN`), VAT percentage, and flat
   shipping fee are validated env config. Historical GBP rows keep their stored
   currency. Catalogue re-pricing is an owner-approved data migration, not a
   side effect of deployment.
5. **Refunds and cancellations use a ledger.** Every refund is a
   `payment_refunds` row created `pending`, converged by the API response or a
   provider webhook, and applied to payment/order totals transactionally.
   Cancellation of unpaid orders releases the reservation; paid/fulfilling orders
   go through the ledger; fulfilled orders are refused. Restock is explicit.
6. **Subscriptions run on pg-boss.** `operations.commerce.subscriptions.renew`
   claims due rows with a unique `(subscription_id, period)` ledger and a
   deterministic order idempotency key, charges the stored authorization, and
   enters a configured dunning schedule. Subscription creation requires a stored
   method from a paid source order and consent; Rx products are rejected.
7. **Fulfilment is an explicit state machine.** `ship` and `pickup` have distinct
   paths (no `handed_over` ambiguity); every transition writes one append-only
   `fulfilment_events` row and the order moves to `fulfilling`/`fulfilled`
   accordingly. Digital completes on capture.

### Consequences

- Rx checkout has a distinct post-approval payment step; clients receive the
  payment link by email and see `paymentUrl` on the order.
- Webhook handling is provider-normalised and amount-aware; unknown references
  and mismatches are acknowledged but never applied, and Operations alerts.
- Expiry jobs (`rx-decision-expiry`, `order-payment-expiry`) and the hourly
  reconciliation job make missed webhooks and abandoned holds self-healing.
- New permissions `orders:read`/`orders:write`; admin order, refund, and
  fulfilment endpoints are audited and idempotent.
- The production release remains blocked until the owner supplies the NGN price
  list, confirmed VAT rate, flat shipping fee, and Paystack NGN merchant
  confirmation.

## ADR-0020 - Catalog Onboarding, Stock Ledger, and the Publish Workflow

**Status:** Accepted (M12)

### Context

M3a could create only a product shell. Variants, prices, stock, media,
categories, facets, composite slots, grouped members, and download-file
maintenance were seed-only or absent, and `published` was a raw boolean. The
storefront could not be operated from the API alone, stock changes had no
audit trail, and unpublishing had no checkout consequence.

### Decision

1. **Explicit catalog status.** `products.catalog_status`
   (`draft | in_review | published | archived`) drives the workflow; the
   existing `published` boolean remains the public-read switch and is kept in
   sync. `CATALOG_REVIEW_REQUIRED` (default `false`) controls whether review is
   mandatory.
2. **Publishing is a validated transition.** `POST /publish` runs a
   type-specific sellability checklist and answers `422 PRODUCT_NOT_SELLABLE`
   with machine-readable blockers. The checklist runs only on publish/re-publish
   transitions; routine edits to live products are not blocked by unrelated
   gaps. Existing published products are not retroactively hidden; a read-only
   `sellability-report` surfaces debt.
3. **Permissions, not roles.** `catalog:publish` (publish/unpublish/archive) and
   `catalog:restore` (archived → draft) are separate permissions. M12 defaults
   both to `practice_manager` only; the clinic can grant them per role without
   code changes.
4. **Append-only stock ledger.** `commerce.stock_movements` records every manual
   adjustment, sale, and refund restock. Current stock stays on the variant for
   fast reads, but adjustments lock the variant row and write the movement in
   one transaction; a DB trigger blocks UPDATE/DELETE.
5. **Options and combinations.** Variable products can define option
   definitions/values; a variant maps exactly one value per option and a unique
   `(product_id, option_signature)` prevents duplicate combinations. Existing
   variable products without options remain valid.
6. **Commerce-owned product media.** `commerce.product_media` stores object
   keys, MIME/size, dimensions, alt text, order, and primary flag. Uploads use
   the shared `ObjectStoragePort`; Commerce does not read another context's
   schema. M13 migrates metadata to the shared media library.
7. **Category tree and facets.** Categories are a guarded self-referencing tree
   (cycle detection, non-empty delete/reassign). Facets stay typed and can be
   deactivated; product links are replaced atomically.
8. **Availability at checkout.** Quote/checkout re-check `published`/`active`
   (including composite components) and answer `409 ITEM_UNAVAILABLE`, while
   preserving the cart line.

### Consequences

- A staff member can create and publish every sellable shape through the API
  alone; the catalogue is no longer seed-dependent.
- Stock reconciliation is possible from the ledger; sales and refunds are
  auditable.
- Publishing is safer but does not break live products during rollout.
- Product media has a clear migration path into M13's shared library.
- `catalog:publish`/`catalog:restore` defaults are intentionally restrictive;
  clinical publishing can be granted later or split into a narrower permission.

---

# ADR Governance

- New ADRs are proposed in a pull request touching only this file (and the README if the index changes)
- An ADR affecting product scope also requires `prd.md` to be updated in the same change
- Superseded ADRs remain in this document with a pointer to their replacement

---

# Acceptance Criteria

- Every technical choice listed in `prd.md` section 8 maps to an accepted ADR
- Every ADR has a status, and no accepted ADR lacks a rationale
- Any implementation deviation from an accepted ADR triggers a new ADR or a supersede

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `api-architecture.md` | How ADR-0002, ADR-0003, and ADR-0015 are shaped into code |
| `bounded-context.md` | Context boundaries this architecture enforces |
| `api-specification.md` | Contract produced by ADR-0006 |
| `engineering-guidelines.md` | How these decisions are applied in daily work |
| `database/` | Persistence, migrations, performance, and recovery consequences |
| `deployment-architecture.md` | Operational form of ADR-0014: VPS topology, CI/CD, monitoring |
| `prd.md` | Product decisions and the open VPS provider question |

# Guiding Principle

> **Write the decision down while the alternatives are still fresh. A decision that cannot be reconstructed from its context was never really made.**

---

## ADR-0021 — Owner-local media, staff invitations, and token-version invalidation

**Status:** Accepted (M13)

### Context
Media was fragmented: `publishing.media_assets` was unused, M12 added
`commerce.product_media`, while articles, staff profiles, and services each held
a bare object key. Presigned PUTs cannot enforce size/content type and there was
no lifecycle for pending uploads. Staff accounts were seed-only, access tokens
were stateless, and deactivation could not invalidate an unexpired token.

### Decision
1. **Owner-local media metadata.** No shared media table, `cms`/`media` schema,
   `MediaModule`, or processing service. Each owner keeps its metadata and
   reads its image in the same query.
2. **Shared storage primitives only.** Extend `ObjectStoragePort` with
   head/get/put/delete, take the bucket from `S3Config`, and add pure helper
   functions (`inspectImage`, `generateMediaKey`, `planRenditions`,
   `confirmStoredMedia`, `deleteStoredMedia`).
3. **Mandatory confirm.** Request-upload creates a `pending` row and a
   server-generated key; confirm reads the object, validates magic bytes,
   dimensions, byte/pixel limits, stores SHA-256/renditions, and marks it
   `ready`.
4. **Content permission split.** `content:write` never implies
   `content:publish` or `content:delete`.
5. **Signed, one-time staff invitations.** Store only a hash/jti with expiry;
   no password is generated, returned, or emailed.
6. **Token versioning.** Access tokens carry `ver`; a short in-process
   `TokenVersionStore` cache (45s) is invalidated on bumps and falls back to an
   indexed `identity.users.token_version` read, failing closed. Redis can
   replace it behind the same interface.

### Consequences
- The confirm sequence is repeated per owner (short; extract a helper if it
  drifts).
- Cross-context reuse of an image requires separate metadata or a re-upload.
- No central registry/usage tracking; owners own cleanup and deletion.
- Token-version memory cache can be stale for up to 45s only if an invalidation
  is missed; the DB fallback fails closed.
