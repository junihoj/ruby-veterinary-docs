# Phase 4 - Care Implementation Plan

> **ruby-veterinary Documentation**
>
> **Document:** Phase 4 - Care Implementation Plan
>
> **Version:** 1.0.0
>
> **Status:** Implemented
>
> **Owner:** Frontend / Platform
>
> **Classification:** Implementation Plan
>
> **Last updated:** 2026-12-25

---

## 1. Purpose

This document is the implementation plan for Phase 4 of the frontend
[Frontend Development Plan](./frontend-development-plan.md), built on the
Phase 0 foundation, the [Frontend Architecture](./frontend-architecture.md),
[Phase 1](./phase-1-public-site-and-auth.md),
[Phase 2](./phase-2-account.md) and
[Phase 3](./phase-3-commerce.md).

Phase 4 delivers the owner-facing care journey end to end:

- a dedicated appointment-request page plus the existing
  `/contact#appointment-request` form, with honest confirmation copy;
- a new-client intake stepper collecting only fields the API accepts;
- signed direct-to-storage medical-history uploads with real progress,
  cancel/retry, and an upload-success state;
- an intake confirmation that distinguishes signed-in status tracking from
  anonymous submissions;
- a signed-in, owner-scoped intake status check;
- unit/component/BFF tests, Playwright + axe coverage, and documentation of
  every API gap.

Emergency phone, hours, and location stay server-rendered in `OwnerShell` on
every route and remain visible within 3 seconds. Every emergency or degraded
state offers the clinic phone before or alongside any form action. Unsupported
API behavior is omitted and documented, never faked.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Routes | Add `/appointments` as the dedicated appointment-request page and `/intake` as the new-client intake page under `(site)` (static/ISR). Add `/intake/status` as a client-guarded dynamic page under `(account)`. Keep the real appointment form embedded on `/contact#appointment-request` so existing deep links and Phase 1 E2E keep working. No `/care` URL prefix. |
| Appointment form scope | Keep only API-supported fields: `contactName`, `contactPhone`, `contactEmail`, `petName`, `petSpecies?`, `reason`, `preferredWindowStart?`, `preferredWindowEnd?`, `urgency?`, plus the client-only consent gate. Do **not** add breed, preferred-contact, or multiple-pet fields. Confirmation says "request received - not a confirmed booking" and never links to a status check. |
| Intake stepper | Use three steps: **1 Your details -> 2 Medical history -> 3 Review**. Do not add the design prompt's "Your pets" step: the intake API has no pet fields and staff add pets when accepting the intake. Omit `preferredVetUserId` too (no public vet-user directory maps web profiles to `preferredVetUserId`). |
| Intake fields | Supported only: `contactName`, `contactPhone`, `contactEmail`, optional `addressLine1`, `addressLine2`, `city`, `postalCode`, `country` (2-letter, uppercased), `existingClient`, `notes` (max 4000), `historyUploadIds`. No preferred-contact or "how did you hear" fields. A required consent checkbox is UI-only and not sent to the API. |
| Anonymous vs signed-in intake | Intake submits anonymously or with an optional session. Uploads require a signed-in client. At step 2, signed-out users see a sign-in panel instead of a file input and may still submit without uploads. Confirmation for signed-in submitters links to `/intake/status`; anonymous confirmation shows the reference and tells them to call the clinic, because no anonymous lookup exists. |
| Draft / no save-and-continue | No server save/resume, no "Save and continue later" button, no autosave-to-account claim. Form state stays in React memory. Only when navigating to login (clicked sign-in or session-expiry redirect) is a one-time draft written to `sessionStorage` containing form fields only - no file bytes, upload URLs, or tokens. It is restored and removed on return to `/intake`, and cleared on successful submit or "Start over". |
| Upload flow | Client pre-validates PDF/JPEG, size 1 byte-10,485,760 bytes, max 8 files. `POST /api/uploads/sign` -> BFF Zod validation + upstream `POST /uploads/sign` -> BFF validates `uploadUrl` origin against configured storage origins -> browser XHR `PUT` directly to storage with only the returned headers, `withCredentials = false`, real progress and cancel support. Only PUT 2xx files enter `historyUploadIds`. No bytes pass through the API or BFF. |
| Upload success / file states | Inside step 2, completed uploads show a success summary (`role="status"`), filename, `formatFileSize`, size, and an "Uploaded" text pill. Copy says files are ready to send and will be checked by the clinic during review - not that they are approved. No "View" link (no owner download endpoint). "Remove" only removes the file from this draft; the pending upload row is not deleted by any owner endpoint. |
| Failure handling | Failed/rejected files are excluded from `historyUploadIds`; users can retry, re-sign after URL expiry, remove the file, or submit without it. Sign 413 `UPLOAD_TOO_LARGE` maps to a per-file size message. Sign/PUT 5xx or network failures show a plain panel with retry, clinic phone, and the option to continue without files. Submit is disabled while uploads are in flight. |
| Status check | `/intake/status` is signed-in owner-only. It accepts an `int_<uuid>` reference (prefilled from `?id=`), calls `GET /api/clients/intake/[id]/status`, and displays only the current status (`received`, `in_review`, `accepted`, `rejected`; unknown values fall back to "call the clinic"). 404 renders one neutral "not found in your account" state. An `apt_` reference explains that appointment-request status is not available online and gives the phone number. No email/reference anonymous lookup and no fabricated timeline/timestamps. |
| BFF routes | Existing `POST /api/appointment-requests` stays. New: `POST /api/clients/intake` (optional auth + CSRF + Zod + idempotency), `GET /api/clients/intake/[id]/status` (client auth), `POST /api/uploads/sign` (client auth + CSRF + Zod + 10 MB cap + origin check). No card/payment changes. |
| API changes | None required. Existing API endpoints and `test/care-path.e2e-spec.ts` cover the behavior. Frontend uses handwritten Zod schemas mirroring the runtime DTOs because the generated OpenAPI shapes for the care request DTOs are empty. Run API lint/test/openapi checks as regression gates; commit API only if something actually changes (not expected). |
| Shared/config | Reuse `formatFileSize`, `safeHttpUrl`, `StatePanel`, `Alert`, `Card`, `Button`, `Progress`, `Checkbox`, `Input`, `Textarea`, `Select`. Add `/intake/status` to `isDynamicAuthenticatedPath` for nonce CSP. CSP `connect-src` already includes storage origins via `STORAGE_PUBLIC_ORIGIN`; ensure env/docs/CSP tests cover it and add server-side storage-origin URL validation. |
| Accessibility / emergency | Every new page uses `OwnerShell` (static emergency bar, hours, address). Emergency notice with `tel:` link appears above every form. Stepper is a semantic `<ol>` with `aria-current="step"` and text "Step N of 3". Upload progress/status is announced with `role="status"`; errors use `role="alert"` with icon + text. Keyboard-operable file button/input, visible focus rings, 44px targets, focus moved to step heading on step change and to confirmation/status heading on completion. |
| No fake UI | Unsupported appointment lookup, anonymous status lookup, pets-step, save/resume, preferred-contact/how-heard, owner file view/delete, and intake history list are omitted and documented as gaps. No success state is shown before the relevant API/PUT call actually succeeds. |

