# Future Roadmap

This page records credible post-MVP evolution for reviewer and interview discussion. These items are not implemented commitments; the assessment deliberately prioritises one narrow, reliable Branch-booking journey.

## Recommended product order

1. **Branch-wide Staff discovery and switching** — allow an invited Guest to compare eligible Staff availability while preserving calendar privacy and conflict ownership.
2. **Guest cancellation and rescheduling** — use a separate secret management capability, immutable Appointment history, atomic slot release, and linked replacement Appointments.
3. **Real email/SMS delivery** — introduce provider adapters only with a transactional outbox, retries, dead-letter handling, templates, consent, and delivery observability.
4. **Scoped roles and permissions** — support different capabilities across different Branch sets, such as managing Staff in Johannesburg and Cape Town with read-only access in Kenya.
5. **Operating hours and booking policies** — model recurring hours, holidays, notice periods, configurable horizons, duration choices, and policy precedence.

## Security and identity evolution

- Password reset and account recovery with short-lived, single-use capabilities and session invalidation.
- MFA, passkeys, or enterprise SSO/OIDC for workforce accounts.
- Invitation expiry and intended-recipient verification.
- Layered abuse protection at both application and edge/API-gateway boundaries.
- A dedicated audit trail for sensitive administration and booking actions.
- Organisation-managed production account provisioning; the known demo Admin remains local-profile-only.

## Reliability and operations

- Shared sessions and distributed rate limiting before horizontal API scaling.
- Privacy-safe metrics, tracing, service objectives, alerts, and operational runbooks.
- Managed backups, point-in-time recovery, declared recovery objectives, and rehearsed restores.
- Hosted deployment with TLS, managed secrets/database, environment promotion, and rollback.
- Explicit retention, anonymisation, export, and data-subject workflows for real personal information.

## Product expansion

- Room, desk, equipment, and other resource booking.
- Teams/Outlook calendar and online-meeting integration.
- Reminders, waitlists, and no-show handling.
- Customer accounts and booking history.
- Group booking and participant scheduling.
- Operational reporting and privacy-aware analytics.
- Localisation and broader assistive-technology validation.

## Engineering evolution

- Add SpotBugs and a focused PMD ruleset when backend size provides enough signal to tune them responsibly.
- Define API compatibility and deprecation rules for future web, mobile, and integration consumers.
- Expand automated security, concurrency, accessibility, recovery, and contract evidence as each related feature is introduced.

## Interview framing

For each improvement, explain the user value, why it was excluded from the assessment MVP, which current boundary supports it, what assumption changes, the largest new security/data/concurrency/operational risk, and the smallest vertical slice that would validate it.
