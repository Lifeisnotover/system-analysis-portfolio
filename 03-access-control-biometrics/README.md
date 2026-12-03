# Access Control with Cloud Biometrics

**Case study:** high-availability physical access control. Face recognition moves from the terminal to a cloud service, with a **3-tier fallback** so the gate still works when the internet or the API is down.

## Architecture

Terminals no longer run recognition locally as the primary path. They send an image to the site API. The API calls an external face-recognition service, then applies access rights from the database.

![C4 Context and Container](./assets/c4-access-control.jpg)

| Component | Role |
|---|---|
| Terminal App | Capture face, open/deny turnstile, offline allow-list |
| API Application | Orchestrate recognition, rights check, decision |
| Database | Employees, access levels, logs, integration settings |
| Admin SPA | Journals, health, API key / timeout |
| Cloud recognition | Match + confidence |

### Payloads

**Bootstrap of the integration:** API key / OAuth (`<API_KEY>`), service URL, tenant ID, employee list (internal ID, name, photo or biometric template, access level). Settings persist in the database.

**Each recognition call:** face image, terminal ID, timestamp, tenant ID, unique request ID — enough for tenant isolation, tracing, and audit.

**Cloud responses:** Match Found (`person_id`, confidence), Person Not Found, Low Image Quality, Multiple Matches, Timeout / Service Unavailable. The **API** makes the final grant/deny decision.

## 3-tier fallback

| Tier | Condition | Decision source |
|---|---|---|
| **1 — Normal** | API up, cloud answers | Cloud match + DB access rights |
| **2 — Cloud down** | Timeout / 5xx from cloud | Server DB lookup of the employee |
| **3 — Site down** | No API response, or DB also down | Encrypted **terminal local storage** (allow-list) |

The checkpoint stays usable without internet. Local storage is encrypted; a miss still denies access.

PlantUML: [diagrams/employee-access.puml](./diagrams/employee-access.puml) · rendered: ![Employee sequence](./assets/seq-employee.png)

## Administrator UI

PlantUML: [diagrams/admin-workflow.puml](./diagrams/admin-workflow.puml) · rendered: ![Admin sequence](./assets/seq-admin.png)

### Event journal

| Field | Purpose |
|---|---|
| Result | Access Granted / Denied |
| Confidence | Quality of the cloud match |
| Decision source | Cloud / Server DB (fallback) / Terminal Local Mode |
| Cloud latency | SLA and timeout tuning |
| Error code | Low quality, not found, timeout |

### Integration monitoring

| Metric | Use |
|---|---|
| Cloud status (Online / Offline) | Immediate outage signal |
| Mean response time | SLA vs 1–2 s gate budget |
| Error rate | Quality of captures and tenant config |
| Fallback count | How often Tiers 2–3 fire |
| Last successful sync | Freshness of templates and allow-lists |

Settings: `PUT /integration-settings` (API key, timeout) stored in DB.

## NFRs and security

| NFR | Target |
|---|---|
| Gate continuity | Minimize downtime of the checkpoint |
| Decision latency | **1–2 seconds** per attempt |
| API availability | High; fallbacks cover remaining gaps |
| Scale | More terminals without changing the decision model |
| Data protection | Biometric and personal data in transit and at rest |

**Risks:** leakage of biometric images to the cloud vendor; compromised API keys; unauthorized access to passage logs; conflict with personal-data law. Mitigations: TLS, tenant-scoped keys (`<API_KEY>`), encrypted local store, audit of decision source, least-privilege admin roles.
