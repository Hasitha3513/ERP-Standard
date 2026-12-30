# Sri Lanka configuration and release checks

[ERP index](../README.md)

Sri Lanka is the only operating jurisdiction in this plan. Set country LK, default currency LKR and local business time Asia/Colombo. Allow approved foreign currency transactions for trade. Store timestamps in UTC and preserve the local business date. Configure fiscal year, period cutoffs, working week and holiday calendars per company and workforce group.

Support English, Sinhala and Tamil Unicode names, addresses, search, printed forms and notification templates. Test actual PDF font embedding and thermal printer output. Preserve original names alongside optional alternate spellings. Capture district, postal code and +94 phone normalization. Keep NIC, passport, company registration, TIN, VAT and employer references as distinct identifiers with restricted visibility. Do not assume every party has every identifier.

## Rule register

Each row below is a configuration and validation task. Confirm the latest applicable legislation, gazettes, amendments and instructions for the transaction period with a qualified Sri Lankan reviewer. Links are starting references. No live statutory rates, thresholds, due dates or filing integrations are approved here.

| Owner | Rule family and supporting reference | Evidence before enabling |
|---|---|---|
| Controller | Applicable reporting framework including SLFRS, LKAS or eligible SME framework. [CA Sri Lanka background](https://www.casrilanka.com/casl/images/2021/others/24-09-2021/accountingandauditingeducationandpracticesinsrilanka-2021.pdf#page=60) | Signed framework decision, account mappings and specimen statements |
| Tax lead | VAT registration, tax invoice specifications and adjustments. [IRD circular SEC/2026/E/03](https://www.ird.gov.lk/en/publications/Circulars_Circulars/SEC_2026_E_03_E.pdf) | Check Gazette 2481/22 and later changes. Approve sample invoices, electronic exports, credit and debit notes |
| Tax lead | [SSCL](https://www.ird.gov.lk/en/type%20of%20taxes/sitepages/social%20security%20contribution%20levy%20%28sscl%29.aspx?menuid=1207), AIT/WHT, income tax workpapers and any sector obligations. [IRD](https://www.ird.gov.lk/) | Company applicability, business classifications, exclusions, certificates, return reconciliation and deadlines |
| Payroll lead | [APIT tables](https://www.ird.gov.lk/en/publications/SitePages/APIT_Tax_Tables.aspx), [EPF employer guidance](https://epf.lk/?page_id=811) and [ETF employer guidance](https://etfb.lk/employer-details/) | Approved test employees, contribution bases, file validations and liability settlements |
| HR lead | [Shop and Office Employees](https://labourdept.gov.lk/downloads/labour_code/20.pdf), [Wages Boards](https://labourdept.gov.lk/downloads/labour_code/17.pdf) and [Department of Labour](https://labourdept.gov.lk/) | Map workforce coverage, minimum pay, leave, holidays, maternity, overtime, termination and gratuity rules with amendments |
| Privacy lead | [Data Protection Authority](https://dpa.gov.lk/background) and [2025 amendment](https://www.dpa.gov.lk/acts/22-2025_E_251104_201549%20%281%29.pdf) | Review operative provisions, processing purposes, notices, rights handling, processors, transfers, retention and incident procedure |

## Configuration lifecycle

Record authority, instrument, source link, publication and effective dates, expiry, company applicability, priority, calculation basis, brackets, caps, precision, form schema, preparer and independent approver. Keep proposed, approved and superseded versions. Reject overlaps at equal priority and block affected actions when rules are missing. Distinguish confirmed non-applicability from unknown status.

Before activation run cases immediately below, at and above each threshold and on both sides of each change date. Compare to independently prepared expected results. Save output and reviewer sign-off. Recalculate drafts after a rule change with an explicit preview. Use adjustments for posted periods. Preserve the exact original print and rule revision.

## Operations

Each obligation needs an owner, filing period, due-date rule, reminders, submission method, payment link, acknowledgement, amendment history and overdue escalation. Start with reviewed manual submission and controlled exports. Mark as filed only with evidence. Enable direct submission only after verifying official access, format, test credentials and acknowledgement handling.
