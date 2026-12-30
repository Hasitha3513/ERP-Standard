# Delivery roadmap

[ERP index](../README.md)

## Proposed sequence

| Phase | Working outcome | Exit evidence |
|---|---|---|
| 0 · Discovery | Select first industry, sample companies, registrations, transaction volumes, languages, devices, legacy sources, hosting and recovery budget | Signed workflows, rule owners, representative documents and scope |
| 1 · Foundation | Provision two unrelated tenants, roles, master data, approvals, document storage, logging, entitlements and company settings | Isolation suite and restore rehearsal pass |
| 2 · Trading pilot | Implement one purchase, stock receipt, sale, invoice, return, bank reconciliation and financial close with local tax configuration | T01 and T02 pass, local samples and opening figures approved |
| 3 · People and fleet | HR, attendance, payroll, expenses, dispatch, maintenance and collections | Parallel payroll, trip reconciliation and exit tests pass |
| 4 · Selected industries | Add only required industry workflows, integrations, production, projects, POS or service as relevant | Industry owner accepts exceptions, reports and reconciliations |
| 5 · Wider release | Self-service onboarding, provider billing, support procedures and capacity validation | Pilot sign-off, incident rehearsal and support handover |

Reorder phases around the chosen pilot. Trading is a suggested example. Include security, audit, accessibility, local review and operational tests in every release.

## Migration and cutover

1. Assign a source owner per dataset. Inventory files, map old IDs, dates, encodings, currencies, units and account codes. Preserve source keys. Quarantine duplicates and invalid rows.
2. Load companies and calendars, then chart, parties, products, employees, sites and roles. Import open orders, invoice balances, advances, asset books, stock lots with costs, leave balances and payroll year-to-date where applicable.
3. Reconcile opening trial balance with subledger control totals. Prevent double counting by excluding controls already generated from imported open items. Check bank, stock quantity and value, aged debts, payroll and asset totals per company.
4. Rehearse on a protected copy. Time each step, test rollback, train users by role and obtain business sign-off. Freeze legacy changes, capture final delta and reconcile again.
5. Stop launch on unexplained financial differences, access leakage or failed recovery. Before external transactions resume, rollback can return to the frozen legacy system. After live payments or invoices, pause writes and reconcile external effects before recovery. Never replay payment files blindly.
6. Monitor daily totals, failed jobs and tickets during stabilization. Archive evidence and schedule post-launch review.

## Release test register

Record requirement ID, company, test data, role, expected and actual results, evidence, owner and retest status. Include every module's Mxx-01 scenario where enabled and each relevant [cross-module test](../Design/Transactions.md).

| ID | Test | Expected result |
|---|---|---|
| I01 | Two tenants share invoice 001. Switch tenant and request previous invoice via UI, API, search, report and attachment | No foreign details or counts |
| I02 | Reuse one worker and database connection across tenants, then run without context | Correct scope on reuse, missing context denied |
| I03 | Disable membership while an export is queued | No delivery or later download |
| I04 | Approver submits own claim through delegated role | Independent approval still required |
| I05 | Two checkouts compete for last item | One succeeds under strict online stock policy |
| I06 | Simulate timeout immediately after bank acceptance | Inquiry and reconciliation prevent second payment |
| I07 | Restore one tenant into staging | Balances and files match, unrelated records absent from export |
| I08 | Print Sinhala and Tamil names and round-trip CSV | No corrupted glyphs or lost identifiers |
| I09 | Disable optional fleet module | Authorized manual dispatch works and fleet endpoints are denied |
| I10 | Submit a journal into locked month | Posting blocked and attempt logged |
