# Identity & Access Data Model

> **ruby-veterinary Documentation**
>
> **Document:** Identity & Access Data Model
>
> **Version:** 1.0.0
>
> **Status:** Living Document
>
> **Owner:** Identity & Access Bounded Context
>
> **Classification:** Generic Domain
>
> **Schema:** `identity`

---

# Purpose

Defines the tables behind who anyone is and what they may do: client accounts, staff accounts, additive roles, sessions, and staff membership. This is the authentication foundation every other context trusts; it never stores pet, clinical, or order data.

---

# Responsibilities

The Identity & Access context owns:

- Client and staff user accounts
- Credentials and authentication state
- Roles (additive) and role assignment
- Sessions and refresh-token rotation state (ADR-0011)
- Staff membership linking users to the clinic

It does **not** own client profiles, pet records, orders, or any clinical data. Those live in their respective contexts and reference `users.id` by id.

---

# Aggregate Roots

| Aggregate | Root | Notes |
|-----------|------|-------|
| User | `users` | Roles and staff membership attach to it; sessions are children |
| Role | `roles` | Seeded once; assignments are join rows, not role copies |

---

# Entities

## users

A unique digital identity for a pet owner or a clinic staff member.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised as `usr_…` |
| email | citext | no | Unique; login identifier |
| password_hash | text | no | Argon2id; never logged, never exported |
| display_name | text | yes | Shown in back office and inbox |
| phone | text | yes | E.164; used for WhatsApp correlation when provided |
| kind | text | no | `client` \| `staff` |
| email_verified_at | timestamptz | yes | Null until verified |
| status | text | no | `active` \| `suspended` \| `deleted` |
| last_login_at | timestamptz | yes | Informational |
| created_at | timestamptz | no | Default `now()` |
| updated_at | timestamptz | no | On update trigger or ORM hook |
| deleted_at | timestamptz | yes | Soft delete for account closure |

**Indexes**

- `uq_users_email` unique on `email`
- `ix_users_kind_status` on `(kind, status)`

**Invariants**

- Exactly one row per email; email is never reused after soft delete
- `kind` is immutable after creation
- Staff users require at least one role assignment before any staff API succeeds

## roles

Seeded additive role catalogue.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| code | text | no | Unique: `client`, `receptionist`, `veterinarian`, `vet_technician`, `practice_manager` |
| name | text | no | Display label |
| created_at | timestamptz | no | Seed time |

**Invariants**

- Codes are fixed in migrations; application code never inserts ad-hoc roles
- Roles accumulate (a veterinarian who also publishes is `veterinarian` + content write grant), they do not replace

## user_roles

Many-to-many between users and roles.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| user_id | uuid | no | FK → `users.id` (same schema) |
| role_id | uuid | no | FK → `roles.id` |
| granted_at | timestamptz | no | Audit of when access appeared |
| granted_by | uuid | yes | FK → `users.id` (practice manager) |

**Indexes**

- PK `(user_id, role_id)`

## sessions

Refresh-token rotation state (ADR-0011). Access tokens are stateless JWTs; this table is what makes revocation possible.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| user_id | uuid | no | FK → `users.id` |
| refresh_token_hash | text | no | SHA-256 of the rotating refresh token |
| device_label | text | yes | Best-effort client description |
| ip | inet | yes | Last seen |
| user_agent | text | yes | Last seen |
| expires_at | timestamptz | no | Hard expiry |
| revoked_at | timestamptz | yes | Logout, compromise, or rotation replacement |

Rotation and reuse: every refresh inserts a new session and atomically revokes the previous row. Presenting a revoked or already-rotated refresh token is treated as compromise — all of that user's sessions are revoked and the request fails `401 INVALID_CREDENTIALS`.
| created_at | timestamptz | no | |

**Indexes**

- `ix_sessions_user_active` on `(user_id)` where `revoked_at is null`
- `ix_sessions_expires` on `expires_at`

**Invariants**

- Refresh tokens rotate on every use; the previous row is revoked atomically
- Revoking a session revokes the refresh chain immediately
- Expired sessions are never accepted

## staff_memberships

Links a staff user to the clinic and records employment metadata used for display and inbox attribution.

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| user_id | uuid | no | FK → `users.id`; one row per staff user for this single clinic |
| job_title | text | yes | e.g. `Veterinarian` |
| published | boolean | no | Whether the profile appears on the public staff grid (content context reads a projection) |
| starts_on | date | yes | |
| ends_on | date | yes | Null while active |
| created_at | timestamptz | no | |