---

## 3. Scope

### 3.1 In scope

**Frontend routes**

| Route | Group | Rendering | Purpose |
|---|---|---|---|
| `/appointments` | `(site)` | Static/ISR | Dedicated appointment-request form + "What happens next" sidebar |
| `/contact` (existing) | `(site)` | Static/ISR | Keep embedded `#appointment-request` form; add new-client intake link and signed-in status link |
| `/intake` | `(site)` | Static/ISR | Three-step intake stepper + uploads |
| `/intake/status` | `(account)` | Dynamic, `requireClientPage` | Owner-scoped intake status check; preserves `?id=` in `returnTo` |
| `/team`, `/services/[slug]` | `(site)` | Existing | Point booking CTAs at `/appointments`; old `/contact#appointment-request` anchors remain valid |
| `/account/...` | `(account)` | Existing | No new account sections (no API list of intake submissions) |

Add an `Appointments` link to `OwnerShell` navigation. Keep `Contact` and all
static emergency markup untouched.

**BFF routes** (`src/app/api/**/route.ts` thin re-exports of feature handlers)

| BFF route | Upstream Nest API | Auth | Validation / behavior |
|---|---|---|---|
| `POST /api/appointment-requests` (existing) | `POST /appointment-requests` | Optional | Existing Zod + CSRF + idempotency behavior; no contract change |
| `POST /api/clients/intake` | `POST /clients/intake` | Optional | `intakeSubmissionSchema` (`.strict()`), CSRF, 201; forwards valid `Idempotency-Key` (8-128 chars) or generates UUID; forwards client IP/user agent/request id; optional session bearer |
| `GET /api/clients/intake/[id]/status` | `GET /clients/intake/{id}/status` | Client | No CSRF; validates `int_<uuid>` param; returns `{ id, status }`; 404 passthrough |
| `POST /api/uploads/sign` | `POST /uploads/sign` | Client | CSRF; schema: `purpose: "medical_history"`, `filename` 1-255, `mimeType: application/pdf \| image/jpeg`, `byteSize` int 1-10,485,760; >10 MB -> 413 `UPLOAD_TOO_LARGE` without upstream call; validates returned URL origin; 200 |

All handlers return `no-store`, request ID, standard error envelopes, and map
upstream `RATE_LIMITED` with `Retry-After`, `VALIDATION_FAILED`,
`IDEMPOTENCY_CONFLICT`, `UPLOAD_TOO_LARGE`, `RESOURCE_NOT_FOUND`, and auth
failures as existing BFF handlers do.

**Features and files**

