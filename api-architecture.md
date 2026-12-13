# ruby-veterinary API Architecture

> **ruby-veterinary Documentation**
>
> **Document:** API Architecture
>
> **Version:** 1.0.0
>
> **Status:** Living Document
>
> **Owner:** ruby-veterinary
>
> **Classification:** Architecture Standard

---

# Purpose

This document defines how `ruby-veterinary-api` is shaped in code: the module template, the pragmatic clean-architecture/DDD/CQRS/facade/port-adapter conventions, import boundaries, persistence rules, cross-cutting behaviour, testing expectations, and implementation phasing.

It turns `architectural-decision-record.md` (ADR-0002 modular monolith, ADR-0003 schema namespaces, ADR-0006 REST, ADR-0015 Prisma) and `strategic-architecture/06-architecture-rules.md` into a concrete code contract. Where this document and the ADRs disagree, the ADRs win and this document is updated.

**Scope:** backend only. The front end follows `engineering-guidelines.md` (Next.js) and `ui-ux/`.

---

# 1. Architecture Style

One NestJS process. Ten bounded contexts, each an internal Nest module with hard import boundaries. Within a module, four layers are **folders, not packages** — pragmatic, not academic:

| Pattern | How it appears here |
|---------|---------------------|
| Clean architecture | Per-module folders: `domain/ application/ infrastructure/ presentation/`; dependencies point inward, controllers stay thin |
| DDD | Aggregates and value objects **only where invariants exist**; contexts without rich rules skip `domain/` entirely |
| CQRS | `@nestjs/cqrs` command/query split; one database; queries are plain reads through repositories |
| Facade | Every context exposes exactly one `*FacadePort` + `*Facade` — its public API for other modules |
| Port & adapter | Outbound ports for external systems (payments, messaging providers, email, object storage) and inbound facade ports wired through in-process adapters |
| Integration events | Cross-context collaboration on an in-process bus; past-tense, idempotent consumers |

**Deliberately not built:** event sourcing, projections, separate read stores, unit of work, outbox framework, microservices. These are absent in both the reference platform and our scale assumptions (single clinic, single VPS, hundreds of SKUs); Rule 7.4 requires an ADR before queues or replicas anyway.

---

# 2. Source Tree

```
ruby-veterinary-api/
├── prisma/
│   ├── schema.prisma               # all 10 @@schema namespaces (ADR-0003/0015)
│   ├── migrations/                 # prisma migrate output, versioned
│   └── seed.ts
├── prisma.config.ts
├── src/
│   ├── main.ts                     # /api/v1 prefix, ValidationPipe, Swagger, CORS
│   ├── app.module.ts               # @Global; imports all context modules
│   ├── config/                     # env schema + validated config (app, db, jwt, storage, whatsapp, payment)
│   ├── prisma/                     # prisma.module.ts (global), prisma.service.ts
│   ├── shared/
│   │   ├── kernel/                 # AggregateRoot, Entity, ValueObject, Result, PrefixedId
│   │   ├── integration/            # IntegrationEvent, IntegrationEventPublisher port,
│   │   │                           # in-process adapter, explorer service
│   │   └── cross-cutting/          # AuthGuard, RolesGuard, decorators, envelope
│   │                               # interceptor, exception filter, pagination,
│   │                               # idempotency, requestId, throttling
│   └── modules/                    # ten bounded contexts (see §3)
│       ├── identity/               # schema: identity
│       ├── clinic-content/         # schema: content
│       ├── publishing/             # schema: publishing
│       ├── care-coordination/      # schema: intake
│       ├── client-patient-records/ # schema: clients
│       ├── commerce/               # schema: commerce
│       ├── pharmacy-authorisation/ # schema: pharmacy
│       ├── care-messaging/         # schema: messaging
│       ├── notifications/          # schema: notifications
│       └── operations/             # schema: operations
└── test/                           # e2e (jest + supertest)
```

