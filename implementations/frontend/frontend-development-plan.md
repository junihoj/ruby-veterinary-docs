# ruby-veterinary Frontend Development Plan

> **Repository:** `ruby-veterinary-web-frontend`
> **Status:** Phases 0-7 implemented (Foundation, Public site and auth, Account, Commerce, Care, Staff operations, Staff clinical/catalog/content, Chat refactor and polish)
> **Date:** 2027-01-01
> **Stack:** Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, shadcn/ui, TanStack Query, TanStack Table, Zod, React Hook Form

---

## 1. Locked decisions

| Area | Decision |
|---|---|
| Data boundary | Full BFF. The browser never sees Nest API tokens. Next.js route handlers are the only BFF transport; **no Server Actions**; feature `actions/` folders are dropped. |
| Feature API ownership | Each feature owns `api/schemas.ts` (isomorphic Zod), `api/client.ts` (browser caller to `/api/...`), and `api/server/*` (`server-only` Nest client + BFF handler). `src/app/api/**/route.ts` is a thin re-export of the feature handler. |
| Feature entry points | `index.ts` is the client-safe public API. `server.ts` is the server-only public API, guarded by `import "server-only"`. No other file may be imported from outside the feature. |
| Session | Opaque session ID in an `HttpOnly; Secure; SameSite=Lax; Path=/` cookie. Session record in Redis. Per-session refresh lock. API tokens never leave the server. |
| Guards | Every protected page and every BFF handler calls `requireSession`, `requireClient`, or `requireStaff(permission)`. Layout guards are only for chrome. The Nest API remains the authorization authority. |
| Route groups | `(site)`, `(account)`, `(staff)`, `(auth)`. The root layout contains only `<html>`, fonts, global CSS and providers — it never calls `cookies()`. Owner shell and staff shell are separate. |
| Direct browser egress | Presigned uploads and downloads, public media, and the chat Socket.IO connection go browser → API/storage directly. All JSON API calls go through the BFF. |
| Feature dependencies | Features may import other features only through `index.ts` / `server.ts`, one-way, with no cycles. Any mutual dependency is a design error and is fixed by extracting to `shared/`, inverting with props/callbacks/slots, composing in `src/app`, merging features, or adding a lower feature both can depend on. `shared/` never imports features. Enforced by `dependency-cruiser` in lint/CI. |
| Design source of truth | `ui-ux/design-system.md` tokens win over Stitch screenshots. Stitch WebPs are a visual reference library. shadcn-generated components live in `shared/components/ui`; clinic patterns in `shared/components/clinic`; domain components in their feature; shells in `src/app/(group)/_components/`. |
| API contract types | Vendor `openapi.json` into `contracts/openapi.json`; generate and commit `src/types/api/openapi.d.ts` with `openapi-typescript`. Zod validates at BFF/form boundaries only. |
| CSP | Two tiers. Static public routes get strict source allowlists with `script-src 'self' 'unsafe-inline'`. Dynamic authenticated routes get per-request nonce + `'strict-dynamic'` via `proxy.ts`. |
| Delivery order | Foundation → public/emergency + auth → account → commerce → care → staff back office → chat refactor → polish. |
| Messaging | Shared inbox and triage are in scope, built channel-agnostic behind the existing adapter boundary (Telegram today). The WhatsApp adapter itself is not built; WhatsApp-era designs apply to the channel-agnostic screens. |

---

## 2. Target structure

