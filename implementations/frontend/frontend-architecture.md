# ruby-veterinary Frontend Architecture

> **ruby-veterinary Documentation**
>
> **Document:** Frontend Architecture
>
> **Version:** 1.0.0
>
> **Status:** Implemented (Phase 0 Foundation, Phase 1 Public Site and Auth, Phase 2 Account, Phase 3 Commerce, Phase 4 Care, Phase 5 Staff Operations, and Phase 6 Staff Clinical, Catalog and Content)
>
> **Owner:** Frontend / Platform
>
> **Classification:** Architecture
>
> **Last updated:** 2026-12-30

---

## 1. Purpose and scope

This document describes the architecture of `ruby-veterinary-web-frontend` as
established by Phase 0 (Foundation) of the
[Frontend Development Plan](./frontend-development-plan.md). It covers the
runtime topology, feature boundaries, BFF pipeline, session model, security
headers, configuration, and verification gates that later phases build on.

The stack is Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4,
shadcn/ui, TanStack Query, TanStack Table, Zod, and React Hook Form.

---

## 2. Runtime topology

```text
Browser
  ├─ HTML/RSC + static assets ──────────────► Next.js app (ruby-veterinary-web-frontend)
  ├─ JSON calls to same-origin /api/... ────► Next.js route handlers (BFF)
  │                                              └─ server-to-server TLS ─► Nest API
  ├─ presigned upload/download ─────────────► S3-compatible storage
  ├─ public media ──────────────────────────► storage / media origins
  └─ chat Socket.IO ────────────────────────► Nest API (existing rv_chat_session cookie)
```

- The browser never receives Nest API access or refresh tokens.
- All JSON API traffic goes through Next.js route handlers. There are no Server
  Actions and no feature `actions/` folders.
- Direct browser egress is limited to presigned uploads/downloads, public
  media, and the chat Socket.IO connection.
- The Nest API remains the authorization authority. Cached roles and
  permissions in the BFF session drive navigation and route guards only; every
  BFF handler and upstream call still authorizes on its own.

---

## 3. Repository structure and boundaries

```text
contracts/openapi.json                 # vendored canonical API spec
src/
  app/
    layout.tsx                         # html, fonts, globals, providers only
    global-error.tsx                   # replaces root layout; static emergency phone
    not-found.tsx
    proxy.ts                           # two-tier CSP + security headers; no auth logic
    api/                               # thin re-exports of feature BFF handlers
    (site)/ (auth)/ (account)/ (commerce)/ (staff)/ # route groups and shells
    _components/                       # owner/auth/staff shells
  features/
    auth/ cart/ checkout/ catalog/ orders/ account/ care/ chat/ ...
      api/{schemas,client}.ts          # isomorphic Zod + browser caller
      api/server/*                     # server-only upstream, handler, page guards
      hooks/ components/ types/
      index.ts                         # client-safe public API
      server.ts                        # server-only public API ("server-only")
    chat/                              # client-only feature (no server.ts):
      api/{chat-client,types}.ts       # direct browser API/Socket.IO client
      config.ts components/{chat-mount,chat-widget}.tsx
      index.ts                         # client-safe public API
  shared/
    api/                               # browser client, errors, query client, BFF core
    components/ui/                     # shadcn primitives
    components/clinic/                 # EmergencyCallBar, ClinicHoursChip, StatePanel,
                                       # page-state primitives (loading/empty/error/not-found)
    config/ lib/ providers/ utils/
  types/api/openapi.d.ts               # generated and committed
  types/env.d.ts
```

### Boundary rules

Enforced by `dependency-cruiser` (`pnpm boundaries`) and ESLint:

- Features are imported only through `index.ts` (client-safe) or `server.ts`
  (server-only). Deep imports are rejected.
- Client-safe feature modules must not import server-only modules.
- `shared/` never imports `features/`; features never import `src/app/`.
- Circular dependencies, including feature-level cycles, are errors.
- `src/app/api/**/route.ts` re-exports feature server entries only.
- Shared client-safe modules must not import server-only modules.

`server-only` is used on server entries and BFF core modules so accidental
client imports fail at build time.

---

## 4. BFF request pipeline

`createBffHandler` in `src/shared/api/server/bff-handler.ts` wraps every BFF
route handler with a single pipeline:

1. Resolve or generate the request ID (`X-Request-Id`).
2. Resolve dynamic route params.
3. Validate CSRF for unsafe methods (`Origin` / `Sec-Fetch-Site` against the
   configured allowlist; `SameSite=Lax` cookie).
4. Parse and validate the JSON body with the route's Zod schema.
5. Resolve the opaque session cookie and load/refresh the session record.
6. Enforce the configured guard (`public`, `optional`, `session`, `client`,
   `staff` with optional permission).
7. Run the feature handler.
8. Return a `Cache-Control: no-store` response with `X-Request-Id`.

