# System Analysis & Product Analytics Portfolio

Notes, diagrams, specifications, and analytical reports from system and product analysis work — including BPMN and C4 diagrams, ERD and OpenAPI drafts, requirements breakdowns, and experiment summaries.

![BPMN 2.0](https://img.shields.io/badge/BPMN-2.0-1F4E79?style=flat-square)
![C4 Model](https://img.shields.io/badge/C4-Model-2E7D32?style=flat-square)
![UML](https://img.shields.io/badge/UML-PlantUML-E65100?style=flat-square)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-85EA2D?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-ERD-336791?style=flat-square)
![REST](https://img.shields.io/badge/REST-API-009688?style=flat-square)
![Python](https://img.shields.io/badge/Python-A%2FB%20Testing-3776AB?style=flat-square)

## Portfolio overview

| Project | Domain | Key artifacts | Core focus |
|---|---|---|---|
| [01 Veterinary Clinic IS](./01-vet-clinic-is/) | Healthcare / clinic ops | C4, ERD, OpenAPI 3.0.3, sequence, MoSCoW FRs | **Flagship E2E:** booking, EMR, payments; TTFB < 400 ms, 50 concurrent users, 120 GB/year, 99.5% uptime |
| [02 Bank Client Onboarding](./02-bank-client-onboarding/) | Retail banking / KYC | BPMN 2.0, validation spec, Focus/SPARK examples | Process, FE/BE validation, INN/SNILS checksums, antifraud |
| [03 Access Control + Biometrics](./03-access-control-biometrics/) | Physical security | C4, two sequence diagrams | 3-tier fallback (Cloud → Server DB → Terminal), admin UI, biometric risk |
| [04 TravelTech ML Fallback](./04-traveltech-ml-fallback/) | Travel / personalization | Sequence (Orchestrator + Fallback) | Graceful degradation, 3 s timeout, no cache, 409 + HOLD/TTL |
| [05 E-commerce SRS, API, C4](./05-ecommerce-requirements-api-c4/) | Marketplace | Rewritten SRS, REST contract, C4 push | Requirements audit, `GET /partners/stores`, push architecture |
| [06 Utility Payments A/B Test](./06-utility-payments-ab-test/) | Fintech / utilities | Funnel, CI, segments | User-level CR +14.6 pp, Wilson CIs, SRM, rollout decision |

## How to view diagrams and the API spec

| Artifact | Tool |
|---|---|
| `openapi.yaml` | [Swagger Editor](https://editor.swagger.io/) — paste or File → Import file |
| `*.puml` | [PlantUML server](https://www.plantuml.com/plantuml/uml/) or a VS Code / IntelliJ PlantUML plugin |
| PNG / JPG in `assets/` | GitHub preview or any image viewer |

PNG sequence and C4 diagrams are already exported next to the PlantUML sources so the Markdown files render without extra tooling.
