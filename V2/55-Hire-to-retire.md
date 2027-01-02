# UC-55 · Hire to retire

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Payroll officer |
| Required evidence | Approved employment and attendance. Read the authorized revision of frozen pay inputs. |
| Decision | Inputs complete and settlement authorized? |
| On success | Release approved net instructions. Deliver **restricted payment instructions** to Treasury. |
| On exception | Hold affected results for review. Route to Payroll manager. |
| Completion evidence | Pay register linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Payroll officer"] --> U(["Hire to retire"])
    R["Payroll manager"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Release approved net instructions"])
    W --> D["Treasury"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M14.02 · Recruitment](../HR/Recruitment.md) — HR
2. [M14.06 · Contracts and appointments](../HR/Contracts-and-appointments.md) — HR
3. [M14.07 · Onboarding and probation](../HR/Onboarding-and-probation.md) — HR
4. [M02.04 · Role assignments](../Identity/Role-assignments.md) — Identity
5. [M15.03 · Timesheets and corrections](../Attendance/Timesheets-and-corrections.md) — Attendance
6. [M16.06 · Payroll processing](../Payroll/Payroll-processing.md) — Payroll
7. [M16.07 · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md) — Payroll
8. [M10.03 · Payment batches](../Treasury/Payment-batches.md) — Treasury
9. [M14.13 · Offboarding](../HR/Offboarding.md) — HR
10. [M16.08 · Final pay and gratuity](../Payroll/Final-pay-and-gratuity.md) — Payroll

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Approved employment and attendance"]
    A --> B["Time and eligibility"]
    B --> G{"Inputs complete and settlement authorized?"}
    G -->|Yes| S["Release approved net instructions"]
    G -->|No| H["Hold affected results for review"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Restricted payment instructions"])
```

## ALG-55 · Decision algorithm

1. Bind the person to effective employment, pay group, roster and employer. Intersect shifts with employment dates and combine duplicate punch intervals before removing approved unpaid breaks.
2. Calculate cash earnings, noncash bases and employer costs separately. Select reviewed local rule versions. Net cash equals approved cash earnings less employee deductions and recoveries.
3. Reconcile each released instruction against settlement status. At exit revoke access on time, evaluate final benefits and preserve only the authorized employment history.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Payroll officer
    participant Owner as Payroll
    participant Verify as Time and eligibility
    participant Next as Treasury
    User->>Owner: Approved employment and attendance
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt Inputs complete and settlement authorized
        Owner->>Owner: Release approved net instructions
        Owner->>Next: Restricted payment instructions
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Hold affected results for review
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Payroll officer"] -->|"Approved employment and attendance"| P1(["1.0 Time and eligibility"])
    S1[("D1 · Frozen pay inputs")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Payroll"])
    P1 -->|"Exceptions"| R["Payroll manager"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Pay register")]
    P2 -->|"Restricted payment instructions"| X["Treasury"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **55-A · Worked outcome.** 22:00 to 06:00 less 30 unpaid minutes gives 450 worked minutes. With synthetic cash earnings 100000 and deductions 9000, net is 91000. Employer costs of 12000 do not reduce net.
- **55-B · Exception.** Hold an unknown bank outcome and enquire by original reference. Retry only confirmed failures. Retroactive corrections use a new delta run.
- **55-C · Isolation.** Repeat with the same reference in another tenant. Neither the original pay register nor its totals may appear in that tenant.
- **55-D · Retry.** Redeliver the confirmed result to Treasury. Match the original operation reference and verify that no business effect repeats.
