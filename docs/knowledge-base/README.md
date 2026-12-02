# attendance-microservice knowledge base

Evidence-backed technical documentation of `tekdi/attendance-microservice`, produced from source code for the Pratham codebase discovery assignment. It is organised for onboarding, production support, impact analysis and later ingestion into **Pratham Brain / braincore**, and follows the same structure as the user-microservice knowledge base (PR #899 in `tekdi/user-microservice`).

## How to read this documentation

Every document starts with a metadata block (repository, branch, commit, date, purpose). Statements carry one of three labels:

| Label | Meaning |
|---|---|
| **[Confirmed]** | Visible in code at the documented commit, with file and line |
| **[Inferred]** | Concluded from code; evidence stated |
| **[Needs confirmation]** | Not establishable from the repository; listed in [open-questions.md](open-questions.md) |

Line references point to commit `dcf1d0d` and drift as code changes. No secrets, credentials or personal data are included.

IDs are prefixed (`TD-ATT-`, `Q-ATT-`) so they can be merged with other repositories' knowledge bases without collisions.

## Repository covered

| Repository | Branch | Commit | Status |
|---|---|---|---|
| `tekdi/attendance-microservice` | `main` | `dcf1d0d` (2026-11-30) | First pass complete — pending team review |

## Start here

1. [architecture/system-overview.md](architecture/system-overview.md)
2. [services/attendance-microservice/README.md](services/attendance-microservice/README.md)
3. [business-logic/bulk-attendance-and-cohort-sync.md](business-logic/bulk-attendance-and-cohort-sync.md) — the main business rule
4. [technical-debt/technical-debt-register.md](technical-debt/technical-debt-register.md) — 22 findings
5. [open-questions.md](open-questions.md) — 14 questions

## Contents

| Folder | Documents |
|---|---|
| `architecture/` | repository-inventory, service-inventory, service-dependency-map, system-overview, application-architecture, authentication-authorization, integration-overview |
| `database/` | database-overview, data-dictionary, er-diagram, indexes-constraints-and-migrations, service-table-mapping |
| `api/` | api-inventory (10 endpoints + gateway route map), reference/attendance-microservice/ (3 files), authentication-guide, error-handling |
| `postman/` | attendance-microservice.postman_collection.json (10 requests, variables only) |
| `services/attendance-microservice/` | README, setup, configuration (10 variables), troubleshooting |
| `developer-guide/` | local-development |
| `business-logic/` | mark-attendance, bulk-attendance-and-cohort-sync, attendance-search-and-facets, bulk-delete, role-permission, feature-to-code-mapping, api-to-database-mapping |
| `devops/` | build-and-deployment, docker-and-runtime, logging-and-monitoring |
| `production-support/` | troubleshooting-guide, incident-runbook |
| `technical-debt/` | technical-debt-register, dependency-inventory, test-coverage-and-gaps, initial-code-review |
| root | [glossary.md](glossary.md), [open-questions.md](open-questions.md) |

## Coverage note

**Covered:** all 10 endpoints (reference generated from controller and DTO syntax trees), both entities, every environment variable, CI/CD and infrastructure, and every service flow traced method by method.

**Verified by running:** `npm ci`, `nest build`, and the unit tests (with the result that `npm test` fails one suite because of a missing Jest path mapping — see TD-ATT-12). Run in an isolated environment on 2026-12-02.

**Not covered or partial:**
- Running the service against a database, so response payloads are documented from code rather than captured responses.
- Real database constraints and indexes (no migrations in the repository; needs a schema dump, Q-ATT-06).
- The gateway's behaviour (Q-ATT-01) and Kafka consumers (Q-ATT-08).
- Setup steps 4–6 in [setup.md](services/attendance-microservice/setup.md) need a second developer to follow and confirm.

**Method:** TypeScript compiler API for endpoints, DTOs and entities; manual tracing for workflows; `npm audit --package-lock-only --omit=dev` for dependencies. No application code was modified; no migrations, deployments or calls to any shared environment were made.
