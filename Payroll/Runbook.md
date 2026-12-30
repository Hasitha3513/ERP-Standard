# Monthly payroll runbook

Use [Sri Lanka configuration](../Sri-Lanka/README.md) for approved rules. Keep each legal employer and pay group independent.

1. Verify active employment dates, pay cycle, grade, payment channel, statutory registrations, tax declarations and effective changes. Hold exceptions for review.
2. Lock attendance, paid and unpaid leave, overtime approvals, commissions, allowances, arrears, bonuses, benefits and recoveries. Resolve missing punches and duplicate inputs.
3. Maintain a component matrix with separate flags or formulas for cash pay, taxable benefits, each contribution base, overtime basis, expense account and cost allocation. Derive each base independently. Select the applicable APIT table by employee circumstances and payment type.
4. Compute cash earnings minus approved employee deductions and recoveries to obtain net cash. Track employer costs separately. Flag negative net, inactive staff, missing rules, changed bank details and material prior-month differences.
5. Reviewer compares headcount and component totals against source records. Authorize a frozen revision. Generate restricted payslips and post the balanced accrual once. Payment release requires a separate banking role.
6. Reconcile successful bank lines, rejected payments, cash settlements, outstanding wages and statutory liabilities. Reissue only failed lines. Match remittances to schedules and retain acknowledgements.
7. Process late changes as linked off-cycle adjustments. For leavers review last pay, recoveries, leave settlement, tax treatment and gratuity eligibility under the applicable rules.

## Arithmetic fixture

For a synthetic cash wage of 100,000 with independently supplied total employee deductions of 9,000 and employer costs of 12,000, net cash is 91,000. Debit expenses 112,000. Credit wages payable 91,000 and separate liabilities totalling 21,000. These are arbitrary test amounts. Validate actual tables independently.

Also test mid-month hire, no-pay absence, overnight overtime, multiple employments, non-cash benefit, lump sum, final settlement, contribution rounding, rejected bank line and backdated increment.
