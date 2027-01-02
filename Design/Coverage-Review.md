# ERP coverage review · Sri Lanka

[ERP index](../README.md) · [Module examples](../Resources/Module-Examples.md) · [Data catalogue](Tables.md) · [Permission directory](Permissions.md)

## පරීක්ෂා කළ විෂය පථය

මුල් Markdown ලේඛන 301ට module හැඳින්වීම් 33ක්, submodule විස්තර 192ක්, ප්‍රායෝගික උදාහරණ 33ක් සහ වෙනත් මාර්ගෝපදේශ හා indexes 43ක් අයත් වුණා. ඒවායේ headings, workflows, roles, table references සහ links සඳහා ස්වයංක්‍රීය පරීක්ෂණ කළා. අඩු coverage හඳුනාගැනීමට process එකක ආරම්භය, අවසන් වීම, අදාළ කණ්ඩායම් සහ exceptions සසඳා බැලුවා.

මුල් modules 33 තුළ අලුත් submodules 40ක් සහ අලුත් modules 6 තුළ submodules 24ක් එක් කළා. පහළ ලැයිස්තුවේ එක් එක් අලුත් විස්තරයට යන්න පුළුවන්. සමාගමට අවශ්‍ය කොටස් පමණක් තෝරන්න. මේ ලේඛන මෘදුකාංග පරීක්ෂණයක හෝ අනුකූලතා සහතිකයක ප්‍රතිඵල නොවේ.

## Reference basis