Module folder names match `bounded-context.md`; the PostgreSQL schema each owns matches `strategic-architecture/04-ownership-matrix.md`. Development infrastructure (PostgreSQL 16 + SeaweedFS + Mailpit) is not part of the API tree — it lives in the parent repository at `ruby-veterinary-service/infrastructure/`.

---

# 3. Module Template

Every context module follows this shape. Folders are omitted when the context has nothing for them — empty ceremony is not compliance.

```
modules/<ctx>/
├── <ctx>.module.ts                 # DI wiring: providers, facade binding, handler arrays, exports
├── domain/                         # ONLY where invariants exist (see §4)
│   ├── aggregates/
│   └── value-objects/
├── application/
│   ├── commands/                   # <Verb><Noun>Command + handler pair
│   ├── queries/                    # <Verb><Noun>Query + handler pair
│   ├── handlers/                   # @CommandHandler / @QueryHandler (may split commands/ queries/)
│   ├── facades/
│   │   ├── <ctx>-facade.port.ts    # abstract class = the context's public API
│   │   └── <ctx>-facade.ts         # @Injectable impl delegating to the buses
│   ├── ports/                      # outbound ports (external systems) if context-owned
│   └── dto/                        # class-validator DTOs validated at the HTTP boundary
├── infrastructure/
│   ├── repositories/               # concrete @Injectable classes wrapping PrismaService
│   ├── adapters/
│   │   ├── in-process/             # adapters implementing ANOTHER context's facade port
│   │   └── <external-system>/      # payment-gateway/, whatsapp/, email/, storage/
│   ├── mappers/                    # Prisma model → response shape (static classes)
│   └── event-consumers/            # @IntegrationEventHandler classes (idempotent)
└── presentation/
    └── *.controller.ts             # HTTP only: DTO → CommandBus/QueryBus → return
```

### Module wiring (canonical)

```ts
// modules/commerce/commerce.module.ts
const commandHandlers = [PlaceOrderHandler, AddCartItemHandler, /* ... */];
const queryHandlers = [GetCartQueryHandler, ListProductsQueryHandler, /* ... */];

@Module({
  imports: [CqrsModule],
  controllers: [CartController, CatalogController, CheckoutController, OrderController],
  providers: [
    CommerceRepository, /* ...prisma-backed repositories... */
    CommerceFacade,
    { provide: CommerceFacadePort, useExisting: CommerceFacade },
    { provide: PAYMENT_GATEWAY_PORT, useClass: PaymentGatewayRouterAdapter },
    ...commandHandlers,
    ...queryHandlers,
  ],
  exports: [CommerceFacadePort],
})
export class CommerceModule {}
```

Handler arrays are explicit constants — greppable and reviewable; no auto-discovery magic.

### Facade rules

- Exactly one facade pair per context (`<ctx>-facade.port.ts` + `<ctx>-facade.ts`), plus extra facade ports only where a context exposes genuinely distinct surfaces (e.g. a `recording-facade` in the reference platform).
- The facade body is bus delegation only — no business logic:

```ts
@Injectable()
export class IdentityFacade implements IdentityFacadePort {
  constructor(private readonly queryBus: QueryBus, private readonly tokenService: TokenService) {}
  getUserById(id: string) { return this.queryBus.execute(new GetUserByIdQuery(id)); }
}
```

- Other contexts consume the facade **only** through its port, bound with `useExisting` and injected via `@Inject(CommerceFacadePort)` or an equivalent string token.

### Controller rules

- Inject `CommandBus` / `QueryBus` (or a facade for reads owned elsewhere); never repositories.
- Map validated DTO → command/query; return the handler result; no logic beyond HTTP concerns (status codes, headers).
- Swagger decorators (`@ApiTags`, `@ApiOperation`, `@ApiResponse`) on every route — the generated spec gates against `openapi/` in CI.

---

# 4. DDD Building Blocks

## 4.1 Kernel (`shared/kernel/domain/`)

