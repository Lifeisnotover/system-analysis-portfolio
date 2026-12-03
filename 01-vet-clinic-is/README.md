# Veterinary Clinic Information System

**Flagship end-to-end project.** A clinic operations platform covering online booking, doctor schedules, electronic medical records, payments, and administration.

Pet owners book specialists without calling reception. Doctors work from EMR instead of paper charts. Administrators manage load, sick leave, and emergency cancellations with conflict detection.

## Architecture

C4 Context — actors and external systems (payment gateway, notifications):

![C4 Context](./assets/c4-context.png)

C4 Container — SPA, Node.js API, PostgreSQL:

![C4 Container](./assets/c4-container.png)

| Container | Stack | Responsibility |
|---|---|---|
| SPA | React + Vite | Client cabinet, doctor workplace, admin panel |
| Backend API | Node.js + Express | Slot checks, booking, integrations |
| Database | PostgreSQL | Accounts, schedules, EMR, payments |
| Payment gateway | YooKassa / Stripe | Card payments and fiscal receipts |
| SMS service | External gateway | Confirmations, reminders, cancel notices |

## Calculated NFRs

| NFR | Target | How it was derived |
|---|---|---|
| **TTFB** | **< 400 ms** | 1.5 s UI budget minus ~500 ms network and ~600 ms render |
| **Concurrency** | **50 users** | 12 staff + ~13 peak clients, ×2 seasonal headroom |
| **Storage** | **120 GB/year** | 36,500 visits; 30% with ~10 MB imaging + log reserve |
| **Uptime** | **99.5%** (08:00–22:00) | 420 opening hours/month; night maintenance |

## Business metrics

| Metric | Target |
|---|---|
| Share of online bookings | > 40% |
| No-show rate | < 5% |
| Session → booking conversion | > 10% |
| 6-month retention (2+ visits) | > 60% |
| Time to book | < 2 minutes |

## Artifacts

| Artifact | Path |
|---|---|
| Use cases, MoSCoW FRs, calculated NFRs, metrics | [docs/requirements.md](./docs/requirements.md) |
| ERD rationale | [docs/data-model.md](./docs/data-model.md) |
| OpenAPI 3.0.3 | [api/openapi.yaml](./api/openapi.yaml) |
| Booking sequence (PlantUML) | [diagrams/booking-flow.puml](./diagrams/booking-flow.puml) |
| Rendered sequence | [assets/sequence-booking.png](./assets/sequence-booking.png) |
| ERD image | [assets/erd.png](./assets/erd.png) |

![Booking sequence](./assets/sequence-booking.png)

Open `openapi.yaml` in [Swagger Editor](https://editor.swagger.io/). Render `.puml` in [PlantUML](https://www.plantuml.com/plantuml/uml/) or a VS Code PlantUML extension.
