# ADR-0001: Technology Stack

- Status: Accepted
- Date: 2026-12-28
- Project: Aike

## Context

Aike requires a maintainable application foundation supporting delivery coordination, merchant workflows, rider experiences, geospatial matching and administrative operations.

The stack must support rapid development without introducing unnecessary infrastructure complexity.

## Decisions

### Backend

Hono with TypeScript and Node.js.

### Database

PostgreSQL with PostGIS for relational and geospatial capabilities.

### ORM

Drizzle ORM for typed database access and migrations.

### Web

Next.js for the public website and administrative portal.

### Mobile

Expo and React Native using one unified role-based application.

### Maps

Google Maps Platform, accessed through an internal provider abstraction.

### Monorepo

pnpm workspaces and Turborepo.

### Validation and API Contracts

Zod for runtime validation and OpenAPI for API documentation.

### Background Jobs

Redis and BullMQ.

### Testing

- Vitest for unit and integration tests.
- Playwright for web end-to-end tests.
- Maestro for mobile end-to-end tests.

### Infrastructure

Docker for containerization and GitHub Actions for CI.

## Consequences

### Positive

- Shared TypeScript ecosystem.
- Strong type safety across application boundaries.
- Reduced duplication through shared packages.
- One mobile codebase for all user roles.
- Geospatial capabilities through PostGIS.
- Provider abstraction reduces mapping vendor lock-in.
- Modular monolith reduces initial operational complexity.

### Trade-offs

- Monorepo tooling requires consistent dependency and build management.
- Unified mobile navigation requires careful role and permission boundaries.
- Google Maps introduces external API costs and vendor dependencies.
- Modular architecture requires discipline to maintain clear boundaries.

## Alternatives Considered

- NestJS or Fastify instead of Hono.
- Prisma instead of Drizzle.
- Mapbox instead of Google Maps Platform.
- Separate mobile applications instead of a unified application.
- Microservices instead of a modular monolith.

## Final Decision

The selected technology stack is approved as the baseline for Aike V1.

Changes require a documented architectural decision.