| Base class | Purpose |
|------------|---------|
| `AggregateRoot` | Extends `@nestjs/cqrs` `AggregateRoot`; abstract `id`; integration-event buffer (`addIntegrationEvent` / `pullIntegrationEvents`) |
| `Entity<T>` | Identity-bearing base (`{ id: string }`) |
| `ValueObject<T>` | Immutable, `Object.freeze`, equality by value |
| `Result<T, E>` | `ok()` / `err()` for validation paths that should not throw |
| `PrefixedId` | Generate/parse `usr_`, `ord_`, `rx_`, `apt_`, ... per `api-specification.md` |

## 4.2 Aggregate inventory (exhaustive)

Aggregates exist **only** where invariants must hold under concurrent change. Thin contexts use handlers + repositories directly — this is the reni-verse lesson: dead aggregate classes are worse than no aggregates.

| Aggregate | Context | Invariants it owns |
|-----------|---------|--------------------|
| `Order` | commerce | Status transitions; Rx lines block `paid` until Pharmacy events; money `numeric(10,2)`; digital-only orders use `digital` fulfilment and skip physical fulfilment |
| `Cart` | commerce | One open cart per user; Rx items require `pet_id` before quote succeeds; no price snapshots; composite lines carry slot selections in `cart_item_components` |
| `Product` | commerce | Stock never negative (`available = stock_quantity - stock_reserved`); variant integrity; per-type rules: `external` never cartable/Rx/subscribable; `grouped` parent not purchasable; `composite` slots enforce `min_select`/`max_select` with `fixed`/`sum` pricing; `virtual`/`downloadable` excluded from shipping weight; Rx derived for composite (OR of slot options) |
| `Prescription` | pharmacy-authorisation | Vet-only decisions; append-only decision + audit rows (ADR-0012); status transitions |
| `Appointment` | care-coordination | Status transitions; requested-window validity |
| `Intake` | care-coordination | Step completion rules; upload type/size constraints |
| `Conversation` | care-messaging | Bot/handover state machine; emergency keyword detection |
| `Client` | client-patient-records | Identity uniqueness; pet ownership edges |
| `Pet` | client-patient-records | Species/breed/weight sanity; medication flags |

Contexts with **no** `domain/` layer initially: `clinic-content` (published reads), `publishing` (content CRUD), `notifications`, `operations`. They gain one only when an invariant appears.

## 4.3 Value objects

`Money`, `Email`, `PrescriptionStatus`, `OrderStatus`, `AppointmentWindow`, `FileAttachment` (PDF/JPEG, 10 MB), `BusinessHours`. VOs validate in their constructor/factory (`static create(): Result<T, string>`), then the handler converts failures into `BadRequestException` at the edge.

## 4.4 Domain events vs integration events

- **Within a context:** aggregate methods raise domain events via the kernel root when behaviour must trigger *in the same* use case; handlers process them locally. Used sparingly.
- **Across contexts:** **integration events only**, published through the `IntegrationEventPublisher` port (see §7). The event catalogue is `domain-events.md` — one publisher per event, exactly as documented.

---

# 5. CQRS Conventions

| Rule | Detail |
|------|--------|
| Naming | `PlaceOrderCommand` / `PlaceOrderHandler`; `ListProductsQuery` / `ListProductsHandler` |
| Command | Imperative, past-boundary intent; may write; idempotency-key aware when money/records move |
| Query | Read-only; same database; returns DTO/mapper shape; no side effects |
| Handler | One class per command/query; contains the use case; injects repositories + ports + publisher; throws Nest HTTP exceptions with stable error codes |
| Bus | `@nestjs/cqrs` `CommandBus` / `QueryBus` directly — no custom bus wrappers |
| Registration | Explicit arrays in `<ctx>.module.ts` |
| Validation | class-validator on **DTOs only**; commands/queries are plain constructor bags; domain VOs re-validate rules that must survive outside HTTP |

