# OpenAPI Specifications

> **ruby-veterinary Documentation**
>
> **Document:** OpenAPI Specifications
>
> **Version:** 1.0.0
>
> **Status:** Living Document
>
> **Owner:** ruby-veterinary
>
> **Classification:** API Contract

---

# Purpose

Machine-readable OpenAPI 3.0.3 definitions for the ruby-veterinary REST API, mirroring `../api-specification.md`. `openapi.json` is the canonical contract generated from the NestJS controllers (Swagger). The per-domain YAML files are generated views of that JSON. CI regenerates the contract, checks response envelopes and security metadata, and fails on drift.

---

# Specifications

| File | Domain | Description |
|------|--------|-------------|
| `openapi.json` | Canonical | Complete generated contract; source of truth |
| `health.yaml` | Health | Liveness and readiness probes |
| `auth.yaml` | Auth | Register, login, refresh, logout, current identity |
| `clinic-content.yaml` | Clinic Content | Hours, contact, services, staff, documents |
| `intake.yaml` | Care Coordination | Appointment requests, client intake, signed uploads, staff triage & upload review |
| `client-records.yaml` | Client & Patient Records | Staff CRUD for clients, pets, medical history, primary vets; owner pet list |
| `publishing.yaml` | Publishing | Articles, taxonomy, newsletter double opt-in and unsubscribe |
| `commerce.yaml` | Commerce | Products, cart, checkout, orders, subscriptions |
| `pharmacy.yaml` | Pharmacy Authorisation | Review queue and decision endpoints |
| `notifications.yaml` | Notifications | Admin email delivery list and audited retry |
| `operations.yaml` | Operations | Append-only staff audit trail |
| `messaging.yaml` | Messaging | Chat sessions (web + mobile), admin AI documents, Telegram webhook |
| `webhooks.yaml` | Webhooks | Inbound payment webhooks |

Each domain file carries the full `components` block so generators and reviewers can open one file in isolation. Shared shapes are defined once in `openapi.json` and copied into every view during `pnpm openapi:sync`.

## Future specifications

`future/` holds hand-maintained contracts that are **not** part of the live
contract and are excluded from generated clients:

| File | Domain | Status |
|------|--------|--------|
| `future/whatsapp.yaml` | WhatsApp webhook | Planned; adapter deferred |
| `future/admin-operations.yaml` | Admin alerts and shared inbox | Planned; M10 |

They carry `x-status: planned` and are intentionally excluded from
`openapi.json`, the generated domain views, and the live-contract CI gate.

---

# API Conventions

| Convention | Value |
|------------|-------|
| Base URL (production) | `https://api.ruby-veterinary.example.com/api/v1` *(placeholder until the domain is selected — PRD §14 open question)* |
| Base URL (local) | `http://localhost:3000/api/v1` |
| Auth | `Authorization: Bearer <access token>` |
| Success envelope | `{ "data": ..., "meta": { "requestId": "...", "timestamp": "..." } }` |
| Error envelope | `{ "error": { "code": "...", "message": "...", "details": [...], "requestId": "..." } }` |
| Pagination | `meta.pagination` with `limit`, `cursor`, `hasMore` |
| Idempotency | `Idempotency-Key` header on money-moving / record-creating POSTs |
| Webhooks | Provider signature headers, not bearer tokens |

Error `code` values are stable API surface: clients branch on `code`, never on `message`.

---

# Usage

```bash
# Validate
npx @redocly/cli lint openapi/*.yaml

# Swagger UI locally
npx @redocly/cli preview-docs openapi/commerce.yaml

# Generate a TypeScript client
npx openapi-generator-cli generate -i openapi/commerce.yaml -g typescript-fetch -o ./sdk/commerce
```

---

# Drift Policy

1. Controllers in `ruby-veterinary-api` emit Swagger during build
2. `pnpm openapi:sync` writes `openapi.json` and regenerates every domain YAML view
3. CI exports the live spec, validates response envelopes and security metadata, and compares it with `openapi.json`
4. Drift fails the build; the fix is regenerate-and-commit or change `api-specification.md` in the same PR

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `../api-specification.md` | Human-readable source of truth for the same contract |
| `../engineering-guidelines.md` | CI drift gate |
| `../architectural-decision-record.md` | ADR-0006 REST-first |
| `../bounded-context.md` | Context behind each route group |

---

# Acceptance Criteria

- Every implemented endpoint group in `api-specification.md` has a corresponding YAML view
- Shared envelope and error codes match `openapi.json` and `api-specification.md`
- All files parse as OpenAPI 3.0.3
- CI fails on drift between the NestJS export and `openapi.json`

---

# Guiding Principle

> **The contract is code you can diff. If the YAML and the controllers disagree, one of them is lying — and CI has to decide which.**
