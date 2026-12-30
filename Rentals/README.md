# M36 · Equipment rental and returns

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
