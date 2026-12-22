# Phase 0 — Foundation Implementation Summary

> **ruby-veterinary Documentation**
>
> **Document:** Phase 0 — Foundation Implementation Summary
>
> **Version:** 1.0.0
>
> **Status:** Implemented
>
> **Owner:** Frontend / Platform
>
> **Classification:** Implementation Summary
>
> **Last updated:** 2026-12-22

---

## 1. Scope

Phase 0 establishes the foundation for `ruby-veterinary-web-frontend` per the
[Frontend Development Plan](./frontend-development-plan.md): toolchain and
design tokens, route groups and shells, the BFF core and session model,
security headers/CSP, OpenAPI contract tooling, architecture boundaries, tests,
CI, and the API trusted-proxy prerequisite.

See [Frontend Architecture](./frontend-architecture.md) for the resulting
design.

---

## 2. Delivered

### Toolchain and design system

- Installed and configured Next.js 16, React 19, TypeScript, Tailwind CSS 4,
  shadcn/ui, TanStack Query, TanStack Table, Zod, React Hook Form, `ioredis`,
  `server-only`, `lucide-react`, `sonner`, `openapi-typescript`,
  `dependency-cruiser`, Vitest/RTL/MSW, and Playwright/axe dependencies.
- Added design tokens and legacy chat styles in `src/app/globals.css`; fonts
  and metadata in `src/app/layout.tsx`.
- Generated shadcn primitives in `src/shared/components/ui` with a barrel, plus
  clinic components `EmergencyCallBar`, `ClinicHoursChip`, and `StatePanel`.
- Added `AppProviders` (TanStack Query, theme, toaster) and shared utilities
  (`cn`, clinic config/hours, query keys, safe redirect, request ID, client IP,
  CSRF, errors, `apiFetch`).

### App structure and shells

- Route groups `(site)`, `(auth)`, `(account)`, and `(staff)` with separate
  owner/auth/staff shells under `src/app/_components/`.
- Root layout reads no cookies; `/` is static with `revalidate: 60`; `/login`
  and `/staff/login` are static; `/account` and `/staff` are dynamic and
  guarded.
- Staff protected route lives at `/staff` (not `/staff/staff`).
- Added `src/app/global-error.tsx` and `src/app/not-found.tsx`.
- Mounted the existing legacy `ChatMount` in the owner shell without rewriting
  it.

### BFF core and auth

- `createBffHandler` pipeline: request ID, CSRF, Zod validation, session
  resolution/guards, handler, `no-store` response.
- Success/error envelopes and `AppError` mapping; `401` clears the session
  cookie; `Retry-After` propagation.
- Session core: AES-256-GCM token sealing, `MemorySessionStore` and
  `RedisSessionStore` (hashed keys, `SET NX PX` refresh lock, Lua release),
  `SessionService` with single-flight refresh, lock-timeout `503`, and
  invalid-refresh `401` cleanup.
- Cookie helpers (`__Host-rv_session` in production, `rv_session` in dev),
  guards (`requireSession`, `requireClient`, `requireStaff`), upstream Nest
  client, and auth refresh/logout client.
- Auth feature with Zod schemas, browser client, server upstream/handlers/page
  guards, hooks, and public `index.ts` / `server.ts` entries.
- BFF routes: `/api/auth/login`, `/api/auth/logout`, `/api/auth/session`,
  `/api/auth/refresh`, and `/api/health`.

### Security and configuration

- `src/proxy.ts` with two-tier CSP (static `'unsafe-inline'`; dynamic
  authenticated nonce + `'strict-dynamic'`) and security headers, with no auth
  decisions.
- Lazy server env validation (`getServerEnv()`) and public env validation
  (`getPublicEnv()`); `.env.example` and `src/types/env.d.ts`.
- CSRF validation via `Origin` / `Sec-Fetch-Site` allowlist; validated
  right-most client IP extraction; upstream forwarding of a single
  `X-Forwarded-For` value.

### Contract and architecture guards

- Vendored `contracts/openapi.json`; generated and committed
  `src/types/api/openapi.d.ts`.
- `scripts/contract-sync.mjs` and `scripts/contract-check.mjs` with
  `contract:sync` / `contract:check`.
- `.dependency-cruiser.cjs` with per-feature public-entry rules, client/server
  separation, `shared → features` ban, feature → app ban, route-handler
  thinness, and cycle detection. ESLint also rejects deep feature imports.

### Tests and CI

- Vitest configuration (`vitest.config.mts`, native tsconfig paths), setup,
  MSW v3 server, and test stubs.
- 14 test files / 108 tests covering session crypto/store/service, CSRF,
  errors, guards, request ID, client IP, safe redirect, clinic hours,
  CSP/security, auth schemas, `apiFetch`, auth BFF handlers, and clinic
  components.
- Root `.github/workflows/ci.yml` extended with a `frontend` job: install,
  vendored-spec drift check against `ruby-veterinary-docs/openapi/openapi.json`,
  lint, boundaries, contract check, typecheck, tests, and production build.

### API prerequisite

- Added `resolveClientIp` in `ruby-veterinary-api`
  (`src/shared/cross-cutting/client-ip.ts`) and used it in the chat controller
  and Socket.IO gateway so only the right-most validated `X-Forwarded-For`
  entry is trusted when `TRUST_PROXY=true`.
- Added `configureTrustProxy` (`src/shared/cross-cutting/trust-proxy.ts`) and
  wired it into `createApp` to set Express `trust proxy` to numeric `1` when
  `config.trustProxy` is true. This makes `req.ip` drive throttling, audit IP
  hashing, and auth session IP attribution correctly behind the BFF while
  ignoring client-supplied left-most values.
- Documented `TRUST_PROXY=false` in `.env.example`.
- Added unit specs for client IP resolution and trusted-proxy behavior.

---

## 3. Verification

Frontend gates (run 2026-12-22):

| Command | Result |
|---|---|
| `pnpm lint` | Pass |
| `pnpm boundaries` | Pass — 97 modules, 178 dependencies, no violations |
| `pnpm contract:check` | Pass — generated types match `contracts/openapi.json` |
| `pnpm typecheck` | Pass |
| `pnpm test` | Pass — 14 files, 108 tests |
| `pnpm build` | Pass — `/` static (1m revalidate), `/login` and `/staff/login` static, `/account` and `/staff` dynamic, proxy detected |

API prerequisite checks:

| Command | Result |
|---|---|
| `pnpm test -- --runInBand` | Pass — 52 suites, 313 tests, 35 snapshots |
| `pnpm exec jest src/shared/cross-cutting/client-ip.spec.ts src/shared/cross-cutting/trust-proxy.spec.ts --runInBand` | Pass — 8 tests |
| `pnpm exec tsc --noEmit` | Pass |
| `pnpm exec eslint` on changed API files | Pass |

API e2e tests require the local PostgreSQL compose stack, which was not
running in this environment; they were not executed here.

---

## 4. Notes and follow-ups

- Playwright configuration and the first end-to-end flow are deferred to
  Phase 1; Phase 0 gates do not require `test:e2e`.
- `(auth)` pages are static; the Phase 1 sign-in form will use client-side
  session checks and BFF calls rather than making the route dynamic.
- Legacy chat remains in `src/components/chat` and `src/lib/chat` until the
  Phase 7 chat refactor.
- Phase 1 starts the public site and auth flows on top of this foundation.
