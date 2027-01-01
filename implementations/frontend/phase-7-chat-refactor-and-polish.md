# Phase 7 - Chat Refactor and Polish Implementation Plan

> **ruby-veterinary Documentation**
>
> **Document:** Phase 7 - Chat Refactor and Polish Implementation Plan
>
> **Version:** 1.0.0
>
> **Status:** Planned
>
> **Owner:** Frontend / Platform
>
> **Classification:** Implementation Plan
>
> **Last updated:** 2026-12-31

---

## 1. Purpose

This document is the implementation plan for Phase 7 of the frontend
[Frontend Development Plan](./frontend-development-plan.md), built on the
Phase 0 foundation, the [Frontend Architecture](./frontend-architecture.md), and
[Phase 1](./phase-1-public-site-and-auth.md),
[Phase 2](./phase-2-account.md),
[Phase 3](./phase-3-commerce.md),
[Phase 4](./phase-4-care.md),
[Phase 5](./phase-5-staff-operations.md) and
[Phase 6](./phase-6-staff-clinical-catalog-content.md).

Phase 7 is the close-out phase for the frontend. It adds no new product
surface except companion API fixes required by the work below:

- move the legacy chat into `features/chat` using the standard feature
  structure without changing protocol, cookie, transport, or lazy-loading
  behavior;
- run a full UI-state pass across every shell so loading, empty,
  filtered-empty, error, partial, permission, and not-found states are
  consistent, accessible, and honest;
- run an accessibility audit (automated axe plus keyboard and manual
  screen-reader smoke) and fix what it finds;
- add a repeatable Lighthouse/performance gate on critical public routes using
  a production build;
- complete the Playwright E2E suite (chat, UI states, accessibility route
  matrix, and representative Phase 6 content/catalog/newsletter flows) and run
  it against a production build in CI;
- fix any API gaps discovered during the phase in the API with tests, docs,
  OpenAPI updates, and a synced frontend contract rather than hiding or faking
  them;
- complete the documentation for the frontend architecture, development plan,
  accessibility audit, and CI gates.

No database migration is planned. If a discovered API gap genuinely requires
a schema change, it is isolated, documented with a data-model update and
rollout note, and called out before implementation.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Chat feature boundary | Move the chat into `src/features/chat/` with the standard feature shape: `api/chat-client.ts`, `api/types.ts`, `config.ts`, `components/chat-mount.tsx`, `components/chat-widget.tsx`, and a client-safe `index.ts` exporting `ChatMount` (plus public message/state types only if needed). No `server.ts` and no new BFF route. `owner-shell.tsx` imports only `@/features/chat`. Delete the old `src/components/chat/` and `src/lib/chat/` paths. |
| Chat behavior unchanged | Keep the browser's direct transport to the API: `POST {NEXT_PUBLIC_API_URL}/chat/session` and Socket.IO namespace `/chat` with `NEXT_PUBLIC_CHAT_SOCKET_PATH` (default `/api/v1/chat/socket.io`), `withCredentials: true`, and the same `NEXT_PUBLIC_*` clinic contact env vars/defaults. Preserve the frame protocol, seq cursor, reconnect/backoff, visibility/online recovery, heartbeat, lazy-load boundary (launcher initial, widget + `socket.io-client` on first open), no browser storage, and mount only in the owner shell. |
| Chat transport exception | Direct browser-to-API chat remains a documented, deliberate exception to the BFF-only JSON rule alongside presigned storage URLs. It is not migrated to BFF in this phase, and no chat server, protocol, cookie, or AI-provider change is made. |
| API gaps are fixed | If a Phase 7 task discovers a missing or incorrect API behavior, it is fixed in the companion API in this phase: record the gap, implement with API tests, update API docs/OpenAPI, regenerate docs, sync the frontend contract, wire the real endpoint/field, and verify with frontend/API gates. The UI must not fake data or states while a gap is being fixed. |
| Gap register scope | Phase 7 keeps an API gap register in this document. Known Phase 6 gaps are entered for triage; any gap blocking a Phase 7 acceptance criterion or discovered during the audit is fixed. Historical gaps not needed by Phase 7 remain explicitly listed as deferred with rationale rather than silently dropped. No Phase 7-discovered gap may remain unfixed at delivery. |
| Migration preference | Prefer fixes that use existing tables/data or new endpoints/queries without migrations. If a migration is unavoidable, it is additive, has a data-model documentation update and rollout/rollback note, and is called out explicitly before implementation. |
| UI-state architecture | Shared page-state primitives live in `shared/components` (loading skeleton, empty, filtered-empty, error with retry, not-found) and never import features. Route groups get the missing `loading.tsx`, `error.tsx`, and shell-appropriate `not-found.tsx` boundaries. Error boundaries render inside the active shell so emergency information, navigation, and account/staff chrome survive page errors. `global-error.tsx` and the root `not-found.tsx` remain final fallbacks. |
| Honest states only | Every loading, empty, error, partial, permission, and not-found state reflects a real API/BFF condition. No invented counts, fallback rows, fake success, swallowed errors, or fabricated activity. Where a gap is fixed, the UI uses the real fixed endpoint/field; where a historical gap is deferred, its honest unavailable copy stays. |
| Accessibility | WCAG 2.1 AA is the floor. Automated axe checks must report zero serious/critical violations on the critical route matrix; keyboard behavior is verified in Playwright; screen-reader smoke is manual and recorded. Findings are fixed in components/tokens rather than excluded with blanket rule disables. |
| Performance gate | Lighthouse runs locally and in a dedicated blocking CI job against a production frontend build (`next build` + `next start`) and the real local API/seed, mobile preset, on critical public routes. Budgets: Performance >= 0.85, Accessibility = 1.0, CLS <= 0.1, LCP <= 2.5 s, TBT <= 200 ms. Authenticated account/staff routes are covered by render/performance sanity checks rather than Lighthouse budgets. |
| E2E server | CI runs Playwright against a production Next build/server with the real Docker-backed Postgres/SeaweedFS/Mailpit stack and seeded API, not the dev server. Local development may keep `pnpm dev`; an explicit env switch selects the started production server. |
| Chat E2E depth | The API has no mock AI provider and CI has no `OPENAI_API_KEY`. A chat-enabled production build (separate from the default chat-disabled build, because `NEXT_PUBLIC_CHAT_ENABLED` is inlined at build time) runs a dedicated chat spec against the real API: launcher only in owner shell, lazy load on first open, real chat session/Socket.IO connection, honest provider-unavailable/error state on send (never a fake reply), Escape/close focus restore, and contact/handoff controls. Streaming model replies, citations, and staffed handoff rendering stay covered by unit tests plus a documented local smoke with an AI key configured. |
| E2E completeness | Existing specs keep their coverage. Add chat, UI-state, and accessibility specs plus representative Phase 6 flows: newsletter CSV export download, one article lifecycle (create draft -> publish -> archive -> restore as supported), and one catalog product publish/status flow using uniquely named records created through the UI/API. Do not disturb seeded fixtures; no new API seed unless unavoidable, and then only an idempotent, reseed-resettable fixture. |
| No API mocking in Playwright | All Playwright tests run against the real local API stack and real BFF. Unit/component tests may mock transports at the test boundary according to existing patterns. |
| Docs and contract flow | API docs/OpenAPI first, then `pnpm openapi:export`/`openapi:check`/`openapi:lint`, then frontend `pnpm contract:sync`/`contract:check`. Update `phase-7` summary, `frontend-architecture.md`, `frontend-development-plan.md`, and the accessibility record with actual results. |

---

## 3. Scope

### 3.1 In scope

**Workstream A - Chat migration**

