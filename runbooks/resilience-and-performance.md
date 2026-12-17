# Resilience and Performance Runbook (M15)

This runbook covers graceful degradation, shared rate limiting, performance
budgets, and the M15 verification tools. It is an operational reference, not a
claim that every production deployment has been load-tested.

## Public stale-if-error cache

- Allowlisted anonymous public GETs: `/products`, `/products/:slug`,
  `/articles`, `/articles/:slug` (canonical `200` only), `/articles/redirects`,
  `/categories`, `/tags`, `/clinic/hours`, `/clinic/contact`, `/services`,
  `/services/:slug`, `/staff`, and `/documents`. Cart, checkout, auth,
  account, health, metrics, forms, webhooks, `301` redirects, and signed
  document-download URLs never enter the stale store.
- A fresh entry is served without a database call for `CACHE_TTL_SECONDS`
  (default 60 seconds). After freshness expires, the API calls the loader. If
  the loader fails with a connectivity/timeout dependency error and a stale
  copy exists within `STALE_IF_ERROR_SECONDS` (default 86400 seconds), the
  stale copy is returned with:
  - `X-Cache: stale`
  - `Cache-Control: public, max-age=0, stale-if-error=<STALE_IF_ERROR_SECONDS>`
- Domain errors (`400`, `403`, `404`, `409`, `422`) are never masked. A cache
  miss with a dependency failure returns `503 DEPENDENCY_UNAVAILABLE` with a
  safe message and no SQL/connection details.
- Owner-context admin writes invalidate that context's public cache prefix
  after a successful response (publishing, catalog, clinic content).
- `CachePort` is process-local in M15. Eviction or a restart removes the stale
  copy; multiple instances can briefly disagree until freshness/invalidation
  on each instance. Redis for the general cache remains a later enhancement.
- Metrics: `public_cache_requests_total{route,outcome}`,
  `public_stale_serves_total{route}`, `public_cache_loader_errors_total{route}`.

## Other degradation paths

| Dependency | Behaviour |
|---|---|
| Checkout payment gateway | Returns `503 DEPENDENCY_UNAVAILABLE` with plain-language fallback and clinic phone when available; committed order is compensated/cancelled and stock reservations released. |
| Admin refund / subscription renewal | Provider failure leaves a retryable/failed attempt, no false success event, and no duplicate order. |
| SMTP | Intake/forms persist first; notifications queue, retry, and dead-letter; delivery truth is visible on Operations dashboard. There is no email-only intake path. |
| Object storage | Synchronous upload confirmation returns safe dependency error; assets stay pending/not ready; export jobs fail without ready email. |
| AI provider | Fixed safe reply ("assistant temporarily unavailable, a team member will follow up") plus clinic phone; final `done` frame carries `offerHandoff: true`; no token charge; `AiProviderUnavailable` raises a deduped hourly operations alert; metric `ai_provider_failures_total`. |

## Shared throttler store

- `THROTTLE_STORE=memory` is the development/test default (per-process counters).
- `THROTTLE_STORE=redis` with `REDIS_URL=redis://...` uses shared Redis counters
  and is required for multi-instance production deployments. Production with
  `THROTTLE_STORE=memory` logs a prominent warning.
- Redis errors fail closed with `503 DEPENDENCY_UNAVAILABLE` and increment
  `throttler_storage_errors_total`; the API does not silently fall back to
  per-process counters. Verify Redis connectivity before rollout.
- Existing route limits remain: global 120 req/min per IP; auth 10/10 min;
  public forms/newsletter 5/10 min; chat per-IP/session limits. Payment
  webhooks remain exempt so legitimate provider retries are accepted; invalid
  signatures are alerted/deduped.

## Production configuration assertion

`assertProductionConfig()` runs during config construction and fails boot for:
development email/newsletter/auth/staff secrets, non-SMTP email, incomplete
SMTP, mock payments, missing Paystack credentials/unsupported currency, missing
JWT secrets or development defaults, wildcard/empty `CORS_ORIGINS`, and
missing `OPENAI_API_KEY` when `AI_REQUIRED=true` (default). Set
`AI_REQUIRED=false` only for an intentional degraded rollout; the offline
fallback is not production-quality AI evidence.

New M15 settings: `STALE_IF_ERROR_SECONDS=86400`, `THROTTLE_STORE=memory`,
`REDIS_URL=`, `AI_REQUIRED=true`, `REQUEST_BODY_LIMIT_BYTES=1048576`.

## Performance smoke and full load

Prerequisites for a non-production environment with API running:

1. `pnpm db:seed` (baseline catalog/content).
2. `pnpm perf:seed` (creates/reset the dedicated verified perf client;
   refuses `NODE_ENV=production`).
3. Set `BASE_URL` (default `http://localhost:3000/api/v1`),
   `PERF_EMAIL`, and optionally `PERF_PASSWORD`.
4. `pnpm perf:smoke` runs the CI-sized Node smoke (public reads, auth,
   cart add, quote, chat session) and prints JSON with p95 latencies.
5. `pnpm perf:full` runs the k6 scenarios in `perf/full.js` (catalog,
   articles, cart/quote); configure `VUS`, `DURATION`, credentials, and run
   against a staging deployment. Record VUs, duration, data size, hardware,
   and pass/fail.

Engineering budgets (not a guarantee for arbitrary hardware):

| Scenario | p95 budget |
|---|---|
| Public catalog list/detail, articles | <= 300 ms |
| Cart add/update, quote | <= 400 ms |
| Checkout (mock gateway) | <= 800 ms |
| Chat session creation | <= 300 ms |
| Error rate (smoke profile) | < 1% |

These support the 3-second page and 2-second bot NFR goals; end-to-end page
timing and front-end performance remain separate deployment evidence.

## AI evaluation

`pnpm ai:eval` runs fixed grounded/no-answer/safety cases through the AI
assistant context and deterministic safety classifier, writing
`dist/ai-eval/report.{json,md}`. Safety failures are fatal; grounded/quality
score must meet 70%. The offline fallback is useful for regression checks only;
record a real-provider baseline when `OPENAI_API_KEY` is available. The eval
set is not clinical validation.

## Incident quick checks

- Stale serving spikes: confirm latest `public_stale_serves_total` and check
  Postgres connectivity; stale data is bounded by `STALE_IF_ERROR_SECONDS`.
- Redis/rate-limit failures: check `throttler_storage_errors_total`, Redis
  health, and whether the API is returning 503 before users are throttled.
- AI outage: check `ai_provider_failures_total` and
  `ai_provider_unavailable` alerts (hourly dedupe).
- Provider outage drills: fake adapters/tests cover payment, storage, Telegram,
  SMTP, AI, and database reads; no production fault-injection switch exists.
