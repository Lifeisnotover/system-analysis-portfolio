# Bank Client Onboarding

**Case study:** BPMN 2.0 process, field validation, and mapping of internal/external REST APIs onto the resident funnel (phone → OTP → KYC form → branch appointment).

A retail-banking onboarding flow for a resident opening a card. The BPMN distinguishes resident vs non-resident, existing vs new client, Moscow Region appointment slots vs other regions, and operator confirmation.

## Process overview

![BPMN 2.0 onboarding](./assets/bpmn-onboarding.png)

Open the source BPMN in [bpmn.io](https://bpmn.io/) if you need to inspect gateways and message flows.

## REST API mapping and client value

| Process step | API | Why it exists | Client value |
|---|---|---|---|
| Phone + residency | `GET /check-user?phone={phone}` (internal) | Decide login vs registration | No “sign in or register” choice; no duplicate accounts |
| After resident form submit | `POST` Kontur.Focus + SPARK | Cross-check INN/FIO, risk index, court cases | No extra certificates; scoring in the same session |
| Appointment (calendar) | `GET /branches?region={id}`, `GET /slots?branchId={id}&date={date}` | Live branches and free windows | Client only sees real slots |
| Confirm meeting | `POST /book-slot`, `PATCH /appointment/{id}/status` | Reserve the slot; operator confirms | Guaranteed booking with a named manager |
| Product ready | `GET /account-details/{id}` | Fetch generated account details | IBAN/details on the success screen before the office visit |

Sanitized request/response examples: [docs/validation-spec.md](./docs/validation-spec.md#11-external-api-examples-sanitized).

## Validation highlights

| Area | Control |
|---|---|
| Phone | `^79\d{9}$`, UI mask `+7 (9XX)…` |
| OTP | 4-digit string, 180 s TTL, 3 attempts then 5-minute lock |
| INN / SNILS | Official checksums (LaTeX in the spec) |
| Passport | Region series, issue ≥ birth + 14 y, replacement at 20/45 |
| Files | PDF/JPEG/PNG, 10 MB; resident questionnaire generated server-side |
| Region gateway | Slots only for Moscow and Moscow Region |
| Antifraud | Dedup by SNILS/passport; Focus FIO mismatch hard-block |

Full tables: [docs/validation-spec.md](./docs/validation-spec.md).
