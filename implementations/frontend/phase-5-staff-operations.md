# Phase 5 - Staff Operations Implementation Plan

> **ruby-veterinary Documentation**
>
> **Document:** Phase 5 - Staff Operations Implementation Plan
>
> **Version:** 1.0.0
>
> **Status:** Planned
>
> **Owner:** Frontend / Platform
>
> **Classification:** Implementation Plan
>
> **Last updated:** 2026-12-27

---

## 1. Purpose

This document is the implementation plan for Phase 5 of the frontend
[Frontend Development Plan](./frontend-development-plan.md), built on the
Phase 0 foundation, the [Frontend Architecture](./frontend-architecture.md), and
[Phase 1](./phase-1-public-site-and-auth.md),
[Phase 2](./phase-2-account.md),
[Phase 3](./phase-3-commerce.md) and
[Phase 4](./phase-4-care.md).

Phase 5 delivers the staff operations workspace against the existing Nest API:

- a protected staff shell with permission-aware navigation, an adaptive staff
  home, explicit denied states, and staff invitation acceptance;
- an operations dashboard, alert queue/detail with acknowledge/resolve, and a
  read-only audit trail;
- staff order operations (list, detail, cancel, idempotent refunds) and the
  fulfilment queue with transitions;
- client and pet create/edit, read-only medical history, and primary-vet links
  with a manager-only picker;
- triage queues for existing appointment requests, intake submissions (including
  intake acceptance and pet drafting), and history upload review/finalisation;
- staff account administration and clinic hours, exceptions, and contact
  settings;
- a channel-agnostic shared inbox with polling, claim, release, reply, close,
  and internal notes;
- unit/component/BFF tests, Playwright coverage for staff permission denial and
  the inbox claim flow, and documentation of every API gap.

Unsupported API behavior is omitted and documented, never faked. No dashboard
metric, status, action result, or success state is invented.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Routes and shells | Keep `/staff/login` outside the protected group. Protected staff routes live under `src/app/(staff)/staff/(protected)/` and render the distinct `StaffShell`. Add `/staff/denied` inside the protected group. Add the public `/accept-invitation` page under `(auth)`. |
| Staff landing | `/staff` is available to every staff session. It renders operations dashboard data only when the session has `ops:read`; roles without that permission see an honest staff home with links to the workspaces they can use instead of an immediate denial. |
| Permission model | Navigation and page guards filter from the server session's `permissions` array and show an explicit denied state for direct forbidden URLs. Every BFF handler independently enforces its read/write permission via `createBffHandler({ auth: "staff", permission })`; hidden UI is never the authority. |
| Role-aware actions | Read access and write access are separate. Examples: alerts require `ops:read` to view and `ops:alerts` to acknowledge/resolve; orders require `orders:read` and cancel/refund requires `orders:write`; inbox read requires `ops:read` and all inbox mutations require `ops:inbox`; clinic exception delete requires `content:delete`. Actions the session cannot perform are hidden or read-only. |
| Fulfilment queue | Include `/staff/fulfilments` backed by `GET /admin/fulfilments` and `POST /admin/fulfilments/{id}/transitions`; list requires `orders:read`, transitions require `orders:write`. |
| Orders and refunds | Include staff order list/detail, cancel (`reason` required, `restock` optional), and refund (`amount` optional, `reason` required, `restock` optional). Refund requires `Idempotency-Key`, generated once per refund intent in the browser, retained for retries of identical input, rotated on edits/new attempts, and forwarded unchanged by the BFF. |
| Client/pet scope | Include client list/create/edit, client pets list/create, and pet detail/edit. Include read-only medical history metadata and primary-vet link history/current link. Do **not** add staff medical-history authoring or uploads in this phase; owner history upload finalisation lives in triage. |
| Primary-vet picker | Only `staff:admin` (currently only `practice_manager`) can list staff accounts, so only that role gets the candidate picker and editable primary-vet form. Other `care:write` staff see current and past primary-vet links read-only. The primary-vet `POST` BFF handler additionally requires `staff:admin` in this phase to enforce the policy; upstream still requires `care:write`. Document the veterinarian-directory API gap. |
| Triage scope | Triage existing appointment requests only (`PATCH` to `triaged \| scheduled \| declined \| cancelled`). There is no admin appointment-create endpoint, so there is no create form and no fake endpoint. Intake review supports `in_review`/`rejected` and acceptance with optional existing `clientId` plus at least one pet draft. Upload review supports presigned view URL and `finalised`/`rejected` with optional rejection reason. |
| Triage presentation | The API has no per-item `GET` detail endpoint for appointment requests, intake submissions, or uploads. Use list-row data for inline review panels on `/staff/triage`; do not invent detail fetches. |
| Inbox updates | No staff realtime channel exists. Use polling for the conversation list and thread (visible tab only, paused when hidden/unmounted), fetch messages incrementally with `afterSeq`, and stop polling after close. Actions are claim, release, close, reply, and internal note; only `ops:inbox` can mutate. Handle `HANDOFF_ALREADY_CLAIMED` by refreshing and showing an inline conflict message. |
| Inbox read mode | `ops:read` staff without `ops:inbox` can view conversations and messages but see no claim/reply/note/close controls. |
| Staff accounts and invitations | Include staff account list/create/edit/role grant-revoke/resend/deactivate/reactivate. Create and resend return `invitationUrl`; display it with a copy action and never claim an email was sent by the frontend. Implement the public `/accept-invitation` page for the generated URL. Do not invent account deletion. |
| Invitation acceptance | `/accept-invitation?token=...` collects password (10-200 characters) and confirmation, calls a public BFF route that invokes `POST /auth/staff/accept-invitation`, verifies the returned user is staff, and issues the normal opaque BFF session through the existing auth session-issuance path. API tokens never reach the browser. Redirect to `/staff`. |
| Clinic settings | Include weekly hours replacement (exactly seven unique weekdays `0-6`, `HH:mm`, open before close), hour-exception list/create/update/delete, and clinic contact updates. Hours/contact and exception read/create/update require `content:write`; exception delete requires `content:delete`. Roles without `content:write` cannot view the route. |
| Dashboard | Render only the aggregate counts, metadata, and timestamps returned by `GET /admin/dashboard`. No invented charts, trends, or targets. Link cards only to routes that exist in this phase. |
| API changes | Only the API seed changes: add one idempotent, reseed-resettable shared-inbox fixture (waiting handoff conversation plus messages and active handoff chat session) so Playwright can exercise real claim/reply/note/release/close endpoints. No other API behavior or OpenAPI contract change. |
| No fake UI | Do not fake appointment creation, medical-history upload authoring/confirmation, veterinarian directory, staff realtime, account deletion, invitation email delivery, fulfilment detail, or unsupported clinic fields. |

---

## 3. Scope

### 3.1 In scope

**Frontend routes**

| Route | Group | Rendering / guard | Purpose |
|---|---|---|---|
| `/staff/login` (existing) | `(staff)` | Public; existing staff-only login BFF | Unchanged staff sign-in; preserve safe `returnTo` handling |
| `/staff` | `(staff)/(protected)` | Dynamic; any staff session | Adaptive staff home; operations dashboard only with `ops:read` |
| `/staff/denied` | `(staff)/(protected)` | Dynamic; any staff session | Plain access-denied state with link back to `/staff`; no restricted data |
| `/staff/alerts` | protected | `ops:read` | Alert list with `status`, `type`, `severity`, `from`, `to`, cursor; actions need `ops:alerts` |
| `/staff/alerts/[id]` | protected | `ops:read` | Alert detail; acknowledge/resolve when permitted; inline `ALERT_ALREADY_RESOLVED` handling |
| `/staff/audit` | protected | `audit:read` | Read-only audit log with `actorUserId`, `action`, `entityType`, `entityId`, `from`, `to`, cursor |
| `/staff/orders` | protected | `orders:read` | Staff order queue with contract filters and cursor pagination |
| `/staff/orders/[id]` | protected | `orders:read` | Order detail with items, payment, fulfilment, refunds, events; cancel/refund only with `orders:write` |
| `/staff/fulfilments` | protected | `orders:read` | Fulfilment queue (`status`, `method`, `orderStatus`, cursor, oldest first); transitions only with `orders:write` |
| `/staff/clients` | protected | `care:write` | Client roster (`status`, `q`, cursor) and create-client form |
| `/staff/clients/[id]` | protected | `care:write` | Client detail/edit, pets list/create, pet detail/edit, read-only medical history, primary-vet links; picker/form edit only with `staff:admin` |
| `/staff/triage` | protected | `care:write` | URL-driven tabs (`?tab=appointments \| intake \| uploads`) with inline review actions |
| `/staff/staff-accounts` | protected | `staff:admin` | Staff account list/create/edit, role grant/revoke, invitation resend, deactivate/reactivate; display `invitationUrl` |
| `/staff/settings/clinic` | protected | `content:write` | Hours editor, exception list/create/edit/delete, contact form; delete only with `content:delete` |
| `/staff/inbox` | protected | `ops:read` | Channel-agnostic conversation queue with filters and polling |
| `/staff/inbox/[id]` | protected | `ops:read` | Conversation thread with polling; claim/release/close/reply/note only with `ops:inbox` |
| `/accept-invitation` | `(auth)` | Public; `AuthShell` | Staff invitation acceptance form; token from `?token=...`; success creates staff session and redirects `/staff` |

Navigation groups in `StaffShell` (filtered per session):

- **Overview:** Staff home (`/staff`), Alerts (`ops:read`), Inbox (`ops:read`).
- **Operations:** Orders (`orders:read`), Fulfilments (`orders:read`), Clients
  (`care:write`), Triage (`care:write`).
- **Administration:** Audit trail (`audit:read`), Staff accounts
  (`staff:admin`), Clinic settings (`content:write`).
- Staff identity/display name/role summary and sign-out are always visible.
  Mobile navigation is keyboard accessible with current-page state.

**BFF routes**

All route files under `src/app/api/**/route.ts` are thin re-exports of feature
handlers. Staff mutations use the existing BFF CSRF check; responses use the
standard request ID and error envelope; staff data uses `no-store`.