```text
src/features/care/
  index.ts
  server.ts
  api/
    schemas.ts                 # appointment, intake API/form/step, sign upload, status schemas + types
    client.ts                  # submitAppointmentRequest, submitIntake, signHistoryUpload, getIntakeStatus
    upload.ts                  # browser XHR PUT helper (progress/abort; no server-only imports)
    server/
      upstream.ts              # appointment, intake, sign upload, intake status + response Zod parsing
      handler.ts               # appointmentRequestHandler, intakeSubmissionHandler, signUploadHandler, intakeStatusHandler
      helpers.ts               # idempotency key, storage-origin URL validation, param schema helper
  hooks/
    use-intake-draft.ts        # React state + one-time sessionStorage handoff
    use-history-upload.ts      # file validation, sign->PUT queue, progress/abort/retry state
  components/
    appointment-request-form.tsx   # enhanced existing component
    appointment-request-page.tsx   # /appointments layout wrapper + sidebar
    intake-stepper.tsx
    intake-details-step.tsx
    intake-history-step.tsx
    history-upload-field.tsx
    uploaded-files-list.tsx
    intake-review-step.tsx
    intake-confirmation.tsx
    intake-status-view.tsx
    intake-status-badge.tsx
    care-emergency-note.tsx
```

Exports in `index.ts` are client-safe; `server.ts` re-exports server-only
handlers/upstream names. No deep feature imports.

**Tests**

- Frontend: Vitest/RTL/MSW for care schemas, BFF handlers, upload helper,
  appointment/intake/status components, security/config.
- Playwright: `e2e/care.spec.ts` covering appointment request, signed-in intake
  with real storage PUT, signed-out sign-in handoff, status edge states, and
  axe/emergency checks; CI full stack runs the upload against local API +
  SeaweedFS.

**Docs**

- New `ruby-veterinary-docs/implementations/frontend/phase-4-care.md`.
- Update `frontend-development-plan.md` and `frontend-architecture.md`.
- Update frontend `.env.example` comments for storage origin / uploads.

### 3.2 Out of scope

- Any new API endpoint or API behavior change.
- Anonymous appointment/intake status lookup, appointment status endpoint,
  save/resume links, owner upload view/delete/confirm, owner intake list,
  owner pet creation/edit, preferred-vet or multiple-pet intake.
- Staff triage/upload review screens (Phase 5).
- Changes to API emails/alerts or care documents.
- Chat refactor and final polish (Phase 7).

---

## 4. API behavior relied on and documented gaps

### 4.1 Relied-on API behavior (no API code change)

- `POST /appointment-requests`: optional auth; DTO fields as listed above; 201
  `{ appointmentRequestId: "apt_...", status: "received" }`; errors
  `VALIDATION_FAILED` 400, `IDEMPOTENCY_CONFLICT` 409, `RATE_LIMITED` 429
  (5/10min/IP).
- `POST /clients/intake`: optional auth; DTO fields as listed;
  `historyUploadIds` must be pending, unlinked, owned by caller; 201
  `{ intakeSubmissionId: "int_...", status: "received" }`; same errors/429.
- `POST /uploads/sign`: Bearer only; validates
  purpose/filename/mimeType/byteSize; 10 MB cap -> 413 `UPLOAD_TOO_LARGE`;
  returns `uploadId` (`upl_...` for `medical_history`), `objectKey`,
  `uploadUrl`, `method: "PUT"`, `headers`, `expiresAt` (15-minute URL). API
  stores only metadata.
- `GET /clients/intake/{id}/status`: Bearer only; owner-scoped; unknown/foreign
  -> 404 `RESOURCE_NOT_FOUND`; returns `{ id, status }` where status is
  `received | in_review | accepted | rejected`.
- Staff finalisation checks the object exists in storage (`UPLOAD_MISSING`
  otherwise). The clinic is the authority for review/acceptance.

### 4.2 Gaps and how the UI avoids faking them

| Gap | UI handling |
|---|---|
| No anonymous appointment/intake status lookup | Status page is signed-in only; anonymous confirmations have no lookup link and show the clinic phone |
| No appointment request status endpoint | No status link on appointment confirmation; `apt_` reference on status page explains lookup is unavailable and gives the phone |
| No save-and-continue/resume link | No "Save and continue later" button or autosave claim; tab-scoped one-time handoff across login only |
| No preferred-contact, how-heard, breed, preferred-vet selector fields | Omitted from forms; copy uses "we'll contact you using the details provided" |
| No multiple-pet intake / no pet fields | Three-step stepper without a pet step; copy notes pets are added by the clinic when reviewing the intake; `notes` lets owners mention pet names/history |
| No owner upload confirmation endpoint | "Uploaded" means browser PUT returned 2xx and the file is ready to send; clinic verification happens during staff review; only 2xx uploads enter `historyUploadIds` |
| No owner upload view/delete/list endpoints | No "View" link; "Remove" only drops the file from the draft; removal does not claim storage deletion |
| No owner list of intake submissions | Status lookup requires the `int_` reference; no fabricated account history section |
| No intake status timeline/timestamps | Show current status only; no invented "In review by..." events |
| No `rejectionReason` in owner status response | `rejected` state says the clinic could not accept it online and to call for details |

