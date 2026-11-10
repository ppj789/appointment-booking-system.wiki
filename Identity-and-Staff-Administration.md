# Identity and Staff Administration

The implemented identity boundary supports one local demonstration Admin, Branch-bound Staff accounts, one-time initial credential setup, and server-managed login/logout sessions. Public account registration is intentionally unavailable.

## Local demonstration identity

The `local` Spring profile idempotently creates a clearly synthetic active Admin and two synthetic Branch choices. No Admin is created outside that profile; production identity provisioning remains an explicit operational responsibility.

The Admin has no Branch assignment. Staff always belong to exactly one active, preconfigured Branch.

## Staff provisioning

An authenticated active Admin can:

- list active Branch reference data;
- list all Staff or filter Staff by Branch public code;
- create pending Staff for a selected active Branch;
- replace an unused initial-setup capability; and
- soft-deactivate eligible Staff.

Creating Staff canonicalises the email to trimmed lowercase form, rejects a duplicate global login identity, and returns a same-origin setup URL once. The URL carries a 256-bit random token in its fragment. The backend stores only the token's SHA-256 hash and marks the response `Cache-Control: no-store`.

Replacing setup revokes the previous active capability before issuing another. A consumed, expired, revoked, malformed, or unknown capability produces the same safe unavailable response.

## Account lifecycle

```text
PENDING_SETUP -> ACTIVE -> DEACTIVATED
      |                         ^
      +-------------------------+
```

Initial setup accepts a 12–128 character password, stores only an adaptive password hash, consumes the one-time capability, and activates the Staff account atomically. Success returns `204 No Content` and does not create an authenticated session; the new Staff User must sign in. Deactivation is permanent in the MVP; records and historical booking facts are never deleted.

Deactivation is rejected when either of these safe blocker categories exists:

- an active Invitation; or
- a future confirmed Appointment.

The response exposes only the blocker categories and never Guest, Invitation, or Appointment content. Deactivating pending Staff also revokes any unused setup capability.

## Security boundary

Spring Security distinguishes authenticated application users from public Guests without encoding fixed Admin/Staff roles into URL matcher rules. The Staff-management application service checks that the authenticated principal is an active Admin. This keeps the MVP workflow rule replaceable by a future scoped permission model.

Sessions use HttpOnly, SameSite Lax cookies with ID rotation at login. Authenticated mutations retain SPA CSRF protection. Login, account setup, and Staff provisioning use bounded in-memory rate limits; a distributed limiter remains future deployment work.

## Implemented API surface

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v1/sessions` | Create an authenticated session. |
| `GET` | `/api/v1/sessions/current` | Bootstrap the safe current account and Branch context. |
| `DELETE` | `/api/v1/sessions/current` | Idempotently end the current session. |
| `GET` | `/api/v1/admin/branches` | List active Branch choices. |
| `GET` | `/api/v1/admin/staff` | List or Branch-filter Staff. |
| `POST` | `/api/v1/admin/staff` | Provision pending Staff and return setup once. |
| `POST` | `/api/v1/admin/staff/{staffId}/setup-replacement` | Replace pending Staff setup. |
| `POST` | `/api/v1/admin/staff/{staffId}/deactivate` | Soft-deactivate eligible Staff. |
| `POST` | `/api/v1/account-setup` | Set the initial Staff password without signing in. |

Springdoc generates the detailed OpenAPI contract from the implemented controllers, validation constraints, response types, and focused annotations.

## Verification boundary

The backend's independent Maven verification compiles the application, runs focused service/controller tests, packages the executable JAR, and applies Checkstyle. The automated suite mocks persistence and does not require PostgreSQL, Angular, or another service. The developer manually confirmed the assembled local Compose/Swagger identity, account-setup, and Admin Staff-management behaviour on 9 November 2026.

The 10 November frontend-handoff verification covered safe current-session context, unauthenticated logout handling, and the non-authenticating account-setup response as part of 86 passing isolated backend tests with zero Checkstyle violations.
