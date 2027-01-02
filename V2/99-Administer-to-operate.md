# UC-99 · Administer to operate

[All journeys](README.md) · [Reading the diagrams](Model-Guide.md) · [Shared controls](Controls.md)

## Use case

| Element | Business agreement |
|---|---|
| Initiator of the decision | Tenant owner |
| Required evidence | Verified invitation and requested scope. Read the authorized revision of memberships and entitlements. |
| Decision | All scope and duty checks pass? |
| On success | Activate restricted workspace access. Deliver **approved grant and expiry** to Workspace access. |
| On exception | Deny request and record reason. Route to Access reviewer. |
| Completion evidence | Access decisions linked to the original request and its outcome. |

```mermaid
flowchart LR
    A["Tenant owner"] --> U(["Administer to operate"])
    R["Access reviewer"] --> V(["Review exceptions"])
    U -.->|exception| V
    U --> W(["Activate restricted workspace access"])
    W --> D["Workspace access"]
```

## End-to-end route

The links follow the business journey. The diagrams below expand the decision where the result can change. Use the linked module workflows for the steps before and after that decision.

1. [M01.01 · Tenant provisioning](../Platform/Tenant-provisioning.md) — Platform
2. [M07.01 · Plans and subscriptions](../Billing/Plans-and-subscriptions.md) — Billing
3. [M01.02 · Module entitlements](../Platform/Module-entitlements.md) — Platform
4. [M02.02 · Memberships](../Identity/Memberships.md) — Identity
5. [M02.04 · Role assignments](../Identity/Role-assignments.md) — Identity
6. [M31.06 · Audit trail and evidence](../Compliance/Audit-trail-and-evidence.md) — Compliance
7. [M01.04 · Suspension and exit](../Platform/Suspension-and-exit.md) — Platform

## Activity diagram

```mermaid
flowchart TD
    I(["Start"]) --> A["Verified invitation and requested scope"]
    A --> B["Identity policy"]
    B --> G{"All scope and duty checks pass?"}
    G -->|Yes| S["Activate restricted workspace access"]
    G -->|No| H["Deny request and record reason"]
    H --> Q{"New evidence or decision?"}
    Q -->|Yes| B
    Q -->|No| P(["Pending review"])
    S --> E(["Approved grant and expiry"])
```

## ALG-99 · Decision algorithm

1. Provision the workspace in resumable steps and verify owner identity. Resolve one explicit tenant context with current membership and enabled module.
2. Intersect company, branch, record, action and field grants. Deny missing context, expired grants and conflicting duties. Repeat authorization at background execution and download.
3. Record masked decisions. On suspension stop prohibited work and retain permitted exit access. On departure revoke sessions, integrations and delegated rights before archival.

## Sequence diagram

```mermaid
sequenceDiagram
    actor User as Tenant owner
    participant Owner as Tenant administration
    participant Verify as Identity policy
    participant Next as Workspace access
    User->>Owner: Verified invitation and requested scope
    Owner->>Verify: Check scoped source revision
    Verify-->>Owner: Eligibility and evidence
    alt All scope and duty checks pass
        Owner->>Owner: Activate restricted workspace access
        Owner->>Next: Approved grant and expiry
        Next-->>Owner: Accepted reference or prior result
        Owner-->>User: Confirm recorded outcome
    else Missing or conflicting evidence
        Owner-->>User: Deny request and record reason
    end
```

## Data-flow diagram

```mermaid
flowchart LR
    A["Tenant owner"] -->|"Verified invitation and requested scope"| P1(["1.0 Identity policy"])
    S1[("D1 · Memberships and entitlements")] -->|"Scoped inputs"| P1
    P1 -->|"Validated facts"| P2(["2.0 Tenant administration"])
    P1 -->|"Exceptions"| R["Access reviewer"]
    R -->|"Review evidence"| P1
    P2 -->|"Decision and revision"| S2[("D2 · Access decisions")]
    P2 -->|"Approved grant and expiry"| X["Workspace access"]
```

D1 and D2 are logical views. Follow the route links for the owning records, fields and permissions. Only authorized evidence crosses each boundary.

## Acceptance and recovery

- **99-A · Worked outcome.** A user is authorized for Colombo and has temporary Galle access. After expiry, queued Galle exports are denied while authorized Colombo reads remain available.
- **99-B · Exception.** Two tenants both have invoice 001. A stale link must disclose no other tenant information and must not be fulfilled from another tenant cache.
- **99-C · Isolation.** Repeat with the same reference in another tenant. Neither the original access decisions nor its totals may appear in that tenant.
- **99-D · Retry.** Redeliver the confirmed result to Workspace access. Match the original operation reference and verify that no business effect repeats.