Read/write split is **logical only**: query handlers read the same Prisma-backed tables. No read replicas, no denormalised projections (see §1).

---

# 6. Port & Adapter Inventory

## 6.1 Inbound (cross-context)

| Port | Owner | Consumers (examples) |
|------|-------|----------------------|
| `IdentityFacadePort` | identity | care-coordination, care-messaging, operations |
| `ClientRecordsFacadePort` | client-patient-records | pharmacy-authorisation, commerce (pet claim) |
| `CommerceFacadePort` | commerce | pharmacy-authorisation (order context); operations (dashboard + low-stock scan) |
| `PharmacyFacadePort` | pharmacy-authorisation | commerce (Rx status gate); operations (dashboard + SLA scan) |
| `CareCoordinationFacadePort` | care-coordination | operations (dashboard reads) |
| `CareMessagingFacadePort` | care-messaging | operations (handoff counts) |
| `PublishingFacadePort` | publishing | operations (newsletter counts) |
| `NotificationsFacadePort` | notifications | all contexts raising alerts; operations (failure counts + dead-letter retry) |

Wiring: consumer module binds `{ provide: X_FACADE_PORT, useClass: XFacadeInProcessAdapter }` where the adapter delegates to the owning context's facade. Ports live in the **consumer's** `application/ports/` or the owner's `application/facades/` as abstract classes; string tokens for multi-implementation cases, abstract classes for single-impl.

## 6.2 Outbound (external systems)

| Port | Adapters | Notes |
|------|----------|-------|
| `PaymentGatewayPort` | stripe/paystack-class adapter + router | ADR-0007; no card data; idempotent webhooks |
| `MessagingProviderPort` | Telegram (first); WhatsApp (future) adapter | ADR-0017; forum topics, staff bridging, signature verification |
| `EmailPort` | Nodemailer SMTP adapter (Notifications-owned) | ADR-0013; strict templates, queued retries, failures alert and never fail requests |
| `ObjectStoragePort` | SeaweedFS S3 adapter | ADR-0016 (supersedes ADR-0009); signed direct uploads, no file bytes through API |
| `IntegrationEventPublisher` | in-process adapter over `EventBus` | shared kernel port |

External-system ports are **owned where they are used** (e.g. `PaymentGatewayPort` in commerce, `EmailPort` in notifications) unless genuinely shared (`IntegrationEventPublisher`).

## 6.3 Operations internals (M10)

Operations is a leaf consumer: it imports the public facade ports above and is
the only writer of `operations.alerts`. Alert state has one write path,
`AlertService.raise` (dedupe-aware insert-or-repeat with the `AlertRaised`
outbox row in the same transaction). Every event-driven producer is an
`@EventsHandler` in Operations; monitoring scans (`pharmacy-sla-scan`,
`low-stock-scan`) run on the pg-boss scheduler and call the same service.

`DashboardService` assembles facade reads and caches the response under
`ops:dashboard:v1` for `OPS_DASHBOARD_CACHE_SECONDS`, returning
`meta.cached`. The shared inbox lives in Care Messaging (it owns the messaging
schema): REST and Telegram both call `ClaimHandoffHandler`,
`ReleaseHandoffHandler`, `CloseHandoffHandler`, `SendStaffMessageHandler`, and
`AddInboxNoteHandler`, so the two surfaces cannot diverge. Claim is a single
conditional `UPDATE`; the loser receives `409 HANDOFF_ALREADY_CLAIMED`.

---

# 7. Integration Events

- Event classes are past-tense PascalCase (`OrderPlaced`, `PrescriptionApproved`) with a stable `eventName` string (`'commerce.order.placed'`), one per entry in `domain-events.md`.
- Handlers publish **after** the database transaction commits — never inside it. Consumers are **idempotent** (at-least-once semantics; dedupe by event id + handler).
- Delivery: in-process `EventBus` via `IntegrationEventPublisher` port → explorer service subscribes `@IntegrationEventHandler` classes at bootstrap. No external broker (ADR Rule 7.4 gates any queue).
- Handler registration: explicit arrays in the consuming module, same as command handlers.
- Cross-schema propagation: events carry ids and snapshots, never database rows from another schema.

