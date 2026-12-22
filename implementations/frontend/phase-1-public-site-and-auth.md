# Phase 1 — Public Site and Auth Implementation Plan

> **ruby-veterinary Documentation**
>
> **Document:** Phase 1 — Public Site and Auth Implementation Plan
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

This document is the implementation plan for Phase 1 of the frontend
[Frontend Development Plan](./frontend-development-plan.md), built on the
Phase 0 foundation and [Frontend Architecture](./frontend-architecture.md).

Phase 1 delivers the public, emergency-first website and auth flows:

- homepage, services, team, contact, blog, newsletter and privacy;
- login, register, forgot/reset password, verify email and staff login;
- email verification gate messaging and resend flow;
- real appointment-request form on the contact page;
- API-owned slugs for SEO-friendly team profile URLs;
- loading, error, empty and degraded states;
- Playwright + axe coverage and full-stack CI.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Team profile URLs | **API-owned slug.** Add `slug` to staff profiles and public `GET /staff/{slug}`. Frontend routes are `/team` and `/team/[slug]`. |
| Contact page form | Real persisted form backed by `POST /appointment-requests` through a BFF route. No fake generic contact inbox. Phone/email remain for general enquiries. |
| Newsletter redirects | Align API defaults/env examples to `/newsletter/confirm` and `/newsletter/unsubscribe`. |
| Local origins | Frontend dev runs on `http://localhost:3001`; API on `http://localhost:3000`. API `APP_PUBLIC_URL` defaults/examples point to `http://localhost:3001`. |
| Privacy copy | Draft static privacy/cookie-notice copy covering essential session cookies, account/newsletter data, data rights and clinic contact. Marked for owner/legal review. |
| Staff login | Staff-only BFF login enforcement. Owner `/login` redirects authenticated staff to `/staff`. |
| Email verification | Non-blocking messaging with resend, verify page and cached session flag update. No invented hard login block. |
| Playwright | Add full-stack E2E CI job now (Postgres/SeaweedFS/Mailpit + API + frontend + Playwright/axe). |
| Contact form features | Fields: contact name, phone (E.164), email, pet name, species, reason/description, urgency, optional preferred window, consent. |

---

## 3. Scope

### 3.1 In scope

- Public routes:
  - `/`
  - `/services`, `/services/[slug]`
  - `/team`, `/team/[slug]`
  - `/contact`
  - `/blog`, `/blog/[slug]`, `/blog/category/[slug]`, `/blog/tag/[slug]`
  - `/newsletter`, `/newsletter/confirm`, `/newsletter/unsubscribe`
  - `/privacy`
- Auth routes:
  - `/login`, `/register`, `/forgot-password`, `/reset-password`,
    `/verify-email`, `/staff/login`
- BFF routes:
  - existing `/api/auth/{login,logout,session,refresh}`
  - new `/api/auth/{register,forgot-password,reset-password,verify-email,resend-verification,staff/login}`
  - new `/api/newsletter/subscribe`
  - new `/api/appointment-requests`
  - new `/api/documents/[id]/download`
- API changes:
  - staff profile slug column, backfill, public detail endpoint, OpenAPI/docs
    export, tests;
  - local env/redirect defaults alignment.
- Frontend features:
  - `clinic-content`, `care`, `publishing`, and `auth` (expanded).
- Shared additions:
  - public cached upstream fetch helper, markdown renderer, JSON-LD helper,
    date formatting, shell clinic data fallback.
- Tests:
  - Vitest/RTL/MSW unit/component coverage;
  - Playwright E2E + axe smoke;
  - full-stack CI job.
- Documentation:
  - README/local setup, env examples, two-phase docs update after
    implementation.

### 3.2 Out of scope

- Generic non-appointment contact-message endpoint (no API support).
- WhatsApp adapter and shared inbox UI.
- Full account area (Phase 2), commerce (Phase 3), full intake stepper and
  history uploads (Phase 4), staff back office (Phase 5/6), legacy chat
  refactor (Phase 7).
- Analytics or third-party marketing scripts.
- Staff slug history/redirect table (future admin phase; published slug stays
  stable in Phase 1).

---

