
# Aike Git Commit Methodology

**Document:** Git Commit Conventions  
**Project:** Aike  
**Status:** Approved  
**Version:** 1.0  
**Last Updated:** December 2026

---

## 1. Purpose

This document establishes the standard Git commit methodology for the Aike project.

The objective is to maintain a consistent, descriptive, traceable and maintainable Git history throughout the project's development lifecycle.

Commit messages must communicate:

- What changed.
- Why the change was necessary.
- Which part of the project was affected.
- Whether the change introduces breaking changes.
- Any relevant implementation or architectural context.

Aike uses **Conventional Commits**, extended with project-specific scopes and documentation requirements.

All contributors, including developers using AI coding agents, must follow this methodology.

## 2. Commit Message Structure

Every commit must follow this structure:

```text
<type>(<scope>): <short description>

[optional body]

[optional footer(s)]
```

### Components

| Component | Requirement | Description |
|---|---|---|
| Type | Required | Identifies the nature of the change. |
| Scope | Recommended | Identifies the affected application, package or project area. |
| Description | Required | Summarizes the change. |
| Body | Conditional | Explains context, motivation and important details. |
| Footer | Conditional | References issues, breaking changes or other metadata. |

### Example

```text
feat(api): introduce delivery creation workflow

Implement the initial delivery creation application workflow,
including request validation and domain-level input handling.

The workflow establishes the foundation for subsequent delivery
lifecycle operations.

Refs: AIKE-24
```

## 3. Commit Types

The commit type must accurately represent the primary purpose of the change.

### 3.1 Feature and Product Changes

| Type | Purpose | Example |
|---|---|---|
| `feat` | Introduces a new feature or capability. | `feat(mobile): add recipient delivery tracking` |
| `fix` | Corrects a defect or unintended behavior. | `fix(api): prevent duplicate collection verification` |
| `perf` | Improves performance without changing intended behavior. | `perf(matching): optimize rider candidate selection` |

### 3.2 Code Quality and Maintenance

| Type | Purpose | Example |
|---|---|---|
| `refactor` | Restructures existing code without changing external behavior. | `refactor(api): separate delivery domain services` |
| `style` | Applies formatting or stylistic changes without affecting logic. | `style(web): standardize component formatting` |
| `test` | Adds, modifies or corrects tests. | `test(api): cover delivery authorization rules` |
| `build` | Changes build systems, dependencies or compilation configuration. | `build(monorepo): configure workspace dependencies` |
| `ci` | Changes continuous integration or delivery pipelines. | `ci(github): add pull request validation workflow` |
| `chore` | Handles routine maintenance not covered by another type. | `chore(repo): update editor configuration` |

### 3.3 Documentation and Project Management

| Type | Purpose | Example |
|---|---|---|
| `docs` | Adds or updates project documentation. | `docs(architecture): document backend architecture` |
| `revert` | Reverts a previous commit. | `revert(api): revert delivery validation change` |

### Type Selection Rules

1. Use `feat` when introducing new user-facing or system capabilities.
2. Use `fix` when correcting existing behavior.
3. Use `refactor` when changing internal structure without changing intended behavior.
4. Use `docs` when the change is exclusively documentation.
5. Use `test` when the primary purpose is test coverage.
6. Use `build` for dependency and build configuration changes.
7. Use `ci` for automation pipeline changes.
8. Use `chore` for general repository maintenance.
9. Avoid using `chore` as a catch-all for changes that have a more appropriate type.

## 4. Commit Scopes

Scopes identify the area of the project affected by a commit.

Scopes should be lowercase, concise and consistent.

### 4.1 Repository Scopes

| Scope | Description |
|---|---|
| `repo` | General repository structure and configuration. |
| `monorepo` | Workspace-wide configuration and tooling. |
| `docs` | General project documentation. |
| `architecture` | System architecture and technical design. |
| `planning` | Roadmaps, milestones and project planning. |
| `github` | GitHub repository configuration and automation. |
| `dependencies` | Dependency updates. |

