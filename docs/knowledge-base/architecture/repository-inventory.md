# Repository inventory

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Purpose, stack, entry points and related systems of the attendance-microservice repository.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## attendance-microservice

| Item | Value |
|---|---|
| Repository | `tekdi/attendance-microservice` (GitHub) |
| Branch documented | `main` — default branch; every push auto-deploys to the dev server (`.github/workflows/pratham-dev-deployment.yaml`) **[Confirmed]** |
| Commit documented | `dcf1d0d` (2026-11-30, merge of PR #42 from `dev-release-1.0.0`) |
| Other branches | `dev-release-1.0.0` (fully merged into `main`), `shiksha-attendance` (3 commits ahead, last change 2025-12-24), `rbac-changes`, `lateMarkingForSelfAttendance`, `unit_test` (all inactive since early 2025) **[Confirmed via `git log`]** |
| Package name | `attendance-microservice` (`package.json`); the gateway route map calls it `shiksha-attendance` (`src/constant/routeConfig.js`) |
| Purpose | Record and query attendance (present / absent / on-leave) per user, date and context (cohort or event) for each tenant; publish attendance events to Kafka **[Confirmed]** |
| Language / framework | TypeScript 5.1, NestJS 10 (resolved `@nestjs/core` 10.4.17) **[Confirmed]** |
| Runtime | Node.js 22 (`node:22.23.4-alpine` in `Dockerfile`); no `engines` field in `package.json` **[Confirmed]** |
| Database | PostgreSQL via TypeORM 0.3.20 **[Confirmed]** |
| Messaging | Kafka producer via kafkajs 2.2.4 (optional, `KAFKA_ENABLED`) **[Confirmed]** |
| Entry point | `src/main.ts` → `src/app.module.ts` |
| Size | ~3,900 lines of TypeScript in `src/`; 3 controllers, 10 endpoints, 2 entities; `attendance.service.ts` is 1,610 lines, of which ~200 are commented-out code |
| Commands | `npm run start:dev`, `npm run build`, `npm run start:prod`, `npm test`, `npm run lint` |
| Config files | `package.json`, `tsconfig.json`, `tsconfig.build.json`, `nest-cli.json`, `.eslintrc.js`, `.prettierrc`, `Dockerfile`, `manifest/attendance-service.yaml`, `.github/workflows/*.yaml` |
| In-repo documentation | `README.md` is the **unchanged NestJS starter text** — there is no project documentation in the repository **[Confirmed]** |

## Related systems referenced from this code

| Name | Evidence | Status |
|---|---|---|
| user-microservice | Same `RolePermission` table design and an identical (unused) `PermissionMiddleware`; same Kafka topic default `user-topic`; attendance rows store user, tenant and cohort UUIDs owned by user-microservice | **[Inferred]** — documented separately in that repository's knowledge base (PR #899) |
| Keycloak | Tokens decoded by `@GetUserId` carry `sub`; `PermissionMiddleware` reads a `user_roles` claim | Token issuer **[Inferred]** |
| Interface / gateway layer | `src/constant/routeConfig.js` maps `/interface/v1/...attendance...` routes to package `shiksha-attendance` | **[Inferred]**; not loaded by the app |
| Kafka consumers | `ATTENDANCE_*` events are published; no consumer in this repo | **[Needs confirmation]** |
| Event system | V2 bulk marking treats `context = event` specially; events themselves are not stored here | Owning service **[Needs confirmation]** |
