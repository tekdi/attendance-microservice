# API reference — role-permission

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Endpoint reference for the `role-permission` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond the envelope unless confirmed in code; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /api/v1/role-permission/create`

- **Handler:** `RolePermissionMappingController.createPermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:12`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L12)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. No token is read at all.
- **Validation pipe:** **none** — DTO decorators below are **not enforced** for this handler **[Confirmed]**
- **Delegates to:** `rolePermissionService.createPermission()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

**`RolePermissionCreateDto`** — [`src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts:1`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts#L1)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `roleTitle` | `string` | Not validated | _none_ |
| `permissionId` | `string` | No | _none_ |
| `apiPath` | `string` | Not validated | _none_ |
| `requestType` | `string` | Not validated | _none_ |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Conditional** = validated only when `ValidateIf` holds · **Not validated** = no decorators, accepted as sent. Validation only runs when the handler applies a `ValidationPipe` (there is no global pipe in `src/main.ts`).

## `POST /api/v1/role-permission/get`

- **Handler:** `RolePermissionMappingController.getPermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:24`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L24)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. No token is read at all.
- **Validation pipe:** **none** — DTO decorators below are **not enforced** for this handler **[Confirmed]**
- **Delegates to:** `rolePermissionService.getPermission()`
- **Note:** two `@Body()` parameters typed `string` each receive the **whole request body object**, not a single field **[Confirmed]** (see the role-permission findings in the technical debt register).
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

Typed `string`; no DTO class.

## `POST /api/v1/role-permission/update`

- **Handler:** `RolePermissionMappingController.updatePermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:37`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L37)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. No token is read at all.
- **Validation pipe:** **none** — DTO decorators below are **not enforced** for this handler **[Confirmed]**
- **Delegates to:** `rolePermissionService.updatePermission()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

**`RolePermissionCreateDto`** — [`src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts:1`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts#L1)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `roleTitle` | `string` | Not validated | _none_ |
| `permissionId` | `string` | No | _none_ |
| `apiPath` | `string` | Not validated | _none_ |
| `requestType` | `string` | Not validated | _none_ |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Conditional** = validated only when `ValidateIf` holds · **Not validated** = no decorators, accepted as sent. Validation only runs when the handler applies a `ValidationPipe` (there is no global pipe in `src/main.ts`).

## `DELETE /api/v1/role-permission/delete`

- **Handler:** `RolePermissionMappingController.deletePermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:48`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L48)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. No token is read at all.
- **Validation pipe:** **none** — DTO decorators below are **not enforced** for this handler **[Confirmed]**
- **Delegates to:** `rolePermissionService.deletePermission()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

Typed `string`; no DTO class.