```text
contracts/
  openapi.json                    # vendored canonical API spec

src/
  app/
    layout.tsx                    # html, fonts, globals only — no cookies()
    global-error.tsx              # replaces root layout; inlines static emergency phone
    not-found.tsx
    proxy.ts                      # CSP tiers, security headers; no auth decisions
    api/
      health/route.ts             # container healthcheck
      auth/{login,logout,session,refresh}/route.ts
      ...                         # one-line re-exports of feature BFF handlers
    (site)/
      layout.tsx                  # owner shell
      _components/                # composes shared EmergencyCallBar + auth menu + chat
      page.tsx
      services/ team/ contact/ blog/ newsletter/ privacy/ store/
    (auth)/
      layout.tsx                  # emergency header + minimal form shell
      login/ register/ forgot-password/ reset-password/ verify-email/
    (account)/
      layout.tsx                  # session guard + owner shell
      account/ account/pets/ account/subscriptions/
      cart/ checkout/ checkout/return/ orders/
    (staff)/
      staff/login/page.tsx        # minimal shell, no guard
      staff/(protected)/
        layout.tsx                # staff guard + staff shell
        staff/...                 # see route map
  features/
    auth/ cart/ checkout/ orders/ catalog/ account/ care/ publishing/
    staff-ops/ staff-clinical/ chat/ clinic-content/ ...
      api/
        schemas.ts                # shared Zod schemas
        client.ts                 # browser fetch wrapper for /api/...
        server/upstream.ts        # server-only Nest client, bearer, envelope, timeout
        server/handler.ts         # server-only BFF handler
      components/
      hooks/
      types/
      index.ts                    # client-safe public API
      server.ts                   # server-only public API
  shared/
    api/                          # BFF fetch helper, AppError, QueryClient factory
    components/
      ui/                         # shadcn-generated, token-themed
      clinic/                     # EmergencyCallBar, ClinicHoursChip, StatePanel, DataTable
    hooks/
    lib/
    utils/
    config/                       # validated env, query keys conventions
  types/
    api/openapi.d.ts              # generated, committed
    env.d.ts
```

Staff URL paths are `/staff/...`. Client account URLs are `/account/...`. The staff login lives outside the protected group so the guard does not wrap it.

---

## 3. Request paths

### 3.1 Public content

- Server components call the Nest API directly with no cookie and `next: { revalidate: 60 }`, aligned with the API's public `Cache-Control: public, max-age=60`.
- Marketing, services, team, blog, newsletter, privacy and the static store shell are static/ISR and edge-cacheable.
- Emergency phone, hours and address are static markup in the owner shell. The account menu is a client island that calls `/api/auth/session`, so public pages never become dynamic.
- If a public page fails to build or revalidate, Next serves the last good copy where available; runtime API errors render the degraded fallback, never a blank page.

### 3.2 Authenticated data

```text
client component
  → TanStack Query (queryFn / mutationFn)
  → same-origin /api/... route handler
  → feature server/handler.ts
       Zod input → CSRF check → requireSession/requireStaff
       → feature server/upstream.ts → Nest API with Authorization: Bearer
       → envelope parsed / AppError mapped
  → JSON response
```

- Public form submissions (newsletter, appointment request, intake) also use BFF route handlers so validation and error naming stay consistent.
- `server.ts` functions are called directly by server components for dynamic authenticated pages and by BFF handlers.

### 3.3 Errors

- One `AppError` shape across the BFF and client: `{ code, message, details?, requestId, status }`. Branch on `code`, never `message`.
- `401` → clear session, redirect to login with a validated same-origin `returnTo`.
- `403` → permission-denied state, never a redirect loop.
- `422` → map `details` to React Hook Form fields.
- `429` → honour `Retry-After`.
- `503` → plain-language degraded state with the clinic phone.
- Request ID propagated/generated on every request and shown in support-facing error text.

### 3.4 Direct egress (exceptions to the BFF)

- Presigned uploads: BFF calls `/uploads/sign` or admin presign, returns URL; browser PUTs bytes directly to storage, then calls BFF to confirm/submit.
- Downloads: BFF requests the short-lived signed URL, browser fetches from storage.
- Public media: short-lived signed image URLs loaded directly.
- Chat: Socket.IO connects directly to the Nest API with the API-set `rv_chat_session` cookie.
- CSP `connect-src`, `img-src`, `media-src` allow only the configured API, websocket, storage and media origins per environment.

### 3.5 Payments

