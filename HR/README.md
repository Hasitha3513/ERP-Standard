# M14 · Human resources

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — HR officer / department head

**Practical example** — [Rehire and transfers](Field-Guide.md)

## Functional scope

Workforce plans, recruitment, contracts, onboarding, transfers, performance, learning, grievances, succession and exit.

## Main workflow

Approve vacancy → select → hire → onboard → review → transfer or exit.

## Data and interfaces

- Key business fields include employee number, position, contract dates, manager, grade, status.
- Coordinate with [Master-Data](../Master-Data/README.md), [Identity](../Identity/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Headcount, vacancies, turnover, expiring contracts.

## Acceptance scenario M14-01

A future transfer changes reporting lines only on its effective date.

[Detailed operating plan](Employee-Lifecycle.md)

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M14.01 | [Workforce planning](Workforce-planning.md) | `position`, `vacancy`, `position_budget` | HR planner → Department head |
| M14.02 | [Recruitment](Recruitment.md) | `candidate`, `application` | Recruiter → Hiring manager |
| M14.03 | [Interviews and offers](Interviews-and-offers.md) | `interview`, `assessment` | Recruiter → Hiring manager |
| M14.04 | [Employment offers](Employment-offers.md) | `job_offer`, `offer_response` | Recruiter → HR manager |
| M14.05 | [Employee profiles](Employee-profiles.md) | `employee`, `emergency_contact`, `employee_bank`, `employee_identity` | HR officer → HR manager |
| M14.06 | [Contracts and appointments](Contracts-and-appointments.md) | `employment`, `contract_revision`, `employment_assignment` | HR officer → HR manager |
| M14.07 | [Onboarding and probation](Onboarding-and-probation.md) | `onboarding`, `onboarding_task` | HR coordinator → Line manager |
| M14.08 | [Transfers and promotions](Transfers-and-promotions.md) | `staff_move`, `move_review` | HR officer → HR manager |
| M14.09 | [Performance reviews](Performance-reviews.md) | `appraisal`, `performance_goal` | Line manager → HR manager |
| M14.10 | [Learning and certifications](Learning-and-certifications.md) | `course`, `enrolment` | Training officer → Department head |
| M14.11 | [Grievances and discipline](Grievances-and-discipline.md) | `staff_case`, `case_hearing`, `case_access` | Employee relations officer → Independent HR reviewer |
| M14.12 | [Succession](Succession.md) | `succession_plan`, `successor` | Talent manager → HR director |
| M14.13 | [Offboarding](Offboarding.md) | `separation`, `clearance` | HR officer → HR manager |
| M14.14 | [Benefits and dependants](Benefits-and-dependants.md) | `benefit_plan`, `benefit_enrolment` | Benefits officer → HR manager |
