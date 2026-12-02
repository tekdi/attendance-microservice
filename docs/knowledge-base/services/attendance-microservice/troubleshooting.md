# Troubleshooting — attendance-microservice (development)

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Common errors a developer may hit, with causes from the code.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Symptom | Likely cause | Evidence |
|---|---|---|
| 401 `Invalid or missing token` / `Auth token invalid` | No `Authorization: Bearer` header, or the token is not a decodable JWT, or it has no `sub`. Any decodable JWT works — the signature is not checked | `src/common/decorators/userId.decorator.ts` |
| 400 `{ statusCode, errorMessage: "tenantId is missing in headers" }` | Missing `tenantid` header (note: this response does **not** use the standard envelope) | `attendance.controller.ts:71-76` |
| 400 `Attendance date must not be after today` | Date later than today in IST | `attendance.dto.ts:23-31` |
| 400 `Please enter valid enum values for attendance ...` | Only `present`, `absent`, `on-leave` are accepted. The bulk message also lists `half-day`, which is **not** accepted | `attendance.dto.ts:11-15, 169` |
| 400 `cohortId is required when context is event` | V2 with `context: event` and no `cohortId` | `attendance.service.ts:886` |
| 400 `Please Enter Valid Key to Search` on `/list` | A filter key that is not a column, or `fromDate` without `toDate` (or vice versa) | `attendance.service.ts:56-86` |
| 400 `Invalid Sort Key for facets` | With facets, sort must be `<attendanceValue>_percentage`, e.g. `present_percentage` | `attendance.service.ts:305-316` |
| Single mark saved without the image | Body `image` is overwritten with `undefined` (no file interceptor) | `attendance.controller.ts:79` |
| 200 "Attendance updated successfully" but nothing changed | A database error inside `updateAttendance` is returned as if it were the saved row (TD-ATT-02) | `attendance.service.ts:674` |
| `npm test`: `Cannot find module 'src/common/utils/date.validator'` | Missing Jest `moduleNameMapper` | `package.json` jest config |
| Logs say "Kafka is disabled" | `KAFKA_ENABLED` not `true` — expected locally | `kafka.service.ts:46` |
| `error.log` / `combined.log` appear in the project folder | Winston file transports write to the working directory | `logger.service.ts:27-28` |
