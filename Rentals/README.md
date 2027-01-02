# M36 · Equipment rental and returns

[Mind map and use cases](#process-map) · [E2E journeys](../V2/README.md)

[ERP index](../README.md) · [Common requirements](../Design/Rules.md) · [Worked example](Field-Guide.md)

**Responsible roles** — Rental coordinator / rental manager

## Functional scope

Rentable units and idle days • Booking load and outstanding deposits • Assets in custody and overdue returns • Open claims and unsettled deposits.

## Main workflow

Rental pool and rates → Reservations and deposits → Checkout and extensions → Return inspection and settlement.

## Data and interfaces

[Assets](../Assets/README.md) · [Maintenance](../Maintenance/README.md) · [Sales](../Sales/README.md) · [Treasury](../Treasury/README.md)

Show availability by serial, pickup window, inspection buffer, refundable deposit and open damage claims.

## Acceptance scenario M36-01

An excavator returns at 14:00. A two-hour inspection buffer prevents a 15:00 booking. A failed inspection extends the hold past 16:00. Reconcile units out, units undergoing inspection and available units to the owned or authorized rental pool.

## Submodule specifications

[Data catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M36.01 | [Rental pool and rates](Rental-pool-and-rates.md) | `rental_item`, `rental_rate` | Rental clerk → Rental manager |
| M36.02 | [Reservations and deposits](Reservations-and-deposits.md) | `rental_booking`, `booking_unit` | Rental coordinator → Rental manager |
| M36.03 | [Checkout and extensions](Checkout-and-extensions.md) | `rental_dispatch`, `rental_meter` | Rental agent → Rental supervisor |
| M36.04 | [Return inspection and settlement](Return-inspection-and-settlement.md) | `rental_return`, `rental_settlement` | Returns inspector → Finance reviewer |

## Process map

[All journeys](../V2/README.md) · [Diagram guide](../V2/Model-Guide.md)

```mermaid
mindmap
  root((Rentals))
    M36.01 Rental pool and rates
    M36.02 Reservations and deposits
    M36.03 Checkout and extensions
    M36.04 Return inspection and settlement
```

### Related end-to-end journeys

- [93 · Rent to return](../V2/93-Rent-to-return.md)

### Use cases

Each row links to the full workflow, decision rule, permissions, data definitions and acceptance checks. The last column identifies the final workflow action. A held case remains open.

| Use case | Operator → reviewer | Starting action | Final action |
|---|---|---|---|
| [UC-M36.01 · Rental pool and rates](Rental-pool-and-rates.md) | Rental clerk → Rental manager | Check title and eligibility | Publish availability |
| [UC-M36.02 · Reservations and deposits](Reservations-and-deposits.md) | Rental coordinator → Rental manager | Quote dates | Commit reservation |
| [UC-M36.03 · Checkout and extensions](Checkout-and-extensions.md) | Rental agent → Rental supervisor | Verify recipient | Update return date |
| [UC-M36.04 · Return inspection and settlement](Return-inspection-and-settlement.md) | Returns inspector → Finance reviewer | Check serial and accessories | Refund or collect balance |
