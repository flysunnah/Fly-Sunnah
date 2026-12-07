# OTA Supplier Research Dossier

Snapshot: 2026-12-07
Scope: Jazeera Airways, US-Bangla Airlines, payment and 3-D Secure resources, Google ITA Matrix, and Biman booking discovery.

## 1. Executive summary
The available evidence describes two distinct airline web properties and their browser-side integrations:
1. Jazeera Airways — a browser-observed booking flow with search, offer, passenger, seat, baggage, ancillary, reservation, and payment-related requests. The captured request set includes a GraphQL-style Addons operation, a baggage-allowance response, payment-option requests, and an Ottu merchant configuration response.
2. US-Bangla Airlines — a public Next.js website at usbair.com and a separate Zenith FrontOffice host at fo-usba.ttinteractive.com with supporting API host alphaapi.usbair.com. Browser evidence also shows Google/Facebook analytics, Rybbit session replay, and DataDome JavaScript integration.
The evidence is useful for modeling a supplier-neutral OTA. It does not establish access to either airline private booking backend, a supported partner API, or authorization to automate production booking flows.

## 2. Evidence sources and handling
| Source | Description | Handling |
|---|---|---|
| jazeera.sh | Large captured Jazeera browser/request transcript | Private source; contains sensitive session material; not committed |
| rhp_fo-usba.ttinteractive.com_1796601897926.json | Zenith FrontOffice runtime/network/recon capture | Sanitized observations only |
| rhp_usbair.com_1796602391456.json | Public US-Bangla site capture | Sanitized observations only |
| User-supplied Ottu JSON | Response from Jazeera payment configuration endpoint | Selected non-secret fields recorded |
| User-supplied popup JSON | US-Bangla popup configuration response | Non-secret configuration fields recorded |
| User-supplied resource URLs | ITA Matrix, Biman, and Entersekt resource references | Discovery evidence only |

No raw cookie, Authorization value, bearer token, checkout/session ID, payment identifier, passenger data, or replay payload is reproduced here.

## 3. Jazeera Airways
### 3.1 Observed page journey
The supplied browser journey contains these pages:
- /en-bd/flights
- /passengers
- /seat-customization-v2
- /baggage-v2
- /travelExtras
- /review-payV2
This supports a multi-step booking lifecycle with passenger details, seat selection, baggage, other extras, and review/payment. It does not prove every journey always follows this exact sequence.

### 3.2 Endpoint families observed
**Content and configuration**
- /api/aem-agent-navigation
- /api/aem-footer-graphql
- /api/aem-footer-v2
- /api/aem-homepage-v2
- /api/aem-jazeera-config
- /api/translations
- /api/fare-products-v2
- /api/seat-meals-content-v2
- /api/travel-extras-content-v2
- /bag3d/assets/bags.json
- /bag3d/assets/glyphs.json

**Search and offer discovery**
- /api/offers
- /api/offers/simple
- /api/calendar
- /api/flights
- /api/promo-code

**Checkout and passenger lifecycle**
- /api/tripsell
- /api/auth
- /api/auth/refresh
- /api/trip-summary
- /api/passengers-v3
- /api/order/update/contact

**Ancillaries and reservation**
- /api/addons
- /api/seatmap-v2
- /api/baggageAvailability
- /api/baggage-allowances
- /api/shop/{id}/htsAddons
- /api/checkout-addons
- /api/reserve
- /api/psf

**Payment selection/configuration**
- /api/payment-config
- /api/payment-options

The paths above are captured browser resources. Unless a request/response pair is explicitly described below, HTTP method, schema, status, and semantics remain unknown.

### 3.3 Addons GraphQL request
A POST request to /api/addons contains an operation named Addons. The captured selection set includes SKU categories MEALL, XBAGG, NONSS, SEATT, INSUR, AIRPT, ASSIS, PASEN, DUTYF, ONBOA, WHEEL, LOUNG, CROSSS, and OTHERS.
It also requests connection/segment data such as origin, destination, departure date, duration, flight identifiers, airport codes, carrier codes, flight numbers, and operating-carrier details. Passenger references include ID/type, primary/infant flags, and identity field names.
Status: request structure observed. The selection set reveals the requested data model, not the returned data or availability rules. Checkout/session/authentication values are excluded.

### 3.4 Baggage allowance
A POST request to /api/baggage-allowances was captured with an empty request body and session/authentication headers. The supplied response excerpt contains baggageallowance 20, weightType Kilograms, and an opaque flightProductId.
Status: the response excerpt directly supports a 20-kilogram allowance for that returned product/itinerary context. It must not be generalized to every route, fare, passenger, or booking. A previous decoding of opaque flight product context was not independently verified and is not treated as fact here.

