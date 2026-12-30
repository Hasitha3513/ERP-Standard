# Who owns each business fact?

[Reference library](README.md) · [Worked transaction](Trading-Example.md)

Use this table when two teams both want to edit the same number. The owner confirms the underlying event. Consumers use the evidence and raise discrepancies with the owner.

| Fact | Owner | Consumer | Correction path |
|---|---|---|---|
| Agreed sales price | Sales | POS, invoice preparation | Approved revision for future work, linked adjustment for issued bills |
| Physical receipt | Receiving team | Procurement, Inventory | Recount and linked correction using supplier note |
| Inspection result | Quality | Warehouse, Production | Reinspection with original result preserved |
| Quantity held for orders | Inventory | Sales, online store | Release expired or cancelled holds with source reason |
| Quantity in a bin | Warehouse | Inventory | Authorized bin correction after count |
| Customer acceptance | Transport or assigned service team | Billing | Dispute evidence and corrected confirmation |
| Customer balance | Accounts | Sales, collections | Match receipts and credits, investigate unapplied funds |
| Bank confirmation | Treasury | Accounts, Payroll | Verify bank reference before reissuing an instruction |
| Employment dates | HR | Payroll, Identity | Dated change with impact review |
| Worked minutes | Attendance | Payroll, Projects | Approved correction linked to original shift |
| Net pay | Payroll | Treasury | Revised approved run or separate adjustment |
| Job output | Production | Quality, Inventory | Lot-level correction with reconciliation |
| Approved budget | Budget holder and Finance | Procurement | Controlled transfer or revision |
| Published metric | Named report owner | Management | New definition version with comparative impact |

## If a module is disabled

- Without Transport, name the person confirming dispatch, evidence of receipt and return quantities. Sales may then use that accepted evidence.
- Without Warehouse, a stock controller records site receipts, issues and counts. Do not require a fictitious bin scan.
- Without Payroll, agree a restricted external payroll summary, independent approval and reconciliation to payments. Keep personal information out of the general journal.
- Without a bank integration, distinguish file prepared, file submitted and bank confirmed. Assign an owner to reconcile the statement manually.

## Reversal order

Suppose an accepted delivery has already been invoiced and paid. First identify the original line and which quantity is disputed. Confirm physical return or a price-only concession. Issue an authorized credit against the correct source. Decide whether the credit offsets another invoice or becomes a refund. Reconcile the inventory outcome independently from the payment outcome. A price-only concession does not create a stock receipt.