### 4.2 Application Scopes

| Scope | Description |
|---|---|
| `api` | Backend API. |
| `mobile` | Unified mobile application. |
| `landing` | Public website. |
| `admin` | Administrative portal. |

### 4.3 Shared Package Scopes

| Scope | Description |
|---|---|
| `contracts` | Shared schemas and API contracts. |
| `domain` | Domain models and business rules. |
| `database` | Database schemas, migrations and access. |
| `auth` | Authentication and authorization. |
| `api-client` | API client functionality. |
| `config` | Shared configuration. |
| `ui` | Shared UI components. |
| `utils` | Shared utilities. |

### 4.4 Infrastructure Scopes

| Scope | Description |
|---|---|
| `docker` | Containerization and Docker configuration. |
| `deployment` | Deployment configuration. |
| `database` | Database infrastructure. |
| `monitoring` | Logging, metrics and observability. |
| `security` | Security-related infrastructure and controls. |

### Scope Rules

- Use the narrowest meaningful scope.
- Use a single scope when one clearly represents the change.
- Omit the scope when the change genuinely spans unrelated areas.
- Do not invent new scopes unnecessarily.
- Use established scope names consistently.
- Avoid scopes that merely repeat the commit type.

Examples:

```text
feat(api): add delivery creation
docs(architecture): document system boundaries
chore(monorepo): configure workspace tooling
fix(database): correct delivery status constraint
ci(github): validate pull requests
```

## 5. Description Rules

The description must summarize the change clearly and directly.

### Requirements

1. Use the imperative mood.
2. Begin with a lowercase letter after the colon.
3. Do not end the description with a full stop.
4. Prefer concise descriptions, generally no more than 72 characters.
5. Describe the change rather than the development activity.
6. Avoid vague descriptions.
7. Do not include unnecessary implementation details.

### Good Examples

```text
feat(mobile): introduce rider route management
fix(api): reject expired collection OTPs
docs(architecture): define application boundaries
refactor(domain): centralize delivery status transitions
ci(github): add automated test workflow
```

### Bad Examples

```text
updated some files
fixed things
added code
changes
working on mobile
miscellaneous updates
final changes
```

### Imperative Mood

Use descriptions that state what the commit does.

| Prefer | Avoid |
|---|---|
| `add delivery tracking` | `added delivery tracking` |
| `implement OTP verification` | `implementing OTP verification` |
| `remove obsolete configuration` | `removed obsolete configuration` |
| `update architecture documentation` | `updated architecture documentation` |

## 6. Commit Body

The commit body provides additional context when the subject alone is insufficient.

A body is strongly recommended for:

- Significant features.
- Architectural changes.
- Complex bug fixes.
- Security-related changes.
- Database schema modifications.
- Dependency migrations.
- Changes affecting multiple applications.
- Changes with non-obvious design decisions.

### Recommended Body Structure

```text
<what changed>

<why the change was necessary>

<important implementation details or constraints>
```

### Example

```text
feat(matching): introduce rider route matching foundation

Establish the initial route matching capability for associating
delivery requests with riders based on declared travel routes.

The matching process considers route overlap and corridor
compatibility rather than restricting riders to permanent locations.

Declared routes remain editable and must not be treated as a
rider's current destination or active journey.
```

### Body Guidelines

- Explain the motivation behind significant changes.
- Mention important behavioral consequences.
- Document relevant constraints.
- Explain non-obvious implementation decisions.
- Avoid repeating the subject line.
- Do not turn commit messages into lengthy implementation reports.
- Do not claim tests passed unless they were actually executed.

## 7. Commit Footers

Footers provide structured metadata at the end of a commit message.

### 7.1 Issue References

Use issue references when a commit addresses tracked work.

```text
Refs: AIKE-24
```

Use `Closes` or `Fixes` when the commit is intended to close a corresponding issue.

```text
Closes: AIKE-24
```

### 7.2 Breaking Changes

Breaking changes must be explicitly identified.

Use either:

```text
feat(api)!: change delivery creation request format
```

