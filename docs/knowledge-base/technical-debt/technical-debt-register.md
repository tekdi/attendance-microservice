# Technical debt and risk register

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** First-pass, evidence-based register of risks in the attendance-microservice. Nothing was exploited; Medium/Low-confidence items must be verified in a non-production environment before acting.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

**Severity:** Critical · High · Medium · Low (same scale as the user-microservice register). **Confidence:** High (code path is unambiguous) · Medium (depends on runtime configuration or upstream controls) · Low (needs investigation).

IDs use the prefix `TD-ATT-` so they do not collide with user-microservice entries.

## Summary

| ID | Title | Area | Severity | Confidence |
|---|---|---|---|---|
| TD-ATT-01 | No authentication or authorization; JWT only decoded | Security | High | High (code) / Medium (impact) |
| TD-ATT-02 | Database errors during update are reported as success | Correctness | High | High |
| TD-ATT-03 | Upsert lookup ignores `tenantId`; merge rewrites tenant | Data integrity | Medium | Medium |
| TD-ATT-04 | Client can set `attendanceId` / `createdBy` (no whitelist) | Data integrity | Medium | Low |
| TD-ATT-05 | Search loads every matching row; no max limit, no total | Performance | Medium | High |
| TD-ATT-06 | No unique constraint on user + context + date | Data integrity | Medium | Medium |
| TD-ATT-07 | V2 sync counts events from any cohort | Business logic | Medium | Low |
| TD-ATT-08 | Bulk delete is hard and does not re-sync cohort rows | Data integrity | Low | Medium |
| TD-ATT-09 | Kafka events lost silently; no outbox; logging commented out | Integration | Medium | High |
| TD-ATT-10 | Default topic `user-topic`; topic created compacted | Integration | Medium | Medium |
| TD-ATT-11 | Role-permission endpoints broken and unauthenticated | Security / correctness | Medium | Medium |
| TD-ATT-12 | `npm test` fails the only real test suite; no CI gate | Quality | High | High |
| TD-ATT-13 | No health endpoint, probes or resource limits | Operations | Medium | High |
| TD-ATT-14 | Log files inside the container; request bodies logged | Operations / privacy | Low | High |
| TD-ATT-15 | Validation gaps (delete unvalidated, no whitelist, no array cap) | Validation | Medium | High |
| TD-ATT-16 | Single-mark endpoint always drops `image` | Correctness | Low | High |
| TD-ATT-17 | "Not after today" hard-codes IST | Correctness | Low | High |
| TD-ATT-18 | Vulnerable, unused and undeclared dependencies | Dependencies | Medium | High |
| TD-ATT-19 | No migrations or schema in Git | Data | Medium | High |
| TD-ATT-20 | Dead code; starter README | Maintainability | Low | High |
| TD-ATT-21 | DevOps hygiene (deploy script, secret file, root user) | DevOps | Low | Medium |
| TD-ATT-22 | Inconsistent response and error shapes | API design | Low | High |

## Details

### TD-ATT-01 — No authentication or authorization
- **Evidence:** no `UseGuards` or Passport strategy in `src/`; `@GetUserId` uses `jwtDecode` without verification (`src/common/decorators/userId.decorator.ts`); `PermissionMiddleware` imported but not applied (`app.module.ts:7`); role-permission endpoints read no token.
- **Impact:** anyone who can reach the service can mark, overwrite, search or delete attendance for any tenant, and forge `createdBy`. Learners using `scope=self` are not tied to their own `userId`.
- **Severity:** High (Critical if reachable without an authenticating gateway). **Next:** answer Q-ATT-01; add a Keycloak `JwtAuthGuard` (user-microservice already has one) and tenant/role checks.

### TD-ATT-02 — Update errors reported as success
- **Evidence:** `updateAttendance()` returns the caught error (`attendance.service.ts:674`); callers test truthiness (`:592`, `:790`, `:963`).
- **Impact:** a failed save returns 200/201 "updated successfully" with the error object as data, counts as `updated` in bulk results, and attempts an `ATTENDANCE_UPDATED` event with an undefined ID. Teachers believe attendance was saved.
- **Next:** rethrow in `updateAttendance` (one-line fix) and add a test.

### TD-ATT-03 — Upsert ignores tenant
- **Evidence:** `findAttendance(userId, contextId, date)` has no `tenantId` (`:223-235`); `merge` then copies the caller's `tenantId` onto the found row (`:666`).
- **Impact:** if the same user and context IDs appear under two tenants (for example a cohort shared or reused across programs), one tenant's write moves the other tenant's row. Bulk delete and V2 sync do filter by tenant, so the behaviour is inconsistent.
- **Confidence:** Medium — depends on whether IDs can repeat across tenants (Q-ATT-05).

### TD-ATT-04 — Client-controlled identity fields
- **Evidence:** `AttendanceDto` declares `attendanceId`, `createdBy`, `createdAt`, `updatedAt` with no validation; the pipes have no `whitelist` (`attendance.controller.ts:63`); `createAttendance` passes the DTO to `create()`/`save()` (`:678-686`).
- **Impact (to verify):** a body `attendanceId` of an existing row makes `save()` update **that** row; a body `createdBy` survives the update path.
- **Next:** verify locally; add `whitelist: true` and remove server-owned fields from the DTO.

### TD-ATT-05 — Unbounded search
- **Evidence:** `repository.find` without `take`/`skip`, then `slice` (`:116-123`); facets process all rows (`:140-209`); `limit` has no `@Max` (`attendance-search.dto.ts:90-100`); no total count returned.
- **Next:** use `take`/`skip` (or `findAndCount`) and cap `limit`; compute facets with SQL `GROUP BY`.

