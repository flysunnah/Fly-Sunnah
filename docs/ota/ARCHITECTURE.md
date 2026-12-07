# Fly Sunnah OTA — Target Architecture

## 1. Design principles
1. Supplier-neutral core: airline-specific differences stay inside adapters.
2. Contract-first: production adapters use official partner documentation and approved credentials.
3. No browser-session dependency: do not build production integrations around copied cookies, bearer tokens, checkout IDs, or browser replay.
4. Server-side security: authorization, supplier credentials, payment secrets, and price validation remain server-side.
5. Auditable financial state: payment and booking status are separate state machines linked by immutable events.
6. Graceful degradation: one supplier outage must not break other supplier search or booking workflows.

## 2. Logical component map
Fly Sunnah Web / Agent / Admin
  -> API Gateway
  -> Identity + Tenant/RBAC
  -> OTA Application Services: Search, Pricing, Booking, Customer
  -> Supplier Orchestrator
  -> Supplier Adapters: Airline, GDS/NDC, Hotel/Other
  -> Normalized Supplier Contract
  -> Official Partner APIs only

Booking Service -> Payment Orchestrator -> Approved PSP Adapters
Booking Service -> Event Bus / Outbox -> Audit / Notifications / Analytics

## 3. Supplier adapter contract
Each supplier adapter should implement only capabilities documented and enabled for that supplier:
- searchFlights(criteria)
- getCalendar(criteria)
- getFareRules(offerReference)
- getAncillaries(offerReference, passengerReferences)
- getSeatMap(offerReference)
- priceOffer(offerReference)
- createBooking(bookingRequest)
- retrieveBooking(supplierBookingReference)
- cancelBooking(supplierBookingReference)
- requestRefund(supplierBookingReference, request)

Capabilities must be declared explicitly. Unsupported operations return a typed CAPABILITY_NOT_SUPPORTED result rather than being guessed.

### Adapter metadata
- supplier ID and display name
- protocol and API version
- supported markets, routes, currencies, and passenger types
- supported trip types and fare families
- supported ancillaries
- booking/ticketing/cancellation capabilities
- authentication mechanism type only; no secret value
- rate limits and timeout budget
- sandbox/production environment
- documentation URL and contract version
- last verification date
- operational owner and support escalation

## 4. Canonical flight model
Normalize supplier responses into a stable internal model:
- Search request: origin, destination, dates, trip type, passenger counts, cabin, currency, locale.
- Itinerary: segments, marketing/operating carrier, flight number, airports, local departure/arrival times, duration, stops.
- Offer: supplier reference, fare family, base fare, taxes, total, currency, baggage, fare rules, expiry.
- Ancillary: type, passenger scope, segment scope, quantity, amount, currency, eligibility.
- Booking: internal booking ID, supplier reference, passenger references, selected offer, status, price snapshot.
- Ticket: ticket number/reference, passenger, coupon/segment status, issue timestamp.
Never merge supplier-specific identifiers into a universal field without preserving their source namespace.

## 5. Booking state machine
DRAFT -> SEARCHED -> OFFER_SELECTED -> REPRICED -> PASSENGERS_VALIDATED -> ANCILLARIES_SELECTED -> BOOKING_HELD/RESERVED -> PAYMENT_PENDING -> PAYMENT_AUTHORIZED -> TICKETING_PENDING -> TICKETED -> COMPLETED

Alternative states: PRICE_CHANGED, EXPIRED, FAILED, CANCEL_PENDING, CANCELLED, REFUND_PENDING, PARTIALLY_REFUNDED, REFUNDED, MANUAL_REVIEW.
The actual supplier may use different statuses. A mapping layer translates documented supplier statuses to internal states. A successful payment does not mean a ticket has been issued.

## 6. Payment orchestration
Booking -> Price Snapshot -> Payment Intent -> Approved PSP Adapter -> Webhook Verification -> Payment Ledger -> Booking/Ticketing Workflow

Requirements:
- server-created payment intents
- idempotency keys for payment creation, capture, and refund
- signed webhook verification
- strict amount/currency/booking binding
- replay protection and timestamp validation
- no storage of raw card numbers, CVV, OTP, or 3DS secrets
- redirect return URL is not proof of payment
- reconciliation for pending/unknown PSP outcomes
- separate payment authorization, capture, settlement, and refund states

Ottu, MyFatoorah, CyberSource, MPGS, and other processors are adapter candidates only after Fly Sunnah merchant onboarding and official API access. A hosted page observed on another merchant website is not an integration contract.

## 7. Data and event boundaries
Suggested domain entities: Supplier, SupplierCapability, SupplierCredentialReference, SearchSession, SearchResult, Offer, OfferPriceSnapshot, Itinerary, Segment, Passenger, Ancillary, Booking, BookingStatusEvent, Ticket, PaymentIntent, PaymentTransaction, Refund, SupplierWebhookEvent, AuditEvent.
Sensitive data must be isolated and access-scoped. Supplier tokens belong in a secrets manager, referenced by secret name/version rather than copied into database rows or source files.

## 8. Reliability and observability
- request correlation IDs generated by Fly Sunnah
- supplier-specific timeouts and circuit breakers
- bounded retries only for safe/idempotent operations
- queue-backed booking/ticketing follow-up
- webhook inbox with deduplication
- price/offer expiry enforcement
- structured logs with PII and secret redaction
- metrics for search latency, supplier error rate, booking conversion, ticketing lag, and reconciliation backlog

## 9. Adapter activation gate
A supplier remains DISCOVERED or RESEARCHED until all are true:
1. official partner access and contract confirmed
2. official API documentation archived
3. sandbox credentials provisioned securely
4. contract/schema tests pass
5. booking and payment failure paths tested
6. security/privacy review completed
7. operational monitoring and support process ready
Only then may it be marked SANDBOX_VERIFIED and later PRODUCTION_ENABLED.
