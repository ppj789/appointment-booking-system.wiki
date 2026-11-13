# Code Structure

The repository uses feature ownership rather than global folders containing every controller, service, or component.

## Angular

Angular uses standalone components and lazy-loaded feature routes:

```text
frontend/src/app/
├── core/
│   ├── auth/      typed session API, state, models and route guards
│   ├── http/      correlation and safe API-error handling
│   └── time/      Branch-timezone presentation
├── layout/        application shell and page frame
├── features/
│   ├── admin/     Staff-management page, dialogs, API models and state
│   ├── auth/      public login/account-setup pages and API access
│   ├── guest/     public Invitation booking page, API models and page-scoped state
│   └── staff/     protected Staff route shell
├── shared/ui/     shared loading, error and empty states
├── app.config.ts
└── app.routes.ts
```

- `core/` owns application-wide concerns that should have one instance.
- `layout/` owns the frame around routed pages.
- `features/` owns feature-specific pages, components, models, routes, and API access.
- Reusable code moves to `shared/` when multiple routes need one consistent presentation or behaviour; empty placeholder folders are not retained.

The login, account-setup, public Guest booking, Admin Staff-management, and Staff shell pages are lazy-loaded. Guards restore the server-managed session before private navigation and redirect an authenticated account to its matching workflow without treating frontend routing as the authorization boundary. The public `/book` route remains outside that shell because an Invitation capability—not an Admin/Staff session—authorises its narrow API journey. Feature-owned data-access services keep transport models and HTTP paths beside their consuming journey; page-scoped state coordinates loading, filtering, and mutations without becoming a second authorization source.

Frontend styling follows the same ownership rule. Platform tokens and responsive boundaries are centralized, component files own their unique layouts, and repeated presentation moves into `shared/ui/` only when real features need it. See [Frontend Styling](Frontend-Styling).

## Spring Boot

The backend is organized by business feature. When a feature is implemented, it owns its full vertical package:

```text
com.github.ppj789.booking/
├── appointment/
│   ├── controller/      public confirmation command and allow-listed response
│   ├── exception/       safe slot, horizon, duration, and idempotency failures
│   ├── persistence/     immutable Appointment mapping and repository
│   └── service/         booking policy, reference generation, and atomic orchestration
├── branch/
│   ├── controller/      Admin Branch-list endpoint and response
│   ├── persistence/     Branch JPA entity and Spring Data repository
│   └── service/         authorised read-only Branch query
├── calendar/
│   ├── controller/      private Staff calendar and Availability Block HTTP boundary
│   ├── exception/       safe interval, conflict, and block-lifecycle failures
│   ├── persistence/     shared Reservation and Availability Block mappings/repositories
│   └── service/         Staff ownership, interval policy, and calendar orchestration
├── identity/
│   ├── config/          identity and security policy configuration
│   ├── controller/      session, setup, and Admin Staff HTTP boundaries
│   ├── exception/       identity application failures
│   ├── persistence/     account/setup JPA entities and repositories
│   ├── security/        authenticated principal, rate limiting, and session support
│   └── service/         login, credential setup, and Staff-management use cases
├── invitation/
│   ├── controller/      private Staff commands plus public allow-listed Guest reads
│   ├── exception/       safe validation, ownership, capability, and lifecycle failures
│   ├── persistence/     Invitation mapping plus owner-lock and token-hash queries
│   └── service/         lifecycle orchestration and privacy-safe availability policy
├── <future-feature>/
│   ├── api/             HTTP controllers and transport models
│   ├── application/     use cases, orchestration, and ports
│   ├── domain/          business rules and domain types
│   └── infrastructure/  persistence and external adapters
├── platform/
│   ├── bootstrap/       single local-profile demo-data initializer
│   ├── openapi/         generated API metadata and security-scheme descriptions
│   ├── security/        application-wide policy and safe security error responses
│   └── web/             correlation, request observability and RFC 9457 mapping
└── AppointmentBookingApiApplication.java
```

This avoids a global `controllers/`, `services/`, and `repositories/` structure where one feature is spread across unrelated top-level folders.

`platform/` contains cross-cutting runtime support and must not own product behaviour. Feature packages are created only when their delivery ticket introduces real code. Feature exceptions remain with their owning feature; the platform-level advice maps known failures to one safe RFC 9457 response contract.

The global advice is the logging boundary for known business failures. It produces one structured record containing correlation ID, status, stable problem code, HTTP method, and safe request path; authentication, authorization, and rate-limit rejections use `WARN`, while ordinary validation, not-found, and conflict outcomes use `INFO`. An outer request filter records every completion and logs exceptions that escape the request chain at `ERROR` with a server-side stack trace, then rethrows them so Spring retains its correct framework error handling. Request and response bodies, query strings, credentials, cookies, session identifiers, personal content, and raw capabilities are excluded from these application logs.

Flyway owns schema changes. JPA entities map all implemented tables and Hibernate runs with `ddl-auto=validate`; Hibernate does not create or mutate the schema. Repositories appear only when an implemented use case needs them. The single local demo initializer creates synthetic Branch and Admin data only under the `local` profile; its isolated test mocks collaborators and requires no database.

Lombok handles mechanical constructors and accessors. Spring collaborators use generated required-argument constructors, and JPA entities use protected generated no-argument constructors plus getters. Builders, factories, setters, and logging annotations may be used where the model calls for them; `@Data` is not used on domain or persistence types.
