# Workflow: mark attendance (single)

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Reverse-engineered flow of POST /api/v1/attendance — the single-record upsert.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Entry point

`POST /api/v1/attendance` → `AttendanceController.createAttendance()` (`attendance.controller.ts:47`) → `AttendanceService.updateAttendanceRecord()` (`attendance.service.ts:581`) **[Confirmed]**

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant CT as Controller
    participant S as AttendanceService
    participant DB as PostgreSQL
    participant K as Kafka
    C->>CT: POST /attendance (Bearer, tenantid, AttendanceDto)
    CT->>CT: ValidationPipe(transform), decode token sub, require tenantid
    CT->>CT: tenantId = header, image = undefined, scope default Learner
    CT->>S: updateAttendanceRecord(sub, dto)
    S->>DB: findOne userId + contextId + attendanceDate (no tenantId)
    alt row found
        S->>DB: merge dto onto row, save
        S-->>C: 200 Attendance updated successfully
        S-)K: ATTENDANCE_UPDATED
    else not found
        S->>DB: insert row (createdBy = updatedBy = sub)
        S-->>C: 201 Attendance created successfully
        S-)K: ATTENDANCE_CREATED
    end
```

## Rules found in code [Confirmed]

| Rule | Evidence |
|---|---|
| `userId`, `contextId` must be UUIDs; `context` non-empty; `attendance` one of `present`, `absent`, `on-leave` | `attendance.dto.ts` |
| `attendanceDate` must be `yyyy-mm-dd`, a real calendar date, and **not after today (IST)**; any past date is allowed | `attendance.dto.ts:23-31`, `date.validator.ts` |
| `scope` defaults to `Learner`; `self` is the other accepted value | `attendance.controller.ts:80` |
| The caller's token `sub` becomes `createdBy` (on create) and `updatedBy` | `attendance.service.ts:610-611`, `:657` |
| Re-marking the same user, context and day overwrites the previous mark (last write wins) | `:652-676` |

## Defects and risks visible in this flow

1. **False success on update errors [Confirmed].** `updateAttendance()` returns a caught error object (`:674`); `updateAttendanceRecord` treats it as the saved row (`:592`), so the client gets **200** with the error as `data`, and an `ATTENDANCE_UPDATED` event with an undefined ID is attempted. → TD-ATT-02
2. **Upsert ignores tenant [Confirmed].** The lookup has no `tenantId`; a matching row in another tenant is updated, and `merge` then rewrites its `tenantId` to the caller's. → TD-ATT-03
3. **Client-controlled fields [Inferred].** The pipe has no `whitelist`, and `AttendanceDto` declares `attendanceId`, `createdBy`, `createdAt`, `updatedAt` without validation. A client-supplied `attendanceId` is merged/created into the entity, and TypeORM `save()` with an existing primary key updates **that** row. `createdBy` from the body survives the update path. Needs a safe local test. → TD-ATT-04
4. **Image dropped [Confirmed].** The body's `image` is replaced with `undefined` (`attendance.controller.ts:79`).
5. **No tenant or user validation [Confirmed].** The service does not check that the user belongs to the tenant or the cohort.

## Tables

`Attendance` (read, insert or update).
