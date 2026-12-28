
# Monorepo Structure

## Overview

Aike uses pnpm workspaces and Turborepo to manage applications and shared packages.

```text
aike/
├── apps/
│   ├── landing/
│   ├── admin/
│   ├── api/
│   └── mobile/
│
├── packages/
│   ├── contracts/
│   ├── domain/
│   ├── database/
│   ├── auth/
│   ├── api-client/
│   ├── config/
│   ├── ui/
│   └── utils/
│
├── docs/
│   ├── architecture/
│   ├── decisions/
│   ├── api/
│   └── development/
│
├── infra/
│   ├── docker/
│   └── deployment/
│
├── .github/
│   ├── workflows/
│   └── ISSUE_TEMPLATE/
│
├── compose.yaml
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── tsconfig.base.json
├── .gitignore
└── README.md
```

## Applications

### apps/landing

Public-facing website.

### apps/admin

Administrative interface for authorized operations personnel.

### apps/api

Central Hono backend application.

### apps/mobile

Unified Expo/React Native application.

## Shared Packages

### packages/contracts

Shared request/response schemas and API contracts.

### packages/domain

Business entities, domain rules and domain services.

### packages/database

Drizzle schemas, migrations, database connection and repositories.

### packages/auth

Shared authentication and authorization primitives.

### packages/api-client

Typed client for consuming the backend API.

### packages/config

Shared TypeScript, linting and tooling configuration.

### packages/ui

Reusable web components.

### packages/utils

Small framework-independent utilities.

## Dependency Guidelines

1. Applications may depend on shared packages.
2. Domain logic must not depend on application frameworks.
3. Database implementation details must not leak into frontend applications.
4. Contracts must not contain database-specific implementation details.
5. Shared packages should have clearly defined public exports.
6. Avoid circular dependencies.
