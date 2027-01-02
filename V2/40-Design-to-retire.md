# UC-40 · Design to retire

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Design engineer |
| Required evidence | Revised drawing and change date. Read the authorized revision of released revisions. |
| Decision | All affected items have a disposition? |
| On success | Release revision and retire old offer. Deliver **approved revision and exception list** to Production planning. |
| On exception | Block release and list unresolved jobs. Route to Change board. |
| Completion evidence | Engineering changes linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Design engineer"] --> U(["Design to retire"])
    R["Change board"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Release revision and retire old offer"])
    W --> D["Production planning"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M34.02 · Design revisions](../Product-Lifecycle/Design-revisions.md) — Product-Lifecycle
2. [M34.03 · Engineering change control](../Product-Lifecycle/Engineering-change-control.md) — Product-Lifecycle
3. [M26.02 · Bills of materials](../Manufacturing/Bills-of-materials.md) — Manufacturing
4. [M26.04 · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md) — Manufacturing
5. [M27.02 · Inspections](../Quality/Inspections.md) — Quality
6. [M34.04 · Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md) — Product-Lifecycle
7. [M29.01 · Contracts and warranty](../Service/Contracts-and-warranty.md) — Service

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Revised drawing and change date"]
    A --> B["Impact analysis"]
    B --> G{"All affected items have a disposition?"}
    G -->|Yes| S["Release revision and retire old offer"]
    G -->|No| H["Block release and list unresolved jobs"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Approved revision and exception list"])
```

## ALG-40 · Decision algorithm

1. Trace affected variants through bills of materials, open orders, supplier commitments and warranty units. Use a visited set and flag a cycle on the current path.
2. For each affected object record continue, rework, scrap or replace. Compare distinct affected IDs with resolved IDs rather than raw counts.
3. Require non-overlapping applicable revisions and preserve the selected revision on released jobs. End new orders separately from service support.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Design engineer
    participant Owner as Engineering
    participant Verify as Impact analysis
    participant Next as Production planning
    User->>Owner: Revised drawing and change date
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt All affected items have a disposition
        Owner->>Owner: Release revision and retire old offer
        Owner->>Next: Approved revision and exception list
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Block release and list unresolved jobs
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Design engineer"] -->|"Revised drawing and change date"| P1(["1.0 Impact analysis"])
    S1[("D1 · Released revisions")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Engineering"])
    P1 -->|"Exceptions"| R["Change board"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Engineering changes")]
    P2 -->|"Approved revision and exception list"| X["Production planning"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **40-A · Worked outcome.** Ten affected jobs need ten distinct outcomes. Eight continue and two require rework. A duplicated outcome for job nine cannot replace a decision on job ten.
- **40-B · Exception.** If a release is withdrawn, issue a superseding decision. Recheck new jobs already created under the withdrawn revision.
- **40-C · Isolation.** Repeat with the same reference in another tenant. Neither the original engineering changes nor its totals may appear in that tenant.
- **40-D · Retry.** Redeliver the confirmed result to Production planning. Match the original operation reference and verify that no business effect repeats.
