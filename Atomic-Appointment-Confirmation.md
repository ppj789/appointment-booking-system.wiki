# Atomic Appointment Confirmation

Ticket 10 completes the backend's required booking outcome. A Guest with an active Invitation capability can commit one currently available slot and receive the committed Appointment plus an in-app simulated confirmation.

## Guest command

`POST /api/v1/guest/appointments` requires:

- the raw capability in `X-Invitation-Token`;
- a client-generated UUID in `Idempotency-Key`;
- a UTC `startAt` and one supported `durationMinutes` in the JSON body.

A new commit returns `201 Created` with `Cache-Control: no-store`. The allow-listed response contains the non-secret Appointment reference, immutable purpose and Guest snapshot, host display name, UTC interval, creation time, public Branch details, and a `CONFIRMED` simulation message. It does not return the Invitation token/hash, Idempotency Key, internal Staff identifier, credentials, or another calendar occupant's details.

## Transaction boundary

One Spring transaction:

1. Hashes and locks the matching Invitation capability.
2. Rechecks whether the Idempotency Key completed while the request waited for that lock.
3. Revalidates active Invitation, Staff, Branch, supported duration, 15-minute grid, future start, and complete 14-day horizon fit.
4. Inserts an `APPOINTMENT` Calendar Reservation and flushes it through PostgreSQL's authoritative overlap constraint.
5. Inserts the immutable Appointment with its public reference, Idempotency Key, and normalized request fingerprint.
6. Transitions the Invitation from `ACTIVE` to `CONSUMED`.
7. Commits before the controller returns confirmation.

Any validation, persistence, or conflict failure rolls back the transaction. An overlap becomes the privacy-safe `409 SLOT_UNAVAILABLE`; no Appointment or simulated confirmation is returned, and the Invitation remains active. Database availability or commit-time failures return safe `503 SERVICE_UNAVAILABLE` Problem Details and retain the full exception stack only in server logs.

## Idempotency

The request fingerprint covers the fixed Invitation identifier, UTC start, and duration. Repeating the same capability, key, and normalized command returns the original result with `200 OK` and `Idempotency-Replayed: true`. Reusing the key for changed input returns `409 IDEMPOTENCY_KEY_REUSED`.

The service checks for an earlier result both before and after taking the Invitation lock. This allows a concurrent identical retry that waited for the first transaction to replay the committed Appointment instead of failing because the Invitation has become consumed. Database uniqueness remains the final protection for Idempotency Key and one-Appointment-per-Invitation races.

Confirmation attempts are limited to 10 per capability per minute by default. The in-memory limiter derives its key from the capability without retaining or logging the raw value. Exceeding the limit returns safe `429 RATE_LIMITED` Problem Details; distributed limiting remains a scaling concern rather than MVP infrastructure.

## Verification evidence

Java 25 Maven verification completed on 2026-11-10 with 81 passing isolated tests, executable JAR packaging, and zero Checkstyle violations. Ticket-focused tests cover supported interval calculation, horizon and grid rejection, ordered persistence and Invitation consumption, generic unavailable capability handling, authoritative conflict translation, same-command replay, changed-command key rejection, the after-lock concurrent-retry path, no-store responses, rate-limit delegation, and new-versus-replayed HTTP status semantics.

The tests use mocked repositories and MockMvc; they do not require PostgreSQL, the frontend, or another service. Real exclusion-constraint, rollback, Flyway, and assembled booking behaviour is covered separately by the manual Compose walkthrough.

## Angular confirmation experience

The public Guest page sends the selected UTC start and supported duration with separate Invitation and Idempotency headers. One UUID remains bound to the same command across a service retry, while changing the slot creates a new command identity. A slot conflict removes the stale selection, refreshes anonymous availability, and asks the Guest to choose again.

Only a successful committed response replaces the booking UI with the simulated confirmation. The page shows the non-secret reference, purpose, Staff member, Branch-local interval and public Branch details, and states explicitly that the assessment does not send email or SMS. The consumed raw capability is then discarded from memory.

## Current boundary

The backend and Angular page support the required Appointment commit and simulated-confirmation journey. On 13 November 2026, the developer confirmed the clean assembled Guest journey and backend-restart persistence passed. For the focused rollback check, the Guest loaded a slot before Staff blocked it; confirmation then failed safely as no longer available, while the Invitation remained usable and successfully booked another slot. Email/SMS delivery, cancellation, rescheduling, and Staff switching remain outside the MVP.
