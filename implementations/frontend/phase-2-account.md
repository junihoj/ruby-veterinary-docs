# Phase 2 — Account Implementation Plan

> **ruby-veterinary Documentation**
>
> **Document:** Phase 2 — Account Implementation Plan
>
> **Version:** 1.0.0
>
> **Status:** Implemented
>
> **Owner:** Frontend / Platform
>
> **Classification:** Implementation Plan
>
> **Last updated:** 2026-12-22

---

## 1. Purpose

This document is the implementation plan and summary for Phase 2 of the
frontend [Frontend Development Plan](./frontend-development-plan.md), built on
the Phase 0 foundation, the [Frontend Architecture](./frontend-architecture.md)
and [Phase 1](./phase-1-public-site-and-auth.md).

Phase 2 delivers the authenticated owner account area:

- account dashboard, read-only pets, subscriptions, orders history entry point
  and security/privacy settings;
- subscription pause, resume and cancel actions through the existing API;
- security actions for email verification resend, password reset by email,
  account data export and account deletion;
- session-expiry and revoked-session UX for both server-rendered pages and
  client-side BFF calls;
- unit/component tests, Playwright + axe coverage and documentation.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Account layout guard | `(account)/layout.tsx` provides chrome only. Each account/orders page calls `requireClientPage(exactPath)` so `returnTo` is accurate after login redirects. |
| Public deletion confirmation | `/account/deletion-requested` lives under `(site)` outside the guarded account layout and is publicly reachable after the local session is destroyed. |
| Pets | Read-only list from `GET /pets` (`id`, `name`, `species`, `breed?`, `status`). No owner self-service pet creation, editing or detail page while the API has no endpoints for them. |
| Subscriptions | Pause/resume/cancel only via `PATCH /subscriptions/{id}`. No frequency editor or fabricated payment-method management. Failed renewals and missing authorizations are surfaced from API fields with clinic phone fallback. |
| Subscription pet matching | API `GET /subscriptions` returns raw UUID `petId` while `GET /pets` returns `pet_<uuid>` ids. The frontend normalizes the `pet_` prefix when matching pet names. |
| Subscription request schema | OpenAPI request DTO is empty, so the BFF Zod schema derives the accepted runtime shape from API source: `status: active \| paused \| cancelled` and optional `cancelReason` (max 500). |
| Orders | `/orders` is a read-only order-history entry point in Phase 2. `/orders/[id]`, download grants and signed URL flow remain Phase 3. |
| Account deletion | Requires a confirmation dialog with a required acknowledgement. The BFF calls `POST /auth/me/deletion-request`, deletes the local BFF session, clears the cookie and the client redirects to public `/account/deletion-requested`. |
| Data export | BFF calls `GET /auth/me/data-export` through `POST /api/account/data-export`; the page explains asynchronous processing and email delivery rather than fabricating a download link. |
| Password and verification | Reuse the Phase 1 BFF routes `POST /api/auth/resend-verification` and `POST /api/auth/forgot-password`. No profile-update or change-password endpoint exists, so name/phone changes route to the clinic. |
| No fake dashboard data | Dashboard summary cards derive only from loaded pets, subscriptions, latest order and session email-verification state. Load failures show an unavailable state rather than zeros or invented activity. |
| Session expiry UX | Stale cookies redirect to login with `reason=session-expired`. Upstream 401s on protected BFF calls are normalized to `SESSION_EXPIRED`, remove the local session and clear the cookie. Client 401s dispatch a single event that safely redirects to login preserving the current path. Login shows a neutral session-ended notice. |
| API changes | No runtime API changes. OpenAPI nullable string/number fields on response models are typed so generated `SubscriptionResponse` and `OrderResponse` nullable fields become `string \| null` instead of `Record<string, never> \| null`. |
| Playwright | Extend the full-stack E2E suite and CI job. API-backed flows are covered in CI because the Docker/PostgreSQL stack is not available in every local environment. |

---

## 3. Scope

### 3.1 In scope

- Frontend routes:
  - `/account` (dashboard)
  - `/account/pets` (read-only)
  - `/account/subscriptions`
  - `/account/security`
  - `/orders` (read-only history)
  - `/account/deletion-requested` (public confirmation)
- BFF routes:
  - `POST /api/account/data-export`
  - `POST /api/account/deletion-request`
  - `PATCH /api/account/subscriptions/[id]`
  - reuse `/api/auth/resend-verification` and `/api/auth/forgot-password`
- Features:
  - `account` (dashboard, pets, subscriptions, security, nav)
  - `orders` (read-only order history for Phase 2; extended in Phase 3)
- Shared additions:
  - session-expired browser event and redirect provider;
  - `ConfirmDialog`, `formatMoney`, `formatClinicDateTime`;
  - BFF dynamic route params, 401 session cleanup/normalization;
  - page guard session state and reason-aware login redirects.
