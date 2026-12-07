# Fly Sunnah OTA — Supplier Intelligence

This folder consolidates airline, booking-engine, payment, and supporting-service evidence for the Fly Sunnah OTA initiative.
It is a research and implementation-design layer for the Universal Enterprise Platform. It does not contain a working airline connector, credentials, customer records, or authorization to call third-party private endpoints.

## Documents
- [Research dossier](RESEARCH-DOSSIER.md) — Jazeera Airways, US-Bangla Airlines, ITA Matrix, Biman, booking lifecycle, payment observations, and evidence confidence.
- [API inventory](API-INVENTORY.json) — machine-readable, sanitized endpoint and resource registry.
- [Target architecture](ARCHITECTURE.md) — supplier adapters, normalized contracts, booking orchestration, payments, and event model.
- [Security and privacy](SECURITY-PRIVACY.md) — credential handling, session replay, payment boundaries, and assessment limits.
- [Implementation roadmap](IMPLEMENTATION-ROADMAP.md) — phased path from evidence to a production-ready Fly Sunnah OTA.

## Evidence vocabulary
| Label | Meaning |
|---|---|
| VERIFIED | A supplied response or captured request/response directly supports the statement |
| OBSERVED | A URL, request, response resource, page transition, or script was present in supplied browser evidence |
| INFERRED | A plausible interpretation of observed behavior; not confirmed by backend evidence |
| UNKNOWN | Evidence is insufficient |
| NOT TESTED | No test was performed; no security or operational conclusion is implied |

An observed browser endpoint is not automatically a documented public API, supported integration, or permission to use it.

## Consolidated source set
- Jazeera capture: jazeera.sh, a large raw request capture dated 2026-12-05.
- US-Bangla FrontOffice capture: rhp_fo-usba.ttinteractive.com_1796601897926.json.
- US-Bangla public-site capture: rhp_usbair.com_1796602391456.json.
- User-supplied response excerpts for Jazeera Ottu configuration and US-Bangla popup configuration.
- User-supplied public resource URLs for Google ITA Matrix, Biman, and an Entersekt ACS resource.

Raw captures are intentionally not copied into this repository. At least one Jazeera capture contains bearer/session material, cookies, checkout identifiers, and telemetry identifiers. Keep raw evidence private, redact it before sharing, and never replay captured credentials.

## Project boundary
- flysunnah-website remains a static information/contact website; it is not the OTA application.
- The separately created Vercel project flysunnah-ota is the intended OTA deployment target. Earlier project notes said it had a deployed foundation but no Git repository connected at that time.
- This repository, flysunnah/Fly-Sunnah, is the Universal Enterprise Platform and already defines an OTA / Travel suite. This research is added here as the platform-level OTA design reference.
- Existing projects and domains remain untouched unless explicitly selected for a later deployment or migration.

## Non-goals
- No credential harvesting, session replay access, anti-bot evasion, payment bypass, unauthorized booking, or private supplier API automation.
- No claim that any captured endpoint is a partner API.
- No live fare, booking, ticketing, or payment capability is claimed by these documents.

## Next implementation gate
Before a supplier is activated in production, obtain its official partner documentation, contract/permission, sandbox credentials, rate limits, and support process. Implement against that documented interface and test in the supplier sandbox.