- Hosted Paystack checkout. The BFF places the order; the browser follows `paymentUrl`/`checkoutUrl`; the return page polls order status through the BFF. Card data never touches the frontend.
- Rx orders return `awaiting_prescription` with no payment URL; the order detail shows status and surfaces payment after vet approval.

---

## 4. Session, refresh lock, CSRF and guards

### 4.1 Session record

- Cookie: `__Host-rv_session` in production, `rv_session` in dev. `HttpOnly; Secure; SameSite=Lax; Path=/`; 30-day Max-Age matching the API refresh lifetime.
- Redis key is the hash of the 256-bit random session ID, prefixed `web:sess:`.
- Record: `userId`, `kind`, `roles`, `permissions`, `accessToken`, `accessExpiresAt`, `refreshToken`, `refreshExpiresAt`, `createdAt`, `lastSeenAt`.
- Tokens are encrypted at rest with a key from env; the raw cookie value never appears in logs or Redis keys.

### 4.2 Login / logout / refresh

- Login: BFF calls Nest `/auth/login`; stores the record; decodes `permissions` from the access token returned over the server-to-server TLS call; returns only the safe user profile.
- Refresh: when access expires within 60 seconds, acquire a per-session Redis lock (`SET NX PX`); the winner calls `/auth/refresh` and rewrites the record; waiters poll briefly and re-read the updated record. If the lock cannot be resolved in time, return retryable `503`, not logout. Refresh failure deletes the record and returns `401`. This single-flights rotation across tabs and processes.
- Logout: best-effort Nest logout, delete Redis record, clear cookie.
- Password reset, deletion, deactivation and admin role revocation take effect through the API; when refresh fails, the BFF clears the session cleanly.
- Cached roles/permissions drive navigation and route guards only. Every BFF handler and Nest call still authorizes on its own; refresh updates cached claims.

### 4.3 CSRF

- `SameSite=Lax` plus `Origin` / `Sec-Fetch-Site` validation on every unsafe BFF method, against a configured allowlist.
- All BFF responses are `Cache-Control: no-store`.
- Login redirect targets accept only same-origin relative paths.

### 4.4 API prerequisite

Auth endpoints are throttled at **10 per 10 minutes per IP**, and the Nest throttler currently keys on `req.ip`; `TRUST_PROXY` is only honoured by chat. Behind the BFF, every user would share the frontend container's IP and global logins would lock out after ten attempts.

Before Phase 1 auth ships, the API needs:
- trusted-proxy client-IP handling for throttling and audit IP hashing;
- the BFF to forward the validated client IP via `X-Forwarded-For` while stripping client-supplied values.

---

## 5. Rendering, data fetching, forms and tables

### 5.1 TanStack Query

- Query-key factories per feature.
- Defaults: 30s stale for account data, `0` for cart, 30s polling for alerts/dashboard, short polling for inbox, no global refetch-on-focus for staff tables.
- Targeted invalidation after mutations. Public content is never fetched through TanStack Query on first render.

### 5.2 Forms

- React Hook Form + `@hookform/resolvers/zod`.
- Zod schemas shared between the form and the BFF route handler where they describe the same input.
- Field errors from API `details` map back onto `setError`.
- Idempotency: one `Idempotency-Key` per user intent, generated once and reused across retries for checkout, intake and prescription decisions.

### 5.3 Tables

- TanStack Table headless with shadcn Table primitives.
- Server-side cursor pagination from `meta.pagination`, filters and sort held in URL search params.
- Mobile card-list fallback per `ui-components.md`.
- CSV export (newsletter) streamed through the BFF since it requires the bearer token.

### 5.4 Real-time

- Chat widget: direct Socket.IO, existing protocol and cookie, lives in `features/chat` (Phase 7) and is lazily loaded by the owner shell.
- Staff inbox, alerts and dashboard: TanStack Query polling against the BFF; no new realtime transport.

---

## 6. Design system and UI ownership