### 3.5 Payment observations
**Ottu configuration**
The user supplied a response from GET https://pay.jazeeraairways.com/b/api/v1/config/. Non-secret fields included title_en Jazeera Airways Kuwait, the Jazeera public website, websocket_url wss://wsprd01.ottu.net, and an Ottu-hosted S3 logo asset.
This is direct evidence that the hosted payment UI exposes an Ottu-branded merchant configuration. It does not prove a payment transaction completed or that every Jazeera payment method is routed through Ottu.

**MyFatoorah / CyberSource**
A hosted payment page path was observed: https://sa.myfatoorah.com/En/SAU/PayInvoice/CyberSource.
This supports the presence of a MyFatoorah-hosted payment route whose path names CyberSource. It does not establish successful authorization, capture, settlement, or the full processor topology. A payment identifier in the original capture is intentionally omitted.

**Payment method observations**
Captured payment-related page/request material includes labels or gateway codes such as AMEX, CREDITCARD, MADA, KNET, and NAPS. These are observed UI/request values, not a guaranteed current payment-method catalogue.

**MPGS, Entersekt, and Modirum**
- MPGS appears in earlier research inventory, but the retrieved raw excerpt did not provide a complete request/response contract. Keep it as an unverified integration lead.
- An Entersekt-hosted 3-D Secure ACS content resource was supplied under host acs2.3ds.entersekt.eu and path /mdpayacs/auths/{redacted}/content/screen.css. This is evidence of an ACS-hosted static resource, not a full 3DS authentication exchange.
- Modirum was mentioned in earlier inventory notes, but a distinct host/path and complete exchange were not re-established from the retrieved source set. Status remains unknown pending a specific sanitized capture.

### 3.6 Jazeera status
| Capability | Evidence status | What is established |
|---|---|---|
| Booking page sequence | OBSERVED | Multi-step flight-to-review journey |
| Flight search endpoint | OBSERVED | Browser request path exists |
| Addons GraphQL | OBSERVED | Operation and requested fields captured |
| Baggage allowance | VERIFIED | One returned product context showed 20 kg |
| Payment options | OBSERVED | Request and selected gateway codes captured |
| Ottu merchant config | VERIFIED | Merchant label and websocket URL in supplied response |
| MyFatoorah/CyberSource route | OBSERVED | Hosted page path captured |
| Successful payment | UNKNOWN | No verified authorization/capture result |
| Ticket issuance | UNKNOWN | No verified e-ticket/PNR issuance result |
| Official partner API access | UNKNOWN | No partner contract/docs supplied |

## 4. US-Bangla Airlines
### 4.1 Separate web surfaces
| Host | Observed role |
|---|---|
| usbair.com | Public website; Next.js asset paths and page resources |
| cdn.usbair.com | Public images, logo, favicon and static assets |
| alphaapi.usbair.com | Supporting JSON/configuration API host |
| fo-usba.ttinteractive.com | Zenith FrontOffice booking/management surface |
| rybbit.prd.citizenplane.com | Analytics and session-replay collection host |
| api-js.datadome.co | DataDome JavaScript integration resource |
The public website and FrontOffice are distinct origins. Their shared airline branding does not prove they share one backend or database.

### 4.2 FrontOffice technology fingerprint
Observed resource paths and response metadata support this browser-visible fingerprint:
- Zenith / FrontOffice application path
- Kestrel server header in the supplied capture
- Modernizr
- jQuery 2.1.3
- Typeahead / Bloodhound
- Vue 3
- FormValidation
- Popper
- Lodash
- intl-tel-input stylesheet version 25.14.1
This does not identify the database, internal service framework, hosting topology, or private source code.

### 4.3 SearchCriteria resource
Observed request: GET /Zenith/FrontOffice/Content/usbangla/SearchCriteria?v=...
The URL was requested from FrontOffice. A direct follow-up fetch returned a NotAuthorized/401 page in that attempt.
Status: resource request observed; actual content and form/validation contract are unavailable in the retrieved evidence. The 401 is an access result, not proof of a vulnerability.

### 4.4 Supporting API resources
- GET /api/common-json-view?tag=popup-advertisement
- GET /api/common-json-view?tag=search-flight-captcha
- GET /api/ip-finder
- GET /api/chatbot-permission/view/get-permission

