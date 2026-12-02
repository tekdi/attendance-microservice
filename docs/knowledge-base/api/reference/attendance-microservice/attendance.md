# API reference — attendance

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Endpoint reference for the `attendance` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond the envelope unless confirmed in code; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /api/v1/attendance`

- **Handler:** `AttendanceController.createAttendance()` — [`src/modules/attendance/attendance.controller.ts:47`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L47)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. The `Authorization: Bearer` header is still **required**: `@GetUserId` decodes it **without verifying the signature** and returns 401 if it is missing or has no `sub` ([`src/common/decorators/userId.decorator.ts:8`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/common/decorators/userId.decorator.ts#L8)).
- **Headers:** `tenantid` — required; the handler returns 400 `tenantId is missing in headers` when absent (shape differs from the standard envelope) **[Confirmed]**
- **Validation pipe:** `new ValidationPipe({ transform: true })` (no `whitelist`, so properties not declared in the DTO are passed through)
- **Delegates to:** `attendanceService.updateAttendanceRecord()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

**`AttendanceDto`** — [`src/modules/attendance/dto/attendance.dto.ts:33`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance.dto.ts#L33)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `attendanceId` | `string` | Not validated | _none_ |
| `tenantId` | `string` | Not validated | _none_ |
| `userId` | `string` | Yes | `IsDefined`, `IsNotEmpty`, `IsUUID` |
| `attendanceDate` | `string` | Yes | `IsNotEmpty`, `IsValidDate({ message: 'The date provided is not a valid calendar date' })`, `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )`, `Validate(IsNotAfterToday, { message: 'Attendance date must not be after today',)` |
| `attendance` | `string` | Yes | `IsNotEmpty`, `IsEnum(Attendance, { message: "Please enter valid enum values for attendance )` |
| `remark` | `string` | Not validated | _none_ |
| `latitude` | `number` | Not validated | _none_ |
| `longitude` | `number` | Not validated | _none_ |
| `image` | `string` | Not validated | _none_ |
| `metaData` | `any` | No | `IsObject` |
| `syncTime` | `string` | Not validated | _none_ |
| `session` | `string` | Not validated | _none_ |
| `context` | `string` | Yes | `IsNotEmpty` |
| `contextId` | `string` | Yes | `IsNotEmpty`, `IsUUID`, `IsDefined` |
| `createdAt` | `string` | Not validated | _none_ |
| `updatedAt` | `string` | Not validated | _none_ |
| `createdBy` | `string` | Not validated | _none_ |
| `updatedBy` | `string` | Not validated | _none_ |
| `scope` | `string` | Conditional | `ValidateIf(o => o.scope !== undefined && o.scope !== null)`, `IsEnum(Scope, { message: "Please enter valid enum values for scope [self, Lea)` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Conditional** = validated only when `ValidateIf` holds · **Not validated** = no decorators, accepted as sent. Validation only runs when the handler applies a `ValidationPipe` (there is no global pipe in `src/main.ts`).

## `POST /api/v1/attendance/list`

- **Handler:** `AttendanceController.searchAttendanceNew()` — [`src/modules/attendance/attendance.controller.ts:90`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L90)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. The `Authorization: Bearer` header is still **required**: `@GetUserId` decodes it **without verifying the signature** and returns 401 if it is missing or has no `sub` ([`src/common/decorators/userId.decorator.ts:8`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/common/decorators/userId.decorator.ts#L8)).
- **Headers:** `tenantid` — required; the handler returns 400 `tenantId is missing in headers` when absent (shape differs from the standard envelope) **[Confirmed]**
- **Validation pipe:** `ValidationPipe` (no `whitelist`, so properties not declared in the DTO are passed through)
- **Delegates to:** `attendanceService.searchAttendance()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

**`AttendanceSearchDto`** — [`src/modules/attendance/dto/attendance-search.dto.ts:90`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance-search.dto.ts#L90)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `limit` | `number` | No | `IsNotEmpty`, `IsNumber({}, { message: 'Limit must be a number' })` |
| `page` | `number` | Not validated | _none_ |
| `filters` | `AttendanceFiltersDto` | Nested only | `ValidateNested({ each: true })` |
| `facets` | `string[]` | No | _none_ |
| `sort` | `[string, string]` | No | `IsArray`, `ArrayMinSize(2, { message: 'Sort array must contain exactly two elements' })`, `ArrayMaxSize(2, { message: 'Sort array must contain exactly two elements' })` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Conditional** = validated only when `ValidateIf` holds · **Not validated** = no decorators, accepted as sent. Validation only runs when the handler applies a `ValidationPipe` (there is no global pipe in `src/main.ts`).

**`AttendanceFiltersDto`** — [`src/modules/attendance/dto/attendance-search.dto.ts:26`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance-search.dto.ts#L26)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `fromDate` | `Date` | No | `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )`, `Validate(IsFromDateBeforeToDateConstraint, ['toDate'])` |
| `toDate` | `Date` | No | `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )` |
| `contextId` | `string` | No | `IsUUID` |
| `context` | `string` | No | _none_ |
| `scope` | `string` | No | _none_ |
| `attendanceDate` | `Date` | No | `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )` |
| `userId` | `string \| string[]` | No | `IsUUID('all', { each: true })` |

## `POST /api/v1/attendance/bulkAttendance`

- **Handler:** `AttendanceController.multipleAttendance()` — [`src/modules/attendance/attendance.controller.ts:126`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L126)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. The `Authorization: Bearer` header is still **required**: `@GetUserId` decodes it **without verifying the signature** and returns 401 if it is missing or has no `sub` ([`src/common/decorators/userId.decorator.ts:8`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/common/decorators/userId.decorator.ts#L8)).
- **Headers:** `tenantid` — required; the handler returns 400 `tenantId is missing in headers` when absent (shape differs from the standard envelope) **[Confirmed]**
- **Validation pipe:** `new ValidationPipe({ transform: true })` (no `whitelist`, so properties not declared in the DTO are passed through)
- **Delegates to:** `attendanceService.multipleAttendance()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

