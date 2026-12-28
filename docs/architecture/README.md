# Aike Architecture

## 1. Overview

Aike uses a modular monolithic architecture organized as a TypeScript monorepo.

The system consists of:

- A public landing website.
- An administrative portal.
- A central backend API.
- A unified role-based mobile application.
- Shared packages for domain logic, database access, authentication and API contracts.

The backend is the authoritative layer for business operations, permissions, delivery coordination and state transitions.

## 2. High-Level Architecture

```text
                 ┌──────────────────────┐
                 │     Landing Web      │
                 │       Next.js        │
                 └──────────┬───────────┘
                            │
                 ┌──────────▼───────────┐
                 │    Admin Portal      │
                 │       Next.js        │
                 └──────────┬───────────┘
                            │
                 ┌──────────▼───────────┐
                 │   Mobile Application │
                 │   Expo / React Native│
                 └──────────┬───────────┘
                            │
                     HTTPS / API
                            │
                 ┌──────────▼───────────┐
                 │      Hono API        │
                 │   Modular Monolith   │
                 └──────────┬───────────┘
                            │
          ┌─────────────────┼──────────────────┐
          │                 │                  │
   ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
   │ PostgreSQL  │   │    Redis    │   │ External    │
   │ + PostGIS   │   │  BullMQ     │   │ Providers   │
   └─────────────┘   └─────────────┘   └─────────────┘
```

## 3. Backend

The backend uses Hono with TypeScript and Node.js.

Responsibilities include:

- Authentication and authorization.
- Account and profile management.
- Delivery lifecycle management.
- Merchant operations.
- Rider coordination.
- Route and location matching.
- Collection verification.
- Notifications and integrations.
- Administrative operations.

Business logic should reside in domain/application modules rather than route handlers.

## 4. Database

PostgreSQL is the primary persistent datastore.

PostGIS supports geospatial operations such as:

- Location queries.
- Distance calculations.
- Geographic filtering.
- Route-related spatial operations.

Drizzle ORM provides typed database access and schema migrations.

## 5. Mobile Application

Aike uses one unified Expo/React Native application.

The application supports role-specific experiences for:

- Recipients.
- Individual senders.
- Riders.
- Merchants.

Role-specific navigation and capabilities must not replace backend authorization.

## 6. Mapping

Google Maps Platform provides mapping and geospatial user experiences.

All provider-specific functionality should be isolated behind internal interfaces so that business logic does not depend directly on Google Maps SDK types.

## 7. Background Processing

Redis and BullMQ support asynchronous work, including:

- Notifications.
- Delivery-related background tasks.
- Scheduled processing.
- Retryable integration operations.

Persistent business state remains in PostgreSQL.

## 8. Architectural Direction

Aike will begin as a modular monolith.

Microservices will only be considered when concrete scaling, operational or organizational requirements justify the additional complexity.
