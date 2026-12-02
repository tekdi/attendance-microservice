# Database overview

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** The database used by the attendance-microservice, what the code reveals about its schema, and what must be verified.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Summary [Confirmed]

| Item | Value | Evidence |
|---|---|---|
| Engine | PostgreSQL | `src/common/database/database.module.ts:10` |
| ORM | TypeORM 0.3.20, `autoLoadEntities: true` | same file |
| Connection | `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DATABASE`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD` | same file |
| Pool / timeouts | Not configured (driver defaults) | same file |
| Schema sync | `synchronize` not set → off | same file |
| Migrations | **None** in the repository | — |
| Raw SQL | **None** — all access through the repository API | search for `.query(` |
| Tables | `Attendance`, `RolePermission` | entities |

Full column lists: [data-dictionary.md](data-dictionary.md).

## The `Attendance` table in practice

- **Logical key:** `userId + contextId + attendanceDate` — enforced only by a read-then-write in code (`findAttendance`, `attendance.service.ts:223`). There is no unique constraint in the entity, so concurrent requests for the same user, context and day can create duplicate rows **[Inferred]**. Once duplicates exist, `findOne` updates an arbitrary one of them.
- **`tenantId`** is stored on every row and filters search and delete, but **not** the upsert lookup (TD-ATT-03).
- **`attendanceDate`** is a `date` column (no time). Dates arrive as `yyyy-mm-dd` strings.
- **`context` / `contextId`** are nullable in the entity but required by every DTO that writes rows.
- **References:** `userId`, `tenantId`, `contextId`, `createdBy`, `updatedBy` hold UUIDs owned by other systems (user-microservice for users, tenants and cohorts; an unknown service for events). No foreign keys are declared, and none can exist across services **[Inferred]**.
- **Deletes are hard deletes** (`attendance.service.ts:1496`).

## The `RolePermission` table

Same structure as `RolePermission` in user-microservice (`roleTitle`, `module`, `requestType`, `apiPath`, audit columns). Whether both services point at the **same database and table** is **[Needs confirmation]** — if they do, permission rows written by either service affect both.

## Needed to complete the database documentation

A schema-only dump (`pg_dump --schema-only`) of a non-production database, to confirm column types, NOT NULL constraints, defaults, indexes (especially on `tenantId`, `userId`, `contextId`, `attendanceDate`) and any unique constraint on the logical key **[Needs confirmation]**.
