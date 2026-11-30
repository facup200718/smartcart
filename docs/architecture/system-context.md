# SmartCart AI — System Context

## 1. Purpose

SmartCart AI is an e-commerce platform focused on technology products. It allows customers to browse products, manage shopping carts, and purchase products through an order processing workflow.

The platform also provides an AI-powered shopping assistant that helps customers discover products and receive personalized recommendations.

## 2. System Actors

### Customer

The customer interacts with SmartCart AI through the web application.

Main interactions:
- Browse the product catalog.
- View product details and prices.
- Manage a shopping cart.
- Place orders.
- Check order status.
- Interact with the AI Shopping Assistant.

### Administrator

The administrator manages the platform's product catalog and inventory information.

Main interactions:
- Manage products.
- Update product information and prices.
- Manage product availability.

## 3. External Systems

### Large Language Model (LLM) Provider

An external AI provider used by the AI Shopping Assistant to understand customer requests and generate product recommendations.

### Notification Provider

An external provider used to deliver customer notifications, such as order confirmations and order status updates.

## 4. System Boundary

SmartCart AI is responsible for:
- Product catalog management.
- Shopping cart management.
- Order processing.
- Inventory management.
- Customer management.
- AI-powered product recommendations.
- Customer notifications.

External providers are responsible for:
- LLM inference.
- Notification delivery.

## 5. Context Diagram

```mermaid
flowchart TB
    Customer[Customer]
    Admin[Administrator]

    SmartCart[SmartCart AI]

    LLM[LLM Provider]
    Notification[Notification Provider]

    Customer -->|Browse, shop and track orders| SmartCart
    Customer <-->|Shopping assistance| SmartCart

    Admin -->|Manage products and inventory| SmartCart

    SmartCart <-->|AI requests and responses| LLM
    SmartCart -->|Send notifications| Notification
```

## 6. Assumptions

- Customers can purchase products without creating an account (guest checkout).
- The platform initially focuses exclusively on technology products.
- Payments will be simulated in the initial version.
- The AI Shopping Assistant recommends products available in the platform catalog.

## 7. Scope

This document describes the system from a high-level perspective. Internal microservices, databases, communication protocols, and infrastructure are documented separately.