Or:

```text
feat(api): change delivery creation request format

BREAKING CHANGE: The previous request structure is no longer
supported. Clients must use the new delivery payload format.
```

Breaking changes must describe:

- What changed.
- Why compatibility is affected.
- What consumers must do to migrate.

### 7.3 Additional References

Where appropriate, reference:

- Related architectural decisions.
- Related issues.
- Related pull requests.
- External specifications.

Example:

```text
Refs: AIKE-42
ADR: docs/decisions/0004-delivery-state-management.md
```

## 8. Documentation-Only Commits

Documentation is a first-class part of the Aike repository.

Documentation-only changes must use the `docs` type.

Examples:

```text
docs(repo): establish project documentation structure
docs(architecture): document modular monolith architecture
docs(decisions): record approved technology stack
docs(product): document recipient collection workflow
docs(development): establish git commit methodology
```

### Documentation Commit Requirements

For significant documentation changes:

- Identify the affected documentation area.
- Describe the subject being documented.
- Preserve consistency with approved project decisions.
- Do not describe planned functionality as implemented functionality.
- Update related documentation when an architectural decision changes.

## 9. Repository Initialization Commits

Initial repository setup may involve multiple documentation and configuration files.

Where changes form one coherent setup milestone, they may be grouped into a single commit.

Recommended message:

```text
chore(repo): establish initial Aike repository foundation

Initialize the Aike repository structure and establish the
project's foundational documentation.

Add the initial project README, architecture overview,
technology stack decisions, development guidelines and
repository contribution standards.

Document the approved technology baseline:

- Hono with TypeScript for the backend.
- PostgreSQL with PostGIS for persistent and geospatial data.
- Drizzle ORM for database access and migrations.
- Google Maps Platform for mapping services.
- Expo and React Native for a unified role-based mobile application.
- pnpm and Turborepo for monorepo management.

Establish documentation and configuration conventions for
future development.

No application implementation is included in this commit.
```

## 10. Commit Granularity

Commits should represent logical units of work.

A commit should be independently understandable and, where practical, independently reviewable.

### Good Commit Boundaries

Separate commits for:

- Repository configuration.
- Architecture documentation.
- Product requirement documentation.
- A new API capability.
- Database schema changes.
- Authentication changes.
- Test coverage.
- CI configuration.

### Avoid

- Combining unrelated features.
- Mixing large refactors with unrelated bug fixes.
- Combining documentation and implementation changes without a good reason.
- Committing temporary files or generated artifacts.
- Creating commits containing unfinished experiments without explicitly identifying their purpose.

### Atomic Commit Principle

Each commit should represent one coherent logical change.

A commit may modify several files when those files are necessary to accomplish the same objective.

The number of files is not the defining factor; logical cohesion is.

## 11. AI-Assisted Development

Aike may use AI coding agents and automated development tools.

AI-generated commits must follow the same conventions as manually written commits.

The developer or contributor remains responsible for:

- Reviewing generated changes.
- Verifying the actual diff.
- Checking for unrelated modifications.
- Running relevant tests.
- Ensuring commit descriptions accurately reflect the changes.
- Confirming that no secrets or sensitive information are included.

AI agents must not:

- Claim tests passed without executing them.
- Claim a feature is complete when only scaffolding exists.
- Invent issue references.
- Introduce undocumented architectural decisions.
- Commit unrelated changes simply because they were generated in the same session.

## 12. Examples by Development Scenario

### Initial Repository Setup

```text
chore(repo): establish initial Aike repository foundation
```

### Technology Decisions

```text
docs(decisions): record approved Aike technology stack
```

### Architecture Documentation

```text
docs(architecture): define modular monolith architecture
```

### New Feature

```text
feat(api): introduce delivery creation workflow
```

### Bug Fix

```text
fix(mobile): prevent duplicate delivery submissions
```

### Database Change

```text
feat(database): introduce delivery status schema
```

### Refactoring

```text
refactor(api): separate delivery orchestration from route handlers
```

### Testing

