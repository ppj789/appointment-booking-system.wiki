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

Creation inserts the existing shared `calendar_reservation` occupancy followed by its `availability_block` subtype in one transaction. Appointments and blocks therefore use the same PostgreSQL exclusion constraint. Adjacent half-open intervals are valid; an overlap race from that named constraint returns the stable RFC 9457 problem code `CALENDAR_CONFLICT`. Hibernate may omit its parsed constraint-name property, so the shared matcher also recognises the exact known name in the nested SQL exception. Other names and integrity failures are not reclassified as calendar conflicts.

`DELETE /api/v1/me/availability-blocks/{blockId}` removes only an owned block that has not started. Missing and cross-owner identifiers share the same `BLOCK_NOT_FOUND` response. A block that has started is retained and returns `BLOCK_NOT_REMOVABLE`.

## Implemented API surface

| Method   | Path                                       | Purpose                                                   |
| -------- | ------------------------------------------ | --------------------------------------------------------- |
| `GET`    | `/api/v1/me/calendar`                      | Read owned Appointment summaries and Availability Blocks. |
| `POST`   | `/api/v1/me/availability-blocks`           | Create future private calendar occupancy.                 |
| `DELETE` | `/api/v1/me/availability-blocks/{blockId}` | Remove an owned future block.                             |

Springdoc generates the detailed request, response, validation, and security contract from these implemented controllers and transport models.

## Angular Staff experience

The protected Staff workspace now renders a seven-day, 24-hour calendar in the Branch's IANA timezone and initially scrolls to 08:00. Previous, current, and next-week controls generate explicit Monday-to-Monday UTC query boundaries without treating the browser timezone as authoritative. Appointment cards show the Staff-private title, Guest display name, reference, and time; Availability Blocks remain neutral unavailable entries with no invented label.

Staff draw an interval directly on a calendar day and the client snaps its boundaries to the 15-minute grid before showing a confirmation dialog. Elapsed time is shaded and a past selection receives a specific local instruction without an unnecessary API request; the backend remains independently authoritative. An overlap is explained as an existing Appointment or unavailable block rather than misreported as a service outage. The MVP purpose is fixed to `Unavailable`; private labels and custom purposes remain deferred. A keyboard path uses Up/Down to move the draft interval, Shift + Up/Down to extend it, and Enter to confirm. Every pointer or keyboard change also updates a polite assistive-technology announcement with the selected day and Branch-local start/end time. Angular converts the Branch-local selection to UTC for transport, while the backend remains authoritative for future-time, interval, alignment, ownership, and overlap policy. Future blocks in the visible week can be removed after confirmation. On narrow screens, the calendar supports horizontal touch panning inside its labelled viewport rather than widening the page; desktop browsers receive styled scrollbar treatment, while mobile browsers may use their native transient indicator. Block management remains available as responsive cards below it.

## Verification boundary

Independent Java 25 Maven verification passed 41 focused tests, packaged the executable JAR, and reported zero Checkstyle violations on 9 November 2026. These tests isolate controller, policy, service, ownership, projection, constraint-specific conflict translation, and Problem Details behaviour with mocked persistence. A mocked MVC test exercises real JSON validation and exception advice without PostgreSQL or another service. The developer subsequently confirmed the Ticket 7 manual verification was completed on 9 November 2026.

On 13 November 2026, the isolated Angular suite passed 38 tests across 17 files and the production bundle compiled successfully. Ticket 14 adds focused Branch-week/UTC conversion, calendar-selection normalization, UTC command conversion, future-start validation, safe conflict presentation, mocked API transport, and block-refresh tests without requiring Spring Boot or PostgreSQL. The Java 25 backend image build passed 89 tests, JAR packaging, and Checkstyle, including focused matching of the observed PostgreSQL exclusion failure. The developer then confirmed the rebuilt Compose calendar passed week navigation, mobile horizontal navigation, future block creation/removal, elapsed-time rejection, and overlap-conflict testing.

Post-review verification on the same date passed 49 isolated Angular tests across 22 files and a production build. The added test covers the Branch-local selection announcement; the formal automated/manual accessibility audit remains release-hardening work.