### TD-ATT-06 — Duplicates possible
- **Evidence:** no unique constraint in the entity or migrations; read-then-write upsert.
- **Impact:** double submissions or concurrent offline syncs create duplicate rows; later updates hit an arbitrary one; percentages are skewed.
- **Next:** check production for duplicates (read-only query in the troubleshooting guide); add a unique index and use `INSERT ... ON CONFLICT`.

### TD-ATT-07 — Cross-cohort events in V2 sync
- **Evidence:** event rows are collected for the user and date regardless of cohort (`:1118-1120`); only cohort rows are filtered by `cohortId` (`:1121`).
- **Impact:** for users in more than one cohort, a present mark in one cohort's event can make another cohort present. **Confidence:** Low until the intended rule is confirmed (Q-ATT-03).

### TD-ATT-08 — Delete without re-sync
- **Evidence:** `bulkDeleteAttendance` deletes rows (`:1496`) and does nothing else.
- **Impact:** cohort rows produced by V2 can remain `present` after their event rows are deleted; history is permanently lost.

### TD-ATT-09 — Silent event loss
- **Evidence:** `publishAttendanceEvent` swallows all errors and its logging is commented out (`:1233-1272`); publishing is not awaited before the response; no outbox; `KafkaService` startup failure is logged once and ignored (`kafka.service.ts:42-44`).
- **Impact:** consumers (reports, other services) drift from the attendance table with no trace in this service's logs.

### TD-ATT-10 — Topic defaults
- **Evidence:** `KAFKA_TOPIC` default `user-topic` (`kafka.service.ts:78, 175`); topic created with `cleanup.policy=compact`, replication factor 1 (`:85-98`).
- **Impact:** if `KAFKA_TOPIC` is unset, attendance events share user-microservice's default topic; if this service creates that topic first, the compaction and single-replica settings apply to both services.

### TD-ATT-11 — Role-permission module
- **Evidence:** `create` omits NOT NULL columns `module`, `createdBy`, `updatedBy` (`role-permission-mapping.service.ts:66-70` vs entity); `get` binds the whole body to two `string` parameters (`role-permission-mapping.controller.ts:26-28`); `delete` passes the body as criteria (`service.ts:129`); no token or validation on any of them.
- **Impact:** create/get likely fail; delete can remove many rows at once, unauthenticated. **Next:** confirm whether the module is needed here (Q-ATT-02); remove it or fix and protect it.

### TD-ATT-12 — Tests and CI
- **Evidence (run on 2026-12-02):** `npm test` → 1 suite failed (`Cannot find module 'src/common/utils/date.validator'`), 1 passed. With `--moduleNameMapper '{"^src/(.*)$":"<rootDir>/$1"}'` all 5 tests pass. The e2e test is the untouched Nest starter. No workflow runs tests; `main` auto-deploys.
- **Next:** add `"moduleNameMapper": {"^src/(.*)$": "<rootDir>/$1"}` to the Jest config in `package.json`; add a CI job (build + test) before deploy.

### TD-ATT-13 — Operational readiness
- **Evidence:** no health route; `manifest/attendance-service.yaml` has no probes and `resources: {}`; 1 replica.
- **Next:** add a `/health` endpoint that checks the database; add probes and resource limits.

### TD-ATT-14 — Logs
- **Evidence:** Winston file transports `error.log`, `combined.log` (`logger.service.ts:27-28`); search errors log the full body (`attendance.service.ts:78, 104`).
- **Next:** log to stdout only; avoid logging request bodies.

### TD-ATT-15 — Validation gaps
- **Evidence:** no `ValidationPipe` on `bulkDelete` (`attendance.controller.ts:214-243`) or any role-permission endpoint; pipes without `whitelist`; `userAttendance` has no `ArrayMaxSize`; `tenantid` not validated as a UUID; bulk message lists `half-day` but the enum does not (`attendance.dto.ts:169`); `context` accepts any string although code relies on `event`/`cohort`.
- **Next:** global `ValidationPipe({ whitelist: true, transform: true })` after regression testing; enum for `context`.

### TD-ATT-16 — Image dropped on single mark
- **Evidence:** `attendanceDto.image = image?.filename` with no `FileInterceptor` (`attendance.controller.ts:69, 79`).

### TD-ATT-17 — IST hard-coded
- **Evidence:** `addHours(new Date(), 5.5)` (`attendance.dto.ts:25`). Correct for India-only use; wrong for other timezones and implicit for readers.

### TD-ATT-18 — Dependencies
- See [dependency-inventory](dependency-inventory.md): 31 production advisories (4 critical, all transitive); 6 declared packages unused; `uuid` imported but not declared.

### TD-ATT-19 — Schema governance
- **Evidence:** no migrations, DataSource or schema files; `synchronize` off. **Next:** baseline migration from a schema dump (Q-ATT-06).

### TD-ATT-20 — Maintainability
- **Evidence:** ~200 commented-out lines in `attendance.service.ts`; unused DTOs, interface, Axios helper, middleware, route map; `GET /api/v1` "Hello World!"; README is the Nest starter.

### TD-ATT-21 — DevOps hygiene
- **Evidence:** `./deloy.sh` on the host (not in repo); env content written to `manifest/configmap.yaml`; `actions/checkout@v2`; container runs as root; workflow display name "QA" on the dev-push workflow.

### TD-ATT-22 — Response consistency
- **Evidence:** missing `tenantid` returns `{ statusCode, errorMessage }` instead of the envelope (`attendance.controller.ts:71-76`); `errmsg`/`err` argument order varies (`attendance.service.ts:80-86` vs `:180-186`); bulk returns 201 even when only updates happened; success spreads results at the top level, unlike user-microservice.
