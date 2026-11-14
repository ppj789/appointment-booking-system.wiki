# Future Roadmap

This page records credible post-MVP product evolution. These items are not implemented commitments; the current MVP deliberately prioritises one narrow, reliable Branch-booking journey.

The implemented journey is designed for time with a specific Staff member, such as a follow-up with a known adviser who may not attend the Branch every day. Staff identifies the Guest and purpose, then the Guest chooses and confirms the time. That Invitation route remains useful even if broader Customer self-service is added later.

## Recommended product order

1. **Customer-initiated Branch booking and Staff discovery** — let a Customer select a Branch and service or reason, then choose suitable Staff availability without first receiving an Invitation. Preserve the Invitation route for known-adviser follow-ups.
2. **Operating hours and booking policies** — model Branch weekly hours, holidays, timezones, notice periods, configurable horizons, duration choices, and policy precedence so overnight slots are not offered by default.
3. **Guest cancellation and rescheduling** — use a separate secret management capability, immutable Appointment history, atomic slot release, and linked replacement Appointments.
4. **Real email/SMS delivery** — introduce provider adapters only with a transactional outbox, retries, dead-letter handling, templates, consent, and delivery observability.
5. **Scoped roles and permissions** — support different capabilities across different Branch sets, such as managing Staff in Johannesburg and Cape Town with read-only access in Kenya.

## Security and identity evolution

- Password reset and account recovery with short-lived, single-use capabilities and session invalidation.
- MFA, passkeys, or enterprise SSO/OIDC for workforce accounts.
- Invitation expiry and intended-recipient verification.
- Layered abuse protection at both application and edge/API-gateway boundaries.
- A dedicated audit trail for sensitive administration and booking actions.
- Organisation-managed production account provisioning; the known demo Admin remains local-profile-only.

## Reliability and operations

- Shared sessions and distributed or gateway-level rate limiting before horizontal API scaling. The MVP intentionally keeps independent bounded counters inside its single backend process.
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
