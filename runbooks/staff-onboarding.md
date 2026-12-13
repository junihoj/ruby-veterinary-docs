# Runbook — Staff onboarding

## First practice manager (bootstrap)

Run once against a database with no active `practice_manager`:

```bash
pnpm staff:bootstrap --email manager@example.com --password '<long-password>' --name 'Practice Manager'
```

- The command is idempotent: if an active practice manager already exists it
  exits successfully with a skip message.
- It never prints or emails the password. It writes an
  `identity.staff.bootstrap` audit row.
- The password must be at least 10 characters.

## Inviting staff

1. Sign in as a `practice_manager` and call `POST /api/v1/admin/staff-accounts`
   with the email and one or more of `receptionist`, `veterinarian`,
   `vet_technician`, `practice_manager`.
2. The account is created in `status=invited` with no password. The signed,
   expiring invitation email is sent by Notifications and is also returned to the
   creating manager as `invitationUrl`.
3. The invitee opens `/accept-invitation?token=…` and posts the token plus a
   password to `POST /api/v1/auth/staff/accept-invitation`. The invitation is
   consumed once; reuse, expiry, or revocation returns `401 INVALID_INVITATION`.
4. `POST /admin/staff-accounts/{id}/resend-invitation` revokes the old row and
   issues a new link.

## Roles and access

- `PATCH /admin/staff-accounts/{id}/roles` with `grant`/`revoke` arrays.
- A manager cannot change their own roles (`SELF_ROLE_CHANGE_FORBIDDEN`).
- The last active manager cannot be removed or deactivated
  (`LAST_PRACTICE_MANAGER`).
- Role changes bump the access-token version, so the user signs in again to pick
  up the new permissions.

## Deactivation and reactivation

- `POST /admin/staff-accounts/{id}/deactivate` suspends the account, revokes all
  refresh sessions, and bumps the token version. The old access token fails on
  the next request; refresh and login are blocked.
- `POST /admin/staff-accounts/{id}/reactivate` restores login and bumps the
  token version again.
