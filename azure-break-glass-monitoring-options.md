# Azure Break Glass Monitoring – Architecture Options

## 1. Objective

Implement reliable email alerting whenever a Microsoft Entra emergency access account is used, while minimizing cost, infrastructure complexity and operational overhead.

Select **one of three mutually exclusive diagnostic destinations**: Log Analytics, Event Hubs or Storage Account.

## 2. Architecture options

```mermaid
flowchart TD
    A[Microsoft Entra ID] --> B[Diagnostic settings]
    B --> C[Option A: Log Analytics]
    B --> D[Option B: Event Hubs]
    B --> E[Option C: Storage Account]
    C --> F[Azure Monitor + Action Group]
    D --> G[Function / Logic App / SIEM]
    E --> H[Function / Logic App / SIEM]
    F --> I[Email alert]
    G --> I
    H --> I
```

Only one diagnostic destination will be implemented. A downstream consumer may require its own storage for checkpointing or processing state; this is not a second Entra diagnostic destination.

## 3. Pros and cons

| Criteria | A. Log Analytics | B. Event Hubs | C. Storage Account |
|---|---|---|---|
| Alerting mechanism | Azure Monitor + Action Group | Function, Logic App or SIEM | Function, Logic App or SIEM |
| Processing model | Scheduled KQL query | Event-driven or connector polling | Scheduled polling |
| Native email alerting | Yes, through Azure Monitor | No | No |
| Custom processing | Not required | Required unless using SIEM | Required unless using SIEM |
| Implementation complexity | Low | Medium | Medium–High |
| Maintenance overhead | Low | Medium | Medium–High |
| Detection latency | Low, subject to ingestion and evaluation | Low, subject to ingestion and consumer | Variable |
| Log retention | Configurable | Up to 7 days (Standard) | Configurable |
| Log investigation | Excellent — KQL | Requires consumer | Requires additional tooling |
| SIEM integration | Supported | Excellent | Connector-dependent |
| Cost at high log volumes | Higher | Relatively low | Relatively low |
| Key advantage | Simplicity and native alerting | Streaming and scalability | Low-cost storage and archival |
| Key disadvantage | Per-GB ingestion cost | Additional processing component | Polling, delayed logs and deduplication |

## 4. Estimated monthly cost

**Assumptions:** West US, 30 GB/month of Entra logs, existing Entra licensing, consumption-based compute, 90-day Blob Storage retention, Standard Event Hubs with one throughput unit (TU), and four Azure Monitor alert rules.

| Architecture | Monthly cost (USD) | Annual cost (USD) |
|---|---:|---:|
| **A. Log Analytics + Azure Monitor** | $85–$105 | $1,020–$1,260 |
| **B1. Event Hubs + Function** | $25–$40 | $300–$480 |
| B2. Event Hubs + Logic App | $30–$75 | $360–$900 |
| B3. Event Hubs + Existing SIEM | $22–$30 + SIEM | $264–$360 + SIEM |
| **C1. Storage + Function** | $3–$15 | $36–$180 |
| C2. Storage + Logic App | $10–$30 | $120–$360 |
| C3. Storage + Existing SIEM | $3–$10 + SIEM | $36–$120 + SIEM |

```mermaid
xychart-beta
    title "Estimated monthly Azure cost (USD)"
    x-axis [A, B1, B2, B3, C1, C2, C3]
    y-axis "USD/month" 0 --> 110
    bar [95, 32.5, 52.5, 26, 9, 20, 6.5]
```

Chart values are midpoints of planning ranges. SIEM licensing and ingestion charges are excluded.

## 5. Impact of log volume

Estimated base cost of each diagnostic destination, excluding downstream processing and alerting.

| Monthly log volume | Log Analytics | Event Hubs (1 TU) | Storage (90-day retention) |
|---|---:|---:|---:|
| 5 GB | $13.80 | $21.90 | $0.31 |
| 15 GB | $41.40 | $21.90 | $0.94 |
| 30 GB | $82.80 | $21.90 | $1.87 |
| 60 GB | $165.60 | $21.90 | $3.74 |
| 150 GB | $414.00 | $21.90 | $9.36 |
| 300 GB | $828.00 | $21.90 | $18.72 |

