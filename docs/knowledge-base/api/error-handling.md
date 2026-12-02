# Error handling and response format

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Response envelope, error shapes and status-code behaviour of the attendance-microservice.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Success envelope [Confirmed]

`APIResponse.success` (`src/common/utils/response.ts:6-34`) **spreads the result object at the top level** — unlike user-microservice, which nests it under `result`:

```json
{
  "id": "api.post.bulkAttendanceV2",
  "ver": "1.0",
  "ts": "<ISO timestamp>",
  "params": { "resmsgid": "<uuid>", "status": "successful", "err": null, "errmsg": null, "successmessage": "..." },
  "responseCode": 201,
  "data": { }
}
```

The top-level keys after `responseCode` depend on the endpoint (structure illustration only, not captured output):

| Endpoint | Top-level payload keys | Evidence |
|---|---|---|
| `POST /attendance` | `data` (the saved row) | `attendance.service.ts:599-604, 624-629` |
| `POST /attendance/list` (no facets) | `data.attendanceList` | `:129-135` |
| `POST /attendance/list` (facets) | `data.result.<facet>.<value>.{<status>: count, <status>_percentage: "nn.nn"}` | `:195-205`, `:237-334` |
| bulk V1 / V2, all succeeded | `totalCount`, `responses[]` (each `{ status, attendance }`, status `created` or `updated`) | `:837-843`, `:1050-1056` |
| bulk V1 / V2, partial | `count`, `errors[]`, `successresults[]` | `:824-830`, `:1036-1042` |
| bulk delete | `totalCount`, `deletedAttendance[]` (or `count`, `errors`, … on partial) | `:1571-1591` |

## Error envelope [Confirmed]

`APIResponse.error(res, id, errmsg, err, status)` returns `params.status = "failed"`, the two message fields and `result: {}`. Callers are not consistent about argument order: for example `searchAttendance` passes `'BAD_REQUEST'` as `errmsg` and the human message as `err` (`attendance.service.ts:80-86`), while the facet-sort error passes them the other way round (`:180-186`). Clients should read both fields.

## Errors that bypass the envelope [Confirmed]

| Case | Response |
|---|---|
| Missing `tenantid` | `400 { "statusCode": 400, "errorMessage": "tenantId is missing in headers" }` (`attendance.controller.ts:71-76`) |
| Missing / invalid token | Nest `UnauthorizedException` → `401 { statusCode, message, error }` |
| DTO validation failure | Nest `BadRequestException` → `400 { statusCode, message: [...], error }` |

## Status codes and quirks

| Situation | Status | Evidence |
|---|---|---|
| Single mark created | 201 | `:628` |
| Single mark updated | 200 | `:603` |
| Bulk processed (full or partial success) | **201**, even for updates only | `:828, 841, 1040, 1054` |
| Bulk: every item failed | 400, with the first item's error | `:811-817, 1021-1027` |
| Bulk delete success | 200 | `:1575, 1589` |
| Database error during a single **update** | **200 "Attendance updated successfully"** with the error object as `data` — see TD-ATT-02 | `:588-604, 674` |
| Unexpected error | 500 with the raw `error.message` in `params.err` | all services |
