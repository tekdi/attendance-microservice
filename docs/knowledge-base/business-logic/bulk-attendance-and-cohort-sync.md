# Workflow: bulk attendance (V1) and cohort–event sync (V2)

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** How a teacher marks many users at once, and how V2 keeps a user's cohort attendance in step with event attendance.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Endpoints [Confirmed]

| Endpoint | Service method | Difference |
|---|---|---|
| `POST /api/v1/attendance/bulkAttendance` (V1) | `multipleAttendance()` `attendance.service.ts:751` | Upserts each item; nothing else |
| `POST /api/v1/attendance/bulkAttendanceV2` | `bulkAttendanceV2()` `:870` → `bulkAttendanceWithCohortEventSync()` `:923` → `batchSyncCohortAttendanceFromEvents()` `:1081` | Upserts each item, then, for `context = event`, sets each user's **cohort** row for that day |

Both take `BulkAttendanceDTO`: one `attendanceDate`, `context`, `contextId`, optional `cohortId`, and `userAttendance[]` (`userId`, `attendance`, optional `remark`, `latitude`, `longitude`, `image`, `metaData`, `syncTime`, `session`). The controller forces `scope = Learner` for both (`attendance.controller.ts:160, 204`) **[Confirmed]**. The gateway maps both routes (`routeConfig.js`).

## Step 1 — per-item upsert (both versions)

Items are processed **one by one** with the same upsert as the single endpoint (lookup by user + context + date, then update or insert). A failure on one item is collected in `errors[]`; the others continue. Response: all failed → 400 with the first error; otherwise **201** with `totalCount` + `responses[]`, or `count` + `errors[]` + `successresults[]` **[Confirmed]**.

There is no transaction and no limit on the number of items (no `ArrayMaxSize`) **[Confirmed]**. A large list means one select + one insert/update + one event lookup per user, sequentially **[Inferred]**.

## Step 2 — cohort sync (V2, event context only)

```mermaid
flowchart TD
    A["V2 request"] --> B{"context = event?"}
    B -- "yes, cohortId missing" --> X["400 cohortId is required"]
    B -- no --> U["Step 1 upserts only"]
    B -- "yes, cohortId given" --> U2["Step 1 upserts"]
    U2 --> Q["One query: all rows for these users\non this date in this tenant"]
    Q --> G["Per user: event rows (any event)\nand cohort rows where contextId = cohortId"]
    G --> D{"any event row\nattendance = present?"}
    D -- yes --> P["cohort status = present"]
    D -- no --> AB["cohort status = absent"]
    P --> W{"cohort row exists?"}
    AB --> W
    W -- "yes, status differs" --> UP["update row, ATTENDANCE_UPDATED"]
    W -- "yes, same status" --> NC["no change"]
    W -- no --> CR["create cohort row (scope Learner)\nATTENDANCE_CREATED"]
```

### Business rules [Confirmed — `attendance.service.ts:1081-1231`]

| Rule | Evidence |
|---|---|
| `cohortId` is mandatory when `context` is `event` (checked before anything is saved) | `:880-889` |
| Comparison of `context` and `attendance` values is case-insensitive | `:1117, 1136` |
| Cohort status = `present` if **at least one** event row that day is `present`; otherwise `absent` (so `on-leave` events produce an `absent` cohort row) | `:1135-1139` |
| Only cohort rows whose `contextId` equals the request's `cohortId` are updated; other cohorts' rows are ignored | `:1121` |
| Users with no event rows that day are skipped | `:1131-1133` |
| Created cohort rows get `scope = Learner`, `createdBy = updatedBy = caller`; no `remark`, location or `metaData` | `:1152-1164` |
| Sync failure does not fail the request; it adds an item to `errors[]` | `:989-1008` |

The 4 unit tests in `attendance.bulk-v2.spec.ts` cover: any present event makes the cohort present; correcting the only present event flips the cohort to absent; another present event keeps it present; event context without `cohortId` saves nothing. They pass when Jest can resolve `src/` imports (see [test-coverage-and-gaps](../technical-debt/test-coverage-and-gaps.md)).

### Points needing confirmation

1. **Events from other cohorts count [Inferred].** Event rows are not filtered by cohort (`:1118-1120`). If a user attends events of two cohorts on the same day, a present mark in cohort A's event also makes cohort B's row present when B's events are synced. Intended? → Q-ATT-03
2. **Only the requested users are synced.** Users not in `userAttendance` keep their cohort rows even if the day's events changed for them through other requests.
3. **Deleting event rows does not re-sync** the cohort row (see [bulk-delete](bulk-delete.md)).
4. **V1 remains available** and does no sync. Which clients still call V1? → Q-ATT-04
5. The same TD-ATT-02 / TD-ATT-03 upsert issues apply to every item.
