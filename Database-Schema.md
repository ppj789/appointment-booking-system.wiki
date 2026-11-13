# Database Schema

The backend owns one forward-only Flyway migration chain under `backend/src/main/resources/db/migration/`. PostgreSQL is a runtime service; there is no separate database source project or custom database image.

## Applied migration baseline

| Version | Purpose                                                                                                                                                                |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `V1`    | Enables the PostgreSQL `btree_gist` extension required by the later calendar-conflict constraint.                                                                      |
| `V2`    | Creates the Branch, account, and one-time credential-setup baseline.                                                                                                   |
| `V3`    | Creates Invitations, shared Staff-calendar reservations, Availability Blocks, immutable Appointment records, idempotency fields, and authoritative overlap protection. |

Applied versioned migrations are immutable. Later changes receive a new migration version.

Java persistence mappings and repositories exist for all seven domain tables. Hibernate uses `ddl-auto=validate`, so startup checks those mappings without allowing the ORM to create or alter Flyway-owned tables. Application services use this model for the implemented identity, calendar, Invitation, availability, and booking flows.

## Current tables

### `branch`

Stores preconfigured physical appointment locations. Each Branch has a stable public code, display name, address, IANA timezone, active state, and UTC creation timestamp. Branch administration is not implemented in the MVP.

### `app_user`

Stores Branch-scoped accounts:

- role: `BRANCH_ADMIN` or `STAFF`;
- state: `PENDING_SETUP`, `ACTIVE`, or `DEACTIVATED`;
- one globally unique canonical lowercase email value;
- optional adaptive password hash according to lifecycle state;
- UTC lifecycle timestamps.

Foreign keys prevent deleting a Branch that owns accounts. Database checks enforce allowed roles/states, canonical lowercase email, bounded non-blank values, and password/timestamp lifecycle coherence. The original mixed-case input is not stored separately.

### `credential_setup`

Stores only the SHA-256 hash of a one-time Staff setup capability. It records `ACTIVE`, `CONSUMED`, or `REVOKED` state plus creation, expiry, consumption, and revocation instants.

A partial unique index permits at most one active setup capability per account. Raw setup tokens and passwords are never stored by this schema.

### `invitation`

Stores Staff-authored, single-use Guest booking capabilities. Each Invitation is bound to one Staff User and the same Branch as that Staff User. It contains the title, description, canonical Guest email, Guest display name, default supported duration, lifecycle state, and UTC lifecycle timestamps.

The backend persists only a lowercase SHA-256 token hash; the usable raw token is never stored. Java owns lifecycle transitions, token shape, duration, normalization, and timestamp coherence. A partial index supports the Staff-deactivation check for active Invitations.

### `calendar_reservation`

Stores authoritative Staff-calendar occupancy as half-open UTC intervals. The database requires the end to be after the start. Java validates reservation kind, precision, and the 15-minute start boundary.

A PostgreSQL GiST exclusion constraint rejects overlapping intervals for the same Staff User under concurrency while allowing adjacent intervals such as `08:00–09:00` and `09:00–10:00`.

### `availability_block`

Specializes a shared Calendar Reservation as private unavailable time. The table intentionally stores no label or reason that could leak through Guest availability. The application ensures the referenced Reservation has kind `BLOCK`.

### `appointment`

Stores immutable committed-booking identity: one shared Calendar Reservation, one Invitation, the copied Branch/Staff assignment, a unique public reference, a unique idempotency key, a normalized-command fingerprint, and a UTC creation instant.

Composite foreign keys prevent an Appointment from combining an Invitation and Reservation from different Branch/Staff scopes. A unique Invitation relationship permits at most one Appointment per Invitation. Java validates public-reference and fingerprint shapes. Successful idempotency is recorded directly on the Appointment rather than in a separate table.

## Database responsibility boundary

PostgreSQL protects relational integrity and invariants that cannot be enforced safely by application pre-checks alone: keys, required relationships, uniqueness, same-Branch/Staff scope, meaningful intervals, and concurrent calendar conflicts. Product policy remains in Java so it has one implementation and one focused test boundary rather than duplicated Java and SQL rules.

## Relationship overview

```mermaid
erDiagram
    BRANCH ||--o{ APP_USER : owns
    APP_USER ||--o{ CREDENTIAL_SETUP : receives
    APP_USER ||--o{ INVITATION : authors
    APP_USER ||--o{ CALENDAR_RESERVATION : owns
    CALENDAR_RESERVATION ||--o| AVAILABILITY_BLOCK : specializes
    CALENDAR_RESERVATION ||--o| APPOINTMENT : specializes
    INVITATION ||--o| APPOINTMENT : creates
```

## Demonstration reference data

Demo rows are deliberately excluded from Flyway. When the Spring `local` profile is active, an idempotent application initializer adds `JHB-DEMO` and `CPT-DEMO`. Their names and addresses are intentionally synthetic and are not presented as real Capitec locations. Both use `Africa/Johannesburg` for physical appointment-time display.

The `V3` tables are intentionally not pre-populated. Staff create Invitations and Availability Blocks through authenticated use cases, and Appointments appear only after a Guest confirms a valid Invitation. The application does not bypass those ownership and validation boundaries by inserting demonstration transactions at startup.

Production must not activate the `local` profile and requires controlled provisioning of real Branch reference data rather than assessment data.

## Verification evidence

PostgreSQL 18.6 successfully upgraded the existing local schema from `V2` to `V3`; Flyway validated all three migrations and the backend returned healthy. A separately named disposable Compose project then applied the complete `V1` through `V3` chain to an empty database, created all seven domain tables, and reached healthy status. That disposable project and its volume were removed after verification.

The implemented `V3` migration intentionally contains only one product-independent check: an interval must end after it starts. Keys, foreign keys, uniqueness, Branch/Staff scope, and the GiST overlap constraint remain database-owned. Lifecycle, formatting, normalization, duration, and alignment policy are backend responsibilities. No dedicated database or ORM automated suite is included; the developer performs final Compose verification manually.

## Current boundary

The schema supports the implemented authentication/authorization, Staff calendar, Availability Block, Invitation, Guest-safe availability, atomic booking, Invitation-consumption, and idempotent-replay flows. On 13 November 2026, the clean Compose walkthrough applied the migration chain to an empty database, completed the Admin-to-Guest journey, preserved state across a backend restart, and observed a real stale-slot conflict that left the Invitation usable for another slot.
