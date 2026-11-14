# Local Demonstration Walkthrough

This walkthrough exercises the implemented Admin → Staff → Guest journey after the three services are healthy from `docker compose up --build`.

Open the application at <http://localhost:8080> or use Swagger UI at <http://localhost:8080/swagger-ui.html>.

The `local` profile creates one synthetic Admin for disposable developer testing:

- Email: `admin@example.test`
- Password: `admin`

This known credential exists only in the local demonstration profile. Production startup never creates a default account.

## Exercise Staff account setup locally

The Angular application provides the primary Admin and Staff setup flow:

1. Sign in with the local Admin credentials above.
2. Filter Staff by Branch or select **Add Staff**.
3. Choose a configured Branch, enter a synthetic display name and `.test` email, then create the Staff account.
4. Copy the one-time setup link before closing the result. Open it in a separate private browser session, set a 12–128 character password, then sign in as the new Staff member.
5. Pending Staff can receive a confirmed replacement setup link. Active Staff can be deactivated only when no active Invitation or future Appointment blocks the operation.

Swagger UI exposes the same boundary for direct API inspection:

1. Call `POST /api/v1/sessions` with the local Admin credentials.
2. Call `GET /api/v1/admin/branches` and select a Branch public code.
3. Call `POST /api/v1/admin/staff` with a unique Staff email:

   ```json
   {
     "branchCode": "JHB-DEMO",
     "displayName": "Demo Staff",
     "email": "staff@example.test"
   }
   ```

4. Copy the value after `#token=` from the one-time `setupUrl` response.
5. Call `POST /api/v1/account-setup`, supply that value in `X-Setup-Token`, and choose a password between 12 and 128 characters. A successful `204 No Content` activates the account but does not create a session.
6. Log out the Admin, then sign in with the new Staff email and password.
7. Call `GET /api/v1/sessions/current` to read the safe account, workflow type and Branch context used to bootstrap the frontend session state.

The setup URL is returned once with `Cache-Control: no-store`; only its SHA-256 hash is persisted. Reusing a consumed token returns the same generic unavailable response as an invalid, expired or revoked token.

## Exercise Staff Availability Blocks locally

After signing in as active Staff, the Angular calendar can create and remove Availability Blocks. Swagger UI can exercise the same private calendar boundary:

1. Call `GET /api/v1/me/calendar` with required UTC `from` and `to` instants no more than 31 days apart.
2. Call `POST /api/v1/me/availability-blocks` with future UTC boundaries on the 15-minute grid:

   ```json
   {
     "startAt": "replace-with-a-future-15-minute-boundary",
     "endAt": "replace-with-a-later-15-minute-boundary"
   }
   ```

3. Read the calendar again and confirm the returned block uses the committed UTC interval.
4. Attempt an overlapping block and confirm the safe `409 CALENDAR_CONFLICT` response.
5. Call `DELETE /api/v1/me/availability-blocks/{blockId}` while the block remains in the future.

The account ID and Branch scope come from the authenticated session; they are never accepted from the request. Calendar reads expose only the owning Staff User's Appointment summaries and private block intervals. PostgreSQL's shared reservation exclusion constraint remains authoritative for overlap races.

## Exercise the Staff Invitation lifecycle locally

The Staff workspace provides the primary Invitation lifecycle. Swagger UI can exercise the same operations:

1. Call `GET /api/v1/me/invitations` to read the Staff-owned Invitation lifecycle state. Capability values and previously returned share links are never included.
2. Call `POST /api/v1/me/invitations` to create a draft:

   ```json
   {
     "title": "Account discussion",
     "description": "Review the available account options.",
     "guest": {
       "displayName": "Alex Guest",
       "email": "alex.guest@example.test"
     },
     "defaultDurationMinutes": 60
   }
   ```

3. Optionally call `PATCH /api/v1/me/invitations/{invitationId}` while the Invitation remains a draft.
4. Call `POST /api/v1/me/invitations/{invitationId}/activate` with no body.
5. Copy the returned `shareUrl` immediately. It is returned once and cannot be retrieved later.
6. If the link is lost or should no longer be usable, call `POST /api/v1/me/invitations/{invitationId}/revoke` and create a replacement draft.

The backend derives immutable Staff and Branch ownership from the authenticated session. Activation uses a locked state transition, stores only a SHA-256 token hash, and returns the high-entropy capability in the URL fragment with `Cache-Control: no-store`. Drafts alone are editable, and only unused active Invitations are revocable.

## Exercise Guest Invitation and availability access locally

The Angular Guest journey opens the one-time `shareUrl`, removes the fragment capability from browser history, and retains it only in page memory. For direct API inspection, use the raw value after `#token=` as `X-Invitation-Token`:

1. Call `GET /api/v1/guest/invitation` to read the Guest-safe appointment purpose, fixed Staff host, supported durations and Branch context.
2. Call `GET /api/v1/guest/availability` with a supported `durationMinutes`. Optional `from` values before backend time clamp forward, and `days` defaults to 14 with a maximum of 14.
3. Confirm that returned slots are on the 15-minute UTC grid and omit every interval whose complete duration overlaps an Appointment or Availability Block.
4. Repeat either request with an unknown, revoked or consumed capability and confirm the same `404 INVITATION_UNAVAILABLE` response.

To commit one of the returned slots:

5. Generate a UUID and send it as `Idempotency-Key` with `POST /api/v1/guest/appointments`:

   ```json
   {
     "startAt": "replace-with-a-returned-UTC-slot-start",
     "durationMinutes": 60
   }
   ```

6. Confirm the new request returns `201 Created`, the committed Appointment and Branch details, and the visible simulated confirmation.
7. Repeat the identical request with the same UUID and capability. It returns the original result with `200 OK` and `Idempotency-Replayed: true` without creating another Appointment.
8. Reuse that UUID with different input and confirm the safe `409 IDEMPOTENCY_KEY_REUSED` response.

Both responses use `Cache-Control: no-store`. Availability contains selectable UTC start/end pairs only: it does not reveal reservation types, block reasons, Appointment details, Guest email, references or lifecycle state. The Angular Guest screen presents only returned slots in the Branch timezone; missing intervals remain anonymous.

Confirmation revalidates the capability, complete duration, 15-minute grid and rolling horizon. PostgreSQL's shared exclusion constraint remains authoritative if another request occupies the slot concurrently. A successful transaction inserts the Reservation and immutable Appointment, consumes the Invitation, and only then returns the simulated confirmation. Conflicts create no partial booking and leave the Invitation usable.

Confirmation attempts are limited to 10 per Invitation capability per minute by default. Exceeding the limit returns `429 Too Many Requests` with a stable Problem Details code without storing or logging the raw capability.

## Stop or reset the demonstration

Stop the stack while preserving the database volume:

```bash
docker compose down
```

Delete the disposable local database explicitly:

```bash
docker compose down --volumes
```

The second command permanently removes local assessment data. It is not a backup or production recovery procedure.
