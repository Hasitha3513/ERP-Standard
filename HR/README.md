# M14 · Human resources

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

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

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((HR))
    M14.01 Workforce planning
    M14.02 Recruitment
    M14.03 Interviews and offers
    M14.04 Employment offers
    M14.05 Employee profiles
    M14.06 Contracts and appointments
    M14.07 Onboarding and probation
    M14.08 Transfers and promotions
    M14.09 Performance reviews
    M14.10 Learning and certifications
    M14.11 Grievances and discipline
    M14.12 Succession
    M14.13 Offboarding
    M14.14 Benefits and dependants
```

### Related end-to-end journeys

- [55 · Hire to retire](../V2/55-Hire-to-retire.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M14.01 · Workforce planning](Workforce-planning.md) | HR planner → Department head | Forecast staffing | Release openings |
| [UC-M14.02 · Recruitment](Recruitment.md) | Recruiter → Hiring manager | Register candidate | Select or decline |
| [UC-M14.03 · Interviews and offers](Interviews-and-offers.md) | Recruiter → Hiring manager | Schedule panel | Recommend offer |
| [UC-M14.04 · Employment offers](Employment-offers.md) | Recruiter → HR manager | Prepare salary package | Initiate hire |
| [UC-M14.05 · Employee profiles](Employee-profiles.md) | HR officer → HR manager | Check duplicate identity | Activate self-service |
| [UC-M14.06 · Contracts and appointments](Contracts-and-appointments.md) | HR officer → HR manager | Verify accepted terms | Renew or end |
| [UC-M14.07 · Onboarding and probation](Onboarding-and-probation.md) | HR coordinator → Line manager | Prepare equipment | Record decision |
| [UC-M14.08 · Transfers and promotions](Transfers-and-promotions.md) | HR officer → HR manager | Request transfer | Update scope and payroll allocation |
| [UC-M14.09 · Performance reviews](Performance-reviews.md) | Line manager → HR manager | Agree goals | Acknowledge outcome |
| [UC-M14.10 · Learning and certifications](Learning-and-certifications.md) | Training officer → Department head | Identify skill gap | Schedule renewal |
| [UC-M14.11 · Grievances and discipline](Grievances-and-discipline.md) | Employee relations officer → Independent HR reviewer | Receive confidential report | Record outcome and appeal |
| [UC-M14.12 · Succession](Succession.md) | Talent manager → HR director | Identify critical role | Revisit coverage |
| [UC-M14.13 · Offboarding](Offboarding.md) | HR officer → HR manager | Record notice | Archive |
| [UC-M14.14 · Benefits and dependants](Benefits-and-dependants.md) | Benefits officer → HR manager | Check eligibility | End coverage |