- Tokens from `ui-ux/design-system.md` map 1:1 into Tailwind v4 `@theme` variables in `globals.css`; light and dark values, focus ring, spacing, radius, shadows and motion.
- Fonts per design system: sans for UI, serif for article bodies.
- shadcn generated components live only in `shared/components/ui` and are consumed through the shared public entry; feature code never imports raw Radix or hard-coded hex colors.
- Clinic patterns live in `shared/components/clinic`: `EmergencyCallBar`, `StickyCallBar`, `ClinicHoursChip`, `StatePanel`, `DataTable`, `MobileBottomNav`.
- Domain components (`ProductCard`, `VariantPicker`, `IntakeStepper`, `HistoryUpload`, `RxStatusBadge`, `ReviewQueueRow`, `InboxConversation`, etc.) live in their feature.
- Shells are composed in `src/app/(group)/_components/` because the app layer may import both shared and features; `shared/` may not.
- Emergency rules: every owner-facing route, including auth, shows phone, open-now status and location within three seconds; `global-error.tsx` inlines the static phone; no full-viewport ruby backgrounds; errors never use brand ruby.
- Accessibility: WCAG 2.1 AA, skip links, focus management, 44px targets, aria-live for async states, keyboard-only and screen-reader checks before each phase exits.

---

## 7. API contract and type strategy

- Vendor `ruby-veterinary-docs/openapi/openapi.json` into `contracts/openapi.json`.
- Generate `src/types/api/openapi.d.ts` with `openapi-typescript` and commit it so builds do not depend on the docs repo.
- Scripts: `contract:sync` (pull from sibling path or URL when available, regenerate) and `contract:check` (regenerate from the vendored spec and fail on diff).
- Upstream Nest clients and response models use generated `paths`/`components` types.
- Zod schemas describe untrusted input at BFF/form boundaries and the error envelope; output types are inferred where a schema exists. No duplicated hand-written response interfaces.

---

## 8. Supporting toolchain

### Runtime dependencies

- `@tanstack/react-query`, `@tanstack/react-table`, `zod`, `react-hook-form`, `@hookform/resolvers`
- `ioredis`, `server-only`
- `lucide-react`, `sonner`, `clsx`, `tailwind-merge`, `class-variance-authority`
- shadcn/Radix primitives as generated

### Development and verification

