# UC-30 · Concept to market

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Product analyst |
| Required evidence | Pilot results and price proposal. Read the authorized revision of concept trials. |
| Decision | Margin and mandatory gates pass? |
| On success | Publish approved SKU and launch window. Deliver **released offer and effective date** to Sales channels. |
| On exception | Retain draft and assign failed gates. Route to Launch manager. |
| Completion evidence | Launch decisions linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Product analyst"] --> U(["Concept to market"])
    R["Launch manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Publish approved SKU and launch window"])
    W --> D["Sales channels"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M39.02 · Investment proposals](../Strategy/Investment-proposals.md) — Strategy
2. [M34.01 · Concept and feasibility](../Product-Lifecycle/Concept-and-feasibility.md) — Product-Lifecycle
3. [M34.02 · Design revisions](../Product-Lifecycle/Design-revisions.md) — Product-Lifecycle
4. [M27.01 · Specifications and sampling](../Quality/Specifications-and-sampling.md) — Quality
5. [M03.04 · Products and variants](../Master-Data/Products-and-variants.md) — Master-Data
6. [M34.04 · Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md) — Product-Lifecycle
7. [M20.01 · Online catalogue](../E-Commerce/Online-catalogue.md) — E-Commerce

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Pilot results and price proposal"]
    A --> B["Launch review"]
    B --> G{"Margin and mandatory gates pass?"}
    G -->|Yes| S["Publish approved SKU and launch window"]
    G -->|No| H["Retain draft and assign failed gates"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Released offer and effective date"])
```

## ALG-30 · Decision algorithm

1. Define unit, price basis and launch cohort. Compare prototype cost and sales price in the same currency excluding pass-through taxes.
2. For positive price calculate gross margin as (price minus cost) divided by price. A missing cost or zero denominator requires review.
3. Check all mandatory quality, supply and channel readiness decisions independently. Publish only approved variants and dates. Track actual margin after release.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Product analyst
    participant Owner as Product lifecycle
    participant Verify as Launch review
    participant Next as Sales channels
    User->>Owner: Pilot results and price proposal
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Margin and mandatory gates pass
        Owner->>Owner: Publish approved SKU and launch window
        Owner->>Next: Released offer and effective date
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Retain draft and assign failed gates
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Product analyst"] -->|"Pilot results and price proposal"| P1(["1.0 Launch review"])
    S1[("D1 · Concept trials")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Product lifecycle"])
    P1 -->|"Exceptions"| R["Launch manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Launch decisions")]
    P2 -->|"Released offer and effective date"| X["Sales channels"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **30-A · Worked outcome.** A price of 1500 and cost of 1050 give 30 percent. A 25 percent threshold passes but an unsigned quality test still blocks release.
- **30-B · Exception.** Withdraw a faulty listing across channels while preserving order snapshots. Review accepted orders before changing promises.
- **30-C · Isolation.** Repeat with the same reference in another tenant. Neither the original launch decisions nor its totals may appear in that tenant.
- **30-D · Retry.** Redeliver the confirmed result to Sales channels. Match the original operation reference and verify that no business effect repeats.
