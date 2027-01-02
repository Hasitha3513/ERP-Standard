# I25.01 · Plan activation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm the effective service window. This is step 1 of the telecommunications process **Subscriber usage**.

## Evidence and screen

Present subscriber token, plan revision, entitlement, activation time together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized telecommunications source document and its effective policy.
2. Confirm the effective service window. Open a new plan activation record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Keep network provisioning separate from billing.
4. Pass the accepted revision and unresolved quantities to [Usage mediation](02-Usage-mediation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Service administrator | Capture, correct a draft and submit plan activation evidence | Assigned scope only. Cannot approve own exception |
| Billing controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.01 · Customer service agreements](../../Contract-Billing/Customer-service-agreements.md) | `customer_contract`, `contract_charge` |
| [M33.01 · API clients and scopes](../../Integrations/API-clients-and-scopes.md) | `api_client`, `api_scope` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep network provisioning separate from billing**. Show the unresolved item to the billing controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
