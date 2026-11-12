# Admin Staff Management Experience

Ticket 13 connects the protected Admin workspace to the implemented Branch and Staff administration APIs. It does not add Branch editing, public registration, calendar access for Admin, multi-Branch Staff, or fine-grained permissions.

## Admin journey

An authenticated active Admin can:

1. List the configured active Branches.
2. View Staff across all Branches or filter by one Branch public code.
3. Create a pending Staff account using a Branch, display name, and synthetic email.
4. Copy the one-time setup link returned after the account commits.
5. Confirm replacement of a pending Staff setup link, which invalidates its predecessor.
6. Request soft deactivation of active Staff.

The responsive list shows display name, canonical email, Branch, timezone, and the allow-listed account state. Deactivated Staff remains visible because history is preserved. Desktop uses an Angular Material table; small screens use equivalent cards without horizontal page scrolling.

## One-time setup boundary

The setup link is held only in the successful response and dialog memory. It is never placed in application storage or logs and cannot be retrieved later. The copy dialog states that the link is shown once and displays its expiry. A replacement requires confirmation because it revokes the previous capability.

Opening `/account-setup#token=...` loads the public setup page. Angular reads the capability from the fragment, immediately removes it from the visible/history URL, keeps it only in memory, and sends it through `X-Setup-Token`. The Staff member chooses and confirms a 12–128 character password. Success returns them to sign-in rather than silently creating a session.

## Safe failures

Frontend validation mirrors the bounded Branch code, display-name, email, and password constraints, while the backend remains authoritative. API failures use the shared correlated Problem Details presentation. Duplicate email and unavailable setup responses do not expose credentials or hashes.

When deactivation is blocked, the UI presents only the backend's safe blocker categories: an active Invitation and/or a future Appointment. It never displays Guest identity, Appointment content, Invitation content, or internal ownership identifiers.

## Verification

On 12 November 2026, the isolated Angular suite passed 23 tests across 10 files. Ticket-focused tests cover Branch-filter transport, authored Staff creation fields, setup replacement and deactivation paths, stable Staff sorting/filtering, safe blocker-category mapping, successful list updates, setup-token header transport, fragment removal, and successful password setup. The production Angular bundle also compiled successfully.

The tests use Angular's mocked HTTP boundary and fake API services. They do not require Spring Boot, PostgreSQL, or another running service. Manual verification through the supported Compose deployment remains the completion check for this ticket.
