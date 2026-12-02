# Authentication guide (API consumers)

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** What credentials and headers each attendance endpoint needs. Contains no secrets.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Headers

| Header | Needed by | Behaviour |
|---|---|---|
| `Authorization: Bearer <access_token>` | All 5 `/attendance` endpoints | Decoded to read `sub` (stored as `createdBy` / `updatedBy`). **Not verified** by this service. Missing or undecodable → 401 |
| `tenantid: <tenant UUID>` | All 5 `/attendance` endpoints | Missing → 400 `{ statusCode, errorMessage }`. Not validated as a UUID and not checked against the caller |
| — | `/role-permission/*` | No headers required |

Obtain the access token from user-microservice (`POST /user/v1/auth/login`) or your Keycloak realm. Use test accounts only; never production credentials.

## Example (structure only)

```http
POST /api/v1/attendance/bulkAttendanceV2
Authorization: Bearer <access_token>
tenantid: <tenant UUID>
Content-Type: application/json

{
  "attendanceDate": "<yyyy-mm-dd, not after today>",
  "context": "event",
  "contextId": "<event UUID>",
  "cohortId": "<cohort UUID>",
  "userAttendance": [ { "userId": "<user UUID>", "attendance": "present" } ]
}
```

Field rules come from `BulkAttendanceDTO` — see [reference/attendance-microservice/attendance.md](reference/attendance-microservice/attendance.md). Swagger at `/api-docs` includes ready-made examples (`src/modules/attendance/dto/attendance.examples.ts`).

## Postman

Import `postman/attendance-microservice.postman_collection.json` and set `baseUrl`, `accessToken` and `tenantId` locally.