- `openapi-typescript`, `dependency-cruiser`
- `vitest`, `@vitejs/plugin-react`, `vite-tsconfig-paths`, `jsdom`
- `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, `msw`
- Playwright + `@axe-core/playwright` added in the first phase with a full flow

### Scripts

`lint`, `boundaries`, `contract:check`, `typecheck`, `test`, `test:e2e`,
`test:e2e:chat`, `lighthouse`, `build`.

---

## 9. Route and screen coverage

| Group | Routes / surfaces | Feature |
|---|---|---|
| Homepage | `/` emergency hero, banner, sticky call bar, homepage states | `clinic-content`, shell |
| Services | `/services`, `/services/[slug]` | `clinic-content` |
| Team | `/team`, `/team/[slug]` | `clinic-content` |
| Contact | `/contact` (clinic contact info + links; no generic message form because no API endpoint exists) | `clinic-content` |
| Blog | `/blog`, `/blog/[slug]`, `/blog/category/[slug]`, `/blog/tag/[slug]`, slug redirects | `publishing` |
| Newsletter | `/newsletter`, `/newsletter/confirm`, `/newsletter/unsubscribe`, footer block | `publishing` |
| Legal | `/privacy` static copy | shell |
| Auth | `/login`, `/register`, `/forgot-password`, `/reset-password`, `/verify-email`, `/staff/login`, `/accept-invitation` | `auth` |
| Account | `/account`, `/account/pets` (read-only), `/account/subscriptions`, `/account/security` (export, deletion, resend verification) | `account`, `orders` |
| Store | `/store`, category, product detail (variable, grouped, external, virtual, downloadable, composite) | `catalog` |
| Cart / checkout | cart drawer and page, `/checkout`, `/checkout/return`, `/orders`, `/orders/[id]`, downloads | `cart`, `checkout`, `orders` |
| Care | appointment request, intake stepper, history upload, submission status | `care` |
| Inbox | `/staff/inbox`, `/staff/inbox/[id]` (polling; claim/release/close/reply/internal notes, channel-agnostic; read-only without `ops:inbox`) | `inbox` |
| Prescriptions | `/staff/prescriptions`, detail, decision modal, audit trail | `staff-clinical` |
| Staff operations | `/staff` (adaptive dashboard), `/staff/denied`, `/staff/alerts`, `/staff/alerts/[id]`, `/staff/audit`, `/staff/orders`, `/staff/orders/[id]`, `/staff/fulfilments`, `/staff/clients`, `/staff/clients/[id]`, `/staff/triage` (`appointments`/`intake`/`uploads` tabs), `/staff/staff-accounts`, `/staff/settings/clinic` | `operations`, `orders`, `fulfilments`, `clients`, `care`, `staff-accounts`, `clinic-content` |
| Staff catalog and content | `/staff/catalog`, `/staff/catalog/[id]`, media, stock, categories/facets; `/staff/content`, `/staff/content/[id]`; `/staff/newsletter` | `catalog`, `publishing` |
| UI states | loading skeletons, empty states, degraded-service banner, 404/500, validation errors, mobile bottom nav across shells | `shared` |

### API gaps — do not build fake UI

- No generic contact-message endpoint; the contact page routes owners to appointment/intake and the emergency phone.
- No profile-update or change-password endpoint; security page supports password reset by email, email verification resend, data export and deletion request.
- No owner self-service pet creation/editing; pets appear after staff accept intake.

### Out of scope

- WhatsApp adapter (triage bot, panic escalation tied to WhatsApp transport). Shared inbox and triage screens are built channel-agnostic and work with the existing adapter.
- Any analytics or third-party marketing scripts.

---

## 10. Phases

### Phase 0 — Foundation

> Implemented. See [Phase 0 — Foundation Implementation Summary](./phase-0-foundation.md)
> and [Frontend Architecture](./frontend-architecture.md).

- Install dependencies; validate env with Zod.
- Design tokens, fonts, Tailwind v4 theme, shadcn init and base primitives.
- Route groups, shells, `global-error.tsx`, `not-found.tsx`, static emergency header; move existing `ChatMount` into owner shell without rewriting it.
- `proxy.ts` with two-tier CSP, security headers and no auth logic.
- BFF core: Redis session store interface + Redis/memory implementations, session handlers, refresh lock, CSRF check, AppError envelope, request ID propagation, `require*` guards.
- Vendored OpenAPI spec, generated types, contract scripts.
- Feature scaffolding and `dependency-cruiser` rules.
- Test setup (Vitest/RTL/MSW), fixed lint, typecheck, CI workflow.
- API prerequisite: trusted-proxy client-IP throttling/audit fix and BFF forwarding.
- Docs: architecture note, per-phase implementation files, commit exported UI images.

**Exit:** `pnpm lint`, `boundaries`, `contract:check`, `typecheck`, `test`, `build` green; session/refresh/CSRF/guard tests pass.

### Phase 1 — Public site and auth

> Detailed plan: [Phase 1 — Public Site and Auth Implementation Plan](./phase-1-public-site-and-auth.md).

- Homepage, services, team, contact, blog index/detail/category/tag, newsletter subscribe/confirm/unsubscribe, privacy, 404/error/loading states.
- Login, register, forgot/reset password, verify email, staff login form.
- Email verification gate messaging and retry flows.
- Playwright: emergency CTA visible within budget on every public/auth route; register → login → refresh → logout; redirect validation.

### Phase 2 — Account

> Implemented. See [Phase 2 — Account Implementation Summary](./phase-2-account.md).

- Account dashboard, pets, subscriptions, orders entry point, security page (export, deletion request, resend verification).
- Session-expiry and revoked-session UX.

### Phase 3 - Commerce

> Implemented. See [Phase 3 - Commerce Implementation Summary](./phase-3-commerce.md).

- Store catalog with URL-driven filters, product detail by product shape, variant/composite selectors, stock states and media resolution.
- Cart drawer/page, quote, checkout with fulfilment methods, Rx holds, `EMAIL_VERIFICATION_REQUIRED` handling, hosted payment redirect and return-page polling.
- Orders list/detail, download grants and signed URL flow, and auto-refill subscription creation from paid orders (receipts/printing and one-click reorder remain deferred).
- Playwright: cart -> checkout -> mock payment -> order visible (CI full stack); subscription creation E2E gap documented in the phase summary.

### Phase 4 - Care

> Implemented. See [Phase 4 - Care Implementation Plan](./phase-4-care.md).

- Appointment request form (`/appointments` and the embedded
  `/contact#appointment-request` form) with emergency notice, request-received
  (not confirmed booking) confirmation, no status link, and idempotency-key
  reuse/rotation.