| BFF route | Upstream endpoint | Auth / permission | Validation and behavior |
|---|---|---|---|
| `GET /api/staff/dashboard` | `GET /admin/dashboard` | Staff + `ops:read` | Pass through `{ data, meta: { cached } }`; no-store so the frontend does not add another stale cache |
| `GET /api/staff/alerts` | `GET /admin/alerts` | Staff + `ops:read` | Zod query: `status`, `type`, `severity`, `from`, `to`, `limit`, `cursor`; cursor pagination |
| `GET /api/staff/alerts/[id]` | `GET /admin/alerts/{id}` | Staff + `ops:read` | Validate `alr_` id; upstream 404 passthrough |
| `POST /api/staff/alerts/[id]/acknowledge` | `POST /admin/alerts/{id}/acknowledge` | Staff + `ops:alerts` | CSRF; no body; returns updated alert; 409 `ALERT_ALREADY_RESOLVED` passthrough |
| `POST /api/staff/alerts/[id]/resolve` | `POST /admin/alerts/{id}/resolve` | Staff + `ops:alerts` | CSRF; no body; returns updated alert |
| `GET /api/staff/audit-log` | `GET /admin/audit-log` | Staff + `audit:read` | Zod query for actor/action/entity/date filters, limit, cursor; read-only |
| `GET /api/staff/orders` | `GET /admin/orders` | Staff + `orders:read` | Zod query: `status` (8 order statuses), `fulfilmentStatus`, `method` (`ship \| pickup \| digital`), `paymentStatus`, `userId`, boolean `hasRx`/`hasRefunds`, `from`, `to`, `limit`, `cursor` |
| `GET /api/staff/orders/[id]` | `GET /admin/orders/{id}` | Staff + `orders:read` | Validate `ord_` id |
| `POST /api/staff/orders/[id]/cancel` | `POST /admin/orders/{id}/cancel` | Staff + `orders:write` | CSRF; Zod strict body `{ reason: string 1-500, restock?: boolean }`; 409 `ORDER_NOT_CANCELLABLE`, 422 `PAYMENT_NOT_CAPTURED` passthrough |
| `POST /api/staff/orders/[id]/refunds` | `POST /admin/orders/{id}/refunds` | Staff + `orders:write` | CSRF; Zod strict body `{ amount?: decimal string, reason: string 1-500, restock?: boolean }`; require non-empty `Idempotency-Key` header and forward unchanged; 201 refund ledger row; errors passthrough |
| `GET /api/staff/fulfilments` | `GET /admin/fulfilments` | Staff + `orders:read` | Zod query `status`, `method`, `orderStatus`, `limit`, `cursor` |
| `POST /api/staff/fulfilments/[id]/transitions` | `POST /admin/fulfilments/{id}/transitions` | Staff + `orders:write` | CSRF; Zod body `to` in `packed \| shipped \| delivered \| ready_for_pickup \| picked_up \| cancelled`; optional `carrier`/`trackingNumber` <=120, valid `trackingUrl`, `collectedBy` <=200, `pickupVerified` boolean, `note` <=500; 409 `INVALID_FULFILMENT_TRANSITION` passthrough |
| `GET /api/staff/clients` | `GET /admin/clients` | Staff + `care:write` | Zod query `status` (`active \| inactive`), `q`, `limit`, `cursor` |
| `POST /api/staff/clients` | `POST /admin/clients` | Staff + `care:write` | CSRF; Zod strict create body: `displayName` <=200, `phone` E.164, optional `email`, address fields, `preferredContact` (`phone \| email \| whatsapp`), required `source` (`intake \| walk_in \| existing_import`), optional `userId`; 409 `ALREADY_LINKED` passthrough |
| `GET /api/staff/clients/[id]` | `GET /admin/clients/{id}` | Staff + `care:write` | Validate `cli_` id; response includes client + pets |
| `PATCH /api/staff/clients/[id]` | `PATCH /admin/clients/{id}` | Staff + `care:write` | CSRF; Zod optional fields: `displayName`, `email`, `phone` E.164, address, `preferredContact`, `status` (`active \| inactive`); no source edit |
| `GET /api/staff/clients/[id]/pets` | `GET /admin/clients/{id}/pets` | Staff + `care:write` | List client pets including deceased |
| `POST /api/staff/clients/[id]/pets` | `POST /admin/clients/{id}/pets` | Staff + `care:write` | CSRF; Zod pet create: `name` <=100, `species` (`dog \| cat \| bird \| rabbit \| other`), optional `breed` <=100, `sex` (`female \| male \| unknown`), `neutered`, ISO `dateOfBirth`, `weightKg` >=0, `microchipId` <=50, `notes` <=2000 |
| `GET /api/staff/pets/[id]` | `GET /admin/pets/{id}` | Staff + `care:write` | Validate `pet_` id |
| `PATCH /api/staff/pets/[id]` | `PATCH /admin/pets/{id}` | Staff + `care:write` | CSRF; Zod optional create fields plus `status` (`active \| deceased`) |
| `GET /api/staff/pets/[id]/medical-history` | `GET /admin/pets/{id}/medical-history` | Staff + `care:write` | Returns metadata records only; no staff record create/upload endpoint in this phase |
| `GET /api/staff/pets/[id]/primary-vet` | `GET /admin/pets/{id}/primary-vet` | Staff + `care:write` | Link history, current first |
| `POST /api/staff/pets/[id]/primary-vet` | `POST /admin/pets/{id}/primary-vet` | Staff + `staff:admin` | CSRF; Zod `{ veterinarianUserId: usr_..., effectiveFrom?: ISO date-time }`; manager-only policy; upstream 422 `NOT_A_VETERINARIAN` passthrough. Candidate list uses `GET /api/staff/accounts?role=veterinarian&status=active` |
| `GET /api/staff/triage/appointment-requests` | `GET /admin/appointment-requests` | Staff + `care:write` | Zod query `status`, `limit`, `cursor` |
| `PATCH /api/staff/triage/appointment-requests/[id]` | `PATCH /admin/appointment-requests/{id}` | Staff + `care:write` | CSRF; Zod `{ status: "triaged" \| "scheduled" \| "declined" \| "cancelled" }`; 409 state conflict passthrough |
| `GET /api/staff/triage/intake` | `GET /admin/clients/intake` | Staff + `care:write` | Zod query `status`, `limit`, `cursor` |
| `PATCH /api/staff/triage/intake/[id]` | `PATCH /admin/clients/intake/{id}` | Staff + `care:write` | CSRF; Zod `{ status: "in_review" \| "rejected" }` |
| `POST /api/staff/triage/intake/[id]/accept` | `POST /admin/clients/intake/{id}/accept` | Staff + `care:write` | CSRF; Zod `{ clientId?: cli_..., pets: PetDraft[] }` with at least one pet; pet draft fields mirror pet create minus `status`; returns `{ status: "accepted", clientId, pets }`; 409 `STATE_CONFLICT`/`ALREADY_LINKED`, 422 `INTAKE_NOT_ACCEPTABLE` passthrough |
| `GET /api/staff/triage/uploads` | `GET /admin/uploads` | Staff + `care:write` | Zod query `status` (`pending \| finalised \| rejected`), `appointmentRequestId`, `intakeSubmissionId`, `limit`, `cursor` |
| `GET /api/staff/triage/uploads/[id]/url` | `GET /admin/uploads/{id}/url` | Staff + `care:write` | Validate `upl_` id; returns short-lived `{ url, expiresIn, fileName?, mimeType, byteSize }`; BFF validates returned URL is a safe http(s) URL and only returns it for viewing, never proxies bytes |
| `PATCH /api/staff/triage/uploads/[id]` | `PATCH /admin/uploads/{id}` | Staff + `care:write` | CSRF; Zod `{ status: "finalised" \| "rejected", rejectionReason?: string <=1000 }`; require rejection reason in UI; 422 `UPLOAD_MISSING`, 409 `STATE_CONFLICT` passthrough |
| `GET /api/staff/accounts` | `GET /admin/staff-accounts` | Staff + `staff:admin` | Zod query `status`, `role`, `q`, `limit`, `cursor`; also powers the primary-vet picker with `role=veterinarian&status=active` |
| `POST /api/staff/accounts` | `POST /admin/staff-accounts` | Staff + `staff:admin` | CSRF; Zod strict `{ email, displayName? <=200, phone? <=40, roles: StaffRoleCode[] (min 1), staffProfileId?, profile?: { displayName <=200, title? <=200 } }`; 201 `StaffInvitationIssuedDto` with `invitationUrl` |
| `GET /api/staff/accounts/[id]` | `GET /admin/staff-accounts/{id}` | Staff + `staff:admin` | Validate `usr_` id |
| `PATCH /api/staff/accounts/[id]` | `PATCH /admin/staff-accounts/{id}` | Staff + `staff:admin` | CSRF; Zod optional `displayName?`, `phone?`, `staffProfileId?` |
| `PATCH /api/staff/accounts/[id]/roles` | `PATCH /admin/staff-accounts/{id}/roles` | Staff + `staff:admin` | CSRF; Zod `{ grant?: StaffRoleCode[], revoke?: StaffRoleCode[] }`; at least one operation required in UI |
| `POST /api/staff/accounts/[id]/resend-invitation` | `POST /admin/staff-accounts/{id}/resend-invitation` | Staff + `staff:admin` | CSRF; no body; 201 invitation response with `invitationUrl` |
| `POST /api/staff/accounts/[id]/deactivate` | `POST /admin/staff-accounts/{id}/deactivate` | Staff + `staff:admin` | CSRF; Zod optional `{ reason?: string <=500 }` |
| `POST /api/staff/accounts/[id]/reactivate` | `POST /admin/staff-accounts/{id}/reactivate` | Staff + `staff:admin` | CSRF; no body |
| `GET /api/staff/settings/clinic/hours` | `GET /admin/clinic/hours` | Staff + `content:write` | Hours + exceptions summary; no-store |
| `PUT /api/staff/settings/clinic/hours` | `PUT /admin/clinic/hours` | Staff + `content:write` | CSRF; Zod `{ standard: WeeklyHour[] }`; exactly 7 entries, unique weekdays 0-6, each `closed: boolean`, `opensAt`/`closesAt` in `HH:mm` when open and open before close |
| `GET /api/staff/settings/clinic/hour-exceptions` | `GET /admin/clinic/hour-exceptions` | Staff + `content:write` | List exceptions |
| `POST /api/staff/settings/clinic/hour-exceptions` | `POST /admin/clinic/hour-exceptions` | Staff + `content:write` | CSRF; Zod `{ startsOn, endsOn, opensAt?, closesAt?, closed: boolean, label? <=200 }`; surface overlap/conflict errors |
| `PATCH /api/staff/settings/clinic/hour-exceptions/[id]` | `PATCH /admin/clinic/hour-exceptions/{id}` | Staff + `content:write` | CSRF; Zod optional `startsOn`, `endsOn`, `opensAt: string \| null`, `closesAt: string \| null`, `closed`, `label: string \| null`; send only intended edits |
| `DELETE /api/staff/settings/clinic/hour-exceptions/[id]` | `DELETE /admin/clinic/hour-exceptions/{id}` | Staff + `content:delete` | CSRF; confirm before deleting; success returns no content as upstream does |
| `GET /api/staff/settings/clinic/contact` | `GET /admin/clinic/contact` | Staff + `content:write` | Admin contact shape includes timezone and address/social links |
| `PATCH /api/staff/settings/clinic/contact` | `PATCH /admin/clinic/contact` | Staff + `content:write` | CSRF; Zod flat optional fields: `name` <=200, `addressLine1` <=200, `addressLine2` <=200/null, `city` <=120, `region` <=120/null, `postalCode` <=20/null, `country` <=2, `mainPhone`/`emergencyPhone` <=40, `email` email/null, `whatsappDisplay` <=40/null, `mapUrl` <=500/null, `socialLinks` record/null, `timezone` <=40 |
| `GET /api/staff/inbox/conversations` | `GET /admin/inbox/conversations` | Staff + `ops:read` | Zod query `state` (`bot \| waiting \| claimed \| closed`), `assignee` (usr_), `channel` (`web \| telegram \| whatsapp`), `search`, `from`, `to`, `limit`, `cursor` |
| `GET /api/staff/inbox/conversations/[id]` | `GET /admin/inbox/conversations/{id}` | Staff + `ops:read` | Validate `cnv_` id |
| `GET /api/staff/inbox/conversations/[id]/messages` | `GET /admin/inbox/conversations/{id}/messages` | Staff + `ops:read` | Zod query `afterSeq` non-negative integer, `limit` 1-100 default 50; oldest-first page |
| `POST /api/staff/inbox/conversations/[id]/messages` | `POST /admin/inbox/conversations/{id}/messages` | Staff + `ops:inbox` | CSRF; Zod `{ bodyText: string 1-4000 }`; mirror errors `HANDOFF_NOT_OPEN`, `CHAT_SESSION_EXPIRED` passthrough |
| `POST /api/staff/inbox/conversations/[id]/claim` | `POST /admin/inbox/conversations/{id}/claim` | Staff + `ops:inbox` | CSRF; no body; 409 `HANDOFF_ALREADY_CLAIMED` passthrough |
| `POST /api/staff/inbox/conversations/[id]/release` | `POST /admin/inbox/conversations/{id}/release` | Staff + `ops:inbox` | CSRF; no body; returns conversation back in waiting state |
| `POST /api/staff/inbox/conversations/[id]/close` | `POST /admin/inbox/conversations/{id}/close` | Staff + `ops:inbox` | CSRF; Zod optional `{ reason?: string <=200 }` |
| `POST /api/staff/inbox/conversations/[id]/notes` | `POST /admin/inbox/conversations/{id}/notes` | Staff + `ops:inbox` | CSRF; Zod `{ bodyText: string 1-4000 }`; stored internal, never bridged to visitor |
| `POST /api/auth/staff/accept-invitation` | `POST /auth/staff/accept-invitation` | Public + CSRF | Zod `{ token: string non-empty, password: string 10-200 }`; call upstream, verify `user.kind === "staff"`, issue opaque BFF session via shared auth session helper, return user only; API tokens never returned to browser; invalid/expired token error mapped inline |

