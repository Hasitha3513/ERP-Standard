# M05 · Files and records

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