- Three-step new-client intake (`/intake`) with only API-supported fields,
  optional uploads, signed-in presigned direct-to-storage history uploads
  (progress/cancel/retry/remove) and a one-time tab-scoped draft handoff across
  login; no fabricated pets step, save/resume link or owner upload view/delete.
- Signed-in owner-scoped intake status check (`/intake/status`) with neutral
  not-found state; `apt_` references explain appointment status is unavailable
  online and show the clinic phone.
- Playwright: `e2e/care.spec.ts` covers appointment confirmation/emergency/axe,
  intake upload against real local API and storage (CI full stack), signed-out
  draft handoff, and status edge states/redirects.

### Phase 5 - Staff operations

> Implemented. See [Phase 5 - Staff Operations Implementation Plan](./phase-5-staff-operations.md).

- Staff-only login (`/staff/login`), public invitation acceptance
  (`/accept-invitation`), protected `(staff)` shell with permission-filtered
  navigation, adaptive `/staff` landing (dashboard only with `ops:read`), and
  `/staff/denied` states; BFF handlers independently enforce permissions.
- Operations: alert list/detail with acknowledge/resolve, audit trail filters,
  and an adaptive home that renders only API-returned counts.
- Orders/fulfilments: staff order queue/detail, cancel, refund with
  browser-side `Idempotency-Key` reuse/rotation and BFF header validation, and
  fulfilment queue transitions.
- Clients/pets: roster, create/update, read-only medical history, and a
  manager-only (`staff:admin`) primary-vet picker/linker.
- Triage: appointment-request status transitions, intake review/accept with a
  pet draft, and upload view/finalise/reject; list-row-only panels document the
  missing per-item GET endpoints.
- Staff accounts: create/edit/roles/resend/deactivate/reactivate with
  copyable API `invitationUrl` (no emailed claim, no delete); clinic settings
  for weekly hours, exceptions, and flat contact PATCH with
  `content:write`/`content:delete` gates.
- Channel-agnostic shared inbox with visible-tab single-flight polling,
  incremental `afterSeq` message merge/dedupe by `conversationSeq`, claim/
  release/close/reply/internal-note actions, and closed/read-only states.
- Documented gaps: no appointment-create UI, no staff delete, clinic settings
  read requires `content:write`, primary-vet linking keeps upstream
  `care:write` while gating UI/BFF on `staff:admin`, and triage uses inline
  list-row detail because no per-item GET exists.
- Playwright: `e2e/staff-operations.spec.ts` covers veterinarian permission
  denial/adaptive landing and the practice-manager seeded inbox fixture flow
  plus `/accept-invitation` invalid-link state. The API seed owns the
  idempotent `e2e-inbox-fixture`; re-run `pnpm db:seed` locally to reset it
  (CI seeds before E2E).

### Phase 6 - Staff clinical, catalog and content

> Implemented. See [Phase 6 - Staff Clinical, Catalog and Content Implementation Plan](./phase-6-staff-clinical-catalog-content.md).

