# Fly Sunnah OTA — Implementation Roadmap

## Phase 0 — Research consolidation (current)
- [x] Locate the Fly Sunnah platform repository.
- [x] Consolidate Jazeera Airways browser-flow evidence.
- [x] Consolidate US-Bangla public-site and Zenith FrontOffice evidence.
- [x] Record payment and 3-D Secure discovery leads.
- [x] Separate verified, observed, inferred, unknown, and untested findings.
- [x] Keep raw captures and secrets out of Git.
- [ ] Reconcile all remaining local HAR/JSON artifacts against this registry.

## Phase 1 — Product and domain foundation
- Define Fly Sunnah OTA tenant/organization model.
- Define customer, agent, staff, booking, passenger, supplier, and payment ownership.
- Define canonical airport, carrier, currency, country, and locale references.
- Define fare/offer expiry and price snapshot behavior.
- Define booking and payment state machines.
- Add audit events and PII classification.
Exit gate: approved domain model, threat model, and API contract conventions.

## Phase 2 — Supplier framework
- Implement supplier registry and capability declarations.
- Implement adapter interface and normalized flight/offer model.
- Implement sandbox/mock adapter for deterministic development.
- Add per-supplier timeout, retry, circuit-breaker, and rate-limit policy.
- Add contract tests and schema versioning.
Exit gate: no supplier-specific assumptions leak into the core booking model.

## Phase 3 — Authorized supplier onboarding
For each supplier independently:
- obtain partner agreement and official API documentation
- obtain sandbox credentials through approved channel
- configure secrets manager references
- implement documented search, pricing, booking, ticketing, cancellation, and refund capabilities
- test price changes, sold-out offers, duplicate requests, timeouts, and partial failures
- verify operational support and rate limits
Jazeera and US-Bangla remain research-only until official access is established. ITA Matrix and Biman remain discovery leads until a supported integration contract is available.

## Phase 4 — Booking orchestration
- Search and compare normalized offers.
- Reprice before booking.
- Validate passenger data and required documents.
- Add supported seats/baggage/meals/ancillaries.
- Create booking/hold using supplier-documented operations.
- Persist status transitions and supplier references.
- Add manage-booking, cancellation, and refund workflows.
Exit gate: sandbox booking lifecycle and failure recovery pass automated tests.

## Phase 5 — Payment and financial controls
- Implement payment intent abstraction.
- Add one officially onboarded PSP adapter.
- Verify signed webhooks and idempotency.
- Separate authorization, capture, settlement, and refund states.
- Add immutable ledger entries and reconciliation jobs.
- Keep cardholder data out of the application wherever possible.
Ottu, MyFatoorah, CyberSource, and MPGS are candidate integrations only; no third-party merchant configuration or captured checkout session may be reused.

## Phase 6 — Operations and customer experience
- Agent and admin booking workspace.
- Customer booking history and notifications.
- Document collection with scoped access.
- Ticket/PNR delivery.
- Refund and support case management.
- Operational dashboards and alerts.

## Phase 7 — Production readiness
- Security and privacy review.
- Supplier contract and credential review.
- Load and resilience tests.
- Backup/restore exercise.
- Monitoring and alerting.
- Reconciliation runbook.
- Incident response and support ownership.
- Deployment review for the separate flysunnah-ota Vercel project.

## Current release statement
This research update is documentation and architecture only. It does not activate a live airline connector, payment gateway, booking engine, or production integration.