- Move `src/components/chat/ChatMount.tsx` and `ChatWidget.tsx` to
  `src/features/chat/components/`, preserving `next/dynamic` lazy-load,
  loading fallback, markup, classes, ARIA, and default export behavior.
- Move `src/lib/chat/chat-client.ts` and `types.ts` to
  `src/features/chat/api/`, preserving `ChatClient` behavior and `socket.io-client`
  usage unchanged.
- Move chat env reading into a feature-local `config.ts` with the exact same
  env keys, defaults, and contact fallback (reuse the shared public-env helper
  only if values stay identical).
- Export `ChatMount` from `src/features/chat/index.ts`; update
  `owner-shell.tsx`; ensure the feature is picked up by dependency-cruiser
  boundary rules; remove old files.
- Add unit/component coverage for the chat state machine and widget; add the
  dedicated Playwright chat spec.

**Workstream B - UI-state pass**

- Inventory every route in `(site)`, `(auth)`, `(account)`, `(commerce)`,
  `(staff)` and its client queries/forms for loading, empty, filtered-empty,
  error/retry, validation, pending/success, partial failure, permission
  denied, session expiry, and not-found behavior.
- Add shared page-state primitives and group boundaries:
  - `(site)`: existing `loading.tsx`/`error.tsx` kept; add route-level
    `not-found.tsx` inside the owner shell where page `notFound()` calls need
    it; keep root `not-found.tsx` for unmatched URLs.
  - `(auth)`: existing `error.tsx` kept; add `loading.tsx`; keep minimal shell.
  - `(account)`: existing `loading.tsx`/`error.tsx` kept; add shell-preserving
    `not-found.tsx` so account missing resources keep side navigation.
  - `(commerce)`: add `loading.tsx`, `error.tsx`, `not-found.tsx` inside the
    owner shell/commerce chrome.
  - `(staff)/(protected)`: add `loading.tsx`, `error.tsx`, `not-found.tsx`
    under the protected segment so `StaffShell` and permissions-aware nav stay
    rendered; handle `/staff/login` errors with a minimal shell-appropriate
    fallback.
- Standardize error copy/mapping from BFF error envelopes; never render raw
  server messages or sensitive details. Ensure retry actions use `reset()` or
  query refetch according to owner (server boundary vs client query).
- Ensure lists preserve filters on empty results and offer clear-filter actions;
  detail pages turn 404s into in-shell not-found states instead of dropping
  chrome; permission and role-restricted states remain honest.

**Workstream C - Accessibility audit**

- Add a dedicated axe route matrix spec and consolidate shared axe helper
  behavior if useful; keep existing per-spec axe assertions.
- Keyboard Playwright checks for:
  - skip link focus/move to `#main-content`;
  - emergency call bar reachable early and keyboard-usable;
  - dialogs/drawers (cart, chat, prescription decision, confirmation dialogs,
    image/preview dialogs) trap focus, close on Escape, and restore focus to
    the trigger;
  - mobile navigation;
  - staff tables/forms at 200% zoom and 320px reflow without trapped focus or
    two-dimensional scrolling where the component should reflow;
  - form error association (`aria-describedby`) and live-region announcements
    for async/status changes.
- Verify visible focus rings, colour contrast tokens in light/dark, and
  `prefers-reduced-motion` handling.
- Execute and record a manual screen-reader smoke using NVDA on Windows and
  VoiceOver on macOS (if available) for the emergency bar, intake form, staff
  prescription decision, inbox, and chat panel. Record build/date/browser/OS,
  findings, and follow-ups in the Phase 7 doc; manual results are not faked as
  automated tests.
- Fix all serious/critical axe violations and keyboard defects found.

**Workstream D - Performance and Lighthouse**

- Add a repeatable `pnpm lighthouse` (or `perf:lighthouse`) script and config
  using Lighthouse against a production build on a separate port and the real
  local API/seed. Use mobile preset, 3 runs with median aggregation, and
  explicit assertions:
  - Performance >= 0.85
  - Accessibility = 1.0
  - CLS <= 0.1
  - LCP <= 2.5 s
  - TBT <= 200 ms
- Critical public routes: `/`, `/services`, a seeded published service detail,
  `/store`, a seeded published product detail, `/blog`, a seeded published
  article, `/appointments`, and `/intake`. Resolve seeded service/product/
  article slugs dynamically from the public API so the gate is not hardcoded
  to fixture UUIDs.
- Record a baseline from the first production run, then tune budgets only if
  the baseline exposes an environmental variance and the justification is
  documented; do not silently weaken budgets.
- Fix real performance issues found (image sizing/priority, font loading,
  layout shift, oversized client JS on public routes). Confirm chat and
  `socket.io-client` stay out of the initial owner-shell bundle.
- Add the dedicated blocking CI job (section 7.6).

**Workstream E - E2E completion and CI**

- Add `e2e/chat.spec.ts` for the chat shell against a chat-enabled production
  build/real API.
- Add `e2e/ui-states.spec.ts` for real conditions: in-shell not-found for
  nonexistent/malformed resource IDs, validation errors, permission-denied
  routes, expired/invalid session redirects, filtered-empty lists, and
  honest unavailable states that require no fake API injection.
- Add `e2e/accessibility.spec.ts` for the axe route matrix and keyboard flows.
- Add representative Phase 6 flows (newsletter CSV export, article lifecycle,
  catalog publish/status) in a staff content spec or existing staff spec,
  using unique record names/slugs and no destructive edits to shared fixtures.
- Update Playwright config/CI to run against a production build/server in CI;
  keep local dev-server behavior via an env switch.
- Keep existing 6 specs and their coverage; stabilize storageState/role login
  reuse to avoid auth throttling.

**Workstream F - API gap fixes (conditional, in scope)**

- Triage every gap discovered during Workstreams A-E plus known Phase 6 gaps
  entered in the gap register.
- Implement fixes in `ruby-veterinary-api` with unit/e2e tests, permission
  checks, audit/events as appropriate, docs, OpenAPI export, and generated
  docs sync.
- Update frontend BFF handlers/schemas/types/components to use the fixed API.
- If a known Phase 6 gap is not touched by a Phase 7 acceptance criterion,
  record it in the gap register as deferred with rationale; if a Phase 7 task
  needs it, fix it in this phase.

**Workstream G - Documentation and close-out**

- Complete this plan's section 13 with delivered files, gap register outcomes,
  verification results, accessibility evidence, Lighthouse baseline, and
  remaining manual/deferred items.
- Update `frontend-architecture.md` (chat feature/transport exception,
  UI-state boundaries/primitives, accessibility/performance gates, E2E/CI
  topology, API gap protocol).
- Update `frontend-development-plan.md` (Phase 7 status/link, status header
  Phases 0-7 implemented, CI/E2E notes).
- Update accessibility documentation (audit date/evidence, manual smoke
  record, known exceptions) and runbook/README notes for E2E/Lighthouse local
  commands and seeds.
- Update API docs/domain YAML/OpenAPI if any gap fixes land; regenerate
  `contracts/openapi.json` and `src/types/api/openapi.d.ts`.

### 3.2 Out of scope

- Chat protocol, Socket.IO namespace/path, cookie behavior, AI provider,
  retention, sweeper, or server changes. No chat BFF migration.
- WhatsApp, shared-inbox feature additions, or new staff/owner product
  features.
- New product features disguised as gap fixes unless a Phase 7 acceptance
  criterion requires them; historical Phase 6 gaps remain deferred unless
  triaged in.
- Database migrations except an unavoidable, explicitly called-out additive
  migration for a discovered gap.
- Full formal third-party WCAG certification; Phase 7 records a targeted
  automated + manual audit.
- Analytics, third-party scripts, new external services, or unrelated visual
  redesign.

---

## 4. API behavior relied on and gap protocol

