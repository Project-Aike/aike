# Development Setup

## Prerequisites

Install:

- Node.js LTS
- pnpm
- Docker
- Git

Mobile development may additionally require Expo tooling and platform-specific Android/iOS development tools.

## Initial Setup

Clone the repository:

```bash
git clone https://github.com/Project-Aike/aike.git
cd aike
```

Install dependencies:

```bash
pnpm install
```

## Environment Configuration

Each application should document its required environment variables.

Do not commit `.env` files containing secrets.

Use `.env.example` files to document required configuration.

## Local Infrastructure

Docker Compose will provide local infrastructure services, including:

- PostgreSQL with PostGIS.
- Redis.

## Development Commands

The root workspace will expose commands for:

```bash
pnpm dev
pnpm build
pnpm lint
pnpm typecheck
pnpm test
```

Application-specific commands should also be available through workspace filters.

## Database Workflow

Database schema changes must use Drizzle migrations.

Do not rely on production schema synchronization or manual production database modifications.

## Testing

Run relevant tests before submitting changes.

Business logic should have unit tests, backend workflows should have integration tests, and critical user journeys should have end-to-end coverage.
