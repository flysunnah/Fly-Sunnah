# OTA Security and Privacy Assessment

## 1. Scope
This assessment covers supplied browser captures for Jazeera Airways and US-Bangla Airlines, plus payment/3-D Secure resource observations. It is a defensive review of evidence handling and target architecture. It is not a penetration-test report and does not claim a vulnerability without reproducible evidence.

## 2. High-priority evidence-handling issue
The private Jazeera capture file jazeera.sh contains bearer authorization material, session cookies, a client-session identifier, checkout identifiers, and telemetry identifiers in captured commands.
**Repository action:** none of these values are copied into Git. The raw capture remains outside this repository.
**Required local handling:**
- treat captured bearer/session material as compromised evidence, not reusable credentials
- do not replay captured requests or share the raw file
- if any captured value could still be valid, invalidate the associated session/token through the account/provider owner
- keep a sanitized copy for research; remove credentials, cookies, payment IDs, passenger data, and unique session references
- scan future commits for secret-like values before pushing
A browser token present in a capture is not automatically a long-term API key; its validity and scope were not tested.

## 3. Jazeera security observations
- Captured requests use bearer/session context and checkout references.
- Payment and reservation endpoints are present in the browser journey.
- Hosted payment resources include an Ottu configuration response and a MyFatoorah route whose path names CyberSource.
- An Entersekt ACS static resource was supplied.
- No authentication bypass, payment bypass, unauthorized reservation, or ticket issuance flaw is established by available evidence.
The production design must not use another merchant cookies, bearer tokens, checkout IDs, or hidden browser state.

## 4. US-Bangla privacy observations
### Session replay
Rybbit replay requests were observed with DOM mutation and scroll event structures. The available evidence does not establish whether password, passenger, phone, email, payment, and document fields are masked; whether input values are recorded; consent/banner behavior; retention duration; replay operator access control; or deletion/export process.
These are assessment questions, not findings of a privacy breach.

### Analytics
Google Analytics/Tag Manager and Meta Pixel requests were observed. A conversion event name in traffic does not establish a completed transaction.

### Bot management
A DataDome JavaScript request was observed. No bypass or enforcement weakness is established.

### FrontOffice resource access
The SearchCriteria content request was observed; a direct follow-up fetch returned a NotAuthorized/401 response. This is consistent with an access-controlled resource and is not a vulnerability finding.

## 5. Fly Sunnah security baseline
- Store API credentials in managed secrets, never source control.
- Use least-privilege supplier credentials and environment separation.
- Enforce tenant and role permissions server-side.
- Keep payment-card data out of Fly Sunnah storage unless a compliant provider/tokenization model explicitly requires a permitted field.
- Use PSP-hosted/tokenized payment flows and verified webhooks.
- Never trust browser redirect parameters as payment confirmation.
- Apply idempotency and duplicate-event protection.
- Encrypt sensitive personal data in transit and at rest.
- Minimize passenger/document data and define retention/deletion rules.
- Mask PII in logs, analytics, support tools, and session replay.
- Exclude credentials and personal data from crash reports and traces.
- Audit access to bookings, passenger records, documents, payments, refunds, and exports.
- Use short-lived signed access for private documents.
- Maintain tested backup and incident-response procedures.

## 6. Minimum privacy checklist before launch
- [ ] Privacy notice identifies each processor and data purpose.
- [ ] Consent behavior is implemented where required.
- [ ] Session replay is disabled on booking, passenger, document, and payment screens unless a reviewed masking policy explicitly permits it.
- [ ] All sensitive form controls are masked and verified in a test replay.
- [ ] Analytics payloads are checked for passenger identifiers and booking references.
- [ ] Data retention and deletion schedules are documented.
- [ ] PSP responsibilities and PCI scope are reviewed with the payment provider.
- [ ] Webhook signatures and replay protection are tested.
- [ ] Logs and traces are scanned for secrets and PII.

## 7. Evidence limits
No active testing was performed against private airline APIs, authentication, payment authorization, bot challenges, session replay administration, or production booking actions. All untested areas remain UNKNOWN or NOT_TESTED.