### 4.3 Contract sync

- No API schema/route changes, so no `contract:sync` change expected.
- `contracts/openapi.json` care request DTO schemas remain empty; feature Zod
  schemas are the source of frontend runtime validation and are tested against
  the API DTO constraints in `care.requests.dto.ts`.

---

## 5. Frontend architecture and data flow

### 5.1 Feature ownership and boundaries

- `care` owns all new schemas, client calls, server handlers/upstreams,
  components, hooks, and upload logic.
- `shared/` additions: `/intake/status` in `isDynamicAuthenticatedPath`;
  server-side storage URL origin allowlist helper (reuse existing CSP origin
  config); tests. No shared imports from features.
- `auth`: reuse existing `requireClientPage(returnTo)` query-preserving pattern
  from `/checkout/return`; no change expected.
- `clinic-content` and `OwnerShell` only consume existing clinic data; forms
  receive `phone`/`phoneHref` as props.
- No deep feature imports; `pnpm boundaries` must pass. `shared/` never imports
  features.

### 5.2 Appointment request

- Keep `/api/appointment-requests` handler and upstream; improve
  `AppointmentRequestForm`:
  - emergency notice and call link above the fields;
  - success panel with reference, status, and plain "this is a request, not a
    confirmed booking" copy; call CTA; "Submit another request";
  - map `VALIDATION_FAILED` field details, `RATE_LIMITED` with retry-after
    copy, `IDEMPOTENCY_CONFLICT`, 5xx/network with request reference and phone;
  - keep one idempotency key for identical retries; rotate the key when the
    submitted payload changes after an error or after success;
  - no status-check link.
- `/appointments` renders the same component with sidebar: "What happens next"
  (review request -> clinic contacts you -> confirm exact time), clinic
  hours/phone, and a link to `/intake` for new clients.
- `/contact` keeps the component at `#appointment-request`; add a small "New to
  the clinic? Start new-client intake" card linking `/intake` and a "Check an
  existing intake" link to `/intake/status`.
- Existing `/team` and `/services/[slug]` booking CTAs move to `/appointments`;
  external/old links to `/contact#appointment-request` still resolve to the
  real form.

### 5.3 Intake stepper and draft flow

1. **Your details**
   - Name, phone (E.164 helper), email required; optional address fields;
     country 2-letter uppercase; "I'm already a client of the clinic" checkbox
     (`existingClient`).
   - Validate the step with a dedicated Zod step schema; `Continue` advances
     and focuses the new step heading.
2. **Medical history**
   - Optional `notes` textarea (0-4000, helper copy).
   - Upload section:
     - Signed-out: sign-in panel explaining uploads need an account and
       signed-in submissions can be tracked; link saves one-time draft and goes
       to `/login?returnTo=/intake`. Also honest note that they can skip uploads
       and submit anonymously.
     - Signed-in: file picker (hidden real `<input type="file" multiple
       accept=".pdf,.jpg,.jpeg,application/pdf,image/jpeg">` + labelled button),
       drag/drop optional, file validation messages, upload queue rows with real
       progress/cancel/retry/remove, and upload-success summary when at least
       one file completed.
     - `useHistoryUpload` flow: validate file -> `signHistoryUpload({ purpose:
       "medical_history", filename, mimeType, byteSize })` -> BFF response
       validated -> XHR PUT to `uploadUrl` with `headers` and no credentials ->
       on 2xx mark ready; on failure mark failed and exclude ID. If URL
       expired/failed before upload, allow retry via new sign. Draft saves only
       field values before any auth navigation; after return file selection
       starts fresh.
   - Submit is disabled while any upload is in flight; users may remove or wait
     for files. "Back" returns to details; "Continue to review" is available
     even with zero files.
3. **Review**
   - Summary of details and ready files (with edit links back to each step),
     client-only consent checkbox required to submit, emergency call link.
   - Submit builds payload with only ready `historyUploadIds` and trimmed
     optional fields; generates/retains an idempotency key for retries of the
     same payload; rotates on edits.
   - On success: clear draft, show `IntakeConfirmation` with `int_...`
     reference, API status ("received"), plain next-steps copy; if session
     present, "Check intake status" link to `/intake/status?id=...`; if
     anonymous, copy explaining online status is unavailable and to call with
     the reference.
   - On errors: `VALIDATION_FAILED` maps field errors and moves to the relevant
     step; `RATE_LIMITED` shows wait/phone copy; `IDEMPOTENCY_CONFLICT`
     explains and rotates key; upload-ID errors return to step 2 to
     re-upload/remove; 5xx/network preserves values, same key for retry, and
     shows phone.

### 5.4 Status check

- Server page reads optional `id` search param, builds
  `returnTo=/intake/status?id=...` (URL-encoded), calls
  `requireClientPage(returnTo)`, and renders `IntakeStatusView` with clinic
  phone.
