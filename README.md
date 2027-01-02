# Multi-tenant ERP · Sri Lanka · V3.0

**[V3.0 මාර්ගෝපදේශය](V3/README.md) · [Industries 60](Industries/README.md) · [Industry submodules 180](V3/Submodules.md)**

ඔබේ ව්‍යාපාරයට ගැළපෙන industry එක තෝරන්න. එහි README එකෙන් workflows, algorithms, diagrams සහ පරීක්ෂණ වෙත යන්න. පොදු ERP modules 39 සහ submodules 256 පෙර පරිදිම භාවිත කරන්න පුළුවන්.

[ක්ෂේත්‍ර කිහිපයක් සම්බන්ධ කරන හැටි](V3/Combinations.md) · [Core module mapping](V3/Reuse.md) · [Industry KPIs](V3/Metrics.md) · [Coverage limits](V3/Scope.md)


**[V2 · ERP mind map සහ end-to-end ක්‍රියාවලි 21](V2/README.md)**

- [Diagrams කියවන හැටි](V2/Model-Guide.md) · [ගෙවීමක් තහවුරු නොවුණු අවස්ථාවක්](V2/Walkthrough.md)
- [තීරණ සහ algorithms](V2/Controls.md) · [Technology evaluation](V2/Technology.md) · [වෙනත් රටකට ගැළපීම](V2/Localization.md)

Modules 39ක mind maps සහ submodules 256ක activity diagrams බලන්න පහළ directory එකෙන් module එක තෝරන්න. ගනුදෙනුවක් modules අතර ගමන් කරන හැටි බලන්න ඉහත V2 මාර්ගෝපදේශයෙන් පටන් ගන්න.

**[ERP review · අලුත් modules 6 සහ submodules 64](Design/Coverage-Review.md)**

මෙය ශ්‍රී ලංකාවේ ව්‍යාපාර සඳහා යෝජිත ERP පද්ධතියේ සැලැස්මයි. එක් එක් ආයතනයට අවශ්‍ය modules පමණක් සක්‍රිය කළ හැකියි. මෙහි ඇත්තේ අවශ්‍යතා හා පරීක්ෂණ සැලැස්මයි. මෘදුකාංගය තවම implement කර නැහැ.

## ERP එක පසුව සැලසුම් කිරීමට අවශ්‍ය සම්පත්

**[සිංහල මාර්ගෝපදේශය සහ Reference Library](Resources/README.md)**

- [ERP වචනවල තේරුම](Resources/Glossary.md) · [ගණන් සහිත සම්පූර්ණ ගනුදෙනුවක්](Resources/Trading-Example.md)
- [Modules 39ට ප්‍රායෝගික උදාහරණ](Resources/Module-Examples.md) · [මුල් industries 14 සඳහා workshop ප්‍රශ්න](Resources/Industry-Questions.md)
- [නැවත භාවිත කළ හැකි templates](Resources/Templates.md) · [Developer කෙනෙකුට අවශ්‍යතා භාරදීම](Resources/Handoff.md)

## Core submodule specifications

Modules 39 ඇතුළේ submodules 256කට වෙනම Markdown files තියෙනවා. පහළ module directory එකෙන් folder එකක් තෝරලා එහි **Submodule specifications** වගුව බලන්න.

- [Database tables 550 සහ ඒවා අයිති submodules](Design/Tables.md)
- [Roles සහ permissions අනුව submodules සොයන්න](Design/Permissions.md)
- [Field types, foreign keys, tenant isolation සහ workflow states](Design/Data-Contract.md)

උදාහරණ සඳහා [Employee profiles](HR/Employee-profiles.md), [Journal entries](Accounts/Journals-and-reversals.md), [Trip manifests](Transport/Trips-and-load-manifests.md) සහ [Payroll processing](Payroll/Payroll-processing.md) බලන්න.

## මුලින් කියවන්න

1. [ව්‍යාපාර වර්ග 14 සහ ඒවාට අවශ්‍ය modules](Industries/README.md) අතරින් පළමු pilot එකට ගැළපෙන workflow එක තෝරන්න.
2. [Tenant, company, branch සහ user permissions](Design/Rules.md) අනුව දත්ත වෙන් කරන ආකාරය බලන්න.
3. [Sri Lanka tax, payroll සහ privacy](Sri-Lanka/README.md) සඳහා සමාගමට අදාළ නීති සහ ලේඛන තහවුරු කරන්න.
4. [ගනුදෙනු ආරම්භයේ සිට අවසානය දක්වා උදාහරණ](Design/Transactions.md) සහ [පද්ධති සම්බන්ධතා, backup සහ recovery](Design/Operations.md) බලන්න.
5. [Development අදියර, පැරණි දත්ත මාරු කිරීම සහ release tests](Delivery/README.md) අනුව වැඩ සැලසුම් කරන්න.

