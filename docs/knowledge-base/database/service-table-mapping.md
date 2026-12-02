# Service-to-table mapping

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Which code reads or writes each table.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Code | `Attendance` | `RolePermission` |
|---|---|---|
| `AttendanceService.searchAttendance` | R | |
| `AttendanceService.updateAttendanceRecord` / `multipleAttendance` / `bulkAttendanceV2` | R / W (insert, update) | |
| `AttendanceService.batchSyncCohortAttendanceFromEvents` | R / W (cohort rows) | |
| `AttendanceService.bulkDeleteAttendance` | R / W (delete) | |
| `AttendanceService.publishAttendanceEvent` | R (re-reads row for the event) | |
| `RolePermissionService` (all methods) | | R / W |
| `PermissionMiddleware` (inactive) | | R |

All access uses the TypeORM repository; there is no raw SQL **[Confirmed]**. Whether other services read `Attendance` directly (for example for reports) is **[Needs confirmation]**.