**`BulkAttendanceDTO`** — [`src/modules/attendance/dto/attendance.dto.ts:206`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance.dto.ts#L206)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `attendanceDate` | `string` | Yes | `IsNotEmpty`, `IsValidDate({ message: 'The date provided is not a valid calendar date' })`, `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )`, `Validate(IsNotAfterToday, { message: 'Attendance date must not be after today',)` |
| `contextId` | `string` | Yes | `IsUUID`, `IsNotEmpty` |
| `context` | `string` | Yes | `IsNotEmpty` |
| `scope` | `string` | Conditional | `ValidateIf(o => o.scope !== undefined && o.scope !== null)`, `IsEnum(Scope, { message: "Please enter valid enum values for scope [self, Lea)` |
| `cohortId` | `string` | No | `IsUUID` |
| `userAttendance` | `UserAttendanceDTO[]` | Nested only | `ValidateNested({ each: true })` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Conditional** = validated only when `ValidateIf` holds · **Not validated** = no decorators, accepted as sent. Validation only runs when the handler applies a `ValidationPipe` (there is no global pipe in `src/main.ts`).

**`UserAttendanceDTO`** — [`src/modules/attendance/dto/attendance.dto.ts:155`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance.dto.ts#L155)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | Yes | `IsUUID`, `IsNotEmpty`, `IsUUID` |
| `attendance` | `string` | Yes | `IsNotEmpty`, `IsEnum(Attendance, { message: "Please enter valid enum values for attendance )` |
| `remark` | `string` | Not validated | _none_ |
| `latitude` | `number` | Not validated | _none_ |
| `longitude` | `number` | Not validated | _none_ |
| `image` | `string` | Not validated | _none_ |
| `metaData` | `any` | No | `IsObject` |
| `syncTime` | `string` | Not validated | _none_ |
| `session` | `string` | Not validated | _none_ |

## `POST /api/v1/attendance/bulkAttendanceV2`

- **Handler:** `AttendanceController.bulkAttendanceV2()` — [`src/modules/attendance/attendance.controller.ts:170`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L170)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. The `Authorization: Bearer` header is still **required**: `@GetUserId` decodes it **without verifying the signature** and returns 401 if it is missing or has no `sub` ([`src/common/decorators/userId.decorator.ts:8`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/common/decorators/userId.decorator.ts#L8)).
- **Headers:** `tenantid` — required; the handler returns 400 `tenantId is missing in headers` when absent (shape differs from the standard envelope) **[Confirmed]**
- **Validation pipe:** `new ValidationPipe({ transform: true })` (no `whitelist`, so properties not declared in the DTO are passed through)
- **Delegates to:** `attendanceService.bulkAttendanceV2()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

**`BulkAttendanceDTO`** — [`src/modules/attendance/dto/attendance.dto.ts:206`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance.dto.ts#L206)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `attendanceDate` | `string` | Yes | `IsNotEmpty`, `IsValidDate({ message: 'The date provided is not a valid calendar date' })`, `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )`, `Validate(IsNotAfterToday, { message: 'Attendance date must not be after today',)` |
| `contextId` | `string` | Yes | `IsUUID`, `IsNotEmpty` |
| `context` | `string` | Yes | `IsNotEmpty` |
| `scope` | `string` | Conditional | `ValidateIf(o => o.scope !== undefined && o.scope !== null)`, `IsEnum(Scope, { message: "Please enter valid enum values for scope [self, Lea)` |
| `cohortId` | `string` | No | `IsUUID` |
| `userAttendance` | `UserAttendanceDTO[]` | Nested only | `ValidateNested({ each: true })` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Conditional** = validated only when `ValidateIf` holds · **Not validated** = no decorators, accepted as sent. Validation only runs when the handler applies a `ValidationPipe` (there is no global pipe in `src/main.ts`).

**`UserAttendanceDTO`** — [`src/modules/attendance/dto/attendance.dto.ts:155`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/attendance.dto.ts#L155)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | Yes | `IsUUID`, `IsNotEmpty`, `IsUUID` |
| `attendance` | `string` | Yes | `IsNotEmpty`, `IsEnum(Attendance, { message: "Please enter valid enum values for attendance )` |
| `remark` | `string` | Not validated | _none_ |
| `latitude` | `number` | Not validated | _none_ |
| `longitude` | `number` | Not validated | _none_ |
| `image` | `string` | Not validated | _none_ |
| `metaData` | `any` | No | `IsObject` |
| `syncTime` | `string` | Not validated | _none_ |
| `session` | `string` | Not validated | _none_ |

## `DELETE /api/v1/attendance/bulkDelete`

- **Handler:** `AttendanceController.bulkDeleteAttendance()` — [`src/modules/attendance/attendance.controller.ts:214`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/attendance.controller.ts#L214)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. The `Authorization: Bearer` header is still **required**: `@GetUserId` decodes it **without verifying the signature** and returns 401 if it is missing or has no `sub` ([`src/common/decorators/userId.decorator.ts:8`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/common/decorators/userId.decorator.ts#L8)).
- **Headers:** `tenantid` — required; the handler returns 400 `tenantId is missing in headers` when absent (shape differs from the standard envelope) **[Confirmed]**
- **Validation pipe:** **none** — DTO decorators below are **not enforced** for this handler **[Confirmed]**
- **Delegates to:** `attendanceService.bulkDeleteAttendance()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

**Request body**

**`BulkDeleteAttendanceDTO`** — [`src/modules/attendance/dto/bulk-delete-attendance.dto.ts:56`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/bulk-delete-attendance.dto.ts#L56)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `attendanceRecords` | `DeleteAttendanceRecordDTO[]` | Yes | `IsArray`, `ArrayMinSize(1, { message: 'At least one record must be provided for deletion' })`, `ValidateNested({ each: true })` |

\* **Yes** = a validator rejects a missing value · **No** = optional · **Conditional** = validated only when `ValidateIf` holds · **Not validated** = no decorators, accepted as sent. Validation only runs when the handler applies a `ValidationPipe` (there is no global pipe in `src/main.ts`).

**`DeleteAttendanceRecordDTO`** — [`src/modules/attendance/dto/bulk-delete-attendance.dto.ts:15`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/modules/attendance/dto/bulk-delete-attendance.dto.ts#L15)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `contextId` | `string` | No | `IsString`, `ValidateIf((o) => !o.contextIds \|\| o.contextIds.length === 0)`, `IsNotEmpty({ message: 'Either contextId or contextIds must be provided' })` |
| `contextIds` | `string[]` | No | `IsArray`, `ValidateIf((o) => !o.contextId)`, `ArrayMinSize(1, { message: 'contextIds array must contain at least one contextId' })`, `IsString({ each: true, message: 'Each contextId must be a string' })` |
| `date` | `string` | Yes | `IsNotEmpty`, `IsValidDate({ message: 'The date provided is not a valid calendar date' })`, `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )` |