**උදාහරණයක්** — එකම tenant එකට අයත් සමාගම් දෙකකට වෙනම ගිණුම් පොත් තබන්න. එක සමාගමක කොළඹ සහ ගාල්ල branches දෙකක් තිබුණොත් branch manager කෙනෙකුට තම branch එකේ දත්ත පමණක් පෙන්වන්න. සමාගම් දෙකේම වාර්තා බැලීමට අවසර ලැබූ අයෙකුට පමණක් ඒකාබද්ධ වාර්තාව පෙන්වන්න.

## විස්තරාත්මක සැලසුම්

[HR lifecycle](HR/Employee-Lifecycle.md) · [Payroll](Payroll/Runbook.md) · [Accounts close](Accounts/Close.md) · [Tax invoices](Tax/Invoice.md) · [Transport trips](Transport/Trips.md)

## Module directory

M01–M07 cover the shared platform. M08–M13 cover finance. M14–M16 cover people. M17–M30 cover commercial and operational work. M31–M33 cover governance, reporting and integrations. M34–M39 cover product lifecycle, planning, rentals, self-service, customer contracts and strategy. Numbers are references, not implementation order.

| ID | Folder | Responsibility |
|---|---|---|
| M01 | [Platform](Platform/README.md) | Tenant administration |
| M02 | [Identity](Identity/README.md) | Access management |
| M03 | [Master-Data](Master-Data/README.md) | Organization and master records |
| M04 | [Workflow](Workflow/README.md) | Approvals and tasks |
| M05 | [Documents](Documents/README.md) | Files and records |
| M06 | [Notifications](Notifications/README.md) | Communications |
| M07 | [Billing](Billing/README.md) | ERP subscription billing |
| M08 | [Accounts](Accounts/README.md) | Finance and accounting |
| M09 | [Tax](Tax/README.md) | Sri Lanka tax administration |
| M10 | [Treasury](Treasury/README.md) | Banking and cash |
| M11 | [Budgeting](Budgeting/README.md) | Planning and control |
| M12 | [Assets](Assets/README.md) | Fixed assets and leases |
| M13 | [Expenses](Expenses/README.md) | Staff expenses |
| M14 | [HR](HR/README.md) | Human resources |
| M15 | [Attendance](Attendance/README.md) | Time and leave |
| M16 | [Payroll](Payroll/README.md) | Sri Lanka payroll |
| M17 | [CRM](CRM/README.md) | Customer relationships |
| M18 | [Sales](Sales/README.md) | Order management |
| M19 | [POS](POS/README.md) | Retail checkout |
| M20 | [E-Commerce](E-Commerce/README.md) | Digital sales |
| M21 | [Procurement](Procurement/README.md) | Purchasing |
| M22 | [Inventory](Inventory/README.md) | Stock and valuation |
| M23 | [Warehouse](Warehouse/README.md) | Warehouse execution |
| M24 | [Transport](Transport/README.md) | Fleet and delivery |
| M25 | [Maintenance](Maintenance/README.md) | Equipment maintenance |
| M26 | [Manufacturing](Manufacturing/README.md) | Production planning and execution |
| M27 | [Quality](Quality/README.md) | Quality management |
| M28 | [Projects](Projects/README.md) | Project accounting |
| M29 | [Service](Service/README.md) | Support and field service |
| M30 | [Trade](Trade/README.md) | Imports and exports |
| M31 | [Compliance](Compliance/README.md) | Risk and governance |
| M32 | [Reporting](Reporting/README.md) | Analytics |
| M33 | [Integrations](Integrations/README.md) | External systems |
| M34 | [Product-Lifecycle](Product-Lifecycle/README.md) | Product development and retirement |
| M35 | [Planning](Planning/README.md) | Demand and supply planning |
| M36 | [Rentals](Rentals/README.md) | Equipment rental and returns |
| M37 | [Portals](Portals/README.md) | Customer, supplier and employee self-service |
| M38 | [Contract-Billing](Contract-Billing/README.md) | Customer subscriptions and recurring services |
| M39 | [Strategy](Strategy/README.md) | Objectives and investment portfolio |