### 4.1 Existing API behavior relied on

- **Chat:** `POST /chat/session` creates a chat session and sets the API chat
  cookie; browser then connects to Socket.IO namespace `/chat` over
  `NEXT_PUBLIC_CHAT_SOCKET_PATH` with `auth.last_seen_seq`. Frames handled by
  the existing client (`notice`, `token`, `citation`, `done`, `error`,
  `handoff`, `staff_message`, `expired`) and error codes/messages are
  preserved exactly. No mock AI provider exists; a missing/unavailable provider
  produces the API's existing `error` frame/provider failure behavior, which
  the UI shows honestly.
- **Public read endpoints:** existing services, products, articles, and
  redirects endpoints supply seeded slugs/data for Lighthouse and E2E; the
  Lighthouse script resolves published slugs through the real API rather than
  fixture IDs.
- **Phase 6 endpoints:** all existing staff BFF/API endpoints remain the
  contract for representative content/catalog/newsletter E2E flows, including
  article status transitions (`archive: draft|published -> archived`,
  `restore: archived -> draft`, never auto-publish), product status actions,
  and newsletter CSV export.
- **Auth/session:** existing staff/owner session guards and CSRF behavior
  remain unchanged; UI-state and E2E work must not alter permissions,
  cookies, or throttles.

### 4.2 API gap register and fix protocol

The Phase 7 implementation records every discovered gap in this document's
gap register with: discovery source (UI-state audit, accessibility, perf, chat,
E2E), current API behavior, decision (fixed in Phase 7 / deferred historical),
fix summary, and verification evidence.

Fix protocol for any gap selected as in scope:

1. **Confirm the gap** against API code, docs/OpenAPI, and actual responses;
   do not infer a missing endpoint from a weak schema alone.
2. **Implement API-first:** add/adjust endpoint, DTO, permission, handler,
   state rules, and audit/events as needed, with unit/integration coverage
   including permission and negative/error cases.
3. **Docs and contract:** update `api-specification.md`, affected domain YAML,
   product coverage/API summary where counts/endpoints change, then run
   `pnpm openapi:export`, `pnpm openapi:check`, `pnpm openapi:lint` in
   `ruby-veterinary-api`; run `pnpm contract:sync` and `pnpm contract:check`
   in `ruby-veterinary-web-frontend`.
4. **Frontend wiring:** add/update BFF schemas, handlers, upstream calls,
   client, components, and tests. UI uses the real API behavior; no fallback
   fabricated data. BFF still independently checks permissions/CSRF and
   validates IDs/query/body.
5. **Seed/E2E impact:** if the fix needs fixture data, add an idempotent,
   reseed-resettable seed fixture scoped to the need; never mutate
   append-only/audit history or unrelated seed rows.
6. **Verify:** run API gates and frontend gates plus affected Playwright/E2E;
   record the outcome in the gap register and section 13.

If a gap requires a migration: pause for explicit call-out in the plan/session,
then add an additive migration, update data-model docs, verify migrate/rollback
locally/CI, and keep OpenAPI/docs/API summary synced. No destructive migration.

### 4.3 Known Phase 6 gaps (triage backlog)

These are explicitly tracked rather than silently fixed or forgotten. They are
fixed in Phase 7 if a Phase 7 acceptance criterion requires them or if the
implementation touches the affected path; otherwise section 13 must list them
as deferred with rationale.

| Known gap | Default Phase 7 treatment |
|---|---|
| No product/variant delete (deactivate/variants only); no stock-movement reversal | Fix if a Phase 7 UI-state/E2E/audit gap requires it; otherwise deferred |
| No download-file verification/confirm endpoint | Fix if catalog E2E or state audit needs honest upload confirmation; otherwise deferred |
| No admin article slug-history endpoint (public redirects only) | Fix if E2E/state work requires admin history; otherwise keep honest redirect panel and defer |
| Article cover picker beyond raw `coverObjectKey` | Fix only if required by Phase 7 flow; otherwise deferred |
| Newsletter subscriber mutations and CSV preview | Fix only if required; otherwise deferred (audit/export preserved) |
| Service/staff-profile archived state and restore | Fix only if required; otherwise keep archive-as-unpublish honest copy |
| Document per-item GET and list filters | Fix if state/E2E work requires them; otherwise deferred |
| Staff directory for non-manager content writers | Fix only if required; otherwise keep validated `usr_` input with explanation |
| Other gaps discovered during Phase 7 | Fixed in Phase 7 with protocol above; none may remain undiscovered/unrecorded |

### 4.4 Contract sync order

1. API implementation and `pnpm openapi:export` (regenerates
   `ruby-veterinary-docs/openapi/openapi.json` and domain YAML as configured).
2. API checks: `pnpm openapi:check`, `pnpm openapi:lint`, API lint/tests/build.
3. Frontend `pnpm contract:sync` refreshes `contracts/openapi.json` and
   `src/types/api/openapi.d.ts`; `pnpm contract:check` passes with no drift.
4. Frontend feature schemas mirror API class-validator constraints (lengths,
   regexes, enums, nullability, numeric bounds, strict unknown-field
   rejection).
5. Docs summary/coverage updated if endpoint/path counts change.

---

## 5. Frontend architecture and data flow

### 5.1 Feature ownership and boundaries

- **`features/chat`** owns the chat launcher/widget, client state machine,
  frame types, and chat config. Public entry is client-safe `index.ts`
  exporting `ChatMount` (and public types only if needed); no `server.ts`
  because chat has no BFF/server side. Internals are not imported outside the
  feature except tests if needed.
- **`owner-shell.tsx`** imports `ChatMount` from `@/features/chat`; no other
  shell mounts it. `auth-shell` and `staff-shell` remain chat-free.
- **`shared/`** keeps generic page-state primitives (loading/empty/error/
  not-found) and existing UI tokens/components; it never imports features.
- **Route groups** own shell-specific boundaries and composition; features
  keep their own loaders/components. No cross-feature deep imports.
- **`src/app/api/**`** remains thin re-exports; no new BFF routes for chat.
- Dependency-cruiser auto-discovers `features/chat`; `pnpm boundaries` must
  pass with no deep imports/cycles/client-to-server violations.

### 5.2 Chat invariants

Preserve exactly:

- `ChatMount` checks `process.env.NEXT_PUBLIC_CHAT_ENABLED === "true"` at the
  mount point and returns `null` when disabled; `loaded` panel uses
  `next/dynamic` with `ssr: false` and the existing `ChatLoading` fallback.
- Launcher button accessible name/expanded/controls state, tabIndex behavior
  when open, fixed positioning, and classes unchanged.
- `ChatWidget` `role="dialog"`, `aria-modal="false"`, `aria-labelledby`, Escape
  close, focus input on open, scroll-to-bottom behavior, textarea auto-height,
  status labels/colors, suggestion chips, and contact/handoff UI unchanged.
- `ChatClient` uses `process.env.NEXT_PUBLIC_API_URL ?? "http://localhost:3000/api/v1"`,
  `NEXT_PUBLIC_CHAT_SOCKET_PATH ?? "/api/v1/chat/socket.io"`, contact fallbacks
  (`+2348139640640`, `https://ruby-veterinary.com`,
  `https://calendly.com/ezeonyekachukwu97/30min`), session fetch
  `POST /chat/session` with credentials, Socket.IO options (transports
  websocket, withCredentials, reconnection timings, timeout, autoConnect,
  `auth.last_seen_seq`), listeners, visibility/online handlers, heartbeat,
  frame handlers, error copy map, and `destroy`/`restart` semantics.
- No new persistence, analytics, cookies, or env variables.

### 5.3 UI-state architecture

