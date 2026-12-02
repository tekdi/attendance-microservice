# Indexes, constraints and migrations

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** What the repository establishes about indexes, constraints and schema migrations for the attendance-microservice.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Migrations [Confirmed]

There is **no migrations folder, no TypeORM DataSource, and no migration script**. `synchronize` is not enabled. The schema is therefore created and changed outside this repository; how is **[Needs confirmation]**.

## Declared in entities

| Table | Declared | Source |
|---|---|---|
| `Attendance` | Primary key `attendanceId` (generated UUID); no `@Index`, `@Unique` or `@Check` | `attendance.entity.ts` |
| `RolePermission` | Primary key `rolePermissionId` (generated UUID); `createdBy`/`updatedBy` typed `uuid` NOT NULL | `rolePermissionMapping.ts` |

## Uniqueness enforced only in code [Confirmed]

| Rule | Where | Risk |
|---|---|---|
| One row per `userId + contextId + attendanceDate` | `findAttendance()` before save (`attendance.service.ts:223`) | Race → duplicates **[Inferred]**; lookup ignores `tenantId` |
| One cohort row per user per day (V2 sync) | `batchSyncCohortAttendanceFromEvents()` reads all of the day's rows first (`:1095`) | Same race |

## Query patterns that need index verification [Inferred]

| Query | Columns | Source |
|---|---|---|
| Upsert lookup | `userId`, `contextId`, `attendanceDate` | `:223-235` |
| Search | `tenantId` + any filter column, often `contextId`, `attendanceDate` (range) | `:29-221` |
| V2 sync | `tenantId`, `userId IN (...)`, `attendanceDate` | `:1095-1101` |
| Bulk delete | `tenantId`, `userId IN`, `contextId IN`, `attendanceDate IN` | `:1433-1440` |

A composite index on `(tenantId, contextId, attendanceDate)` and a unique index on `(tenantId, userId, contextId, attendanceDate)` would match these patterns. This is a **recommendation** for the team to evaluate, not an existing feature.