**Invariants**

- At most one open membership per staff user (single clinic product)
- Public staff display never exposes email, phone, or session data

---

# Cross-Context References

Other schemas reference `users.id` by id only:

| Referencing context | Reference |
|---------------------|-----------|
| Client & Patient Records | `clients.user_id` |
| Publishing | article author → staff user id (via content staff profile) |
| Care Messaging | inbox agent → staff user id |
| Operations | audit actor → user id |

No other schema copies email, password hash, or role rows.

---

# Security Notes

- Passwords hashed with Argon2id; no password ever in a log line
- Refresh token hashes only; raw tokens exist solely in the client
- Role checks live in the API (nest access guards); the database does not encode authorisation
- Account deletion is soft at first, with retention-aware consumer handling and per-context retention rules documented in `../runbooks/data-retention-and-deletion.md` (M14)

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `../domain-model.md` | Identity domain summary |
| `../api-specification.md` | Auth API endpoints |
| `../architectural-decision-record.md` | ADR-0011 token session model |
| `../database/database-architecture.md` | `identity` schema placement |

---

# Acceptance Criteria

- Register/login/refresh/logout flows operate entirely within this schema
- Role codes in production match the seeded migration exactly
- Session revocation is observable in `sessions.revoked_at` within one request cycle
- No other schema contains `password_hash` or refresh-token state

---

# Guiding Principle

> **Identity is boring on purpose. Everything interesting in this product happens after this schema says the actor is allowed to be there.**

---

## M13 — Staff accounts and token invalidation

### `identity.users`
- `password_hash` becomes nullable: invited users have no password until they
  accept an invitation.
- `status` adds `invited` (`active | invited | suspended | deleted`).
- `token_version integer not null default 0` — access tokens carry `ver`; a
  stale version is rejected by `AuthGuard`.

### `identity.staff_invitations` (new)
One-time set-password invitations:

| Column | Notes |
|---|---|
| `id` | PK |
| `user_id` | FK → users |
| `token_hash` | SHA-256 of the signed invitation token |
| `jti` | unique one-time id |
| `expires_at` | invitation expiry |
| `used_at` / `revoked_at` | single-use and resend/revocation markers |
| `created_by` | inviting manager |
| `created_at` | |

Indexes: unique `token_hash`, unique `jti`, `(user_id, expires_at)`.

### Staff administration rules
- Invitations are signed HMAC tokens; no password is generated, returned, or
  emailed.
- Accept sets an Argon2id password, activates the user, bumps `token_version`,
  revokes old refresh sessions, and returns tokens.
- Role changes bump `token_version` and revoke nothing else; the next request
  with an old token fails.
- Deactivation suspends the account, bumps `token_version`, and revokes all
  refresh sessions. Reactivation bumps `token_version` again.
- A manager cannot change their own roles (`403 SELF_ROLE_CHANGE_FORBIDDEN`) and
  the last active `practice_manager` cannot be removed or deactivated
  (`409 LAST_PRACTICE_MANAGER`).

---

## M14 — Password reset, email verification, export, and deletion requests

Migration `20261217090000_m14_publishing_identity` is additive.

### Backfill: `identity.users.email_verified_at`
Inside the migration, pre-M14 active users are grandfathered as verified:

```sql
UPDATE identity.users
SET email_verified_at = COALESCE(created_at, now())
WHERE email_verified_at IS NULL
  AND status = 'active';
```

New registrations remain unverified. Seed staff/client fixtures are marked
verified; invited staff are verified when they accept an invitation.

### `identity.password_reset_tokens` (new)
| Column | Notes |
|---|---|
| `id` | PK |
| `user_id` | FK → `users.id` |
| `token_hash` | unique; SHA-256 of the raw signed token |
| `jti` | unique one-time id |
| `expires_at` | hard expiry (`PASSWORD_RESET_TTL_MINUTES`, default 30) |
| `used_at` | nullable single-use marker |
| `created_at` | default `now()` |

Index `(user_id, expires_at)`.

### `identity.email_verification_tokens` (new)
Same shape and indexes as password-reset tokens, stored separately for purpose
isolation (`EMAIL_VERIFICATION_TTL_HOURS`, default 24).

### Account token lifecycle
- Tokens are HMAC-SHA256 signed compact payloads carrying `sub`, `jti`, `exp`,
  and `purpose` (`password_reset` | `email_verify`) using `AUTH_TOKEN_SECRET`
  (production boot rejects the development default).