- Add shared primitives with accessible semantics:
  - loading state (`role="status"` / `aria-busy`, skeleton where appropriate,
    no layout-shifting surprise);
  - empty state (title/body/optional action, usable for first-run empty and
    filtered-empty with clear-filters action);
  - error state (safe heading/body, retry action wired to `reset()` or query
    refetch, error code mapping where helpful, no raw upstream message);
  - not-found state (safe copy + shell-appropriate navigation links,
    emergency copy/phoning preserved where relevant);
  - inline/banner states for forms and section failures (including partial
    enrichment omission and permission-denied panels).
- Section state must not replace the whole shell: error/loading/not-found
  boundaries live inside route-group layouts so header/emergency bar/skip link/
  nav remain visible where the shell should persist.
- Every client query uses TanStack Query states consistently: initial loading,
  background refetch indicator (do not blank existing data), error + retry,
  empty/filtered-empty. Mutations show pending/disabled, field/server errors,
  and success from real responses; refresh/invalidate from server after
  mutations.
- SSR/server page 404s call `notFound()` and render the shell's
  `not-found.tsx`; BFF 404/403/422/409 responses map to inline/not-found/
  denied states using existing error helpers.
- Do not add `Suspense`/loading boundaries in a way that makes static/ISR
  public pages dynamic; verify build output for `(site)`/`(auth)`.

### 5.4 State inventory method

For each route group and page, record and resolve:

- initial load and slow-load state;
- empty data vs filtered-empty;
- API/BFF error and retry;
- validation/client error and server field/general error;
- submit pending/success/failure, double-submit disabled;
- 404/invalid ID in-shell not-found;
- 403 permission/role denied;
- session expiry redirect;
- partial failure (e.g., prescription enrichment, optional media/images);
- honest unavailable copy for deferred API gaps.

Document the inventory in the Phase 7 implementation summary or an appendix
file if the list is long.

### 5.5 Accessibility approach

- Shared `expectNoSeriousAxe`-style helper (or reuse existing local helpers)
  asserting serious/critical violation count is zero; include tags/rules
  appropriate to existing specs.
- Route matrix for axe:
  - public: `/`, `/services`, service detail, `/store`, product detail,
    `/blog`, article detail, `/appointments`, `/intake`, `/contact`,
    `/privacy`, `/team`, `/newsletter`;
  - auth: `/login`, `/register`, `/forgot-password`, `/reset-password`,
    `/verify-email`, `/accept-invitation` (valid/invalid states where
    deterministic);
  - account/owner (signed in): `/account`, `/account/pets`, `/account/security`,
    `/account/subscriptions`, `/orders`, order detail, `/cart`, `/checkout`;
  - staff by role: `/staff/login`, `/staff`, permitted workspaces (manager and
    veterinarian), `/staff/denied`.
- Keyboard spec covers real focus behavior with `page.keyboard` and
  `expect(locator).toBeFocused()`, dialog name/escape/restore, skip link, and
  emergency bar visibility/order. Avoid brittle DOM-order assertions beyond
  the required early tab stops.
- Manual screen-reader smoke record lives in the plan/architecture/accessibility
  docs with date, OS/browser/screen reader, routes/steps, findings, and
  follow-ups.

### 5.6 Performance approach

- Measure only production build (`next build` + `next start`), not `next dev`.
- Lighthouse script starts/uses local API/seed, resolves published slugs from
  public API, runs mobile Lighthouse with 3 samples, asserts budgets, writes
  reports to an ignored temp/report location, and exits non-zero on failure.
- Inspect initial owner-shell JS to confirm chat/socket.io remains deferred;
  inspect public routes for image/font/CLS issues.
- Prefer fixing real issues over adding new dependencies; any dependency added
  for Lighthouse tooling must be a devDependency and lockfile-updated.

### 5.7 CI and E2E architecture

- Main CI `frontend-e2e` job builds the frontend in CI with production env
  (`NEXT_PUBLIC_API_URL`, storage/media origins, `NEXT_PUBLIC_CHAT_ENABLED=false`,
  etc.), starts the production server via Playwright's `webServer` command
  (`pnpm start`) or equivalent, and runs Playwright against the already
  started API/seed stack.
- Local `pnpm test:e2e` keeps `pnpm dev` unless
  `PLAYWRIGHT_USE_PROD_SERVER=1` (or similar) is set; document both.
- Chat spec runs in a separate CI step/job with its own production build
  (`NEXT_PUBLIC_CHAT_ENABLED=true`) and chat-enabled browser env; it uses the
  same API stack but does not change default spec builds.
- New dedicated `frontend-lighthouse` CI job starts Postgres/SeaweedFS/API
  (with seed, test env, `JOBS_ENABLED=false`, etc.), builds and starts the
  production frontend, and runs the blocking Lighthouse script. Keep existing
  `frontend` and `contract` jobs unchanged except for any needed contract
  updates.
- Auth throttling: reuse storageState/role setup, keep specs serial where
  needed, and do not modify API throttles.

---

## 6. Route and file changes

### 6.1 Chat feature move

```text
src/components/chat/ChatMount.tsx      -> src/features/chat/components/chat-mount.tsx
src/components/chat/ChatWidget.tsx     -> src/features/chat/components/chat-widget.tsx
src/lib/chat/chat-client.ts            -> src/features/chat/api/chat-client.ts
src/lib/chat/types.ts                  -> src/features/chat/api/types.ts
new src/features/chat/config.ts        # same env keys/defaults/contact fallbacks
new src/features/chat/index.ts         # export ChatMount (+ public types if needed)
src/app/_components/owner-shell.tsx    # import { ChatMount } from "@/features/chat"
```

Delete old `src/components/chat/` and `src/lib/chat/` after all imports move.
Do not rename CSS classes or public component/type names.

### 6.2 Shared state primitives and route boundaries

Likely files (names follow existing shared components conventions):

```text
src/shared/components/...              # shared page-state primitives/barrel exports
src/app/(site)/not-found.tsx           # route-level not-found inside owner shell
src/app/(site)/loading.tsx             # existing; review
src/app/(site)/error.tsx               # existing; review
src/app/(auth)/loading.tsx             # new
src/app/(account)/not-found.tsx        # new, shell-preserving
src/app/(commerce)/loading.tsx         # new
src/app/(commerce)/error.tsx           # new
src/app/(commerce)/not-found.tsx       # new
src/app/(staff)/staff/(protected)/loading.tsx   # new
src/app/(staff)/staff/(protected)/error.tsx     # new
src/app/(staff)/staff/(protected)/not-found.tsx # new
src/app/(staff)/staff/login/... or fallback for login errors (new as needed)
```

Notes:

- `error.tsx` files are client components and render shared `RouteError`/error
  state inside the shell; keep `reset()` retry and safe copy.
- Do not move or duplicate `global-error.tsx`/root `not-found.tsx`.
- Review page components for filter-preserving empty states, 404 mapping, and
  partial-failure sections; update as needed.

### 6.3 E2E, Lighthouse, and CI files

```text
e2e/chat.spec.ts                       # new, chat-enabled build
e2e/ui-states.spec.ts                  # new
e2e/accessibility.spec.ts              # new
e2e/staff-content.spec.ts              # new or extend staff specs for Phase 6 flows
e2e/helpers/...                        # shared storageState/fixture helpers if useful
playwright.config.ts                   # prod-server mode, chat project/config if split
playwright.chat.config.ts (optional)   # dedicated chat-enabled run
scripts/lighthouse-check.mjs           # new: resolve slugs, run LHCI/lighthouse, assert
lighthouserc.cjs (or config)           # budgets/settings
package.json                           # add lighthouse devDependency + script if needed
.github/workflows/ci.yml               # prod-build E2E, chat build step/job, lighthouse job
```