---

# 8. Persistence (Prisma, ADR-0015)

| Rule | Detail |
|------|--------|
| Schema namespaces | One `schema.prisma`, ten `schemas = [...]`, `@@schema` on every model matching the ownership matrix |
| Isolation | No Prisma `@relation` across schemas; cross-context references are plain string id columns |
| Repositories | The **only** place `prisma.*` appears inside a module; concrete `@Injectable` classes |
| Transactions | `prisma.$transaction` for any multi-write touching commerce or pharmacy state; Rx decision + audit rows share one transaction (ADR-0012) |
| Money | `numeric(10,2)` in the database; `Money` VO in code; never floats |
| IDs | DB generates UUIDs; API serialises prefixed opaque strings; never sequential integers |
| Migrations | `prisma migrate` output committed, reviewed, never edited after merge (`database/migrations.md`) |
| Idempotency store | `operations.idempotency_keys` table, added to `data-model/operations.md` when Commerce lands (Phase 3a) |

---

# 9. Cross-Cutting Behaviour (`shared/cross-cutting/`)

| Concern | Implementation |
|---------|----------------|
| Base path | `setGlobalPrefix('api/v1')` (Rule 5.1) |
| Validation | Global `ValidationPipe({ transform: true, whitelist: true, forbidNonWhitelisted: true })` |
| Success envelope | Interceptor → `{ data, meta: { requestId, timestamp, pagination? } }` |
| Error envelope | Exception filter → `{ error: { code, message, details[], requestId } }` with stable codes from `api-specification.md` (`VALIDATION_FAILED`, `STOCK_CHANGED`, `PRESCRIPTION_PENDING`, ...) |
| Request id | Generated per request, in logs + envelope; correlation for support |
| Auth | `AuthGuard` (JWT access token, ADR-0011) + `RolesGuard` + `@CurrentUser` / `@Requires` decorators; public routes opt out — public browsing and the emergency surface need no session |
| Idempotency | `Idempotency-Key` middleware on money-moving/record-creating POSTs; 24h replay window; conflict → `409 IDEMPOTENCY_CONFLICT` |
| Rate limiting | `@nestjs/throttler`: public reads 120 req/min/IP; forms 5/10min; auth 10/10min; webhooks exempt from limits but deduped |
| Pagination | Cursor-based for staff lists, offset for public reads; helper decorator |
| Swagger | OpenAPI export at `/docs`; CI diff against `openapi/` |
| Config | `@nestjs/config` with validated schema; no hardcoded URLs or secrets |

---

# 10. Import Boundaries

Enforced by lint (`eslint-plugin-boundaries` or `no-restricted-imports`) and review. These are the hard edges of ADR-0002.

1. **Cross-module imports of internals are forbidden.** `modules/commerce` may never import `modules/identity/domain/...` or any `presentation/`, `application/`, `infrastructure/` file of another context.
2. **Synchronous cross-context calls** go through the target's facade port (DI), never its classes.
3. **Asynchronous cross-context calls** go through integration events (§7), never direct handler-to-handler invocation.
4. **Controllers import only their own module's application layer** (commands, queries, DTOs, own facade) plus shared.
5. **Prisma appears only in `infrastructure/repositories/`** (module-owned) and `src/prisma/`.
6. **`shared/` never imports from `modules/`.** It is dependency-free infrastructure: kernel base classes, integration base types, cross-cutting.
7. **No cross-schema data reads.** A handler reads its own schema; anything else is a facade call or event.

Linter violations of 1, 5, and 6 fail CI.

---

# 11. Testing Strategy