Notes:

- `GET /admin/staff-accounts` with `role=veterinarian&status=active` supplies the
  primary-vet candidate list; the same `staff:admin` BFF gate applies.
- For reads that require `content:write` upstream, the BFF uses that permission
  rather than a weaker read permission; this matches the API.
- Empty-body `POST` handlers still require a staff session and CSRF validation.
- The upload URL handler validates the returned URL with the existing safe
  HTTP(S) helper before exposing it to the browser; it does not proxy file bytes.

**Features and files**

New features mirror the established feature shape (`index.ts`, `server.ts`,
`api/client.ts`, `api/schemas.ts`, `api/types.ts`, `api/server/upstream.ts`,
`api/server/handler.ts`, `components/`):

```text
src/features/auth/
  api/schemas.ts                  # accept invitation schema/type; extend staff login exports as needed
  api/client.ts                   # acceptStaffInvitation
  api/server/upstream.ts          # accept staff invitation upstream
  api/server/handler.ts           # acceptInvitationHandler; share issueSessionResponse/destroyExistingSession
  components/accept-invitation-form.tsx

src/features/operations/          # new: dashboard, alerts, audit log
  index.ts / server.ts
  api/...                         # schemas, client, upstream, handlers
  components/                     # staff-home dashboard, alert list/detail, audit table, filters

src/features/orders/              # extend existing owner feature with staff API + UI
  api/schemas.ts                  # staff order query/cancel/refund schemas
  api/client.ts                   # staff order list/detail/cancel/refund calls
  api/server/upstream.ts          # admin order reads/mutations; refund header forwarding
  api/server/handler.ts           # staff handlers
  components/                     # staff order queue/detail/cancel/refund forms

src/features/fulfilments/         # new
  index.ts / server.ts
  api/...
  components/                     # fulfilment queue, pick list, transition form

src/features/clients/             # new
  index.ts / server.ts
  api/...
  components/                     # client roster/form/detail, pet form/detail, history list, primary-vet panel

src/features/care/                # extend existing care feature with staff triage
  api/schemas.ts                  # triage query, status, accept, upload review schemas
  api/client.ts                   # staff triage client calls
  api/server/upstream.ts          # admin appointment/intake/upload reads/mutations
  api/server/handler.ts           # triage handlers
  components/                     # triage tabs, appointment/intake review, intake accept pet drafter, upload review

src/features/staff-accounts/      # new
  index.ts / server.ts
  api/...
  components/                     # account list/create/edit, role editor, invitation link panel

src/features/clinic-content/      # extend existing feature
  api/schemas.ts                  # admin hours/exception/contact schemas
  api/client.ts                   # admin clinic settings calls
  api/server/upstream.ts          # admin clinic endpoints
  api/server/handler.ts           # admin clinic handlers
  components/                     # hours editor, exceptions manager, contact form

src/features/inbox/               # new
  index.ts / server.ts
  api/...
  hooks/                          # polling hook, incremental message merge, visibility pause
  components/                     # conversation queue, thread, composer, note/close/claim controls

src/app/(staff)/staff/(protected)/...   # new pages listed above + denied page
src/app/(auth)/accept-invitation/page.tsx
src/app/_components/staff-shell.tsx     # permissions/nav/sign-out
src/app/_components/staff-nav.tsx       # client nav with active state and permission-filtered items
src/app/_components/staff-access-denied.tsx # shared presentational denied panel (or shared component)
src/app/api/staff/**/route.ts           # thin re-exports
src/app/api/auth/staff/accept-invitation/route.ts
```

Exports in each `index.ts` remain client-safe; `server.ts` re-exports server-only
loaders/handlers. No deep feature imports; `shared/` never imports features.

**Tests**

- Frontend unit/component/BFF tests with Vitest/RTL/MSW for all new schemas,
  handlers, guards, forms, polling, and error mappings.
- Playwright `e2e/staff-operations.spec.ts` for staff permission denial and the
  inbox claim flow against the real local API and the seed fixture.
- API seed change is covered by running `pnpm db:seed` twice and by existing
  API regression gates.

**Docs**

- New `ruby-veterinary-docs/implementations/frontend/phase-5-staff-operations.md`.
- During implementation update `frontend-development-plan.md` and
  `frontend-architecture.md` route/shell/feature/permission/testing sections.
- Root `README`/runbook only if the E2E seed/reseed procedure needs a note.

### 3.2 Out of scope

- Any new API endpoint or API behavior change (except the seed-only inbox
  fixture).
- Admin appointment creation or appointment scheduling slots.
- Staff medical-history authoring/upload, medical-history file downloads, or
  upload deletion.
- Care-readable veterinarian directory; non-manager primary-vet editing.
- Staff realtime sockets/events for inbox or alerts.
- Fulfilment detail endpoint, refund ledger listing endpoint, or order editing.
- Staff account deletion or password reset UX beyond invitation acceptance and
  existing auth flows.
- Clinic service/staff-profile/document/image management, staff-profile linking
  beyond account fields, or content publishing (Phase 6).
- Prescription review, catalog/content admin, newsletter admin, analytics, or
  chat refactor (Phases 6-7).

---

## 4. API behavior relied on and documented gaps

### 4.1 Relied-on API behavior

- `GET /admin/dashboard` returns aggregate counts for alerts, intake, pharmacy,
  orders, inventory, inbox, notifications, and newsletter, plus `generatedAt`
  and `cacheTtlSeconds`, with response meta `cached`.
- Alerts: `GET /admin/alerts` filters `status` (`open|acknowledged|resolved`),
  `type`, `severity` (`info|warning|critical`), `from`, `to`, limit/cursor;
  `GET /admin/alerts/{id}`; acknowledge and resolve require `ops:alerts` and
  are idempotent on repeat; acknowledge on a resolved alert returns 409
  `ALERT_ALREADY_RESOLVED`.
- Audit log: `GET /admin/audit-log` requires `audit:read`; filters `actorUserId`,
  `action`, `entityType`, `entityId`, `from`, `to`, limit/cursor; entries may
  include actor roles, request ID, IP hash, and diff.
- Orders: list/detail require `orders:read`; cancel and refunds require
  `orders:write`. Cancel body `{ reason (<=500), restock? }` returns updated
  order detail; conflicts include `ORDER_NOT_CANCELLABLE` and
  `PAYMENT_NOT_CAPTURED`. Refund body `{ amount? (decimal), reason (<=500),
  restock? }` requires `Idempotency-Key`, returns 201 refund ledger row; errors
  include `PAYMENT_NOT_CAPTURED`, `REFUND_EXCEEDS_CAPTURED`, and idempotency
  conflicts. Order detail includes items, payment, refunds, fulfilments, and
  fulfilment events.
- Fulfilments: list requires `orders:read` and filters
  `status`, `method`, `orderStatus`; transitions require `orders:write` and
  accept target `packed|shipped|delivered|ready_for_pickup|picked_up|cancelled`
  plus optional carrier/tracking/collected/pickup/note fields; illegal targets
  return 409 `INVALID_FULFILMENT_TRANSITION`.