```text
test(matching): cover route overlap edge cases
```

### Dependency Update

```text
build(dependencies): update TypeScript tooling
```

### CI Configuration

```text
ci(github): add pull request validation pipeline
```

### Security Improvement

```text
fix(auth): enforce authorization on collection verification
```

### Breaking API Change

```text
feat(api)!: replace legacy delivery request structure
```

## 13. Recommended Commit Workflow

Before committing:

### Step 1: Inspect the working tree

```bash
git status
```

### Step 2: Review the changes

```bash
git diff
```

For staged changes:

```bash
git diff --cached
```

### Step 3: Stage relevant files

```bash
git add <files>
```

Avoid blindly staging everything when unrelated changes may exist.

### Step 4: Verify staged changes

```bash
git diff --cached --stat
git diff --cached
```

### Step 5: Run relevant validation

Execute the appropriate tests, checks or documentation validation.

### Step 6: Commit

```bash
git commit
```

Use the approved commit structure.

### Step 7: Verify the commit

```bash
git show --stat --oneline HEAD
git status
```

### Step 8: Push

```bash
git push
```

Push to the appropriate feature branch or approved target branch.

## 14. Branching Strategy

Aike uses a feature-branch workflow.

Recommended branch naming:

| Prefix | Purpose | Example |
|---|---|---|
| `main` | Stable integration/release branch | `main` |
| `feature/` | New capabilities | `feature/delivery-tracking` |
| `fix/` | Bug fixes | `fix/otp-expiration` |
| `refactor/` | Internal restructuring | `refactor/domain-services` |
| `docs/` | Documentation changes | `docs/architecture-overview` |
| `chore/` | Repository maintenance | `chore/workspace-config` |

Direct pushes to protected branches should be restricted once collaborative development begins.

## 15. Commit History Quality

The Git history should tell the story of the project's development.

A reviewer should be able to understand:

- When a capability was introduced.
- Why a particular change was made.
- Which application or package was affected.
- When an architectural decision was recorded.
- Whether a change introduced breaking behavior.
- Which issues or milestones relate to the work.

Avoid unnecessary commit noise.

Do not rewrite shared history without agreement from affected contributors.

Use interactive rebase or commit squashing only where appropriate and permitted by the project's collaboration workflow.

## 16. Enforcement

All contributors should follow this methodology.

Pull requests should be reviewed for:

- Correct commit type.
- Appropriate scope.
- Clear description.
- Meaningful body where necessary.
- Accurate issue references.
- Explicit breaking-change declarations.
- Logical commit boundaries.

Automated commit-message validation may be introduced later using tools such as Commitlint and a Git hook manager.

Automation should enforce the established standard rather than replace meaningful human review.

## 17. Quick Reference

### General Format

```text
<type>(<scope>): <description>

[body]

[footer]
```

### Most Common Types

| Type | Use |
|---|---|
| `feat` | New capability |
| `fix` | Bug correction |
| `docs` | Documentation |
| `refactor` | Internal restructuring |
| `test` | Tests |
| `build` | Build and dependency configuration |
| `ci` | CI/CD |
| `chore` | Maintenance |
| `perf` | Performance |
| `revert` | Reverting a commit |

### Final Checklist

Before committing, verify:

- [ ] The commit contains one coherent logical change.
- [ ] The commit type accurately represents the change.
- [ ] The scope identifies the affected area.
- [ ] The description is clear and imperative.
- [ ] The description does not end with a full stop.
- [ ] The body explains important context where necessary.
- [ ] Breaking changes are explicitly documented.
- [ ] Issue references are valid.
- [ ] Tests and checks are accurately reported.
- [ ] No secrets, temporary files or unrelated changes are included.

---

## 18. Final Policy

Conventional Commits is the mandatory commit-message standard for Aike.

Every commit should be descriptive, technically accurate, logically cohesive and traceable.

The objective is not merely to produce attractive commit messages. It is to maintain a reliable engineering history that supports collaboration, debugging, code review, release management and long-term project maintenance.
