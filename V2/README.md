# ERP reference v2.0 · ක්‍රියාවලියෙන් සැලසුමට

[ප්‍රධාන ලේඛනය](../README.md) · [Diagram guide](Model-Guide.md) · [Algorithm controls](Controls.md) · [Technology](Technology.md) · [Country profiles](Localization.md)

මේක ERP එකක් පසුව හදන කණ්ඩායමට භාවිත කළ හැකි සැලසුම් පුස්තකාලයක්. Modules 39ක use cases 256ක් සහ තෝරාගත් end-to-end ක්‍රියාවලි 21ක් මෙහි තියෙනවා. සියලු රටවල්, industries සහ ERP නිෂ්පාදනවල සෑම අවස්ථාවක්ම ආවරණය කරන බවට සහතිකයක් නැහැ.

## මුලින් කියවන්න

1. [මිලදී ගැනීම](75-Source-to-pay.md) බලන්න. 10ක් ඇණවුම් කර 8ක් පිළිගත් විට බිල නතර වන තැන සොයන්න.
2. [විකිණීම](65-Order-to-cash.md) සහ [බෙදාහැරීම](60-Inventory-to-deliver.md) තුළ customer භාරගත් ප්‍රමාණය bill එක වෙනස් කරන හැටි බලන්න.
3. [ගණන් සහිත සිංහල උදාහරණය](../Resources/Trading-Example.md) භාවිත කරලා අවසාන stock, cash සහ customer balance ගැළපෙනවාද බලන්න.
4. [නියමු පරීක්ෂණය](Walkthrough.md) ඔස්සේ payment එකක් තහවුරු නොවූ විට කණ්ඩායම් ගන්න තීරණ පරීක්ෂා කරන්න.

## System mind map

```mermaid
mindmap
  root((ERP v2))
    Platform and access
      M01 Platform
      M02 Identity
      M03 Master Data
      M04 Workflow
      M05 Documents
      M06 Notifications
      M07 Billing
      M37 Portals
    Money and governance
      M08 Accounts
      M09 Tax
      M10 Treasury
      M11 Budgeting
      M12 Assets
      M13 Expenses
      M31 Compliance
      M39 Strategy
    People
      M14 HR
      M15 Attendance
      M16 Payroll
    Customers and services
      M17 CRM
      M18 Sales
      M19 POS
      M20 E Commerce
      M28 Projects
      M29 Service
      M36 Rentals
      M38 Contract Billing
    Supply and product
      M21 Procurement
      M22 Inventory
      M23 Warehouse
      M24 Transport
      M25 Maintenance
      M26 Manufacturing
      M27 Quality
      M30 Trade
      M34 Product Lifecycle
      M35 Planning
    Information
      M32 Reporting
      M33 Integrations
```

## End-to-end journeys