- Clients: list (`status`, `q`, cursor), create, get (with pets), patch
  (demographics/status) under `care:write`; create returns 409
  `ALREADY_LINKED` when the linked account already has an active client.
  Client create requires phone in E.164 and source in
  `intake|walk_in|existing_import`; client update does not change source.
- Pets: client pets list/create; pet get/patch; fields include species
  `dog|cat|bird|rabbit|other`, sex `female|male|unknown`, status
  `active|deceased`, weight `>= 0`, dates ISO strings. Medical history list
  requires `care:write` and returns metadata only (no file body or URL).
- Primary vet: list and set under `care:write`; `POST` closes the previous
  current link and returns the new current link; 422 `NOT_A_VETERINARIAN` when
  target lacks the veterinarian role. Setting requires a veterinarian user ID,
  which the staff-accounts endpoint can supply only to `staff:admin`.
- Triage: appointment requests list (status/cursor) and PATCH status
  `triaged|scheduled|declined|cancelled`; intake list (status/cursor), PATCH
  status `in_review|rejected`, and accept `{ clientId?, pets: PetDraft[] }`
  with at least one pet (returns `{ status: "accepted", clientId, pets }`;
  conflicts `STATE_CONFLICT`, `ALREADY_LINKED`; 422
  `INTAKE_NOT_ACCEPTABLE` for an `existingClient` submission without
  `clientId`); uploads list filters `status`, `appointmentRequestId`,
  `intakeSubmissionId`; upload URL returns short-lived signed URL; upload PATCH
  `finalised|rejected` with optional `rejectionReason (<=1000)`; errors include
  `UPLOAD_MISSING` (422) and `STATE_CONFLICT` (409).
- Staff accounts: list (`status`, `role`, `q`, cursor), get, create (sends
  invitation link; response includes `invitationUrl`), update, roles
  grant/revoke, resend invitation, deactivate (`reason? <=500`), reactivate;
  all under `staff:admin`. Roles: `receptionist`, `veterinarian`,
  `vet_technician`, `practice_manager`. Create/update/deactivate/reactivate
  audit events are handled by the API.
- Invitation acceptance: public `POST /auth/staff/accept-invitation` body
  `{ token, password (10-200) }`; sets password, activates account, revokes
  existing sessions, returns `AuthTokensDto` (`tokens` + `user`). Invalid,
  expired, used, revoked, or non-invited states map to an invitation error.
- Clinic settings: `GET/PUT /admin/clinic/hours` (`standard` exactly seven
  unique weekdays 0-6; open times `HH:mm`; open before close),
  `GET/POST/PATCH/DELETE /admin/clinic/hour-exceptions` (overlaps rejected;
  delete requires `content:delete`), `GET/PATCH /admin/clinic/contact`
  (contact fields plus timezone). All reads/writes require `content:write`
  except exception delete.
- Inbox: list conversations filters `state` (`bot|waiting|claimed|closed`),
  `assignee`, `channel` (`web|telegram|whatsapp`), `search`, `from`, `to`,
  cursor; detail includes handoff, assignee, emergency flag, client/user links;
  messages oldest-first with `afterSeq` and cursor; message/note body
  `bodyText` 1-4000; close optional `reason <=200`; claim first-wins with 409
  `HANDOFF_ALREADY_CLAIMED`; release returns claimed handoff to waiting; staff
  reply requires an open handoff and an active handoff chat session, else 409
  `HANDOFF_NOT_OPEN` / `CHAT_SESSION_EXPIRED`. All inbox reads require
  `ops:read`; all inbox mutations require `ops:inbox`.
- Permissions from `ROLE_PERMISSIONS`:
  - `practice_manager`: all staff permissions including `ops:inbox`,
    `audit:read`, `staff:admin`, `content:delete`.
  - `receptionist`: `ops:read`, `ops:alerts`, `care:write`, `orders:read`,
    `orders:write` (no `content:write`, `ops:inbox`, `audit:read`,
    `staff:admin`).
  - `veterinarian`: `care:write`, `content:write`, `orders:read`,
    `rx:review`, `ai:admin` (no `ops:read` dashboard/inbox/alerts and no inbox
    actions).
  - `vet_technician`: `care:write`, `content:write`, `orders:read`,
    `orders:write` (no `ops:read`, `content:delete`).

### 4.2 Gaps and how the UI avoids faking them

| Gap | UI handling |
|---|---|
| No admin appointment-create endpoint | Triage existing appointment requests only; no create form or booking action; document the gap |
| No per-item GET detail for appointment requests, intake submissions, uploads | Use list rows on `/staff/triage` with inline review panels; never call a nonexistent detail route |
| No care-readable veterinarian directory | Only `staff:admin` can list staff accounts and use the primary-vet picker; other `care:write` staff see primary-vet links read-only; `POST` primary-vet BFF requires `staff:admin`; document the API gap |
| No medical-history upload confirmation/re-presign; POST creates record before bytes | Staff medical history is read-only in Phase 5; owner upload finalisation is in triage. No staff upload authoring is offered |
| No staff medical-history file download endpoint | Show metadata only; no download button |
| No staff realtime channel for inbox | Poll only visible list/thread, incremental `afterSeq`, pause hidden; show plain "updates automatically" copy, not "live" |
| Staff account deletion/reopen absent | Offer deactivate/reactivate only; no delete control |
| Invitation emails not sent by frontend | Show returned `invitationUrl` with copy action; do not show "email sent" unless API says so |
| No fulfilment detail endpoint | Show queue rows with pick lists and transition forms inline; link to the related staff order detail |
| Fulfilment transitions are method/state-specific | Offer API target values; server remains authority; map 409 `INVALID_FULFILMENT_TRANSITION` inline and refresh state |
| Order cancel is not allowed for fulfilled orders | Map `ORDER_NOT_CANCELLABLE` to "use a refund" copy; no fake cancel success |
| Clinic settings read requires `content:write` | Hide the settings nav/route for roles without it; show denied state on direct URL; no read fallback |
| Clinic exception delete requires `content:delete` | Hide delete for non-holders; server enforces too |
| Dashboard has aggregate counts only | Display only returned counts and metadata; no fabricated charts, trends, or comparisons |
| Inbox messages may fail provider mirroring/expired session | Map 409 `HANDOFF_NOT_OPEN`/`CHAT_SESSION_EXPIRED` inline, refresh conversation, retain unsent text for retry if conversation is still open |
| No dashboard realtime or alert push | Alerts and dashboard refresh on navigation/manual refresh/mutation; no fake live indicators |

### 4.3 Contract sync

- No API schema or route changes, so no `contract:sync` update is expected.
- `contracts/openapi.json` DTO schemas for most Phase 5 request bodies are empty
  or weak; feature Zod schemas mirror the API class-validator DTOs and are the
  source of frontend runtime validation. Keep them tested against the API DTO
  constraints.
- `pnpm contract:check` remains a regression gate.

---

## 5. Frontend architecture and data flow

### 5.1 Feature ownership and boundaries

- **`auth`** owns all auth BFF routes and forms, including the new public
  invitation acceptance handler/form and staff session redirects. It also owns
  `requireStaffPage` and the new permission-aware page helper; `shared/` holds
  only generic API/session primitives.
- **`operations`** owns dashboard data/UI, alerts, and audit trail.
- **`orders`** keeps the owner-facing order code intact and adds staff-specific
  API/types/components under the same feature; staff and owner server handlers
  stay distinct (`client` auth vs `staff` auth).
- **`fulfilments`** owns the staff fulfilment queue/transition UI and BFF
  handlers only.
- **`clients`** owns staff client/pet/medical-history/primary-vet APIs and UI.
  The manager-only candidate picker calls the staff-accounts BFF route over HTTP;
  it does not import staff-accounts feature internals.
- **`care`** keeps owner care flows intact and adds staff triage schemas,
  handlers, and screens.
- **`staff-accounts`** owns account admin and invitation issuance UI/BFF.
- **`clinic-content`** owns clinic contact/hours/exceptions admin additions
  while preserving public clinic reads/fallbacks.
- **`inbox`** owns conversation polling, message merging, and inbox actions.
- **App-level staff chrome** (`src/app/_components/staff-shell.tsx`, new
  `staff-nav.tsx`, and denied panel) renders permission-filtered navigation
  supplied by the authenticated server layout. It imports only client-safe
  shared/auth exports; no deep feature imports.
- **`shared/`** additions stay generic: optional `PermissionDeniedPanel`
  presentational component, query keys for new features, and any generic safe
  URL/pagination helpers already present. No feature imports.

Boundary enforcement: `pnpm boundaries` must pass.

### 5.2 Staff authentication, shell, permissions and denied states

- `layout.tsx` under `src/app/(staff)/staff/(protected)` continues to guard with
  `requireStaffPage("/staff")`, resolves the session, and passes display name,
  roles, and permissions to `StaffShell`. Layout guards chrome/session only;
  each page calls the permission-aware page guard with its exact path.
- Extend `page-guards.ts`:
  - keep `requireStaffPage(returnTo)` for layout/session;
  - add `requireStaffPermissionPage(returnTo, permission)` that resolves the
    session, redirects unauthenticated/wrong-kind sessions exactly like
    `requireStaffPage`, and redirects a signed-in staff session lacking the
    permission to `/staff/denied` (no restricted data fetch);
  - keep `getPagePermission(permission)` for conditional server-side UI.
- `/staff/denied` is inside the protected group, requires only a staff session,
  and renders `PermissionDeniedPanel` with copy explaining the account lacks
  access and links back to permitted workspaces (`/staff`). It must not echo
  restricted data, permission internals, or a return URL that could be abused;
  if a `from` hint is kept it must only be used for a safe internal link, never
  rendered unsafely.
- `StaffShell` gets session props from the layout. `StaffNav` is a client
  component receiving `permissions`/role labels and computes the visible nav
  groups above; it uses `usePathname` for active state. It includes a staff
  identity/role summary and sign-out using the existing auth client logout flow
  (which returns to `/staff/login`). Owner navigation is not shown in staff
  chrome except a deliberate "Clinic site" link where appropriate.
- `/staff` adaptive landing:
  - always show a staff greeting and workspace shortcuts filtered by permission;
  - if `ops:read`, server-fetch dashboard data and render the real aggregate
    counts;
  - if not `ops:read` (veterinarian/vet_technician), do not call the dashboard
    API and do not show a denial error; show permitted workspace links and a
    plain note that operations counts require operations access.
