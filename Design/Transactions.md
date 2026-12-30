# End-to-end test cases

Use synthetic records within one company. Example amounts are LKR, with tax and FX omitted to isolate reconciliation. Repeat with the company's approved tax and currency fixtures.

## T01 · Purchase through payment

1. Buyer orders 10 units at 600. Warehouse accepts 8 and records 2 outstanding. Inventory increases by 4,800. Credit goods received but not invoiced (GRNI).
2. Supplier bills all 10. In this example hold the entire invoice pending a corrected bill. Do not recognize another receipt. Correct to 8 and match order, acceptance and bill. Debit GRNI and credit accounts payable 4,800.
3. Pay 3,000 after independent approval. Debit payable and credit bank. Outstanding supplier balance is 1,800. Confirm the statement match. Leave the final two units open or explicitly cancel them.
4. For services substitute signed service acceptance and the appropriate expense or asset account. For returns link the supplier credit, inventory issue and any refund to the original lines.

## T02 · Sale through return

Use the eight units from T01. Assume transfer on accepted delivery, no separate performance obligations and no other stock.

| Step | Stock | Financial effect |
|---|---|---|
| Order 5 at 1,000 and reserve | 8 on hand, 3 free | No journal |
| Load 5, deliver 4, return 1 to dispatch | 4 owned, 1 still reserved | Debit cost of sales 2,400, credit inventory 2,400 |
| Invoice accepted 4 | 4 owned | Debit receivable 4,000, credit revenue 4,000 |
| Collect and deposit 3,000 | Unchanged | Debit cash in transit then transfer to bank, credit receivable once |
| Accept 1 sale return for resale and credit it | 5 owned | Debit returns 1,000, credit receivable 1,000. Debit inventory 600, credit cost of sales 600 |

Close or fulfil the remaining order line. Final receivable is zero, inventory 3,000, net sales 3,000 and cost of sales 1,800. Replay delivery and payment events and verify unchanged balances. Damaged returns go to inspection before release.

## T03 · Hire through exit

HR signs the contract, assigns a roster and grants self-service. Supervisor approves time. Payroll freezes pay inputs and rules. Finance reconciles authorized net pay to the bank batch and tracks liabilities separately. On resignation stop future roster assignments, recover assets, settle approved dues, revoke access and preserve restricted records per retention policy.

## T04 · Plan through production

Demand is 10 finished items. BOM needs 2 components per item. With 12 free components and no safety stock, suggest buying 8. Consume 20 at 100 plus 500 applied conversion cost. If 10 good units and no scrap, transfer 2,500 from work in progress to finished stock. Reject an unbalanced close. Test rejects, rework and yield variance separately.

## T05 · Transfer between sites

Dispatch 12 units. Source decreases 12 and in-transit increases 12. Destination accepts 11. Leave 1 in transit until investigated and resolved through authorized loss or later receipt. Same-company movements preserve total owned quantity before loss. Cross-company transfers need separate reciprocal documents and reconciliation.

## T06 · Service contract to cash

An accepted milestone of 100,000 with contractual retention of 5,000 leaves 95,000 currently collectible under this example. Track the 5,000 separately with release criteria. Reconcile certification, invoicing and revenue recognition independently. Close only after release, dispute or authorized adjustment.

Process grouping draws on the [Microsoft business process catalog](https://learn.microsoft.com/en-us/dynamics365/guidance/business-processes/overview). These are project scenarios, not certification criteria.
