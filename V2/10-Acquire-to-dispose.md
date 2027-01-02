# UC-10 · Acquire to dispose

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Asset custodian |
| Required evidence | Disposal request and tag. Read the authorized revision of asset register. |
| Decision | Custody cleared and books current? |
| On success | Retire component and record proceeds. Deliver **disposal journal** to Accounts. |
| On exception | Hold for missing tag or open rental. Route to Controller. |
| Completion evidence | Disposal register linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Asset custodian"] --> U(["Acquire to dispose"])
    R["Controller"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Retire component and record proceeds"])
    W --> D["Accounts"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M21.05 · Purchase orders](../Procurement/Purchase-orders.md) — Procurement
2. [M21.06 · Goods receipts](../Procurement/Goods-receipts.md) — Procurement
3. [M12.01 · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md) — Assets
4. [M12.02 · Depreciation books](../Assets/Depreciation-books.md) — Assets
5. [M12.03 · Custody and verification](../Assets/Custody-and-verification.md) — Assets
6. [M25.04 · Work orders and spares](../Maintenance/Work-orders-and-spares.md) — Maintenance
7. [M12.05 · Impairment and disposal](../Assets/Impairment-and-disposal.md) — Assets
8. [M08.02 · Journals and reversals](../Accounts/Journals-and-reversals.md) — Accounts

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Disposal request and tag"]
    A --> B["Asset books"]
    B --> G{"Custody cleared and books current?"}
    G -->|Yes| S["Retire component and record proceeds"]
    G -->|No| H["Hold for missing tag or open rental"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Disposal journal"])
```

## ALG-10 · Decision algorithm

1. Verify the capitalized component and acquisition sources. Separate replacement components from the parent asset.
2. For each applicable book bring approved charges to the disposal cutoff. Carrying value equals cost plus approved increases less accumulated depreciation and impairments.
3. Subtract carrying value and direct disposal costs from net proceeds. Link the approved gain or loss to the retired tag. Stop later depreciation.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Asset custodian
    participant Owner as Assets
    participant Verify as Asset books
    participant Next as Accounts
    User->>Owner: Disposal request and tag
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Custody cleared and books current
        Owner->>Owner: Retire component and record proceeds
        Owner->>Next: Disposal journal
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Hold for missing tag or open rental
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Asset custodian"] -->|"Disposal request and tag"| P1(["1.0 Asset books"])
    S1[("D1 · Asset register")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Assets"])
    P1 -->|"Exceptions"| R["Controller"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Disposal register")]
    P2 -->|"Disposal journal"| X["Accounts"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **10-A · Worked outcome.** Cost 120000, accumulated depreciation 45000, impairment 5000 and net proceeds 76000 give carrying value 70000 and gain 6000.
- **10-B · Exception.** Reverse an incorrect retirement by linked adjustment in an authorized period. Restore custody only after confirming the asset is actually available.
- **10-C · Isolation.** Repeat with the same reference in another tenant. Neither the original disposal register nor its totals may appear in that tenant.
- **10-D · Retry.** Redeliver the confirmed result to Accounts. Match the original operation reference and verify that no business effect repeats.