The popup response supplied by the user includes tag popup-advertisement, static false, isActive true, advertisementPopup.enabled false, page title US-Bangla Airlines, description Singapore Changi Airport Terminal Update, desktop image dimensions 700 × 600, and mobile image dimensions 358 × 660.
Interpretation: the configuration record is active while the popup feature itself is disabled. These are separate flags.
The CAPTCHA, IP Finder, and chatbot permission endpoints were observed as requests; their complete response schemas and enforcement behavior are unknown.

### 4.5 Analytics, replay, and bot-management resources
**Rybbit**
Observed resources: /api/replay.js, /api/track, and /api/session-replay/record/{site-id}. The supplied FrontOffice capture includes pageview tracking with hostname, path, title, viewport, language, referrer, and a company tag. Session-replay requests contain event batches with DOM mutation and scroll-related event structures.
This proves replay/event collection requests were made. It does not establish retention, operator access, consent status, input masking policy, or which sensitive fields are excluded.
Capture contamination note: the replay stream includes visible diagnostic overlay text associated with the browser-side reconnaissance/testing setup. That overlay is not treated as airline application behavior or a security finding.

**DataDome**
A request to https://api-js.datadome.co/js/ was observed. This is consistent with a DataDome client-side integration. The exact server-side decision/enforcement mode is unknown.

**Google and Meta**
The capture includes Google Tag/Analytics requests and a Meta/Facebook Pixel PageView request. A Google conversion event named ads_conversion_Purchase_1 was also observed in traffic. Event firing is not proof that a purchase was completed.

### 4.6 US-Bangla status
| Capability | Evidence status | What is established |
|---|---|---|
| Public website Next.js assets | OBSERVED | Next.js chunk and manifest paths |
| Zenith FrontOffice | OBSERVED | FrontOffice page/resource paths |
| SearchCriteria | OBSERVED | Request URL; content unavailable |
| Popup configuration | VERIFIED | Supplied JSON response |
| Search CAPTCHA config | OBSERVED | Request path only |
| IP Finder | OBSERVED | Request path only |
| Chatbot permission | OBSERVED | Request path only |
| Rybbit tracking/replay | VERIFIED | Captured requests and event structures |
| DataDome script | OBSERVED | Client script request |
| Google/Meta tracking | OBSERVED | Analytics and pixel requests |
| Booking search API contract | UNKNOWN | No complete contract established |
| Authentication/session model | UNKNOWN | Requires authorized documentation or test account |
| Backend database | UNKNOWN | Not established |

## 5. Other supplier discovery leads
**Google ITA Matrix**
https://matrix.itasoftware.com/search returned an Angular application shell with app-root, alkaliInitData, runtime JavaScript/CSS, and Google API resources in the supplied capture.
Status: public app shell discovery only. No supported OTA partner API or production booking API was verified.

**Biman Bangladesh Airlines**
https://booking.biman-airlines.com/dx/BGDX/ was identified as a direct-booking web resource.
Status: booking website discovery only. No API contract or partner integration was verified.

## 6. Supplier readiness matrix
| Supplier/source | Research state | Production integration readiness |
|---|---|---|
| Jazeera Airways | Browser workflow and selected request/response evidence | BLOCKED — official partner interface/authorization not established |
| US-Bangla Airlines | FrontOffice and public-site resource evidence | BLOCKED — official partner interface/authorization not established |
| Google ITA Matrix | Public app shell discovered | BLOCKED — supported integration contract not established |
| Biman | Direct booking site discovered | BLOCKED — supported integration contract not established |
| Ottu | Merchant configuration response observed | BLOCKED — merchant onboarding/API credentials/contract required |
| MyFatoorah | Hosted payment route observed | BLOCKED — merchant API documentation and credentials required |
| CyberSource | Hosted route naming observed | BLOCKED — merchant/processor contract required |
| MPGS | Prior inventory lead only | UNKNOWN |
| Entersekt 3DS | ACS static resource observed | BLOCKED — official 3DS integration documentation required |
| Modirum | Prior inventory lead only | UNKNOWN |

## 7. Research conclusions
1. Jazeera evidence is the most detailed airline booking-flow sample in the retrieved source set.
2. US-Bangla evidence is strongest for FrontOffice technology fingerprint, supporting configuration endpoints, and third-party monitoring integrations.
3. Payment pages and merchant configuration reveal integration touchpoints, not a complete payment-processing topology.
4. No captured endpoint should be hard-coded into Fly Sunnah production runtime as a supplier API without a documented partner contract and approved credentials.
5. The correct engineering output is a normalized supplier adapter architecture, not a replay of another airline browser session.