## 4. API changes

### 4.1 Team profile slug (Option C)

Repository: `ruby-veterinary-api`.

1. **Schema/migration**
   - Add `slug String @unique @map("slug") @db.Text` to `content.staff_profiles`
     in `prisma/schema.prisma`.
   - Add migration under `prisma/migrations/*_add_staff_profile_slug/`.
   - Backfill existing rows from `display_name` in kebab-case
     (`Dr. Ada Lovelace` → `dr-ada-lovelace`), appending a deterministic
     short suffix for collisions, then set `NOT NULL` and unique index.
   - Seed staff profiles with explicit slugs (`dr-ada-lovelace`,
     `james-turing`).

2. **API behavior**
   - Generate slug from `displayName` on profile creation; allow optional
     explicit `slug` in admin create DTO with kebab-case validation
     (`^[a-z0-9]+(?:-[a-z0-9]+)*$`) and uniqueness handling.
   - Keep published slugs stable: reject changing a published profile's slug in
     Phase 1 (no redirect table yet).
   - Add `slug` to `StaffProfileDto` / `AdminStaffProfileDto` and public/admin
     responses.
   - Add `GET /staff/{slug}` (`operationId: getStaffProfile`) returning the
     published profile, or `404 RESOURCE_NOT_FOUND` when unknown/unpublished.
   - Public `GET /staff` continues to list published profiles, now including
     `slug`.
   - Add repository lookup by slug (`findPublishedBySlug`) instead of scanning
     list results in the frontend.
   - Update unit/e2e tests covering slug generation, collision, backfill,
     published lookup, unpublished/unknown 404 and admin slug response.

3. **Contract/docs**
   - Export OpenAPI from API (`pnpm openapi:export`) and sync the canonical
     spec in `ruby-veterinary-docs/openapi/openapi.json` (using the API
     openapi sync/check flow).
   - Update `api-specification.md` / API implementation docs if fields or
     endpoints are described there.
   - Run frontend `pnpm contract:sync` and commit generated
     `contracts/openapi.json` and `src/types/api/openapi.d.ts`.

### 4.2 Local env and redirect alignment

- Frontend `package.json`: `dev` runs Next on port `3001` (e.g.
  `next dev -p 3001`); document `http://localhost:3001` in README.
- API `.env.example` (and config defaults where appropriate):
  - `APP_PUBLIC_URL=http://localhost:3001`
  - `NEWSLETTER_CONFIRM_REDIRECT_URL=http://localhost:3001/newsletter/confirm`
  - `NEWSLETTER_UNSUBSCRIBE_REDIRECT_URL=http://localhost:3001/newsletter/unsubscribe`
- Ensure API tests that assert default URLs are updated if config defaults
  change.

### 4.3 API prerequisite status

The trusted-proxy client-IP work landed in Phase 0 (`configureTrustProxy`,
`resolveClientIp`, BFF single `X-Forwarded-For` forwarding). Phase 1 depends on
`TRUST_PROXY=true` in deployments behind the BFF so auth/newsletter throttling
keys on the real client IP.

---

## 5. Frontend work

### 5.1 Shared public data layer

- Add a server-only public upstream helper (e.g.
  `src/shared/api/server/public-upstream.ts`):
  - no cookies/auth;
  - `next: { revalidate: 60 }` for static/ISR public content;
  - timeout and `AppError` envelope mapping consistent with `upstreamRequest`;
  - optional handling for API `301` article slug redirects.
- Add `MarkdownBody` in `shared/components/clinic` using `react-markdown` +
  `remark-gfm` with raw HTML disabled; style headings, lists, links,
  blockquotes, code and tables with design tokens. Export through the shared
  components public entry.
- Add date formatting helper for article bylines/metadata.
- Add JSON-LD helper/component for `LocalBusiness`/`VeterinaryCare`, `Person`
  and `BlogPosting` structured data.
- Make the owner/auth shells display authoritative clinic contact/hours from
  the API with the existing static env fallback when the API is unavailable.
  Keep public layouts free of `cookies()` and keep `revalidate = 60`.
- Add `react-markdown` and `remark-gfm` to frontend dependencies.