- Prescriptions: review queue and detail (`rx:review`), optional order/pet/history
  enrichment via existing staff BFF routes with honest omission on failure,
  veterinarian-only approve/reject/query decisions with browser-generated
  `Idempotency-Key` reuse/rotation and BFF header validation, state/role
  conflicts inline (`PRESCRIBER_REQUIRED`, `STATE_CONFLICT`,
  `IDEMPOTENCY_CONFLICT`), refreshed audit trail from the new
  `GET /prescriptions/{id}/audit` endpoint (explicit Refresh only, known action
  labels with raw fallback, escaped details JSON).
- Catalog admin: product list filters and sellability report, draft create
  shell, product workspace with shell edit, status actions and blockers,
  variants/stock adjustments/movements, options replacement, media
  upload/confirm/metadata/delete, composite slots and slot options, grouped
  members, download files (no verify endpoint), product facets, category and
  facet managers. create/update never send `published`.
- Publishing and newsletter admin: staff article list, create/edit form without
  a status field, status actions (publish/unpublish/archive/restore), delete for
  never-published articles, image manager, honest slug-redirects panel from the
  public redirects endpoint filtered to the current slug, taxonomy CRUD with
  reassignment, newsletter subscriber filters/counts and audited CSV export
  passthrough.
- Clinic content and staff accounts: admin services, staff profiles/photos,
  documents with presign -> PUT -> register, metadata edit, replace, versions,
  publish/unpublish and delete; staff-account profile link/unlink via existing
  `PATCH /api/staff/accounts/{id}` with a `stf_` validated picker.
- Companion API changes implemented with no migration: prescription audit read;
  content publish permission hardening (article `status` removal plus
  archive/restore, service/staff-profile/document `published` removal and
  document publish/unpublish); product `published` removal from create/update.
- Documented gaps: no product/variant delete (deactivate only), no download-file
  verification, no admin slug-history endpoint, no article cover picker beyond
  the advanced `coverObjectKey` field, no newsletter subscriber mutations or CSV
  preview, no service/staff-profile archived state/restore, no document per-item
  GET or filters, and no staff directory available to non-manager content
  writers (non-managers enter a validated `usr_` ID).
- Playwright: `e2e/staff-clinical.spec.ts` signs in once per role via saved
  storage state, approves the seeded pending prescription fixture as the
  veterinarian with refreshed audit assertions, and runs permission smokes for
  the manager and veterinarian. The API seed owns the idempotent
  `seed:e2e-rx-fixture` pending request on its fixture order; re-run
  `pnpm db:seed` locally to create a fresh pending request after approval
  without touching append-only decisions/audit rows.

### Phase 7 - Chat refactor and polish

> Detailed plan: [Phase 7 - Chat Refactor and Polish Implementation Plan](./phase-7-chat-refactor-and-polish.md).

Delivered on 2027-01-01 (see Phase 7 section 13 for full evidence):

- Chat moved into `features/chat` (`api/chat-client.ts`, `api/types.ts`,
  `config.ts`, `components/chat-mount.tsx`, `components/chat-widget.tsx`,
  client-safe `index.ts`); legacy paths removed; owner shell only; protocol,
  cookie, frames, seq cursor, reconnect/heartbeat and direct browser transport
  unchanged. Widget/socket chunk is loaded by manual dynamic import on first
  click (verified absent from initial scripts) and Escape/focus restore work
  from any focus position.
- Shared page-state primitives and route-group loading/error/not-found
  boundaries added; `(site)` has shell-preserving `not-found.tsx`/`error.tsx`
  and no streaming `loading.tsx` (removed after Lighthouse LCP review).
  Filtered-empty clear actions and safe error text (`AppError`/
  `UserFacingError` only) completed.
