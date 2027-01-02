# M05 · Files and records

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Records officer / document owner

**Practical example** — [Issued copies](Field-Guide.md)

## Functional scope

Attachments, templates, print layouts, signatures, retention schedules, holds.

## Main workflow

Upload → quarantine → scan → link → publish revision → archive.

## Data and interfaces

- Key business fields include object key, linked record, revision, checksum, classification, hold.
- Coordinate with [Identity](../Identity/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Expiring agreements, quarantined files, holds.

## Acceptance scenario M05-01

A legal hold prevents scheduled deletion even after a tenant requests closure.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M05.01 | [Attachments and versions](Attachments-and-versions.md) | `document`, `file_revision` | Records clerk → Records officer |
| M05.02 | [Print templates](Print-templates.md) | `print_template`, `template_revision` | Template editor → Process owner |
| M05.03 | [Signatures](Signatures.md) | `signature_request`, `signer` | Document owner → Signing officer |
| M05.04 | [Retention and legal holds](Retention-and-legal-holds.md) | `retention_rule`, `legal_hold` | Records officer → Privacy lead |
| M05.05 | [Inbound capture and classification](Inbound-capture-and-classification.md) | `capture_batch`, `captured_value` | Capture operator → Records reviewer |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Documents))
    M05.01 Attachments and versions
    M05.02 Print templates
    M05.03 Signatures
    M05.04 Retention and legal holds
    M05.05 Inbound capture and classification
```

### Related end-to-end journeys

- [X4 · Travel request to reimbursement](../V2/X4-Travel-request-to-reimbursement.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M05.01 · Attachments and versions](Attachments-and-versions.md) | Records clerk → Records officer | Upload to quarantine | Authorize retrieval |
| [UC-M05.02 · Print templates](Print-templates.md) | Template editor → Process owner | Choose layout | Publish |
| [UC-M05.03 · Signatures](Signatures.md) | Document owner → Signing officer | Freeze checksum | Seal signed copy |
| [UC-M05.04 · Retention and legal holds](Retention-and-legal-holds.md) | Records officer → Privacy lead | Classify record | Authorize disposal |
| [UC-M05.05 · Inbound capture and classification](Inbound-capture-and-classification.md) | Capture operator → Records reviewer | Scan incoming file | Correct and route |