### 5.2 `clinic-content` feature and public pages

Feature structure:

```text
src/features/clinic-content/
  api/server/upstream.ts     # server-only Nest client (OpenAPI types)
  server.ts                  # server loaders exported to app pages
  index.ts                   # client-safe presentational exports
  components/
    service-card.tsx
    service-list.tsx
    staff-card.tsx
    staff-profile.tsx
    clinic-hours-table.tsx
    contact-details.tsx
    care-documents-list.tsx
```

Loaders:
- `getClinicContact()`, `getClinicHours()`
- `getServices()` / `getServiceBySlug(slug)`
- `getStaff()` / `getStaffBySlug(slug)`
- `getDocuments()`
- error handling: `404` → `notFound()`, `503`/upstream outage → degraded
  state with clinic phone; never blank page.

Pages:
- **`/`** — emergency-first hero (Call now + Book appointment/contact link),
  hours/location, trust points, services teaser, team teaser, latest blog,
  newsletter block. Static/ISR.
- **`/services`** — baseline pricing cards grouped by category, details link,
  call/contact CTA. Handle empty service list with helpful state.
- **`/services/[slug]`** — title, baseline price, description markdown,
  appointment requirement, image with alt text, CTA panel; `generateMetadata`.
- **`/team`** — published staff grid with credentials/accreditations and
  `/team/[slug]` links.
- **`/team/[slug]`** — detail via `GET /staff/{slug}`, photo, bio markdown,
  specialisms, credentials, phone/book CTA, `Person` JSON-LD, metadata/OG.
- **`/contact`** — emergency line dominant; main phone, email, WhatsApp display
  (if present), address, map link, social links, hours table, care documents,
  and the real appointment-request form (see §5.3). No generic contact form.
- **Care document download BFF** — `GET /api/documents/[id]/download` public
  route handler fetches `GET /documents/{id}` and returns a `302` to the signed
  storage URL; no API tokens in the browser.
- **`/privacy`** — static privacy/cookie-notice draft for owner/legal review.

### 5.3 `care` feature (appointment request form on contact page)

Bring the appointment request form forward from Phase 4 as a self-contained
feature:

```text
src/features/care/
  api/schemas.ts             # Zod appointment request form/input schema
  api/client.ts              # browser caller to /api/appointment-requests
  api/server/upstream.ts     # POST /appointment-requests
  api/server/handler.ts      # BFF handler
  components/appointment-request-form.tsx
  index.ts
  server.ts
```

- Runtime request shape mirrors API DTO:
  - `contactName` (required, max 200)
  - `contactPhone` (required, E.164 `+[1-9]\d{6,14}`)
  - `contactEmail` (required email)
  - `petName` (required, max 200)
  - `petSpecies` (`dog` | `cat` | `other`, optional)
  - `reason` (required, max 2000)
  - `preferredWindowStart`, `preferredWindowEnd` (optional ISO datetimes)
  - `urgency` (`routine` | `soon` | `urgent`, optional, default routine)
- BFF route `POST /api/appointment-requests`:
  - `auth: "optional"` (forward session bearer when signed in), CSRF required.
  - Zod validation with field-level details.
  - Generate an `Idempotency-Key` per form intent (UUID) and forward it to the
    API; reuse across retries.
  - Forward validated client IP/user agent/request ID.
  - Map `429` + `Retry-After`, upstream validation errors, and `503` with
    phone fallback.
- Form UX:
  - visible labels, helper text for E.164 phone, reason/description textarea,
    urgency select with emergency callout ("call now" for life-threatening),
    consent checkbox linking `/privacy`, preferred window optional.
  - accessible error summary and field errors; `aria-live` status; 44px
    targets.
  - success state shows request id/status, what happens next, and clinic phone.

### 5.4 `publishing` feature, blog and newsletter

Feature structure:

```text
src/features/publishing/
  api/schemas.ts             # newsletter subscribe + shared types
  api/client.ts              # subscribeNewsletter()
  api/server/upstream.ts     # public articles/categories/tags + newsletter
  api/server/handler.ts      # newsletter BFF handler
  server.ts                  # public server loaders
  index.ts                   # client-safe components
  components/
    article-card.tsx
    article-body.tsx
    category-chips.tsx
    newsletter-form.tsx
    newsletter-status.tsx
```

