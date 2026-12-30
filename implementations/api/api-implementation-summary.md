# API Implementation Summary

> **ruby-veterinary Documentation**
>
> **Document:** API Implementation Summary
>
> **Version:** 2.0.0
>
> **Status:** Implementation Summary
>
> **Owner:** API / Platform
>
> **Classification:** Implementation Coverage
>
> **Last updated:** 2026-12-30

---

# 1. Document Control

| Item | Value |
|---|---|
| API repository | `ruby-veterinary-api` |
| API revision reviewed | M15 implementation commit (see repository history `feat(m15): resilience, performance, and verification`) |
| Docs revision reviewed | M15 docs commit |
| Parent repository revision | M15 parent bump |
| Runtime shape | NestJS 11 modular monolith, PostgreSQL/Prisma, S3-compatible storage, pg-boss, Redis optional for shared throttling |
| API prefix | `/api/v1` |
| Live operation count | **234** operations across **184** paths and **18** tags (from committed `openapi/openapi.json`; includes the Phase 6 companion endpoints: prescription audit read, article archive/restore, document publish/unpublish) |
| Implemented context count | **12** functional contexts plus health (AI Assistant, Care Coordination, Care Messaging, Client & Patient Records, Clinic Content, Commerce, Health, Identity, Notifications, Operations, Pharmacy Authorisation, Publishing) |
| Stub contexts | **0** |
| Scope | API implementation only; front end, deployment, and external provider live credentials are out of scope |
| Archived previous summary | `implementations/api/archive/api-implementation-summary-v1.0.0.md` |

This document describes the API after M15. Where this summary and the generated
OpenAPI contract disagree, the contract wins. It is regenerated from the current
code, tests, and milestone records rather than incrementally patching the M7
summary.

---

# 2. Executive Summary

The API is implemented through **M15** of the roadmap. Since v1.0.0 (M7), the
programme delivered:

| Milestone | Delivered |
|---|---|
| M8 | Contract-driven OpenAPI export/sync/check/lint, security consistency, transactional outbox, pg-boss jobs, audit log, cache port, idempotency retention, metrics |
| M9 | Nodemailer + Handlebars templates, truthful delivery ledger/retries/dead letters/suppressions, newsletter double opt-in/one-click unsubscribe, admin delivery visibility |
| M10 | Alerts with dedupe/ack/resolve, cached live dashboard, provider-neutral shared inbox over conversations (Telegram today) |
| M11 | Approve-then-pay Rx flow, Paystack adapter with mock refused in production, idempotent refunds/cancellations, durable subscriptions/dunning, physical fulfilment state machine, commerce events |
| M12 | Catalog onboarding for all seven product shapes, sellability checklist/publish workflow, stock ledger, product media, categories/facets/structures |
| M13 | Clinic content admin, staff account admin/invitations, alt-text-enforced media library, audit coverage |
| M14 | Slug history + raw 301 redirects, deletion/reassignment rules, newsletter admin CSV, password reset, email verification gating, async data export, retention-aware deletion process, housekeeping jobs |
| M15 | Public stale-if-error reads, provider failure handling/drills, Redis-backed throttler option, Helmet/CORS/body limits, production config assertions, malware-scanner hook/hook tests, dependency audit/secret scanning, perf smoke/k6, AI eval, threat notes, documentation reconciliation |

Remaining deferred scope: **WhatsApp** (web chat + Telegram is current),
**outbound partner webhooks**, and the separate **web front-end** including the
no-code visual editor. Live external credentials/legal review and deployed
99.9%/end-to-end page timing remain owner/deployment evidence.

---

# 3. Runtime Architecture (current)

- NestJS 11 modular monolith under `/api/v1`; DTO validation at the boundary;
  success `{ data, meta }` and error `{ error: { code, message, details?, requestId } }`
  envelopes (except documented raw CSV and article 301 responses).
- Bounded contexts communicate only through facade ports or outbox integration
  events; Prisma is confined to repository layers.
- Auth uses Argon2id, short-lived bearer JWTs with token version check,
  rotating refresh sessions, neutral forgot/reset, and email verification
  gating for Rx checkout/subscriptions.
- Background work uses pg-boss with transactional outbox (at-least-once,
  idempotent consumers via event-consumption guard). Housekeeping jobs purge
  sessions, auth tokens, export objects, idempotency keys, and retained chat.
- Notifications use Nodemailer + Handlebars with console/json transports refused
  in production.
- Payments use hosted checkout (Paystack) or mock (dev/test only); Rx orders
  are approve-then-pay; refunds/cancellations are idempotent and audited.
- Cache is a shared process-local `CachePort` LRU; M15 adds stale-if-error for
  allowlisted public reads, with explicit metrics and context invalidation.
  Redis is used only for optional shared throttler storage.
- Observability: structured logs with request id, Prometheus `/metrics`
  (disabled/token/loopback protected), HTTP/outbox/job/notification/payment/
  cache/stale/throttler/AI metrics, and Operations alerts.

---

# 4. Verification Evidence

Commands run locally for M15 (recorded in `implementations/m15.md`):

