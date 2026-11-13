# Admin Staff Management Experience

The protected Admin workspace connects to the Branch and Staff administration APIs. It does not include Branch editing, public registration, calendar access for Admin, multi-Branch Staff, or fine-grained permissions.

## Admin journey

An authenticated active Admin can:

1. List the configured active Branches.
2. Select one configured Branch and view only its Staff.
3. Create a pending Staff account using a Branch, display name, and synthetic email.
4. Copy the one-time setup link returned after the account commits.
5. Confirm replacement of a pending Staff setup link, which invalidates its predecessor.
6. Request soft deactivation of active Staff.

The responsive list shows separate display name, canonical email, allow-listed account state, and actions. The selected Branch is not repeated in every row. Deactivated Staff remains visible because history is preserved. Desktop uses an Angular Material table; small screens use equivalent cards without horizontal page scrolling.

## One-time setup boundary

The setup link is held only in the successful response and dialog memory. It is never placed in application storage or logs and cannot be retrieved later. The copy dialog states that the link is shown once and displays its expiry. A replacement requires confirmation because it revokes the previous capability.

Opening `/account-setup#token=...` loads the public setup page. Angular reads the capability from the fragment, immediately removes it from the visible/history URL, keeps it only in memory, and sends it through `X-Setup-Token`. The Staff member chooses and confirms a 12–128 character password. Setup never silently creates a Staff session. If the browser is already signed in, the success state identifies the current account and requires an explicit sign-out before continuing to Staff sign-in.

## Safe failures

Frontend validation mirrors the bounded Branch code, display-name, email, and password constraints, while the backend remains authoritative. API failures use the shared correlated Problem Details presentation. Duplicate email and unavailable setup responses do not expose credentials or hashes.

When deactivation is blocked, the UI presents only the backend's safe blocker categories: an active Invitation and/or a future Appointment. It never displays Guest identity, Appointment content, Invitation content, or internal ownership identifiers.