- Only the SHA-256 hash and `jti` are stored. Issuing a new token marks prior
  active tokens for that user/purpose used.
- Consumption is conditional on `used_at IS NULL` and `expires_at > now`.
  Invalid, expired, reused, or wrong-purpose tokens return `400 INVALID_TOKEN`.
- Forgot password is neutral `202` for unknown/inactive/passwordless accounts.
  Reset updates the hash, bumps `token_version`, revokes all sessions,
  invalidates `TokenVersionStore`, and emits `PasswordChanged`.
- Registration is transactional with verification-token issuance and
  `ClientRegistered` + `EmailVerificationRequested` outbox events. Verify marks
  `email_verified_at`, consumes the token, and emits `ClientEmailVerified`.
  Resend replaces active tokens for unverified clients and is a neutral no-op
  for verified/staff users.
- Auth DTOs include additive `emailVerified: boolean` on register/login/me.
- Commerce gating reads `IdentityFacadePort`; `REQUIRE_VERIFIED_EMAIL_FOR`
  (default `rx,subscription`; empty disables) gates Rx checkout and
  subscription creation with `422 EMAIL_VERIFICATION_REQUIRED`. Non-Rx checkout,
  browsing, and renewals are unaffected.

### `identity.data_export_requests` (new)
| Column | Notes |
|---|---|
| `id` | PK |
| `user_id` | FK → `users.id` |
| `status` | `queued \| processing \| completed \| failed` |
| `object_key` | nullable archive object key (`exports/<userId>/<requestId>`) |
| `requested_at` / `started_at` / `completed_at` / `expires_at` | lifecycle timestamps; expiry from `DATA_EXPORT_URL_TTL_HOURS` capped at 7 days |
| `error` | safe error summary only |

Index `(user_id, requested_at DESC)`. `GET /auth/me/data-export` returns the
active request if one is queued/processing, otherwise creates a row and enqueues
pg-boss `identity.data-export` with per-user singleton key. The worker assembles
sections via facade reads only (identity profile, client/pets/medical metadata,
intake/appointments, commerce orders/subscriptions/payments/refunds/grants,
pharmacy requests/decisions, care-messaging client-visible conversations,
publishing newsletter state), writes a gzipped JSON archive, signs a
`presignDownload` URL with the configured TTL, marks completed, and emits
`DataExportReady`. No password hashes, tokens, session secrets, or internal
staff notes are included. Expired objects are deleted and keys cleared by
housekeeping; safe request metadata is retained.

### `identity.deletion_requests` (new)
| Column | Notes |
|---|---|
| `id` | PK |
| `user_id` | unique FK → `users.id` |
| `status` | `requested \| processing \| completed` |
| `requested_at` | default `now()` |
| `processed_at` | nullable |

`POST /auth/me/deletion-request` is idempotent and returns
`202 { status: 'requested' }`. In the initial transaction the user becomes
`deleted` with `deleted_at`, password/display name/phone cleared, `token_version`
bumped, all sessions revoked, `TokenVersionStore` invalidated, and
`AccountDeletionRequested` emitted. Email is preserved as a non-reusable
tombstone pending the open legal question in the retention policy. Context
consumers apply retention-aware changes idempotently; see
`../runbooks/data-retention-and-deletion.md`.

### Housekeeping (pg-boss, registered only when `JOBS_ENABLED=true`)
- `identity.sessions.retention` daily `15 3 * * *`: delete sessions past
  `expires_at`.
- `identity.auth_tokens.retention` daily `20 3 * * *`: delete expired/used
  password-reset and email-verification tokens.
- `identity.exports.cleanup` daily `30 3 * * *`: delete expired export objects
  and clear object keys.
- All expose deterministic `purge(now?)` methods used by tests.
- `CHAT_RETENTION_DAYS` (default 30) configures the care-messaging retention job.

### Events and templates
`ClientRegistered`, `ClientEmailVerified`, `EmailVerificationRequested`,
`PasswordResetRequested`, `PasswordChanged`, `DataExportReady`, and
`AccountDeletionRequested` are registered in `INTEGRATION_EVENT_TYPES` and
emitted through the outbox. Templates `email-verification` and
`data-export-ready` are added; existing `account-welcome`, `password-reset`, and
`password-changed` templates are wired to their events. Event payloads contain
ids/timestamps/URLs only where delivery requires them; no passwords, token
hashes, or secrets.