- Every restricted page calls `requireStaffPermissionPage` with its exact path
  before any loader call. BFF handlers enforce the same permission, so direct
  API calls from a stale UI cannot bypass access.
- Client components receiving a 403 from the BFF render the same
  `PermissionDeniedPanel` inline (or a compact denied message) without
  pretending the action succeeded.
- Staff login/session expiry behaviour is preserved: missing session redirects
  to `/staff/login` with safe staff `returnTo`; client-session mismatch keeps
  existing `/account` redirect; session-expired messaging uses existing
  patterns. `/accept-invitation` is public and does not require a prior session;
  if a session exists, it is replaced only after a successful acceptance and
  the old session is cleaned up best-effort.

### 5.3 Operations dashboard, alerts, and audit trail

**Dashboard (`/staff` when `ops:read`):**

- Server loader or client query calls `/api/staff/dashboard`; render cards for
  the API groups: alerts (info/warning/critical/total), intake
  (newAppointmentRequests, intakeAwaitingTriage, newHistoryUploads), pharmacy
  (pending, queried, oldestPendingAgeSeconds), orders
  (awaitingPrescription, awaitingPayment, awaitingFulfilment), inventory
  (lowStock), inbox (activeHandoffs, unclaimedHandoffs), notifications
  (failuresLast24h), newsletter (pending, confirmed). Show `generatedAt` and a
  conservative cached note when `meta.cached` is true.
- Only link a card to a Phase 5 route that actually exists (alerts, orders,
  triage, inbox, fulfilments); do not link pharmacy/inventory/newsletter to
  nonexistent screens. No invented metrics or charts.

**Alerts:**

- `/staff/alerts`: URL-driven filters from contract, clear/apply controls,
  cursor "Load more", rows show severity/status/type/title/summary/source IDs,
  repeat count, first/last seen timestamps. Empty/error/loading states.
- `/staff/alerts/[id]`: full alert fields; render safe payload as
  escaped/preformatted text only if present; no HTML injection. Acknowledge
  and resolve buttons only when session has `ops:alerts`; open/resolved state
  disables irrelevant actions; after success refresh detail/list caches.
  Handle 409 `ALERT_ALREADY_RESOLVED` by refreshing and showing inline notice;
  404 as neutral not-found; network/5xx with retry.
- No auto-polling; manual refresh is offered.

**Audit trail:**

- `/staff/audit`: read-only table/list; filters `actorUserId`, `action`,
  `entityType`, `entityId`, `from`, `to`; cursor pagination; copyable entry ID
  and optional detail disclosure for actor roles, request ID, IP hash, and diff
  rendered as escaped JSON. No mutation controls. Handle 404/invalid date
  filters with inline validation and 5xx with retry.

### 5.4 Orders and fulfilment

**Staff orders (`/staff/orders`, `/staff/orders/[id]`):**

- Queue uses URL-driven filters (status, fulfilmentStatus, method, paymentStatus,
  userId, hasRx, hasRefunds, from, to), pagination cursor "Load more" or
  numbered cursor navigation consistent with existing patterns. Rows show ID,
  status, user ID, totals/refunded total, method, payment/fulfilment status,
  Rx flag, item count, placed/updated timestamps.
- Detail shows full `AdminOrderDetailDto`: totals, shipping address, items,
  payment, refunds, fulfilments, fulfilment events, cancellation fields.
  Reuse existing order status/Rx badge components where safe within the same
  feature; add staff-specific detail if the admin shape differs.
- Cancel form when `orders:write`: require reason (1-500 chars), optional
  restock checkbox, confirm text that cancellation may refund paid orders via
  the API (do not claim a specific outcome before response). Submit to
  `/api/staff/orders/[id]/cancel`; map errors inline (`ORDER_NOT_CANCELLABLE`,
  `PAYMENT_NOT_CAPTURED`, 404, network/5xx); on success replace detail from
  returned order and refresh list.
- Refund form when `orders:write`: optional amount as decimal string (validate
  decimal format and > 0; leave blank for full remaining as API defines),
  required reason 1-500, optional restock; show current `refundedTotal` and
  currency/amount context without claiming an exact remaining amount unless
  derived safely; generate UUID `Idempotency-Key` with the form intent, keep it
  across retries of unchanged input, rotate after editing or a new attempt.
  Send header to BFF; BFF validates non-empty and forwards unchanged. Map
  `PAYMENT_NOT_CAPTURED`, `REFUND_EXCEEDS_CAPTURED`, idempotency conflict,
  422/409 as inline errors; on 201 show success and refresh detail to show the
  ledger row/updated refunded total.
- Read-only staff (veterinarian) sees order list/detail and no action forms.

**Fulfilments (`/staff/fulfilments`):**

- Queue uses `status`, `method`, `orderStatus` filters, cursor, oldest-first
  order per API; rows show order ID/status, method, fulfilment status, tracking
  URL/number, collectedBy/pickupVerified, created timestamp, and composite pick
  list (item name, quantity, component product/variant IDs and quantities).
- Transition action when `orders:write`: choose target from API enum, show
  optional fields (carrier, trackingNumber, trackingUrl, collectedBy,
  pickupVerified, note) with corresponding limits; client validates URL and
  lengths. Submit to `/api/staff/fulfilments/[id]/transitions`; on success
  replace/refresh row with returned `fromStatus`/updated status; map 409
  `INVALID_FULFILMENT_TRANSITION` inline without hiding current state. Link to
  `/staff/orders/[orderId]` for full order context.

### 5.5 Clients, pets, and primary veterinary linking

- `/staff/clients`: URL-driven `status` and `q` filters, cursor pagination,
  cards/table with name, contact, preferred contact, source, status, updated.
  Create form collects only API fields: displayName, E.164 phone (reuse E.164
  helper), optional email/address/country (2-letter uppercase), preferred
  contact, required source (`intake|walk_in|existing_import`), and optional
  `userId` only when linking an existing account (validate `usr_` and explain
  the link). Omit the account-link field when no safe account picker is
  available; do not invent an account lookup. On 409 `ALREADY_LINKED` show
  inline explanation; on success navigate to client detail.
- `/staff/clients/[id]`: server/client load client + pets; edit client form
  only API fields (no source edit), save PATCH, map validation/404/5xx. Pets
  panel lists all pets including deceased, add-pet form using pet create fields,
  each pet expands or links to editable pet detail (same route section/panel;
  no standalone pet list route needed). Pet update form includes status
  `active|deceased`; warn copy that deceased keeps history queryable.
- Medical history under each pet: read-only metadata list (title, mime, size
  via `formatFileSize`, source, visitDate, summary, createdAt). No upload,
  download, or delete controls. Empty state says no records are available.
- Primary vet:
  - always show current link (`effectiveTo === null`) and history links with
    dates; show veterinarian user ID (and display name if matched from manager's
    candidate list; non-managers may only have ID).
  - if `staff:admin`, load candidate list from `/api/staff/accounts?role=veterinarian&status=active&limit=100`
    (with search/pagination if needed), show picker + optional `effectiveFrom`
    (ISO date-time/local input mapping) and submit POST; on success refresh
    links and candidate/current state; map 422 `NOT_A_VETERINARIAN`, 404, 409
    inline.
  - if not `staff:admin`, show a plain read-only note that changing the primary
    vet requires practice-manager access; no disabled fake picker and no manual
    ID entry.
- Client/pet detail loads refresh after mutations; no optimistic success that
  contradicts API response.

### 5.6 Triage queues and upload review

`/staff/triage` uses URL-driven tabs (`?tab=appointments|intake|uploads`) so
refresh/back preserve the active queue. Each tab has filters, cursor pagination,
empty/loading/error states, and inline row review panels using list data.

**Appointment requests:**

- Filters `status`, cursor. Row shows contact details, pet name/species,
  reason, preferred window, urgency, status, timestamps.
- Actions PATCH endpoint with target `triaged|scheduled|declined|cancelled`
  (status selector + confirm; explain what the status means without inventing
  appointment slots or confirmations). No create action. Handle 409 state
  conflict by refreshing; 404 neutral; 5xx retry.

**Intake submissions:**

- Filters `status`, cursor. Row shows contact/address, existingClient,
  preferredVetUserId if present, notes, uploadIds, status, timestamps.
- Actions: move to `in_review` or `rejected` via PATCH; accept via POST with
  `clientId` optional (only when existing client; validate `cli_` prefix and
  make clear it must be an existing client ID - no client search API is assumed
  unless using clients list; do not invent an existing-client lookup) and a
  repeatable pet-draft editor with at least one pet. Pet draft fields mirror
  create pet (name, species, breed, sex, neutered, dateOfBirth, weightKg,
  microchipId, notes), with add/remove rows and client-side validation. On
  success show accepted result with `clientId` and pets, link to
  `/staff/clients/[clientId]`, refresh intake list; map `STATE_CONFLICT`,
  `ALREADY_LINKED`, `INTAKE_NOT_ACCEPTABLE` inline.
- For a non-`existingClient` submission, omitting `clientId` lets the API
  create the client from the submission contact fields and attach the drafted
  pets; the UI explains that behavior before accepting. For an `existingClient`
  submission, `clientId` is required; use the existing
  `/api/staff/clients?q=...` roster search (or a validated `cli_` ID) and never
  invent a client-creation shortcut inside acceptance.

**History uploads:**

- Filters `status` (`pending|finalised|rejected`),
  `appointmentRequestId`, `intakeSubmissionId`, cursor. Row shows file name,
  mime, size, uploader ID, linked request/intake IDs, status, rejection reason,
  createdAt.
- View action calls BFF `/api/staff/triage/uploads/[id]/url`, validates/opens
  returned safe URL in a new tab or inline link; do not embed untrusted URL
  without `safeHttpUrl` check. Expired URL errors show retry.
- Finalise/reject actions PATCH status; reject requires a reason (1-1000);
  finalise confirm; map 422 `UPLOAD_MISSING` (file not present in storage),
  409 `STATE_CONFLICT` (already reviewed) inline and refresh; pending default
  shows both actions, terminal states show read-only result and reason.

### 5.7 Staff accounts and invitation acceptance

**Staff accounts (`/staff/staff-accounts`, `staff:admin`):**

- Roster with `status`, `role`, `q` filters, cursor; rows show email, display
  name, phone, status, roles, last login, created date. Create form posts
  email/displayName/phone/roles and optional profile fields (only show profile
  fields the contract accepts) and displays the returned `invitationUrl` with
  copy button and expiry timestamp; do not claim an email was sent.
