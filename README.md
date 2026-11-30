# SmartCart AI

An event-driven e-commerce platform for technology products, featuring an AI-powered shopping assistant.

## Overview

SmartCart AI is a personal software engineering project designed to explore and demonstrate modern backend development practices using microservices architecture and event-driven communication.

The platform allows customers to browse technology products, manage shopping carts, and place orders. It also includes an AI-powered assistant that helps customers discover products and make purchasing decisions.

## Architecture

The system follows a microservices architecture with asynchronous communication through Apache Kafka and synchronous communication through REST APIs.

### Main components

- API Gateway
- User Service
- Product Service
- Cart Service
- Order Service
- Inventory Service
- AI Shopping Assistant
- Notification Service

### Technology stack

| Technology | Purpose |
|---|---|
| Java 21 | Backend development |
| Spring Boot | Microservices |
| Spring Cloud Gateway | API Gateway |
| Python / FastAPI | AI Assistant |
| Apache Kafka | Event-driven communication |
| PostgreSQL | Relational persistence |
| Redis | Shopping cart storage |
| Docker | Local infrastructure |
| Maven | Dependency management |

## Repository structure

This repository contains the central project documentation.

Individual microservices and infrastructure components will be maintained in separate repositories.

```text
smartcart/
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── project-roadmap.md
└── README.md
```

## Project status

**Status:** In development.

The project is currently in its initial architecture and setup phase.