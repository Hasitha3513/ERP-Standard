# M16 · Sri Lanka payroll

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Payroll officer / independent reviewer

**Practical example** — [Payment exceptions](Field-Guide.md)

## Functional scope

Pay components, arrears, allowances, loans, APIT, EPF, ETF, gratuity review, final pay, payslips and remittances.

## Main workflow

Freeze inputs → calculate → review variances → authorize → post → pay → reconcile.

## Data and interfaces

- Key business fields include employment, pay period, run revision, earning basis, deductions, employer costs, net.
- Coordinate with [HR](../HR/README.md), [Attendance](../Attendance/README.md), [Accounts](../Accounts/README.md), [Treasury](../Treasury/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Pay register, bank totals, statutory schedules, payroll journal.

## Acceptance scenario M16-01

A retroactive raise creates a delta with a reference to the original run.

[Payroll runbook](Runbook.md)

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M16.01 | [Salary structures](Salary-structures.md) | `pay_component`, `salary_term` | Payroll officer → Payroll manager |
| M16.02 | [Loans and deductions](Loans-and-deductions.md) | `staff_loan`, `loan_recovery` | Payroll officer → Finance manager |
| M16.03 | [Variable pay and arrears](Variable-pay-and-arrears.md) | `pay_adjustment`, `pay_delta` | Payroll officer → Payroll manager |
| M16.04 | [APIT](APIT.md) | `apit_profile`, `apit_result` | Payroll tax officer → Tax reviewer |
| M16.05 | [EPF and ETF](EPF-and-ETF.md) | `fund_membership`, `fund_result` | Payroll officer → Payroll manager |
| M16.06 | [Payroll processing](Payroll-processing.md) | `pay_run`, `pay_result`, `pay_input` | Payroll processor → Payroll manager |
| M16.07 | [Payslips and disbursement](Payslips-and-disbursement.md) | `pay_distribution`, `pay_advice`, `payslip_line` | Payroll officer → Payment releaser |
| M16.08 | [Final pay and gratuity](Final-pay-and-gratuity.md) | `final_pay`, `termination_line` | Payroll officer → HR and finance reviewer |
| M16.09 | [Statutory remittances](Statutory-remittances.md) | `remittance`, `remittance_payment` | Payroll officer → Finance manager |
| M16.10 | [Annual reconciliation and employee statements](Annual-reconciliation-and-employee-statements.md) | `pay_year_review`, `annual_total` | Payroll analyst → Payroll manager |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Payroll))
    M16.01 Salary structures
    M16.02 Loans and deductions
    M16.03 Variable pay and arrears
    M16.04 APIT
    M16.05 EPF and ETF
    M16.06 Payroll processing
    M16.07 Payslips and disbursement
    M16.08 Final pay and gratuity
    M16.09 Statutory remittances
    M16.10 Annual reconciliation and employee statements
```

### Related end-to-end journeys

- [55 · Hire to retire](../V2/55-Hire-to-retire.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M16.01 · Salary structures](Salary-structures.md) | Payroll officer → Payroll manager | Define earnings and deductions | Activate contract terms |
| [UC-M16.02 · Loans and deductions](Loans-and-deductions.md) | Payroll officer → Finance manager | Authorize loan | Close |
| [UC-M16.03 · Variable pay and arrears](Variable-pay-and-arrears.md) | Payroll officer → Payroll manager | Load commissions and overtime | Authorize off-cycle or next run |
| [UC-M16.04 · APIT](APIT.md) | Payroll tax officer → Tax reviewer | Verify declarations | Reconcile year totals |
| [UC-M16.05 · EPF and ETF](EPF-and-ETF.md) | Payroll officer → Payroll manager | Validate scheme eligibility | Reconcile liability schedules |
| [UC-M16.06 · Payroll processing](Payroll-processing.md) | Payroll processor → Payroll manager | Freeze inputs | Post accrual |
| [UC-M16.07 · Payslips and disbursement](Payslips-and-disbursement.md) | Payroll officer → Payment releaser | Generate private payslips | Reissue failed lines |
| [UC-M16.08 · Final pay and gratuity](Final-pay-and-gratuity.md) | Payroll officer → HR and finance reviewer | Verify service periods | Approve final run |
| [UC-M16.09 · Statutory remittances](Statutory-remittances.md) | Payroll officer → Finance manager | Consolidate liabilities | Match acknowledgement |
| [UC-M16.10 · Annual reconciliation and employee statements](Annual-reconciliation-and-employee-statements.md) | Payroll analyst → Payroll manager | Collect regular and off-cycle results | Release employee summaries |
