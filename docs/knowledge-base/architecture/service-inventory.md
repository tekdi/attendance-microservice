# Service inventory

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** What the attendance-microservice owns, exposes and depends on.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Responsibilities [Confirmed]

| Area | Code | What it does |
|---|---|---|
| Single attendance mark | `POST /attendance` → `AttendanceService.updateAttendanceRecord()` | Upsert one row for user + context + date |
| Bulk marking (V1) | `POST /attendance/bulkAttendance` → `multipleAttendance()` | Upsert one row per user for one context and date |
| Bulk marking (V2) | `POST /attendance/bulkAttendanceV2` → `bulkAttendanceV2()` | As V1, then for `event` context syncs each user's **cohort** row for that day |
| Search and analytics | `POST /attendance/list` → `searchAttendance()` | Filter, sort, paginate; or facet counts and percentages |
| Bulk delete | `DELETE /attendance/bulkDelete` → `bulkDeleteAttendance()` | Hard-delete rows matched by user + context(s) + date within a tenant |
| Role permissions | `/role-permission/*` → `RolePermissionService` | CRUD over a path-based permission table (used only by an inactive middleware) |
| Events | `KafkaService` | Publishes `ATTENDANCE_CREATED / UPDATED / DELETED` |

## Interfaces exposed [Confirmed]

- HTTP REST on port 3000, prefix `/api/v1` — 10 endpoints, see [api-inventory](../api/api-inventory.md)
- Swagger UI at `/api-docs`
- Kafka producer on `KAFKA_TOPIC` (default `user-topic`)

## What it does not do [Confirmed by absence]

- It does not authenticate or authorise callers (no guards) — see [authentication-authorization](authentication-authorization.md).
- It does not check that the user, tenant, cohort or event exist; IDs are stored as given (no calls to other services, no foreign keys declared).
- It does not consume Kafka messages.
- It has no health endpoint, no cache (the cache module is commented out in `app.module.ts:20`), and no scheduled jobs.