| Gate | Evidence |
|---|---|
| Typecheck/build | `pnpm exec tsc --noEmit`, `pnpm build` green |
| Lint | ESLint `--max-warnings=0` green |
| Unit tests | `pnpm test -- --runInBand`: 50 suites, 305 tests, 35 snapshots passed |
| E2E | `pnpm test:e2e -- --runInBand`: 21 suites, 250 tests passed (includes `test/provider-failure-drills.e2e-spec.ts` 10/10 and `test/m15.e2e-spec.ts` 5/5 security/stale/cache invalidation) |
| Migrations/seed | clean temporary database `pnpm prisma migrate deploy` + `pnpm db:seed` green; no M15 migration |
| OpenAPI | export/baseline/sync/check/lint run in CI/local |
| Audit | `pnpm audit:check` with allowlist expiry gate |
| Performance | `pnpm perf:smoke` recorded local non-production pass (149 samples, 0 failed; p95 ms: products 5, product_detail 4, articles 4, cart_add 98, quote 21, checkout 83, chat_session 38) with k6 full profile under `perf/`; record staging results against `runbooks/resilience-and-performance.md` |
| AI eval | `pnpm ai:eval` harness and baseline report under `dist/ai-eval/` when KB is seeded |
| Docs | local link check and generated YAML/OpenAPI validation in docs CI |

M15 failure handling is covered by unit tests, `test/m15.e2e-spec.ts`
(database read outage stale/503 mapping), and
`test/provider-failure-drills.e2e-spec.ts` (payment create-session/refund
throw/timeout, storage confirm/export, Telegram outbound, SMTP failed/dead-letter,
AI throw/timeout); renewal stored-charge drills are unit-level. The reusable
helper and recorded smoke output are documented in the resilience runbook.

---

# 5. v1 Summary Section 9 Closure Matrix

The v1.0.0 summary is archived unchanged. Its Section 9 drift items resolve as
follows (remaining honest deferrals are marked):

| v1 item | Status after M15 | Evidence / remaining |
|---|---|---|
| 9.2 Docs-only operations (admin-operations) | Resolved | Operations endpoints live in generated OpenAPI; future WhatsApp moved out; CI contract check bidirectional |
| 9.3 Live-only operations | Resolved | All live operations exported; contract check covers generated docs |
| 9.4 OpenAPI security drift | Resolved | Security consistency test and explicit schemes/tags in generated contract |
| 9.5 OpenAPI version/response schemas/envelope/gate | Resolved | 3.0.3 export, response DTO schemas/envelopes, bidirectional check + Spectral lint |
| 9.6.1 Pre-M5 prescription flow | Resolved | Approve-then-pay Rx flow documented/tested (M11) |
| 9.6.2 Catalog admin shell-only | Resolved | M12 seven-shape onboarding + M13 media/admin; product-coverage matrix updated |
| 9.6.3 Admin alerts/inbox | Resolved | Operations API delivered (M10) with shared inbox over Telegram conversations |
| 9.6.4 Payment webhook/event claims | Resolved | Paystack adapter + webhook raw-body/dedupe/alerts + commerce events (M11) |
| 9.6.5 Graceful degradation claims | Resolved | M15 stale cache, 503 handling, intake persists-then-notifies, AI safe fallback + handoff offer; runbook |
| 9.6.6 Stale ADR-0009 reference | Resolved | Docs updated to ADR-0016 |
| 9.6.7 Health path drift | Resolved | `/api/v1/health/live` and `/api/v1/health/ready` in API spec, plan, Telegram runbook |
| 9.7 Domain-event drift | Resolved | Rebuilt catalog/matrix from registry + handlers; truthful subscribers/outbox semantics |
| 9.8.1 WhatsApp scope | Resolved/Deferred | PRD/NFR scoped as planned later phase; web chat + Telegram current; WhatsApp adapter still deferred |
| 9.8.2 Shared inbox/dashboard | Resolved | Operations API + docs reconciliation |
| 9.8.3 No-code back office | Partial/Deferred | API complete (M12-M13); visual front-end editor remains separate front-end work |
| 9.8.4 Blog/CMS scope | Resolved/Deferred | M7/M14 publishing API done; social sharing/comments/syndication out of scope; front-end UI separate |
| 9.8.5 Payment/PCI claims | Resolved | Hosted checkout/Paystack, SAQ-A scope documented; owner KYC/live keys remain external |
| 9.8.6 Performance/accessibility/reliability | Partial | M15 perf smoke (recorded local non-production 149-sample pass) / k6 budgets + provider-failure drills + docs; deployed NFR/uptime/WCAG/front-end measurement remains deployment evidence |
| 9.8.7 Performance/accessibility/reliability (NFR checkboxes) | Partial | NFR evidence table added; unchecked items require front-end/deployment/owner evidence |
| 9.9 Documentation/process drift | Resolved | CI OpenAPI gate, docs link check, secret scan, audit allowlist; summary v2 regenerated |
| 9.10 High/medium/low drift items | Resolved or explicitly deferred | See remaining deferrals below; no unimplemented claim is billed as complete |
| 9.10 #3/#4 gate issues | Resolved | Real generated contract gate + baseline/check/lint |
| 9.10 #5+, first-run checklist | Resolved | Onboarding/runbooks updated for current paths and secrets |

### Explicit remaining deferrals / owner items

- WhatsApp adapter and webhook.
- Outbound partner webhooks.
- Web front-end screens including no-code back office UI, privacy/cookie UI, and
  front-end performance/accessibility validation.
- Production external credentials/accounts, legal review of retention policy,
  and real-provider AI baseline (M15 harness exists but offline fallback is not
  production-quality evidence).
- General `CachePort` Redis migration (process-local stale cache limits are
  documented), real malware scanner vendor, and deployed 99.9% uptime evidence.
- Hooks exist and tests cover degradation; no production fault-injection switch.

---

# 6. Bottom Line

The API is **milestone-complete through M15** with generated contract, CI gates,
truthful documentation, and explicit deferrals. The remaining launch work is
primarily operational/front-end/external-provider work rather than missing API
contexts. The v1.0.0 summary is kept under `implementations/api/archive/` for
history.