### 6.4 API companion changes (conditional)

Files depend on gaps found. Expect existing module/controller/service/repository
patterns with tests in `ruby-veterinary-api`, docs updates in
`ruby-veterinary-docs`, `pnpm openapi:export` regenerating
`ruby-veterinary-docs/openapi/openapi.json` and domain YAML, and frontend
`contracts/openapi.json` + `src/types/api/openapi.d.ts` updated via
`pnpm contract:sync`. No new endpoint is added speculatively.

---

## 7. Testing and CI

### 7.1 Chat tests

- **Unit (`tests/unit/chat.test.ts` or similar):** mock `socket.io-client` at
  module boundary. Cover `readChatConfig` env/default/contact fallbacks;
  `ChatClient` session creation (success, 429/403/network), socket connect/
  disconnect/reconnect/error handling, seq cursor updates, token streaming/
  final, citations, done, error codes/messages, blocked states, handoff
  states, staff messages, expiry, send/requestHandoff offline behavior,
  restart/destroy, visibility/online/heartbeat listeners (with fake timers),
  and no invented state.
- **Component (`tests/components/chat.test.tsx`):** `ChatMount` returns null
  when disabled; enabled shows launcher; widget lazy-loads on click and not
  before; open/close/Escape/focus-return behavior; dialog labels/roles;
  suggestion chips fill/send; blocked composer; handoff request; contact
  fallback display; status live announcements.
- **Playwright (`e2e/chat.spec.ts`):** against chat-enabled production build
  and real API:
  - launcher visible on public/owner route, not on staff/auth shell;
  - before click no socket/widget chunk loaded (inspect requests/DOM);
  - click opens panel, real `/chat/session` succeeds and Socket.IO connection
    is established (or if no provider, session still establishes);
  - send a message and assert the honest provider-unavailable/error state
    appears, not a fabricated assistant answer;
  - close/Escape restores focus to launcher; handoff control shows expected
    requested state from API/UI; contact phone/link visible.
  - Do not assert streamed model output in CI; document the local AI-key smoke.

### 7.2 UI-state tests

- **Component/RTL:** shared primitives render accessible headings/status/
  error/retry/filtered-empty/not-found semantics, retry callback wired, no raw
  messages; page components show consistent states for empty/filtered/error/
  permission/404/partial enrichment where unit-testable.
- **Playwright (`e2e/ui-states.spec.ts`):** real conditions only:
  - nonexistent/malformed product/article/service IDs produce in-shell
    not-found state (not a global crash), with navigation/emergency chrome;
  - validation errors on representative auth/owner/staff forms render
    associated errors and preserve input;
  - filtered-empty lists show clear-filter action and preserve filters;
  - forbidden staff route redirects to `/staff/denied` with honest copy;
  - expired/invalid session redirects to login with accurate `returnTo` where
    existing guards support it;
  - partial-failure/unavailable sections show honest copy (where a deterministic
    real condition exists without mocking API).
- Do not add mock API responses to Playwright for state tests.

### 7.3 Accessibility tests

- Run axe route matrix in `e2e/accessibility.spec.ts`; assert zero
  serious/critical violations on each listed route with relevant roles/
  sessions. Existing per-spec axe assertions remain or delegate to a shared
  helper.
- Keyboard Playwright checks as listed in section 5.5; test real focus with
  keyboard, dialog focus trap/restore/Escape, skip link, emergency call bar,
  form error association, and staff table/zoom/reflow behavior.
- Manual screen-reader smoke documented with concrete outcomes; failures
  turned into fixes or documented known limitations with follow-up.

### 7.4 Lighthouse and performance tests

- Script `pnpm lighthouse` (local) and CI job both run against production
  build/server with real seeded API.
- Assert all budgets from section 2 across the critical public route set;
  reports saved as CI artifact on failure (and optionally always).
- Capture baseline numbers (Performance, Accessibility, CLS, LCP, TBT) in
  section 13. Confirm chat/socket.io not in initial bundle via build output/
  bundle check or request inspection.
- Verify public static/ISR pages still build as static/ISR after state boundary
  additions.

### 7.5 E2E completion and Phase 6 flows

- `e2e/chat.spec.ts`, `e2e/ui-states.spec.ts`, `e2e/accessibility.spec.ts` as
  above.
- Add representative Phase 6 flows using seeded manager (`grace@...` /
  `catalog-manager-dev-2026`) or veterinarian as appropriate and existing real
  APIs:
  - **Newsletter CSV export:** open `/staff/publishing/newsletter`, verify
    counts/list from real API, apply a filter, trigger export, capture download
    with safe filename (`newsletter-subscribers.csv`), verify CSV content-type/
    header/rows reflect filtered real data without logging emails; also verify
    a real error path if deterministic (e.g., without faking responses, avoid
    if no deterministic trigger).
  - **Article lifecycle:** create a uniquely named/slugged draft via
    `/staff/publishing/new`, save, publish, verify public article page/status,
    archive, restore to draft (never auto-publish), and verify status in staff
    list/detail. Avoid deleting published/archived records if API forbids;
    unique timestamped name/slug keeps reruns safe. If cleanup is needed, use
    API-supported delete only for never-published drafts.
  - **Catalog publish/status flow:** create a uniquely named product draft
    through `/staff/catalog/new`, fill required sellable fields via UI to reach
    a publishable state, submit review/publish through real status actions, and
    verify status/blockers reflect API responses. Prefer creating a simple/
    virtual product (no variant/media gates) so the flow is deterministic;
    verify an unfinished draft shows real blockers/transition errors inline.
- Keep existing specs passing with production build; adjust timeouts only as
  needed for prod server (should be faster than dev) without weakening
  assertions.
- Re-seed notes for local reruns remain accurate (Rx/inbox fixtures); new
  tests create unique records rather than depending on fixed seeded rows.

### 7.6 CI changes

- Keep `frontend` and `contract` jobs.
- Update `frontend-e2e`:
  - after install API/frontend dependencies and Playwright Chromium, run
    `pnpm build` in `ruby-veterinary-web-frontend` with production `NEXT_PUBLIC_*`
    env (`NEXT_PUBLIC_API_URL=http://localhost:3000/api/v1`,
    `NEXT_PUBLIC_CHAT_ENABLED=false`, etc.) after starting API/seed;
  - run Playwright against `pnpm start` server (prod mode); pass existing env
    overrides.
  - add chat-enabled build/run step or separate job (`NEXT_PUBLIC_CHAT_ENABLED=true`)
    for `e2e/chat.spec.ts`; do not alter the default build's chat-disabled
    state.
- Add `frontend-lighthouse` job:
  - start docker compose postgres/seaweedfs (and mailpit if needed) + API with
    seed/test env (reuse e2e env pattern; `JOBS_ENABLED=false`, JSON email,
    storage creds, etc.);
  - install Node/pnpm/API/frontend deps, build frontend production with
    required env (`SESSION_ENCRYPTION_KEY`, origins, `NEXT_PUBLIC_*`, etc.),
    start `pnpm start` on a distinct port or standard 3001 with API running;
  - run `pnpm lighthouse` (script resolves seeded public slugs and asserts
    budgets), upload report artifact on failure.
- Ensure new jobs are wired into branch protection/CI expectations as blocking
  jobs; keep them reasonably independent to avoid duplicating heavy stacks
  where feasible.
- Local commands documented in README/runbook: production-mode E2E env,
  Lighthouse prerequisites (Postgres/API/seed/frontend build), chat-enabled
  build/run for chat spec, and reseed steps.

### 7.7 API gap fix tests

