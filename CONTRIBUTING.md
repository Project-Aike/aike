# Contributing to Aike

## Development Principles

- Keep changes focused and reviewable.
- Follow existing architectural boundaries.
- Write tests for new business logic.
- Validate external input at application boundaries.
- Never rely exclusively on frontend authorization.
- Avoid unnecessary dependencies.
- Update documentation when behavior or architecture changes.

## Branch Naming

Use descriptive branch names:

```text
feature/delivery-creation
feature/rider-route-matching
fix/otp-verification
docs/api-authentication
refactor/delivery-domain
```

## Commit Convention

Use conventional commits:

```text
feat: add delivery creation
fix: prevent duplicate OTP collection
docs: document authentication flow
refactor: extract delivery service
test: add route matching tests
chore: configure workspace tooling
```

## Pull Requests

Every pull request should:

1. Explain the purpose of the change.
2. Describe important implementation decisions.
3. Include relevant tests.
4. Mention database migrations where applicable.
5. Update documentation when necessary.
6. Avoid unrelated changes.

## Security

- Never commit credentials, tokens or private keys.
- Use environment variables for secrets.
- Validate and authorize every sensitive backend operation.
- Report security vulnerabilities privately rather than publishing exploit details.