The [Microsoft business process catalogue](https://learn.microsoft.com/en-us/dynamics365/guidance/business-processes/overview) supplies the process IDs used below. The [APQC Process Classification Framework overview](https://www.apqc.org/process-frameworks) informed the separation of business responsibilities, supporting processes and measures. The suggested module boundaries and features are project decisions. These sources do not mandate this folder layout or every optional module.

## Process cross-check

| Catalogue ID | Existing coverage | Gap addressed and review point |
|---|---|---|
| 10 | [Assets](../Assets/README.md) | Verify missing tags before disposal. Keep rental custody distinct from ownership |
| 20 | [Service](../Service/README.md) | Track complaint resolution and protect customer information in reusable guidance |
| 30 | [CRM](../CRM/README.md) | [Product feasibility](../Product-Lifecycle/Concept-and-feasibility.md) precedes listing a new item |
| 40 | [Products](../Master-Data/Products-and-variants.md) and BOMs | [Design revisions](../Product-Lifecycle/Design-revisions.md), change impact and retirement preserve prior commitments |
| 50 | [MRP](../Manufacturing/Demand-and-MRP.md) | [Planning](../Planning/README.md) separates statistical demand, approved supply and customer promises |
| 55 | [HR](../HR/README.md) | Benefits, shift swaps, self-service and annual payroll reconciliation close operational gaps |
| 60 | [Inventory](../Inventory/README.md) | Ownership, kits, cross docking and route load checks distinguish physical movements from availability |
| 65 | [Sales](../Sales/README.md) | Direct delivery, [contract charges](../Contract-Billing/README.md), unapplied cash and collections complete settlement |
| 70 | [Manufacturing](../Manufacturing/README.md) | Finite scheduling includes setup, changes, downtime and quality evidence |
| 75 | [Procurement](../Procurement/README.md) | Supplier responses, scorecards and advances preserve independent receiving and payment decisions |
| 80 | [Projects](../Projects/README.md) | Connect risks and certified work to [investment approval and benefits](../Strategy/README.md) |
| 85 | [CRM](../CRM/README.md) and quotations | Assign territories and split credit for deals without duplicating sales |
| 90 | [Accounts](../Accounts/README.md) | Link performance obligations, allocations, write-offs and tax amendments to evidence and reconciliation |
| 93 | [Asset register](../Assets/README.md) | [Rentals](../Rentals/README.md) introduces timed bookings, deposits, inspection and settlement |
| 95 | [Field service](../Service/README.md) | Connect service coverage to recurring billing and [customer requests](../Portals/Customer-self-service.md) |
| 99 | [Platform](../Platform/README.md) and access | Configuration recovery, recertification, continuity exercises and versioned integration contracts |

## New submodules by owner

| Module | Added specifications |
|---|---|
| [Platform](../Platform/README.md) | [Configuration releases and rollback](../Platform/Configuration-releases-and-rollback.md) |
| [Identity](../Identity/README.md) | [Access recertification](../Identity/Access-recertification.md) |
| [Master-Data](../Master-Data/README.md) | [Duplicate resolution and stewardship](../Master-Data/Duplicate-resolution-and-stewardship.md) |
| [Workflow](../Workflow/README.md) | [Exception handling and substitutes](../Workflow/Exception-handling-and-substitutes.md) |
| [Documents](../Documents/README.md) | [Inbound capture and classification](../Documents/Inbound-capture-and-classification.md) |
| [Notifications](../Notifications/README.md) | [Delivery escalation and fallback](../Notifications/Delivery-escalation-and-fallback.md) |
| [Billing](../Billing/README.md) | [Provider disputes and adjustments](../Billing/Provider-disputes-and-adjustments.md) |
| [Accounts](../Accounts/README.md) | [Collections and payment promises](../Accounts/Collections-and-payment-promises.md) · [Impairment and write-offs](../Accounts/Impairment-and-write-offs.md) · [Revenue recognition schedules](../Accounts/Revenue-recognition-schedules.md) · [Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md) |
| [Tax](../Tax/README.md) | [Tax exceptions and amendments](../Tax/Tax-exceptions-and-amendments.md) |
| [Treasury](../Treasury/README.md) | [Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md) · [Bank guarantees](../Treasury/Bank-guarantees.md) |
| [Budgeting](../Budgeting/README.md) | [Rolling forecasts and scenarios](../Budgeting/Rolling-forecasts-and-scenarios.md) |
| [Assets](../Assets/README.md) | [Physical inventory and missing assets](../Assets/Physical-inventory-and-missing-assets.md) |
| [Expenses](../Expenses/README.md) | [Corporate card reconciliation](../Expenses/Corporate-card-reconciliation.md) |
| [HR](../HR/README.md) | [Benefits and dependants](../HR/Benefits-and-dependants.md) |
| [Attendance](../Attendance/README.md) | [Shift swaps and coverage](../Attendance/Shift-swaps-and-coverage.md) |
| [Payroll](../Payroll/README.md) | [Annual reconciliation and employee statements](../Payroll/Annual-reconciliation-and-employee-statements.md) |
| [CRM](../CRM/README.md) | [Territories and quotas](../CRM/Territories-and-quotas.md) |
| [Sales](../Sales/README.md) | [Commissions and rebates](../Sales/Commissions-and-rebates.md) · [Direct shipment](../Sales/Direct-shipment.md) |
| [POS](../POS/README.md) | [Gift cards and store credits](../POS/Gift-cards-and-store-credits.md) |
| [E-Commerce](../E-Commerce/README.md) | [Chargebacks and disputes](../E-Commerce/Chargebacks-and-disputes.md) |
| [Procurement](../Procurement/README.md) | [Supplier performance](../Procurement/Supplier-performance.md) · [Advance payments](../Procurement/Advance-payments.md) |
| [Inventory](../Inventory/README.md) | [Consignment ownership](../Inventory/Consignment-ownership.md) · [Kits and bundles](../Inventory/Kits-and-bundles.md) |
| [Warehouse](../Warehouse/README.md) | [Cross docking](../Warehouse/Cross-docking.md) |
| [Transport](../Transport/README.md) | [Freight planning and route capacity](../Transport/Freight-planning-and-route-capacity.md) |
| [Maintenance](../Maintenance/README.md) | [Shutdown planning](../Maintenance/Shutdown-planning.md) |
| [Manufacturing](../Manufacturing/README.md) | [Finite scheduling and sequencing](../Manufacturing/Finite-scheduling-and-sequencing.md) |
| [Quality](../Quality/README.md) | [Instrument calibration](../Quality/Instrument-calibration.md) |
| [Projects](../Projects/README.md) | [Project risks and dependencies](../Projects/Project-risks-and-dependencies.md) |
| [Service](../Service/README.md) | [Complaints and knowledge articles](../Service/Complaints-and-knowledge-articles.md) |
| [Trade](../Trade/README.md) | [Document discrepancies](../Trade/Document-discrepancies.md) |
| [Compliance](../Compliance/README.md) | [Business continuity and recovery exercises](../Compliance/Business-continuity-and-recovery-exercises.md) |
| [Reporting](../Reporting/README.md) | [Data lineage and quality](../Reporting/Data-lineage-and-quality.md) |
| [Integrations](../Integrations/README.md) | [Interface version changes](../Integrations/Interface-version-changes.md) |
| [Product-Lifecycle](../Product-Lifecycle/README.md) | [Concept and feasibility](../Product-Lifecycle/Concept-and-feasibility.md) · [Design revisions](../Product-Lifecycle/Design-revisions.md) · [Engineering change control](../Product-Lifecycle/Engineering-change-control.md) · [Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md) |
| [Planning](../Planning/README.md) | [Demand forecasts](../Planning/Demand-forecasts.md) · [Sales and operations planning](../Planning/Sales-and-operations-planning.md) · [Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md) · [Available to promise](../Planning/Available-to-promise.md) |
| [Rentals](../Rentals/README.md) | [Rental pool and rates](../Rentals/Rental-pool-and-rates.md) · [Reservations and deposits](../Rentals/Reservations-and-deposits.md) · [Checkout and extensions](../Rentals/Checkout-and-extensions.md) · [Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md) |
| [Portals](../Portals/README.md) | [Delegated access](../Portals/Delegated-access.md) · [Customer self-service](../Portals/Customer-self-service.md) · [Supplier collaboration](../Portals/Supplier-collaboration.md) · [Employee self-service](../Portals/Employee-self-service.md) |
| [Contract-Billing](../Contract-Billing/README.md) | [Customer service agreements](../Contract-Billing/Customer-service-agreements.md) · [Usage and allowances](../Contract-Billing/Usage-and-allowances.md) · [Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) · [Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md) |
| [Strategy](../Strategy/README.md) | [Objectives and targets](../Strategy/Objectives-and-targets.md) · [Investment proposals](../Strategy/Investment-proposals.md) · [Portfolio selection](../Strategy/Portfolio-selection.md) · [Benefits review](../Strategy/Benefits-review.md) |

## Questions before selecting an industry package

- Which legal company owns each agreement, asset, stock quantity, bank account and payroll responsibility? Confirm company boundaries before consolidating.
- Which industries require specialized operations beyond the [V3 industry profiles](../Industries/README.md)? Hotel reservations, clinical processes, student management and agricultural production require further industry design when selected.
- Which parts need formal local review? Confirm current reporting framework, taxes, employment rules, privacy obligations and sector requirements using the [Sri Lanka register](../Sri-Lanka/README.md).
- Which modules can be disabled? Agree the alternative evidence and accountable owner using [handoff rules](../Resources/Ownership.md). No cross-module reference by itself makes that whole module mandatory.
- Which result is verified? The links, definitions and examples are documentation. Role enforcement, accounting behavior, report correctness, performance and recovery remain future acceptance work.