- Tests:
  - Vitest/RTL/MSW unit and component coverage;
  - Playwright account/session-expiry/deletion/axe coverage.
- Documentation:
  - this phase document, development plan status and architecture note.

### 3.2 Out of scope

- Owner pet create/edit/detail and pet history.
- Subscription frequency editing, payment-method management and billing portal.
- Order detail, receipts, download grants and signed URLs (Phase 3).
- Store, cart and checkout (Phase 3).
- Staff back office (Phase 5/6) and legacy chat refactor (Phase 7).

---

## 4. API and contract changes

- No runtime API behavior changes.
- `ruby-veterinary-api/src/openapi/response-models.ts`: nullable primitive fields
  now declare `type: String` / `type: Number` in `@ApiProperty` metadata so
  OpenAPI emits `string | null` / `number | null` rather than untyped `object`.
- Regenerated `ruby-veterinary-docs/openapi/openapi.json` and domain YAML views
  with `pnpm openapi:sync`; breaking-change check passed.
- Synced the frontend vendored `contracts/openapi.json` and generated
  `src/types/api/openapi.d.ts` with `pnpm contract:sync`.

---

## 5. Frontend work

### 5.1 Shared session-expiry and BFF support

- `shared/lib/session-events.ts`: `SESSION_EXPIRED_EVENT` and
  `notifySessionExpired`.
- `shared/api/client.ts`: protected 401 responses dispatch the session-expired
  event, excluding `INVALID_CREDENTIALS` (wrong-password login failures).
- `shared/providers/session-expiry-redirect.tsx`: mounted in
  `AppProviders`; performs one safe `router.replace` to login with the current
  path preserved as validated `returnTo` and `reason=session-expired`, clears
  cached queries, and never redirects from login pages.
- `shared/api/server/bff-handler.ts`: resolves dynamic route params, exposes
  them to handlers, and normalizes protected upstream 401s to `SESSION_EXPIRED`
  while deleting the local session and clearing the cookie.
- `shared/api/server/session-service.ts`: `removeSession` for local cleanup.
- `features/auth/api/server/page-guards.ts`: distinguishes missing versus
  stale/revoked cookies; stale cookies redirect with
  `reason=session-expired`; adds `getPageRequestContext` and
  `expireSessionAndRedirect` for server-rendered loaders that receive an
  upstream 401.
- `shared/lib/safe-redirect.ts`: optional `reason` on login redirects;
  `shared/lib/format-date.ts` adds `formatClinicDateTime`; `format-money.ts`
  adds `formatMoney`.
- Login and staff-login forms display a neutral session-ended notice when
  `reason=session-expired`.
- `shared/components/clinic/confirm-dialog.tsx`: accessible Radix dialog with
  pending, disabled and destructive states, reused by subscription cancel and
  account deletion.

### 5.2 `account` feature

- API types derive from generated OpenAPI schemas; runtime Zod schemas validate
  subscription ids and `PATCH` payloads.
- Server upstream loaders wrap `GET /pets`, `GET /subscriptions`,
  `PATCH /subscriptions/{id}`, `GET /auth/me/data-export` and
  `POST /auth/me/deletion-request` with session bearer, request ID, client IP
  and user agent forwarding.
- BFF handlers enforce client session and CSRF; deletion removes the local
  session and clears the cookie in the same response.
- Client callers use `apiFetch` to the account BFF routes.
- Components: responsive `AccountNav` (mobile tabs / desktop sidebar, real
  routes only, clinic call fallback), `SummaryCard`, `PetsList`,
  `SubscriptionManager` and `SecurityPanels`.
- `SubscriptionManager` shows product/variant/frequency/next order/payment
  status, renewal failure and missing-authorization warnings, cancel
  confirmation dialog with optional reason, disabled resume when no stored
  authorization, and pause/resume/cancel success or error feedback.
- `SecurityPanels` covers email verification status and resend, password reset
  by email, data export request, account deletion with mandatory
  acknowledgement and error feedback, and routes name/phone changes to the
  clinic.

### 5.3 Pages and shells

- `(account)/layout.tsx`: owner shell plus responsive account navigation with no
  session guard.
- `(account)/account/page.tsx`: dashboard with real pets/subscriptions/orders
  summaries, recent orders, pets preview, email-verification summary and
  emergency call CTA; each section degrades independently.
- `(account)/account/pets/page.tsx`: read-only pet cards or honest empty state.
- `(account)/account/subscriptions/page.tsx`: subscriptions manager with pet
  loading warning when pet names are unavailable.
- `(account)/account/security/page.tsx`: security and privacy panels.
- `(account)/orders/page.tsx`: read-only order history entry point.
- `(site)/account/deletion-requested/page.tsx`: public confirmation after
  deletion request.
