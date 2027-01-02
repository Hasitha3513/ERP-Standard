# UC-X1 · Offline checkout to till close

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Cashier |
| Required evidence | Device sale key and tenders. Read the authorized revision of offline receipts. |
| Decision | Device key unique and tenders balanced? |
| On success | Post sale and acknowledge device. Deliver **accepted receipt and cash movement** to Cashbook. |
| On exception | Compare previous receipt or queue conflict. Route to Store manager. |
| Completion evidence | Register ledger linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Cashier"] --> U(["Offline checkout to till close"])
    R["Store manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Post sale and acknowledge device"])
    W --> D["Cashbook"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M19.01 · Register shifts](../POS/Register-shifts.md) — POS
2. [M19.02 · Scanning and checkout](../POS/Scanning-and-checkout.md) — POS
3. [M19.04 · Split tenders and vouchers](../POS/Split-tenders-and-vouchers.md) — POS
4. [M19.06 · Offline synchronization](../POS/Offline-synchronization.md) — POS
5. [M19.05 · Refunds and voids](../POS/Refunds-and-voids.md) — POS
6. [M22.02 · Stock ledger](../Inventory/Stock-ledger.md) — Inventory
7. [M10.02 · Cashbooks and petty cash](../Treasury/Cashbooks-and-petty-cash.md) — Treasury

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Device sale key and tenders"]
    A --> B["Receipt reconciliation"]
    B --> G{"Device key unique and tenders balanced?"}
    G -->|Yes| S["Post sale and acknowledge device"]
    G -->|No| H["Compare previous receipt or queue conflict"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Accepted receipt and cash movement"])
```

## ALG-X1 · Decision algorithm

1. Namespace the device sequence by tenant, company and register installation. Look up the stable key before applying stock or payment effects.
2. For a repeated key with identical content return the original result. For changed content quarantine the conflict. For a new key require confirmed tenders less change to equal the amount due.
3. Post local business effects together and retain the receipt acknowledgement. At shift close count opening cash plus cash receipts less refunds, drops and payouts. Keep card settlements separate.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Cashier
    participant Owner as POS sync
    participant Verify as Receipt reconciliation
    participant Next as Cashbook
    User->>Owner: Device sale key and tenders
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Device key unique and tenders balanced
        Owner->>Owner: Post sale and acknowledge device
        Owner->>Next: Accepted receipt and cash movement
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Compare previous receipt or queue conflict
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Cashier"] -->|"Device sale key and tenders"| P1(["1.0 Receipt reconciliation"])
    S1[("D1 · Offline receipts")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 POS sync"])
    P1 -->|"Exceptions"| R["Store manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Register ledger")]
    P2 -->|"Accepted receipt and cash movement"| X["Cashbook"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **X1-A · Worked outcome.** A sale of 2500 is settled with 1500 card and 1200 cash less 200 change. Cash increases by 1000. Three retries leave one receipt and one stock issue.
- **X1-B · Exception.** A disconnected till cannot guarantee global stock availability. Flag oversells for the store manager and reconcile unsynced receipts before final signoff.
- **X1-C · Isolation.** Repeat with the same reference in another tenant. Neither the original register ledger nor its totals may appear in that tenant.
- **X1-D · Retry.** Redeliver the confirmed result to Cashbook. Match the original operation reference and verify that no business effect repeats.
