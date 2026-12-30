<!-- LK ERP submodule design -->
# Permission directory

[ERP index](../README.md) · [Access rules](Rules.md) · [Data conventions](Data-Contract.md)

Combine a prefix with the action suffix in the linked file. A role name describes a business responsibility. Grant only the actions required for a particular assignment. Do not assign all permissions to everyone with the same job title.

- Enforce membership, module, company, branch, assignment and field restrictions together. A narrower rule takes precedence. Missing grants deny access.
- Approvals apply to controlled decisions and exceptions. Routine reads, login, ingestion, event delivery and customer interactions do not require a human reviewer on every action. Preauthorized automation uses a dedicated service identity. Event writers cannot approve configuration changes.
- Customer, employee and driver self-service requires ownership or an active assignment. Never use these roles for organization-wide listing, bulk export or field overrides.
- Require a separate field grant for restricted columns. A service allowed to compute a result cannot disclose its inputs to callers. Separate policy administration, approval, execution and audit.
- Validate these proposed role combinations with process owners. No application permissions have been deployed.

| ID | Submodule | Prefix | Operator | Reviewer | Boundary |
|---|---|---|---|---|---|
| M01.01 | [Platform · Tenant provisioning](../Platform/Tenant-provisioning.md) | `platform.tenant` | Provider operator | Tenant owner | provider |
| M01.02 | [Platform · Module entitlements](../Platform/Module-entitlements.md) | `platform.entitlement` | Subscription administrator | Provider manager | provider |
| M01.03 | [Platform · Support access](../Platform/Support-access.md) | `platform.support_grant` | Support lead | Tenant owner | provider |
| M01.04 | [Platform · Suspension and exit](../Platform/Suspension-and-exit.md) | `platform.tenant_exit` | Provider operator | Tenant owner | provider |
| M01.05 | [Platform · Configuration releases and rollback](../Platform/Configuration-releases-and-rollback.md) | `platform.config_release` | Platform operator | Change reviewer | provider |
| M02.01 | [Identity · Federation and sign-in](../Identity/Federation-and-sign-in.md) | `identity.identity_provider` | Security administrator | Security lead | tenant |
| M02.02 | [Identity · Memberships](../Identity/Memberships.md) | `identity.membership` | Tenant administrator | Access reviewer | tenant |
| M02.03 | [Identity · Roles and grants](../Identity/Roles-and-grants.md) | `identity.access_role` | Security administrator | Access reviewer | tenant |
| M02.04 | [Identity · Role assignments](../Identity/Role-assignments.md) | `identity.role_assignment` | Security administrator | Access reviewer | tenant |
| M02.05 | [Identity · Devices and sessions](../Identity/Devices-and-sessions.md) | `identity.user_session` | Session administrator | Security lead | tenant |
| M02.06 | [Identity · Service accounts](../Identity/Service-accounts.md) | `identity.service_account` | Integration administrator | Security lead | tenant |
| M02.07 | [Identity · Access recertification](../Identity/Access-recertification.md) | `identity.access_campaign` | Access analyst | Independent access reviewer | tenant |
| M03.01 | [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md) | `master_data.company` | Company administrator | Controller | tenant |
| M03.02 | [Master-Data · Cost centres](../Master-Data/Cost-centres.md) | `master_data.cost_centre` | Finance planner | Controller | company |
| M03.03 | [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md) | `master_data.party` | Data steward | Finance manager | tenant |
| M03.04 | [Master-Data · Products and variants](../Master-Data/Products-and-variants.md) | `master_data.product` | Product steward | Inventory manager | tenant |
| M03.05 | [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md) | `master_data.unit` | Product steward | Inventory manager | tenant |
| M03.06 | [Master-Data · Calendars and holidays](../Master-Data/Calendars-and-holidays.md) | `master_data.calendar` | HR planner | HR manager | tenant |
| M03.07 | [Master-Data · Pricing and currencies](../Master-Data/Pricing-and-currencies.md) | `master_data.price_list` | Pricing officer | Sales manager | company |
| M03.08 | [Master-Data · Exchange rates](../Master-Data/Exchange-rates.md) | `master_data.fx_series` | Treasury analyst | Controller | tenant |
| M03.09 | [Master-Data · Custom fields and numbering](../Master-Data/Custom-fields-and-numbering.md) | `master_data.record_profile` | Application administrator | Process owner | company |
| M03.10 | [Master-Data · Document sequences](../Master-Data/Document-sequences.md) | `master_data.number_series` | Company administrator | Controller | company |
| M03.11 | [Master-Data · Duplicate resolution and stewardship](../Master-Data/Duplicate-resolution-and-stewardship.md) | `master_data.merge_case` | Data steward | Independent data owner | tenant |
| M04.01 | [Workflow · Approval policies](../Workflow/Approval-policies.md) | `workflow.approval_policy` | Process designer | Process owner | tenant |
| M04.02 | [Workflow · Approval inbox](../Workflow/Approval-inbox.md) | `workflow.approval_case` | Workflow coordinator | Assigned approver | tenant |
| M04.03 | [Workflow · Delegation](../Workflow/Delegation.md) | `workflow.delegation` | Role holder | Department head | tenant |
| M04.04 | [Workflow · Escalations and reminders](../Workflow/Escalations-and-reminders.md) | `workflow.escalation_rule` | Workflow coordinator | Process owner | tenant |
| M04.05 | [Workflow · Exception handling and substitutes](../Workflow/Exception-handling-and-substitutes.md) | `workflow.process_exception` | Process coordinator | Independent process owner | tenant |
| M05.01 | [Documents · Attachments and versions](../Documents/Attachments-and-versions.md) | `documents.document` | Records clerk | Records officer | tenant |
| M05.02 | [Documents · Print templates](../Documents/Print-templates.md) | `documents.print_template` | Template editor | Process owner | tenant |
| M05.03 | [Documents · Signatures](../Documents/Signatures.md) | `documents.signature_request` | Document owner | Signing officer | tenant |
| M05.04 | [Documents · Retention and legal holds](../Documents/Retention-and-legal-holds.md) | `documents.retention_rule` | Records officer | Privacy lead | tenant |
| M05.05 | [Documents · Inbound capture and classification](../Documents/Inbound-capture-and-classification.md) | `documents.capture_batch` | Capture operator | Records reviewer | tenant |
| M06.01 | [Notifications · Message templates](../Notifications/Message-templates.md) | `notifications.message_template` | Communications editor | Communications lead | tenant |
| M06.02 | [Notifications · Delivery preferences](../Notifications/Delivery-preferences.md) | `notifications.preference` | Communications officer | Privacy lead | tenant |
| M06.03 | [Notifications · Dispatch and receipts](../Notifications/Dispatch-and-receipts.md) | `notifications.delivery_message` | Messaging operator | Communications lead | tenant |
| M06.04 | [Notifications · Delivery escalation and fallback](../Notifications/Delivery-escalation-and-fallback.md) | `notifications.notice_policy` | Communications officer | Privacy reviewer | tenant |
| M07.01 | [Billing · Plans and subscriptions](../Billing/Plans-and-subscriptions.md) | `billing.subscription` | Subscription officer | Tenant owner | provider |
| M07.02 | [Billing · Usage metering](../Billing/Usage-metering.md) | `billing.meter` | Metering analyst | Provider controller | provider |
| M07.03 | [Billing · Provider invoices and credits](../Billing/Provider-invoices-and-credits.md) | `billing.provider_invoice` | Billing clerk | Provider controller | provider |
| M07.04 | [Billing · Collections and grace periods](../Billing/Collections-and-grace-periods.md) | `billing.collection_case` | Collections agent | Provider controller | provider |
| M07.05 | [Billing · Provider disputes and adjustments](../Billing/Provider-disputes-and-adjustments.md) | `billing.provider_dispute` | Provider billing analyst | Provider controller | provider |
| M08.01 | [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md) | `accounts.gl_account` | GL accountant | Controller | company |
| M08.02 | [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md) | `accounts.journal` | GL accountant | Controller | company |
| M08.03 | [Accounts · Receivables](../Accounts/Receivables.md) | `accounts.receivable` | AR officer | Credit controller | company |
| M08.04 | [Accounts · Payables](../Accounts/Payables.md) | `accounts.payable` | AP officer | Finance manager | company |
| M08.05 | [Accounts · Accruals and prepayments](../Accounts/Accruals-and-prepayments.md) | `accounts.deferral` | GL accountant | Controller | company |
| M08.06 | [Accounts · Currency revaluation](../Accounts/Currency-revaluation.md) | `accounts.revaluation` | GL accountant | Controller | company |
| M08.07 | [Accounts · Intercompany and consolidation](../Accounts/Intercompany-and-consolidation.md) | `accounts.consolidation` | Group accountant | Group controller | tenant |
| M08.08 | [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md) | `accounts.fiscal_period` | GL accountant | Controller | company |
| M08.09 | [Accounts · Collections and payment promises](../Accounts/Collections-and-payment-promises.md) | `accounts.collection_plan` | Collections officer | Credit controller | company |
| M08.10 | [Accounts · Impairment and write-offs](../Accounts/Impairment-and-write-offs.md) | `accounts.debt_assessment` | Credit analyst | Controller | company |
| M08.11 | [Accounts · Revenue recognition schedules](../Accounts/Revenue-recognition-schedules.md) | `accounts.revenue_plan` | Revenue accountant | Controller | company |
| M08.12 | [Accounts · Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md) | `accounts.allocation_run` | Cost accountant | Controller | company |
| M09.01 | [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md) | `tax.tax_registration` | Tax analyst | Tax reviewer | company |
| M09.02 | [Tax · VAT and invoice validation](../Tax/VAT-and-invoice-validation.md) | `tax.vat_record` | Tax preparer | Tax reviewer | company |
| M09.03 | [Tax · SSCL assessment](../Tax/SSCL-assessment.md) | `tax.levy_assessment` | Tax preparer | Tax reviewer | company |
| M09.04 | [Tax · Withholding and certificates](../Tax/Withholding-and-certificates.md) | `tax.withholding` | AP tax officer | Tax reviewer | company |
| M09.05 | [Tax · Income tax workpapers](../Tax/Income-tax-workpapers.md) | `tax.income_workpaper` | Tax accountant | Tax reviewer | company |
| M09.06 | [Tax · Returns and payments](../Tax/Returns-and-payments.md) | `tax.tax_return` | Tax preparer | Authorized filer | company |
| M09.07 | [Tax · Tax exceptions and amendments](../Tax/Tax-exceptions-and-amendments.md) | `tax.tax_exception` | Tax analyst | Tax reviewer | company |
| M10.01 | [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md) | `treasury.bank_account` | Treasury clerk | Treasurer | company |
| M10.02 | [Treasury · Cashbooks and petty cash](../Treasury/Cashbooks-and-petty-cash.md) | `treasury.cashbook` | Cashier | Treasurer | company |
| M10.03 | [Treasury · Payment batches](../Treasury/Payment-batches.md) | `treasury.payment_batch` | Payment maker | Payment releaser | company |
| M10.04 | [Treasury · Transfers and cheques](../Treasury/Transfers-and-cheques.md) | `treasury.bank_transfer` | Treasury clerk | Treasurer | company |
| M10.05 | [Treasury · Bank reconciliation](../Treasury/Bank-reconciliation.md) | `treasury.statement` | Reconciliation officer | Controller | company |
| M10.06 | [Treasury · Loans and financing](../Treasury/Loans-and-financing.md) | `treasury.loan` | Treasury analyst | Treasurer | company |
| M10.07 | [Treasury · Cash forecasts](../Treasury/Cash-forecasts.md) | `treasury.cash_forecast` | Treasury analyst | Treasurer | company |
| M10.08 | [Treasury · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md) | `treasury.customer_receipt` | Cash application officer | Treasury supervisor | company |
| M10.09 | [Treasury · Bank guarantees](../Treasury/Bank-guarantees.md) | `treasury.bank_guarantee` | Treasury officer | Treasurer | company |
| M11.01 | [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md) | `budgeting.budget` | Budget planner | Finance director | company |
| M11.02 | [Budgeting · Reservations and commitments](../Budgeting/Reservations-and-commitments.md) | `budgeting.commitment` | Budget officer | Budget holder | company |
| M11.03 | [Budgeting · Revisions and forecasts](../Budgeting/Revisions-and-forecasts.md) | `budgeting.budget_change` | Budget planner | Finance director | company |
| M11.04 | [Budgeting · Rolling forecasts and scenarios](../Budgeting/Rolling-forecasts-and-scenarios.md) | `budgeting.forecast_round` | Budget analyst | Finance director | company |
| M12.01 | [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md) | `assets.asset` | Asset accountant | Controller | company |
| M12.02 | [Assets · Depreciation books](../Assets/Depreciation-books.md) | `assets.asset_book` | Asset accountant | Controller | company |
| M12.03 | [Assets · Custody and verification](../Assets/Custody-and-verification.md) | `assets.asset_transfer` | Asset custodian | Asset manager | company |
| M12.04 | [Assets · Leases](../Assets/Leases.md) | `assets.lease` | Lease accountant | Controller | company |
| M12.05 | [Assets · Impairment and disposal](../Assets/Impairment-and-disposal.md) | `assets.asset_event` | Asset accountant | Controller | company |
| M12.06 | [Assets · Physical inventory and missing assets](../Assets/Physical-inventory-and-missing-assets.md) | `assets.asset_survey` | Asset verifier | Asset manager | company |
| M13.01 | [Expenses · Travel and advances](../Expenses/Travel-and-advances.md) | `expenses.travel_request` | Employee | Line manager | company |
| M13.02 | [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md) | `expenses.expense_claim` | Employee | Line manager | company |
| M13.03 | [Expenses · Reimbursement and recovery](../Expenses/Reimbursement-and-recovery.md) | `expenses.expense_settlement` | Expense officer | Finance manager | company |
| M13.04 | [Expenses · Corporate card reconciliation](../Expenses/Corporate-card-reconciliation.md) | `expenses.card_statement` | Cardholder | Expense reviewer | company |
| M14.01 | [HR · Workforce planning](../HR/Workforce-planning.md) | `hr.position` | HR planner | Department head | company |
| M14.02 | [HR · Recruitment](../HR/Recruitment.md) | `hr.candidate` | Recruiter | Hiring manager | company |
| M14.03 | [HR · Interviews and offers](../HR/Interviews-and-offers.md) | `hr.interview` | Recruiter | Hiring manager | company |
| M14.04 | [HR · Employment offers](../HR/Employment-offers.md) | `hr.job_offer` | Recruiter | HR manager | company |
| M14.05 | [HR · Employee profiles](../HR/Employee-profiles.md) | `hr.employee` | HR officer | HR manager | company |
| M14.06 | [HR · Contracts and appointments](../HR/Contracts-and-appointments.md) | `hr.employment` | HR officer | HR manager | company |
| M14.07 | [HR · Onboarding and probation](../HR/Onboarding-and-probation.md) | `hr.onboarding` | HR coordinator | Line manager | company |
| M14.08 | [HR · Transfers and promotions](../HR/Transfers-and-promotions.md) | `hr.staff_move` | HR officer | HR manager | company |
| M14.09 | [HR · Performance reviews](../HR/Performance-reviews.md) | `hr.appraisal` | Line manager | HR manager | company |
| M14.10 | [HR · Learning and certifications](../HR/Learning-and-certifications.md) | `hr.course` | Training officer | Department head | company |
| M14.11 | [HR · Grievances and discipline](../HR/Grievances-and-discipline.md) | `hr.staff_case` | Employee relations officer | Independent HR reviewer | company |
| M14.12 | [HR · Succession](../HR/Succession.md) | `hr.succession_plan` | Talent manager | HR director | company |
| M14.13 | [HR · Offboarding](../HR/Offboarding.md) | `hr.separation` | HR officer | HR manager | company |
| M14.14 | [HR · Benefits and dependants](../HR/Benefits-and-dependants.md) | `hr.benefit_plan` | Benefits officer | HR manager | company |
| M15.01 | [Attendance · Shifts and rosters](../Attendance/Shifts-and-rosters.md) | `attendance.shift` | Roster planner | Shift supervisor | company |
| M15.02 | [Attendance · Clock imports](../Attendance/Clock-imports.md) | `attendance.clock_device` | Timekeeper | Attendance supervisor | company |
| M15.03 | [Attendance · Timesheets and corrections](../Attendance/Timesheets-and-corrections.md) | `attendance.timesheet` | Timekeeper | Shift supervisor | company |
| M15.04 | [Attendance · Overtime and premiums](../Attendance/Overtime-and-premiums.md) | `attendance.overtime` | Shift supervisor | Department head | company |
| M15.05 | [Attendance · Leave balances and accruals](../Attendance/Leave-balances-and-accruals.md) | `attendance.leave_account` | Leave administrator | HR manager | company |
| M15.06 | [Attendance · Leave requests and absence](../Attendance/Leave-requests-and-absence.md) | `attendance.leave_request` | Employee | Line manager | company |
| M15.07 | [Attendance · Shift swaps and coverage](../Attendance/Shift-swaps-and-coverage.md) | `attendance.shift_swap` | Roster coordinator | Shift supervisor | company |
| M16.01 | [Payroll · Salary structures](../Payroll/Salary-structures.md) | `payroll.pay_component` | Payroll officer | Payroll manager | company |
| M16.02 | [Payroll · Loans and deductions](../Payroll/Loans-and-deductions.md) | `payroll.staff_loan` | Payroll officer | Finance manager | company |
| M16.03 | [Payroll · Variable pay and arrears](../Payroll/Variable-pay-and-arrears.md) | `payroll.pay_adjustment` | Payroll officer | Payroll manager | company |
| M16.04 | [Payroll · APIT](../Payroll/APIT.md) | `payroll.apit_profile` | Payroll tax officer | Tax reviewer | company |
| M16.05 | [Payroll · EPF and ETF](../Payroll/EPF-and-ETF.md) | `payroll.fund_membership` | Payroll officer | Payroll manager | company |
| M16.06 | [Payroll · Payroll processing](../Payroll/Payroll-processing.md) | `payroll.pay_run` | Payroll processor | Payroll manager | company |
| M16.07 | [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md) | `payroll.pay_distribution` | Payroll officer | Payment releaser | company |
| M16.08 | [Payroll · Final pay and gratuity](../Payroll/Final-pay-and-gratuity.md) | `payroll.final_pay` | Payroll officer | HR and finance reviewer | company |
| M16.09 | [Payroll · Statutory remittances](../Payroll/Statutory-remittances.md) | `payroll.remittance` | Payroll officer | Finance manager | company |
| M16.10 | [Payroll · Annual reconciliation and employee statements](../Payroll/Annual-reconciliation-and-employee-statements.md) | `payroll.pay_year_review` | Payroll analyst | Payroll manager | company |
| M17.01 | [CRM · Campaigns and consent](../CRM/Campaigns-and-consent.md) | `crm.campaign` | Marketing officer | Marketing manager | company |
| M17.02 | [CRM · Leads and conversion](../CRM/Leads-and-conversion.md) | `crm.lead` | Sales representative | Sales manager | company |
| M17.03 | [CRM · Contacts and activities](../CRM/Contacts-and-activities.md) | `crm.contact` | Account executive | Sales manager | company |
| M17.04 | [CRM · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md) | `crm.opportunity` | Sales representative | Sales manager | company |
| M17.05 | [CRM · Territories and quotas](../CRM/Territories-and-quotas.md) | `crm.territory` | Sales planner | Sales director | company |
| M18.01 | [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md) | `sales.quotation` | Sales representative | Sales manager | company |
| M18.02 | [Sales · Sales agreements](../Sales/Sales-agreements.md) | `sales.sales_agreement` | Account executive | Sales manager | company |
| M18.03 | [Sales · Credit control](../Sales/Credit-control.md) | `sales.credit_profile` | Credit analyst | Credit controller | company |
| M18.04 | [Sales · Orders and backorders](../Sales/Orders-and-backorders.md) | `sales.sales_order` | Order clerk | Sales manager | company |
| M18.05 | [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md) | `sales.fulfilment` | Dispatch clerk | Dispatch supervisor | company |
| M18.06 | [Sales · Customer invoicing](../Sales/Customer-invoicing.md) | `sales.sales_invoice` | Billing clerk | Finance manager | company |
| M18.07 | [Sales · Returns and credit notes](../Sales/Returns-and-credit-notes.md) | `sales.sales_return` | Returns officer | Credit controller | company |
| M18.08 | [Sales · Commissions and rebates](../Sales/Commissions-and-rebates.md) | `sales.incentive_plan` | Sales analyst | Finance reviewer | company |
| M18.09 | [Sales · Direct shipment](../Sales/Direct-shipment.md) | `sales.direct_order` | Order coordinator | Fulfilment manager | company |
| M19.01 | [POS · Register shifts](../POS/Register-shifts.md) | `pos.till_shift` | Cashier | Store manager | company |
| M19.02 | [POS · Scanning and checkout](../POS/Scanning-and-checkout.md) | `pos.pos_sale` | Cashier | Store manager | company |
| M19.03 | [POS · Promotions and loyalty](../POS/Promotions-and-loyalty.md) | `pos.promotion` | Promotions officer | Store manager | company |
| M19.04 | [POS · Split tenders and vouchers](../POS/Split-tenders-and-vouchers.md) | `pos.pos_payment` | Cashier | Store manager | company |
| M19.05 | [POS · Refunds and voids](../POS/Refunds-and-voids.md) | `pos.pos_refund` | Cashier | Store manager | company |
| M19.06 | [POS · Offline synchronization](../POS/Offline-synchronization.md) | `pos.pos_device` | Store operator | Store manager | company |
| M19.07 | [POS · Gift cards and store credits](../POS/Gift-cards-and-store-credits.md) | `pos.stored_value` | Cashier | Store manager | company |
| M20.01 | [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md) | `e_commerce.channel` | Catalogue editor | Channel manager | company |
| M20.02 | [E-Commerce · Cart and checkout](../E-Commerce/Cart-and-checkout.md) | `e_commerce.cart` | Channel operator | Channel manager | company |
| M20.03 | [E-Commerce · Gateway payments and refunds](../E-Commerce/Gateway-payments-and-refunds.md) | `e_commerce.gateway_payment` | Payment operator | Finance manager | company |
| M20.04 | [E-Commerce · Marketplace orders](../E-Commerce/Marketplace-orders.md) | `e_commerce.channel_order` | Channel operator | Fulfilment lead | company |
| M20.05 | [E-Commerce · Settlement fees](../E-Commerce/Settlement-fees.md) | `e_commerce.payout` | Reconciliation officer | Controller | company |
| M20.06 | [E-Commerce · Chargebacks and disputes](../E-Commerce/Chargebacks-and-disputes.md) | `e_commerce.chargeback` | Payment analyst | Finance reviewer | company |
| M21.01 | [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md) | `procurement.requisition` | Requester | Budget holder | company |
| M21.02 | [Procurement · Supplier qualification](../Procurement/Supplier-qualification.md) | `procurement.supplier_profile` | Vendor officer | Procurement manager | company |
| M21.03 | [Procurement · Tenders and bid evaluation](../Procurement/Tenders-and-bid-evaluation.md) | `procurement.tender` | Buyer | Tender committee | company |
| M21.04 | [Procurement · Purchase agreements](../Procurement/Purchase-agreements.md) | `procurement.purchase_agreement` | Buyer | Procurement manager | company |
| M21.05 | [Procurement · Purchase orders](../Procurement/Purchase-orders.md) | `procurement.purchase_order` | Buyer | Procurement manager | company |
| M21.06 | [Procurement · Goods receipts](../Procurement/Goods-receipts.md) | `procurement.goods_receipt` | Receiving officer | Warehouse supervisor | company |
| M21.07 | [Procurement · Service acceptance](../Procurement/Service-acceptance.md) | `procurement.service_receipt` | Service requester | Department head | company |
| M21.08 | [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md) | `procurement.supplier_bill` | AP clerk | AP supervisor | company |
| M21.09 | [Procurement · Supplier returns](../Procurement/Supplier-returns.md) | `procurement.supplier_return` | Receiving officer | Procurement manager | company |
| M21.10 | [Procurement · Supplier performance](../Procurement/Supplier-performance.md) | `procurement.supplier_review` | Supplier analyst | Procurement manager | company |
| M21.11 | [Procurement · Advance payments](../Procurement/Advance-payments.md) | `procurement.supplier_advance` | AP officer | Payment releaser | company |
| M22.01 | [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md) | `inventory.lot` | Stock controller | Quality manager | company |
| M22.02 | [Inventory · Stock ledger](../Inventory/Stock-ledger.md) | `inventory.stock_move` | Stock clerk | Stock controller | company |
| M22.03 | [Inventory · Reservations](../Inventory/Reservations.md) | `inventory.reservation` | Allocation clerk | Stock controller | company |
| M22.04 | [Inventory · Transfers and transit](../Inventory/Transfers-and-transit.md) | `inventory.stock_transfer` | Stock clerk | Stock controller | company |
| M22.05 | [Inventory · Costing and valuation](../Inventory/Costing-and-valuation.md) | `inventory.cost_layer` | Cost accountant | Controller | company |
| M22.06 | [Inventory · Physical counts](../Inventory/Physical-counts.md) | `inventory.stock_count` | Count officer | Stock controller | company |
| M22.07 | [Inventory · Replenishment](../Inventory/Replenishment.md) | `inventory.reorder_rule` | Inventory planner | Inventory manager | company |
| M22.08 | [Inventory · Consignment ownership](../Inventory/Consignment-ownership.md) | `inventory.consignment` | Stock controller | Cost accountant | company |
| M22.09 | [Inventory · Kits and bundles](../Inventory/Kits-and-bundles.md) | `inventory.kit_definition` | Product planner | Stock controller | company |
| M23.01 | [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md) | `warehouse.warehouse` | Warehouse planner | Warehouse manager | company |
| M23.02 | [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md) | `warehouse.handling_unit` | Warehouse operator | Warehouse supervisor | company |
| M23.03 | [Warehouse · Bin replenishment](../Warehouse/Bin-replenishment.md) | `warehouse.bin_transfer` | Warehouse operator | Warehouse supervisor | company |
| M23.04 | [Warehouse · Picking waves](../Warehouse/Picking-waves.md) | `warehouse.pick_wave` | Picker | Warehouse supervisor | company |
| M23.05 | [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md) | `warehouse.package` | Packer | Dispatch supervisor | company |
| M23.06 | [Warehouse · Cycle counts](../Warehouse/Cycle-counts.md) | `warehouse.cycle_plan` | Count planner | Warehouse supervisor | company |
| M23.07 | [Warehouse · Cross docking](../Warehouse/Cross-docking.md) | `warehouse.cross_dock` | Dock planner | Warehouse supervisor | company |
| M24.01 | [Transport · Vehicle register](../Transport/Vehicle-register.md) | `transport.vehicle` | Fleet officer | Fleet manager | company |
| M24.02 | [Transport · Driver qualifications](../Transport/Driver-qualifications.md) | `transport.driver` | Fleet officer | Fleet manager | company |
| M24.03 | [Transport · Routes and stops](../Transport/Routes-and-stops.md) | `transport.route` | Route planner | Dispatch supervisor | company |
| M24.04 | [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md) | `transport.trip` | Dispatcher | Fleet manager | company |
| M24.05 | [Transport · Proof of delivery](../Transport/Proof-of-delivery.md) | `transport.delivery_stop` | Assigned driver | Dispatch supervisor | company |
| M24.06 | [Transport · Fuel and operating costs](../Transport/Fuel-and-operating-costs.md) | `transport.trip_log` | Assigned driver | Fleet manager | company |
| M24.07 | [Transport · Cash on delivery](../Transport/Cash-on-delivery.md) | `transport.cod_sheet` | Assigned driver | Cash supervisor | company |
| M24.08 | [Transport · Carrier freight](../Transport/Carrier-freight.md) | `transport.freight_contract` | Transport officer | Fleet manager | company |
| M24.09 | [Transport · Accidents and claims](../Transport/Accidents-and-claims.md) | `transport.fleet_incident` | Fleet officer | Safety manager | company |
| M24.10 | [Transport · Freight planning and route capacity](../Transport/Freight-planning-and-route-capacity.md) | `transport.load_plan` | Route planner | Fleet manager | company |
| M25.01 | [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md) | `maintenance.equipment` | Technician | Maintenance supervisor | company |
| M25.02 | [Maintenance · Preventive schedules](../Maintenance/Preventive-schedules.md) | `maintenance.service_plan` | Maintenance planner | Maintenance manager | company |
| M25.03 | [Maintenance · Breakdowns and downtime](../Maintenance/Breakdowns-and-downtime.md) | `maintenance.breakdown` | Equipment operator | Maintenance supervisor | company |
| M25.04 | [Maintenance · Work orders and spares](../Maintenance/Work-orders-and-spares.md) | `maintenance.repair_order` | Technician | Maintenance supervisor | company |
| M25.05 | [Maintenance · Shutdown planning](../Maintenance/Shutdown-planning.md) | `maintenance.shutdown` | Maintenance planner | Operations manager | company |
| M26.01 | [Manufacturing · Demand and MRP](../Manufacturing/Demand-and-MRP.md) | `manufacturing.mrp_run` | Production planner | Planning manager | company |
| M26.02 | [Manufacturing · Bills of materials](../Manufacturing/Bills-of-materials.md) | `manufacturing.bom` | Production engineer | Engineering manager | company |
| M26.03 | [Manufacturing · Routing and capacity](../Manufacturing/Routing-and-capacity.md) | `manufacturing.work_centre` | Production engineer | Production manager | company |
| M26.04 | [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md) | `manufacturing.production_order` | Production planner | Production supervisor | company |
| M26.05 | [Manufacturing · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md) | `manufacturing.production_batch` | Shop floor operator | Production supervisor | company |
| M26.06 | [Manufacturing · Subcontracting](../Manufacturing/Subcontracting.md) | `manufacturing.subcontract` | Production buyer | Production manager | company |
| M26.07 | [Manufacturing · WIP and production costing](../Manufacturing/WIP-and-production-costing.md) | `manufacturing.job_cost` | Cost accountant | Controller | company |
| M26.08 | [Manufacturing · Finite scheduling and sequencing](../Manufacturing/Finite-scheduling-and-sequencing.md) | `manufacturing.production_schedule` | Production scheduler | Production manager | company |
| M27.01 | [Quality · Specifications and sampling](../Quality/Specifications-and-sampling.md) | `quality.specification` | Quality engineer | Quality manager | company |
| M27.02 | [Quality · Inspections](../Quality/Inspections.md) | `quality.inspection` | Inspector | Quality manager | company |
| M27.03 | [Quality · Nonconformance and CAPA](../Quality/Nonconformance-and-CAPA.md) | `quality.nonconformance` | Quality officer | Independent verifier | company |
| M27.04 | [Quality · Lot recalls](../Quality/Lot-recalls.md) | `quality.recall` | Quality officer | Quality manager | company |
| M27.05 | [Quality · Instrument calibration](../Quality/Instrument-calibration.md) | `quality.instrument` | Quality technician | Quality manager | company |
| M28.01 | [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md) | `projects.project` | Quantity surveyor | Project manager | company |
| M28.02 | [Projects · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md) | `projects.project_task` | Project planner | Project manager | company |
| M28.03 | [Projects · Timesheets and costs](../Projects/Timesheets-and-costs.md) | `projects.project_sheet` | Project employee | Project manager | company |
| M28.04 | [Projects · Variations](../Projects/Variations.md) | `projects.variation` | Quantity surveyor | Contract manager | company |
| M28.05 | [Projects · Milestones retention and handover](../Projects/Milestones-retention-and-handover.md) | `projects.certificate` | Quantity surveyor | Contract manager | company |
| M28.06 | [Projects · Project risks and dependencies](../Projects/Project-risks-and-dependencies.md) | `projects.project_risk` | Project planner | Project manager | company |
| M29.01 | [Service · Contracts and warranty](../Service/Contracts-and-warranty.md) | `service.service_contract` | Service coordinator | Service manager | company |
| M29.02 | [Service · Tickets and SLAs](../Service/Tickets-and-SLAs.md) | `service.ticket` | Service agent | Service lead | company |
| M29.03 | [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md) | `service.field_visit` | Dispatcher | Service lead | company |
| M29.04 | [Service · Parts and service billing](../Service/Parts-and-service-billing.md) | `service.service_job` | Service technician | Service manager | company |
| M29.05 | [Service · Complaints and knowledge articles](../Service/Complaints-and-knowledge-articles.md) | `service.complaint` | Service agent | Service manager | company |
| M30.01 | [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md) | `trade.shipment` | Trade coordinator | Trade manager | company |
| M30.02 | [Trade · Letters of credit and insurance](../Trade/Letters-of-credit-and-insurance.md) | `trade.trade_facility` | Trade finance officer | Treasurer | company |
| M30.03 | [Trade · Customs and duties](../Trade/Customs-and-duties.md) | `trade.customs_entry` | Trade coordinator | Trade reviewer | company |
| M30.04 | [Trade · Landed costs](../Trade/Landed-costs.md) | `trade.landed_charge` | Cost accountant | Controller | company |
| M30.05 | [Trade · Document discrepancies](../Trade/Document-discrepancies.md) | `trade.trade_discrepancy` | Trade officer | Trade manager | company |
| M31.01 | [Compliance · Risk and controls](../Compliance/Risk-and-controls.md) | `compliance.risk` | Risk analyst | Risk manager | company |
| M31.02 | [Compliance · Policies and obligations](../Compliance/Policies-and-obligations.md) | `compliance.obligation` | Compliance officer | Compliance manager | company |
| M31.03 | [Compliance · Incidents and safety](../Compliance/Incidents-and-safety.md) | `compliance.incident` | Safety officer | Safety manager | company |
| M31.04 | [Compliance · Audit and findings](../Compliance/Audit-and-findings.md) | `compliance.audit` | Auditor | Audit lead | company |
| M31.05 | [Compliance · Privacy requests](../Compliance/Privacy-requests.md) | `compliance.privacy_request` | Privacy officer | Privacy lead | company |
| M31.06 | [Compliance · Audit trail and evidence](../Compliance/Audit-trail-and-evidence.md) | `compliance.audit_stream` | Audit custodian | Independent auditor | tenant |
| M31.07 | [Compliance · Business continuity and recovery exercises](../Compliance/Business-continuity-and-recovery-exercises.md) | `compliance.continuity_plan` | Continuity coordinator | Risk manager | company |
| M32.01 | [Reporting · Metrics and models](../Reporting/Metrics-and-models.md) | `reporting.metric` | BI analyst | Data owner | company |
| M32.02 | [Reporting · Dashboards and drilldown](../Reporting/Dashboards-and-drilldown.md) | `reporting.dashboard` | BI analyst | Data owner | company |
| M32.03 | [Reporting · Snapshots and refresh](../Reporting/Snapshots-and-refresh.md) | `reporting.report_snapshot` | Data operator | Data owner | company |
| M32.04 | [Reporting · Schedules and exports](../Reporting/Schedules-and-exports.md) | `reporting.report_schedule` | Report scheduler | Data owner | company |
| M32.05 | [Reporting · Data lineage and quality](../Reporting/Data-lineage-and-quality.md) | `reporting.lineage_review` | BI analyst | Data owner | company |
| M33.01 | [Integrations · API clients and scopes](../Integrations/API-clients-and-scopes.md) | `integrations.api_client` | Integration developer | Security lead | tenant |
| M33.02 | [Integrations · Webhooks and events](../Integrations/Webhooks-and-events.md) | `integrations.webhook` | Integration developer | Integration owner | tenant |
| M33.03 | [Integrations · CSV imports and mapping](../Integrations/CSV-imports-and-mapping.md) | `integrations.import_batch` | Import operator | Data steward | tenant |
| M33.04 | [Integrations · Bank and clock adapters](../Integrations/Bank-and-clock-adapters.md) | `integrations.adapter` | Integration operator | Integration owner | tenant |
| M33.05 | [Integrations · Retries and reconciliation](../Integrations/Retries-and-reconciliation.md) | `integrations.integration_job` | Integration operator | Integration owner | tenant |
| M33.06 | [Integrations · Transactional outbox](../Integrations/Transactional-outbox.md) | `integrations.event_stream` | Integration operator | Integration owner | tenant |
| M33.07 | [Integrations · Interface version changes](../Integrations/Interface-version-changes.md) | `integrations.interface_release` | Integration analyst | Integration owner | tenant |
| M34.01 | [Product-Lifecycle · Concept and feasibility](../Product-Lifecycle/Concept-and-feasibility.md) | `product_lifecycle.concept` | Product analyst | Product manager | company |
| M34.02 | [Product-Lifecycle · Design revisions](../Product-Lifecycle/Design-revisions.md) | `product_lifecycle.design_record` | Design engineer | Engineering lead | company |
| M34.03 | [Product-Lifecycle · Engineering change control](../Product-Lifecycle/Engineering-change-control.md) | `product_lifecycle.engineering_change` | Change coordinator | Change board | company |
| M34.04 | [Product-Lifecycle · Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md) | `product_lifecycle.product_transition` | Product manager | Commercial director | company |
| M35.01 | [Planning · Demand forecasts](../Planning/Demand-forecasts.md) | `planning.demand_plan` | Demand planner | Sales lead | company |
| M35.02 | [Planning · Sales and operations planning](../Planning/Sales-and-operations-planning.md) | `planning.planning_cycle` | Supply planner | Operations director | company |
| M35.03 | [Planning · Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md) | `planning.supply_policy` | Supply planner | Inventory manager | company |
| M35.04 | [Planning · Available to promise](../Planning/Available-to-promise.md) | `planning.promise_request` | Order planner | Sales manager | company |
| M36.01 | [Rentals · Rental pool and rates](../Rentals/Rental-pool-and-rates.md) | `rentals.rental_item` | Rental clerk | Rental manager | company |
| M36.02 | [Rentals · Reservations and deposits](../Rentals/Reservations-and-deposits.md) | `rentals.rental_booking` | Rental coordinator | Rental manager | company |
| M36.03 | [Rentals · Checkout and extensions](../Rentals/Checkout-and-extensions.md) | `rentals.rental_dispatch` | Rental agent | Rental supervisor | company |
| M36.04 | [Rentals · Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md) | `rentals.rental_return` | Returns inspector | Finance reviewer | company |
| M37.01 | [Portals · Delegated access](../Portals/Delegated-access.md) | `portals.portal_mandate` | Access coordinator | Relationship owner | company |
| M37.02 | [Portals · Customer self-service](../Portals/Customer-self-service.md) | `portals.customer_request` | Customer contact | Account owner | company |
| M37.03 | [Portals · Supplier collaboration](../Portals/Supplier-collaboration.md) | `portals.supplier_submission` | Supplier representative | Buyer | company |
| M37.04 | [Portals · Employee self-service](../Portals/Employee-self-service.md) | `portals.staff_request` | Employee | HR reviewer | company |
| M38.01 | [Contract-Billing · Customer service agreements](../Contract-Billing/Customer-service-agreements.md) | `contract_billing.customer_contract` | Contract officer | Commercial manager | company |
| M38.02 | [Contract-Billing · Usage and allowances](../Contract-Billing/Usage-and-allowances.md) | `contract_billing.usage_period` | Usage analyst | Billing lead | company |
| M38.03 | [Contract-Billing · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) | `contract_billing.billing_cycle` | Billing officer | Finance manager | company |
| M38.04 | [Contract-Billing · Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md) | `contract_billing.contract_amendment` | Contract officer | Commercial manager | company |
| M39.01 | [Strategy · Objectives and targets](../Strategy/Objectives-and-targets.md) | `strategy.objective` | Strategy analyst | Executive sponsor | company |
| M39.02 | [Strategy · Investment proposals](../Strategy/Investment-proposals.md) | `strategy.investment` | Business sponsor | Investment committee | company |
| M39.03 | [Strategy · Portfolio selection](../Strategy/Portfolio-selection.md) | `strategy.portfolio` | Portfolio planner | Steering committee | company |
| M39.04 | [Strategy · Benefits review](../Strategy/Benefits-review.md) | `strategy.benefit_review` | Benefits analyst | Independent reviewer | company |