- Edit account fields; role editor with grant/revoke multi-select using the
  four role codes, submit PATCH roles; resend invitation action shows new
  invitation URL/expiry; deactivate form optional reason and confirmation;
  reactivate confirmation. No delete action. Handle validation/409/404/5xx
  inline; refresh rows on success.
- The invitation URL may contain a token; display/copy only, do not log it,
  include it in analytics, or expose it to non-`staff:admin` routes.

**Accept invitation (`/accept-invitation`, public):**

- Page under `(auth)` with `AuthShell` (emergency contact visible). Parse
  `token` from query string in a safe client island or server search params
  without logging it. Missing token shows a plain invalid-link state with link
  to staff login; no API call.
- Form asks password (10-200) and confirm password; client validates match and
  length. Submit to `POST /api/auth/staff/accept-invitation` with `{ token,
  password }`; CSRF included by BFF cookie flow (same pattern as public auth
  forms). On success, BFF verifies returned user is staff, issues opaque
  session cookie, returns user (not API tokens), and the page navigates to
  `/staff` (or safe staff return path if present). Show invalid/expired/used
  token error, rate-limit handling, and network/5xx retry; keep password fields
  untouched on transient errors. No auto-login without successful API call.
- `token` and password are never stored in sessionStorage/localStorage or
  logged; password fields use `autocomplete="new-password"` and confirmation.

### 5.8 Clinic settings

`/staff/settings/clinic` is one page with sections/tabs (URL query optional)
for hours, exceptions, and contact; all data loads only when
`content:write` page guard passes.

- **Hours:** load `GET /admin/clinic/hours`; display all seven weekdays in
  canonical 0-6 order with labels (Sunday-Saturday or locale-safe labels),
  closed toggle and time inputs (`HH:mm`). Validate exactly seven unique
  weekdays, open time before close when not closed, `HH:mm` pattern; submit
  `PUT` with `{ standard: [...] }` including all seven entries. Show timezone
  info, open-now/effectiveToday summary if returned. On success refresh; on
  conflict/validation show inline field errors.
- **Exceptions:** list current exceptions with date range, open/closed, times,
  label. Create form fields `startsOn`, `endsOn`, `closed`, times when open,
  optional label; update form edits existing exception, sends appropriate
  nullable fields for clearing optional values; delete confirm button only with
  `content:delete`. Surface overlap/validation errors from API inline; refresh
  list after create/update/delete. Date-only strings are sent as returned by
  the API or `YYYY-MM-DD`; no timezone invention.
- **Contact:** load admin contact (address nested + timezone/social); form maps
  back to PATCH flat fields. Only expose known social keys (`facebook`,
  `instagram`, `x`, `linkedin`) with optional fields; clearing maps to null where
  API allows. Validate email/lengths/2-letter country; patch and refresh.
- Role without `content:write` never sees the route/nav; direct page guard
  redirects to `/staff/denied`; BFF enforces same permission.

### 5.9 Shared inbox and polling

- `/staff/inbox`: URL-driven `state`, `assignee`, `channel`, `search`, `from`,
  `to` filters; cursor pagination. Show channel badge (`web`, `telegram`,
  `whatsapp`), state badge, emergency flag, contact name/identity, last
  inbound/outbound, last message seq, assignee/handoff status. Poll the visible
  list periodically (e.g. 5 seconds; configurable constant) while the tab is
  visible and mounted; pause on `document.hidden` and during in-flight polling
  (single-flight); stop on unmount; manual refresh control. Polling errors show
  a non-destructive status (keep last data) with retry, not a fake live state.
- `/staff/inbox/[id]`: load conversation detail + initial messages
  (`afterSeq=0`, limit 50, use cursor to load older/newer as API returns); merge
  incremental messages by `conversationSeq`/sequence without duplicates, keep
  oldest-first display; poll conversation detail and messages with `afterSeq`
  equal to highest known `conversationSeq` (or pagination cursor correctly)
  while visible; on state change update header/actions. Display message
  direction/sender, frame type, visibility (`internal` notes distinctly styled),
  timestamp, body text escaped. `afterSeq` and dedupe must be unit tested.
- Actions when `ops:inbox` and conversation state permits:
  - claim button for waiting/unclaimed; POST claim, replace state, refresh;
    on 409 `HANDOFF_ALREADY_CLAIMED` show inline "Another staff member claimed
    this conversation" and refresh detail/list. Do not auto-retry claim.
  - release button when state is claimed (the API allows any `ops:inbox`
    staff to release a claimed handoff); confirm copy, POST release, refresh
    back to waiting.
  - reply composer (`bodyText` 1-4000, trim validation) POST messages; disable
    while a claim request is in flight and after close with explanation; on
    success append returned message or trigger immediate refresh (dedupe by
    conversationSeq); map `HANDOFF_NOT_OPEN`, `CHAT_SESSION_EXPIRED` inline and
    refresh.
  - internal note composer (1-4000) POST notes; label clearly "Internal note -
    not sent to visitor"; append/refresh; notes appear with internal styling
    and never appear in visitor-facing client frames (API enforces).
  - close with optional reason <=200 and confirm; POST close; refresh state as
    closed and stop polling for that thread; disable reply/claim after close
    with plain state copy and offer manual refresh only.
- `ops:read` only staff see thread/list and no mutation controls; if a mutation
  returns 403, show denied panel and refresh session state.
- Claimed-by current user vs another user from `assigneeUserId`/handoff
  `claimedBy`; display assignee ID/status; do not fabricate display names for
  IDs not returned.

---

## 6. Route and file changes

```text
src/app/(staff)/staff/(protected)/
  page.tsx                       # adaptive staff home/dashboard
  denied/page.tsx                # staff access denied
  alerts/page.tsx
  alerts/[id]/page.tsx
  audit/page.tsx
  orders/page.tsx
  orders/[id]/page.tsx
  fulfilments/page.tsx
  clients/page.tsx
  clients/[id]/page.tsx
  triage/page.tsx
  staff-accounts/page.tsx
  settings/clinic/page.tsx
  inbox/page.tsx
  inbox/[id]/page.tsx
src/app/(auth)/accept-invitation/page.tsx
src/app/_components/staff-shell.tsx
src/app/_components/staff-nav.tsx
src/app/_components/staff-access-denied.tsx
src/app/api/staff/...            # thin re-exports per BFF table
src/app/api/auth/staff/accept-invitation/route.ts
src/features/{operations,fulfilments,clients,staff-accounts,inbox}/** # new
src/features/{auth,orders,care,clinic-content}/**                      # extended
ruby-veterinary-api/prisma/seed.ts                                     # inbox fixture
```

Notes:

- The staff protected route group keeps `/staff/login` outside the guard.
  All protected pages are dynamic via the layout/session.
- `/staff` adaptive landing avoids redirecting veterinarians/vet technicians
  to `/staff/denied` immediately after login.
- Route table and generated route output will be checked with `pnpm build`; if
  Next route conflicts or dynamic-render issues appear, adjust route placement
  within the existing group conventions (e.g. `force-dynamic` where needed) and
  update the architecture note.
- `/accept-invitation` is in `(auth)` so the minimal auth shell/emergency
  contact is shown; it has no owner navigation and no chat widget.
- API seed change lives only in `prisma/seed.ts` and a small dedicated helper if
  needed; no API schema/controller changes.

---

## 7. Testing and CI

### 7.1 API seed fixture and regression

- Add a deterministic shared-inbox fixture to `prisma/seed.ts` (or a dedicated
  seed helper imported there):
  - a dedicated `web_chat` conversation with stable contact identity/name,
    baseline status `awaiting_handover`, `lastMessageSeq`, and timestamps;
  - an active `ChatSession` with `status = handoff`, future `expiresAt`
    (relative to seed run) so staff reply/close handlers find an active host
    session for the fixture;
  - an open `HandoffSession` with `status = requested` and baseline provider/
    reason matching the web handoff path;
  - baseline `InboxMessage` rows (visitor message, bot/system handoff context)
    with stable `dedupeKey` and `conversationSeq` values.
- Seed must be idempotent and resettable: it owns only this dedicated fixture
  conversation and resets/recreates its messages/handoffs/chat session to the
  baseline waiting state on each run without touching other messaging data.
  Re-running `pnpm db:seed` must not duplicate rows and must make the inbox E2E
  repeatable. The fixture must not use a provider thread or external provider
  network call; staff replies to the web fixture should persist/broadcast
  without provider failure (provider mirroring no-ops when no thread is
  present).
- Run in `ruby-veterinary-api`: `pnpm db:seed` twice, `pnpm lint`, `pnpm test`,
  `pnpm build`, `pnpm openapi:export` and `pnpm openapi:check` as regression
  gates. No OpenAPI diff expected.
- If the fixture reveals an API handler behavior requiring an existing session
  or handoff state, model the fixture to the real state machine rather than
  changing API handlers.

### 7.2 Frontend unit/BFF tests (Vitest + MSW)

Add dedicated unit suites per feature (or extend existing staff/orders/care
suites) covering:

- **Guards/nav:** `requireStaffPermissionPage` allows permitted session,
  redirects missing permission to `/staff/denied`, keeps unauthenticated
  redirect and wrong-kind redirect; nav filtering for each role/permission;
  adaptive `/staff` does not fetch dashboard without `ops:read`; sign-out flow.
- **BFF auth/permissions:** each new handler requires staff session (401),
  rejects wrong permission before upstream call (403), enforces CSRF on
  mutations, forwards request id/client IP/session bearer as patterns require,
  and preserves `no-store`. Admin refetch/error envelopes tested with MSW.
- **Schemas:** all request/query schemas from section 3, including E.164,
  country/role enums, decimal amount validation, limits, strict unknown-field
  rejection, pagination bounds, `afterSeq` validation, nullable clinic patch
  fields, and role arrays.
- **Orders/fulfilments:** refund requires `Idempotency-Key`; BFF forwards header
  unchanged; missing header rejected before upstream; cancel/refund success and
  conflicts mapped; fulfilment target/optional fields validation; list filter
  serialization.
- **Operations:** alert filter serialization, acknowledge/resolve permission
  gating and `ALERT_ALREADY_RESOLVED`; audit filters and cursor; dashboard
  render only returned counts (no invented metrics); adaptive home for no
  `ops:read`.
- **Clients/pets:** client/pet create/update schemas and form payload trimming;
  medical history metadata list; manager primary-vet picker calls
  `/api/staff/accounts?role=veterinarian...` only with `staff:admin`; non-manager
  read-only; primary-vet POST BFF `staff:admin` gate; 422 `NOT_A_VETERINARIAN`
  mapping.
