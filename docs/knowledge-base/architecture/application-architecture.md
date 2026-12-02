# Application architecture

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** How the attendance-microservice code is organised and how a request flows through it.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Layout [Confirmed]

| Path | Role |
|---|---|
| `src/main.ts` | Bootstrap: global prefix `api/v1`, Swagger at `/api-docs` (API-key header `Authorization`), CORS open, port 3000 |
| `src/app.module.ts` | Imports `AttendanceModule`, `ConfigModule` (global, loads `kafka.config.ts`), `DatabaseModule`, `RolePermissionModule`, `KafkaModule`. Imports `PermissionMiddleware` but never applies it (no `configure()`) |
| `src/modules/attendance/` | Controller (5 endpoints), service (1,610 lines), entity, DTOs, Swagger examples |
| `src/modules/permissionRbac/rolePermissionMapping/` | Controller (4 endpoints), service, entity, DTO |
| `src/kafka/` | `KafkaService` producer, `kafka.config.ts` |
| `src/common/` | Database module, `@GetUserId` decorator, `LoggerService` (Winston), `APIResponse`, date validator, unused Axios helper and permission middleware |
| `src/constant/routeConfig.js` | Gateway route map — not imported |
| `test/` | Nest starter e2e test |

## Request lifecycle

```mermaid
flowchart LR
    R["HTTP request"] --> P["Per-handler ValidationPipe\n(4 of 9 body handlers)"]
    P --> D["@GetUserId: decode JWT, no verification"]
    D --> C["Controller: check tenantid header"]
    C --> S["AttendanceService"]
    S --> DB["TypeORM repository\n(no raw SQL)"]
    S --> RESP["APIResponse.success / error\n(writes res directly)"]
    S -. "after response, not awaited" .-> K["KafkaService.publishAttendanceEvent"]
```

- **No guards, no global pipe, no global exception filter, no interceptors** **[Confirmed]**. Errors are caught inside each service method and turned into envelope responses.
- **Controllers take `@Res()`** and the service writes the response, as in user-microservice.
- **Only the TypeORM repository API is used** — there is no raw SQL in this service **[Confirmed by search for `.query(`]**, so SQL injection through string building is not a concern here.
- **No transactions** are used **[Confirmed by search]**.

## The upsert pattern (used by all three marking endpoints)

`updateAttendance()` (`attendance.service.ts:652-676`) looks up a row by `userId + contextId + attendanceDate` (`findAttendance`, `:223-235`). If found it `merge`s the DTO onto it and saves; if not, the caller creates a new row (`createAttendance`, `:678-686`). Two consequences matter:

1. `updateAttendance` **catches errors and returns the error object** (`:674`). Callers test only for truthiness, so a database error is reported as a successful update. See TD-ATT-02.
2. The lookup has **no `tenantId` condition**. See TD-ATT-03.

## Cross-cutting concerns

| Concern | Implementation | Evidence |
|---|---|---|
| Response format | `{ id, ver: "1.0", ts, params, responseCode, ...result }` — success spreads `result` at the top level; errors add `result: {}` | `src/common/utils/response.ts` |
| Logging | Winston: console **and** files `error.log` and `combined.log` in the working directory; Nest `Logger` in `KafkaService` | `src/common/logger/logger.service.ts:22-29` |
| Events | Fire-and-forget after the response; failures swallowed | `attendance.service.ts:1233-1272` |
| Caching | None (cache module commented out) | `app.module.ts:20` |
| Configuration | `@nestjs/config`, reads `.env`; no validation schema | `app.module.ts` |

## Dead or unused code [Confirmed]

| Item | Note |
|---|---|
| `PermissionMiddleware` | Imported, never applied |
| `src/common/middleware/axios.middleware.ts` | Never imported |
| `src/constant/routeConfig.js` | Never imported (gateway config kept in repo) |
| `dto/attendance-date.dto.ts`, `dto/attendance-stats.dto.ts` | DTOs for endpoints that no longer exist; `attendance-search.dto.ts` imports one validator from the stats file |
| `interfaces/attendance.interface.ts` | Never imported |
| `attendance.service.ts:356-580` and `:688-750` | About 200 commented-out lines (old `attendanceByDate` etc.) |
| `AppController GET /api/v1` | Returns "Hello World!" (starter code) |
| `passport-jwt`, `cache-manager-memory-store`, `@nestjs/cache-manager`, `@nestjs/passport`, `in-memory-faceted-search`, `moment` | Declared dependencies with no import in `src/` |