```mermaid
xychart-beta
    title "Base destination cost vs. monthly log volume"
    x-axis "GB/month" [5, 15, 30, 60, 150, 300]
    y-axis "USD/month" 0 --> 850
    line [13.8, 41.4, 82.8, 165.6, 414, 828]
    line [21.9, 21.9, 21.9, 21.9, 21.9, 21.9]
    line [0.31, 0.94, 1.87, 3.74, 9.36, 18.72]
```

Series order: Log Analytics, Event Hubs, Storage Account.

Planning rates: $2.76/GB Log Analytics ingestion; $0.03/TU-hour Event Hubs (730 hours/month); $0.0208/GB-month Hot LRS Blob Storage at steady-state retention. Assumes sufficient Event Hubs throughput capacity. Storage transactions and Event Hubs ingress charges are excluded from this base-cost table. Diagnostic settings export selected tenant-wide log categories, not only emergency account events.

## 6. Meeting talking points

### Option A — Log Analytics

- Simplest solution and aligned with Microsoft's emergency access monitoring guidance.
- Entirely native Azure alerting with no custom code.
- Provides KQL-based investigation and troubleshooting capabilities.
- Primary concern is the cost of ingesting tenant-wide Entra logs.
- Lowest operational maintenance overhead.

### Option B — Event Hubs

- Best suited for enterprise SIEM integration and event-driven processing.
- Events are persisted internally; a separate Storage account is not required for event retention.
- Supports event replay and multiple independent consumers.
- More predictable base infrastructure costs than Log Analytics, subject to capacity and ingress charges.
- Requires a downstream consumer to inspect events and generate notifications.

### Option C — Storage Account

- Lowest underlying data storage cost.
- Supports long-term audit retention and compatible immutability policies.
- Requires additional processing through a Function, Logic App or SIEM.
- Entra logs can be appended to existing hourly blobs, making BlobCreated triggers alone unreliable.
- Requires polling, deduplication and handling of delayed logs.
- Lower infrastructure costs but higher implementation and maintenance overhead.

## 7. Decision matrix

| Evaluation criteria | Log Analytics | Event Hubs | Storage |
|---|---|---|---|
| Cost efficiency | Fair | Very good | Excellent |
| Simplicity | Excellent | Good | Fair |
| Detection reliability potential | Excellent | Excellent | Good |
| Maintainability | Excellent | Good | Fair |
| Scalability | Very good | Excellent | Very good |
| Long-term archival | Good | Limited | Excellent |
| Native alerting | Excellent | Not supported | Not supported |
| SIEM integration | Good | Excellent | Good |

Ratings are qualitative architecture assessments, not measured benchmarks.

## 8. Recommendation

| Primary objective | Select |
|---|---|
| Simplicity and minimal maintenance | **Log Analytics** |
| Enterprise SIEM integration and streaming | **Event Hubs** |
| Lowest infrastructure cost and long-term archival | **Storage Account** |

For break glass monitoring specifically, recommend **Option A — Log Analytics**, unless the existing enterprise SIEM can consume Entra logs through Event Hubs without requiring custom processing. In that case, **Option B** becomes a strong alternative.

Before finalizing the decision, confirm:

- [ ] Actual daily Entra log volume.
- [ ] Existing SIEM capabilities and licensing.
- [ ] Required notification latency.
- [ ] Log retention requirements.
- [ ] Operational ownership of custom processing components.

**Cost disclaimer:** These are illustrative budgetary estimates using previous planning rates, not verified contractual Azure prices. Engineering labor, private endpoints and additional monitoring costs are excluded. Validate final pricing using the [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/).

### References

- [Microsoft Entra emergency access guidance](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Azure Monitor pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/)
- [Event Hubs pricing](https://azure.microsoft.com/en-us/pricing/details/event-hubs/)
- [Blob Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/)
- [Azure Functions pricing](https://azure.microsoft.com/en-us/pricing/details/functions/)
- [Logic Apps pricing](https://azure.microsoft.com/en-us/pricing/details/logic-apps/)
