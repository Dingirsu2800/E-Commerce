<!--
Sync Impact Report:
- Version change: template -> 1.0.0
- Modified principles: none (initial constitution)
- Added sections: Core Principles, Technical Constraints, Development Workflow
- Removed sections: none
- Templates requiring updates:
  ✅ .specify/templates/plan-template.md
  ✅ .specify/templates/spec-template.md
  ✅ .specify/templates/tasks-template.md
- Runtime guidance updates:
  ✅ README.md
- Follow-up TODOs: none
-->

# NestJS E-Commerce Constitution

## Core Principles

### I. Modular Monolith Boundaries

The backend MUST remain a modular monolith. Domain behavior MUST live in modules under
`src/modules/` and external integrations MUST live under `src/infrastructure/`.
Cross-cutting concerns MUST be implemented through `src/common/` decorators, guards,
filters, interceptors, and pipes. Modules MUST expose only their required public API and
MUST avoid circular imports. Shared utilities MUST have a clear, domain-neutral purpose.

### II. Type-Safe Persistence and Data Integrity

MongoDB access MUST go through Prisma and the repository's Prisma schema. Data models MUST
preserve the embedded-document approach for variants and order snapshots unless the design
is changed deliberately and documented. MongoDB MUST run as a replica set. Prisma operations
that affect multiple records MUST use `prisma.$transaction()` when atomicity is required.
Schema changes MUST update `prisma/schema.prisma` and be validated with `prisma db push`
and `prisma generate`.

### III. Secure Authentication and Authorization

Protected endpoints MUST use `JwtAuthGuard`; role-restricted endpoints MUST use `RolesGuard`
and `@Roles(...)`. Access tokens MUST expire in 15 minutes, refresh tokens MUST expire in
7 days, and refresh-token rotation MUST be enforced through Redis. Logout MUST revoke the
current access token through a Redis `jti` blacklist. OAuth2 users MUST remain separated
from local credential users when provider and provider ID differ. Secrets MUST come from
validated environment variables and MUST never be committed.

### IV. Atomic Inventory and Redis Consistency

Checkout stock reservations MUST use an atomic Redis Lua script with the key
`stock:lock:<sku>`. A reservation MUST increase locked stock only when available stock
is sufficient and MUST expire after 15 minutes. Payment success or COD finalization MUST
commit stock changes and order status atomically. Expired reservations MUST be released
and pending orders MUST transition consistently to `CANCELLED`. Cart and cache keys MUST
preserve their documented Redis structures and TTLs.

### V. API Contracts and Validation

Every public HTTP endpoint MUST use the `/api/v1` prefix and MUST be documented with
Swagger. Request DTOs MUST use `class-validator`, and global validation MUST remain
`whitelist: true`, `transform: true`, and `forbidNonWhitelisted: true`. Success and error
responses MUST use the project's existing interceptors and exception filters. Public,
authenticated, and role-required access MUST be explicit in controllers and integration
tests.

### VI. Test-Driven Quality Gates

Every non-trivial behavior change MUST have a failing test before implementation. Unit,
integration, and end-to-end tests MUST cover the affected layer. Inventory locking,
payment completion, refresh-token rotation, logout revocation, cart totals, authorization,
and schema contracts MUST have regression coverage. `npm run test`, `npm run test:e2e`,
and `npm run build` MUST pass before completion.

### VII. Operational Simplicity and Observability

The implementation MUST prefer NestJS and existing project dependencies over new services
or abstractions. Docker Compose MUST keep MongoDB replica-set and Redis health dependencies
correct. Configuration MUST be validated and environment-specific values MUST use
`.env.example` and secrets outside source control. Errors and security-sensitive actions
MUST be observable through structured application logging and centralized exception
handling. Performance goals MUST be measured instead of assumed.

## Technical Constraints

- Runtime stack: NestJS 11, TypeScript, Prisma 6, MongoDB 7, Redis 7, JWT, Passport OAuth2,
  Swagger, Helmet, Docker, and Docker Compose.
- MongoDB replica set `rs0` is REQUIRED for Prisma transactions.
- Redis MUST be password protected outside local development and MUST isolate carts,
  refresh tokens, blacklists, stock locks, and product caches by key namespace.
- Data-bearing feature plans MUST account for Prisma schema updates, MongoDB indexes,
  embedded JSON data, and migration or `db push` effects.
- API changes MUST preserve existing clients unless a breaking change is explicitly
  approved and versioned.
- The global response format, validation behavior, CORS policy, and global prefix MUST not
  be changed without a documented design decision.

## Development Workflow

- Features MUST begin with a written Spec Kit specification and independently testable
  user stories.
- Plans MUST include a Constitution Check covering modular boundaries, persistence,
  security, Redis correctness, API contracts, testing, and operations.
- Tasks MUST be grouped by user story and identify exact source and test files.
- Implementation MUST follow setup, foundational work, user-story, then polish ordering.
- Pull requests and convergence reports MUST verify every applicable principle and call
  out justified exceptions in the Complexity Tracking section.
- Constitution amendments MUST document rationale and migration or rollback impact,
  increment the semantic version, and update affected templates and guidance.

## Governance

This constitution supersedes ad-hoc implementation practices for this repository.
Amendments require documentation, project review, and a migration plan for incompatible
changes. Compliance is checked during Spec Kit analysis and before implementation is
declared complete. Any exception MUST be explicit, temporary, and justified by a simpler
alternative that was rejected. A MAJOR bump removes or redefines a principle; a MINOR bump
adds or materially expands guidance; a PATCH bump clarifies wording or fixes non-semantic
documentation.

**Version**: 1.0.0 | **Ratified**: 2026-11-28 | **Last Amended**: 2026-11-28
