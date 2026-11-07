# Database Schema

The backend owns one forward-only Flyway migration chain under `backend/src/main/resources/db/migration/`. PostgreSQL is a runtime service; there is no separate database source project or custom database image.

## Applied migration baseline

| Version | Purpose |
|---|---|
| `V1` | Enables the PostgreSQL `btree_gist` extension required by the later calendar-conflict constraint. |
| `V2` | Creates the Branch, account, and one-time credential-setup baseline. |

Applied versioned migrations are immutable. Later changes receive a new migration version.

Java persistence mappings exist for all three tables. Hibernate uses `ddl-auto=validate`, so startup checks that the JPA mappings match Flyway's schema without allowing the ORM to create or alter tables.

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

## Relationship overview

```mermaid
erDiagram
    BRANCH ||--o{ APP_USER : owns
    APP_USER ||--o{ CREDENTIAL_SETUP : receives
```

## Demonstration reference data

Demo rows are deliberately excluded from Flyway. When the Spring `local` profile is active, an idempotent application initializer adds `JHB-DEMO` and `CPT-DEMO`. Their names and addresses are intentionally synthetic and are not presented as real Capitec locations. Both use `Africa/Johannesburg` for physical appointment-time display.

Production must not activate the `local` profile and requires controlled provisioning of real Branch reference data rather than assessment data.

## Verification evidence

After removing the uncommitted demo-data migration, the verified disposable Compose database was reset. PostgreSQL 18.6 then applied only production-safe `V1` and `V2` to an empty database, and Flyway recorded both as successful. The local initializer added the two demo Branches after migration.

The database contained the expected three domain tables, lifecycle constraints, foreign keys, unique constraints, and supporting indexes. Hibernate validated the `BranchEntity`, `UserAccountEntity`, and `CredentialSetupEntity` mappings during real Compose startup. Two focused backend tests passed, including repository-backed local insertion. Restarting preserved exactly two demo rows. No dedicated database or ORM automated test suite is required; assembled persistence continues to be demonstrated through Compose.

## Current boundary

This increment provides persistence structures only. Admin bootstrap, login, Staff setup, authorization, and deactivation behaviour are not yet implemented. Calendar, Invitation, Availability Block, and Appointment structures follow in the next database increment.
