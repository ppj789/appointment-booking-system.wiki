# Code Structure

The repository uses feature ownership rather than global folders containing every controller, service, or component.

## Angular

Angular uses standalone components and lazy-loaded feature routes:

```text
frontend/src/app/
├── core/          application-wide configuration
├── layout/        application shell and page frame
├── features/
│   └── foundation/
│       ├── components/
│       ├── models/
│       └── pages/
├── app.config.ts
└── app.routes.ts
```

- `core/` owns application-wide concerns that should have one instance.
- `layout/` owns the frame around routed pages.
- `features/` owns feature-specific pages, components, models, routes, and API access.
- Reusable code moves to `shared/` only after more than one feature needs it; empty placeholder folders are not retained.

The current foundation page is lazy-loaded through the application shell and uses a feature-owned layer-card component.

Frontend styling follows the same ownership rule. Platform tokens and responsive boundaries are centralized, component files own their unique layouts, and repeated presentation moves into `shared/ui/` only when real features need it. See [Frontend Styling](Frontend-Styling).

## Spring Boot

The backend is organized by business feature. When a feature is implemented, it owns its full vertical package:

```text
com.github.ppj789.booking/
├── appointment/
│   └── persistence/     immutable Appointment JPA entity
├── branch/
│   └── persistence/     Branch JPA entity and Spring Data repository
├── calendar/
│   └── persistence/     shared Reservation and Availability Block mappings
├── identity/
│   └── persistence/     account/setup JPA entities and lifecycle enums
├── invitation/
│   └── persistence/     Invitation JPA entity and lifecycle enum
├── <future-feature>/
│   ├── api/             HTTP controllers and transport models
│   ├── application/     use cases, orchestration, and ports
│   ├── domain/          business rules and domain types
│   └── infrastructure/  persistence and external adapters
├── platform/
│   ├── bootstrap/       single local-profile demo-data initializer
│   └── security/        current application-wide security configuration
└── AppointmentBookingApiApplication.java
```

This avoids a global `controllers/`, `services/`, and `repositories/` structure where one feature is spread across unrelated top-level folders.

`platform/` contains cross-cutting runtime support and must not own product behaviour. Feature packages are created only when their delivery ticket introduces real code.

Flyway owns schema changes. JPA entities map all implemented tables and Hibernate runs with `ddl-auto=validate`; Hibernate does not create or mutate the schema. Repositories appear only when an implemented use case needs them. The single local demo initializer currently uses `BranchRepository` for synthetic reference data, while its isolated test mocks that repository and requires no database.

Lombok handles mechanical constructors and accessors. Spring collaborators use generated required-argument constructors, and JPA entities use protected generated no-argument constructors plus getters. Builders, factories, setters, and logging annotations may be used where the model calls for them; `@Data` is not used on domain or persistence types.