- Client view:
  - labelled reference input + helper "Starts with int_"; prefilled from `?id=`
    but explicit "Check status" button for accessibility and tests; result
    status announced;
  - pre-validation: empty/malformed -> inline message; `apt_` or other prefix
    -> plain "Appointment request status isn't available online yet. Call the
    clinic with your reference" + phone, no API call;
  - valid `int_` -> `getIntakeStatus(reference)` -> `IntakeStatusBadge` + plain
    description for the four statuses; unknown status -> neutral "We can't
    display this status - call the clinic";
  - `RESOURCE_NOT_FOUND` 404 -> single neutral "We couldn't find an intake with
    that reference in your account. Check the reference or call the clinic.";
  - auth/session errors handled by existing `apiFetch` / guard behavior;
    network/5xx -> retry + phone.
- No anonymous form and no appointment lookup.

### 5.5 Browser upload, CSP, and storage

- `POST /api/uploads/sign` BFF validates returned `uploadUrl`:
  - must parse as `http:`/`https:` with no credentials;
  - origin must match one of the configured storage origins (from
    `STORAGE_PUBLIC_ORIGIN`/`NEXT_PUBLIC_STORAGE_ORIGIN`, same source as CSP).
    If none configured or mismatched -> fail closed with
    `UPSTREAM_INVALID_RESPONSE` mapped to a plain "File uploads are temporarily
    unavailable - you can submit without files or call the clinic" message.
- XHR helper (`api/upload.ts`):
  - validates URL with `safeHttpUrl`; never adds cookies/auth headers; sets only
    API-provided headers; `withCredentials = false`;
  - reports upload progress (`loaded`/`total`) and supports `abort()`;
  - resolves on 2xx; rejects on non-2xx, network error, abort, or timeout.
- CSP `connect-src` already includes configured storage origins; `src/proxy.ts`
  CSP tiers need no new template logic beyond `/intake/status` in
  `isDynamicAuthenticatedPath`. `.env.example` comments should make clear
  `STORAGE_PUBLIC_ORIGIN` must be the browser-reachable storage origin matching
  presigned upload URLs.
- SeaweedFS 3.99 applies its global `-s3.allowedOrigins` only to
  service-level routes; object preflights and responses need bucket-level CORS.
  `ruby-veterinary-api/prisma/seed.ts` now applies `PutBucketCorsCommand`
  immediately after `CreateBucketCommand`, deriving `AllowedOrigins` from
  `CORS_ORIGINS` (default `http://localhost:3001,http://localhost:3000`), and
  the root CI seed step sets `CORS_ORIGINS`. Manual local verification:
  `OPTIONS /ruby-veterinary/uploads/history/probe-test` and browser `PUT`
  returned 200 with `Access-Control-Allow-Origin: http://localhost:3001`.
  Production object storage must configure the equivalent bucket CORS rule for
  the frontend origin, `PUT`, and `Content-Type`. Documented in the phase doc
  and runbook/env note. No BFF byte proxy fallback.

---

## 6. Route and file changes

```text
src/app/(site)/appointments/page.tsx            # new dedicated appointment request page
src/app/(site)/intake/page.tsx                  # new intake stepper page (client islands)
src/app/(account)/intake/status/page.tsx        # new guarded status page (dynamic via account layout)
src/app/(site)/contact/page.tsx                 # keep form; add intake/status links
src/app/(site)/team/page.tsx                    # booking CTA -> /appointments
src/app/(site)/services/[slug]/page.tsx         # booking CTA -> /appointments
src/app/_components/owner-shell.tsx             # nav link to /appointments
src/app/api/clients/intake/route.ts             # POST re-export
src/app/api/clients/intake/[id]/status/route.ts # GET re-export
src/app/api/uploads/sign/route.ts               # POST re-export
src/features/care/**                            # new/extended feature files listed above
src/shared/config/security.ts                   # isDynamicAuthenticatedPath + storage-origin URL helper
```

Notes:

- Implemented: `/intake/status` under `(account)` coexists with `/intake` in
  `(site)`; `pnpm build` emits both routes, with `/intake/status` dynamic,
  guarded by `requireClientPage`, and preserving `?id=` in login `returnTo`.
- `/appointments` and `/intake` remain static/ISR with `OwnerShell`; session
  state for the upload panel is client-only via `useAuthSession`, so no cookie
  read in the page shell.

---

## 7. Testing and CI

### 7.1 API regression

No API product or OpenAPI contract changes. Run existing `pnpm lint`,
`pnpm test`, and OpenAPI checks (`openapi:export` + `openapi:check`) in
`ruby-veterinary-api` as regression gates. The only API-repo change is
`prisma/seed.ts`, which configures the S3 bucket CORS rule from
`CORS_ORIGINS` after bucket creation for browser direct uploads.
`test/care-path.e2e-spec.ts` already covers intake/status ownership/upload
PUT/finalise/reject; no change required.

### 7.2 Frontend unit/BFF tests (Vitest + MSW)

Extend `tests/unit/care.test.ts` and add `tests/unit/care-handlers.test.ts`:

