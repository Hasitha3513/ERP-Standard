# UC-20 · Case to resolution

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Service agent |
| Required evidence | Customer complaint and contract. Read the authorized revision of ticket events. |
| Decision | Response within the agreed window? |
| On success | Resolve case and request acknowledgement. Deliver **resolution and elapsed minutes** to Customer care. |
| On exception | Escalate breach and assign recovery. Route to Service lead. |
| Completion evidence | Case history linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Service agent"] --> U(["Case to resolution"])
    R["Service lead"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Resolve case and request acknowledgement"])
    W --> D["Customer care"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M37.02 · Customer self-service](../Portals/Customer-self-service.md) — Portals
2. [M29.02 · Tickets and SLAs](../Service/Tickets-and-SLAs.md) — Service
3. [M29.05 · Complaints and knowledge articles](../Service/Complaints-and-knowledge-articles.md) — Service
4. [M27.03 · Nonconformance and CAPA](../Quality/Nonconformance-and-CAPA.md) — Quality
5. [M06.03 · Dispatch and receipts](../Notifications/Dispatch-and-receipts.md) — Notifications

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Customer complaint and contract"]
    A --> B["SLA calendar"]
    B --> G{"Response within the agreed window?"}
    G -->|Yes| S["Resolve case and request acknowledgement"]
    G -->|No| H["Escalate breach and assign recovery"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Resolution and elapsed minutes"])
```

## ALG-20 · Decision algorithm

1. Verify claimant and entitlement. Start the response clock at receipt, preserving original time when reassigned.
2. Intersect the open interval with staffed hours. Merge overlapping authorized pauses before subtracting only their intersection with staffed time.
3. Compare eligible minutes to the target. Escalate late responses even when the issue itself is resolved. Confirm remedy and publish only sanitized learning.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Service agent
    participant Owner as Case desk
    participant Verify as SLA calendar
    participant Next as Customer care
    User->>Owner: Customer complaint and contract
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Response within the agreed window
        Owner->>Owner: Resolve case and request acknowledgement
        Owner->>Next: Resolution and elapsed minutes
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Escalate breach and assign recovery
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Service agent"] -->|"Customer complaint and contract"| P1(["1.0 SLA calendar"])
    S1[("D1 · Ticket events")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Case desk"])
    P1 -->|"Exceptions"| R["Service lead"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Case history")]
    P2 -->|"Resolution and elapsed minutes"| X["Customer care"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **20-A · Worked outcome.** For 09 to 17 service, a 16:30 ticket answered at 10:00 next working day has 90 staffed minutes. A valid 15-minute pause leaves 75, exceeding a 60-minute target by 15.
- **20-B · Exception.** Reopen a disputed remedy with its own follow-up clock. Preserve the original breach and first response.
- **20-C · Isolation.** Repeat with the same reference in another tenant. Neither the original case history nor its totals may appear in that tenant.
- **20-D · Retry.** Redeliver the confirmed result to Customer care. Match the original operation reference and verify that no business effect repeats.