For every gap fixed: API permission matrix, validation/unknown fields,
state/error paths, audit/event assertions where applicable, unit/integration
and API e2e coverage per existing repo patterns; frontend BFF tests for
permission/CSRF/validation/error mapping, component tests for real UI state,
and Playwright coverage where the gap maps to an E2E flow. Run
`openapi:export`/`check`/`lint` and frontend `contract:sync`/`contract:check`.

---

## 8. Documentation updates

- Complete `ruby-veterinary-docs/implementations/frontend/phase-7-chat-refactor-and-polish.md`
  section 13 with implementation summary, delivered files, API gap register
  outcomes, verification results, accessibility manual smoke record, Lighthouse
  baseline, and deferred items.
- `frontend-development-plan.md`: link this plan under Phase 7; update status
  header/checklist to Phases 0-7 implemented after delivery; note API gap fixes,
  production-build E2E, chat E2E scope, Lighthouse gate, and any deferred gaps.
- `frontend-architecture.md`: update feature list (`features/chat`), direct
  chat transport exception, UI-state primitives/boundaries and shell
  preservation, accessibility/Lighthouse gates, E2E/CI topology, API gap fix
  protocol, and add a Phase 7 architecture/delivery section.
- `ui-ux/accessibility.md` (and/or Phase 7 doc): record audit date/evidence,
  automated/keyboard coverage, manual NVDA/VoiceOver smoke results, known
  limitations/follow-ups.
- API docs if gap fixes land: `api-specification.md`, affected domain YAML,
  `implementations/product-coverage.md`, `implementations/api/api-implementation-summary.md`
  endpoint/path/tag counts, and regenerated `openapi/openapi.json`; frontend
  generated contract files updated via `pnpm contract:sync`.
- README/runbook local notes for E2E production mode, chat-enabled build,
  Lighthouse command/prereqs, and seed/reseed behavior.

---

## 9. Implementation order

1. **Docs plan:** finalize this plan and add the Phase 7 link/status notes in
   the development plan (implementation status updated after delivery).
2. **Chat refactor (unblocked):** move files into `features/chat`, preserve
   behavior/env/protocol/lazy-load, update owner shell import, delete old
   paths, add unit/component tests; run lint/boundaries/typecheck/tests.
3. **Shared UI-state primitives and route boundaries:** add shared state
   components, group `loading`/`error`/`not-found` files, review static/ISR
   build behavior, add component tests.
4. **Page-by-page state inventory and fixes:** audit all route groups; fix
   empty/filtered/error/404/permission/partial states; add `e2e/ui-states.spec.ts`
   and update component tests.
5. **Accessibility pass:** axe route matrix spec, keyboard Playwright specs,
   contrast/reduced-motion review, fix findings; run manual screen-reader smoke
   and record results.
6. **API gap triage/fixes (ongoing as discovered):** record gaps, fix API-first
   where in scope, sync OpenAPI/contract, wire frontend and tests; revisit after
   E2E/perf/state audits to ensure no uncovered gap remains.
7. **Performance/Lighthouse:** add script/config/devDependency, build production
   locally against seeded API, capture baseline, fix issues, add CI job.
8. **E2E completion and CI:** add chat spec, Phase 6 representative flows,
   production-build CI E2E changes, chat-enabled step/job; run full Playwright
   suite locally/against production build and fix stability.
9. **Documentation and final gates:** update architecture/development plan/
   accessibility doc/README/runbook, complete section 13 with all evidence and
   gap register outcomes, run all API/frontend/docs gates, commit in sequence:
   docs plan/changes, API fixes (if any), frontend, docs summary if separate,
   root submodule pointers.

---

## 10. Verification gates

- **Frontend:** `pnpm lint`, `pnpm boundaries`, `pnpm contract:check`,
  `pnpm typecheck`, `pnpm test`, `pnpm build`,
  `pnpm exec playwright test --list`; full Playwright suite against local real
  stack (production build mode where practical) including new specs; chat spec
  against chat-enabled build; `pnpm lighthouse` against production build/API.
- **API (if companion fixes land, and generally for regression if touched):**
  `pnpm lint`, `pnpm test -- --runInBand`, `pnpm build`,
  `pnpm openapi:export`, `pnpm openapi:check`, `pnpm openapi:lint`, full API
  e2e (`pnpm test:e2e -- --runInBand`) where changes warrant; seed verification
  if seed changes.
- **CI:** frontend lint/boundaries/contract/typecheck/test/build; production
  E2E + chat step/job; blocking Lighthouse job; contract job
  (`openapi:export`/`openapi:check`).
- **Docs:** links, gap register complete with no unfixed Phase 7 gaps, route/
  boundary table, accessibility evidence (automated + manual), Lighthouse
  baseline/budgets, CI/E2E commands, API docs/OpenAPI sync if changed.
- **Manual smoke:** chat launcher/widget behavior with chat enabled (and
  disabled); skip link/emergency bar; dialogs focus trap/restore; shell-
  preserving not-found/error states; POS keyboard navigation; every new E2E
  flow works against local seeded API; no secrets/tokens/signed URLs/emails/
  CSV contents logged or rendered unsafely.

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Chat migration accidentally changes protocol/cookie/lazy behavior | Move code without logic changes, preserve names/env/defaults, assert behavior with unit/component tests and request inspection; no BFF conversion; compare frame/options/config before/after |
| Chat E2E depends on unavailable AI provider | Run against chat-enabled build and assert real session/honest error state; do not fake assistant replies; unit-test frame state machine; document local AI-key smoke gap |
| Adding `loading.tsx`/`error.tsx`/`not-found.tsx` changes static/ISR or drops shell chrome | Place boundaries inside group layouts, verify build route output and shell in browser tests; error boundaries only wrap pages; keep root fallbacks |
| UI-state pass expands into redesign/scope creep | Use route inventory, fix concrete state defects only, no arbitrary visual changes; document deferred gaps |
| Axe false positives or noisy findings lead to blanket disables | Fix real issues in components/tokens; if an exception is unavoidable, document specific rule/element rationale; keep zero serious/critical target |
| Manual screen-reader smoke is not executed or not recorded | Schedule NVDA/VoiceOver pass with concrete routes/steps, record date/OS/browser/findings; mark unavailable environments honestly as gap with follow-up |
| Lighthouse flakiness or budgets too tight/loose | Production build only, 3 runs/median, conservative standard budgets, pin runner env, record baseline and justification for any calibrated changes |
| CI E2E production build env differs (NEXT_PUBLIC_* inlined at build) | Build with all required NEXT_PUBLIC_* and server env in CI; document local prod-mode command; test chat-enabled separate build |
| New E2E data mutations break reruns/shared fixtures | Unique timestamped names/slugs, avoid deleting published/archived records, use never-published delete only where allowed, keep seed untouched or add idempotent fixture only if unavoidable |
| Auth throttle exhausted by added specs/logins | Reuse role storageState/global setup, keep serial where needed, isolate chat/public specs, do not change API throttles |
| API gap fixes balloon scope or introduce migrations | Triage explicitly in gap register; fix only in-scope/blocking gaps via API-first protocol; prefer no migration; call out any migration before implementing; document deferred historical gaps |
| Contract/OpenAPI drift when gap fixes land | API docs/OpenAPI export first, then frontend contract sync; `openapi:check` and `contract:check` in gates |
| Production CI stack duplication/timeouts | Share patterns/env from existing e2e job, keep Lighthouse job focused on required services, cache pnpm, use reasonable timeouts; upload artifacts on failure |

---

## 12. Assumptions and implementation checks

1. The chat protocol/cookie/env behavior stays exactly as implemented today;
   no AI provider configuration exists in CI, and `NEXT_PUBLIC_CHAT_ENABLED` is
   a build-time inline value, so chat E2E uses a separate chat-enabled build.
