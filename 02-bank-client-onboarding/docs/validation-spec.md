# Bank Client Onboarding — Validation Specification

This specification describes field-level validation for the resident onboarding funnel (phone → SMS OTP → resident form → appointment). Frontend checks catch typing errors; backend checks are authoritative and include checksums, age rules, and antifraud.

## Table of contents

1. [Step 1 — Phone and residency](#1-step-1--phone-and-residency)
2. [Step 2 — SMS OTP](#2-step-2--sms-otp)
3. [Step 3 — Resident form](#3-step-3--resident-form)
4. [INN checksum](#4-inn-checksum)
5. [SNILS checksum](#5-snils-checksum)
6. [Passport and age rules](#6-passport-and-age-rules)
7. [File upload](#7-file-upload)
8. [Address and consent](#8-address-and-consent)
9. [Step 4 — Appointment booking](#9-step-4--appointment-booking)
10. [Antifraud and deduplication](#10-antifraud-and-deduplication)
11. [External API examples (sanitized)](#11-external-api-examples-sanitized)

---

## 1. Step 1 — Phone and residency

### Phone number

| Rule | Detail |
|---|---|
| Required | Yes |
| Type | String. UI mask `+7 (9XX) XXX-XX-XX`. Database stores 11 digits, e.g. `79321436465` |
| Frontend | Digits only; first digit after `+7` must be `9` (RU mobiles); empty-field highlight |
| Backend regex | `^79\d{9}$` |
| Error | “Enter a valid mobile number starting with 9” |

### Residency

| Rule | Detail |
|---|---|
| Required | Radio, yes |
| Type | Boolean |
| Logic | `false` routes to the non-resident branch on the BPMN. Sample payload uses `resident: true` |

---

## 2. Step 2 — SMS OTP

| Rule | Detail |
|---|---|
| Required | Yes |
| Type | String (four separate cells) so a leading zero is preserved (`0541`) |
| Length | Exactly 4 characters |
| TTL | 180 seconds; UI shows a countdown for resend |
| Attempts | Max 3. After the third failure the field is locked for 5 minutes and the SMS session is invalidated |
| Errors | “Invalid code. X attempts left” / “Code expired, request a new one” |

---

## 3. Step 3 — Resident form

### Product

| Rule | Detail |
|---|---|
| Required | Radio group, yes |
| Sample | `bank_product3: true` → “Open a card”. UI does not allow multi-select on this step |

### Full name

| Field | Required | Validation |
|---|---|---|
| Last name | Yes | Cyrillic letters, hyphen, spaces |
| First name | Yes | Same |
| Patronymic | Optional | Same; maps to root `patronymic` and passport `otherNames` |
| Aggregated `fio` | Derived | Concatenated before submit; backend forces **UPPERCASE** |

Regex: `^[А-ЯЁа-яё\-\s]+$`

Passport object key is `pasport` (legacy spelling of the target system). Name maps to `firstName`.

### Email

| Rule | Detail |
|---|---|
| Required | Yes |
| Regex | `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$` |
| Error | “Enter a valid email (for example, example@mail.ru)” |

### Sex

| Rule | Detail |
|---|---|
| Required | Yes |
| Type | String, length 3, UPPERCASE |
| Allowed | `МУЖ`, `ЖЕН` |
| Error | “Invalid sex. Allowed values: МУЖ, ЖЕН” |

---

## 4. INN checksum

| Rule | Detail |
|---|---|
| Required | Yes |
| Type | String, **exactly 12 digits** (individual / sole proprietor) |
| Frontend | Digits only; live highlight on invalid input |
| Error | “Invalid INN. Check the number” |

12-digit INN uses two check digits. Let \(d_1 \ldots d_{12}\) be the digits.

Weights for digit 11:

\[
w^{(11)} = (7, 2, 4, 10, 3, 5, 9, 4, 6, 8)
\]

\[
c_{11} = \left( \sum_{i=1}^{10} d_i \cdot w^{(11)}_i \right) \bmod 11 \bmod 10
\]

Weights for digit 12 (includes \(c_{11}\)):

\[
w^{(12)} = (3, 7, 2, 4, 10, 3, 5, 9, 4, 6, 8)
\]

\[
c_{12} = \left( \sum_{i=1}^{11} d_i \cdot w^{(12)}_i \right) \bmod 11 \bmod 10
\]

Accept iff \(d_{11} = c_{11}\) and \(d_{12} = c_{12}\).

---

## 5. SNILS checksum

| Rule | Detail |
|---|---|
| Required | Yes |
| UI mask | `XXX-XXX-XXX XX` (stored as `"676-005-850 04"`) |
| Frontend | Digits only |
| Error | “Check the SNILS number” |

Let \(d_1 \ldots d_9\) be the first nine digits and \(c\) the two-digit check number.

\[
S = \sum_{i=1}^{9} d_i \cdot (10 - i)
\]

\[
c =
\begin{cases}
S & \text{if } S < 100 \\
0 & \text{if } S \in \{100, 101\} \\
S \bmod 101 & \text{if } S > 101,\ \text{then } 0 \text{ if that remainder is } 100
\end{cases}
\]

---

## 6. Passport and age rules

| Field | Rule |
|---|---|
| Series | 4 digits, mask `XX XX`. First two digits in region range `01–99` |
| Number | 6 digits, mask `XXX XXX` |
| Subdivision code | 6 digits, mask `XXX-XXX` |
| Date of issue | `DD.MM.YYYY` |
| Issued by | Cyrillic, digits, `. - / " ` and spaces |

**Date dependencies:**

- Issue date \(\ge\) date of birth \(+ 14\) years (passport cannot be issued before eligible age).
- Replacement ages 20 and 45: if the holder has reached that birthday, issue date must be \(\ge\) that birthday. Otherwise: “Passport is expired and must be replaced”.

---

## 7. File upload

| Rule | Detail |
|---|---|
| Required | Yes, for identity verification |
| Types | PDF, JPEG, PNG only |
| Max size | 10 MB per file |
| Error | “Unsupported format. Upload a PDF, JPG, or PNG scan” |

`anketa_resident` (“Resident questionnaire.pdf”) is **generated on the backend** after a successful submit. The client does not upload it.

---

## 8. Address and consent

### Actual residence

| Rule | Detail |
|---|---|
| Required | Yes |
| Type | Object: `name`, `value`, `unrestrictedValue` |
| UI | FIAS/KLADR autocomplete; user must pick a normalized address down to building |

### Personal-data consent

Hard block: submit is disabled while the flag is `false`. Proceed only at `true`.

---

## 9. Step 4 — Appointment booking

| Rule | Detail |
|---|---|
| Date | Past dates forbidden. Same-day booking blocked after the last slot of the day (e.g. after 18:00) |
| Time slots | Loaded from the backend for the selected branch; occupied slots are disabled |
| Region | Dropdown of RF regions |

**Moscow / Moscow Region gateway:**

- If region = Moscow and Moscow Region → branch, date, and slot fields are enabled.
- Any other region → hard block: hide slot UI, show “service not available in this region”, allow edit region or end session.

---

## 10. Antifraud and deduplication

After Step 3 collects full name, INN, SNILS, and passport, the backend runs asynchronous checks:

| Check | Behavior |
|---|---|
| Dedup | Search internal DB by SNILS and passport series+number. If an active client exists: “A client with these details is already registered. Please sign in.” |
| Kontur.Focus | POST INN; compare `FullName` with UI FIO. Mismatch (sample: UI “IVANOV IVAN IVANOVICH” vs Focus “Struchkova Olga Petrovna, IE”) blocks submit, highlights INN: “The INN does not match the full name.” |
| SPARK | Background due-diligence index and court cases before the meeting is confirmed |

---

## 11. External API examples (sanitized)

Credentials, API keys, and internal domains from the source materials are replaced with placeholders.

### Kontur.Focus — company / IE lookup

```http
POST https://focus-api.kontur.ru/api/req
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json

{
  "inn": "526317984689",
  "key": "<API_KEY>"
}
```

```json
{
  "connector": {
    "httpStatusCode": 200,
    "time": 1284,
    "error": {},
    "responseBody": {
      "inn": "526317984689",
      "OGRN": "311526312600069",
      "FullName": "Struchkova Olga Petrovna, IE",
      "Address": "Nizhny Novgorod Region, Nizhny Novgorod",
      "Industry": "Accounting, financial audit, and tax advisory services",
      "Manager": "Struchkova Olga Petrovna",
      "GroupName": "Active"
    },
    "isOk": true
  }
}
```

### SPARK — short due-diligence report

```http
POST https://spark.example.com/soap-connector/SOAP_SparkConnector/getCompanyShortReport
Content-Type: application/json

{
  "inn": "526317984689",
  "key": "<API_KEY>",
  "login": "<LOGIN>",
  "password": "<PASSWORD>"
}
```

```json
{
  "IndexOfDueDiligence": {
    "Index": "4",
    "IndexDesc": "Low risk"
  },
  "AccessibleFinData": {
    "Period": [
      {
        "IDPeriod": "573",
        "Name": "2023",
        "EndDate": null,
        "GroupName": "Active",
        "Sources": { "Source": { "Id": "2", "Name": "Arbitration courts" } }
      },
      { "IDPeriod": "563", "Name": "2021", "EndDate": "2021-12-31" },
      { "IDPeriod": "559", "Name": "2020", "EndDate": "2020-12-31" }
    ]
  }
}
```

`IndexOfDueDiligence.Index` is a 0–10 counterparty-risk score. Court periods support background scoring; they are not shown as extra paperwork to the client.
