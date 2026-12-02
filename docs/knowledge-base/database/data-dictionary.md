# Data dictionary — attendance-microservice

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Tables and columns as declared by the TypeORM entities. The live schema is not in Git; types, NOT NULL, defaults and indexes must be verified against a schema dump.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

"Nullable" reflects the entity: **Yes** = `nullable: true`, **No** = not nullable (TypeORM default), **—** = primary key. Columns without an explicit type map from the TypeScript type (string → `varchar`).

## `Attendance` (entity `AttendanceEntity`)

Source: [`src/modules/attendance/entities/attendance.entity.ts:3`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/entities/attendance.entity.ts#L3)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `attendanceId` | `uuid` | — | Primary key, generated UUID |
| `tenantId` | _not declared_ (TS `string`) | No |  |
| `userId` | _not declared_ (TS `string`) | No |  |
| `attendanceDate` | `date` | No |  |
| `attendance` | _not declared_ (TS `string`) | No |  |
| `remark` | _not declared_ (TS `string`) | Yes |  |
| `latitude` | `numeric` | Yes |  |
| `longitude` | `numeric` | Yes |  |
| `image` | _not declared_ (TS `string`) | Yes |  |
| `metaData` | `jsonb` | Yes |  |
| `syncTime` | _not declared_ (TS `string`) | Yes |  |
| `session` | _not declared_ (TS `string`) | Yes |  |
| `context` | _not declared_ (TS `string`) | Yes |  |
| `contextId` | _not declared_ (TS `string`) | Yes |  |
| `createdAt` | `timestamp with time zone` | No | set on insert, default now |
| `updatedAt` | `timestamp with time zone` | No | set on every update, default now |
| `createdBy` | _not declared_ (TS `string`) | No |  |
| `updatedBy` | _not declared_ (TS `string`) | No |  |
| `scope` | _not declared_ (TS `string`) | No |  |

## `RolePermission` (entity `RolePermission`)

Source: [`src/modules/permissionRbac/rolePermissionMapping/entities/rolePermissionMapping.ts:9`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/entities/rolePermissionMapping.ts#L9)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `rolePermissionId` | `uuid` | — | Primary key, generated UUID |
| `roleTitle` | _not declared_ (TS `string`) | No |  |
| `module` | _not declared_ (TS `string`) | No |  |
| `requestType` | _not declared_ (TS `string`) | No |  |
| `apiPath` | _not declared_ (TS `string`) | No |  |
| `createdBy` | `uuid` | No |  |
| `updatedBy` | `uuid` | No |  |
| `createdAt` | `timestamptz` | No | set on insert, default now |
| `updatedAt` | `timestamptz` | No | set on every update, default now |

## Values used in code (not database enums)

These are free-text `varchar` columns in the entity; the allowed values are enforced only by DTO validation on the handlers that validate **[Confirmed]**.

| Column | Values accepted by DTOs | Evidence |
|---|---|---|
| `attendance` | `present`, `absent`, `on-leave` (enum `Attendance`) | [`src/modules/attendance/dto/attendance.dto.ts:11`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance.dto.ts#L11) |
| `scope` | `self`, `Learner` (enum `Scope`); defaulted to `Learner` by the controller | [`src/modules/attendance/dto/attendance.dto.ts:17`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance.dto.ts#L17), [`src/modules/attendance/attendance.controller.ts:80`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L80) |
| `context` | Any non-empty string. Code gives `event` and `cohort` special meaning (case-insensitive) in V2 sync | [`src/modules/attendance/attendance.service.ts:1118`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.service.ts#L1118) |
| `RolePermission.requestType` | String checked with `includes(method)`, e.g. `"GET,POST"` **[Inferred]** | [`src/common/middleware/permission.middleware.ts:47`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/common/middleware/permission.middleware.ts#L47) |
