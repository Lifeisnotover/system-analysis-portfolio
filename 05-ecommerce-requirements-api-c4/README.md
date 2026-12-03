# E-commerce Cart, Partner Stores API, and Push Architecture

**Case study:** requirements audit of a shopping cart, a rewritten SRS with stakeholder questions, a REST contract for partner stores, and a C4 design for push notifications.

## Table of contents

1. [Cart requirements audit and rewritten SRS](#1-cart-requirements-audit-and-rewritten-srs)
2. [Partner stores REST API](#2-partner-stores-rest-api)
3. [Push notification system (C4)](#3-push-notification-system-c4)

---

## 1. Cart requirements audit and rewritten SRS

### Defects in the original specification

| Issue | What was wrong |
|---|---|
| Boundary conditions | Caps of 10 units per SKU, 5 unique SKUs, and 20 items total can hold together (e.g. 10+5+3+2), but **priority and messages for simultaneous violations** were missing. Item 5 duplicated item 3. |
| Errors | A single “cart limit exceeded” string does not say which limit fired. |
| UI data | Line-item total was specified; **cart grand total was not**. Display order of fields was unspecified. |
| Delete | Separate delete button vs decrement-to-zero conflicted. |
| Ads | “Weekday mornings and evenings” has no timezone, no definition of morning/evening, and no refresh rule. Item 12 was missing. |
| Price | Item 7 froze price at add-to-cart; item 13 required live catalog prices. |

### Rewritten SRS — cart

#### 1. Fill rules and limits

| ID | Rule |
|---|---|
| 1.1 | At most **5 unique SKUs**. |
| 1.2 | Quantity of one SKU is **1–10**. |
| 1.3 | Sum of all units **≤ 20**. |
| 1.4 | **Priority:** 1.3 wins. Block add/increment that would exceed 20 even if 1.1/1.2 still have room. |

#### 2. Quantity and deletion

| ID | Rule |
|---|---|
| 2.1 | Plus/minus or numeric input. |
| 2.2 | Minimum via controls is **1**. Decrement to 0 is **blocked**. |
| 2.3 | Full removal only via a dedicated **Remove** control. |

#### 3. Validation messages

| ID | Message |
|---|---|
| 3.1 | “You cannot add more than 10 units of the same product.” |
| 3.2 | “The cart can contain at most 5 different products.” |
| 3.3 | “The cart cannot contain more than 20 items in total.” |

#### 4. Display

| ID | Rule |
|---|---|
| 4.1 | Per line: name, thumbnail, unit price, quantity, line total (price × qty). |
| 4.2 | **Totals** block: sum of units and **amount payable for the whole cart**. |

#### 5. Pricing

| ID | Rule |
|---|---|
| 5.1 | Cart prices follow the current catalog. |
| 5.2 | Recalculate line and grand totals on the next cart open or refresh. |

#### 6. Marketing slot

| ID | Rule |
|---|---|
| 6.1 | Dedicated ad region. |
| 6.2 | Schedule and targeting live in an **ads microservice**; the cart only renders the payload. |

### Stakeholder questions

**Product**

1. **Limits.** What business goal does a hard 20-unit cap serve? It may cut average order value for family baskets. Would a **max order amount** be a better control?
2. **Price policy.** Loyalty (freeze price until checkout) vs revenue (always catalog price). How does a last-second price change affect conversion?
3. **Ads.** Why only “morning/evening”? Timezone-aware slots raise time-to-market. Continuous delivery with CTR/personalization may be enough.
4. **Empty cart.** Should the empty state show recommendations?

**System**

5. Where is the guest cart stored, and what is its TTL?
6. Live catalog recalc: expected load? Cache of current prices vs hit the catalog DB on every cart open?
7. Stock sync: if the user holds 10 units and warehouse has 1, what should the cart do?

---

## 2. Partner stores REST API

Read-only list of partner stores with the next delivery window for the shopper’s location.

| | |
|---|---|
| Method | `GET` |
| Path | `/api/v1/partners/stores` |
| Query | `lat`, `lon` (required for ETA) |
| Auth | `Authorization: Bearer <ACCESS_TOKEN>` |

```http
GET /api/v1/partners/stores?lat=56.8389&lon=60.6057 HTTP/1.1
Host: api.marketplace.example
Authorization: Bearer <ACCESS_TOKEN>
```

**200 OK**

```json
{
  "data": {
    "stores": [
      {
        "id": 101,
        "name": "METRO",
        "logo_url": "https://cdn.marketplace.example/partners/metro.png",
        "delivery": {
          "title": "Next delivery",
          "time_text": "today 21:00–23:00",
          "is_express": false
        },
        "external_link": "https://partners.example/metro/12345"
      },
      {
        "id": 102,
        "name": "Auchan",
        "logo_url": "https://cdn.marketplace.example/partners/auchan.png",
        "delivery": {
          "title": "Next delivery",
          "time_text": "today 18:00–20:00",
          "is_express": false
        },
        "external_link": "https://partners.example/auchan/12345"
      },
      {
        "id": 103,
        "name": "VkusVill",
        "logo_url": "https://cdn.marketplace.example/partners/vkusvill.png",
        "delivery": {
          "title": "Express delivery",
          "time_text": "in 20–60 minutes",
          "is_express": true
        },
        "external_link": "https://partners.example/vkusvill/12345"
      },
      {
        "id": 104,
        "name": "Victoria",
        "logo_url": "https://cdn.marketplace.example/partners/victoria.png",
        "delivery": {
          "title": "Next delivery",
          "time_text": "today 17:00–19:00",
          "is_express": false
        },
        "external_link": "https://partners.example/victoria/12345"
      }
    ]
  }
}
```

| Design choice | Reason |
|---|---|
| `external_link` | Card click opens WebView/browser; backend owns partner URLs |
| `delivery.title` vs `time_text` | Different typography on the mock (title vs ETA) |
| `is_express` | Client can style express ETAs without parsing free text |
| `lat` / `lon` | Without geolocation the backend cannot compute “today 18:00–20:00” |

---

## 3. Push notification system (C4)

Transactional and marketing pushes (order status, delivery, promotions) go through a dedicated notification bounded context, not through the cart or storefront API.

![C4 — push notifications](./assets/c4-push-notifications.jpg)

Typical split:

- **Context:** clients, merchants, and operators talk to the marketplace; the marketplace talks to a push provider (APNs / FCM) and to an identity/device registry.
- **Containers:** API that accepts “send notification” commands, a worker that fans out to providers, a store of device tokens and templates, and the mobile/web clients that register tokens.

This keeps delivery SLA and token lifecycle out of the cart service and lets ads/cart UIs stay render-only for marketing content (see SRS 6.2).
