# Authenticated Angular Shell

Ticket 12 replaces the foundation-only screen with the browser session boundary used by the later Admin and Staff experiences. It deliberately provides the application frame and shared behaviour without pre-building Staff management, calendar, Invitation, or Guest booking screens.

## Session flow

The login page sends credentials to the same-origin session endpoint. The browser receives the server-managed HttpOnly session cookie; Angular does not store a bearer token, password, account identifier, or email in local or session storage.

Before private navigation, the session store calls `GET /api/v1/sessions/current` once to restore the allow-listed display name, account workflow type, and public Branch context. Anonymous requests are redirected to sign in. An Admin is routed to the Admin workspace and Staff to the Staff workspace; attempting the other workflow redirects back to the account's own route. Spring Security remains the authoritative authorization boundary.

Logout uses the same-origin `DELETE /api/v1/sessions/current` command. Angular's standard XSRF support reads the backend-issued `XSRF-TOKEN` cookie and supplies `X-XSRF-TOKEN` for the state-changing request. A failed logout keeps the current frontend context and presents a retry-safe correlated error instead of falsely claiming that the server session ended.

## Safe API boundary

Typed session models contain only the fields returned by the backend allow-list. Every Angular HTTP request receives a client-generated canonical UUID in `X-Correlation-ID` unless one is already present. RFC 9457 errors are mapped to a bounded user message, stable code, and optional correlation reference; raw credentials, cookies, response bodies, and internal identifiers are not logged or persisted by the frontend.

## Layout and accessibility

The responsive shell uses Angular Material controls, lazy-loaded feature routes, semantic navigation, a skip link, visible focus, labelled form fields, autocomplete hints, live error/status regions, and mobile-first layout. Shared loading, error, and empty states prevent each feature from inventing a competing presentation. The login experience uses the platform's centralized white-and-blue palette and softer system typography in one focused, responsive sign-in card.

Appointment instants remain UTC at the API boundary. The shared date-time utility formats them using the Appointment Branch's controlled IANA timezone and rejects invalid instants; the implemented calendar and confirmation screens use this utility.

The previous external Google Font and Material Symbol links were removed. The frontend no longer depends on third-party font requests that the self-only content-security policy would reject.

## Verification

On 11 November 2026, the isolated Angular suite passed 13 tests across six files. The tests cover typed session requests with a mocked HTTP backend, session restoration and anonymous handling, generic failed login behaviour, logout state, correlation-header creation and preservation, role-route redirects, and Branch-timezone formatting. No backend, PostgreSQL, or other service was required.

The Angular production build also completed successfully. Later increments completed the Admin, Staff, and Guest product journeys; the dedicated final walkthrough still owns clean-checkout and recovery evidence.

On 12 November 2026, the developer confirmed that the Ticket 12 local manual testing passed. The separately delivered Staff-management, calendar, Invitation, and Guest-booking increments were subsequently completed and developer-validated.
