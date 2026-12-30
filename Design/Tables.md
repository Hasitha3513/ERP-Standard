<!-- LK ERP submodule design -->
# Database catalogue

[Design conventions](Data-Contract.md) · [ERP index](../README.md)

Open the owner to see each field, type, nullability, restriction and foreign key. Business keys below are relative to the scope. The field count includes inherited columns.

| Table | ID | Owner | Fields | Scope | Business key |
|---|---|---|---:|---|---|
| `accepted_service` | M21.07 | [Procurement · Service acceptance](../Procurement/Service-acceptance.md) | 16 | company | `service_receipt_id, line_no` |
| `access_campaign` | M02.07 | [Identity · Access recertification](../Identity/Access-recertification.md) | 12 | tenant | `campaign_no` |
| `access_review` | M02.04 | [Identity · Role assignments](../Identity/Role-assignments.md) | 14 | tenant | `role_assignment_id, line_no` |
| `access_role` | M02.03 | [Identity · Roles and grants](../Identity/Roles-and-grants.md) | 11 | tenant | `role_code` |
| `account_mapping` | M08.01 | [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md) | 15 | company | `gl_account_id, line_no` |
| `adapter_run` | M33.04 | [Integrations · Bank and clock adapters](../Integrations/Bank-and-clock-adapters.md) | 16 | tenant | `adapter_id, line_no` |
| `adapter` | M33.04 | [Integrations · Bank and clock adapters](../Integrations/Bank-and-clock-adapters.md) | 13 | tenant | `adapter_code` |
| `advance_application` | M21.11 | [Procurement · Advance payments](../Procurement/Advance-payments.md) | 16 | company | `supplier_advance_id, line_no` |
| `advance_offset` | M13.03 | [Expenses · Reimbursement and recovery](../Expenses/Reimbursement-and-recovery.md) | 16 | company | `expense_settlement_id, line_no` |
| `agreement_line` | M18.02 | [Sales · Sales agreements](../Sales/Sales-agreements.md) | 16 | company | `sales_agreement_id, line_no` |
| `allocation_run` | M08.12 | [Accounts · Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md) | 14 | company | `run_no` |
| `allocation_share` | M08.12 | [Accounts · Cost allocation and overheads](../Accounts/Cost-allocation-and-overheads.md) | 16 | company | `allocation_run_id, line_no` |
| `amendment_impact` | M38.04 | [Contract-Billing · Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md) | 17 | company | `contract_amendment_id, line_no` |
| `annual_total` | M16.10 | [Payroll · Annual reconciliation and employee statements](../Payroll/Annual-reconciliation-and-employee-statements.md) | 18 | company | `pay_year_review_id, line_no` |
| `ap_allocation` | M08.04 | [Accounts · Payables](../Accounts/Payables.md) | 17 | company | `payable_id, line_no` |
| `api_client` | M33.01 | [Integrations · API clients and scopes](../Integrations/API-clients-and-scopes.md) | 13 | tenant | `client_no` |
| `api_scope` | M33.01 | [Integrations · API clients and scopes](../Integrations/API-clients-and-scopes.md) | 14 | tenant | `api_client_id, line_no` |
| `apit_profile` | M16.04 | [Payroll · APIT](../Payroll/APIT.md) | 15 | company | `profile_no` |
| `apit_result` | M16.04 | [Payroll · APIT](../Payroll/APIT.md) | 18 | company | `apit_profile_id, line_no` |
| `application` | M14.02 | [HR · Recruitment](../HR/Recruitment.md) | 17 | company | `candidate_id, line_no` |
| `appraisal` | M14.09 | [HR · Performance reviews](../HR/Performance-reviews.md) | 15 | company | `appraisal_no` |
| `approval_band` | M04.01 | [Workflow · Approval policies](../Workflow/Approval-policies.md) | 14 | tenant | `approval_policy_id, line_no` |
| `approval_case` | M04.02 | [Workflow · Approval inbox](../Workflow/Approval-inbox.md) | 15 | tenant | `case_no` |
| `approval_history` | M04.02 | [Workflow · Approval inbox](../Workflow/Approval-inbox.md) | 15 | tenant | `approval_case_id, line_no` |
| `approval_policy` | M04.01 | [Workflow · Approval policies](../Workflow/Approval-policies.md) | 12 | tenant | `policy_code, revision` |
| `approval_task` | M04.02 | [Workflow · Approval inbox](../Workflow/Approval-inbox.md) | 15 | tenant | `approval_case_id, line_no` |
| `ar_allocation` | M08.03 | [Accounts · Receivables](../Accounts/Receivables.md) | 17 | company | `receivable_id, line_no` |
| `assessment` | M14.03 | [HR · Interviews and offers](../HR/Interviews-and-offers.md) | 16 | company | `interview_id, line_no` |
| `asset_adjustment` | M12.05 | [Assets · Impairment and disposal](../Assets/Impairment-and-disposal.md) | 16 | company | `asset_event_id, line_no` |
| `asset_book` | M12.02 | [Assets · Depreciation books](../Assets/Depreciation-books.md) | 16 | company | `book_ref` |
| `asset_check` | M12.03 | [Assets · Custody and verification](../Assets/Custody-and-verification.md) | 16 | company | `asset_transfer_id, line_no` |
| `asset_event` | M12.05 | [Assets · Impairment and disposal](../Assets/Impairment-and-disposal.md) | 16 | company | `event_no` |
| `asset_location` | M12.01 | [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md) | 15 | company | `asset_id, line_no` |
| `asset_survey` | M12.06 | [Assets · Physical inventory and missing assets](../Assets/Physical-inventory-and-missing-assets.md) | 14 | company | `survey_no` |
| `asset_transfer` | M12.03 | [Assets · Custody and verification](../Assets/Custody-and-verification.md) | 15 | company | `transfer_no` |
| `asset` | M12.01 | [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md) | 17 | company | `tag` |
| `audit_event` | M31.06 | [Compliance · Audit trail and evidence](../Compliance/Audit-trail-and-evidence.md) | 19 | tenant | `audit_stream_id, line_no` |
| `audit_finding` | M31.04 | [Compliance · Audit and findings](../Compliance/Audit-and-findings.md) | 18 | company | `audit_id, line_no` |
| `audit_stream` | M31.06 | [Compliance · Audit trail and evidence](../Compliance/Audit-trail-and-evidence.md) | 12 | tenant | `stream_code` |
| `audit` | M31.04 | [Compliance · Audit and findings](../Compliance/Audit-and-findings.md) | 15 | company | `audit_no` |
| `bank_account` | M10.01 | [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md) | 17 | company | `account_code` |
| `bank_guarantee` | M10.09 | [Treasury · Bank guarantees](../Treasury/Bank-guarantees.md) | 17 | company | `guarantee_no` |
| `bank_match` | M10.05 | [Treasury · Bank reconciliation](../Treasury/Bank-reconciliation.md) | 16 | company | `statement_id, line_no` |
| `bank_transfer` | M10.04 | [Treasury · Transfers and cheques](../Treasury/Transfers-and-cheques.md) | 16 | company | `transfer_no` |
| `bank_verification` | M10.01 | [Treasury · Bank accounts and beneficiaries](../Treasury/Bank-accounts-and-beneficiaries.md) | 16 | company | `bank_account_id, line_no` |
| `benefit_enrolment` | M14.14 | [HR · Benefits and dependants](../HR/Benefits-and-dependants.md) | 18 | company | `benefit_plan_id, line_no` |
| `benefit_plan` | M14.14 | [HR · Benefits and dependants](../HR/Benefits-and-dependants.md) | 15 | company | `plan_no` |
| `benefit_review` | M39.04 | [Strategy · Benefits review](../Strategy/Benefits-review.md) | 15 | company | `review_no` |
| `benefit_share` | M39.04 | [Strategy · Benefits review](../Strategy/Benefits-review.md) | 15 | company | `benefit_review_id, line_no` |
| `bid` | M21.03 | [Procurement · Tenders and bid evaluation](../Procurement/Tenders-and-bid-evaluation.md) | 18 | company | `tender_id, line_no` |
| `bill_line` | M21.08 | [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md) | 19 | company | `supplier_bill_id, line_no` |
| `billing_cycle` | M38.03 | [Contract-Billing · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) | 15 | company | `cycle_no` |
| `billing_line` | M07.03 | [Billing · Provider invoices and credits](../Billing/Provider-invoices-and-credits.md) | 15 | provider | `provider_invoice_id, line_no` |
| `billing_resolution` | M07.05 | [Billing · Provider disputes and adjustments](../Billing/Provider-disputes-and-adjustments.md) | 14 | provider | `provider_dispute_id, line_no` |
| `bin_move` | M23.03 | [Warehouse · Bin replenishment](../Warehouse/Bin-replenishment.md) | 17 | company | `bin_transfer_id, line_no` |
| `bin_transfer` | M23.03 | [Warehouse · Bin replenishment](../Warehouse/Bin-replenishment.md) | 15 | company | `task_no` |
| `bin` | M23.01 | [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md) | 18 | company | `warehouse_id, line_no` |
| `bom_item` | M26.02 | [Manufacturing · Bills of materials](../Manufacturing/Bills-of-materials.md) | 17 | company | `bom_id, line_no` |
| `bom` | M26.02 | [Manufacturing · Bills of materials](../Manufacturing/Bills-of-materials.md) | 17 | company | `bom_no, revision` |
| `booking_unit` | M36.02 | [Rentals · Reservations and deposits](../Rentals/Reservations-and-deposits.md) | 17 | company | `rental_booking_id, line_no` |
| `boq_item` | M28.01 | [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md) | 18 | company | `project_id, line_no` |
| `branch` | M03.01 | [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md) | 14 | tenant | `company_id, line_no` |
| `breakdown` | M25.03 | [Maintenance · Breakdowns and downtime](../Maintenance/Breakdowns-and-downtime.md) | 15 | company | `fault_no` |
| `budget_approval` | M11.01 | [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md) | 16 | company | `budget_id, line_no` |
| `budget_change` | M11.03 | [Budgeting · Revisions and forecasts](../Budgeting/Revisions-and-forecasts.md) | 15 | company | `change_no` |
| `budget_delta` | M11.03 | [Budgeting · Revisions and forecasts](../Budgeting/Revisions-and-forecasts.md) | 15 | company | `budget_change_id, line_no` |
| `budget_line` | M11.01 | [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md) | 16 | company | `budget_id, line_no` |
| `budget` | M11.01 | [Budgeting · Budget scenarios](../Budgeting/Budget-scenarios.md) | 16 | company | `budget_no, revision` |
| `calendar_day` | M03.06 | [Master-Data · Calendars and holidays](../Master-Data/Calendars-and-holidays.md) | 14 | tenant | `calendar_id, line_no` |
| `calendar` | M03.06 | [Master-Data · Calendars and holidays](../Master-Data/Calendars-and-holidays.md) | 11 | tenant | `calendar_code` |
| `calibration_result` | M27.05 | [Quality · Instrument calibration](../Quality/Instrument-calibration.md) | 17 | company | `instrument_id, line_no` |
| `campaign_member` | M17.01 | [CRM · Campaigns and consent](../CRM/Campaigns-and-consent.md) | 17 | company | `campaign_id, line_no` |
| `campaign` | M17.01 | [CRM · Campaigns and consent](../CRM/Campaigns-and-consent.md) | 16 | company | `campaign_code` |
| `candidate` | M14.02 | [HR · Recruitment](../HR/Recruitment.md) | 16 | company | `candidate_no` |
| `capital_cost` | M12.01 | [Assets · Capitalization and asset register](../Assets/Capitalization-and-asset-register.md) | 16 | company | `asset_id, line_no` |
| `capture_batch` | M05.05 | [Documents · Inbound capture and classification](../Documents/Inbound-capture-and-classification.md) | 12 | tenant | `batch_no` |
| `captured_value` | M05.05 | [Documents · Inbound capture and classification](../Documents/Inbound-capture-and-classification.md) | 15 | tenant | `capture_batch_id, line_no` |
| `card_statement` | M13.04 | [Expenses · Corporate card reconciliation](../Expenses/Corporate-card-reconciliation.md) | 14 | company | `statement_no` |
| `card_transaction` | M13.04 | [Expenses · Corporate card reconciliation](../Expenses/Corporate-card-reconciliation.md) | 18 | company | `card_statement_id, line_no` |
| `cart_item` | M20.02 | [E-Commerce · Cart and checkout](../E-Commerce/Cart-and-checkout.md) | 16 | company | `cart_id, line_no` |
| `cart` | M20.02 | [E-Commerce · Cart and checkout](../E-Commerce/Cart-and-checkout.md) | 15 | company | `cart_no` |
| `case_access` | M14.11 | [HR · Grievances and discipline](../HR/Grievances-and-discipline.md) | 15 | company | `staff_case_id, line_no` |
| `case_hearing` | M14.11 | [HR · Grievances and discipline](../HR/Grievances-and-discipline.md) | 16 | company | `staff_case_id, line_no` |
| `cash_count` | M19.01 | [POS · Register shifts](../POS/Register-shifts.md) | 15 | company | `till_shift_id, line_no` |
| `cash_entry` | M10.02 | [Treasury · Cashbooks and petty cash](../Treasury/Cashbooks-and-petty-cash.md) | 18 | company | `cashbook_id, line_no` |
| `cash_forecast` | M10.07 | [Treasury · Cash forecasts](../Treasury/Cash-forecasts.md) | 15 | company | `forecast_no` |
| `cash_projection` | M10.07 | [Treasury · Cash forecasts](../Treasury/Cash-forecasts.md) | 17 | company | `cash_forecast_id, line_no` |
| `cashbook` | M10.02 | [Treasury · Cashbooks and petty cash](../Treasury/Cashbooks-and-petty-cash.md) | 15 | company | `book_no` |
| `centre_allocation` | M03.02 | [Master-Data · Cost centres](../Master-Data/Cost-centres.md) | 16 | company | `cost_centre_id, line_no` |
| `certificate` | M28.05 | [Projects · Milestones retention and handover](../Projects/Milestones-retention-and-handover.md) | 16 | company | `certificate_no` |
| `change_impact` | M34.03 | [Product-Lifecycle · Engineering change control](../Product-Lifecycle/Engineering-change-control.md) | 17 | company | `engineering_change_id, line_no` |
| `channel_choice` | M06.02 | [Notifications · Delivery preferences](../Notifications/Delivery-preferences.md) | 14 | tenant | `preference_id, line_no` |
| `channel_item` | M20.04 | [E-Commerce · Marketplace orders](../E-Commerce/Marketplace-orders.md) | 17 | company | `channel_order_id, line_no` |
| `channel_order` | M20.04 | [E-Commerce · Marketplace orders](../E-Commerce/Marketplace-orders.md) | 15 | company | `channel_id, external_order_key` |
| `channel` | M20.01 | [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md) | 14 | company | `channel_code` |
| `chargeback_step` | M20.06 | [E-Commerce · Chargebacks and disputes](../E-Commerce/Chargebacks-and-disputes.md) | 17 | company | `chargeback_id, line_no` |
| `chargeback` | M20.06 | [E-Commerce · Chargebacks and disputes](../E-Commerce/Chargebacks-and-disputes.md) | 15 | company | `case_no` |
| `clearance` | M14.13 | [HR · Offboarding](../HR/Offboarding.md) | 17 | company | `separation_id, line_no` |
| `clock_device` | M15.02 | [Attendance · Clock imports](../Attendance/Clock-imports.md) | 15 | company | `device_code` |
| `close_check` | M08.08 | [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md) | 16 | company | `fiscal_period_id, line_no` |
| `cod_event` | M24.07 | [Transport · Cash on delivery](../Transport/Cash-on-delivery.md) | 18 | company | `cod_sheet_id, line_no` |
| `cod_sheet` | M24.07 | [Transport · Cash on delivery](../Transport/Cash-on-delivery.md) | 14 | company | `sheet_no` |
| `collection_action` | M07.04 | [Billing · Collections and grace periods](../Billing/Collections-and-grace-periods.md) | 14 | provider | `collection_case_id, line_no` |
| `collection_case` | M07.04 | [Billing · Collections and grace periods](../Billing/Collections-and-grace-periods.md) | 12 | provider | `collection_no` |
| `collection_plan` | M08.09 | [Accounts · Collections and payment promises](../Accounts/Collections-and-payment-promises.md) | 15 | company | `plan_no` |
| `commitment_event` | M11.02 | [Budgeting · Reservations and commitments](../Budgeting/Reservations-and-commitments.md) | 16 | company | `commitment_id, line_no` |
| `commitment` | M11.02 | [Budgeting · Reservations and commitments](../Budgeting/Reservations-and-commitments.md) | 15 | company | `commitment_no` |
| `company_registration` | M03.01 | [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md) | 14 | tenant | `company_id, line_no` |
| `company` | M03.01 | [Master-Data · Companies and branches](../Master-Data/Companies-and-branches.md) | 13 | tenant | `company_code` |
| `compatibility_test` | M33.07 | [Integrations · Interface version changes](../Integrations/Interface-version-changes.md) | 14 | tenant | `interface_release_id, line_no` |
| `complaint` | M29.05 | [Service · Complaints and knowledge articles](../Service/Complaints-and-knowledge-articles.md) | 15 | company | `complaint_no` |
| `concept_trial` | M34.01 | [Product-Lifecycle · Concept and feasibility](../Product-Lifecycle/Concept-and-feasibility.md) | 16 | company | `concept_id, line_no` |
| `concept` | M34.01 | [Product-Lifecycle · Concept and feasibility](../Product-Lifecycle/Concept-and-feasibility.md) | 14 | company | `concept_no` |
| `config_change` | M01.05 | [Platform · Configuration releases and rollback](../Platform/Configuration-releases-and-rollback.md) | 14 | provider | `config_release_id, line_no` |
| `config_release` | M01.05 | [Platform · Configuration releases and rollback](../Platform/Configuration-releases-and-rollback.md) | 12 | provider | `release_no` |
| `consent_history` | M06.02 | [Notifications · Delivery preferences](../Notifications/Delivery-preferences.md) | 15 | tenant | `preference_id, line_no` |
| `consignment_line` | M22.08 | [Inventory · Consignment ownership](../Inventory/Consignment-ownership.md) | 17 | company | `consignment_id, line_no` |
| `consignment` | M22.08 | [Inventory · Consignment ownership](../Inventory/Consignment-ownership.md) | 15 | company | `agreement_no` |
| `consolidation_entry` | M08.07 | [Accounts · Intercompany and consolidation](../Accounts/Intercompany-and-consolidation.md) | 16 | tenant | `consolidation_id, line_no` |
| `consolidation` | M08.07 | [Accounts · Intercompany and consolidation](../Accounts/Intercompany-and-consolidation.md) | 12 | tenant | `group_run_no` |
| `contact` | M17.03 | [CRM · Contacts and activities](../CRM/Contacts-and-activities.md) | 16 | company | `contact_no` |
| `continuity_plan` | M31.07 | [Compliance · Business continuity and recovery exercises](../Compliance/Business-continuity-and-recovery-exercises.md) | 15 | company | `plan_no` |
| `contract_amendment` | M38.04 | [Contract-Billing · Renewal pause and cancellation](../Contract-Billing/Renewal-pause-and-cancellation.md) | 15 | company | `amendment_no` |
| `contract_charge` | M38.01 | [Contract-Billing · Customer service agreements](../Contract-Billing/Customer-service-agreements.md) | 19 | company | `customer_contract_id, line_no` |
| `contract_revision` | M14.06 | [HR · Contracts and appointments](../HR/Contracts-and-appointments.md) | 17 | company | `employment_id, line_no` |
| `control` | M31.01 | [Compliance · Risk and controls](../Compliance/Risk-and-controls.md) | 17 | company | `risk_id, line_no` |
| `conversion` | M03.05 | [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md) | 15 | tenant | `unit_id, line_no` |
| `corrective_action` | M27.03 | [Quality · Nonconformance and CAPA](../Quality/Nonconformance-and-CAPA.md) | 17 | company | `nonconformance_id, line_no` |
| `cost_centre` | M03.02 | [Master-Data · Cost centres](../Master-Data/Cost-centres.md) | 14 | company | `centre_code` |
| `cost_consumption` | M22.05 | [Inventory · Costing and valuation](../Inventory/Costing-and-valuation.md) | 16 | company | `cost_layer_id, line_no` |
| `cost_element` | M26.07 | [Manufacturing · WIP and production costing](../Manufacturing/WIP-and-production-costing.md) | 18 | company | `job_cost_id, line_no` |
| `cost_layer` | M22.05 | [Inventory · Costing and valuation](../Inventory/Costing-and-valuation.md) | 16 | company | `layer_no` |
| `count_line` | M22.06 | [Inventory · Physical counts](../Inventory/Physical-counts.md) | 19 | company | `stock_count_id, line_no` |
| `course` | M14.10 | [HR · Learning and certifications](../HR/Learning-and-certifications.md) | 15 | company | `course_code` |
| `covered_unit` | M29.01 | [Service · Contracts and warranty](../Service/Contracts-and-warranty.md) | 17 | company | `service_contract_id, line_no` |
| `credit_note` | M18.07 | [Sales · Returns and credit notes](../Sales/Returns-and-credit-notes.md) | 16 | company | `sales_return_id, line_no` |
| `credit_profile` | M18.03 | [Sales · Credit control](../Sales/Credit-control.md) | 14 | company | `credit_no` |
| `credit_review` | M18.03 | [Sales · Credit control](../Sales/Credit-control.md) | 17 | company | `credit_profile_id, line_no` |
| `cross_dock` | M23.07 | [Warehouse · Cross docking](../Warehouse/Cross-docking.md) | 14 | company | `task_no` |
| `customer_contract` | M38.01 | [Contract-Billing · Customer service agreements](../Contract-Billing/Customer-service-agreements.md) | 17 | company | `contract_no` |
| `customer_receipt` | M10.08 | [Treasury · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md) | 18 | company | `receipt_no` |
| `customer_reply` | M37.02 | [Portals · Customer self-service](../Portals/Customer-self-service.md) | 16 | company | `customer_request_id, line_no` |
| `customer_request` | M37.02 | [Portals · Customer self-service](../Portals/Customer-self-service.md) | 15 | company | `request_no` |
| `customs_entry` | M30.03 | [Trade · Customs and duties](../Trade/Customs-and-duties.md) | 15 | company | `entry_no` |
| `cycle_charge` | M38.03 | [Contract-Billing · Recurring invoices and proration](../Contract-Billing/Recurring-invoices-and-proration.md) | 19 | company | `billing_cycle_id, line_no` |
| `cycle_plan` | M23.06 | [Warehouse · Cycle counts](../Warehouse/Cycle-counts.md) | 14 | company | `plan_code` |
| `cycle_task` | M23.06 | [Warehouse · Cycle counts](../Warehouse/Cycle-counts.md) | 17 | company | `cycle_plan_id, line_no` |
| `dashboard` | M32.02 | [Reporting · Dashboards and drilldown](../Reporting/Dashboards-and-drilldown.md) | 14 | company | `dashboard_code` |
| `deal_stage` | M17.04 | [CRM · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md) | 16 | company | `opportunity_id, line_no` |
| `debt_action` | M08.10 | [Accounts · Impairment and write-offs](../Accounts/Impairment-and-write-offs.md) | 17 | company | `debt_assessment_id, line_no` |
| `debt_assessment` | M08.10 | [Accounts · Impairment and write-offs](../Accounts/Impairment-and-write-offs.md) | 15 | company | `assessment_no` |
| `declaration_line` | M30.03 | [Trade · Customs and duties](../Trade/Customs-and-duties.md) | 19 | company | `customs_entry_id, line_no` |
| `deferral_slice` | M08.05 | [Accounts · Accruals and prepayments](../Accounts/Accruals-and-prepayments.md) | 15 | company | `deferral_id, line_no` |
| `deferral` | M08.05 | [Accounts · Accruals and prepayments](../Accounts/Accruals-and-prepayments.md) | 17 | company | `schedule_no` |
| `delegated_action` | M04.03 | [Workflow · Delegation](../Workflow/Delegation.md) | 13 | tenant | `delegation_id, line_no` |
| `delegation` | M04.03 | [Workflow · Delegation](../Workflow/Delegation.md) | 13 | tenant | `delegation_no` |
| `delivery_attempt` | M06.03 | [Notifications · Dispatch and receipts](../Notifications/Dispatch-and-receipts.md) | 15 | tenant | `delivery_message_id, line_no` |
| `delivery_detail` | M24.05 | [Transport · Proof of delivery](../Transport/Proof-of-delivery.md) | 18 | company | `delivery_stop_id, line_no` |
| `delivery_message` | M06.03 | [Notifications · Dispatch and receipts](../Notifications/Dispatch-and-receipts.md) | 12 | tenant | `event_key` |
| `delivery_stop` | M24.05 | [Transport · Proof of delivery](../Transport/Proof-of-delivery.md) | 16 | company | `stop_no` |
| `demand_plan` | M35.01 | [Planning · Demand forecasts](../Planning/Demand-forecasts.md) | 15 | company | `forecast_no` |
| `depreciation` | M12.02 | [Assets · Depreciation books](../Assets/Depreciation-books.md) | 16 | company | `asset_book_id, line_no` |
| `design_record` | M34.02 | [Product-Lifecycle · Design revisions](../Product-Lifecycle/Design-revisions.md) | 13 | company | `design_no` |
| `design_version` | M34.02 | [Product-Lifecycle · Design revisions](../Product-Lifecycle/Design-revisions.md) | 18 | company | `design_record_id, line_no` |
| `direct_delivery` | M18.09 | [Sales · Direct shipment](../Sales/Direct-shipment.md) | 17 | company | `direct_order_id, line_no` |
| `direct_order` | M18.09 | [Sales · Direct shipment](../Sales/Direct-shipment.md) | 14 | company | `direct_no` |
| `dock_link` | M23.07 | [Warehouse · Cross docking](../Warehouse/Cross-docking.md) | 16 | company | `cross_dock_id, line_no` |
| `document_check` | M30.05 | [Trade · Document discrepancies](../Trade/Document-discrepancies.md) | 17 | company | `trade_discrepancy_id, line_no` |
| `document` | M05.01 | [Documents · Attachments and versions](../Documents/Attachments-and-versions.md) | 14 | tenant | `document_no` |
| `downtime` | M25.03 | [Maintenance · Breakdowns and downtime](../Maintenance/Breakdowns-and-downtime.md) | 16 | company | `breakdown_id, line_no` |
| `driver_availability` | M24.02 | [Transport · Driver qualifications](../Transport/Driver-qualifications.md) | 15 | company | `driver_id, line_no` |
| `driver_class` | M24.02 | [Transport · Driver qualifications](../Transport/Driver-qualifications.md) | 16 | company | `driver_id, line_no` |
| `driver` | M24.02 | [Transport · Driver qualifications](../Transport/Driver-qualifications.md) | 15 | company | `driver_no` |
| `emergency_contact` | M14.05 | [HR · Employee profiles](../HR/Employee-profiles.md) | 16 | company | `employee_id, line_no` |
| `employee_bank` | M14.05 | [HR · Employee profiles](../HR/Employee-profiles.md) | 16 | company | `employee_id, line_no` |
| `employee_identity` | M14.05 | [HR · Employee profiles](../HR/Employee-profiles.md) | 16 | company | `employee_id, line_no` |
| `employee` | M14.05 | [HR · Employee profiles](../HR/Employee-profiles.md) | 17 | company | `employee_no` |
| `employment_assignment` | M14.06 | [HR · Contracts and appointments](../HR/Contracts-and-appointments.md) | 17 | company | `employment_id, line_no` |
| `employment` | M14.06 | [HR · Contracts and appointments](../HR/Contracts-and-appointments.md) | 18 | company | `contract_no` |
| `engineering_change` | M34.03 | [Product-Lifecycle · Engineering change control](../Product-Lifecycle/Engineering-change-control.md) | 14 | company | `change_no` |
| `enrolment` | M14.10 | [HR · Learning and certifications](../HR/Learning-and-certifications.md) | 18 | company | `course_id, line_no` |
| `entitlement` | M01.02 | [Platform · Module entitlements](../Platform/Module-entitlements.md) | 13 | provider | `grant_no` |
| `equipment` | M25.01 | [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md) | 16 | company | `equipment_no` |
| `escalation_rule` | M04.04 | [Workflow · Escalations and reminders](../Workflow/Escalations-and-reminders.md) | 11 | tenant | `rule_code` |
| `escalation_step` | M04.04 | [Workflow · Escalations and reminders](../Workflow/Escalations-and-reminders.md) | 14 | tenant | `escalation_rule_id, line_no` |
| `event_stream` | M33.06 | [Integrations · Transactional outbox](../Integrations/Transactional-outbox.md) | 11 | tenant | `stream_code` |
| `exception_step` | M04.05 | [Workflow · Exception handling and substitutes](../Workflow/Exception-handling-and-substitutes.md) | 14 | tenant | `process_exception_id, line_no` |
| `exit_artifact` | M01.04 | [Platform · Suspension and exit](../Platform/Suspension-and-exit.md) | 14 | provider | `tenant_exit_id, line_no` |
| `expense_claim` | M13.02 | [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md) | 15 | company | `claim_no` |
| `expense_item` | M13.02 | [Expenses · Receipts and mileage claims](../Expenses/Receipts-and-mileage-claims.md) | 18 | company | `expense_claim_id, line_no` |
| `expense_settlement` | M13.03 | [Expenses · Reimbursement and recovery](../Expenses/Reimbursement-and-recovery.md) | 14 | company | `settlement_no` |
| `fallback_route` | M06.04 | [Notifications · Delivery escalation and fallback](../Notifications/Delivery-escalation-and-fallback.md) | 14 | tenant | `notice_policy_id, line_no` |
| `field_definition` | M03.09 | [Master-Data · Custom fields and numbering](../Master-Data/Custom-fields-and-numbering.md) | 16 | company | `record_profile_id, line_no` |
| `field_visit` | M29.03 | [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md) | 16 | company | `visit_no` |
| `file_revision` | M05.01 | [Documents · Attachments and versions](../Documents/Attachments-and-versions.md) | 16 | tenant | `document_id, line_no` |
| `filing_event` | M09.06 | [Tax · Returns and payments](../Tax/Returns-and-payments.md) | 17 | company | `tax_return_id, line_no` |
| `final_pay` | M16.08 | [Payroll · Final pay and gratuity](../Payroll/Final-pay-and-gratuity.md) | 15 | company | `settlement_no` |
| `fiscal_period` | M08.08 | [Accounts · Period close and statements](../Accounts/Period-close-and-statements.md) | 14 | company | `period_code` |
| `fleet_incident` | M24.09 | [Transport · Accidents and claims](../Transport/Accidents-and-claims.md) | 16 | company | `incident_no` |
| `forecast_bucket` | M35.01 | [Planning · Demand forecasts](../Planning/Demand-forecasts.md) | 18 | company | `demand_plan_id, line_no` |
| `forecast_round` | M11.04 | [Budgeting · Rolling forecasts and scenarios](../Budgeting/Rolling-forecasts-and-scenarios.md) | 14 | company | `round_no` |
| `freight_charge` | M24.08 | [Transport · Carrier freight](../Transport/Carrier-freight.md) | 18 | company | `freight_contract_id, line_no` |
| `freight_contract` | M24.08 | [Transport · Carrier freight](../Transport/Carrier-freight.md) | 15 | company | `contract_no` |
| `fulfilment_line` | M18.05 | [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md) | 17 | company | `fulfilment_id, line_no` |
| `fulfilment` | M18.05 | [Sales · Fulfilment and delivery](../Sales/Fulfilment-and-delivery.md) | 15 | company | `dispatch_no` |
| `fund_membership` | M16.05 | [Payroll · EPF and ETF](../Payroll/EPF-and-ETF.md) | 16 | company | `fund_no` |
| `fund_result` | M16.05 | [Payroll · EPF and ETF](../Payroll/EPF-and-ETF.md) | 17 | company | `fund_membership_id, line_no` |
| `fx_quote` | M03.08 | [Master-Data · Exchange rates](../Master-Data/Exchange-rates.md) | 14 | tenant | `fx_series_id, line_no` |
| `fx_series` | M03.08 | [Master-Data · Exchange rates](../Master-Data/Exchange-rates.md) | 12 | tenant | `pair_code` |
| `gateway_event` | M20.03 | [E-Commerce · Gateway payments and refunds](../E-Commerce/Gateway-payments-and-refunds.md) | 17 | company | `gateway_payment_id, line_no` |
| `gateway_payment` | M20.03 | [E-Commerce · Gateway payments and refunds](../E-Commerce/Gateway-payments-and-refunds.md) | 16 | company | `payment_key` |
| `gl_account` | M08.01 | [Accounts · Chart of accounts](../Accounts/Chart-of-accounts.md) | 15 | company | `account_code` |
| `goods_receipt` | M21.06 | [Procurement · Goods receipts](../Procurement/Goods-receipts.md) | 15 | company | `grn_no` |
| `grant_review` | M02.07 | [Identity · Access recertification](../Identity/Access-recertification.md) | 15 | tenant | `access_campaign_id, line_no` |
| `grn_line` | M21.06 | [Procurement · Goods receipts](../Procurement/Goods-receipts.md) | 17 | company | `goods_receipt_id, line_no` |
| `guarantee_event` | M10.09 | [Treasury · Bank guarantees](../Treasury/Bank-guarantees.md) | 16 | company | `bank_guarantee_id, line_no` |
| `handling_unit` | M23.02 | [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md) | 15 | company | `label_no` |
| `hook_attempt` | M33.02 | [Integrations · Webhooks and events](../Integrations/Webhooks-and-events.md) | 15 | tenant | `webhook_id, line_no` |
| `identity_provider` | M02.01 | [Identity · Federation and sign-in](../Identity/Federation-and-sign-in.md) | 13 | tenant | `provider_code` |
| `import_batch` | M33.03 | [Integrations · CSV imports and mapping](../Integrations/CSV-imports-and-mapping.md) | 13 | tenant | `batch_no` |
| `import_row` | M33.03 | [Integrations · CSV imports and mapping](../Integrations/CSV-imports-and-mapping.md) | 15 | tenant | `import_batch_id, line_no` |
| `incentive_line` | M18.08 | [Sales · Commissions and rebates](../Sales/Commissions-and-rebates.md) | 18 | company | `incentive_plan_id, line_no` |
| `incentive_plan` | M18.08 | [Sales · Commissions and rebates](../Sales/Commissions-and-rebates.md) | 15 | company | `plan_no` |
| `incident_action` | M31.03 | [Compliance · Incidents and safety](../Compliance/Incidents-and-safety.md) | 17 | company | `incident_id, line_no` |
| `incident` | M31.03 | [Compliance · Incidents and safety](../Compliance/Incidents-and-safety.md) | 16 | company | `incident_no` |
| `income_workpaper` | M09.05 | [Tax · Income tax workpapers](../Tax/Income-tax-workpapers.md) | 14 | company | `workpaper_no` |
| `inspection` | M27.02 | [Quality · Inspections](../Quality/Inspections.md) | 16 | company | `inspection_no` |
| `instalment` | M10.06 | [Treasury · Loans and financing](../Treasury/Loans-and-financing.md) | 17 | company | `loan_id, line_no` |
| `instrument_event` | M10.04 | [Treasury · Transfers and cheques](../Treasury/Transfers-and-cheques.md) | 17 | company | `bank_transfer_id, line_no` |
| `instrument` | M27.05 | [Quality · Instrument calibration](../Quality/Instrument-calibration.md) | 14 | company | `instrument_code` |
| `insurance_claim` | M24.09 | [Transport · Accidents and claims](../Transport/Accidents-and-claims.md) | 18 | company | `fleet_incident_id, line_no` |
| `integration_job` | M33.05 | [Integrations · Retries and reconciliation](../Integrations/Retries-and-reconciliation.md) | 14 | tenant | `job_key` |
| `interaction` | M17.03 | [CRM · Contacts and activities](../CRM/Contacts-and-activities.md) | 17 | company | `contact_id, line_no` |
| `interface_release` | M33.07 | [Integrations · Interface version changes](../Integrations/Interface-version-changes.md) | 12 | tenant | `release_no` |
| `interview` | M14.03 | [HR · Interviews and offers](../HR/Interviews-and-offers.md) | 15 | company | `interview_no` |
| `investment_option` | M39.02 | [Strategy · Investment proposals](../Strategy/Investment-proposals.md) | 17 | company | `investment_id, line_no` |
| `investment` | M39.02 | [Strategy · Investment proposals](../Strategy/Investment-proposals.md) | 15 | company | `proposal_no` |
| `invoice_line` | M18.06 | [Sales · Customer invoicing](../Sales/Customer-invoicing.md) | 19 | company | `sales_invoice_id, line_no` |
| `invoice_tax` | M18.06 | [Sales · Customer invoicing](../Sales/Customer-invoicing.md) | 16 | company | `sales_invoice_id, line_no` |
| `job_attempt` | M33.05 | [Integrations · Retries and reconciliation](../Integrations/Retries-and-reconciliation.md) | 16 | tenant | `integration_job_id, line_no` |
| `job_cost` | M26.07 | [Manufacturing · WIP and production costing](../Manufacturing/WIP-and-production-costing.md) | 15 | company | `costing_no` |
| `job_offer` | M14.04 | [HR · Employment offers](../HR/Employment-offers.md) | 17 | company | `offer_no` |
| `journal_evidence` | M08.02 | [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md) | 14 | company | `journal_id, line_no` |
| `journal_line` | M08.02 | [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md) | 19 | company | `journal_id, line_no` |
| `journal` | M08.02 | [Accounts · Journals and reversals](../Accounts/Journals-and-reversals.md) | 18 | company | `journal_no` |
| `kit_component` | M22.09 | [Inventory · Kits and bundles](../Inventory/Kits-and-bundles.md) | 15 | company | `kit_definition_id, line_no` |
| `kit_definition` | M22.09 | [Inventory · Kits and bundles](../Inventory/Kits-and-bundles.md) | 14 | company | `kit_no` |
| `landed_allocation` | M30.04 | [Trade · Landed costs](../Trade/Landed-costs.md) | 17 | company | `landed_charge_id, line_no` |
| `landed_charge` | M30.04 | [Trade · Landed costs](../Trade/Landed-costs.md) | 17 | company | `charge_no` |
| `lead_consent` | M17.02 | [CRM · Leads and conversion](../CRM/Leads-and-conversion.md) | 16 | company | `lead_id, line_no` |
| `lead` | M17.02 | [CRM · Leads and conversion](../CRM/Leads-and-conversion.md) | 16 | company | `lead_no` |
| `lease_payment` | M12.04 | [Assets · Leases](../Assets/Leases.md) | 17 | company | `lease_id, line_no` |
| `lease` | M12.04 | [Assets · Leases](../Assets/Leases.md) | 16 | company | `contract_no` |
| `leave_account` | M15.05 | [Attendance · Leave balances and accruals](../Attendance/Leave-balances-and-accruals.md) | 15 | company | `account_no` |
| `leave_day` | M15.06 | [Attendance · Leave requests and absence](../Attendance/Leave-requests-and-absence.md) | 16 | company | `leave_request_id, line_no` |
| `leave_movement` | M15.05 | [Attendance · Leave balances and accruals](../Attendance/Leave-balances-and-accruals.md) | 17 | company | `leave_account_id, line_no` |
| `leave_request` | M15.06 | [Attendance · Leave requests and absence](../Attendance/Leave-requests-and-absence.md) | 16 | company | `request_no` |
| `legal_hold` | M05.04 | [Documents · Retention and legal holds](../Documents/Retention-and-legal-holds.md) | 14 | tenant | `retention_rule_id, line_no` |
| `levy_assessment` | M09.03 | [Tax · SSCL assessment](../Tax/SSCL-assessment.md) | 14 | company | `assessment_no` |
| `levy_base` | M09.03 | [Tax · SSCL assessment](../Tax/SSCL-assessment.md) | 18 | company | `levy_assessment_id, line_no` |
| `lineage_check` | M32.05 | [Reporting · Data lineage and quality](../Reporting/Data-lineage-and-quality.md) | 17 | company | `lineage_review_id, line_no` |
| `lineage_review` | M32.05 | [Reporting · Data lineage and quality](../Reporting/Data-lineage-and-quality.md) | 14 | company | `review_no` |
| `listing` | M20.01 | [E-Commerce · Online catalogue](../E-Commerce/Online-catalogue.md) | 18 | company | `channel_id, line_no` |
| `load_leg` | M24.10 | [Transport · Freight planning and route capacity](../Transport/Freight-planning-and-route-capacity.md) | 17 | company | `load_plan_id, line_no` |
| `load_plan` | M24.10 | [Transport · Freight planning and route capacity](../Transport/Freight-planning-and-route-capacity.md) | 14 | company | `plan_no` |
| `loan_recovery` | M16.02 | [Payroll · Loans and deductions](../Payroll/Loans-and-deductions.md) | 17 | company | `staff_loan_id, line_no` |
| `loan` | M10.06 | [Treasury · Loans and financing](../Treasury/Loans-and-financing.md) | 15 | company | `facility_no` |
| `login_attempt` | M02.01 | [Identity · Federation and sign-in](../Identity/Federation-and-sign-in.md) | 14 | tenant | `identity_provider_id, line_no` |
| `lot_disposition` | M27.02 | [Quality · Inspections](../Quality/Inspections.md) | 17 | company | `inspection_id, line_no` |
| `lot` | M22.01 | [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md) | 16 | company | `variant_id, lot_no` |
| `manifest_line` | M24.04 | [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md) | 17 | company | `trip_id, line_no` |
| `membership_scope` | M02.02 | [Identity · Memberships](../Identity/Memberships.md) | 13 | tenant | `membership_id, line_no` |
| `membership` | M02.02 | [Identity · Memberships](../Identity/Memberships.md) | 13 | tenant | `member_no` |
| `merge_alias` | M03.11 | [Master-Data · Duplicate resolution and stewardship](../Master-Data/Duplicate-resolution-and-stewardship.md) | 14 | tenant | `merge_case_id, line_no` |
| `merge_case` | M03.11 | [Master-Data · Duplicate resolution and stewardship](../Master-Data/Duplicate-resolution-and-stewardship.md) | 13 | tenant | `case_no` |
| `message_binding` | M06.01 | [Notifications · Message templates](../Notifications/Message-templates.md) | 13 | tenant | `message_template_id, line_no` |
| `message_receipt` | M33.05 | [Integrations · Retries and reconciliation](../Integrations/Retries-and-reconciliation.md) | 14 | tenant | `integration_job_id, line_no` |
| `message_revision` | M06.01 | [Notifications · Message templates](../Notifications/Message-templates.md) | 14 | tenant | `message_template_id, line_no` |
| `message_template` | M06.01 | [Notifications · Message templates](../Notifications/Message-templates.md) | 12 | tenant | `template_code` |
| `meter_reading` | M25.01 | [Maintenance · Equipment meters](../Maintenance/Equipment-meters.md) | 16 | company | `equipment_id, line_no` |
| `meter` | M07.02 | [Billing · Usage metering](../Billing/Usage-metering.md) | 12 | provider | `meter_code` |
| `metric_source` | M32.01 | [Reporting · Metrics and models](../Reporting/Metrics-and-models.md) | 17 | company | `metric_id, line_no` |
| `metric` | M32.01 | [Reporting · Metrics and models](../Reporting/Metrics-and-models.md) | 15 | company | `metric_code, revision` |
| `mitigation_step` | M28.06 | [Projects · Project risks and dependencies](../Projects/Project-risks-and-dependencies.md) | 17 | company | `project_risk_id, line_no` |
| `move_review` | M14.08 | [HR · Transfers and promotions](../HR/Transfers-and-promotions.md) | 16 | company | `staff_move_id, line_no` |
| `mrp_need` | M26.01 | [Manufacturing · Demand and MRP](../Manufacturing/Demand-and-MRP.md) | 19 | company | `mrp_run_id, line_no` |
| `mrp_run` | M26.01 | [Manufacturing · Demand and MRP](../Manufacturing/Demand-and-MRP.md) | 15 | company | `run_no` |
| `nonconformance` | M27.03 | [Quality · Nonconformance and CAPA](../Quality/Nonconformance-and-CAPA.md) | 15 | company | `case_no` |
| `notice_policy` | M06.04 | [Notifications · Delivery escalation and fallback](../Notifications/Delivery-escalation-and-fallback.md) | 12 | tenant | `policy_no` |
| `number_issue` | M03.10 | [Master-Data · Document sequences](../Master-Data/Document-sequences.md) | 16 | company | `number_series_id, line_no` |
| `number_series` | M03.10 | [Master-Data · Document sequences](../Master-Data/Document-sequences.md) | 15 | company | `series_code` |
| `objective_target` | M39.01 | [Strategy · Objectives and targets](../Strategy/Objectives-and-targets.md) | 17 | company | `objective_id, line_no` |
| `objective` | M39.01 | [Strategy · Objectives and targets](../Strategy/Objectives-and-targets.md) | 14 | company | `objective_no` |
| `obligation_task` | M31.02 | [Compliance · Policies and obligations](../Compliance/Policies-and-obligations.md) | 16 | company | `obligation_id, line_no` |
| `obligation` | M31.02 | [Compliance · Policies and obligations](../Compliance/Policies-and-obligations.md) | 15 | company | `obligation_no` |
| `offer_response` | M14.04 | [HR · Employment offers](../HR/Employment-offers.md) | 16 | company | `job_offer_id, line_no` |
| `onboarding_task` | M14.07 | [HR · Onboarding and probation](../HR/Onboarding-and-probation.md) | 17 | company | `onboarding_id, line_no` |
| `onboarding` | M14.07 | [HR · Onboarding and probation](../HR/Onboarding-and-probation.md) | 14 | company | `case_no` |
| `operation_result` | M26.04 | [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md) | 18 | company | `production_order_id, line_no` |
| `operation_slot` | M26.08 | [Manufacturing · Finite scheduling and sequencing](../Manufacturing/Finite-scheduling-and-sequencing.md) | 17 | company | `production_schedule_id, line_no` |
| `opportunity` | M17.04 | [CRM · Opportunities and pipeline](../CRM/Opportunities-and-pipeline.md) | 16 | company | `deal_no` |
| `order_address` | M18.04 | [Sales · Orders and backorders](../Sales/Orders-and-backorders.md) | 16 | company | `sales_order_id, line_no` |
| `order_revision` | M21.05 | [Procurement · Purchase orders](../Procurement/Purchase-orders.md) | 16 | company | `purchase_order_id, line_no` |
| `outbox_event` | M33.06 | [Integrations · Transactional outbox](../Integrations/Transactional-outbox.md) | 16 | tenant | `event_stream_id, line_no` |
| `overtime` | M15.04 | [Attendance · Overtime and premiums](../Attendance/Overtime-and-premiums.md) | 15 | company | `request_no` |
| `package_content` | M23.05 | [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md) | 16 | company | `package_id, line_no` |
| `package` | M23.05 | [Warehouse · Packing and staging](../Warehouse/Packing-and-staging.md) | 15 | company | `package_no` |
| `party_address` | M03.03 | [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md) | 15 | tenant | `party_id, line_no` |
| `party_role` | M03.03 | [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md) | 13 | tenant | `party_id, line_no` |
| `party` | M03.03 | [Master-Data · Parties and addresses](../Master-Data/Parties-and-addresses.md) | 13 | tenant | `party_no` |
| `pay_adjustment` | M16.03 | [Payroll · Variable pay and arrears](../Payroll/Variable-pay-and-arrears.md) | 16 | company | `adjustment_no` |
| `pay_advice` | M16.07 | [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md) | 17 | company | `pay_distribution_id, line_no` |
| `pay_component` | M16.01 | [Payroll · Salary structures](../Payroll/Salary-structures.md) | 16 | company | `component_code` |
| `pay_delta` | M16.03 | [Payroll · Variable pay and arrears](../Payroll/Variable-pay-and-arrears.md) | 17 | company | `pay_adjustment_id, line_no` |
| `pay_distribution` | M16.07 | [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md) | 14 | company | `distribution_no` |
| `pay_input` | M16.06 | [Payroll · Payroll processing](../Payroll/Payroll-processing.md) | 19 | company | `pay_run_id, line_no` |
| `pay_result` | M16.06 | [Payroll · Payroll processing](../Payroll/Payroll-processing.md) | 17 | company | `pay_run_id, line_no` |
| `pay_run` | M16.06 | [Payroll · Payroll processing](../Payroll/Payroll-processing.md) | 17 | company | `run_no, revision` |
| `pay_year_review` | M16.10 | [Payroll · Annual reconciliation and employee statements](../Payroll/Annual-reconciliation-and-employee-statements.md) | 14 | company | `review_no` |
| `payable` | M08.04 | [Accounts · Payables](../Accounts/Payables.md) | 17 | company | `payable_no` |
| `payment_batch` | M10.03 | [Treasury · Payment batches](../Treasury/Payment-batches.md) | 15 | company | `batch_no` |
| `payment_line` | M10.03 | [Treasury · Payment batches](../Treasury/Payment-batches.md) | 18 | company | `payment_batch_id, line_no` |
| `payout_line` | M20.05 | [E-Commerce · Settlement fees](../E-Commerce/Settlement-fees.md) | 17 | company | `payout_id, line_no` |
| `payout` | M20.05 | [E-Commerce · Settlement fees](../E-Commerce/Settlement-fees.md) | 15 | company | `payout_no` |
| `payslip_line` | M16.07 | [Payroll · Payslips and disbursement](../Payroll/Payslips-and-disbursement.md) | 17 | company | `pay_distribution_id, line_no` |
| `performance_goal` | M14.09 | [HR · Performance reviews](../HR/Performance-reviews.md) | 17 | company | `appraisal_id, line_no` |
| `performance_item` | M08.11 | [Accounts · Revenue recognition schedules](../Accounts/Revenue-recognition-schedules.md) | 17 | company | `revenue_plan_id, line_no` |
| `pick_task` | M23.04 | [Warehouse · Picking waves](../Warehouse/Picking-waves.md) | 18 | company | `pick_wave_id, line_no` |
| `pick_wave` | M23.04 | [Warehouse · Picking waves](../Warehouse/Picking-waves.md) | 14 | company | `wave_no` |
| `plan_change` | M07.01 | [Billing · Plans and subscriptions](../Billing/Plans-and-subscriptions.md) | 14 | provider | `subscription_id, line_no` |
| `planning_cycle` | M35.02 | [Planning · Sales and operations planning](../Planning/Sales-and-operations-planning.md) | 14 | company | `cycle_no` |
| `planning_gap` | M35.02 | [Planning · Sales and operations planning](../Planning/Sales-and-operations-planning.md) | 18 | company | `planning_cycle_id, line_no` |
| `po_line` | M21.05 | [Procurement · Purchase orders](../Procurement/Purchase-orders.md) | 18 | company | `purchase_order_id, line_no` |
| `portal_mandate` | M37.01 | [Portals · Delegated access](../Portals/Delegated-access.md) | 15 | company | `mandate_no` |
| `portal_scope` | M37.01 | [Portals · Delegated access](../Portals/Delegated-access.md) | 16 | company | `portal_mandate_id, line_no` |
| `portfolio_item` | M39.03 | [Strategy · Portfolio selection](../Strategy/Portfolio-selection.md) | 18 | company | `portfolio_id, line_no` |
| `portfolio` | M39.03 | [Strategy · Portfolio selection](../Strategy/Portfolio-selection.md) | 13 | company | `portfolio_no` |
| `pos_device` | M19.06 | [POS · Offline synchronization](../POS/Offline-synchronization.md) | 14 | company | `device_code` |
| `pos_item` | M19.02 | [POS · Scanning and checkout](../POS/Scanning-and-checkout.md) | 18 | company | `pos_sale_id, line_no` |
| `pos_payment` | M19.04 | [POS · Split tenders and vouchers](../POS/Split-tenders-and-vouchers.md) | 14 | company | `payment_no` |
| `pos_refund` | M19.05 | [POS · Refunds and voids](../POS/Refunds-and-voids.md) | 15 | company | `refund_no` |
| `pos_sale` | M19.02 | [POS · Scanning and checkout](../POS/Scanning-and-checkout.md) | 16 | company | `receipt_no` |
| `pos_tax` | M19.02 | [POS · Scanning and checkout](../POS/Scanning-and-checkout.md) | 16 | company | `pos_sale_id, line_no` |
| `pos_tender` | M19.04 | [POS · Split tenders and vouchers](../POS/Split-tenders-and-vouchers.md) | 17 | company | `pos_payment_id, line_no` |
| `position_budget` | M14.01 | [HR · Workforce planning](../HR/Workforce-planning.md) | 15 | company | `position_id, line_no` |
| `position` | M14.01 | [HR · Workforce planning](../HR/Workforce-planning.md) | 16 | company | `position_code` |
| `preference` | M06.02 | [Notifications · Delivery preferences](../Notifications/Delivery-preferences.md) | 12 | tenant | `preference_no` |
| `premium_segment` | M15.04 | [Attendance · Overtime and premiums](../Attendance/Overtime-and-premiums.md) | 17 | company | `overtime_id, line_no` |
| `price_band` | M03.07 | [Master-Data · Pricing and currencies](../Master-Data/Pricing-and-currencies.md) | 16 | company | `price_list_id, line_no` |
| `price_list` | M03.07 | [Master-Data · Pricing and currencies](../Master-Data/Pricing-and-currencies.md) | 15 | company | `list_code` |
| `print_template` | M05.02 | [Documents · Print templates](../Documents/Print-templates.md) | 12 | tenant | `template_code` |
| `privacy_action` | M31.05 | [Compliance · Privacy requests](../Compliance/Privacy-requests.md) | 17 | company | `privacy_request_id, line_no` |
| `privacy_request` | M31.05 | [Compliance · Privacy requests](../Compliance/Privacy-requests.md) | 16 | company | `case_no` |
| `process_exception` | M04.05 | [Workflow · Exception handling and substitutes](../Workflow/Exception-handling-and-substitutes.md) | 13 | tenant | `exception_no` |
| `product_transition` | M34.04 | [Product-Lifecycle · Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md) | 15 | company | `transition_no` |
| `product` | M03.04 | [Master-Data · Products and variants](../Master-Data/Products-and-variants.md) | 13 | tenant | `item_code` |
| `production_batch` | M26.05 | [Manufacturing · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md) | 14 | company | `batch_no` |
| `production_input` | M26.04 | [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md) | 17 | company | `production_order_id, line_no` |
| `production_order` | M26.04 | [Manufacturing · Work orders and consumption](../Manufacturing/Work-orders-and-consumption.md) | 15 | company | `job_no` |
| `production_output` | M26.05 | [Manufacturing · Outputs and scrap](../Manufacturing/Outputs-and-scrap.md) | 19 | company | `production_batch_id, line_no` |
| `production_schedule` | M26.08 | [Manufacturing · Finite scheduling and sequencing](../Manufacturing/Finite-scheduling-and-sequencing.md) | 14 | company | `schedule_no` |
| `project_risk` | M28.06 | [Projects · Project risks and dependencies](../Projects/Project-risks-and-dependencies.md) | 15 | company | `risk_no` |
| `project_sheet` | M28.03 | [Projects · Timesheets and costs](../Projects/Timesheets-and-costs.md) | 13 | company | `sheet_no` |
| `project_task` | M28.02 | [Projects · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md) | 16 | company | `task_no` |
| `project_time` | M28.03 | [Projects · Timesheets and costs](../Projects/Timesheets-and-costs.md) | 18 | company | `project_sheet_id, line_no` |
| `project` | M28.01 | [Projects · Estimates and BOQ](../Projects/Estimates-and-BOQ.md) | 17 | company | `project_no` |
| `promise_instalment` | M08.09 | [Accounts · Collections and payment promises](../Accounts/Collections-and-payment-promises.md) | 17 | company | `collection_plan_id, line_no` |
| `promise_request` | M35.04 | [Planning · Available to promise](../Planning/Available-to-promise.md) | 14 | company | `request_no` |
| `promise_slice` | M35.04 | [Planning · Available to promise](../Planning/Available-to-promise.md) | 18 | company | `promise_request_id, line_no` |
| `promotion` | M19.03 | [POS · Promotions and loyalty](../POS/Promotions-and-loyalty.md) | 15 | company | `promo_code` |
| `provider_dispute` | M07.05 | [Billing · Provider disputes and adjustments](../Billing/Provider-disputes-and-adjustments.md) | 12 | provider | `dispute_no` |
| `provider_invoice` | M07.03 | [Billing · Provider invoices and credits](../Billing/Provider-invoices-and-credits.md) | 13 | provider | `invoice_no` |
| `provision_step` | M01.01 | [Platform · Tenant provisioning](../Platform/Tenant-provisioning.md) | 13 | provider | `line_no` |
| `punch` | M15.02 | [Attendance · Clock imports](../Attendance/Clock-imports.md) | 17 | company | `clock_device_id, line_no` |
| `purchase_agreement` | M21.04 | [Procurement · Purchase agreements](../Procurement/Purchase-agreements.md) | 16 | company | `agreement_no` |
| `purchase_order` | M21.05 | [Procurement · Purchase orders](../Procurement/Purchase-orders.md) | 16 | company | `po_no` |
| `purchase_rate` | M21.04 | [Procurement · Purchase agreements](../Procurement/Purchase-agreements.md) | 17 | company | `purchase_agreement_id, line_no` |
| `putaway_task` | M23.02 | [Warehouse · Handling units and putaway](../Warehouse/Handling-units-and-putaway.md) | 18 | company | `handling_unit_id, line_no` |
| `qualification` | M17.02 | [CRM · Leads and conversion](../CRM/Leads-and-conversion.md) | 17 | company | `lead_id, line_no` |
| `quality_limit` | M27.01 | [Quality · Specifications and sampling](../Quality/Specifications-and-sampling.md) | 17 | company | `specification_id, line_no` |
| `quota_assignment` | M17.05 | [CRM · Territories and quotas](../CRM/Territories-and-quotas.md) | 17 | company | `territory_id, line_no` |
| `quota` | M01.02 | [Platform · Module entitlements](../Platform/Module-entitlements.md) | 14 | provider | `entitlement_id, line_no` |
| `quotation` | M18.01 | [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md) | 16 | company | `quote_no, revision` |
| `quote_approval` | M18.01 | [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md) | 16 | company | `quotation_id, line_no` |
| `quote_line` | M18.01 | [Sales · Quotations and discounts](../Sales/Quotations-and-discounts.md) | 17 | company | `quotation_id, line_no` |
| `recall_target` | M27.04 | [Quality · Lot recalls](../Quality/Lot-recalls.md) | 18 | company | `recall_id, line_no` |
| `recall` | M27.04 | [Quality · Lot recalls](../Quality/Lot-recalls.md) | 15 | company | `recall_no` |
| `receipt_match` | M10.08 | [Treasury · Customer receipts and unapplied cash](../Treasury/Customer-receipts-and-unapplied-cash.md) | 17 | company | `customer_receipt_id, line_no` |
| `receivable` | M08.03 | [Accounts · Receivables](../Accounts/Receivables.md) | 17 | company | `open_item_no` |
| `record_profile` | M03.09 | [Master-Data · Custom fields and numbering](../Master-Data/Custom-fields-and-numbering.md) | 14 | company | `profile_code, revision` |
| `recount` | M22.06 | [Inventory · Physical counts](../Inventory/Physical-counts.md) | 16 | company | `stock_count_id, line_no` |
| `recovery_test` | M31.07 | [Compliance · Business continuity and recovery exercises](../Compliance/Business-continuity-and-recovery-exercises.md) | 17 | company | `continuity_plan_id, line_no` |
| `refresh_step` | M32.03 | [Reporting · Snapshots and refresh](../Reporting/Snapshots-and-refresh.md) | 17 | company | `report_snapshot_id, line_no` |
| `refund_item` | M19.05 | [POS · Refunds and voids](../POS/Refunds-and-voids.md) | 16 | company | `pos_refund_id, line_no` |
| `remittance_payment` | M16.09 | [Payroll · Statutory remittances](../Payroll/Statutory-remittances.md) | 17 | company | `remittance_id, line_no` |
| `remittance` | M16.09 | [Payroll · Statutory remittances](../Payroll/Statutory-remittances.md) | 15 | company | `remittance_no` |
| `rental_booking` | M36.02 | [Rentals · Reservations and deposits](../Rentals/Reservations-and-deposits.md) | 15 | company | `booking_no` |
| `rental_dispatch` | M36.03 | [Rentals · Checkout and extensions](../Rentals/Checkout-and-extensions.md) | 14 | company | `dispatch_no` |
| `rental_item` | M36.01 | [Rentals · Rental pool and rates](../Rentals/Rental-pool-and-rates.md) | 14 | company | `pool_no` |
| `rental_meter` | M36.03 | [Rentals · Checkout and extensions](../Rentals/Checkout-and-extensions.md) | 18 | company | `rental_dispatch_id, line_no` |
| `rental_rate` | M36.01 | [Rentals · Rental pool and rates](../Rentals/Rental-pool-and-rates.md) | 18 | company | `rental_item_id, line_no` |
| `rental_return` | M36.04 | [Rentals · Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md) | 15 | company | `return_no` |
| `rental_settlement` | M36.04 | [Rentals · Return inspection and settlement](../Rentals/Return-inspection-and-settlement.md) | 19 | company | `rental_return_id, line_no` |
| `reorder_rule` | M22.07 | [Inventory · Replenishment](../Inventory/Replenishment.md) | 16 | company | `rule_no` |
| `repair_cost` | M25.04 | [Maintenance · Work orders and spares](../Maintenance/Work-orders-and-spares.md) | 18 | company | `repair_order_id, line_no` |
| `repair_order` | M25.04 | [Maintenance · Work orders and spares](../Maintenance/Work-orders-and-spares.md) | 15 | company | `job_no` |
| `report_delivery` | M32.04 | [Reporting · Schedules and exports](../Reporting/Schedules-and-exports.md) | 17 | company | `report_schedule_id, line_no` |
| `report_schedule` | M32.04 | [Reporting · Schedules and exports](../Reporting/Schedules-and-exports.md) | 16 | company | `schedule_no` |
| `report_snapshot` | M32.03 | [Reporting · Snapshots and refresh](../Reporting/Snapshots-and-refresh.md) | 15 | company | `snapshot_no` |
| `request_item` | M21.01 | [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md) | 17 | company | `requisition_id, line_no` |
| `requisition` | M21.01 | [Procurement · Purchase requisitions](../Procurement/Purchase-requisitions.md) | 15 | company | `request_no` |
| `reservation` | M22.03 | [Inventory · Reservations](../Inventory/Reservations.md) | 16 | company | `reservation_no` |
| `reserved_stock` | M22.03 | [Inventory · Reservations](../Inventory/Reservations.md) | 17 | company | `reservation_id, line_no` |
| `resolution_note` | M29.05 | [Service · Complaints and knowledge articles](../Service/Complaints-and-knowledge-articles.md) | 18 | company | `complaint_id, line_no` |
| `resource_booking` | M28.02 | [Projects · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md) | 16 | company | `project_task_id, line_no` |
| `retention_release` | M28.05 | [Projects · Milestones retention and handover](../Projects/Milestones-retention-and-handover.md) | 17 | company | `certificate_id, line_no` |
| `retention_rule` | M05.04 | [Documents · Retention and legal holds](../Documents/Retention-and-legal-holds.md) | 12 | tenant | `rule_code` |
| `return_line` | M18.07 | [Sales · Returns and credit notes](../Sales/Returns-and-credit-notes.md) | 17 | company | `sales_return_id, line_no` |
| `revaluation_item` | M08.06 | [Accounts · Currency revaluation](../Accounts/Currency-revaluation.md) | 17 | company | `revaluation_id, line_no` |
| `revaluation` | M08.06 | [Accounts · Currency revaluation](../Accounts/Currency-revaluation.md) | 15 | company | `run_no` |
| `revenue_plan` | M08.11 | [Accounts · Revenue recognition schedules](../Accounts/Revenue-recognition-schedules.md) | 15 | company | `plan_no` |
| `reward_entry` | M19.03 | [POS · Promotions and loyalty](../POS/Promotions-and-loyalty.md) | 17 | company | `promotion_id, line_no` |
| `risk` | M31.01 | [Compliance · Risk and controls](../Compliance/Risk-and-controls.md) | 16 | company | `risk_no` |
| `role_assignment` | M02.04 | [Identity · Role assignments](../Identity/Role-assignments.md) | 13 | tenant | `assignment_no` |
| `role_conflict` | M02.03 | [Identity · Roles and grants](../Identity/Roles-and-grants.md) | 13 | tenant | `access_role_id, line_no` |
| `role_permission` | M02.03 | [Identity · Roles and grants](../Identity/Roles-and-grants.md) | 14 | tenant | `access_role_id, line_no` |
| `roster` | M15.01 | [Attendance · Shifts and rosters](../Attendance/Shifts-and-rosters.md) | 16 | company | `shift_id, line_no` |
| `route_stop` | M24.03 | [Transport · Routes and stops](../Transport/Routes-and-stops.md) | 17 | company | `route_id, line_no` |
| `route` | M24.03 | [Transport · Routes and stops](../Transport/Routes-and-stops.md) | 14 | company | `route_code, revision` |
| `routing_step` | M26.03 | [Manufacturing · Routing and capacity](../Manufacturing/Routing-and-capacity.md) | 17 | company | `work_centre_id, line_no` |
| `salary_term` | M16.01 | [Payroll · Salary structures](../Payroll/Salary-structures.md) | 18 | company | `pay_component_id, line_no` |
| `sales_agreement` | M18.02 | [Sales · Sales agreements](../Sales/Sales-agreements.md) | 16 | company | `agreement_no` |
| `sales_invoice` | M18.06 | [Sales · Customer invoicing](../Sales/Customer-invoicing.md) | 19 | company | `invoice_no` |
| `sales_line` | M18.04 | [Sales · Orders and backorders](../Sales/Orders-and-backorders.md) | 18 | company | `sales_order_id, line_no` |
| `sales_order` | M18.04 | [Sales · Orders and backorders](../Sales/Orders-and-backorders.md) | 16 | company | `order_no` |
| `sales_return` | M18.07 | [Sales · Returns and credit notes](../Sales/Returns-and-credit-notes.md) | 15 | company | `return_no` |
| `sample_result` | M27.02 | [Quality · Inspections](../Quality/Inspections.md) | 18 | company | `inspection_id, line_no` |
| `scenario_driver` | M11.04 | [Budgeting · Rolling forecasts and scenarios](../Budgeting/Rolling-forecasts-and-scenarios.md) | 17 | company | `forecast_round_id, line_no` |
| `separation` | M14.13 | [HR · Offboarding](../HR/Offboarding.md) | 16 | company | `exit_no` |
| `serial` | M22.01 | [Inventory · Lots serials and expiry](../Inventory/Lots-serials-and-expiry.md) | 17 | company | `lot_id, line_no` |
| `service_account` | M02.06 | [Identity · Service accounts](../Identity/Service-accounts.md) | 12 | tenant | `client_code` |
| `service_charge` | M29.04 | [Service · Parts and service billing](../Service/Parts-and-service-billing.md) | 18 | company | `service_job_id, line_no` |
| `service_contract` | M29.01 | [Service · Contracts and warranty](../Service/Contracts-and-warranty.md) | 16 | company | `contract_no` |
| `service_grant` | M02.06 | [Identity · Service accounts](../Identity/Service-accounts.md) | 12 | tenant | `service_account_id, line_no` |
| `service_job` | M29.04 | [Service · Parts and service billing](../Service/Parts-and-service-billing.md) | 14 | company | `job_no` |
| `service_key` | M02.06 | [Identity · Service accounts](../Identity/Service-accounts.md) | 14 | tenant | `service_account_id, line_no` |
| `service_plan` | M25.02 | [Maintenance · Preventive schedules](../Maintenance/Preventive-schedules.md) | 15 | company | `plan_no` |
| `service_receipt` | M21.07 | [Procurement · Service acceptance](../Procurement/Service-acceptance.md) | 14 | company | `certificate_no` |
| `service_trigger` | M25.02 | [Maintenance · Preventive schedules](../Maintenance/Preventive-schedules.md) | 16 | company | `service_plan_id, line_no` |
| `session_event` | M02.05 | [Identity · Devices and sessions](../Identity/Devices-and-sessions.md) | 13 | tenant | `user_session_id, line_no` |
| `shift_swap` | M15.07 | [Attendance · Shift swaps and coverage](../Attendance/Shift-swaps-and-coverage.md) | 14 | company | `request_no` |
| `shift` | M15.01 | [Attendance · Shifts and rosters](../Attendance/Shifts-and-rosters.md) | 15 | company | `shift_code` |
| `shipment_item` | M30.01 | [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md) | 17 | company | `shipment_id, line_no` |
| `shipment_milestone` | M30.01 | [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md) | 17 | company | `shipment_id, line_no` |
| `shipment` | M30.01 | [Trade · Shipments and tracking](../Trade/Shipments-and-tracking.md) | 17 | company | `shipment_no` |
| `shutdown_job` | M25.05 | [Maintenance · Shutdown planning](../Maintenance/Shutdown-planning.md) | 16 | company | `shutdown_id, line_no` |
| `shutdown` | M25.05 | [Maintenance · Shutdown planning](../Maintenance/Shutdown-planning.md) | 14 | company | `shutdown_no` |
| `signature_request` | M05.03 | [Documents · Signatures](../Documents/Signatures.md) | 11 | tenant | `request_no` |
| `signer` | M05.03 | [Documents · Signatures](../Documents/Signatures.md) | 14 | tenant | `signature_request_id, line_no` |
| `specification` | M27.01 | [Quality · Specifications and sampling](../Quality/Specifications-and-sampling.md) | 15 | company | `spec_no, revision` |
| `staff_case` | M14.11 | [HR · Grievances and discipline](../HR/Grievances-and-discipline.md) | 16 | company | `case_no` |
| `staff_loan` | M16.02 | [Payroll · Loans and deductions](../Payroll/Loans-and-deductions.md) | 15 | company | `loan_no` |
| `staff_move` | M14.08 | [HR · Transfers and promotions](../HR/Transfers-and-promotions.md) | 16 | company | `move_no` |
| `staff_request_step` | M37.04 | [Portals · Employee self-service](../Portals/Employee-self-service.md) | 16 | company | `staff_request_id, line_no` |
| `staff_request` | M37.04 | [Portals · Employee self-service](../Portals/Employee-self-service.md) | 15 | company | `request_no` |
| `statement_line` | M10.05 | [Treasury · Bank reconciliation](../Treasury/Bank-reconciliation.md) | 17 | company | `statement_id, line_no` |
| `statement` | M10.05 | [Treasury · Bank reconciliation](../Treasury/Bank-reconciliation.md) | 15 | company | `statement_no` |
| `stock_cost` | M22.02 | [Inventory · Stock ledger](../Inventory/Stock-ledger.md) | 16 | company | `stock_move_id, line_no` |
| `stock_count` | M22.06 | [Inventory · Physical counts](../Inventory/Physical-counts.md) | 14 | company | `count_no` |
| `stock_line` | M22.02 | [Inventory · Stock ledger](../Inventory/Stock-ledger.md) | 21 | company | `stock_move_id, line_no` |
| `stock_move` | M22.02 | [Inventory · Stock ledger](../Inventory/Stock-ledger.md) | 15 | company | `movement_no` |
| `stock_transfer` | M22.04 | [Inventory · Transfers and transit](../Inventory/Transfers-and-transit.md) | 15 | company | `transfer_no` |
| `stored_value` | M19.07 | [POS · Gift cards and store credits](../POS/Gift-cards-and-store-credits.md) | 15 | company | `instrument_no` |
| `subcontract_move` | M26.06 | [Manufacturing · Subcontracting](../Manufacturing/Subcontracting.md) | 18 | company | `subcontract_id, line_no` |
| `subcontract` | M26.06 | [Manufacturing · Subcontracting](../Manufacturing/Subcontracting.md) | 15 | company | `job_no` |
| `subscription` | M07.01 | [Billing · Plans and subscriptions](../Billing/Plans-and-subscriptions.md) | 13 | provider | `subscription_no` |
| `succession_plan` | M14.12 | [HR · Succession](../HR/Succession.md) | 14 | company | `plan_no` |
| `successor` | M14.12 | [HR · Succession](../HR/Succession.md) | 16 | company | `succession_plan_id, line_no` |
| `supplier_advance` | M21.11 | [Procurement · Advance payments](../Procurement/Advance-payments.md) | 15 | company | `advance_no` |
| `supplier_bill` | M21.08 | [Procurement · Supplier bills and matching](../Procurement/Supplier-bills-and-matching.md) | 17 | company | `bill_key` |
| `supplier_check` | M21.02 | [Procurement · Supplier qualification](../Procurement/Supplier-qualification.md) | 16 | company | `supplier_profile_id, line_no` |
| `supplier_profile` | M21.02 | [Procurement · Supplier qualification](../Procurement/Supplier-qualification.md) | 15 | company | `supplier_no` |
| `supplier_response` | M37.03 | [Portals · Supplier collaboration](../Portals/Supplier-collaboration.md) | 17 | company | `supplier_submission_id, line_no` |
| `supplier_return` | M21.09 | [Procurement · Supplier returns](../Procurement/Supplier-returns.md) | 15 | company | `return_no` |
| `supplier_review` | M21.10 | [Procurement · Supplier performance](../Procurement/Supplier-performance.md) | 14 | company | `review_no` |
| `supplier_score` | M21.10 | [Procurement · Supplier performance](../Procurement/Supplier-performance.md) | 17 | company | `supplier_review_id, line_no` |
| `supplier_submission` | M37.03 | [Portals · Supplier collaboration](../Portals/Supplier-collaboration.md) | 14 | company | `submission_no` |
| `supply_option` | M35.03 | [Planning · Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md) | 17 | company | `supply_policy_id, line_no` |
| `supply_policy` | M35.03 | [Planning · Safety stock and sourcing](../Planning/Safety-stock-and-sourcing.md) | 17 | company | `policy_no` |
| `supply_proposal` | M22.07 | [Inventory · Replenishment](../Inventory/Replenishment.md) | 17 | company | `reorder_rule_id, line_no` |
| `support_grant` | M01.03 | [Platform · Support access](../Platform/Support-access.md) | 12 | provider | `ticket_no` |
| `support_scope` | M01.03 | [Platform · Support access](../Platform/Support-access.md) | 14 | provider | `support_grant_id, line_no` |
| `survey_scan` | M12.06 | [Assets · Physical inventory and missing assets](../Assets/Physical-inventory-and-missing-assets.md) | 17 | company | `asset_survey_id, line_no` |
| `swap_decision` | M15.07 | [Attendance · Shift swaps and coverage](../Attendance/Shift-swaps-and-coverage.md) | 16 | company | `shift_swap_id, line_no` |
| `sync_item` | M19.06 | [POS · Offline synchronization](../POS/Offline-synchronization.md) | 17 | company | `pos_device_id, line_no` |
| `task_dependency` | M28.02 | [Projects · Work breakdown and resources](../Projects/Work-breakdown-and-resources.md) | 15 | company | `project_task_id, line_no` |
| `tax_adjustment` | M09.05 | [Tax · Income tax workpapers](../Tax/Income-tax-workpapers.md) | 17 | company | `income_workpaper_id, line_no` |
| `tax_exception` | M09.07 | [Tax · Tax exceptions and amendments](../Tax/Tax-exceptions-and-amendments.md) | 15 | company | `case_no` |
| `tax_registration` | M09.01 | [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md) | 15 | company | `registration_code` |
| `tax_resolution` | M09.07 | [Tax · Tax exceptions and amendments](../Tax/Tax-exceptions-and-amendments.md) | 17 | company | `tax_exception_id, line_no` |
| `tax_return_line` | M09.06 | [Tax · Returns and payments](../Tax/Returns-and-payments.md) | 16 | company | `tax_return_id, line_no` |
| `tax_return` | M09.06 | [Tax · Returns and payments](../Tax/Returns-and-payments.md) | 16 | company | `filing_no` |
| `tax_rule` | M09.01 | [Tax · Registrations and tax rules](../Tax/Registrations-and-tax-rules.md) | 19 | company | `tax_registration_id, line_no` |
| `template_revision` | M05.02 | [Documents · Print templates](../Documents/Print-templates.md) | 14 | tenant | `print_template_id, line_no` |
| `tenant_exit` | M01.04 | [Platform · Suspension and exit](../Platform/Suspension-and-exit.md) | 12 | provider | `case_no` |
| `tenant_locale` | M01.01 | [Platform · Tenant provisioning](../Platform/Tenant-provisioning.md) | 12 | provider | `line_no` |
| `tenant` | M01.01 | [Platform · Tenant provisioning](../Platform/Tenant-provisioning.md) | 13 | provider | `slug` |
| `tender` | M21.03 | [Procurement · Tenders and bid evaluation](../Procurement/Tenders-and-bid-evaluation.md) | 14 | company | `tender_no` |
| `termination_line` | M16.08 | [Payroll · Final pay and gratuity](../Payroll/Final-pay-and-gratuity.md) | 17 | company | `final_pay_id, line_no` |
| `territory` | M17.05 | [CRM · Territories and quotas](../CRM/Territories-and-quotas.md) | 14 | company | `territory_code` |
| `ticket_event` | M29.02 | [Service · Tickets and SLAs](../Service/Tickets-and-SLAs.md) | 16 | company | `ticket_id, line_no` |
| `ticket` | M29.02 | [Service · Tickets and SLAs](../Service/Tickets-and-SLAs.md) | 17 | company | `ticket_no` |
| `till_shift` | M19.01 | [POS · Register shifts](../POS/Register-shifts.md) | 16 | company | `shift_no` |
| `time_entry` | M15.03 | [Attendance · Timesheets and corrections](../Attendance/Timesheets-and-corrections.md) | 18 | company | `timesheet_id, line_no` |
| `timesheet` | M15.03 | [Attendance · Timesheets and corrections](../Attendance/Timesheets-and-corrections.md) | 14 | company | `sheet_no` |
| `trade_condition` | M30.02 | [Trade · Letters of credit and insurance](../Trade/Letters-of-credit-and-insurance.md) | 16 | company | `trade_facility_id, line_no` |
| `trade_discrepancy` | M30.05 | [Trade · Document discrepancies](../Trade/Document-discrepancies.md) | 14 | company | `case_no` |
| `trade_facility` | M30.02 | [Trade · Letters of credit and insurance](../Trade/Letters-of-credit-and-insurance.md) | 16 | company | `facility_no` |
| `transfer_line` | M22.04 | [Inventory · Transfers and transit](../Inventory/Transfers-and-transit.md) | 17 | company | `stock_transfer_id, line_no` |
| `transition_check` | M34.04 | [Product-Lifecycle · Launch and retirement](../Product-Lifecycle/Launch-and-retirement.md) | 16 | company | `product_transition_id, line_no` |
| `travel_advance` | M13.01 | [Expenses · Travel and advances](../Expenses/Travel-and-advances.md) | 16 | company | `travel_request_id, line_no` |
| `travel_request` | M13.01 | [Expenses · Travel and advances](../Expenses/Travel-and-advances.md) | 17 | company | `request_no` |
| `trip_assignment` | M24.04 | [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md) | 16 | company | `trip_id, line_no` |
| `trip_charge` | M24.06 | [Transport · Fuel and operating costs](../Transport/Fuel-and-operating-costs.md) | 17 | company | `trip_log_id, line_no` |
| `trip_log` | M24.06 | [Transport · Fuel and operating costs](../Transport/Fuel-and-operating-costs.md) | 14 | company | `log_no` |
| `trip` | M24.04 | [Transport · Trips and load manifests](../Transport/Trips-and-load-manifests.md) | 17 | company | `trip_no` |
| `unit` | M03.05 | [Master-Data · Units and conversions](../Master-Data/Units-and-conversions.md) | 11 | tenant | `unit_code` |
| `usage_period` | M38.02 | [Contract-Billing · Usage and allowances](../Contract-Billing/Usage-and-allowances.md) | 15 | company | `period_no` |
| `usage_reading` | M38.02 | [Contract-Billing · Usage and allowances](../Contract-Billing/Usage-and-allowances.md) | 17 | company | `usage_period_id, line_no` |
| `usage_sample` | M07.02 | [Billing · Usage metering](../Billing/Usage-metering.md) | 14 | provider | `meter_id, line_no` |
| `user_session` | M02.05 | [Identity · Devices and sessions](../Identity/Devices-and-sessions.md) | 13 | tenant | `session_ref` |
| `vacancy` | M14.01 | [HR · Workforce planning](../HR/Workforce-planning.md) | 17 | company | `position_id, line_no` |
| `value_movement` | M19.07 | [POS · Gift cards and store credits](../POS/Gift-cards-and-store-credits.md) | 17 | company | `stored_value_id, line_no` |
| `variant` | M03.04 | [Master-Data · Products and variants](../Master-Data/Products-and-variants.md) | 15 | tenant | `product_id, line_no` |
| `variation_item` | M28.04 | [Projects · Variations](../Projects/Variations.md) | 17 | company | `variation_id, line_no` |
| `variation` | M28.04 | [Projects · Variations](../Projects/Variations.md) | 15 | company | `change_no` |
| `vat_line` | M09.02 | [Tax · VAT and invoice validation](../Tax/VAT-and-invoice-validation.md) | 17 | company | `vat_record_id, line_no` |
| `vat_record` | M09.02 | [Tax · VAT and invoice validation](../Tax/VAT-and-invoice-validation.md) | 17 | company | `vat_no` |
| `vehicle_document` | M24.01 | [Transport · Vehicle register](../Transport/Vehicle-register.md) | 17 | company | `vehicle_id, line_no` |
| `vehicle` | M24.01 | [Transport · Vehicle register](../Transport/Vehicle-register.md) | 18 | company | `registration_no` |
| `vendor_return_item` | M21.09 | [Procurement · Supplier returns](../Procurement/Supplier-returns.md) | 16 | company | `supplier_return_id, line_no` |
| `visit_task` | M29.03 | [Service · Field visits and dispatch](../Service/Field-visits-and-dispatch.md) | 16 | company | `field_visit_id, line_no` |
| `voucher_use` | M19.04 | [POS · Split tenders and vouchers](../POS/Split-tenders-and-vouchers.md) | 16 | company | `pos_payment_id, line_no` |
| `warehouse` | M23.01 | [Warehouse · Sites zones and bins](../Warehouse/Sites-zones-and-bins.md) | 14 | company | `site_code` |
| `webhook` | M33.02 | [Integrations · Webhooks and events](../Integrations/Webhooks-and-events.md) | 13 | tenant | `hook_no` |
| `widget` | M32.02 | [Reporting · Dashboards and drilldown](../Reporting/Dashboards-and-drilldown.md) | 17 | company | `dashboard_id, line_no` |
| `withholding_item` | M09.04 | [Tax · Withholding and certificates](../Tax/Withholding-and-certificates.md) | 17 | company | `withholding_id, line_no` |
| `withholding` | M09.04 | [Tax · Withholding and certificates](../Tax/Withholding-and-certificates.md) | 15 | company | `certificate_no` |
| `work_centre` | M26.03 | [Manufacturing · Routing and capacity](../Manufacturing/Routing-and-capacity.md) | 14 | company | `centre_code` |
| `work_pattern` | M03.06 | [Master-Data · Calendars and holidays](../Master-Data/Calendars-and-holidays.md) | 14 | tenant | `calendar_id, line_no` |
