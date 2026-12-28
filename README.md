# Aike

Aike is a delivery coordination platform connecting recipients, senders, merchants, and riders.

This repository contains the primary application monorepo for the Aike platform.

## Technology Stack

| Area | Technology |
|---|---|
| Language | TypeScript |
| Runtime | Node.js LTS |
| Monorepo | pnpm + Turborepo |
| Backend | Hono |
| Web applications | Next.js |
| Mobile | Expo + React Native |
| Database | PostgreSQL + PostGIS |
| ORM | Drizzle ORM |
| Validation | Zod |
| API documentation | OpenAPI |
| Server state | TanStack Query |
| Client state | Zustand |
| Background jobs | Redis + BullMQ |
| Maps | Google Maps Platform |
| Web UI | Tailwind CSS + shadcn/ui |
| Testing | Vitest + Playwright + Maestro |
| Infrastructure | Docker + GitHub Actions |
| Object storage | S3-compatible storage |

## Applications

| Directory | Purpose |
|---|---|
| `apps/landing` | Public website |
| `apps/admin` | Administrative and operations portal |
| `apps/api` | Core backend API |
| `apps/mobile` | Unified role-based mobile application |

## Shared Packages

| Directory | Purpose |
|---|---|
| `packages/contracts` | Shared schemas and API contracts |
| `packages/domain` | Framework-independent business logic |
| `packages/database` | Drizzle schemas, migrations and database access |
| `packages/auth` | Authentication primitives |
| `packages/api-client` | Typed API client |
| `packages/config` | Shared configuration |
| `packages/ui` | Reusable web UI components |
| `packages/utils` | Shared utilities |

## Architecture Principles

1. Begin with a modular monolith.
2. PostgreSQL is the source of truth for persistent business data.
3. Redis is used for background jobs and transient coordination, not permanent business records.
4. Keep domain logic independent of frameworks and infrastructure.
5. Isolate Google Maps integrations behind provider interfaces.
6. Enforce authentication and authorization on the backend.
7. Maintain one mobile application with distinct role-based experiences.
8. Keep API contracts explicit, validated and versionable.
9. Document significant architectural decisions.
10. Prefer tested, incremental and reviewable changes.

## Product Baseline

- Recipient is the default account experience.
- Recipients may also become senders after satisfying the applicable profile, contact and location requirements.
- Individual senders are supported, but merchant workflows are the priority.
- Merchant onboarding is a distinct experience.
- Batch delivery creation and bulk order management are merchant-only capabilities.
- Rider-declared routes are editable matching inputs, not permanent location restrictions.
- Declared routes must remain distinct from current destinations and active journeys.
- Recipient collection uses a single-use, time-limited OTP as a bearer collection credential.
- Backend verification authorizes package handover.

## Repository Structure

```text
apps/
  landing/
  admin/
  api/
  mobile/

packages/
  contracts/
  domain/
  database/
  auth/
  api-client/
  config/
  ui/
  utils/

docs/
  architecture/
  decisions/
  api/
  development/

infra/
  docker/
  deployment/

.github/
  workflows/
  ISSUE_TEMPLATE/
```

## Development

See `docs/development/README.md` for local development instructions.

See `docs/architecture/README.md` for system architecture.

## Contributing

See `CONTRIBUTING.md`.

## License

No license has been selected. All rights are reserved by default.
