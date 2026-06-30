<!--
Sync Impact Report
Version change: template -> 1.0.0
Modified principles:
- template principle 1 -> I. TikHub API Data Boundary
- template principle 2 -> II. Native Node.js TypeScript Runtime
- template principle 3 -> III. Local SQLite Persistence Only
- template principle 4 -> IV. Modular, Typed Core
- template principle 5 -> V. PM2-Ready Observability
Added sections:
- Operational Constraints
- Development Workflow
Removed sections:
- None
Templates requiring updates:
- Updated: .specify/templates/plan-template.md
- Updated: .specify/templates/spec-template.md
- Updated: .specify/templates/tasks-template.md
- Pending: .specify/templates/commands/*.md not present in this repository
Follow-up TODOs:
- None
-->
# TikHub Crawler Constitution

## Core Principles

### I. TikHub API Data Boundary
This project MUST remain a crawler application whose external data source is the
TikHub API. Features MUST define the target TikHub endpoints, request parameters,
rate-limit behavior, retry policy, data freshness expectations, and persisted
records before implementation. Any non-TikHub source integration requires a
constitution amendment because it changes the product boundary and operational
risk profile.

Rationale: a crawler is reliable only when its upstream contract and collection
scope are explicit and testable.

### II. Native Node.js TypeScript Runtime
All application code MUST be implemented with Node.js and TypeScript. Runtime
behavior MUST be expressible as native Node.js processes without Docker,
container orchestration, or language sidecars. New dependencies MUST be justified
by a direct crawler, persistence, scheduling, validation, or observability need.

Rationale: the deployment target is an intentionally simple single-machine PM2
runtime, so the implementation stack must stay small and operable.

### III. Local SQLite Persistence Only
Persistent storage MUST use local SQLite through `better-sqlite3`. Features MUST
define schema changes, indexes, uniqueness rules for crawled records, migration
or initialization behavior, and data retention expectations. Dockerized
databases, external database services, network database drivers, and managed
storage services are prohibited.

Rationale: local SQLite keeps the crawler deployable on one host while retaining
transactional durability for collected TikHub data.

### IV. Modular, Typed Core
Code MUST be organized into small, explicit modules for API access, crawling
workflow, persistence, configuration, logging, and process entrypoints. TypeScript
strict type checking MUST pass before deployment, and boundaries that accept
external TikHub data MUST validate or normalize unknown input before persistence.
Core modules MUST be independently testable without starting PM2.

Rationale: modular typed code limits crawler failure blast radius and makes data
contract drift easier to detect.

### V. PM2-Ready Observability
Every core node in the crawler flow MUST emit detailed structured logs suitable
for PM2 log collection: startup configuration summary, scheduled job start/end,
TikHub request attempts, retry/failure reasons, persistence counts, skipped or
deduplicated records, and graceful shutdown. Logs MUST avoid leaking secrets such
as API tokens.

Rationale: PM2 is the production supervisor, so logs are the primary operational
interface for diagnosing crawler behavior.

## Operational Constraints

- Deployment MUST be native single-machine PM2. Docker, docker-compose,
  Kubernetes, and external process supervisors are out of scope.
- Configuration MUST come from local environment variables or local config files
  that can be read by a PM2-managed Node.js process.
- Secrets MUST never be committed and MUST never be printed in full in logs.
- SQLite database files MUST live on local disk and MUST have an explicit path,
  backup expectation, and startup validation.
- Crawler jobs MUST handle TikHub API errors, timeouts, malformed responses, and
  duplicate data without corrupting persisted state.

## Development Workflow

- Feature specs MUST include TikHub endpoint scope, data entities, local SQLite
  persistence needs, PM2 operational behavior, and observable success criteria.
- Plans MUST pass the Constitution Check before implementation work begins and
  after design artifacts are updated.
- Tasks MUST include TypeScript strict checking, SQLite schema/migration work
  when data changes, crawler error-handling paths, and PM2/logging verification.
- Automated tests or documented manual verification MUST cover parsing,
  persistence, deduplication, retry behavior, and configuration validation.
  When automated tests are deferred, the plan MUST record the manual
  verification command and residual risk.

## Governance

This constitution supersedes conflicting practices in specs, plans, tasks, and
runtime guidance. Amendments MUST document the changed principle or constraint,
the migration impact, and the version bump rationale. Compliance review is
required during planning, task generation, and pre-deployment verification.

Versioning follows semantic versioning:
- MAJOR for incompatible changes to project boundaries, storage policy,
  deployment model, or required runtime stack.
- MINOR for new principles, new mandatory sections, or materially expanded
  governance requirements.
- PATCH for wording clarifications that do not change obligations.

**Version**: 1.0.0 | **Ratified**: 2026-06-30 | **Last Amended**: 2026-06-30
