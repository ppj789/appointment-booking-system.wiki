# Backend Operability and API Hardening

Ticket 11 establishes one safe, diagnosable HTTP boundary for the implemented MVP backend surfaces. It focuses on useful operational evidence without exposing booking, identity, session, or capability data.

## Correlation and request logs

Every backend request receives an `X-Correlation-ID` response header. A client may supply a canonical UUID so a future Angular interaction can retain the same identifier across its API journey; malformed or unsafe input is replaced by a server-generated UUID. The value is available through MDC during request processing and removed when the request finishes.

Backend stdout uses Spring Boot's structured JSON console format. The outer request filter records a completion event with correlation ID, method, safe path, status, outcome, and duration. Known application failures produce a separate rejection event with their stable error code, while unexpected failures include the full server-side stack trace once for diagnosis.

Logs deliberately exclude request and response bodies, query strings, headers other than the validated correlation identifier, cookies, passwords, names, emails, appointment content, session identifiers, hashes, and raw setup or Invitation capabilities.

## Consistent failure responses

Application, validation, framework, authentication, and authorization failures use RFC 9457 `application/problem+json`. Each response contains a safe title and detail, HTTP status, request instance, stable machine-readable `code`, and the same `correlationId` returned in the header.

Malformed JSON, missing or invalid inputs, unknown resources, unsupported methods and media types, business conflicts, persistence outages, and unexpected server failures therefore share one client contract. Internal exception messages and stack traces never enter the HTTP response.

## Health and lifecycle

- `/actuator/health/liveness` reports only application liveness and does not depend on PostgreSQL.
- `/actuator/health/readiness` includes application readiness and database connectivity.
- Health component details are not exposed.
- Only the health actuator endpoint is published.
- Graceful shutdown allows in-flight work to drain within the configured timeout; Compose provides a 30-second container stop grace period.

The local profile supplies disposable developer database defaults. Other profiles require explicit database URL, username, and password environment variables, so a missing deployment configuration fails startup rather than falling back to local credentials.

## Browser-facing hardening

Spring Security and Nginx provide restrictive content-type, framing, referrer, browser-permission, and Content Security Policy headers. HSTS is not emitted by the local HTTP demonstration because it is meaningful only at the production TLS boundary.

Nginx is the supported public edge in Compose. It overwrites any client-supplied `X-Forwarded-For` chain with the source address it observes, and Spring's native forwarding strategy resolves that trusted value for source-aware controls. A different production proxy topology must establish an equivalent trust boundary instead of accepting arbitrary forwarding headers.

## Verification and limits

Java 25 Maven verification completed on 2026-11-10 with 86 passing isolated tests, executable JAR packaging, and zero Checkstyle violations. Focused tests cover correlation preservation and replacement, MDC cleanup, safe correlated authentication and authorization failures, stable framework Problem Details, confirmation rate-limit delegation, session restoration, and privacy-safe Invitation listing.

The automated suite remains independent of PostgreSQL and other services. A rebuilt Compose backend subsequently validated Flyway schema version 4 against PostgreSQL 18.6, started successfully, emitted structured JSON request logs, and reached healthy database-aware readiness. Backend, frontend/Nginx, and PostgreSQL became healthy; a public proxied readiness request returned `200`, preserved a supplied correlation ID, and emitted each configured browser-security header once. On 13 November 2026, the developer completed the clean Compose startup, full Admin/Staff/Guest journey, retained-volume backend restart, persistence, and stale-slot rollback walkthrough. Shared rate limiting, distributed sessions, metrics, tracing, alerts, hosted TLS, and production backup/restore remain post-MVP evolution.

Post-review verification on 13 November 2026 passed 90 isolated backend tests, executable JAR packaging, and Checkstyle. It includes saturation/reclamation coverage for the 10,000-window in-memory limiter cap. Distributed rate limiting remains necessary before horizontal API scaling.