- Accessibility: axe route matrix across public/auth/owner/staff roles, keyboard
  skip link/emergency bar/dialog/error association, 320 px + 200% reflow and
  reduced-motion checks pass; dark-mode variant/token fixes; dialog/sheet focus
  restore; disabled-button/destructive contrast, heading-order and target-size
  fixes. Manual NVDA/VoiceOver smoke is recorded as pending in
  `ui-ux/accessibility.md` (not claimed as executed).
- Performance: initial public scripts reduced from ~534 KiB to 212–239 KiB gzip
  across critical routes (sum of gzip chunks including Next's 39 KiB nomodule
  polyfill) via tree-shaken barrels, plain public-env validation, lightweight
  newsletter form, lazy cart drawer, no public link prefetch, Zod-free client
  care validation, and server-rendered product markdown description; Lighthouse
  mobile budget script (`pnpm lighthouse`, 3-run median) runs locally and as a
  blocking CI job alongside the production-build E2E + separate chat-enabled
  build.
- E2E: added `e2e/chat.spec.ts`, `e2e/ui-states.spec.ts`,
  `e2e/accessibility.spec.ts`, `e2e/staff-content.spec.ts` (newsletter CSV
  export, article lifecycle, external product blockers/publish); default
  production suite excludes chat.
- API gaps fixed: CORS credentials for the documented direct-browser chat
  cookie exception and `pcat_<uuid>` product-category IDs in admin/public
  category trees (catalog create/publish was blocked). No migration or OpenAPI
  shape change; API tests cover both. External-product E2E respects the existing
  create-time `externalUrl` invariant and exercises the real
  `EXTERNAL_BUTTON_REQUIRED` sellability blocker.

---

## 11. Verification and quality gates

### Automated checks

- `eslint` (with boundary rules) and `dependency-cruiser` fail on deep imports, cycles, `shared → features`, client → server imports.
- `openapi-typescript` drift check against vendored spec.
- `tsc --noEmit`.
- Vitest + RTL + MSW:
  - session store, refresh single-flight, lock timeout, CSRF rejection, cookie clear;
  - error envelope mapping and Zod schemas;
  - route guards and permission rendering;
  - critical forms and emergency bar behavior.
- Playwright against the real local API stack (mock payment provider):
  - emergency phone/CTA visible on every owner-facing route;
  - register → login → refresh → logout;
  - cart → quote → checkout → order;
  - intake upload to storage;
  - staff prescription decision;
  - permission denial.
- `@axe-core/playwright` smoke on critical routes; Phase 7 expands this to the
  route matrix, keyboard, reflow and reduced-motion spec
  (`e2e/accessibility.spec.ts`).

### CI

Frontend workflow runs lint, boundaries, contract:check, typecheck, test, build. A parent/contract job checks drift between the API's canonical `openapi.json` and the frontend's vendored copy. `frontend-e2e` starts the compose stack including Redis, seeds the API, builds the production frontend (chat disabled), runs the default Playwright suite against `next start`, then rebuilds with `NEXT_PUBLIC_CHAT_ENABLED=true` and runs `pnpm test:e2e:chat`. A blocking `frontend-lighthouse` job runs the seeded API + production build + `pnpm lighthouse` mobile budgets with 3-run medians and uploads reports on failure. Local production E2E, chat build, Lighthouse and reseed commands are documented in `ruby-veterinary-web-frontend/README.md`.

---

## 12. Assumptions to confirm

1. The frontend container has a production Redis dependency (`SESSION_REDIS_URL`, `web:` key prefix); an in-memory session store is dev/test only.
2. Frontend architecture and phase documents live in `ruby-veterinary-docs/implementations/frontend/`, and the exported UI images are committed there.
3. Privacy policy uses owner-provided static copy; the cookie notice covers essential cookies only; no analytics or third-party scripts.
4. The API trusted-proxy client-IP fix for throttling/audit is in scope as a small API/docs follow-up before auth ships.
5. Environment variables expected by the frontend: internal API URL, Redis URL, session encryption key, CSP allowlist origins (API/websocket/storage/media), chat socket path, public media origins. No API secrets or tokens are `NEXT_PUBLIC_`.