2. Lighthouse runs against production build/server and seeded API; critical
   public route slugs are resolved dynamically from public API responses.
3. Shared page-state primitives live in `shared/` and features never import
   `src/app/`; route group boundaries are composed in `src/app` and preserve
   shells.
4. New Playwright specs use real API/BFF responses; no mocking in Playwright.
   Component/unit tests may mock transport at their existing boundaries.
5. API gap fixes are API-first and include docs/OpenAPI/frontend contract
   sync; no migration unless explicitly called out; no speculative endpoints.
6. Known Phase 6 gaps are tracked and only fixed when required by Phase 7 or
   otherwise explicitly listed as deferred with rationale in section 13.
7. Existing owner/staff flows and permissions remain unchanged; new work does
   not lower security, CSRF, session, throttle, or no-store behavior.
8. Local services (Postgres, SeaweedFS, optionally Mailpit, API, frontend) are
   available for real verification; CI stack env mirrors the existing e2e job
   plus required build env.
9. Accessibility manual smoke is a documented manual step, not an automated
   Playwright assertion; automated tasks cover axe/keyboard only.
10. Files/report artifacts from Lighthouse/Playwright are ignored and not
    committed; plan/architecture/accessibility docs are updated with results.

---

## 13. Implementation and verification summary

Implemented on 2026-12-31 and 2027-01-01.

### Delivered chat refactor

- Chat moved into the standard feature shape:
  `src/features/chat/api/chat-client.ts` + `types.ts`, `config.ts`,
  `components/chat-mount.tsx` + `chat-widget.tsx`, and a client-safe `index.ts`
  exporting only `ChatMount` and public message/state types. The legacy
  `src/components/chat/*` and `src/lib/chat/*` paths were deleted; the owner
  shell imports only `@/features/chat`.
- Protocol, frame handling, `seq` cursor, reconnect/backoff, visibility/online
  recovery, heartbeat, contact fallbacks, and the API-set `rv_chat_session`
  cookie are unchanged. `POST {NEXT_PUBLIC_API_URL}/chat/session` and the
  Socket.IO `/chat` connection remain the documented direct-browser exception
  to the BFF-only JSON rule. No chat BFF route or `server.ts` was added.
- The launcher still ships in the owner shell; the widget module (and
  `socket.io-client`) is fetched from the click handler with a manual dynamic
  `import("./chat-widget")` rather than a top-level `next/dynamic`, because
  Turbopack preloaded the dynamic chunk into the initial HTML script list. The
  initial bundle check confirms the widget/socket chunk is absent on
  first load and appears only after the visitor opens chat.
- Escape now closes the panel from a document-level listener as well as while
  focus is inside the panel (after sending, the disabled submit button can move
  focus to the body). Closing/Escape restores focus to the launcher.
- Chat is mounted only in `OwnerShell`; auth and staff shells render no
  launcher.

### Delivered UI-state pass and accessibility fixes

- Added shared `shared/components/clinic/page-state.tsx` primitives
  (`LoadingState` incl. compact variant, `EmptyState`, `FilteredEmptyState`,
  `ErrorState`, `NotFoundState`) and exported them from the shared barrel; wired
  loading/error/not-found boundaries for `(auth)`, `(account)`, `(commerce)`,
  `(staff)/staff/(protected)`, `(staff)/staff/login`, plus in-shell
  `(site)/not-found.tsx` and existing error boundaries migrated to shared
  `ErrorState`/`NotFoundState`. Error boundaries remain inside active shells;
  root/global fallbacks are unchanged.
- Reviewed `(site)/loading.tsx`: the existing route-group boundary streamed a
  fallback ahead of page content and caused Lighthouse simulated LCP > 4 s on
  `/store` and `/blog/[slug]`. It was removed so public pages paint their
  content directly (per 5.3's rule against loading boundaries that harm public
  rendering); loading states for public pages use shared query/page states, and
  the dynamic auth/account/commerce/staff shells keep their loading boundaries.
  Build output confirms public index pages remain static/ISR and dynamic detail
  routes remain server-rendered.
- Filtered-empty lists gained clear-filter actions in catalog, publishing,
  clinic services, staff profiles, operations alerts and client roster.
- Error display is hardened: `getErrorMessage` only renders `AppError.message`
  or explicit `UserFacingError.message` (new class), otherwise the caller's safe
  fallback; client guard throws in downloads/media/documents/articles were
  converted to `UserFacingError` so raw programmer errors cannot leak.
- Accessibility findings fixed in components/tokens (not exclusions):
  `ConfirmDialog` and `Sheet` now restore focus to the trigger on close even
  without a Radix Trigger (controlled dialogs), `ConfirmDialog` keeps initial
  focus on Cancel; chat Escape is global; disabled buttons no longer use
  opacity-50 (the axe contrast failure), light `--color-error-strong` was
  darkened to `#c4471d` (white text ratio ≥ 4.5:1), `StatePanel` supports an
  `h1` heading for invalid reset/invitation states, card titles are `h2` to
  avoid skipped heading levels, and the article-card fixed height was removed
  (it caused an oversized featured card/overlapping targets).
- Dark mode now applies `dark:` utilities consistently under both the
  explicit `.dark` class and OS `prefers-color-scheme: dark`, matching the
  existing OS dark token block; Playwright dark-mode axe checks pass on public
  routes. `AddToCartPanel` waits for hydration before switching from the
  server-rendered pending button so a fast shared auth query cannot leave the
  button stuck; `ProductStatusPanel` keys publish-blocker/error snapshots to
  the server product so fixed details clear stale blockers after refetch.