| Level | Scope | Tools |
|-------|-------|-------|
| Unit | Aggregates and VOs (pure); handlers with mocked repositories/ports | Jest |
| Integration | Repositories + transactions against a real PostgreSQL (docker-compose.dev.yml) | Jest + test DB |
| End-to-end | HTTP journeys through the full stack | Jest + supertest |
| Contract | Generated Swagger vs `openapi/` | CI diff |

**Mandatory rejection-path tests:** every change to pharmacy, payments, or emergency-path code ships tests for what it must *refuse* (vet-only enforcement, `STOCK_CHANGED`, missing `Idempotency-Key`, Rx block on `paid`), not only the happy path. The Rx guardrail and checkout idempotency are the two named e2e critical paths.

---

# 12. Implementation Phases

| Phase | Scope | Exit criteria |
|-------|-------|---------------|
| **0 — Contract** (this document) | ADR-0015, `api-architecture.md`, guidelines/README updates | Docs committed; ADR-0004 superseded |
| **1 — Foundation** | `main.ts`, config, shared kernel + cross-cutting, Prisma + 10 namespaces + all 64 tables, dev compose in parent `infrastructure/` (postgres + seaweedfs), 10 module stubs with facade port stubs, eslint boundaries | `build`/`lint`/`test` green; health endpoint on `/api/v1`; fresh `migrate deploy` on empty DB |
| **2 — Public reads** | Identity (register/login/refresh/logout/me, JWT, Argon2id, roles) + Clinic Content (clinic, services, staff, hours reads) | Auth e2e green; public reads cacheable, no session required |
| **3a — Money path (core)** | Commerce catalog (all 7 product-type shapes: reads + admin CRUD), cart/quote/checkout for simple/variable/grouped/external/virtual, payments port + mock adapter, orders (ship/pickup), idempotency store; Rx items blocked at cart (`422 PRESCRIPTION_PENDING`) until Phase 5 | Store transacts end-to-end for general products; checkout idempotency e2e green; OpenAPI diff clean |
| **3b — Money path (composite & digital)** | Composite cart lines (slots, fixed/sum pricing, component stock), downloadable purchases (SeaweedFS signed URLs, digital fulfilment, grants on payment capture), subscriptions | Composite + digital e2e green |
| **4 — Care path** | Care Coordination (appointment requests, intake, signed uploads) + Client & Patient Records (clients, pets); form alerts route through Notifications | Intake upload flow; pet claim reachable from commerce |
| **5 — Pharmacy** | Pharmacy Authorisation (queue, decisions, audit, patient association); **lifts the 3a Rx block**; Rx orders release to `paid` | Rx guardrail e2e green; no path moves Rx orders to `paid` without Pharmacy events |
| **6a — Hybrid Messaging + AI** | Care Messaging (web chat widget, Socket.IO gateway, RAG AI bot, emergency/private-data classifiers, per-session seq, rate limits, daily spend caps), AI Assistant (`ai_kb` pgvector schema with least-privilege role, LLM + embedding ports (OpenAI first), admin document ingestion with PII scan + human approval, in-process embedding worker) | Widget streams live; safety classifiers prevent LLM calls for emergency/private-data; `seq` replay after reconnect; ingestion idempotent; OpenAPI diff clean |
| **6b — Telegram Handoff** | Telegram provider adapter behind `MessagingProviderPort` (forum topics, staff bridging, /claim /close /note commands), webhook controller (`update_id` dedupe, `X-Telegram-Bot-Api-Secret-Token` validation), handoff session 24 h replay window | Telegram reply reaches web chat within 5 s; reconnect replays handoff messages; expired frame after 24 h |
| **7 — Content path** | Publishing (articles, categories, newsletter) | Public blog reads + newsletter subscribe |
| **8–10 — Platform, notifications, operations** | Durable jobs/outbox, audit, email deliveries, alert state + live dashboard + provider-neutral shared inbox; Operations reads only through facade ports and owns `operations.alerts` | Alerts dedupe/ack/resolve; dashboard cache; concurrent claim race; Telegram and REST persistence parity |