Loaders:
- `listArticles({ category, tag, limit, cursor })`
- `getArticleBySlug(slug)` → returns article or canonical redirect result
  (for API 301).
- `listCategories()`, `listTags()`
- `subscribeNewsletter` BFF handler -> upstream `POST /newsletter/subscribe`.

Pages:
- **`/blog`** — page header, category chips, featured article and card grid,
  newsletter block. Static/ISR.
- **`/blog/[slug]`** — article detail with markdown body in Merriweather,
  byline/author/title/date, tags, category link, cover/inline images with alt
  text, related articles, newsletter block, `BlogPosting` JSON-LD and metadata
  from `ArticleSeoResponse`. Handle API `301` historical slug with Next
  permanent redirect to `/blog/{canonicalSlug}`; unknown slug → `notFound()`.
- **`/blog/category/[slug]`** — category header/description/count, article
  list, other categories, newsletter block; unknown category → `notFound()`.
- **`/blog/tag/[slug]`** — tag header, article grid, related tag chips,
  empty state with phone fallback; unknown tag → `notFound()`.
- **`/newsletter`** — subscribe page with privacy note, success/error states,
  phone fallback copy.
- **`/newsletter/confirm`** and **`/newsletter/unsubscribe`** — static pages
  with client islands reading `status` query parameter
  (`confirmed|invalid|unsubscribed`) and showing plain-language result;
  no secrets in logs.
- **`POST /api/newsletter/subscribe`** BFF route: public + CSRF + Zod
  (`email`, optional `source` max 100), rate-limit `429`/`Retry-After`, success
  handles `pending`/`confirmed` states and never reveals subscription state.
- Newsletter form appears in footer, blog sidebar, article end and newsletter
  page with `source` attribution values (e.g. `footer`, `blog`, `article`,
  `newsletter-page`).

### 5.5 Auth expansion and pages

Extend `features/auth`:

- Schemas (`api/schemas.ts`):
  - register: email, password min 10, displayName optional, phone optional,
    confirmPassword (client-side only); transform email lowercase/trim.
  - login: existing schema.
  - forgot password: email.
  - reset password: token + newPassword min 10 max 200 + confirmPassword
    (client-side only).
  - verify email: token.
- Browser client functions for each BFF route.
- Server upstream functions using runtime API shapes (OpenAPI request DTOs are
  empty for these routes):
  - `POST /auth/register` → `AuthUserResponse`
  - `POST /auth/password/forgot` → `{ status: "accepted" }` (202)
  - `POST /auth/password/reset` → 204
  - `POST /auth/email/verify` → `{ status: "verified" }`
  - `POST /auth/email/resend` → `{ status: "accepted" }` (202, bearer auth)
  - `POST /auth/login` (existing) also used for staff login validation.
- BFF routes (thin re-exports in `src/app/api/auth/...`):
  - `POST /api/auth/register` — public, CSRF, Zod, returns safe user; no cookie.
  - `POST /api/auth/forgot-password` — public, CSRF, Zod; neutral accepted
    response.
  - `POST /api/auth/reset-password` — public, CSRF, Zod; 204; invalid token
    mapped.
  - `POST /api/auth/verify-email` — public, CSRF, Zod; on success update current
    session record's `emailVerified` when a valid session cookie exists.
  - `POST /api/auth/resend-verification` — `auth: "session"`, CSRF; forwards
    session access token; neutral accepted.
  - `POST /api/auth/staff/login` — public, CSRF, Zod; calls Nest login; if
    `user.kind !== "staff"`, best-effort logout upstream and return `403`
    without setting a cookie; on success create session and set cookie.
- Session service:
  - Add a narrow method to update `emailVerified` on an existing session record
    (preserving TTL and sealed tokens) for the verify-email flow.
