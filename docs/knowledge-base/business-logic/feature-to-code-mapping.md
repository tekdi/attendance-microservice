# Feature-to-code mapping

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Maps each feature to its endpoints, code, tables and workflow document.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Feature | Endpoint | Main code | Tables | Workflow |
|---|---|---|---|---|
| Mark one user | `POST /attendance` | `AttendanceService.updateAttendanceRecord` (`attendance.service.ts:581`), `updateAttendance` (`:652`), `createAttendance` (`:678`), `findAttendance` (`:223`) | Attendance | [mark-attendance](mark-attendance.md) |
| Bulk mark (V1) | `POST /attendance/bulkAttendance` | `multipleAttendance` (`:751`) | Attendance | [bulk-attendance-and-cohort-sync](bulk-attendance-and-cohort-sync.md) |
| Bulk mark with cohort sync (V2) | `POST /attendance/bulkAttendanceV2` | `bulkAttendanceV2` (`:870`), `bulkAttendanceWithCohortEventSync` (`:923`), `batchSyncCohortAttendanceFromEvents` (`:1081`) | Attendance | [bulk-attendance-and-cohort-sync](bulk-attendance-and-cohort-sync.md) |
| Search / list | `POST /attendance/list` | `searchAttendance` (`:29`) | Attendance | [attendance-search-and-facets](attendance-search-and-facets.md) |
| Attendance percentages | `POST /attendance/list` with `facets` | `facetedSearch` (`:237`), `sortTree` (`:336`) | Attendance | [attendance-search-and-facets](attendance-search-and-facets.md) |
| Bulk delete | `DELETE /attendance/bulkDelete` | `bulkDeleteAttendance` (`:1318`), `validateDeleteRecord` (`:1274`) | Attendance | [bulk-delete](bulk-delete.md) |
| Attendance events | (all writes) | `AttendanceService.publishAttendanceEvent` (`:1233`), `KafkaService.publishAttendanceEvent` (`kafka.service.ts:169`) | — | [integration-overview](../architecture/integration-overview.md) |
| Role permissions | `/role-permission/*` | `RolePermissionService` | RolePermission | [role-permission](role-permission.md) |
| Date rules | (marking, delete) | `IsNotAfterToday` (`attendance.dto.ts:23`), `IsValidDate` (`date.validator.ts`) | — | [mark-attendance](mark-attendance.md) |