- **Triage:** appointment/intake status transitions; intake accept requires at
  least one pet, optional clientId format, payload validation; upload finalise/
  reject reason requirements; `UPLOAD_MISSING`/`STATE_CONFLICT` mapping; view
  URL safe-URL validation.
- **Staff accounts/invitation:** create/update/roles/resend/deactivate/reactivate
  schemas; invitation URL displayed only on/after successful response; accept
  invitation handler public + CSRF, token/password validation, staff-kind check,
  opaque session cookie issuance and no token leakage; invalid invitation error
  mapping.
- **Clinic settings:** exactly 7 weekdays unique 0-6, `HH:mm` pattern, open
  before close, closed entries omit times; exception create/update nullable
  clears; overlap error mapping; delete hidden/enforced without
  `content:delete`; contact flat mapping + social link handling.
- **Inbox polling:** visibility pause/resume, single-flight polling, interval
  cleanup/unmount, `afterSeq` merge/dedupe, stop after close, list/thread
  polling refresh, `HANDOFF_ALREADY_CLAIMED`, permission gating, reply/note
  validation, state/assignee filtering, closed state disables actions.

### 7.3 Frontend component tests (RTL)

Add component suites for every new screen/form using existing testing patterns
(user-event, accessible roles, axe-oriented markup):

- Staff shell/nav visibility and mobile/desktop active state; denied page link
  home; adaptive staff home with and without dashboard permission.
- Dashboard counts rendering; alert list/detail filters/actions; audit read-only
  filters and escaped JSON detail.
- Order queue filters/detail/cancel/refund forms, idempotency key reuse/rotation,
  error states; fulfilment queue and transition form.
- Client roster/create/detail, client/pet forms, medical history read-only,
  primary-vet manager picker vs read-only panel.
- Triage tabs, inline panels, intake pet draft add/remove/validation, upload URL
  view/finalise/reject.
- Staff accounts invitation link copy state, role grant/revoke, deactivate/
  reactivate; `/accept-invitation` form success/error/loading and password
  confirmation.
- Clinic settings hours/exceptions/contact forms and permission-gated delete.
- Inbox queue/thread: claim/release/reply/note/close controls, read-only mode,
  polling pause when hidden, conflict banner, internal note styling, message
  ordering/dedupe.

### 7.4 Playwright E2E (`e2e/staff-operations.spec.ts`, CI full stack)

Use seeded staff credentials: `grace@ruby-veterinary.example.com` (practice
manager) and `ada@ruby-veterinary.example.com` (veterinarian). Build the spec
around real API/BFF calls and the seed fixture; no mocked staff endpoints.

1. **Permission denial and adaptive landing:**
   - Sign in as the seeded veterinarian; verify `/staff` loads without making a
     dashboard request/without a denial error and shows permitted workspace
     links (e.g. Clients, Triage, clinic settings if `content:write`); verify
     Alerts/Inbox/Audit/Staff accounts/Clinic deletion controls are absent from
     navigation.
   - Navigate directly to `/staff/audit` (requires `audit:read`) and verify the
     `/staff/denied` state is shown with no audit rows; verify a restricted BFF
     call returns 403 if asserted via request context.
   - Sign in as practice manager and verify restricted nav and pages load
     (e.g. audit or staff accounts), and primary-vet picker is available where
     applicable.
2. **Inbox claim flow (practice manager):**
   - Open `/staff/inbox`, locate the seeded waiting conversation (search/filter
     by stable fixture contact name/identity), assert state displays waiting;
     open thread and assert baseline messages.
   - Claim conversation -> state becomes claimed/assignee visible; send a staff
     reply -> message appears in thread; add an internal note -> note appears
     with internal styling and not as a visitor reply; release -> returns to
     waiting; (optional conflict check: if a second manager context is available
     or API returns 409 on repeat claim, assert inline conflict refresh); claim
     again, close with a reason -> state closed and reply/claim controls
     disabled.
   - Verify polling refresh behavior cheaply (e.g. wait for list/thread poll
     without realtime socket) and that navigation away stops requests where
     observable. Keep assertions resilient to 5s polling timing.
   - Re-running locally requires re-running `pnpm db:seed` to reset the fixture;
     CI seeds before E2E. Document this in the phase summary/runbook note.
3. **Additional smoke (optional if stable):** manager `/accept-invitation` page
   renders invalid-token state and form validation; staff order/client/triage
   pages render seeded data and empty states. Required roadmap E2E coverage is
   items 1 and 2.

**Throttling/CI notes:**

- The API auth throttle is per IP/route (10 requests/10 minutes). Use Playwright
  storage state/global setup so staff roles log in once per run and reuse
  contexts; do not raise API throttles. The existing owner auth login budget
  must remain respected. The inbox fixture and staff account flows must not add
  repeated login attempts.
- E2E local run requires Docker Postgres, API, frontend dev server and the seed
  with the inbox fixture; stop dev servers after local runs as usual.
- Keep the staff spec serial (`workers=1` for full suite as established) to
  avoid dev compile contention and shared fixture races. If Playwright retries
  are enabled in CI, re-seed/reset fixture before retry or split the close step
  so the fixture remains claimable; at minimum document re-seed requirement.

---

## 8. Documentation updates

- New `ruby-veterinary-docs/implementations/frontend/phase-5-staff-operations.md`
  (this file) completed with implementation/verification summary when done.
- `frontend-development-plan.md`: add the detailed plan link under Phase 5;
  after implementation update status and phase bullets/checklist to reflect
  delivered items and documented gaps.
- `frontend-architecture.md`: update status line, route group/shell section for
  adaptive staff home, denied state, permission-aware shell, new feature list
  and BFF namespaces, staff session/invitation note, polling inbox note,
  testing/CI section (`e2e/staff-operations.spec.ts`, seed fixture), and add a
  `Phase 5 staff operations` architecture section summarizing ownership,
  permission matrix, gaps, and polling.
- If the API seed fixture/reseed procedure adds a local runbook step, update
  the corresponding README/runbook and CI comments; no OpenAPI docs change.

---

## 9. Implementation order

1. **API seed fixture**: add the deterministic/resettable waiting handoff
   conversation + messages + active handoff session; run seed twice and API
   regression gates.
2. **Staff guard/shell foundation**: extend page guards, add `/staff/denied`,
   adaptive `/staff` landing, permission-filtered nav, staff identity/sign-out;
   add `/accept-invitation` BFF/handler/form and shared auth session helper;
   tests.
3. **Operations**: dashboard/adaptive home, alerts list/detail/actions, audit
   trail; schemas/BFF/components/tests.
4. **Orders and fulfilments**: staff orders queue/detail/cancel/refund,
   fulfilments queue/transitions; schemas/BFF/components/tests.
5. **Clients and pets**: roster/create/detail, pets, medical history read-only,
   manager-only primary-vet picker/linking; tests.
6. **Triage**: appointment requests, intake review/accept pet drafter, upload
   view/finalise/reject; tests.
7. **Staff accounts and clinic settings**: account admin/invitation issue UI,
   clinic hours/exceptions/contact; tests.
8. **Inbox**: polling hooks/queue/thread/actions; tests.
9. **Playwright staff spec + CI**: run against local stack/seed, verify
   permission-denial and inbox claim flows; fix timing/throttle issues.
10. **Docs and full gates**: update docs, run all gates, commit/push per repo
    sequence (docs -> frontend -> API seed -> root submodule pointer as
    applicable).

---

## 10. Verification gates

- Frontend: `pnpm lint`, `pnpm boundaries`, `pnpm contract:check`,
  `pnpm typecheck`, `pnpm test`, `pnpm build`,
  `pnpm exec playwright test --list`; run full `pnpm test:e2e` with the local
  stack/fixture when available (otherwise CI `frontend-e2e`).
- API: `pnpm db:seed` twice with fixture; `pnpm lint`, `pnpm test`,
  `pnpm build`, `pnpm openapi:export`, `pnpm openapi:check`.
- Docs: links, route/BFF tables, gap documentation, permission matrix, env/seed
  notes.
- Manual smoke: each role sees only permitted nav/actions; direct forbidden URL
  shows denied; `/accept-invitation` invalid token and success flow; clinic
  hours validation and exception delete permission; inbox polling visibility
  pause; no secret/token rendered or logged.

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Over-broad navigation or page guard passes while BFF denies (or vice versa) | Centralize permission names, use server session `permissions` for both nav/pages and BFF `permission` option; test role matrix at page and BFF layers |
| `/staff` becomes denial for vets/techs who lack `ops:read` | Adaptive landing with optional dashboard widget fetch; tests for each seeded role |
| Permission-restricted GET endpoints (clinic settings) fail for roles expected to view | Hide route/nav for roles without `content:write`; page guard redirects denied; document permission requirement |
| Inbox polling duplicates/reorders messages or leaks timers | Single-flight poll, visibility listener, cleanup on unmount; dedupe/merge by conversationSeq and `afterSeq`; unit tests with fake timers |
| Inbox fixture closed by an earlier E2E run/retry | Seed owns/resets fixture baseline; CI seeds before suite; document `pnpm db:seed` for local rerun; consider split/baseline strategy if CI retries enabled |
| Staff reply/close fails due to fixture session expiry or handoff state | Fixture creates active `handoff` chat session with future expiry; re-seed refreshes; map `HANDOFF_NOT_OPEN`/`CHAT_SESSION_EXPIRED` inline and refresh |
| Refund duplicate or lost idempotency key | Generate key per intent in browser, retain across retries, rotate on edits; BFF forwards unchanged and rejects missing key; tests for header forwarding and replay |
| DTO/schema drift because OpenAPI schemas are empty | Handwritten Zod mirrored from class-validator DTOs; schema tests against limits/enums; keep contract check gate |
| Manager-only primary-vet policy diverges from upstream permission | Enforce both BFF `staff:admin` and UI; document that upstream accepts `care:write`; if API directory added later, relax gate intentionally |
| Triage list rows lack detail needed for review/accept | Inline panels use only returned fields; verify against real API in tests; document/block any action requiring unavailable fields rather than inventing detail endpoint |
| Large Phase 5 surface causes regressions in owner flows | Extend existing features behind distinct staff handlers/routes; keep owner BFF/page tests passing; run full regression gates |
| Staff login rate throttle exhausted by new E2E | Use storageState/global setup one login per staff role; keep existing login budget; do not change API throttle |
| Invitation token exposure in logs/UI | Client passes token only in request body/URL as designed; BFF never logs body/token; UI copy-only, no analytics; tests verify no token in responses/logs and no API tokens returned |