- Appointment: existing tests retained; idempotency key rotation/retention
  helper; rate-limit mapping; optional-auth bearer forwarding.
- Intake schema: valid minimal/full payloads, E.164 phone, email, 2-letter
  country, max lengths, strict rejection of unknown fields (e.g.
  `preferredContact`), `historyUploadIds` prefix validation, max 8 rule.
- Intake handler: optional auth (no header when signed out, bearer when session
  present), CSRF rejection, validation 422 without upstream call, idempotency
  key forwarded/generated, client IP forwarded, 201 response, upstream
  400/409/429/5xx passthrough and `Retry-After`.
- Sign handler: client auth required (401 with no session), CSRF, purpose must
  be `medical_history`, mime allowlist, `byteSize` exactly 10 MB passes,
  10 MB + 1 returns 413 `UPLOAD_TOO_LARGE` without upstream, generated upload
  response required fields/origin allowlist, mismatch ->
  `UPSTREAM_INVALID_RESPONSE`, upstream 413 passthrough.
- Status handler: client auth required, GET needs no CSRF, malformed/`apt_` id
  rejected before upstream, valid `int_` forwarded with bearer, 404
  passthrough, no-store.
- Upload helper tests with fake XHR/transport: headers only,
  `withCredentials === false`, progress callback, abort, non-2xx failure, URL
  scheme validation.

### 7.3 Frontend component tests (RTL)

Add `tests/components/care.test.tsx`:

- Appointment form: emergency notice/call link, required errors, success
  reference/not-confirmed copy, no status link, error mappings (422/429/409/5xx),
  key reuse on retry and rotation on edit.
- Intake stepper: step navigation/focus, details validation, optional fields,
  signed-out upload sign-in panel (no file input) and anonymous submit path,
  signed-in sign->PUT success flow with real progress announcements, validation
  for type/size/count, 413/5xx sign failure, failed-PUT exclusion from payload,
  remove file, upload-success summary, review consent gate, payload contains
  only ready `historyUploadIds`, confirmation signed-in vs anonymous states,
  one-time `sessionStorage` draft save/restore/clear, no "Save and continue
  later" or "View" affordances, no pet step.
- Status view: malformed/`apt_` handling without API call, all four status
  renderings, unknown-status fallback, 404 neutral state, retry/phone on 5xx,
  `aria-live`/focus behavior.
- Existing axe-oriented component patterns remain green.

### 7.4 Security/config tests

- `tests/unit/security.test.ts`: `isDynamicAuthenticatedPath("/intake/status")
  === true`; `/intake` and `/appointments` false; CSP `connect-src` includes
  configured `STORAGE_PUBLIC_ORIGIN`; storage-origin URL validation allows
  configured origins and rejects others/credentials/non-http schemes.
- Ensure no test relies on `STORAGE_PUBLIC_ORIGIN` being unset.

### 7.5 Playwright E2E (`e2e/care.spec.ts`, CI full stack)

Add serial spec against real local API + SeaweedFS:

1. **Appointment request**: visit `/appointments`, verify emergency
   bar/hours/address, submit a valid request, see `apt_...` confirmation,
   explicit "not a confirmed booking", no status-check link, axe
   serious/critical clean. Existing `/contact#appointment-request` test remains.
2. **Signed-in intake + real storage upload**:
   - register fresh client via existing BFF helper; sign in;
   - go to `/intake`, fill details, continue to medical history, select a small
     generated PDF (e.g. `page.setInputFiles` with a PDF buffer) and optionally
     a JPEG;
   - wait for the sign response and assert the cross-origin storage `PUT`
     response is 2xx; wait for "Uploaded" status/success summary and axe check;
   - continue to review, consent, submit; assert `int_...` confirmation and
     status link; open `/intake/status?id=...` and see `Received`; verify
     `/api/clients/intake/<id>/status` via the page request context returns 200
     `received` (optional staff-API object-head check not required).
3. **Signed-out upload prompt + draft restore**: with a registered account but
   signed-out browser, fill intake details, at step 2 verify sign-in CTA (no
   file input); click sign-in, log in with returnTo `/intake`, assert draft
   details restored and continue to upload/submit (or at least verify restored
   step and upload enabled).
4. **Status edge states**: signed-in `apt_...` reference shows
   appointment-status-unavailable copy + phone; a random `int_...` shows neutral
   not-found; signed-out `/intake/status` redirects to login with returnTo
   preserved. Keep submissions within API's 5/10min/IP route throttle (<=2
   intake submissions and <=1 appointment submission in this spec).
5. Extend emergency/axe coverage where cheap to `/appointments`, `/intake`,
   `/intake/status`.

CI/environment:

- Root CI already starts SeaweedFS and sets API
  `S3_ENDPOINT=http://localhost:8333` and frontend
  `STORAGE_PUBLIC_ORIGIN=http://localhost:8333`. The seed step now also sets
  `CORS_ORIGINS` so `pnpm db:seed` applies the bucket CORS rule; E2E uses
  `STORAGE_PUBLIC_ORIGIN` to match storage PUT responses and needs no new
  secrets.
