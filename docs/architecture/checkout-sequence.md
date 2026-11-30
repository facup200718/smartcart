# SmartCart AI — Checkout Sequence

## 1. Purpose

This document describes the successful checkout flow, from the moment a customer confirms a purchase until the order is confirmed.

## 2. Participants

- **Customer:** initiates the checkout process.
- **API Gateway:** routes the request to Order Service.
- **Order Service:** coordinates the checkout workflow.
- **Cart Service:** provides the customer's shopping cart.
- **Product Service:** provides product information and current prices.
- **Kafka:** transports asynchronous business events.
- **Inventory Service:** validates availability and reserves stock.

## 3. Checkout Flow

1. The customer submits a checkout request.
2. API Gateway forwards the request to Order Service.
3. Order Service retrieves the shopping cart from Cart Service.
4. Order Service retrieves product information and prices from Product Service.
5. Order Service calculates the total and creates a PENDING order.
6. Order Service publishes the `order.created` event to Kafka.
7. Inventory Service consumes the event and attempts to reserve the requested stock.
8. Inventory Service publishes `inventory.reserved` to Kafka.
9. Order Service consumes the event and validates product prices again.
10. If prices remain unchanged, Order Service confirms the order and publishes `order.confirmed`.

## 4. Sequence Diagram

```mermaid
sequenceDiagram
    actor Customer
    participant Gateway as API Gateway
    participant Order as Order Service
    participant Cart as Cart Service
    participant Product as Product Service
    participant Kafka
    participant Inventory as Inventory Service

    Customer->>Gateway: Submit checkout request
    Gateway->>Order: POST /api/v1/orders

    Order->>Cart: GET cart
    Cart-->>Order: Cart items

    Order->>Product: Get product details and prices
    Product-->>Order: Product information and prices

    Order->>Order: Calculate total and create PENDING order
    Order->>Kafka: Publish order.created

    Order-->>Customer: 202 Accepted + orderId

    Kafka-->>Inventory: order.created
    Inventory->>Inventory: Validate and reserve stock
    Inventory->>Kafka: Publish inventory.reserved

    Kafka-->>Order: inventory.reserved
    Order->>Product: Validate prices again
    Product-->>Order: Current prices

    Order->>Order: Confirm order
    Order->>Kafka: Publish order.confirmed
```

## 5. Important Notes

- The checkout process is asynchronous after the order is created.
- The initial order response does not mean the order is confirmed.
- Inventory Service is responsible for stock reservations.
- Order Service is responsible for the order lifecycle.
- Product Service is the source of truth for product prices.
- The order stores a snapshot of product names and prices.
- The final price validation prevents silently