# TravelTech — Graceful Degradation for ML Recommendations

**Case study:** keep trip recommendations available when the personalization model fails, times out, or returns low-confidence scores — without caching predictions and without leaking other users’ data.

TravelTech plans trips (tickets, hotels, transfers, activities), personalizes the catalog with an ML model, and books/pays through provider APIs.

## Problem

The ML service is an external dependency and a single point of failure. A fallback must fire when:

1. the ML service is down,
2. the response takes **more than 3 seconds**,
3. confidence is below the threshold.

**Constraints:** do **not** cache model predictions in advance. Use only **internal** data: the user’s history and profile, plus aggregated anonymous popularity.

## Architecture

**Graceful degradation:** the product keeps working when ML is unavailable. Two containers isolate the dependency:

| Container | Responsibility |
|---|---|
| **Recommendation Orchestrator** | Calls ML, enforces the 3 s timeout, validates confidence, switches to fallback |
| **Fallback Engine** | Builds a list from history, profile, and Analytics DB popularity |

Other containers: Web UI, Backend API, Main DB (PII and trip history), Analytics DB (anonymous aggregates: popularity, ratings, conversion), Booking Providers, Payment Gateway.

Backend never calls ML directly. The UI does not change between ML and fallback modes.

## Fallback ranking

1. **User history** — recent trips, offer categories, price band  
2. **Profile** — trip type and stated preferences  
3. **Global popularity** — bookings, rating, conversion  

Personal data of other users is not exposed. Predictions are **not** pre-cached: interests, trip context, prices, and availability change too fast. Fallback is computed at request time.

## Booking protection: 409 CONFLICT + HOLD/TTL

After the user picks an offer:

| Step | Behavior |
|---|---|
| Availability | If the offer is gone → **`409 CONFLICT`**, prompt to pick another |
| Hold | Booking Service creates a **HOLD** with **TTL** (e.g. 15 minutes) |
| Persist | Main DB stores `PENDING` |
| Pay | Success → `CONFIRMED`. Failure → `PAYMENT_FAILED`, retry. Unpaid HOLDs expire |

This prevents two travellers from confirming the same inventory while payment is in flight.

## UX continuity

The traveller always receives a recommendation list (HTTP 200). There is no ML error screen. Mode switching is backend-only.

## Requirement coverage

| Requirement | Implementation |
|---|---|
| ML outage | Orchestrator intercepts and calls Fallback Engine |
| Delay > 3 s | Timeout then automatic fallback |
| Low confidence | Treat as unreliable; fallback |
| UX continuity | Always a list; identical UI |
| Internal data only | History + profile + Analytics DB |
| Smooth switch | Transparent degradation |
| No prediction cache | Real-time fallback |
| Concurrent booking | `409` + HOLD with TTL |

PlantUML: [diagrams/ml-fallback-sequence.puml](./diagrams/ml-fallback-sequence.puml)

![Sequence diagram](./assets/sequence-ml-fallback.png)
