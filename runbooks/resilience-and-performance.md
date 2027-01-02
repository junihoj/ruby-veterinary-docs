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
missing AI credentials when `AI_REQUIRED=true` (default): `OPENAI_API_KEY`
for chat and `LLM_EMBEDDING_MODEL_API_KEY` when embeddings use the hosted
provider. Embeddings may instead use a local/self-hosted TEI service
(`LLM_EMBEDDING_PROVIDER=tei`) with no key. Set `AI_REQUIRED=false` only for
an intentional degraded rollout; the offline fallback is not production-quality
AI evidence. See `runbooks/ai-embeddings-and-reindex.md`.

New M15 settings: `STALE_IF_ERROR_SECONDS=86400`, `THROTTLE_STORE=memory`,
`REDIS_URL=`, `AI_REQUIRED=true`, `REQUEST_BODY_LIMIT_BYTES=1048576`.

## Performance smoke and full load

Prerequisites for a non-production environment with API running:

1. `pnpm db:seed` (baseline catalog/content).
2. `pnpm perf:seed` (creates/resets two verified perf clients,
   `PERF_EMAIL` default `perf.load@ruby-veterinary.example.com` and
   `PERF_CHECKOUT_EMAIL` default `perf.checkout@ruby-veterinary.example.com`,
   plus a dedicated non-Rx product `PERF_PRODUCT_SLUG` default
   `perf-smoke-product` / variant `PERF_PRODUCT_SKU` default `SKU-PERF-SMOKE`
   in its own `perf-smoke` category with stock reset to
   `PERF_STOCK_QUANTITY` default `100000`; refuses `NODE_ENV=production`).
3. Set `BASE_URL` (default `http://localhost:3000/api/v1`), `PERF_EMAIL`,
   `PERF_CHECKOUT_EMAIL`, `PERF_PRODUCT_SLUG`, `PERF_ORIGIN`, and optionally
   `PERF_PASSWORD` (default documented dev value).
4. `pnpm perf:smoke` runs the CI-sized Node smoke after an unrecorded warm-up
   of each hot path: 20 public-read iterations (products list/detail,
   articles), an authenticated cart add/quote loop (20 iterations), a checkout
   with the mock gateway for the dedicated checkout client, and 3 chat session
   creations. It prints JSON with p95 latencies, failed/missing counts, and
   budgets, exiting non-zero on any failed request, latency breach, or missing
   budgeted sample.
5. `pnpm perf:full` runs the k6 scenarios in `perf/full.js` (re-exporting
   `smoke.js`: `public_reads`, `cart_flow`, and `checkout_flow` with public
   p95 < 300 ms, cart p95 < 400 ms, checkout p95 < 800 ms, error rate < 1%);
   configure `VUS`, `DURATION`, credentials, `PERF_CHECKOUT_EMAIL`, and
   `PERF_PRODUCT_SLUG`, and run against a staging deployment. Record VUs,
   duration, data size, hardware, and pass/fail.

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

### Recorded local non-production smoke run (2026-12-18)

Environment: Windows local development, Node v24.15.0, pnpm 10.33.2, API built
with `pnpm build` and started with `pnpm start:prod` against the non-production
database `localhost:5433` (Postgres pgvector pg16 container) with SeaweedFS
3.99 available; development config used the memory throttler, mock payment
gateway, JSON mail transport, and background jobs/sweepers disabled for the
isolated run. `NODE_ENV` was not `production` (the script refuses production).
Fixtures were created with `pnpm db:seed` followed by `pnpm perf:seed`.

Command: `pnpm perf:smoke`

```json
{
  "baseUrl": "http://localhost:3000/api/v1",
  "generatedAt": "2026-12-18T20:13:13.322Z",
  "samples": 149,
  "failed": 0,
  "missing": [],
  "p95": {
    "products": 5,
    "product_detail": 4,
    "articles": 4,
    "cart_add": 98,
    "quote": 21,
    "checkout": 83,
    "chat_session": 38
  },
  "budgets": {
    "products": 300,
    "product_detail": 300,
    "articles": 300,
    "cart_add": 400,
    "quote": 400,
    "checkout": 800,
    "chat_session": 300
  },
  "passed": true
}
```

This is local non-production evidence (workstation hardware, cold local Postgres
with seeded data), not a staging guarantee; the full k6 profile remains the
repeatable staging procedure and deployment measurement is still required.

## AI evaluation

`pnpm ai:eval` runs fixed grounded/no-answer/safety cases through the AI
assistant context and deterministic safety classifier, writing
`dist/ai-eval/report.{json,md}`. Safety failures are fatal; grounded/quality
score must meet 70%. The offline fallback is useful for regression checks only;
set `AI_EVAL_REAL=true` with real chat and embedding provider credentials
(`OPENAI_API_KEY` and either `LLM_EMBEDDING_MODEL_API_KEY` or a local TEI
endpoint) to record a real-provider baseline. The eval set is not clinical
validation.

## Incident quick checks

- Stale serving spikes: confirm latest `public_stale_serves_total` and check
  Postgres connectivity; stale data is bounded by `STALE_IF_ERROR_SECONDS`.
- Redis/rate-limit failures: check `throttler_storage_errors_total`, Redis
  health, and whether the API is returning 503 before users are throttled.
- AI outage: check `ai_provider_failures_total` and
  `ai_provider_unavailable` alerts (hourly dedupe).
- Provider outage drills: the reusable fake-adapter helper
  (`test/support/provider-fault-drill.ts`) and suites cover payment
  create-session/refund (throw/timeout), renewal stored-charge drills, storage
  confirm/export, Telegram outbound, SMTP failed/dead-letter, AI throw/timeout,
  and database read outage stale/503 behavior; no production fault-injection
  switch exists.
