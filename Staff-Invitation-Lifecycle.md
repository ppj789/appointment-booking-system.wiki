# Staff Invitation Lifecycle

An active Staff User can prepare and activate a single-use Invitation for one Guest. Branch and Staff ownership come from the authenticated account and cannot be supplied or changed by the request.

## Lifecycle

```text
DRAFT --activate--> ACTIVE --book--> CONSUMED
                         \
                          --revoke--> REVOKED
```

- Only `DRAFT` Invitations can be edited or activated.
- Only unused `ACTIVE` Invitations can be revoked.
- `CONSUMED` and `REVOKED` are terminal states.
- A lost share link cannot be retrieved; Staff revoke the Invitation and create a replacement.

## Staff API

The authenticated Staff boundary exposes an owner-scoped read plus four commands:

- `GET /api/v1/me/invitations` returns the Staff User's Invitations and lifecycle timestamps without capability values or share links.
- `POST /api/v1/me/invitations` creates a draft.
- `PATCH /api/v1/me/invitations/{invitationId}` edits an owned draft.
- `POST /api/v1/me/invitations/{invitationId}/activate` activates an owned draft and returns its share URL once.
- `POST /api/v1/me/invitations/{invitationId}/revoke` revokes an owned unused active Invitation.

The title, description, Guest display name and Guest email are authored by Staff. Guest email is stored once in trimmed lowercase form. Supported default durations are 15, 30, 45, 60, 120, and 240 minutes.

Missing and cross-owner identifiers produce the same safe not-found response. Invalid lifecycle transitions produce stable RFC 9457 conflict responses. Each command revalidates the current Staff account against persistence so a stale authenticated session cannot continue after deactivation.

## Capability handling

Activation generates 32 cryptographically secure random bytes and encodes them as URL-safe Base64 without padding. The raw capability is placed after `#token=` in the returned relative Guest URL; URL fragments are not sent to the server in an HTTP request.

Only the SHA-256 token hash is persisted. The raw value is not an entity field and secret-bearing internal result objects redact it from their string representation. Invitation responses use `Cache-Control: no-store`. The owner-scoped list can recover lifecycle state after a page refresh, but it never returns the token, hash, or one-time share URL.

The activation and revocation commands lock the owned Invitation row before checking and changing state. This prevents two concurrent commands from both completing from the same lifecycle state. The booking command also locks the capability row, and the schema limits an Invitation to at most one Appointment.

## Angular Staff experience

The protected Staff workspace lists capability-free Invitation summaries as responsive cards grouped into Draft, Active, Booked, and Revoked lifecycle sections. Booked is the user-facing label for the persisted `CONSUMED` state. Staff can create and edit validated drafts, confirm activation, copy the returned fragment link from a one-time in-memory dialog, and confirm revocation of an unused active Invitation. Draft fields include title, description, Guest display name/email, and one of the six supported default durations.

The activation link is not added to the Invitation store, browser storage, logs, or later list responses. Closing the dialog makes it unavailable to the UI; the recovery path is to revoke the active Invitation and create a replacement draft. Status and timestamps remain recoverable through the safe owner-scoped list.

## Verification evidence

The isolated backend verification completed on 2026-11-09 with 54 passing tests, executable JAR packaging, and zero Checkstyle violations. Ticket-focused tests cover input normalization, duration and email rejection, draft editing, revocation, URL-safe capability generation and redaction, persisted hash versus returned raw value, repeated activation, safe ownership failure, stale-session rejection, RFC 9457 request validation, the one-time fragment response shape, and `no-store` caching.

No automated test requires PostgreSQL or another application service. On 13 November 2026, the developer confirmed the rebuilt authenticated Compose experience passed Invitation draft/edit/activation, one-time link presentation, and revocation testing.

The 10 November frontend-handoff verification added owner-scoped list service/controller coverage, including explicit absence of token, hash, and share-link fields, as part of 86 passing isolated backend tests with zero Checkstyle violations. On 13 November, the isolated Angular suite passed 48 tests across 22 files and the production bundle compiled successfully; coverage includes mocked Invitation transport, lifecycle sorting, one-time activation-result handling, and all four user-facing lifecycle groups remaining visible when empty.

## Current boundary

The active capability exposes approved Guest context and privacy-safe availability through the Ticket 9 read boundary, then may create exactly one Appointment through the Ticket 10 confirmation command. The Angular Staff Invitation and public Guest booking experiences are implemented and manually verified, including the responsive Draft, Active, Booked, and Revoked grouping. Email delivery remains future work.
