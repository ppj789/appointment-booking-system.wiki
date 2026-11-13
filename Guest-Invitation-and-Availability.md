# Guest Invitation and Availability

Ticket 9 adds the read-only public boundary used by a Guest who possesses an active Invitation capability. Possession grants access only to that Invitation's approved context and the fixed Staff calendar's selectable intervals; it does not create an account or authenticate a Staff session. Ticket 10 now uses the same capability to confirm one selected Appointment.

## Guest API

Both endpoints require the raw capability in `X-Invitation-Token` and respond with `Cache-Control: no-store`:

- `GET /api/v1/guest/invitation` returns appointment purpose, host and Guest display names, supported durations, the Staff-selected default, and public Branch context.
- `GET /api/v1/guest/availability` returns selectable UTC start/end pairs for one supported duration and a bounded window.

The Branch response contains its public code, name, display address, and IANA timezone. The Guest response does not include Guest email, internal account/Branch identifiers, token/hash, Invitation lifecycle state, or Staff credentials.

Unknown, malformed, revoked, and consumed capabilities use the same `404 INVITATION_UNAVAILABLE` Problem Detail. The raw value is bounded, hashed with SHA-256, and resolved only against an `ACTIVE` Invitation whose Staff account and Branch remain active. The capability is never logged or persisted in plaintext.

## Availability rules

- Duration must be 15, 30, 45, 60, 120, or 240 minutes.
- Candidate starts use a 15-minute UTC grid and are strictly after authoritative backend time.
- A past `from` value clamps to backend time; the first returned boundary is the next selectable grid point.
- `days` is between 1 and 14, and every result is capped by the rolling `now + 14 days` horizon.
- The complete half-open interval `[start,end)` must be free. A start is removed when any later part of its duration overlaps calendar occupancy.
- Adjacent intervals remain selectable because an interval ending exactly when occupancy begins does not overlap.
- There is no operating-hours policy: the 24-hour calendar is available except for existing Reservations.

The repository query reads only Reservation intervals overlapping the requested window. The response maps them to anonymous occupancy before calculating slots and never exposes whether the missing time is an Appointment or private Availability Block.

Availability is advisory. The Ticket 10 confirmation command revalidates the capability, duration, horizon and complete interval inside the authoritative Appointment transaction before committing occupancy.

## Abuse controls

Guest Invitation and availability reads use separate bounded in-memory fixed-window limits. Invitation-context reads are keyed from the request source; availability combines the capability and request source before hashing so one valid Invitation cannot consume another Invitation's allowance. The supported Nginx edge discards client-supplied forwarding chains and sends its observed source address, while Spring resolves that trusted forwarded address before rate-limit keys are derived. Defaults are 30 Invitation-context reads per five minutes and 120 availability reads per minute. The limiter admits at most 10,000 active windows across its scopes, reclaims expired entries before admitting a new key, and rejects a new key while still full. Keys are not logged or retained as analytics, and limits reset when the single supported application instance restarts.

## Verification evidence

Java 25 Maven verification completed on 2026-11-09 with 63 passing isolated tests, executable JAR packaging, and zero Checkstyle violations. Ticket-focused tests cover horizon/alignment boundaries, supported inputs, complete-duration overlap removal, half-open adjacency, generic unusable-capability failure, safe Branch/Staff projection, source-keyed rate-limit calls, no-store responses, and response-field privacy. PostgreSQL and another application service were not required.

Post-review verification on 13 November 2026 passed 90 isolated backend tests, executable JAR packaging, and Checkstyle. The added limiter test fills the active-window cap, verifies rejection and retry timing, advances the clock to expiry, and verifies that the expired entries are reclaimed.

## Angular Guest experience

The public `/book#token=...` route does not require an Admin or Staff session. Angular reads the fragment capability, immediately replaces the visible/history URL with `/book`, retains the raw value only in page-scoped memory, and sends it only through `X-Invitation-Token`. It displays the allow-listed purpose, names and Branch context, defaults to the Staff-selected duration, and can request any of the six approved durations across the bounded 14-day window.

Only returned slots appear. They are grouped and formatted using the Branch's IANA timezone; missing intervals remain anonymous. Changing duration clears stale selection and refetches availability. An unusable capability removes any previously loaded context and controls instead of leaving a dead form visible.

On 13 November 2026, the isolated Angular suite passed 48 tests across 22 files and the production bundle compiled successfully. Ticket 15 coverage verifies fragment removal, header-only capability transport, bounded availability parameters, Branch-time grouping, duration/default state, separate Idempotency Key transport, and stable-key retry. The developer confirmed the nine-step assembled Guest journey passed manual testing.

## Current boundary

These read endpoints do not change state. The Ticket 10 confirmation command creates the Calendar Reservation and Appointment, consumes the Invitation, and returns simulated confirmation. The Angular Guest journey connects those boundaries and has been developer-validated against the assembled application; clean persistence/restart and contested-conflict evidence remains part of the dedicated Compose walkthrough.
