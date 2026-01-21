# Backend Best Practices

## Abstract

Comprehensive guidelines for backend development covering project conventions, PR review processes, API design,
authentication/security, observability, Node.js patterns, database query optimization, system architecture review, and
ADR writing. This document serves as a single source of truth for backend best practices.

## Table of Contents

- [Project Conventions](rules/project-conventions.md)
- [PR Review Diff](rules/review-diff.md)
- [API Design Guidelines](rules/api-design.md)
- [Auth & Security Guidelines](rules/auth-security.md)
- [Observability Guidelines](rules/observability.md)
- [Backend Node.js Patterns](rules/backend-node-patterns.md)
- [DB Query Review Guidelines](rules/db-query-review.md)
- [System Architecture Review](rules/system-architecture-review.md)
- [ADR Writer](rules/adr-writer.md)

## Project Conventions

[Rule: Project Conventions](rules/project-conventions.md)

Centralized repository for all project-specific conventions, including boundary definitions, command aliases, CI
validation gates, and test execution guidelines.

Key sections:

- Repository Boundaries
- Command Reference
- CI Gates
- How to Run Tests

## PR Review Diff

[Rule: PR Review Diff](rules/review-diff.md)

Structured approach to PR reviews with standardized sections for risks, tests, breaking changes, and follow-ups.

Key sections:

- Changes Summary
- Risks
- Missing Tests
- Breaking Changes
- Follow-Up Items
- Recommendations

## API Design Guidelines

[Rule: API Design Guidelines](rules/api-design.md)

Conventions for designing REST and GraphQL APIs with consistent routes, error models, pagination, versioning, and
idempotency.

Key sections:

- REST API Conventions
- GraphQL Conventions
- Error Handling
- Pagination
- Versioning
- Idempotency

## Auth & Security Guidelines

[Rule: Auth & Security Guidelines](rules/auth-security.md)

Authentication (AuthN) and Authorization (AuthZ) expectations, secrets handling, web vulnerability prevention, and
dependency risk checks.

Key sections:

- Authentication (AuthN)
- Authorization (AuthZ)
- Secrets Handling
- Web Vulnerabilities
- Dependency Risk Checks

## Observability Guidelines

[Rule: Observability Guidelines](rules/observability.md)

Logging, metrics, and tracing conventions, correlation IDs, redaction rules, and SLO signals for application
observability.

Key sections:

- Logging
- Metrics
- Tracing
- SLO Signals

## Backend Node.js Patterns

[Rule: Backend Node.js Patterns](rules/backend-node-patterns.md)

Service layering, boundaries, background jobs, graceful shutdown, and config/validation patterns for Node.js backend
applications.

Key sections:

- Service Layering
- Background Jobs
- Graceful Shutdown
- Config/Validation Patterns

## DB Query Review Guidelines

[Rule: DB Query Review Guidelines](rules/db-query-review.md)

N+1 query detection, indexing best practices, transaction management, migration safety, and ORM/SQL pitfalls.

Key sections:

- N+1 Query Detection
- Indexing Best Practices
- Transaction Management
- Migration Safety
- ORM/SQL Pitfalls

## System Architecture Review

[Rule: System Architecture Review](rules/system-architecture-review.md)

System design checks for scaling, failure modes, data ownership, queues/caches, and SLOs. Provides a structured review
checklist.

Key sections:

- Scalability
- Failure Modes
- Data Ownership
- Queues & Caches
- SLOs & SLIs
- Security
- Monitoring & Observability

## ADR Writer

[Rule: ADR Writer](rules/adr-writer.md)

Architectural Decision Record (ADR) template with context, decision, options, tradeoffs, and rollout/rollback plan.

Key sections:

- ADR Template
- Example ADR
- Title, Date, Status
- Context, Decision, Options
- Tradeoffs, Rollout Plan, Rollback Plan
