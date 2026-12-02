# Logging and monitoring

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** What the service logs, where logs go, and which monitoring hooks exist.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Logging [Confirmed]

- `LoggerService` (`src/common/logger/logger.service.ts`): Winston, level `info`, JSON lines with `timestamp`, `level`, `message`, `context` (the API id), `user` (the caller's `sub`) and `error`. Transports: **console**, **`error.log`**, **`combined.log`**.
- `KafkaService` uses Nest's `Logger` (different format).
- `PermissionMiddleware` and `main.ts` use `console.log`.
- Error logs on search include the full request body (`JSON.stringify(attendanceSearchDto)`), which can contain user IDs **[Confirmed — e.g. `attendance.service.ts:78`]**.
- The success/failure logs for Kafka publishing in the service are commented out, so lost events leave no trace in the service's own logs **[Confirmed — `attendance.service.ts:1259-1270`]**.
- No request or correlation ID **[Confirmed by absence]**.

## Health and metrics

- **No health endpoint.** `GET /api/v1` returns "Hello World!" without touching the database, so it only proves the process is up **[Confirmed]**.
- No metrics, tracing or APM **[Confirmed by absence]**.

## Useful log signals

| Message | Meaning |
|---|---|
| `Kafka is disabled. Skipping ...` | `KAFKA_ENABLED` not `true` |
| `Failed to initialize Kafka producer or admin` | Broker unreachable at startup; the app keeps running, but later publishes fail silently |
| `Processing cohort attendance sync for N users` / `Batch updating N cohort attendance records` | V2 sync running |
| `Error in batch cohort sync` | V2 sync failed; event rows were saved, cohort rows may be stale |
| `INTERNAL_SERVER_ERROR` with `context` = API id | Unhandled error in that endpoint |
