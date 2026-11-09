# Staff Calendar and Availability

The implemented calendar boundary lets an active authenticated Staff User read only their own calendar and manage private future Availability Blocks. The client never supplies an account or Branch identifier; both scopes come from the server-managed authenticated session.

## Calendar projection

`GET /api/v1/me/calendar` requires inclusive `from` and exclusive `to` UTC instants. The query window must be ordered and no longer than 31 days.

The response separates:

- Appointment summaries containing the public reference, title, Guest display name, and UTC interval; and
- private Availability Blocks containing only their identifier and UTC interval.

The Staff projection intentionally excludes credential data, setup capabilities, Guest email addresses, Invitation tokens, request fingerprints, idempotency keys, and internal Branch/account identifiers.

Each calendar operation revalidates the current account state from persistence. A Staff deactivation therefore blocks calendar reads and mutations even when an older authenticated session still exists.

## Availability Block lifecycle

An active Staff User can create a block with `POST /api/v1/me/availability-blocks`. Both boundaries must be future UTC instants, ordered, and aligned to the 15-minute grid. No label or reason is stored in the MVP.

Creation inserts the existing shared `calendar_reservation` occupancy followed by its `availability_block` subtype in one transaction. Appointments and blocks therefore use the same PostgreSQL exclusion constraint. Adjacent half-open intervals are valid; an overlap race from that named constraint returns the stable RFC 9457 problem code `CALENDAR_CONFLICT`. Other integrity failures are not reclassified as calendar conflicts.

`DELETE /api/v1/me/availability-blocks/{blockId}` removes only an owned block that has not started. Missing and cross-owner identifiers share the same `BLOCK_NOT_FOUND` response. A block that has started is retained and returns `BLOCK_NOT_REMOVABLE`.

## Implemented API surface

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/me/calendar` | Read owned Appointment summaries and Availability Blocks. |
| `POST` | `/api/v1/me/availability-blocks` | Create future private calendar occupancy. |
| `DELETE` | `/api/v1/me/availability-blocks/{blockId}` | Remove an owned future block. |

Springdoc generates the detailed request, response, validation, and security contract from these implemented controllers and transport models.

## Verification boundary

Independent Java 25 Maven verification passed 41 focused tests, packaged the executable JAR, and reported zero Checkstyle violations on 9 November 2026. These tests isolate controller, policy, service, ownership, projection, constraint-specific conflict translation, and Problem Details behaviour with mocked persistence. A mocked MVC test exercises real JSON validation and exception advice without PostgreSQL or another service. The developer subsequently confirmed the Ticket 7 manual verification was completed on 9 November 2026.