Each phase ends with docs-as-contract discipline: behaviour change ⇒ spec update in the same PR (`engineering-guidelines.md`).

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `architectural-decision-record.md` | ADR-0002, ADR-0003, ADR-0006, ADR-0015 — the decisions this shapes |
| `bounded-context.md` | The ten contexts and their integration patterns |
| `strategic-architecture/06-architecture-rules.md` | MUST rules enforced by this contract |
| `strategic-architecture/04-ownership-matrix.md` | Schema ownership per context |
| `api-specification.md` | Envelopes, error codes, idempotency, pagination details |
| `domain-events.md` | Event catalogue (one publisher each) |
| `data-model/` | Tables behind each repository |
| `database/migrations.md` | Migration rules for `prisma migrate` output |
| `engineering-guidelines.md` | Daily practice, review checklist |
| `openapi/` | CI contract for the Swagger export |

---

# Acceptance Criteria

- `ruby-veterinary-api` source tree matches §2 and every context module matches §3 or is an explicit stub
- Exactly one facade pair per context; no cross-module import violates §10 (lint-enforced)
- Aggregates exist only from the §4.2 inventory; no unused aggregate classes are merged
- Repositories are the only `prisma.*` importers; Rx decision + audit share one transaction
- Controllers contain no business logic; every route has Swagger annotations
- The two named e2e critical paths (Rx guardrail, checkout idempotency) have rejection-path tests

---

# M11 Commerce Architecture

## Payment boundary

`PaymentGatewayPort` is the only provider boundary (`commerce/infrastructure/payment`):

- `MockPaymentGateway` — deterministic dev/test adapter; generic
  `X-Provider-Signature` HMAC-SHA256; refused in production by config validation.
- `PaystackGateway` — hosted checkout, `x-paystack-signature` HMAC-SHA512,
  minor-unit amounts, refunds, stored-method charges, timeout mapping.
- Selection is config-driven in `CommerceModule` (`PAYMENT_PROVIDER`).
- Webhooks are verified and normalised by the adapter; the controller never
  parses provider JSON, and the domain never branches on provider specifics.
- `PaymentSessionService` centralises guarded hosted-session issuance and the
  `OrderPaymentLinkIssued` event for Rx approval and retries.

## Commerce jobs (pg-boss)

| Job | Cadence | Purpose |
|---|---|---|
| `operations.commerce.subscriptions.renew` | `SUBSCRIPTIONS_RENEWAL_CRON` | Stored-method renewals + dunning |
| `operations.commerce.rx-decision-expiry` | hourly | Cancel undecided requests past window |
| `operations.commerce.order-payment-expiry` | every 15 min | Fail/cancel expired unpaid orders |
| `operations.commerce.payment-reconciliation` | hourly | Settle missed webhooks; retry missing sessions |

All jobs use `JobsPort`, are idempotent/conditional, and expose a public
`scan()` so e2e (jobs disabled) can drive them directly.

## Context edges

- Commerce → Pharmacy (`PharmacyFacadePort`): hold placement, approval state,
  decision-expiry housekeeping.
- Commerce → Identity (`IdentityFacadePort`): owner email for hosted checkout
  and renewals, plus customer display in admin reads.
- Notifications consumes M11 commerce events (no direct calls) and renders
  `order-*`, `download-ready`, and `subscription-*` templates.
- Operations consumes `PaymentFailed`, `PaymentWebhookRejected` (including
  `amount_mismatch`), `PaymentReconciliationMismatch`, and
  `SubscriptionRenewalFailed` through its existing alert path.

## Staff APIs

- `GET /admin/orders`, `GET /admin/orders/{id}` — `orders:read`.
- `POST /admin/orders/{id}/cancel`, `POST /admin/orders/{id}/refunds` —
  `orders:write`, audited, refund idempotent via `Idempotency-Key`.