- Pages/components:
  - `/login` — RHF + Zod form, password visibility toggle, `returnTo` via
    existing `sanitizeReturnTo`; client -> `/account`, staff -> `/staff`;
    invalid credentials, unverified notice, 429/503 states.
  - `/register` — full name, email, phone, password/confirm, consent; success
    state instructs email verification and links to `/login`; `EMAIL_TAKEN`
    field error.
  - `/forgot-password` — neutral success state, never reveals whether email
    exists.
  - `/reset-password` — token from query, new password/confirm, success links
    to login; invalid/expired token recovery link.
  - `/verify-email` — token from query; states verifying/success/invalid;
    resend button when signed in; link to login.
  - `/staff/login` — staff-only form; redirects to validated `/staff` return
    target; rejects client accounts with clear message.
  - `EmailVerificationBanner` client island in owner shell/account page for
    signed-in unverified users with resend action and phone fallback.
  - Auth pages remain static where possible using client islands + Suspense
    (`useSearchParams`); `(auth)` layout no cookies.

### 5.6 States, accessibility, SEO and metadata

- Add `loading.tsx` skeletons for public route segments (home/services/team/
  blog) and `error.tsx` boundaries for `(site)` and `(auth)` using `StatePanel`
  + emergency phone; errors never use brand ruby.
- `not-found.tsx` already exists; add route-local not-found where useful.
- Every public/auth page must render emergency phone, open/closed state and
  address within 3 seconds without scrolling/opening menus (shell markup +
  fallback).
- WCAG 2.1 AA: visible labels, focus rings, 44px targets, `aria-live` async
  states, keyboard operable controls, semantic article headings, alt text on
  media, no colour-only status.
- Metadata:
  - per-page titles/descriptions;
  - article metadata from SEO fields + canonical/robots `noIndex`;
  - Open Graph/Twitter metadata;
  - JSON-LD: clinic `LocalBusiness`/`VeterinaryCare`, team `Person`, articles
    `BlogPosting`.
- Keep `/` and public content static/ISR (`revalidate = 60`); auth pages static
  with Suspense islands; `/account` and `/staff` remain dynamic.

---

## 6. Testing plans

### 6.1 Unit and component (Vitest/RTL/MSW)

- Public upstream helper: envelope unwrap, `revalidate` option, timeout/503,
  404 mapping, article 301 handling.
- `clinic-content` loaders and components: services, service detail, staff list
  and slug detail, clinic hours/contact mapping, care document download 302.
- `care`: appointment request schema (E.164 phone, max lengths, urgency),
  BFF handler (CSRF, validation, Idempotency-Key, rate limit/Retry-After,
  optional session forwarding, success/error envelopes), form validation,
  errors, success state and phone fallback.
- `publishing`: article/category/tag loaders, canonical redirect handling,
  newsletter schema, subscribe handler (CSRF, 429 mapping, neutral state),
  newsletter form success/error copy, status landing pages, markdown renderer
  does not emit raw HTML.
- `auth`: schemas for register/forgot/reset/verify, upstream parsing, BFF
  handlers for each new route (including verify session flag update and
  staff-only rejection), form validation/error mapping/safe redirect,
  unverified banner/resend.
- Shell fallback tests when clinic API fails.
- JSON-LD output and metadata helpers where helpers exist.

### 6.2 Playwright + axe

Create `playwright.config.ts` with base URL `http://localhost:3001` and
`webServer` starting the frontend (or reuse an existing dev server). API stack
is expected at `http://localhost:3000`.

Specs:
1. **Emergency clarity** — every public and auth route shows the call bar with
   phone, hours/open status and address within 3 seconds. Routes:
   `/`, `/services`, `/services/[real-slug]`, `/team`, `/team/[real-slug]`,
   `/contact`, `/blog`, `/blog/[real-slug]`, `/blog/category/[real-slug]`,
   `/blog/tag/[real-slug]`, `/newsletter`, `/newsletter/confirm`,
   `/newsletter/unsubscribe`, `/privacy`, `/login`, `/register`,
   `/forgot-password`, `/reset-password`, `/verify-email`, `/staff/login`.
   Dynamic slugs are fetched from the local API in test setup; skip/fallback
   clearly if seed data is missing.
