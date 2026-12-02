# attendance-microservice — service README

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Entry page: what the service is, how to run it, where each kind of documentation lives.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## In one paragraph

A NestJS 10 / TypeScript service (port 3000, prefix `/api/v1`) that stores one attendance mark per user, per context (cohort or event) and per day for each tenant, answers search and percentage queries, supports bulk marking with automatic cohort-from-event sync (V2), bulk deletion, and publishes `ATTENDANCE_*` events to Kafka. PostgreSQL is the only store **[Confirmed]**.

## Quick facts

| | |
|---|---|
| Repository / branch | `tekdi/attendance-microservice` / `main` (auto-deploys to dev on push) |
| Run locally | `npm ci` → create `.env` → `npm run start:dev` |
| Health | **No health endpoint.** `GET /api/v1` returns "Hello World!" (starter code) |
| API docs | Swagger at `/api-docs`; [api-inventory](../../api/api-inventory.md) |
| Postman | [postman/attendance-microservice.postman_collection.json](../../postman/attendance-microservice.postman_collection.json) |
| Deploy | GitHub Actions → dev host (SSH) and AWS EKS (QA/prod) |

## Documentation map

| Need | Document |
|---|---|
| Set up locally | [setup.md](setup.md), [developer-guide/local-development.md](../../developer-guide/local-development.md) |
| Environment variables | [configuration.md](configuration.md) |
| Something is broken | [troubleshooting.md](troubleshooting.md), [production-support/troubleshooting-guide.md](../../production-support/troubleshooting-guide.md) |
| Architecture | [system-overview](../../architecture/system-overview.md), [application-architecture](../../architecture/application-architecture.md), [authentication-authorization](../../architecture/authentication-authorization.md) |
| Data | [database-overview](../../database/database-overview.md), [data-dictionary](../../database/data-dictionary.md) |
| Business rules | [feature-to-code-mapping](../../business-logic/feature-to-code-mapping.md) |
| Risks | [technical-debt-register](../../technical-debt/technical-debt-register.md) |
| Questions for the team | [open-questions](../../open-questions.md) |
