# SmartCart AI — Software Architecture

## 1. Overview

SmartCart AI follows a microservices architecture.

Each microservice is responsible for a specific business capability and owns its data.

Services communicate through two mechanisms:

- **REST APIs:** synchronous communication for operations that require an immediate response.
- **Apache Kafka:** asynchronous communication for business events.

## 2. Microservices

| Microservice | Responsibility | Technology |
|---|---|---|
| API Gateway | Entry point for client requests and routing | Spring Cloud Gateway |
| User Service | Customer account and profile management | Java, Spring Boot |
| Product Service | Product catalog, categories and prices | Java, Spring Boot |
| Cart Service | Shopping cart management | Java, Spring Boot, Redis |
| Order Service | Order creation and lifecycle management | Java, Spring Boot |
| Inventory Service | Stock management and reservations | Java, Spring Boot |
| AI Assistant | Conversational shopping assistance and recommendations | Python, FastAPI |
| Notification Service | Customer notifications | Java, Spring Boot |

## 3. Data Ownership

Each service owns its data and is responsible for managing its persistence.

| Service | Storage |
|---|---|
| User Service | PostgreSQL |
| Product Service | PostgreSQL |
| Cart Service | Redis |
| Order Service | PostgreSQL |
| Inventory Service | PostgreSQL |
| AI Assistant | PostgreSQL |
| Notification Service | To be defined |

Services do not directly access another service's database.

## 4. Communication Patterns

### Synchronous Communication

REST APIs are used when a service needs an immediate response from another service.

Examples:
- API Gateway forwarding requests to backend services.
- Order Service retrieving shopping cart information.
- Order Service retrieving product details and prices.

### Asynchronous Communication

Apache Kafka is used to exchange business events between services.

Examples:
- `order.created`
- `inventory.reserved`
- `inventory.reservation_failed`
- `order.confirmed`
- `order.rejected`

This approach reduces direct dependencies between services and allows consumers to process events independently.

## 5. Architecture Diagram

```mermaid
flowchart TB
    Client[Web Client]

    Gateway[API Gateway]

    User[User Service]
    Product[Product Service]
    Cart[Cart Service]
    Order[Order Service]
    Inventory[Inventory Service]
    AI[AI Shopping Assistant]
    Notification[Notification Service]

    Kafka[(Apache Kafka)]

    UserDB[(User PostgreSQL)]
    ProductDB[(Product PostgreSQL)]
    CartDB[(Redis)]
    OrderDB[(Order PostgreSQL)]
    InventoryDB[(Inventory PostgreSQL)]
    AIDB[(AI PostgreSQL)]

    Client --> Gateway

    Gateway --> User
    Gateway --> Product
    Gateway --> Cart
    Gateway --> Order
    Gateway --> AI

    Order -->|REST| Cart
    Order -->|REST| Product

    Order <-->|Events| Kafka
    Inventory <-->|Events| Kafka
    Notification <-->|Events| Kafka

    User --> UserDB
    Product --> ProductDB
    Cart --> CartDB
    Order --> OrderDB
    Inventory --> InventoryDB
    AI --> AIDB
```

## 6. Architectural Principles

- **Single Responsibility:** each microservice owns a specific business capability.
- **Database per Service:** each service owns its persistence.
- **Loose Coupling:** services communicate through well-defined contracts.
- **Event-Driven Architecture:** Kafka enables asynchronous communication.
- **API Gateway:** clients access backend capabilities through a single entry point.

## 7. Scope and Future Improvements

The initial implementation will prioritize core business functionality and local development.

The following topics will be addressed incrementally:
- Authentication and authorization.
- Event schema management.
- Distributed tracing and observability.
- Retry mechanisms and dead-letter queues.
- Cloud deployment and orchestration.