2. **Auth flow** — register a unique client (`e2e+<timestamp>@example.com`) via
   `/register`, confirm success, login via `/login`, land on `/account`, call
   `/api/auth/refresh` from the browser context and verify 200, reload and
   still see signed-in account, logout via account menu, verify redirected to
   signed-out state.
3. **Redirect validation** — login with `returnTo=/account` lands on `/account`;
   `returnTo=https://evil.example` or `//evil.example` falls back to `/account`
   and never navigates off-origin.
4. **Newsletter subscribe** — submit email on `/newsletter`, verify accessible
   success state without leaking pending/confirmed distinction; invalid email
   shows field error.
5. **Contact form** — submit appointment request with reason/description and
   consent, verify success state with request id and phone fallback; verify
   validation errors (phone/required fields).
6. **Axe smoke** — run `@axe-core/playwright` on `/`, `/services`, `/blog`,
   `/login`, `/register`, `/contact`, `/team`; fail on serious/critical
   violations (dark/light if theme toggle is testable).

### 6.3 Full-stack CI

Extend root `.github/workflows/ci.yml` with a frontend E2E job:
- Start Postgres/SeaweedFS/Mailpit via
  `infrastructure/docker-compose.dev.yml` (or service containers) and wait for
  health.
- Install API deps, generate Prisma client, run migrations and seed, start API
  on port 3000 with required CI env values (including `TRUST_PROXY=true`,
  `APP_PUBLIC_URL=http://localhost:3001`, newsletter redirect URLs).
- Install frontend deps, start frontend on port 3001 (Playwright `webServer` or
  background process).
- Run `pnpm test:e2e`.
- Keep existing `frontend` and `contract` jobs passing; update contract job if
  API OpenAPI export changes.

---

## 7. Implementation order

1. **API slug + env alignment**
   - Prisma migration/backfill, DTO/repository/service/controller, tests,
     seed, OpenAPI export and docs sync.
   - Frontend contract sync (`pnpm contract:sync`).
2. **Shared frontend foundations**
   - dev port 3001, README/env notes, public upstream helper, markdown/JSON-LD,
     shell clinic data fallback, dependencies.
3. **`clinic-content` + public pages**
   - loaders/components; homepage, services, team, contact, privacy, document
     download BFF; loading/error boundaries.
4. **`care` appointment request form**
   - schemas, BFF route, form on contact page, tests.
5. **`publishing` blog/newsletter**
   - loaders/components/pages, newsletter BFF route and status pages.
6. **Auth expansion**
   - schemas/upstream/handlers/routes, session flag update, forms/pages,
     verification banner.
7. **SEO/accessibility/state pass**
   - JSON-LD, metadata, axe fixes, static/ISR route verification.
8. **Playwright + CI**
   - config/specs, local verification, full-stack CI job.
9. **Docs + final verification**
   - Phase 1 implementation summary (replace/update this plan status), update
     architecture/plan links, README; run all gates; commit/push per repo and
     parent submodule pointers.

---

## 8. Exit criteria

- `pnpm lint`, `pnpm boundaries`, `pnpm contract:check`, `pnpm typecheck`,
  `pnpm test`, `pnpm build` green in frontend.
- API unit/e2e tests green; API OpenAPI export matches pinned docs; frontend
  generated types match vendored spec.
- `pnpm build` route table confirms public pages static/ISR, auth pages static
  (client islands/Suspense), account/staff dynamic.
- `pnpm test:e2e` green against local/CI full stack:
  - emergency clarity on all public/auth routes;
  - register → login → refresh → logout;
  - redirect validation;
  - newsletter + appointment request forms;
  - axe smoke.
- No deep imports, feature cycles, shared→feature imports, or client→server
  imports.
- Docs updated and committed; README explains local frontend/API/E2E setup.

---

## 9. Implementation summary (2026-12-22)

### Delivered

- **API team slugs (Option C):** added `content.staff_profiles.slug` with a
  backfill migration and collision suffixing, slug generation/validation and
  published-slug lock in admin flows, `slug` on public/admin responses, and
  public `GET /api/v1/staff/{slug}` (`getStaffProfile`). Seed profiles include
  `dr-ada-lovelace` and `james-turing`.