- `GET /admin/fulfilments`, `POST /admin/fulfilments/{id}/transitions` —
  `orders:read` / `orders:write`, method-specific state machine with an
  append-only event row per transition.
- Owner prescription response: `POST /prescriptions/{id}/responses`
  (authenticated owner only; the class-level `rx:review` gate is overridden and
  ownership + `queried` state are enforced in the handler).

---

# M12 Catalog Onboarding Architecture

## Repositories and services

- `ProductRepository` owns the product aggregate: admin list/detail, variants,
  option definitions, composite slots/options, grouped members, download files,
  and publish status updates.
- `CategoryRepository` owns the guarded category tree (cycles, delete/reassign).
- `StockRepository` owns the locked stock adjustment transaction and ledger
  reads; `stock-ledger.ts` appends movements from capture/refund paths.
- `ProductMediaRepository` owns product media and primary-image uniqueness.
- `CatalogFacetRepository` owns typed facet definitions and product links.
- `SellabilityService` is the single checklist evaluator used by publish,
  admin detail/list blocker counts, and the read-only debt report.

## Media boundary

M12 stores product images in `commerce.product_media` and uses the shared
`ObjectStoragePort` for presign/HEAD/download URLs. Commerce never reads the
`publishing` schema. M13 introduces the shared media library and migrates these
rows by preserving object keys; no object is re-uploaded.

## Workflow

- `catalog_status` (`draft|in_review|published|archived`) is the workflow source
  of truth; `published` stays the public-read switch and is synchronised.
- `catalog:publish` gates publish/unpublish/archive; `catalog:restore` gates
  restore. Both are permissions, not role checks.
- The checklist runs only on publish/re-publish transitions. Routine edits to a
  published product use field-level validation only; the sellability report
  exposes any resulting gaps without hiding live products.
- Every catalog write is audited; stock adjustments and publish/archive/restore
  use explicit `@Audited` actions.

## Cart availability

Quote/checkout re-check product `published` and variant `active` (including
composite components). Unavailable lines answer `409 ITEM_UNAVAILABLE` / a
`checkoutBlockers` entry, while the cart line is preserved for the client to
remove.

## Contract

All M12 routes are registered in `OPERATION_CONTRACTS` with response models,
exported through the generated OpenAPI, baseline-checked, synced to the docs
repo, and Spectral-linted in CI.

---

# Guiding Principle

> **Frameworks are borrowed; boundaries are owned. A module that needs a new edge gets a facade or an event — never an import.**

---

## M13 — Storage, token versions, and cache invalidation

### Storage
`ObjectStoragePort` adds `headObject`, `getObject`, `putObject`, and
`deleteObject`. `S3_BUCKET` comes from `S3Config` (no hardcoded bucket). The
adapter remains S3-shaped and image-agnostic.

Shared pure helpers in `src/shared/storage/image-inspection.ts`:
`generateMediaKey`, `inspectImage` (magic bytes + `sharp` + SHA-256), 
`planRenditions`, `generateRenditions`, `confirmStoredMedia`, and
`deleteStoredMedia`. They contain no DI state and know nothing about owners.

Each owner exposes request-upload/confirm/update/remove endpoints and owns its
cleanup job. A confirm is mandatory because a presigned PUT cannot enforce size
or content type.

### Token version
`shared/auth/token-version.store.ts` defines `TokenVersionStore`. The default
`PrismaTokenVersionStore` keeps an in-process `Map<userId, version>` with a 45s
TTL, invalidates immediately on a bump, reads only `token_version`/`status` on
a miss, and fails closed. `AuthGuard` checks the `ver` claim against it.
`IdentityAccessModule` is `@Global` so shared auth can inject the store without a
shared → identity import. A Redis implementation can replace it later.

### Cache
`CachePort.deleteByPrefix(prefix)` supports M13 content invalidation. Admin
content writes clear `content:` entries; public reads keep their HTTP
`Cache-Control` headers.