- `(account)/loading.tsx` and `(account)/error.tsx`: account skeleton and route
  error boundary.

### 5.4 `orders` feature (Phase 2 slice)

- Order summary types from generated OpenAPI, request metadata forwarding,
  cursor-aware list loader (`GET /orders`), order and prescription status badges
  and `OrderHistoryList` with summary totals, placed date, fulfilment, item
  lines and empty/degraded states.
- `/orders` is guarded with `requireClientPage("/orders")`; no order detail
  route is created until Phase 3.

---

## 6. Testing

### 6.1 Unit and component (Vitest/RTL/MSW)

- Account BFF handlers: auth/CSRF enforcement, data export bearer forwarding,
  deletion local-session removal and cookie clear, subscription validation and
  params forwarding, upstream 401 normalization and session removal.
- Account server loaders: pets/subscriptions/orders headers, bearer and query
  parameters.
- Account components: navigation `aria-current`, read-only pet states, order
  history badges/items, subscription pause success and disabled resume/cancel
  dialog, security resend and deletion acknowledgement flow.
- Client session expiry: protected 401 dispatch vs wrong-password exclusion;
  `SessionExpiryRedirect` path/reason redirect; safe redirect reason support.

### 6.2 Playwright + axe

- Account E2E: register → login → dashboard → pets/subscriptions/orders empty
  states, security export/resend/password reset, cookie cleared mid-session →
  protected action redirects to login with `returnTo` and neutral notice, re-login
  returns to the saved page.
- Deletion E2E: open dialog, cannot confirm before acknowledgement, cancel,
  reopen, acknowledge, confirm → public confirmation page, subsequent `/account`
  redirects to login.
- Axe serious/critical checks on account pages, orders and
  `/account/deletion-requested`.

### 6.3 Full-stack CI

- Existing root `frontend-e2e` job runs the expanded Playwright suite against
  the real local API stack (compose Postgres/SeaweedFS/Mailpit + migrations/seed
  + API + Playwright Chromium).

---

## 7. Exit criteria

- Dashboard, pets, subscriptions, orders entry point and security pages work
  with the existing API; no fake UI for unsupported features.
- Pause/resume/cancel and deletion/export flows use real BFF routes with
  session/CSRF enforcement.
- Stale/revoked session cookies and protected 401s sign the user out safely,
  clear local session state and explain the redirect on login.
- `pnpm lint`, `pnpm boundaries`, `pnpm contract:check`, `pnpm typecheck`,
  `pnpm test`, `pnpm build` and `pnpm exec playwright test --list` pass.
- No deep imports, feature cycles, shared→feature imports, or client→server
  imports.
- Docs updated and committed.

---

## 8. Implementation summary (2026-12-22)

### Delivered

- **Contract typing fix:** added explicit primitive types to nullable
  `@ApiProperty` fields in API response models; regenerated docs OpenAPI/YAML
  and synced frontend vendored spec/types so subscription and order nullable
  fields type-check correctly.
- **Account BFF/API layer:** Zod schemas, upstream loaders, handlers and routes
  for `data-export`, `deletion-request` and `subscriptions/[id]`; deletion
  removes the local BFF session and clears the cookie.
- **Account UI:** responsive owner account layout and navigation, dashboard,
  read-only pets, subscription manager with cancel confirmation and
  failure/authorization warnings, security/privacy panels with deletion
  acknowledgement, loading and error states, and public deletion confirmation.
- **Orders entry point:** read-only `/orders` history list with order and
  prescription status badges, totals and item lines.
- **Session-expiry UX:** stale-cookie reason redirects, server loader 401
  cleanup via `expireSessionAndRedirect`, BFF 401 normalization with local
  session removal/cookie clear, client 401 event + safe redirect provider, and
  neutral login notices.
- **Tests:** added account handler/loader tests, account component tests,
  session-event/apiFetch tests, safe-redirect reason tests and account/axe
  Playwright suite.

### Verification

| Check | Result |
|---|---|
| `pnpm lint` (frontend) | Pass |
| `pnpm boundaries` (frontend) | Pass — 205 modules, 524 dependencies, no violations |
| `pnpm contract:check` (frontend) | Pass |
| `pnpm typecheck` (frontend) | Pass |
| `pnpm test` (frontend) | Pass — 24 files, 159 tests |
| `pnpm build` (frontend, without `.env.local`) | Pass — 34 routes; account/orders dynamic, `/account/deletion-requested` ISR |
| `pnpm exec playwright test --list` | Pass — 14 tests listed |
| `pnpm openapi:sync` / `openapi:check` (API) | Pass |

The API-backed Playwright account flows were not executed locally because the
Docker/PostgreSQL local stack was unavailable in this environment; the
full-stack CI job runs the complete E2E suite against the real API stack.