- **Contract correctness:** fixed OpenAPI nullable primitive types in
  `response-models.ts` (previously emitted as untyped `object`), regenerated
  the canonical docs spec/domain YAML, and synced the frontend vendored spec and
  generated TypeScript types.
- **API configuration alignment:** `APP_PUBLIC_URL` now defaults to the
  frontend origin (`http://localhost:3001`), new `API_PUBLIC_URL` defaults to
  the API origin (`http://localhost:3000`) for newsletter confirm/unsubscribe
  links, and newsletter redirects target `/newsletter/confirm` and
  `/newsletter/unsubscribe`. `.env.example`, email runbook and API spec table
  updated.
- **Frontend shared layer:** public cached upstream helper (`revalidate: 60`,
  cookie-free, redirect-aware for article slug history), safe markdown renderer
  (`react-markdown` + `remark-gfm`, raw HTML disabled), JSON-LD component,
  formatting helpers, shell clinic data fallback from `/clinic/contact` and
  `/clinic/hours`, and dev server on port 3001.
- **`clinic-content` feature:** homepage, `/services`, `/services/[slug]`,
  `/team`, `/team/[slug]` (API slug detail + `Person` JSON-LD), `/contact`
  (authoritative contact/hours, care document downloads via BFF 302), `/privacy`
  draft copy for owner/legal review, service/staff/hours/contact/document
  components, route loading and error boundaries.
- **`care` feature:** real appointment request form on `/contact` with
  contact/pet/reason/urgency/preferred-window/consent fields, RHF + Zod,
  `Idempotency-Key` per form intent, `POST /api/appointment-requests` BFF route
  with CSRF, optional session bearer and client-IP forwarding, success state
  with request reference and phone fallback.
- **`publishing` feature:** `/blog`, `/blog/[slug]` (article markdown, SEO
  metadata, `BlogPosting` JSON-LD, canonical redirect handling),
  `/blog/category/[slug]`, `/blog/tag/[slug]`, `/newsletter`,
  `/newsletter/confirm`, `/newsletter/unsubscribe`, reusable `NewsletterForm`
  in footer/blog/article/newsletter page, `POST /api/newsletter/subscribe` BFF
  route with neutral success copy and rate-limit handling.
- **`auth` feature:** register/forgot-password/reset-password/verify-email/
  resend-verification/staff-login BFF routes and pages, staff-only login
  enforcement, safe post-login redirect resolution, session `emailVerified`
  update on verification, unverified-email banner/resend action, static auth
  pages with Suspense client islands.
- **Tests and CI:** added auth Phase 1 handler/schema tests, session flag test,
  care/publishing/clinic-content loader/handler tests, formatting tests, and
  component tests for public cards/NewsletterForm. Added Playwright config and
  12 E2E/axe tests plus a root CI `frontend-e2e` job (compose dependency stack,
  migrations/seed, API, Playwright Chromium, axe smoke).

### Verification

| Check | Result |
|---|---|
| `pnpm lint` (frontend) | Pass |
| `pnpm boundaries` (frontend) | Pass — 173 modules, 415 dependencies, no violations |
| `pnpm contract:check` (frontend) | Pass |
| `pnpm typecheck` (frontend) | Pass |
| `pnpm test` (frontend) | Pass — 20 files, 139 tests |
| `pnpm build` (frontend, without `.env.local`) | Pass — 31 routes; public/auth pages static/ISR, account/staff and dynamic detail routes dynamic |
| `pnpm exec playwright test --list` | Pass — 12 tests listed |
| Playwright emergency clarity + axe smoke (local, API stack unavailable) | Pass — 1 emergency + 7 axe checks passed against static/degraded pages |
| `pnpm test -- --runInBand` (API) | Pass — 53 suites, 315 tests, 35 snapshots |
| `pnpm exec tsc --noEmit` (API) | Pass |
| `pnpm exec eslint` on changed API files | Pass |
| `pnpm openapi:sync` / `openapi:check` (API) | Pass |

The API-backed Playwright flows were not executed locally because the
Docker/PostgreSQL local stack was not running in this environment; the
full-stack CI job runs the complete E2E suite against the real API stack.
API e2e tests were likewise not run locally.
