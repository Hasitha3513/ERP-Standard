# බැංකු ගෙවීමක් තහවුරු නොවුණොත්?

[V2 index](README.md) · [Source to pay](75-Source-to-pay.md) · [Payment batches](../Treasury/Payment-batches.md) · [Bank reconciliation](../Treasury/Bank-reconciliation.md)

**ප්‍රශ්නය** — සැපයුම්කරුට රු. 3,000ක් යැව්වා. බැංකුවෙන් පිළිතුර ආවේ නැහැ. නැවත එවන්න බොත්තම එබුවොත් දෙවරක් ගෙවෙයිද?

**තීරණය** — මුල් ගෙවීම් අංකය අනුව ප්‍රතිඵලය සොයන්න. බැංකුවෙන් පිළිතුරක් නොලැබීම ගනුදෙනුව අසාර්ථක වූ බවට සාක්ෂියක් නොවේ.

## 1 · Starting evidence

Use the [trading example](../Resources/Trading-Example.md). PO-01 requested ten units at 600, GRN-01 accepted eight and BILL-01 was corrected to 4,800. The approved partial payment PAY-01 is 3,000. No previous settlement, withholding or advance applies. This example clears the supplier balance on confirmed payment. Review other clearing policies separately.

## 2 · Activity and decision authority

```mermaid
flowchart TD
    A["AP officer selects BILL-01"] --> B{"Accepted amount covers 3000?"}
    B -->|No| C["Hold excess and review matches"]
    B -->|Yes| D["Independent releaser checks beneficiary and revision"]
    D --> E{"Approved revision still current?"}
    E -->|No| F["Invalidate approval and resubmit"]
    E -->|Yes| G["Reserve 3000 and transmit PAY-01"]
    G --> H{"Authoritative result"}
    H -->|Unknown| I["Show pending amount and query PAY-01"]
    I --> J{"Definitive evidence?"}
    J -->|No| K["Keep hold and assign treasury review"]
    J -->|Yes| H
    H -->|Failed| L["Release hold and review retry eligibility"]
    H -->|Confirmed| M["Apply 3000 once and match statement"]
    M --> N(["Balance due 1800"])
```

## 3 · State transitions

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Approved: Independent review
    Approved --> Draft: Material change
    Approved --> Submitted: Reserve amount
    Submitted --> Unknown: Timeout
    Unknown --> Unknown: No conclusive evidence
    Submitted --> Failed: Definitive refusal
    Unknown --> Failed: Confirmed failure
    Unknown --> Confirmed: Verified success
    Submitted --> Confirmed: Verified success
    Failed --> [*]: Release reservation
    Confirmed --> Reconciled: Match bank statement
    Reconciled --> [*]
```

A confirmed transfer later returned by the bank requires a separate linked return and balance adjustment. Never erase the earlier success. A retry after definitive failure has a distinct attempt reference linked to the original obligation and must obey the bank's retry policy.

## 4 · Sequence including a lost acknowledgement

```mermaid
sequenceDiagram
    actor Maker as AP officer
    actor Reviewer as Payment releaser
    participant T as Treasury
    participant B as Bank
    participant A as Accounts
    Maker->>T: Propose PAY-01 for BILL-01
    Reviewer->>T: Approve amount and verified beneficiary
    T->>T: Reserve 3000 and record instruction
    T->>B: Submit PAY-01
    Note over T,B: Bank may accept even if the reply is lost
    T-->>Maker: Unknown status and original reference
    T->>B: Request PAY-01 outcome
    alt Verified success
        B-->>T: Confirmation with bank reference
        T->>A: Apply settlement for PAY-01
        A-->>T: Balance 1800
        B-->>T: Duplicate confirmation
        T->>T: Recognize previous outcome
    else Verified failure
        B-->>T: Definitive rejection
        T-->>Reviewer: Release hold and review cause
    else Still unknown
        T-->>Reviewer: Keep reservation and investigate
    end
```

## 5 · Data flow from evidence to ledger

```mermaid
flowchart LR
    AP["AP officer"] -->|Bill and requested amount| P1(["1 Validate proposal"])
    D1[("Open payables")] -->|Approved bill and balance| P1
    P1 -->|Eligible amount| P2(["2 Authorize payment"])
    R["Independent releaser"] -->|Decision and beneficiary revision| P2
    P2 -->|Instruction and hold| D2[("Payment register")]
    D2 -->|Approved reference| P3(["3 Send and reconcile"])
    P3 -->|Transfer or enquiry| B["Bank"]
    B -->|Confirmation or statement| P3
    P3 -->|Status and evidence| D2
    P3 -->|Confirmed settlement| P4(["4 Allocate once"])
    P4 -->|Allocation| D1
    P4 -->|Balanced posting| D3[("Ledger")]
    P3 -->|Unknown references| R
```

## 6 · Review totals

| Observation | Open payable | Pending reservation | Available for another payment |
|---|---:|---:|---:|
| Before submission | 4,800 | 0 | 4,800 |
| PAY-01 submitted or unknown | 4,800 | 3,000 | 1,800 |
| Confirmed and applied | 1,800 | 0 | 1,800 |
| Duplicate success after confirmation | 1,800 | 0 | 1,800 |
| Alternative outcome if definitively rejected before settlement | 4,800 | 0 | 4,800 |

**Rehearsal.** Stop after the timeout. Ask the cashier what is safe to pay, Accounts what the supplier is owed and Treasury what evidence is missing. Each answer must agree with the same row. Then replay the success message and verify one payment, one allocation and one accounting effect.