### Envelopes

Success:

```json
{ "data": {}, "meta": { "requestId": "..." } }
```

Error:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": [],
    "requestId": "..."
  }
}
```

- `AppError` is the single error shape across BFF and client. Callers branch on
  `code`, never `message`.
- `401` responses clear the session cookie. Protected BFF handlers normalise
  upstream 401s to `401 SESSION_EXPIRED` and delete the local session record.
- `Retry-After` is propagated on throttled/retryable errors.
- Upstream Nest envelopes are unwrapped by `upstreamRequest`; upstream errors
  are mapped into the same `AppError` shape.
- The upstream client forwards only the validated client IP as a single
  `X-Forwarded-For` value and propagates `X-Request-Id`.

### Client IP and CSRF

- `resolveClientIp` accepts only the right-most validated entry of the
  configured trusted-proxy header (`TRUSTED_CLIENT_IP_HEADER`, default
  `x-forwarded-for`). Browser-supplied left-most entries are ignored.
- `validateCsrf` rejects unsafe methods when neither `Origin` nor
  `Sec-Fetch-Site` is present, when `Origin` is not in the allowlist, or when
  `Sec-Fetch-Site: cross-site` is sent.

---

## 5. Session model

- Cookie: `__Host-rv_session` in production, `rv_session` in development.
  Attributes: `HttpOnly; Secure` (production); `SameSite=Lax; Path=/`.
- Session ID: 256-bit opaque random value. Redis keys use the SHA-256 hash of
  the session ID (`<prefix><sha256>`), never the raw cookie value.
- Store: `RedisSessionStore` in production (`SESSION_REDIS_URL` required);
  `MemorySessionStore` for development and tests only.
- Record: safe user profile, roles, permissions, access/refresh expiry
  timestamps, and AES-256-GCM sealed access/refresh tokens. The encryption key
  comes from `SESSION_ENCRYPTION_KEY` (required in production).
- TTL: 30 days by default (`SESSION_TTL_SECONDS`), refreshed on token rotation.
- Refresh: when the access token expires within 60 seconds (or on explicit
  `/api/auth/refresh`), the service acquires a per-session Redis lock
  (`SET NX PX`) and the winner calls Nest `/auth/refresh` and rewrites the
  record. Waiters poll briefly and re-read the updated record.
  - Lock timeout returns retryable `503 SESSION_REFRESH_BUSY`.
  - Invalid refresh (`401`/`403` from Nest) deletes the record and returns
    `401 SESSION_EXPIRED`.
  - Transient upstream outages retain the record and return a retryable error.
- Logout: best-effort Nest logout, delete the Redis record, clear the cookie.
- Auth BFF routes: `/api/auth/login`, `/api/auth/logout`, `/api/auth/session`,
  `/api/auth/refresh`. Phase 5 adds staff-only
  `/api/auth/staff/login` (rejects non-staff accounts and clears any upstream
  session) and public `/api/auth/staff/accept-invitation` (token/password
  validation, staff-kind check, fresh opaque session). `/api/auth/session`
  returns `{ authenticated: false, user: null }` rather than `401` so public
  pages stay static.
- Stale/revoked sessions: server page guards distinguish a missing cookie from
  an invalid session and redirect to login with `reason=session-expired`.
  Server-rendered loaders that receive an API 401 remove the local session and
  redirect with the same reason. Client `apiFetch` calls dispatch a single
  session-expired event; `SessionExpiryRedirect` clears non-auth queries and
  redirects to login preserving the current path as a validated `returnTo`.

---

## 6. Route groups, shells, and rendering

- `(site)`: owner-facing public shell with static emergency header, clinic
  hours, account menu client island, cart indicator and lazily-imported cart
  drawer island, and `ChatMount` from `features/chat`. Store routes live here
  and use public upstream data caching (`revalidate: 60`) with URL-driven query
  filters. Public route groups intentionally avoid a streaming `loading.tsx`
  fallback so content paints without a delayed-LCP skeleton; `not-found.tsx` and
  `error.tsx` remain shell-preserving.
- `(auth)`: minimal auth shell with emergency contact information.
- `(account)`: owner shell with responsive account navigation only; each
  account/orders page calls `requireClientPage` with its exact path so
  `returnTo` survives login redirects. Phase 4's `/intake/status` also lives
  under `(account)` so the signed-in owner-scoped status page preserves `?id=`
  in its login `returnTo`. Public
  `/account/deletion-requested` lives under `(site)` outside the guarded layout.
- `(commerce)`: dynamic owner shell for `/cart`, `/checkout` and
  `/checkout/return`; pages guard themselves with `requireClientPage`, and the
  return page preserves `reference`/`trxref` in its login `returnTo`.
- `(staff)`: staff login (`/staff/login`) outside the protected group; protected
  staff routes under `/staff/(protected)` with the staff guard and a
  permission-filtered shell/navigation. `/staff` is an adaptive landing for all
  staff roles (dashboard only with `ops:read`), and restricted direct URLs
  redirect to `/staff/denied`. Public staff invitation acceptance
  (`/accept-invitation`) lives under `(auth)`.
- Root layout contains only `<html>`, fonts, global CSS, and providers. It never
  reads cookies, so public pages remain static/ISR (`revalidate: 60`).
- Authenticated pages are dynamic and guarded server-side; layout guards are
  for chrome only.

---

## 7. CSP and security headers

`src/proxy.ts` applies two CSP tiers and security headers. It makes no
authentication or authorization decisions.

- Static public routes: strict source allowlists with
  `script-src 'self' 'unsafe-inline'` so pre-rendered documents work without a
  per-request nonce.
- Dynamic authenticated routes (`/account/**`, `/cart/**`, `/checkout/**`,
  `/orders/**`, `/intake/status`, `/staff/**` except `/staff/login`):
  per-request nonce + `'strict-dynamic'`, forwarded via request headers so
  Next.js stamps framework scripts.
- `connect-src`, `img-src`, and `media-src` allow only configured API,
  websocket, storage, and media origins.
- Additional headers: `X-Content-Type-Options: nosniff`,
  `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`,
  `Permissions-Policy`, and HSTS in production.

---

## 8. Configuration

- Public browser-visible config is validated by `getPublicEnv()` and uses only
  `NEXT_PUBLIC_*` values. No API secrets or tokens are exposed this way.
- Server-only config is validated lazily by `getServerEnv()` so `next build`
  succeeds without secrets. Production requires `SESSION_ENCRYPTION_KEY` and
  `SESSION_REDIS_URL`.
- `.env.example` documents public config, internal API URL, app origin, Redis,
  session encryption key, session timing, upstream timeout, trusted client IP
  header, and CSP allowlist origins.
- The BFF forwards the validated client IP to the Nest API. The API must run
  with `TRUST_PROXY=true` behind the BFF so Express trusts exactly one proxy hop
  and derives `req.ip` from the right-most `X-Forwarded-For` entry.

---

## 9. API contract and types

- `contracts/openapi.json` is the vendored canonical API spec.
- `src/types/api/openapi.d.ts` is generated with `openapi-typescript` and
  committed.
- `pnpm contract:sync` refreshes the vendored spec and generated types.
- `pnpm contract:check` fails if generated types drift from the vendored spec.
- CI also fails if the vendored spec drifts from
  `ruby-veterinary-docs/openapi/openapi.json`.
- Zod is used at BFF and form boundaries only; OpenAPI types describe the
  upstream contract.

---

## 10. Testing and CI

- Vitest + React Testing Library + MSW v3 cover session crypto/store/service,
  CSRF, errors, guards, request ID, client IP, safe redirect, clinic hours,
  CSP/security, auth schemas, `apiFetch`, auth BFF handlers, and clinic
  components.
- `pnpm lint`, `pnpm boundaries`, `pnpm contract:check`, `pnpm typecheck`,
  `pnpm test`, and `pnpm build` are the Phase 0 gates.
- Root CI (`.github/workflows/ci.yml`) runs a `frontend` job with install,
  vendored-spec drift check, lint, boundaries, contract check, typecheck, tests,
  and production build.
- Playwright and axe cover the public/auth flow (Phase 1), the account area
  (Phase 2), the commerce journey (Phase 3), the care journey (Phase 4:
  appointments, signed-in direct-to-storage intake upload, draft handoff and
  intake status edge states), staff operations (Phase 5:
  `e2e/staff-operations.spec.ts` for staff permission denial/adaptive landing,
  the seeded shared-inbox claim/reply/note/release/close flow, and the
  invitation invalid-link state), and staff clinical/catalog/content (Phase 6:
  `e2e/staff-clinical.spec.ts` for veterinarian prescription approval with
  refreshed audit history plus manager/veterinarian permission smokes) against
  the real local API stack in the root `frontend-e2e` CI job (mock payment
  provider + signed webhook + SeaweedFS storage origin). The CI seed step sets
  `CORS_ORIGINS` so SeaweedFS applies bucket-level CORS for browser uploads
  before the API starts and seeds the idempotent `e2e-inbox-fixture` and the
  pending `seed:e2e-rx-fixture`. Re-run `pnpm db:seed` in `ruby-veterinary-api`
  to reset those fixtures locally after a run; re-seeding never mutates the
  append-only pharmacy decision/audit tables and creates a fresh pending Rx
  fixture request when the previous one was decided.
- Phase 7 adds `e2e/accessibility.spec.ts` (full axe route matrix, keyboard,
  dialog focus trap/Escape/restore, 320 px/200% reflow, reduced motion),
  `e2e/ui-states.spec.ts`, `e2e/staff-content.spec.ts`, and the chat-enabled
  production-build `e2e/chat.spec.ts` (`pnpm test:e2e:chat`). The E2E job now
  builds the production frontend and runs Playwright against `next start` with
  a separate chat-enabled rebuild, and the blocking `frontend-lighthouse` job
  enforces mobile budgets; see §10.7 and the Phase 7 summary.

---

## 10.1 Phase 1 public content and forms

- Public content features: `clinic-content` (clinic contact/hours, services,
  team profiles by API slug, care documents) and `publishing` (articles,
  categories, tags, newsletter). `care` owns appointment requests (used on the
  contact page). `auth` owns all auth BFF routes and forms.
- Server components call the Nest API directly via the cookie-free public
  upstream helper with `revalidate: 60` at the data layer, while the shell
  falls back to static env clinic details when the API is unavailable.
- Public form submissions (newsletter subscribe, appointment requests) go
  through same-origin BFF routes with CSRF and Zod validation. Appointment
  requests generate an `Idempotency-Key` per form intent and forward only the
  validated client IP.
- Care document downloads go through `GET /api/documents/[id]/download` on the
  BFF, which resolves the short-lived signed storage URL and redirects directly
  to storage.
- Team profiles use API-owned slugs (`GET /staff/{slug}`); articles preserve
  API historical-slug redirects as canonical frontend redirects; JSON-LD is
  emitted for clinic, team `Person` and article `BlogPosting` metadata.

---

## 10.2 Phase 2 account

- `account` owns the account dashboard, read-only pets, subscriptions, security
  panels, account navigation and its BFF routes (`/api/account/data-export`,
  `/api/account/deletion-request`, `/api/account/subscriptions/[id]`).
  `orders` owns the Phase 2 read-only `/orders` history entry point and status
  badges; detailed orders, downloads and signed URLs remain Phase 3.
- Unsupported features are not faked: pets are read-only from `GET /pets`,
  subscriptions support only pause/resume/cancel via
  `PATCH /subscriptions/{id}` (raw UUID `petId` is normalised against
  `pet_<uuid>` pet ids), and name/phone changes route to the clinic because no
  profile-update endpoint exists.
- Dashboard cards derive only from loaded API responses and degrade per section
  to an unavailable state; no counts or activity are fabricated.
- Account deletion uses an acknowledgement confirmation dialog, the BFF deletes
  the local session and clears the cookie, and the client redirects to public
  `/account/deletion-requested`.
- See [Phase 2 - Account Implementation Plan](./phase-2-account.md).

---

## 10.3 Phase 3 commerce

- `catalog` owns public store/category/PDP loaders (public `upstreamRequest`
  with media resolution through `GET /media/{id}` and placeholder fallbacks),
  URL filter slug -> API facet value mapping, cards that link to PDP only, and
  all product shapes (simple, variable, grouped, external, composite with
  min/max slot validation and derived Rx option state, virtual/downloadable,
  Rx). `ProductDetailView` composes `AddToCartPanel` from `cart` so add-to-cart
  remains PDP-only.
- `cart` owns BFF routes `/api/cart` and `/api/cart/items` (client session,
  CSRF, Zod, `itemId` validation), TanStack Query hooks/mutations, the lazy
  owner-shell cart drawer/count island, cart page/lines, quantity stepper,
  Rx pet chip, composite bundle label and `STOCK_CHANGED`/stock refresh UX.
  Guest add-to-cart returns `UNAUTHENTICATED` (no session-expired event).
- `checkout` owns `POST /api/checkout/quote` and `POST /api/checkout`
  (idempotency key forwarded or generated), checkout page with fulfilment
  method, shipping address validation, live quote blockers, Rx hold notice,
  early/API email-verification notices, degraded payment panel, key rotation on
  conflicts/stock changes, hosted `paymentUrl` redirect and Rx navigation to
  order detail. `/checkout/return` resolves `reference`/`trxref` against the
  owner's recent orders and polls detail until paid/failed/Rx/timeout; no
  success is fabricated from the query string. Card data never touches the
  frontend; `safeHttpUrl` guards payment, tracking, external and signed download
  links.
- `orders` owns cursor-paginated `/api/orders` with pagination meta preserved,
  `/api/orders/[id]`, `/api/orders/[id]/downloads` and
  `/api/downloads/[grantId]/url` (CSRF), `/orders` load-more, `/orders/[id]`
  payment/Rx/items/fulfilment/download panels and auto-refill composition. The
  download panel calls the BFF for a short-lived signed URL then navigates via
  `shared/lib/navigation.ts`; `DOWNLOAD_NOT_AVAILABLE` shows plain copy + phone.
  `AutoRefillForm` from `account` provides consent-gated creation from paid
  orders with API error mapping; receipts/printing and one-click reorder remain
  deferred.
- `account` adds `GET /api/pets`, `POST /api/account/subscriptions` (Zod
  literal `consent: true`) and `AutoRefillForm`.
- Shared additions: `apiFetchEnvelope`/`upstreamRequestWithMeta` for pagination
  meta; session-expiry event only on `SESSION_EXPIRED`; `formatFileSize`,
  `safeHttpUrl`, `assignLocation`, pet-id prefix normalization and
  `QuantityStepper`. CSP storage/media origins are env-driven and covered by
  tests.
- Tests/CI: Vitest suites for catalog/cart/checkout/orders/account/shared and
  extended MSW commerce defaults; `e2e/commerce.spec.ts` covers catalog/axe,
  signed-out `returnTo`, purchase with intercepted hosted gateway + signed mock
  webhook + return polling, order detail/list, empty cart and unknown order;
  CI E2E env enables mock payments, webhook signing secret and storage/media
  origins. Subscription creation remains covered by non-E2E tests (documented
  E2E gap in the phase summary).
- See [Phase 3 - Commerce Implementation Plan](./phase-3-commerce.md).

---

## 10.4 Phase 4 care

- `care` owns the owner-facing care journey: `POST /api/appointment-requests`
  (enhanced confirmation copy; request received is not a confirmed booking and
  has no status link), `POST /api/clients/intake` (optional auth, CSRF, Zod
  `.strict()`, idempotency key), `GET /api/clients/intake/[id]/status` (client
  auth, owner-scoped), and `POST /api/uploads/sign` (client auth, CSRF, 10 MB
  cap, returned storage URL origin validated against configured storage
  origins). Route handlers under `src/app/api/**` remain thin re-exports.
- Routes: `/appointments` renders the shared appointment form with a "what
  happens next" sidebar; `/contact#appointment-request` retains the embedded
  form; `/intake` renders the three-step stepper (details -> medical history ->
  review, no pet step); `/intake/status` is a dynamic guarded page that
  preserves `?id=` across login. `OwnerShell` adds an Appointments nav link and
  `/team`/`/services/[slug]` booking CTAs point to `/appointments`.
- Intake uploads require sign-in: signed-out owners see a sign-in panel (no
  file input) and may submit anonymously without uploads; signed-in owners
  pre-validate PDF/JPEG 1 byte-10,485,760 bytes (max 8 files), call
  `/api/uploads/sign`, then XHR `PUT` directly to the presigned storage URL with
  only API-provided headers and `withCredentials = false`. Real progress,
  cancel, retry, remove and upload-success summary are shown; only 2xx PUTs
  enter `historyUploadIds`. No bytes proxy through the BFF/API.
- Draft handoff is a one-time tab-scoped `sessionStorage` record of form fields
  only (no files/URLs/tokens), saved on sign-in navigation and restored then
  cleared on return; there is no server save/resume or autosave claim.
- Status is signed-in owner-only: `int_<uuid>` shows the current API status
  (`received`, `in_review`, `accepted`, `rejected`; unknown values fall back to
  "call the clinic"), 404 renders one neutral not-found state, and `apt_`
  references explain appointment status is unavailable online with the clinic
  phone. No anonymous lookup, timeline/timestamps, account intake list, owner
  upload view/delete, pets step, preferred contact/how-heard, or preferred-vet
  selector is faked.
- Shared/config: `/intake/status` added to `isDynamicAuthenticatedPath`;
  `getStorageOrigins`/`isAllowedStorageUrl` enforce storage URL origins; CSP
  `connect-src` accepts configured `STORAGE_PUBLIC_ORIGIN`. `.env.example`
  documents the browser-reachable storage origin and its relationship to
  presigned URLs and CSP.
- Runtime hardening: the BFF session service singleton is anchored on
  `globalThis` (`Symbol.for("ruby-veterinary.session-service")`) so Next dev
  route handlers and server components compiled into separate module graphs
  share the same session store instance and do not raise false
  session-expired redirects. SeaweedFS 3.99 needs bucket-level CORS for object
  preflights/responses (the global origin setting covers only service routes);
  `prisma/seed.ts` applies `PutBucketCorsCommand` from `CORS_ORIGINS` after
  bucket creation.
- Tests/CI: Vitest/RTL/MSW cover care schemas/handlers/XHR upload helper,
  security origin validation, appointment idempotency, intake stepper/upload
  flows, draft restore and status edge states; `e2e/care.spec.ts` covers
  appointment confirmation/emergency/axe, signed-in real storage PUT + status
  check, signed-out draft handoff, and status gaps/redirects. API OpenAPI
  contract is unchanged; `prisma/seed.ts` and the root CI seed step carry the
  bucket-CORS configuration, and full Playwright stays within the API auth
  route throttle (22 tests total).
- See [Phase 4 - Care Implementation Plan](./phase-4-care.md).

---

## 10.5 Phase 5 staff operations

- Feature ownership:
  - `auth` owns staff login/invitation acceptance, staff page guards
    (`requireStaffPermissionPage`), and `/staff/denied` behavior.
  - `operations` owns adaptive `/staff`, dashboard, alerts, and audit trail.
  - `orders` owns staff order queue/detail/cancel/refund; `fulfilments` owns
    the fulfilment queue and transitions.
  - `clients` owns the client roster, client/pet forms, medical history, and
    primary-vet panels.
  - `care` owns triage additions (appointment requests, intake accept,
    uploads) alongside its existing owner-facing care flows.
  - `staff-accounts` owns account administration/invitations;
    `clinic-content` owns admin clinic hours/exceptions/contact editors.
  - `inbox` owns the shared conversation queue/thread and polling hooks.
  - `shared/config/permissions.ts` centralizes permission names;
    `shared/components/clinic/permission-denied-panel.tsx` renders denied
    states; `shared/hooks/use-async-data` and `shared/lib/query-validation`
    back feature loaders/schemas.
- Permissions are enforced twice: cached session permissions drive navigation
  and server-page guards, while every BFF handler independently requires the
  permission before calling the Nest API. Permission matrix: dashboard/alerts
  read/inbox read `ops:read`; alert mutations `ops:alerts`; audit `audit:read`;
  orders/fulfilments read `orders:read`, mutations `orders:write`; clients,
  pets, history, triage `care:write`; primary-vet `POST` is manager-only
  (`staff:admin` at BFF/UI; upstream remains `care:write`); staff accounts
  `staff:admin`; clinic settings read/write `content:write`, exception delete
  `content:delete`; inbox mutations `ops:inbox`.
- `/staff` lands every staff role without a denial; the dashboard is fetched
  only with `ops:read`, and other roles see permitted workspace links.
  Restricted direct URLs redirect to `/staff/denied`; `/staff/denied` links
  back to staff home.
- Inbox polling: visible-tab only (`document.visibilityState`), single-flight,
  5s interval, initial/detail message load via incremental `afterSeq` pages,
  dedupe/merge by `conversationSeq`, stop after close or unmount, skip ticks
  while a mutation is in flight, and inline conflict refresh on
  `HANDOFF_ALREADY_CLAIMED`. Closed conversations and read-only staff
  (`ops:read` without `ops:inbox`) cannot claim/reply/note/close.
- Refund idempotency: the browser generates one `Idempotency-Key` per refund
  intent, retains it for retries of identical input, rotates it on edit or a
  new attempt, and the BFF rejects missing/malformed keys before forwarding
  the header unchanged.
- Gaps are handled honestly rather than faked: triage inline panels use only
  list-row fields (no per-item GET exists); there is no appointment-create UI;
  staff accounts have no delete; invitations expose the API-returned
  `invitationUrl` as copy-only with no "emailed" claim; clinic settings reads
  require `content:write`; the primary-vet picker uses the manager-only staff
  accounts list; inbox refresh is polling (no realtime socket in this phase).
- Shared/API additions: BFF handler options for permission, CSRF, Zod body and
  success status; `jsonResponse`/`noContentResponse` envelope helpers; inline
  error helpers (`getErrorMessage`, `getFieldErrors`); seed-only API change
  `ruby-veterinary-api/prisma/seed.ts` adds the resettable
  `e2e-inbox-fixture` waiting handoff conversation with active session and
  baseline messages. No OpenAPI/controller change.
- Tests/CI: Vitest/MSW suites cover all Phase 5 schemas, handlers, permission
  gates, idempotency, and merge/polling behavior; RTL suites cover staff
  nav/home, invitation, inbox states, order refund key reuse/rotation, and
  denied panels. `e2e/staff-operations.spec.ts` covers veterinarian adaptive
  landing/permission denial and the manager inbox fixture claim -> reply ->
  internal note -> release -> claim -> close flow plus `/accept-invitation`
  invalid-link state. Run `pnpm db:seed` in `ruby-veterinary-api` locally to
  reset the fixture; CI seeds before E2E.
- See [Phase 5 - Staff Operations Implementation Plan](./phase-5-staff-operations.md).

---

## 10.6 Phase 6 staff clinical, catalog and content

- Feature ownership:
  - `prescriptions` owns the review queue, detail, veterinarian decision forms,
    browser idempotency intent helper, optional order/pet/history enrichment,
    audit trail panel, and `/api/staff/prescriptions*` BFF handlers/schemas.
  - `catalog-admin` owns product list/sellability report, create shell, product
    workspace (overview, variants/stock, options, media, structures, download
    files, facets), category and facet managers, and
    `/api/staff/catalog/**` BFF handlers/schemas.
  - `publishing-admin` owns staff articles, article images, status actions,
    redirects panel, article taxonomy, newsletter list/counts/CSV export, and
    `/api/staff/publishing/**` BFF handlers/schemas.
  - `clinic-content` extends its admin modules for services, staff
    profiles/photos, and documents/versions with `/api/staff/content/**` BFF
    handlers; `staff-accounts` adds the profile link/unlink editor calling the
    existing staff-accounts PATCH route and the staff-profiles BFF list.
  - `shared/config/permissions.ts` adds `rx:review`, `catalog:write`,
    `catalog:publish`, `catalog:restore`, and `content:publish`; staff navigation
    adds Clinical, Catalogue, and Content groups filtered from session
    permissions.
- Routes: `/staff/prescriptions`, `/staff/prescriptions/[id]`, `/staff/catalog`,
  `/staff/catalog/new`, `/staff/catalog/[id]`, `/staff/catalog/categories`,
  `/staff/catalog/facets`, `/staff/publishing`, `/staff/publishing/new`,
  `/staff/publishing/[id]`, `/staff/publishing/taxonomy`,
  `/staff/publishing/newsletter`, `/staff/content/services`,
  `/staff/content/services/[id]`, `/staff/content/staff-profiles`,
  `/staff/content/staff-profiles/[id]`, and `/staff/content/documents`. Each
  page calls `requireStaffPermissionPage` and passes sub-permissions
  (`catalog:publish`, `catalog:restore`, `content:publish`, `content:delete`,
  veterinarian role) into client components; BFF handlers re-check every
  permission independently before upstream calls.
- Prescription flow: `GET /api/staff/prescriptions` and
  `/api/staff/prescriptions/[id]/audit` preserve cursor metadata; decision BFF
  routes require CSRF, strict approve/reject/query bodies, and a validated
  non-empty `Idempotency-Key` forwarded unchanged. The browser reuses one
  Idempotency-Key for identical retries, rotates it on field/decision edits or
  new intents, refreshes detail and audit after success or state conflict, and
  maps `PRESCRIBER_REQUIRED`, `STATE_CONFLICT`, and `IDEMPOTENCY_CONFLICT`
  inline. Audit reads are explicit-refresh only; known actions are labelled and
  unknown actions render raw. Enrichment calls existing staff order/pet/history
  BFF routes only when the session holds the permission and omits failed or
  denied sections without blocking primary detail.
- Catalog/publishing/admin-content mutations never send status/published
  through create/update: lifecycle changes use dedicated routes under
  `catalog:publish`/`catalog:restore` and `content:publish`. Publish blockers
  and gate errors (`PRODUCT_NOT_SELLABLE`, `INVALID_CATALOG_TRANSITION`,
  `MEDIA_NOT_READY`, `MEDIA_ALT_TEXT_REQUIRED`, state conflicts) are rendered
  from API responses. Article PATCH rejects `status`; articles add
  archive/restore, and documents add publish/unpublish in the companion API.
  Article slug history is presented honestly from public
  `GET /articles/redirects` filtered to the current slug with an explicit gap
  note for non-published articles.
- Upload and CSV patterns: `shared/lib/signed-upload.ts` provides the generic
  XHR presigned-PUT helper (`putFileToSignedUrl`, progress, abort/error classes)
  used by care history uploads, catalog media/download files, article images,
  and clinic content images/documents. BFF handlers validate returned upload
  URLs with `isAllowedStorageUrl` and never expose tokens to the browser.
  Newsletter export is a raw BFF passthrough that verifies upstream
  `text/csv`, sets `Content-Disposition: attachment;
  filename="newsletter-subscribers.csv"` and `no-store`, and returns JSON
  error envelopes on failure; the client downloads a blob with a safe filename
  and never logs emails or CSV content.
- Companion API/OpenAPI and seed: the generated contract adds prescription audit,
  article archive/restore, document publish/unpublish, removes
  `status`/`published` from the hardened write DTOs, and was synced through
  `pnpm openapi:sync` and `pnpm contract:sync`/`contract:check`. The API seed
  owns the idempotent pending prescription fixture on a deterministic order
  without touching append-only pharmacy rows; re-running `pnpm db:seed` after
  an approval creates a fresh pending fixture request.
- Tests: Vitest/MSW unit suites cover schemas, BFF permission/CSRF/idempotency,
  upload URL validation, CSV passthrough/error mapping, redirect filtering,
  filename derivation, and staff profile-link validation; RTL suites cover
  role-filtered nav/home, prescription decision idempotency and audit labelling,
  enrichment omission, catalog status/blockers, publishing redirects and
  newsletter export, and clinic staff-profile picker modes. Playwright
  `e2e/staff-clinical.spec.ts` passed locally against the real API/seed (3
  tests) and re-seed verification created a fresh pending fixture request.
- See [Phase 6 - Staff Clinical, Catalog and Content Implementation Plan](./phase-6-staff-clinical-catalog-content.md).

---

## 10.7 Phase 7 chat refactor, UI states, accessibility and performance

- `features/chat` now owns chat (`api/chat-client.ts`, `api/types.ts`,
  `config.ts`, `components/chat-mount.tsx`, `components/chat-widget.tsx`,
  client-safe `index.ts`). The legacy `src/components/chat/*` and
  `src/lib/chat/*` paths were deleted; only `OwnerShell` imports `ChatMount`.
- The launcher is in the initial owner bundle. The widget/socket chunk is
  imported manually from the click handler (`import("./chat-widget")`) so it is
  absent from the initial script list; `POST /chat/session` and Socket.IO remain
  direct browser calls to the API with the API-set `rv_chat_session` cookie.
  The API CORS middleware now sends `Access-Control-Allow-Credentials: true`
  for allowlisted origins (gap fixed in Phase 7). No browser storage is used.
  Escape is handled globally while open and close/Escape return focus to the
  launcher.
- Shared page states live in `shared/components/clinic/page-state.tsx`
  (`LoadingState` + compact variant, `EmptyState`, `FilteredEmptyState`,
  `ErrorState`, `NotFoundState`). Route-group `loading.tsx`/`error.tsx`/
  `not-found.tsx` boundaries keep the active shell; `(site)` intentionally has
  no streaming `loading.tsx` (removed after Lighthouse LCP review). Error text
  is limited to `AppError`/`UserFacingError` messages with safe caller
  fallbacks.
- Accessibility fixes include controlled dialog/sheet focus restore,
  ConfirmDialog safe initial focus, visible disabled-button contrast, darker
  destructive/error token, `StatePanel` h1 support, heading-order and
  target-size corrections, dark-mode `dark:` variant support under OS
  preference, article-card layout fix, and product-status blocker refresh.
- API gaps fixed: product-category IDs are serialized as `pcat_<uuid>` in
  admin/public category trees (catalog create/publish E2E was blocked before);
  CORS credentials for the direct chat exception. No OpenAPI schema/endpoint or
  database migration changed. The external-product E2E assumption was corrected
  to respect the existing `externalUrl` create invariant and exercise the real
  `EXTERNAL_BUTTON_REQUIRED` sellability blocker.
- Performance changes: barrel `sideEffects` for tree-shaking, unused
  Toaster/Tooltip providers removed, plain public-env validation (no Zod),
  lightweight `NewsletterForm` validation, lazy cart drawer chunk, public link
  prefetch disabled, and article-card layout fix. Client care forms now use
  `features/care/api/validation.ts` (plain validators mirroring the
  authoritative BFF Zod schemas) so appointments/intake no longer ship the Zod
  runtime. `ProductDetailView` receives its markdown description as a
  server-rendered `ReactNode` slot from `(site)/store/[slug]/page.tsx`, removing
  react-markdown/remark/hast from the product client chunk. Final default build
  initial scripts referenced by HTML (sum of gzip chunks, including Next's
  39 KiB nomodule polyfill) measure: home 212 KiB, blog/blog-article 212 KiB,
  product detail 226 KiB, store 232 KiB, intake 238 KiB, appointments 239 KiB —
  down from ~534 KiB. The route-specific Zod chunk is absent from
  appointments/intake and the product markdown pipeline is absent from client
  chunks. Lighthouse runs 3 mobile samples per critical route against the
  production build and seeded API with budgets Performance ≥0.85,
  Accessibility = 1.0, CLS ≤0.1, LCP ≤2.5 s, TBT ≤200 ms; the script also checks
  initial scripts contain no chat widget/socket markers.
- Baseline/verification (local production build, seeded API): see Phase 7
  section 13 for the final recorded run. Accessibility automated axe matrix and
  keyboard/reflow/reduced-motion checks pass; manual NVDA/VoiceOver smoke is
  recorded as pending in `ui-ux/accessibility.md` (not claimed as executed).
  Local Lighthouse automated accessibility is 1.00 on all critical routes; the
  local performance/TBT run did not pass every budget under host CPU contention
  (recorded honestly in Phase 7 section 13), while the blocking CI job enforces
  3-run medians on a clean runner.
- See [Phase 7 - Chat Refactor and Polish Implementation Plan](./phase-7-chat-refactor-and-polish.md).

---

## 11. Chat feature and deferred work

- Chat lives in `features/chat` and is mounted only by the owner shell; the
  direct browser API/Socket.IO transport remains a documented exception to the
  BFF-only JSON rule alongside presigned storage URLs.
- WhatsApp adapter work remains out of scope; shared inbox and triage screens
  are channel-agnostic.
- Known Phase 6 deferred gaps remain the honest-UI items listed in Phase 7
  section 13 (no product/variant delete, stock-movement reversal, download-file
  verify/confirm, admin article slug history/cover picker, newsletter mutations/
  CSV preview, service/staff-profile restore, document per-item GET/filters,
  non-manager staff directory).