- Performance: added `sideEffects` handling for barrel tree-shaking (`*.css`),
  removed unused global Toaster/Tooltip providers, replaced `public-env` Zod
  validation with plain checks, simplified `NewsletterForm` to manual
  validation without RHF/Zod, lazy-loaded the cart drawer module, disabled
  route prefetch on public links (prefetch was evaluating appointments/login
  form chunks on every public page), and fixed the article-card height/featured
  layout. Client care forms validate with `features/care/api/validation.ts`
  (plain validators mirroring the authoritative BFF Zod schemas, with native
  species/urgency selects) so appointments/intake no longer ship the Zod
  runtime. `ProductDetailView` receives its markdown description as a
  server-rendered `ReactNode` slot from the product page, keeping
  react-markdown/remark/hast out of the product client chunk (~45 KiB gzip
  reduction). Final default-build initial script payloads (sum of gzip chunks
  referenced by HTML including Next's 39 KiB nomodule polyfill): home 212 KiB,
  blog/blog-article 212 KiB, product detail 226 KiB, store 232 KiB, intake
  238 KiB, appointments 239 KiB, down from ~534 KiB. The route-specific Zod
  chunk is absent from appointments/intake and the markdown pipeline is absent
  from product client scripts; remaining large chunks are React/Next runtime
  and route-specific interactive islands.

### API gap register outcomes

| # | Discovery | Current behavior | Decision | Fix / evidence |
|---|---|---|---|---|
| 1 | Chat E2E (browser `POST /chat/session` with credentials) | REST CORS allowed origins but omitted `Access-Control-Allow-Credentials`, so preflight blocked the cookie-bearing chat session while Socket.IO gateway set credentials. | **Fixed in Phase 7** | `app.factory.ts` enables CORS with `credentials: true`; `test/m15.e2e-spec.ts` asserts allowed preflight/GET credentials header and blocked origin has no allow-origin. No OpenAPI change (CORS is runtime middleware). |
| 2 | Catalog publish E2E (category select in product create) | Admin and public product-category trees returned bare UUIDs, while the API identifier convention/OpenAPI shape and frontend `categoryIdSchema` require `pcat_<uuid>`; product create failed BFF validation with `Invalid product category id.` | **Fixed in Phase 7** | `catalog-tree.ts` formats category/parent IDs as `pcat_<uuid>`; `test/catalog-onboarding.e2e-spec.ts` asserts prefixed admin/public category IDs, parent-child relation, and product `category.id`; frontend catalog create/publish E2E passes. No migration/OpenAPI shape change. |
| 3 | Catalog publish E2E (external product draft) | Plan assumed create could omit `externalUrl` and leave both URL/button blockers; the existing documented shape invariant requires `externalUrl` on create/update (`product-shape.ts`, catalog onboarding runbook). | **Not a gap — corrected test assumption** | E2E creates the external draft with a valid `externalUrl` and blank `buttonText`, exercises the real publish `PRODUCT_NOT_SELLABLE` blocker (`EXTERNAL_BUTTON_REQUIRED`), edits button text via the overview form, sees blockers clear to 0, then publishes. |
| 4 | Chat E2E (offline provider behavior) | Plan 7.1 wording implied send always shows provider-unavailable; without `OPENAI_API_KEY` the API intentionally uses deterministic `FallbackLlmAdapter` (quoted clinic excerpt or honest unsure/contact reply). Provider failure is reachable by requesting handoff (provider thread open skipped) and sending again, which emits `PROVIDER_ERROR`. | **Not a gap — corrected E2E assumption** | `e2e/chat.spec.ts` asserts the deterministic grounded/unsure fallback reply for the first message and the real `PROVIDER_ERROR` copy (`Staff messaging is unavailable right now...`) after handoff; streaming/citations/staffed replies stay covered by unit/component tests and local AI-key smoke. |
| 5 | Staff/content E2E (catalog status panel) | After a publish rejection, the panel kept local blocker/error state after product refetch, showing stale blockers and an old alert after details were fixed. | **Fixed in Phase 7 (frontend)** | `ProductStatusPanel` derives blockers/error from keyed snapshots tied to the server product; E2E verifies blockers 1 → 0 and publish after overview save. |

Known Phase 6 gaps from 4.3 remain deferred with the existing honest UI copy
because Phase 7 acceptance did not require them: product/variant delete
(deactivate only), stock-movement reversal, download-file verification/confirm,
admin article slug history, article cover picker beyond `coverObjectKey`,
newsletter subscriber mutations/CSV preview, service/staff-profile archive
restore, document per-item GET/list filters, and non-manager staff directory.
No new API seed fixture was added; existing `seed:e2e-rx-fixture` and
`e2e-inbox-fixture` remain reseed-resettable.

### E2E, CI, and tooling changes

- `e2e/chat.spec.ts` + `playwright.chat.config.ts` + `pnpm test:e2e:chat` run
  only against the chat-enabled production build (`NEXT_PUBLIC_CHAT_ENABLED`
  is build-inlined); default `playwright.config.ts` excludes chat and runs against
  the production build when `PLAYWRIGHT_USE_PROD_SERVER=1`. E2E specs use a
  unique forwarded client IP per spec so auth/chat throttle buckets do not
  collide across the expanded suite; production session cookies use
  `__Host-rv_session` (specs switch on `PLAYWRIGHT_USE_PROD_SERVER`).
- Added `e2e/ui-states.spec.ts` (in-shell not-found with emergency chrome,
  validation associations/preserved input across auth/owner/staff forms,
  filtered-empty clear actions, forbidden staff redirect, stale session
  `returnTo`), `e2e/accessibility.spec.ts` (axe route matrix across public,
  auth, owner account/cart/checkout/order and staff roles, keyboard skip link/
  emergency bar/dialog trap/Escape/restore/form errors, 320 px + 200% reflow,
  reduced motion), and `e2e/staff-content.spec.ts` (real newsletter
  counts/filter/CSV export download, article create→publish→archive→restore,
  external product draft→blocker→edit→publish).
- Added `scripts/lighthouse-check.mjs` + `lighthouse`/`chrome-launcher`
  devDependencies: resolves seeded public slugs from the API, runs mobile
  Lighthouse 3 samples/route, median budgets Performance ≥0.85,
  Accessibility = 1.0, CLS ≤0.10, LCP ≤2500 ms, TBT ≤200 ms, checks initial
  chunks for chat widget/socket markers, writes ignored
  `lighthouse-report/` JSON, exits non-zero on failure.
- Added Redis to `infrastructure/docker-compose.dev.yml` and the CI dependency
  wait; `frontend-e2e` now builds the production frontend (chat disabled), runs
  the default suite against `next start`, then rebuilds chat-enabled and runs
  the chat spec. Added blocking `frontend-lighthouse` job with the real
  Postgres/SeaweedFS/Mailpit/Redis stack, API seed, production build/server and
  Lighthouse budget gate; both upload failure artifacts.

### Verification evidence

- API: `pnpm build` passed, `pnpm lint` passed, `pnpm test` 53 suites /
  315 tests passed; `pnpm test:e2e -- m15.e2e-spec.ts` 5/5 passed and
  `pnpm test:e2e -- catalog-onboarding.e2e-spec.ts` 14/14 passed (the CORS
  credentials and category ID prefix fixes are covered there). No OpenAPI
  endpoint/schema changed, so `openapi:export/check/lint` and frontend
  `contract:check` remain unchanged and were not regenerated.
- Frontend gates: `pnpm lint`, `pnpm boundaries` (627 modules, 0 violations),
  `pnpm typecheck`, `pnpm build`, full Vitest (46 files / 387 tests) passed;
  production E2E and Lighthouse evidence are recorded below.
- Playwright production build: default suite 42 tests passed after fixing
  duplicate robots meta strictness, reseeding stateful seed fixtures, and
  fixing the checkout mock-gateway navigation race in
  `e2e/accessibility.spec.ts` (fulfill a local mock page and wait for the
  redirect before opening the order); `e2e/chat.spec.ts` 3/3 passed on the
  chat-enabled production build.
- Lighthouse (final local single-sample run, `LIGHTHOUSE_RUNS=1`, default
  production build + seeded API, Windows host under heavy unrelated CPU/memory
  contention): initial bundle check passed (15 scripts, no chat/socket.io
  markers). Accessibility = 1.00 and CLS ≤ 0.001 on all 9 routes; LCP ranged
  639–1407 ms. `/` passed every budget (performance 0.98, LCP 1263 ms, CLS
  0.000, TBT 160 ms). The remaining routes exceeded the 200 ms local TBT budget:
  `/services` perf 0.95/TBT 273 ms; `/services/consultation` 0.84/637 ms;
  `/store` 0.80/843 ms; `/store/flea-tick-spot-on` 0.80/840 ms; `/blog`
  0.90/418 ms; `/blog/[slug]` 0.80/860 ms; `/appointments` 0.94/295 ms;
  `/intake` 0.94/290 ms. The script exited non-zero for those TBT/performance
  budgets. TBT varied strongly between same-build routes under host load (for
  example home passed at 160 ms while equal-weight article/detail pages spiked
  to 840–860 ms), and the earlier local single-sample run also stayed above the
  200 ms TBT budget on most routes even after Zod removal (appointments 231 ms,
  intake 278 ms, home 372 ms). No local Lighthouse pass is claimed; the
  blocking CI `frontend-lighthouse` job runs 3-sample medians on a clean runner.
  The exact local run is preserved in the ignored `lighthouse-report/`
  directory and the summary above is reflected in `frontend-architecture.md`
  §10.7 and `ui-ux/accessibility.md`.
- Manual screen-reader smoke: **not performed in this automated environment**;
  the concrete NVDA/VoiceOver checklist and outstanding manual verification
  status are recorded in `ruby-veterinary-docs/ui-ux/accessibility.md`. No
  manual screen-reader claim is made here.
