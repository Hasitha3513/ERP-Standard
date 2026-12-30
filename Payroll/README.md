# M16 · Sri Lanka payroll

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
