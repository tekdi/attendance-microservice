# API-to-database mapping

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** For each endpoint, which tables are read (R) or written (W). All rows traced method by method.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Endpoint | Attendance | RolePermission | Kafka event |
|---|---|---|---|
| `POST /attendance` | R (lookup), W (insert or update), R (re-read for event) | | CREATED / UPDATED |
| `POST /attendance/bulkAttendance` | R + W per item | | per item |
| `POST /attendance/bulkAttendanceV2` | R + W per item; R (day's rows for all users); W (cohort rows) | | per item + per synced cohort row |
| `POST /attendance/list` | R (all matching rows) | | — |
| `DELETE /attendance/bulkDelete` | R (candidates), W (hard delete) | | DELETED per row |
| `POST /role-permission/create` / `update` | | W | — |
| `POST /role-permission/get` | | R | — |
| `DELETE /role-permission/delete` | | W (delete by body criteria) | — |
| `GET /api/v1` | | | — |

All traced in `attendance.service.ts` and `role-permission-mapping.service.ts` **[Confirmed]**.
