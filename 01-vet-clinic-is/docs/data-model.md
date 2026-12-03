# Veterinary Clinic IS — Data Model

## Table of contents

1. [ERD](#1-erd)
2. [Users and roles](#2-users-and-roles)
3. [Pets](#3-pets)
4. [Schedule and slots](#4-schedule-and-slots)
5. [Appointments](#5-appointments)
6. [Services and invoice](#6-services-and-invoice)
7. [Payments](#7-payments)
8. [Electronic medical record](#8-electronic-medical-record)
9. [Audit log](#9-audit-log)

---

## 1. ERD

The relational model covers online booking, doctor availability, delivered services and payments, EMR, and user audit.

![Entity-relationship diagram](../assets/erd.png)

---

## 2. Users and roles

`User` is the single login account (email, password hash, activity, last login). Roles live in `User_Role` (composite PK `user_id + role`). Domain attributes sit in `Client_Profile`, `Doctor_Profile`, and `Admin_Profile`.

**Why:**

- Account data is separated from PII, which simplifies auth and access control.
- A many-to-many role table lets one user hold several roles without altering `User`.
- Profile tables hold role-specific fields (doctor specialization and bio; client phone and address) without a wide nullable table.

---

## 3. Pets

`Pet` belongs to `Client_Profile`. `species` is a string, not a rigid `CAT/DOG` enum.

**Why:** a real clinic treats more than cats and dogs; a string (or a dictionary) avoids a migration for every new species. The client → pets relation matches the booking flow: the owner maintains cards and picks a pet when booking.

---

## 4. Schedule and slots

Two layers:

| Entity | Role |
|---|---|
| `Doctor_Availability` | Working windows, vacation, sick leave |
| `Time_Slot` | Bookable slots (`FREE` / `HELD` / `BOOKED` / `BLOCKED`) with optional `held_until` during payment |

**Why:** real-time free-slot search and race-safe booking are simpler on materialized slots than on raw intervals. Flow: client selects a slot → system holds it while payment runs → confirm or release. Availability is an admin tool; slots are the client-facing inventory and the lock point in the database.

---

## 5. Appointments

`Appointment` binds client, pet, doctor, and `slot_id`. Status covers the full lifecycle: `BOOKED`, `AWAITING_PAYMENT`, `PAID`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, `NO_SHOW`. Cancel metadata (when, who, reason from `Dict_Cancel_Reason`) is stored on the row.

**Why:** a foreign key to `slot_id` removes ambiguity about time and is the basis of double-booking prevention. Status supports analytics (including no-show). Cancel reasons are dictionary-driven so bulk clinic cancellations produce consistent notifications.

---

## 6. Services and invoice

`Dict_Service` holds the catalog and current price. `Appointment_Service_Item` stores `price_at_moment`.

**Why:** catalog prices change. Snapshotting the price on the line item keeps financial history correct. The catalog vs. visit-lines split matches how services are selected vs. how a visit is billed.

---

## 7. Payments

Payments are not embedded in the appointment. One visit may have several payment events (retries, in-clinic payment, refunds): `Payment` and `Payment_Refund`.

**Why:** a payment has its own lifecycle (`PENDING` / `SUCCEEDED` / `FAILED` / `REFUNDED`) and an external provider id. This supports online prepayment, pay-at-clinic, refunds on cancel, and retries after gateway errors.

---

## 8. Electronic medical record

`Medical_Record` is created from a visit and linked to appointment / pet / doctor. Diagnoses and procedures go through dictionaries (`Dict_Diagnosis`, `Dict_Procedure`) and link tables (`Med_Diagnosis_Link`, `Med_Procedure_Link`). Attachments (X-ray, photo, ultrasound) are `Medical_Attachment` metadata + `file_url`.

**Why:** dictionary codes reduce typos and enable reporting. Files are not blobs in OLTP tables, so storage can scale independently (S3/MinIO) and is the main driver of the 120 GB/year NFR.

---

## 9. Audit log

`Audit_Log` records actor, timestamp, entity, action, and `before_json` / `after_json`.

**Why:** incident investigation, reconstruction of changes, and evidence for financial and medical operations (NFR-07).
