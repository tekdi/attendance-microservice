# API inventory — attendance-microservice

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Index of every HTTP endpoint, extracted from controller decorators.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

**Totals [Confirmed]:** 10 endpoints in 3 controllers. **None** has an authentication guard. Base path `/api/v1` ([`src/main.ts:7`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/main.ts#L7)); Swagger UI at `/api-docs` ([`src/main.ts:19`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/main.ts#L19)). There is no health endpoint.

Columns: **Token** = a Bearer header is required (decoded, not verified) · **T** = `tenantid` header required · **Validated** = a `ValidationPipe` runs on the body.

| Method | Path | Token | T | Validated | Source | Reference |
|---|---|---|---|---|---|---|
| GET | `/api/v1` |  |  | ✓ | [`src/app.controller.ts:8`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/app.controller.ts#L8) | [app](reference/attendance-microservice/app.md) |
| POST | `/api/v1/attendance` | ✓ | ✓ | ✓ | [`src/modules/attendance/attendance.controller.ts:47`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L47) | [attendance](reference/attendance-microservice/attendance.md) |
| POST | `/api/v1/attendance/list` | ✓ | ✓ | ✓ | [`src/modules/attendance/attendance.controller.ts:90`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L90) | [attendance](reference/attendance-microservice/attendance.md) |
| POST | `/api/v1/attendance/bulkAttendance` | ✓ | ✓ | ✓ | [`src/modules/attendance/attendance.controller.ts:126`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L126) | [attendance](reference/attendance-microservice/attendance.md) |
| POST | `/api/v1/attendance/bulkAttendanceV2` | ✓ | ✓ | ✓ | [`src/modules/attendance/attendance.controller.ts:170`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L170) | [attendance](reference/attendance-microservice/attendance.md) |
| DELETE | `/api/v1/attendance/bulkDelete` | ✓ | ✓ | **✗** | [`src/modules/attendance/attendance.controller.ts:214`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L214) | [attendance](reference/attendance-microservice/attendance.md) |
| POST | `/api/v1/role-permission/create` |  |  | **✗** | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:12`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L12) | [role-permission](reference/attendance-microservice/role-permission.md) |
| POST | `/api/v1/role-permission/get` |  |  | **✗** | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:24`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L24) | [role-permission](reference/attendance-microservice/role-permission.md) |
| POST | `/api/v1/role-permission/update` |  |  | **✗** | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:37`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L37) | [role-permission](reference/attendance-microservice/role-permission.md) |
| DELETE | `/api/v1/role-permission/delete` |  |  | **✗** | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:48`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L48) | [role-permission](reference/attendance-microservice/role-permission.md) |

## Gateway route mapping [Inferred]

`src/constant/routeConfig.js` (not imported by the application) maps these gateway routes to package `shiksha-attendance`:

| Gateway route | Method | Probable service route |
|---|---|---|
| `/interface/v1/attendance/create` | POST | `POST /api/v1/attendance` |
| `/interface/v1/account/attendance/bulkAttendance` | POST | `POST /api/v1/attendance/bulkAttendance` |
| `/interface/v1/account/attendance/bulkAttendanceV2` | POST | `POST /api/v1/attendance/bulkAttendanceV2` |
| `/interface/v1/account/attendance/list` | POST | `POST /api/v1/attendance/list` |
| `/interface/v1/account/attendance/bulkDelete` | DELETE | `DELETE /api/v1/attendance/bulkDelete` |

The role-permission endpoints are not in this map. Whether that means the gateway does not expose them is **[Needs confirmation]**. How the gateway rewrites `/attendance/create` to the service path is not visible here.