Numeric IDs follow the [Microsoft business process catalogue](https://learn.microsoft.com/en-us/dynamics365/guidance/business-processes/overview). X1–X5 are additional project scenarios. Each page includes a use-case view, activity, algorithm, interaction sequence, data flow and recovery examples. These examples reflect design choices, not requirements imposed by a vendor.

| Journey | Decision owner | Check |
|---|---|---|
| [10 · Acquire to dispose](10-Acquire-to-dispose.md) | Asset custodian | Custody cleared and books current |
| [20 · Case to resolution](20-Case-to-resolution.md) | Service agent | Response within the agreed window |
| [30 · Concept to market](30-Concept-to-market.md) | Product analyst | Margin and mandatory gates pass |
| [40 · Design to retire](40-Design-to-retire.md) | Design engineer | All affected items have a disposition |
| [50 · Forecast to plan](50-Forecast-to-plan.md) | Demand planner | Capacity covers net requirement |
| [55 · Hire to retire](55-Hire-to-retire.md) | Payroll officer | Inputs complete and settlement authorized |
| [60 · Inventory to deliver](60-Inventory-to-deliver.md) | Dispatcher | All units and collections accounted for |
| [65 · Order to cash](65-Order-to-cash.md) | Billing officer | Quantity eligible and tax rule approved |
| [70 · Plan to produce](70-Plan-to-produce.md) | Production planner | Materials and capacity feasible |
| [75 · Source to pay](75-Source-to-pay.md) | AP clerk | Quantity and price within approved limits |
| [80 · Project to profit](80-Project-to-profit.md) | Quantity surveyor | Claim within approved contract ceiling |
| [85 · Prospect to quote](85-Prospect-to-quote.md) | Sales representative | Discount within authority and offer valid |
| [90 · Record to report](90-Record-to-report.md) | GL accountant | Every control reconciled and approved |
| [93 · Rent to return](93-Rent-to-return.md) | Rental coordinator | Asset free through inspection buffer |
| [95 · Service to deliver](95-Service-to-deliver.md) | Field engineer | Entitlement and charges verified |
| [99 · Administer to operate](99-Administer-to-operate.md) | Tenant owner | All scope and duty checks pass |
| [X1 · Offline checkout to till close](X1-Offline-checkout-to-till-close.md) | Cashier | Device key unique and tenders balanced |
| [X2 · Online checkout to settlement](X2-Online-checkout-to-settlement.md) | Channel operator | Capture confirmed and stock secured |
| [X3 · Import to landed cost](X3-Import-to-landed-cost.md) | Trade coordinator | Eligible receipts and allocation basis verified |
| [X4 · Travel request to reimbursement](X4-Travel-request-to-reimbursement.md) | Employee | Policy evidence complete and independent review recorded |
| [X5 · Agreement to recurring revenue](X5-Agreement-to-recurring-revenue.md) | Contract officer | Charge interval eligible and unused |

## Module maps and use cases

Module links open each mind map and its use-case register. Journey links show selected examples involving that module. A module can support many additional paths.

| Module | Use cases | Journey IDs |
|---|---:|---|
| [M01 · Platform](../Platform/README.md#process-map) | 5 | [99](99-Administer-to-operate.md) |
| [M02 · Identity](../Identity/README.md#process-map) | 7 | [55](55-Hire-to-retire.md), [99](99-Administer-to-operate.md) |
| [M03 · Master-Data](../Master-Data/README.md#process-map) | 11 | [30](30-Concept-to-market.md), [85](85-Prospect-to-quote.md) |
| [M04 · Workflow](../Workflow/README.md#process-map) | 5 | [85](85-Prospect-to-quote.md), [X4](X4-Travel-request-to-reimbursement.md) |
| [M05 · Documents](../Documents/README.md#process-map) | 5 | [X4](X4-Travel-request-to-reimbursement.md) |
| [M06 · Notifications](../Notifications/README.md#process-map) | 4 | [20](20-Case-to-resolution.md) |
| [M07 · Billing](../Billing/README.md#process-map) | 5 | [99](99-Administer-to-operate.md) |
| [M37 · Portals](../Portals/README.md#process-map) | 4 | [20](20-Case-to-resolution.md) |
| [M08 · Accounts](../Accounts/README.md#process-map) | 12 | [10](10-Acquire-to-dispose.md), [65](65-Order-to-cash.md), [75](75-Source-to-pay.md), [80](80-Project-to-profit.md), [90](90-Record-to-report.md), [X3](X3-Import-to-landed-cost.md), [X5](X5-Agreement-to-recurring-revenue.md) |
| [M09 · Tax](../Tax/README.md#process-map) | 7 | [65](65-Order-to-cash.md) |
| [M10 · Treasury](../Treasury/README.md#process-map) | 9 | [55](55-Hire-to-retire.md), [65](65-Order-to-cash.md), [75](75-Source-to-pay.md), [90](90-Record-to-report.md), [93](93-Rent-to-return.md), [X1](X1-Offline-checkout-to-till-close.md), [X2](X2-Online-checkout-to-settlement.md), [X4](X4-Travel-request-to-reimbursement.md) |
| [M11 · Budgeting](../Budgeting/README.md#process-map) | 4 | [75](75-Source-to-pay.md) |
| [M12 · Assets](../Assets/README.md#process-map) | 6 | [10](10-Acquire-to-dispose.md) |
| [M13 · Expenses](../Expenses/README.md#process-map) | 4 | [X4](X4-Travel-request-to-reimbursement.md) |
| [M31 · Compliance](../Compliance/README.md#process-map) | 7 | [99](99-Administer-to-operate.md) |
| [M39 · Strategy](../Strategy/README.md#process-map) | 4 | [30](30-Concept-to-market.md), [80](80-Project-to-profit.md) |
| [M14 · HR](../HR/README.md#process-map) | 14 | [55](55-Hire-to-retire.md) |
| [M15 · Attendance](../Attendance/README.md#process-map) | 7 | [55](55-Hire-to-retire.md) |
| [M16 · Payroll](../Payroll/README.md#process-map) | 10 | [55](55-Hire-to-retire.md) |
| [M17 · CRM](../CRM/README.md#process-map) | 5 | [65](65-Order-to-cash.md), [85](85-Prospect-to-quote.md) |
| [M18 · Sales](../Sales/README.md#process-map) | 9 | [65](65-Order-to-cash.md), [80](80-Project-to-profit.md), [85](85-Prospect-to-quote.md), [95](95-Service-to-deliver.md), [X2](X2-Online-checkout-to-settlement.md), [X5](X5-Agreement-to-recurring-revenue.md) |
| [M19 · POS](../POS/README.md#process-map) | 7 | [X1](X1-Offline-checkout-to-till-close.md) |
| [M20 · E-Commerce](../E-Commerce/README.md#process-map) | 6 | [30](30-Concept-to-market.md), [X2](X2-Online-checkout-to-settlement.md) |
| [M28 · Projects](../Projects/README.md#process-map) | 6 | [80](80-Project-to-profit.md) |
| [M29 · Service](../Service/README.md#process-map) | 5 | [20](20-Case-to-resolution.md), [40](40-Design-to-retire.md), [95](95-Service-to-deliver.md) |
| [M36 · Rentals](../Rentals/README.md#process-map) | 4 | [93](93-Rent-to-return.md) |
| [M38 · Contract-Billing](../Contract-Billing/README.md#process-map) | 4 | [95](95-Service-to-deliver.md), [X5](X5-Agreement-to-recurring-revenue.md) |
| [M21 · Procurement](../Procurement/README.md#process-map) | 11 | [10](10-Acquire-to-dispose.md), [75](75-Source-to-pay.md), [X3](X3-Import-to-landed-cost.md) |
| [M22 · Inventory](../Inventory/README.md#process-map) | 9 | [50](50-Forecast-to-plan.md), [60](60-Inventory-to-deliver.md), [65](65-Order-to-cash.md), [95](95-Service-to-deliver.md), [X1](X1-Offline-checkout-to-till-close.md), [X3](X3-Import-to-landed-cost.md) |
| [M23 · Warehouse](../Warehouse/README.md#process-map) | 7 | [60](60-Inventory-to-deliver.md) |
| [M24 · Transport](../Transport/README.md#process-map) | 10 | [60](60-Inventory-to-deliver.md), [65](65-Order-to-cash.md) |
| [M25 · Maintenance](../Maintenance/README.md#process-map) | 5 | [10](10-Acquire-to-dispose.md), [93](93-Rent-to-return.md) |
| [M26 · Manufacturing](../Manufacturing/README.md#process-map) | 8 | [40](40-Design-to-retire.md), [50](50-Forecast-to-plan.md), [70](70-Plan-to-produce.md) |
| [M27 · Quality](../Quality/README.md#process-map) | 5 | [20](20-Case-to-resolution.md), [30](30-Concept-to-market.md), [40](40-Design-to-retire.md), [70](70-Plan-to-produce.md) |
| [M30 · Trade](../Trade/README.md#process-map) | 5 | [X3](X3-Import-to-landed-cost.md) |
| [M34 · Product-Lifecycle](../Product-Lifecycle/README.md#process-map) | 4 | [30](30-Concept-to-market.md), [40](40-Design-to-retire.md) |
| [M35 · Planning](../Planning/README.md#process-map) | 4 | [50](50-Forecast-to-plan.md), [70](70-Plan-to-produce.md) |
| [M32 · Reporting](../Reporting/README.md#process-map) | 5 | [90](90-Record-to-report.md) |
| [M33 · Integrations](../Integrations/README.md#process-map) | 7 | [X2](X2-Online-checkout-to-settlement.md) |