---

## 12. Assumptions and implementation checks

1. `/staff` is the staff landing for all roles; dashboard counts are gated by
   `ops:read` rather than making the landing itself denied.
2. The manager-only primary-vet picker/linking policy is enforced at the BFF
   with `staff:admin` for `POST` primary-vet; upstream remains `care:write`.
   If the API later adds a veterinarian directory readable by `care:write`, the
   policy can be relaxed.
3. Client/pet detail routes use `/staff/clients/[id]` with pet panels/sections;
   no standalone `/staff/pets/[id]` page is required if the panel provides full
   pet detail/edit, though a nested pet route may be added if layout/tests
   favor it without violating feature ownership.
4. Triage inline review is acceptable because the verified OpenAPI has no
   per-item GET endpoint for appointment requests, intake submissions, or
   uploads.
5. The API seed fixture is the only API-repo change; if implementation reveals
   a real handler defect affecting the flow, report/handle it explicitly rather
   than weakening the fixture or faking client behavior.
6. Existing owner auth/session/logout and BFF error conventions are reused; no
   new password policy beyond API's 10-200 length is invented on the invitation
   form.

---

## 13. Implementation and verification summary

Implemented. Delivered routes, features, documented gaps, and verification
results follow.

### Delivered routes and shell

- Public `/staff/login` (staff-only sign-in via `POST /api/auth/staff/login`;
  rejects non-staff accounts) and `/accept-invitation?token=...` (password +
  confirmation, 10-200 characters, staff-kind check, opaque session issuance
  and redirect to `/staff`; missing token shows an invalid-link state without
  an API call).
- Protected staff routes live under `src/app/(staff)/staff/(protected)/` with
  `StaffShell` + permission-filtered `StaffNav` and server sign-out:
  `/staff` (adaptive home for every staff role), `/staff/denied`,
  `/staff/alerts`, `/staff/alerts/[id]`, `/staff/audit`,
  `/staff/orders`, `/staff/orders/[id]`, `/staff/fulfilments`,
  `/staff/clients`, `/staff/clients/[id]`, `/staff/triage`,
  `/staff/staff-accounts`, `/staff/settings/clinic`,
  `/staff/inbox`, `/staff/inbox/[id]`.
- `/staff` loads the operations dashboard only when the session holds
  `ops:read`; other roles see permitted workspace shortcuts without a denial or
  dashboard request. Restricted direct URLs redirect to `/staff/denied`, while
  every BFF handler independently enforces the same permission before calling
  the Nest API.
- Role matrix used by UI, page guards, and BFF: alerts read `ops:read`
  (acknowledge/resolve `ops:alerts`); audit `audit:read`; orders/fulfilments
  list `orders:read` (cancel/refund/transitions `orders:write`); clients, pets,
  history, triage `care:write`; primary-vet `POST` is manager-only
  (`staff:admin` in BFF/UI; upstream remains `care:write`); staff accounts
  `staff:admin`; clinic settings read/write `content:write`, exception delete
  `content:delete`; inbox read `ops:read`, all mutations `ops:inbox`.

### Feature ownership and BFF surface

- `auth`: accept-invitation schema/client/upstream/handler/form/panel,
  staff login BFF, `requireStaffPermissionPage`, `/staff/denied` redirect
  behavior. `shared/config/permissions.ts` centralizes permission names;
  `shared/components/clinic/permission-denied-panel.tsx` renders denied states.
- `operations`: dashboard, alerts list/detail/acknowledge/resolve, audit trail
  filters/detail, adaptive `StaffHome`. BFF: `/api/staff/dashboard`,
  `/api/staff/alerts*`, `/api/staff/audit-log`.
- `orders`: staff queue/detail, cancel, refund with browser-generated
  `Idempotency-Key` kept for identical retries and rotated on edit, forwarded
  unchanged by the BFF (missing/invalid headers rejected before upstream).
  BFF: `/api/staff/orders*`.
- `fulfilments`: queue and transitions. BFF: `/api/staff/fulfilments*`.
- `clients`: roster, create/update, pet panels, medical history read-only,
  manager-only primary-vet picker/linking (`/api/staff/accounts?role=veterinarian`
  only with `staff:admin`). BFF: `/api/staff/clients*`, `/api/staff/pets*`.
- `care` triage additions: appointment requests (status transitions only; no
  appointment-create UI), intake review/accept (optional existing `clientId`
  plus at least one pet draft), uploads view/finalise/reject with signed-URL
  origin validation. BFF: `/api/staff/triage/{appointment-requests,intake,uploads}*`.
- `staff-accounts`: list/create/edit/roles grant-revoke/resend invitation/
  deactivate/reactivate, no delete; response `invitationUrl` shown copy-only and
  never claimed as emailed. BFF: `/api/staff/accounts*`.
- `clinic-content` admin additions: weekly hours replacement (7 unique
  weekdays 0-6, `HH:mm`, open before close), exception CRUD (nullable PATCH
  clears; delete needs `content:delete`), contact flat PATCH fields and known
  social links. BFF: `/api/staff/settings/clinic/{hours,hour-exceptions,contact}`.
- `inbox`: channel-agnostic queue and thread with visible-tab single-flight
  polling, incremental `afterSeq` loading, dedupe/merge by `conversationSeq`,
  claim/release/close/reply/internal-note actions, `HANDOFF_ALREADY_CLAIMED`
  refresh handling, closed and read-only states disabling controls. BFF:
  `/api/staff/inbox/conversations*`.

### Documented API gaps handled without faking behavior

- No per-item GET endpoints for appointment requests, intake submissions, or
  uploads: triage review/accept panels use only fields returned by list rows.
- No veterinarian directory endpoint readable by `care:write`: primary-vet
  linking uses the `staff:admin` staff-accounts list in the BFF/UI and does not
  relax the upstream `care:write` contract; documented as a policy gate.
- No appointment-creation endpoint in Phase 5 scope: triage changes request
  status only and links nowhere to a booking action.
- Clinic hours/contact reads require `content:write` in the API: the route and
  nav are hidden/guarded for roles without it (including managers only when
  they hold it); the restriction is documented, not worked around.
- Staff invitations do not send email: the API returns `invitationUrl`, shown
  and copyable in the UI with explicit copy that the frontend does not send
  email.
- No staff deletion endpoint: only deactivate/reactivate are exposed.
- Shared inbox has no realtime socket in Phase 5: polling is the delivered
  refresh mechanism and stops when the tab is hidden, the conversation closes,
  or the component unmounts.

### API seed fixture

- Only API repository change: `ruby-veterinary-api/prisma/seed.ts` adds the
  idempotent `e2e-inbox-fixture` (`Harriet Inbox Fixture`) web-chat
  conversation, active `handoff` chat session with future expiry, requested
  handoff, and baseline messages seq 1-3. Re-running `pnpm db:seed` resets this
  fixture without touching other messaging data. No OpenAPI or handler change.
- Local-run note: re-run `pnpm db:seed` in `ruby-veterinary-api` to reset the
  fixture after an E2E run (especially a close step) before rerunning
  `e2e/staff-operations.spec.ts`. CI's `frontend-e2e` job already seeds before
  Playwright. No root README/runbook step was required beyond that.

### Tests and verification

- Frontend unit/BFF tests: `tests/unit/staff-operations.test.ts` and
  `tests/unit/staff-admin.test.ts` cover inbox schemas/merge/afterSeq/perms and
  conflict passthrough, operations gates/filters, invitation acceptance,
  orders cancel/refund idempotency/header forwarding, fulfilments, clients/pets
  and manager-only primary-vet, triage transitions/accept/upload URL safety,
  staff account schemas/handlers, and clinic hours/exceptions/contact and
  `content:delete` enforcement.
- Frontend component tests: `tests/components/staff-operations.test.tsx` cover
  denied panel, permission-filtered nav and sign-out, adaptive staff home,
  invitation invalid-link/validation/success, invitation link copy, inbox
  read-only/closed/claim/reply/note/conflict states, visible polling
  pause/resume/single-flight/unmount, order refund idempotency reuse/rotation,
  and read-only order state.
- Playwright: `e2e/staff-operations.spec.ts` covers veterinarian adaptive
  landing + BFF/page permission denial and the practice-manager
  shared-inbox fixture claim -> reply -> internal note -> release -> claim ->
  close flow, plus `/accept-invitation` invalid-link no-API-call state.
- Frontend gates: `pnpm lint` clean, `pnpm boundaries` (457 modules, 0
  violations), `pnpm contract:check` (OpenAPI types match), `pnpm typecheck`
  clean, `pnpm test` (37 files, 313 tests), `pnpm build` succeeded, and
  `pnpm exec playwright test --list` lists 25 tests.
- Local full-stack Playwright (real API with CI-equivalent env, Next dev
  server, seeded database): `e2e/staff-operations.spec.ts` passed 3/3 and the
  existing Playwright specs pass in groups (account, care, commerce,
  public/auth, axe; one emergency-route run hit a transient browser
  `ERR_NETWORK_IO_SUSPENDED`). Running all 25 tests in one invocation on a fast
  local machine can exhaust the API's documented auth throttle (10 requests /
  10 minutes per IP per route): the pre-existing suite already consumes 9
  `/auth/login` calls and the staff spec adds one login per seeded role (2).
  In CI, keep the suite serial and either allow the throttle window to expire,
  restart the API between the owner suite and the staff spec, or shard the
  staff spec; do not raise the API throttle. Re-run `pnpm db:seed` in
  `ruby-veterinary-api` to reset the inbox fixture after a staff spec run
  (CI already seeds before E2E). Local dev startup also requires non-empty
  `NEWSLETTER_CONFIRM_REDIRECT_URL`, `NEWSLETTER_UNSUBSCRIBE_REDIRECT_URL`,
  `API_PUBLIC_URL`, `PAYMENT_CALLBACK_URL`, and the DKIM trio when those `.env`
  keys are blank.
- API gates: `pnpm db:seed` run repeatedly (idempotent fixture reset),
  `pnpm lint` clean, `pnpm test -- --runInBand` (53 suites, 315 tests),
  `pnpm build` passed, `pnpm openapi:export` and `pnpm openapi:check` passed;
  no OpenAPI/controller diff was produced by this phase. The DKIM trio and
  URL env overrides above were supplied for export/check and API startup in a
  shell whose `.env` leaves them blank.
