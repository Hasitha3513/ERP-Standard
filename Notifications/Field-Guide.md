# M06 · Delivery outcomes

[Notifications specifications](README.md) · [Reference library](../Resources/README.md)

## Decision for the process owner

Which notices are optional, which channels are allowed and what constitutes delivery evidence?

## Screen and review requirements

Separate queued, accepted by provider, delivered, failed and unknown. Display masked destination and last attempt. Restrict recipient edits.

## Worked example

An SMS provider times out after accepting a message. Query the existing reference. An unknown outcome stays under review until a safe retry is possible.

## What to reconcile

Count unique messages and attempts separately. Delivery rate uses distinct confirmed messages over eligible dispatched messages.

## Related teams and records

[Documents](../Documents/README.md) · [Integrations](../Integrations/README.md)

Use this example in a [requirements workshop](../Resources/Workshop.md). Quantities, amounts and approval limits are illustrative.
