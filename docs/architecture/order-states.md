# SmartCart AI — Order States

## 1. Purpose

This document describes the lifecycle of an order and the possible state transitions during the checkout process.

## 2. Order States

| State | Description |
|---|---|
| PENDING | The order has been created and is waiting for processing. |
| RESERVING_INVENTORY | The system is attempting to reserve the requested stock. |
| VALIDATING_PRICE | Product prices are being validated before confirming the order. |
| CONFIRMED | The order has been successfully confirmed. |
| REJECTED | The order could not be processed because inventory reservation failed. |
| PRICE_CHANGED | One or more product prices changed during checkout. |
| VALIDATION_FAILED | Price validation could not be completed because of a technical failure. |

## 3. State Diagram

```mermaid
stateDiagram-v2
    [*] --> PENDING

    PENDING --> RESERVING_INVENTORY

    RESERVING_INVENTORY --> VALIDATING_PRICE: Inventory reserved
    RESERVING_INVENTORY --> REJECTED: Inventory reservation failed

    VALIDATING_PRICE --> CONFIRMED: Prices unchanged
    VALIDATING_PRICE --> PRICE_CHANGED: Prices changed
    VALIDATING_PRICE --> VALIDATION_FAILED: Validation retries exhausted

    CONFIRMED --> [*]
    REJECTED --> [*]
    PRICE_CHANGED --> [*]
    VALIDATION_FAILED --> [*]
```

## 4. Business Rules

- An order can only be confirmed after successful inventory reservation.
- An order cannot be confirmed if product prices have changed.
- A temporary Product Service failure must not be interpreted as a price change.
- Price validation failures are retried before marking the order as VALIDATION_FAILED.
- Orders rejected due to insufficient inventory cannot proceed to price validation.

## 5. Notes

- Order Service owns the order lifecycle and is responsible for changing order states.
- Inventory Service owns stock availability and reservations.
- The order status should be available through an API so customers can track their purchases.
- Inventory release and compensation workflows will be detailed during implementation.