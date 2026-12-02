# Workflow: role-permission management

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** The /role-permission endpoints and the inactive middleware they were built for.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Purpose (as designed)

`PermissionMiddleware` (`src/common/middleware/permission.middleware.ts`) would read the caller's `user_roles` claim, reduce the request path to a pattern (`/a/b/*` or `/a/b/c/*`), load `RolePermission` rows for that role and pattern, and allow the request if any row's `requestType` contains the HTTP method. **The middleware is never registered**, so none of this runs **[Confirmed]**.

## Endpoints [Confirmed]

| Endpoint | Behaviour | Issue |
|---|---|---|
| `POST /role-permission/create` | Saves `roleTitle`, `apiPath`, `requestType` | Does not set `module`, `createdBy`, `updatedBy`, which the entity declares NOT NULL → insert likely fails unless the database has defaults **[Inferred]** |
| `POST /role-permission/get` | Intended to filter by `roleTitle` and `apiPath` | Both `@Body()` parameters receive the **whole body object**, so the query compares columns with objects; likely returns an error or nothing **[Inferred]** |
| `POST /role-permission/update` | `update(permissionId, {...})` | Works if `permissionId` is given |
| `DELETE /role-permission/delete` | `delete(<whole body>)` | The body is used as delete **criteria**: `{ "rolePermissionId": "..." }` deletes one row, but `{ "roleTitle": "teacher" }` deletes every row for that role **[Inferred]** |

None of these endpoints requires a token, and none validates its input (no DTO decorators, no pipe). They are not in the gateway route map **[Confirmed]**.

## Questions

Is this module still needed in the attendance service, or is permission management owned by user-microservice (which has the same table and endpoints)? → Q-ATT-02