- Playwright local runs require the Docker stack (`postgres`, `seaweedfs`) plus
  API and the frontend dev server; run the full suite with `--workers=1` to
  avoid dev compile contention and keep the auth login budget under the API's
  10-per-10-min per-route throttle.

---

## 8. Documentation updates

- New `ruby-veterinary-docs/implementations/frontend/phase-4-care.md`: status,
  scope, locked decisions, route/BFF map, upload flow/CSP/storage CORS notes,
  **API gaps and exact UI behavior** (table above), verification results, E2E
  notes/any local-stack caveat.
- `ruby-veterinary-docs/implementations/frontend/frontend-development-plan.md`:
  status -> Phases 0-4 implemented; check off Phase 4 bullets; link phase doc.
- `ruby-veterinary-docs/implementations/frontend/frontend-architecture.md`:
  status line, route group/shell notes (if needed for `/intake/status`), CSP
  dynamic path list (`/intake/status`), new `10.4 Phase 4 care` section
  summarizing feature ownership, BFF routes, upload egress, gaps, and tests;
  testing/CI sentence mentions care E2E.
- `ruby-veterinary-web-frontend/.env.example`: clarify
  `STORAGE_PUBLIC_ORIGIN` is required for presigned uploads/media,
  browser-reachable, and must match CSP + storage CORS.
- Optional runbook note in existing docs about storage CORS/frontend-origin
  requirement; no API OpenAPI/docs contract changes.

---

## 9. Implementation order

1. Shared config/security helpers + tests (`/intake/status` dynamic path,
   storage URL allowlist).
2. Care schemas, upstream calls, BFF handlers, route re-exports, unit tests
   (intake/sign/status + appointment coverage).
3. Appointment form/page work: `/appointments`, contact links, team/services
   CTA updates, component tests, existing E2E regression.
4. Intake stepper components/hooks/upload helper + `/intake` page + component
   tests.
5. Status page/view + confirmation links + component tests.
6. `e2e/care.spec.ts`, axe/emergency checks, CI/env verification.
7. Docs updates; run all gates; commit/push docs, frontend, root (API only if
   changed; not expected).

---

## 10. Verification gates

- Frontend: `pnpm lint`, `pnpm boundaries`, `pnpm contract:check`,
  `pnpm typecheck`, `pnpm test`, `pnpm build`,
  `pnpm exec playwright test --list`; run `pnpm test:e2e` if the full local
  stack is available (otherwise CI `frontend-e2e`).
- API regression: `pnpm lint`, `pnpm test`, OpenAPI check (no API diff expected).
- Docs: verify links and env/CSP notes.
- Commit/push sequence: `ruby-veterinary-docs` -> `ruby-veterinary-web-frontend`
  -> repo root submodule pointer commit (plus API commit only if an API change
  becomes necessary). Follow existing commit conventions; do not include
  unrelated work.

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Browser direct PUT blocked by storage CORS or wrong presigned host | Verify actual PUT in CI E2E; API seed applies SeaweedFS bucket CORS from `CORS_ORIGINS` (required for object preflights/responses); require `S3_ENDPOINT`/presigned URL origin to match `STORAGE_PUBLIC_ORIGIN`; document production bucket CORS; degrade with phone/allow submit without files - no byte proxy fallback |
| Storage URL not in CSP | Existing CSP storage origins + new tests; `.env.example`/docs make `STORAGE_PUBLIC_ORIGIN` explicit |
| Upload ID linked without object / staff finalise fails | Only include IDs after PUT 2xx; failed/aborted uploads never enter `historyUploadIds`; retry/re-sign on expiry; UI calls state "ready to send", not clinic-approved |
| Idempotency conflict after edits or duplicate submit | Key retained only for identical payload retries; rotate on field/file changes and conflicts; disable submit while pending |
| Draft loss on sign-in redirect | One-time tab-scoped `sessionStorage` handoff of fields only; restored+cleared on return; files re-selected; no autosave/save-resume claim |
| Route conflict `/intake` vs `/intake/status` across groups | `pnpm build` validates route tree; if Next objects, place status page under `(site)` with explicit `dynamic = "force-dynamic"` and keep guard/page in `(site)` shell |
| Playwright flakiness/rate limits | Small deterministic file fixtures, wait on storage PUT response + UI status, serial spec, budget API form calls under throttle |
| Duplicate appointment form on `/contact` and `/appointments` | Same component, no duplicated logic; existing `/contact` E2E kept as regression |

---

## 12. Assumptions to confirm

1. `/appointments` is the canonical booking page, but
   `/contact#appointment-request` keeps the embedded form (rather than replacing
   it with a link) to preserve deep links/tests.
2. Three-step intake (no "Your pets" step) is accepted as the honest adaptation
   of the four-step design prompt.
