# Veterinary Clinic IS — Requirements

## Table of contents

1. [Product concept](#1-product-concept)
2. [Use cases](#2-use-cases)
3. [User stories](#3-user-stories)
4. [Functional requirements (MoSCoW)](#4-functional-requirements-moscow)
5. [Non-functional requirements](#5-non-functional-requirements)
6. [Technical and product metrics](#6-technical-and-product-metrics)

---

## 1. Product concept

The system is a web application for a veterinary clinic. Pet owners choose a specialist and book a visit. Clinic staff manage schedules and electronic medical records (EMR). Administrators spend less time on registration errors; doctors stop filling paper charts.

**Goal:** automate online booking, EMR, and specialist scheduling.

**Roles:** Client (pet owner), Doctor, Administrator.

**Integrations:** payment gateway (online pay + fiscal receipts) and an SMS/push notification provider.

---

## 2. Use cases

| ID | Name | Actor | Description |
|---|---|---|---|
| UC-1 | Online appointment booking | Client | User selects specialization, doctor, and a free slot. The system creates a booking with a payment mode: online prepayment or pay at the clinic. |
| UC-2 | Client cancellation | Client | User cancels an upcoming visit. The system frees the slot and, if prepaid, requests a refund. |
| UC-3 | Visit and EMR | Doctor | Doctor opens the patient chart, records complaints and diagnosis, adds delivered services, and closes the visit. |
| UC-4 | Schedule management | Administrator | Admin configures shifts, vacations, and sick leave. The system detects conflicts with existing bookings. |
| UC-5 | Emergency bulk cancel | Administrator | On a force majeure (doctor illness), admin bulk-cancels conflicting appointments. Clients receive notifications with the reason. |
| UC-6 | Check-in and settlement | Administrator | Admin records arrival, checks payment status, and collects any remaining balance (post-pay or extra services). |
| UC-7 | Pet card | Client | User stores pet data (name, species, breed, sex) in the personal account and binds a pet to each booking. |

---

## 3. User stories

### Client (pet owner)

| ID | Story |
|---|---|
| US-01 | As a client, I want to view doctor schedules online so I can pick a convenient time without calling the clinic. |
| US-02 | As a client, I want to filter doctors by specialization (surgeon, internist) so I book the right specialist. |
| US-03 | As a client, I want to see visit history in my account so I remember vaccinations and procedures. |
| US-04 | As a client, I want to cancel a booking in one action if plans change, freeing the slot for others. |

### Administrator

| ID | Story |
|---|---|
| US-05 | As an administrator, I want a list of today's appointments so I can prepare patient files in advance. |
| US-06 | As an administrator, I want to edit doctor schedules (vacation/sick leave) so clients cannot book closed days. |
| US-07 | As an administrator, I want a conflict warning when I change a schedule, plus bulk cancel tools, so I can notify clients without calling each one. |

### Doctor

| ID | Story |
|---|---|
| US-08 | As a doctor, I want to find an EMR by pet name or owner last name so I can review history before the visit. |
| US-09 | As a doctor, I want to enter examination results and diagnoses from dictionaries so I save time and avoid typos. |

---

## 4. Functional requirements (MoSCoW)

### Module: Online booking and client service

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-01 | Expose doctor schedules and free slots in real time. | Must | US-01 |
| FR-02 | Filter doctors by specialization (internist, surgeon, etc.). | Should | US-02 |
| FR-03 | Create an appointment bound to a client and a pet (slot booking). | Must | UC-1 |
| FR-04 | Check slot availability before booking to prevent double-booking. | Must | UC-1 |
| FR-05 | Let the client register a pet card (name, species, breed) in the personal account. | Must | UC-7 |
| FR-06 | Show past visits and completed procedures to the client. | Should | US-03 |
| FR-07 | Allow the client to cancel an upcoming appointment. | Must | US-04 |
| FR-20 | Allow the client to edit profile data (name, phone) and pet data. | Must | — |

### Module: Administration and schedule

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-08 | Daily appointments dashboard for the administrator. | Must | US-05 |
| FR-09 | Manage doctor availability (working days, vacation, sick leave). | Must | US-06 |
| FR-10 | Block new bookings on days marked as non-working. | Must | US-06 |
| FR-15 | Detect active appointments when setting a non-working day and warn the administrator. | Must | US-07 |
| FR-16 | Force-cancel conflicting appointments (bulk or selected) with a mandatory cancel reason (dictionary or comment). | Must | US-07 |
| FR-17 | When status becomes “cancelled by clinic”, send SMS/push with the cancel reason. | Should | FR-16 |
| FR-18 | “Smart reschedule”: suggest another doctor of the same specialization or the nearest free slot, then notify the client. | Should | US-07 |

### Module: Doctor workplace

| ID | Requirement | Priority | Trace |
|---|---|---|---|
| FR-11 | Search EMR by pet name or owner last name. | Must | US-08 |
| FR-12 | Create a “doctor visit” document from a scheduled appointment. | Must | UC-3 |
| FR-13 | Persist examination results (complaints, anamnesis, prescriptions) in the medical history. | Must | US-09 |
| FR-19 | Select diagnosis (disease classifier) and procedures from dictionaries with autocomplete. | Must | US-09 |
| FR-14 | Persist draft input locally in the browser if the connection drops. | Could | — |

---

## 5. Non-functional requirements

### NFR-01. Latency (calculated TTFB)

**Requirement:** Under normal load, free-slot search must render within **1.5 s in 95% of cases**. Opening a patient card for a doctor must complete within **2 s**.

**Rationale:** Beyond ~2 s users abandon the page; doctors need fast chart switching to avoid queues.

**Budget:**

| Component | Budget |
|---|---|
| Target UI display | 1,500 ms |
| Payload (~15 KB) + mobile network | 300–500 ms |
| Client rendering | 500–700 ms |
| **Server TTFB** | **1,500 − 500 − 600 = 400 ms** |

**Conclusion:** the API must emit the first byte within **400 ms** to absorb network and render delay.

### NFR-02. Concurrent users (calculated)

**Requirement:** the system must remain stable at **50 concurrent users**.

| Input | Value |
|---|---|
| Staff online (10 doctors + 2 admins) | 12 |
| Bookings per day | 100 |
| Booking conversion of site visitors | ~10% → ~1,000 DAU |
| Peak hour visitors | ~150 |
| Average session | 5 minutes |
| Concurrent clients | 150 × 5 / 60 ≈ 12.5 |
| Staff + clients | ≈ 25 |
| Seasonal / promo headroom ×2 | **50 concurrent users** |

### NFR-03. Storage growth (calculated)

**Requirement:** the data store may grow by **~120 GB/year** without redesign.

| Component | Calculation |
|---|---|
| Visits/year | 100/day × 365 = 36,500 |
| Text per visit | ~10 KB → ~365 MB/year |
| Visits with media (30%) | 10,950 |
| Media per such visit | ~10 MB |
| Media total | 10,950 × 10 MB ≈ 107 GB |
| Logs reserve (10%) | ~11 GB |
| **Total** | **~118–120 GB/year** |

### NFR-04. Availability

**Requirement:** **99.5% uptime** during clinic hours (08:00–22:00). Downtime must stay within **~2.1 hours/month** of opening hours (420 h × 0.5%). Maintenance is scheduled at night. 99.99% is rejected as cost-ineffective for this clinic size.

### NFR-05. Security

Transport: HTTPS, TLS 1.2+. Passwords stored as a strong one-way hash. Personal data of clients is in scope of data-protection law.

### NFR-06. Compatibility

Modern browsers (Chrome 90+, Safari 14+, Firefox, Yandex Browser, Edge). Mobile layout from **320 px**. More than 65% of traffic is expected from phones.

### NFR-07. Audit logging

Audit log records who changed what and when, integration errors (payments, SMS), and system exceptions. Retention **≥ 12 months**. Text logs are small relative to media and are included in the NFR-03 reserve.

### NFR-08. Backup

Nightly automatic database backup to a separate disk or object storage. Archive depth **30 days**. RPO **≤ 24 hours**. Backup volume is **not** part of NFR-03.

---

## 6. Technical and product metrics

### Technical metrics

| Metric | Target | Source |
|---|---|---|
| API TTFB | **< 400 ms** | NFR-01 |
| Full UI render (slot search) | < 1.5 s (p95) | NFR-01 |
| Uptime (08:00–22:00) | **99.5%** | NFR-04 |
| Concurrent users | **50** | NFR-02 |
| Storage growth | **120 GB/year** | NFR-03 |
| HTTP 500 rate | < 1% of traffic | operations |

### Product / business metrics

| Metric | Formula | Target |
|---|---|---|
| Digital adoption | Online bookings / all bookings | **> 40%** |
| No-show rate | Status `NO_SHOW` / all appointments | **< 5%** |
| Conversion to booking | Bookings created / unique sessions per day | **> 10%** |
| Retention (6 months) | Clients with 2+ bookings / unique clients | **> 60%** |
| Time to book | `schedule_page_open` → status `BOOKED` | **< 2 min** |
