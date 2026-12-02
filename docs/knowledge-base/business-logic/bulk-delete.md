# Workflow: bulk delete

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** How DELETE /api/v1/attendance/bulkDelete removes attendance rows.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Entry point

`DELETE /api/v1/attendance/bulkDelete` → `bulkDeleteAttendance()` (`attendance.service.ts:1318`). Requires `tenantid` and a decodable Bearer token. **No `ValidationPipe`** on this handler, so the DTO decorators in `bulk-delete-attendance.dto.ts` do not run; the service validates manually instead **[Confirmed]**.

Request: `attendanceRecords[]`, each with `userId`, `date` (`yyyy-mm-dd`) and **either** `contextId` **or** `contextIds[]`.

## Steps [Confirmed]

1. Empty list → 400.
2. Per record: reject if neither or both of `contextId`/`contextIds` are given; expand `contextIds` into one record per context; check `userId`/`contextId` are non-empty strings and `date` is a valid calendar date (`validateDeleteRecord`, `:1274-1316`). UUID format is **not** checked.
3. One query: rows in **this tenant** with `userId IN`, `contextId IN`, `attendanceDate IN` (`:1435-1442`), then exact matching in memory.
4. One `DELETE ... WHERE attendanceId IN (...)` (`:1496`) — a **hard delete**.
5. Publish `ATTENDANCE_DELETED` per row (`{ attendanceId, deletedAt }`), fire-and-forget.
6. Response 200 with `totalCount` + `deletedAttendance[]`, or partial / 400 if some or all records failed or were not found.

## Observations

- Correctly scoped to the tenant in the header (unlike the upsert lookup) **[Confirmed]**.
- **No cohort re-sync [Inferred]:** deleting a user's event rows leaves the cohort row created by V2 sync unchanged, so the cohort can stay `present` with no supporting event.
- History is lost: there is no soft delete or audit record beyond the Kafka event **[Confirmed]**.
- Any caller with a decodable token can delete any tenant's attendance (no authorization).