3. Anonymous intake without uploads is allowed; upload and status checks require
   sign-in; only signed-in confirmations show a status-check link.
4. The 8-file limit is enforced client-side and at the BFF (the API does not
   enforce a count).
5. Consent on intake/appointment is a UI-only gate, not sent to the API.
6. No API or OpenAPI changes are needed for Phase 4.
7. One-time `sessionStorage` handoff across login is acceptable; no
   server-side save-and-continue.

---

## 13. Implementation and verification summary

**Implemented:** 2026-12-25.

### 13.1 Delivered

- `/appointments` and the shared appointment form on
  `/contact#appointment-request`: API-supported fields only, client-only consent
  gate, emergency notice, honest "request received - not a confirmed booking"
  confirmation with `apt_...` reference, no appointment-status link, and
  idempotency-key reuse/rotation.
- `/intake`: three-step stepper (`Your details` -> `Medical history` ->
  `Review`), no pets step; optional signed-in-only PDF/JPEG uploads with
  1 byte-10,485,760 byte validation, max 8 files, BFF sign call and direct XHR
  `PUT` to storage (API-provided headers only, `withCredentials = false`, no
  byte proxy); progress/cancel/retry/remove and upload-success summary; only
  2xx storage PUTs enter `historyUploadIds`. One-time tab-scoped
  `sessionStorage` draft handoff survives the login redirect (fields only, no
  files/URLs/tokens; no server save/resume or autosave claim).
- Intake confirmation shows `int_...` and the status link only when signed in;
  anonymous confirmation explains status lookup is unavailable and shows the
  clinic phone.
- `/intake/status`: signed-in owner-only; preserves `?id=` across login;
  displays only the current API status; unknown values fall back to call-clinic
  copy; 404 renders one neutral not-found state; `apt_` references explain that
  online appointment-request status is unavailable and show the phone. No
  anonymous lookup, owner history list, timeline/timestamps, rejection reason,
  or owner upload view/delete.
- BFF/config/runtime: care handlers and routes as listed in section 5;
  `isDynamicAuthenticatedPath("/intake/status")`; storage-origin URL validation
  via `getStorageOrigins`/`isAllowedStorageUrl`; `.env.example` documents
  browser-reachable `STORAGE_PUBLIC_ORIGIN` and `MEDIA_PUBLIC_ORIGINS`; the BFF
  session service singleton is anchored on `globalThis` so Next dev route
  handlers and server components share the same session store instance (fixes
  false session-expired redirects).
- Storage CORS: API `prisma/seed.ts` applies `PutBucketCorsCommand` from
  `CORS_ORIGINS` after bucket creation; root CI seed step sets `CORS_ORIGINS`.
  Verified locally with real SeaweedFS 3.99: bucket `OPTIONS` and browser `PUT`
  return 200 with `Access-Control-Allow-Origin: http://localhost:3001`.

### 13.2 Gate results

- Frontend (`ruby-veterinary-web-frontend`):
  - `pnpm lint` - pass.
  - `pnpm boundaries` - pass (316 modules, 923 dependencies, zero violations).
  - `pnpm contract:check` - pass (OpenAPI types match `contracts/openapi.json`).
  - `pnpm typecheck` - pass.
  - `pnpm test` - pass: 34 files, 253 tests.
  - `pnpm build` - pass (Next.js 16.3.8); route table includes `/appointments`,
    `/intake`, `/intake/status`, `/api/clients/intake`,
    `/api/clients/intake/[id]/status`, and `/api/uploads/sign`.
  - Playwright full suite against the local stack
    (`pnpm exec playwright test --workers=1`, Postgres + SeaweedFS + API + Next
    dev, matching CI env): 22/22 passed in 3.7m, including `e2e/care.spec.ts`
    (6 tests), real browser storage PUT, emergency-info 3-second route sweep,
    and axe smoke.
- API regression (`ruby-veterinary-api`):
  - `pnpm db:seed` with `S3_*` and `CORS_ORIGINS` - pass twice (idempotent).
  - `pnpm lint` - pass.
  - `pnpm test` - pass: 53 suites, 315 tests, 35 snapshots.
  - `pnpm build` - pass.
  - `pnpm openapi:export` and `pnpm openapi:check` - pass (no OpenAPI/docs
    contract diff).
- API gap matrix: implemented as documented in section 5 - unsupported
  behavior is omitted and replaced with plain-language copy and the clinic
  phone; no byte proxy or fake success state.

### 13.3 E2E/local caveats resolved

- Next's account `loading.tsx` streams the shell before `notFound()` resolves,
  so unknown orders return HTTP 200 with `noindex` and the neutral not-found
  UI; the test asserts that noindex soft-404 state.
- Full-suite auth login clicks stay within the API's per-route/IP
  10-per-10-min throttle (10 logins across 22 tests; the unknown-order check
  shares the signed-in checkout journey).
- Existing E2E selectors/timeouts were made deterministic for cold Next dev
  compiles and the cart drawer state; emergency-shell assertions still enforce
  visibility within 3 seconds per route.
