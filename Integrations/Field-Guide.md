# M33 · Uncertain outcomes

[Integrations specifications](README.md) · [Reference library](../Resources/README.md)

## Decision for the process owner

Which external systems can confirm whether a request was accepted after a timeout?

## Screen and review requirements

Show external reference, business key, attempt count, masked error, known outcome and next safe action. Restrict replay authority.

## Worked example

A payment provider accepts an instruction but the connection fails. Query the original reference before replay. A later confirmation closes the same instruction.

## What to reconcile

Compare distinct accepted business operations with local outcomes. Multiple attempts are not multiple payments.

## Related teams and records

[Treasury](../Treasury/README.md) · [Notifications](../Notifications/README.md)

Use this example in a [requirements workshop](../Resources/Workshop.md). Quantities, amounts and approval limits are illustrative.
