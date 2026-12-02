# Integration overview

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** External integrations of the attendance-microservice: Kafka and PostgreSQL.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Kafka (producer only) [Confirmed]

| Setting | Value | Evidence |
|---|---|---|
| Enable flag | `KAFKA_ENABLED=true` (via `kafka.config.ts` → `kafkaEnabled`); default off | `kafka.config.ts:3`, `kafka.service.ts:15` |
| Brokers | `KAFKA_BROKERS`, comma-separated, default `localhost:9092`. `KAFKA_HOST` is read but **not used** | `kafka.service.ts:16`, `kafka.config.ts:4` |
| Client ID | `KAFKA_CLIENT_ID`, default `attendance-service` | `kafka.service.ts:17` |
| Topic | `KAFKA_TOPIC`, default **`user-topic`** — the same default as user-microservice | `kafka.service.ts:78, 175` |
| Topic creation | If missing, created with 3 partitions, replication factor 1, **`cleanup.policy=compact`** | `kafka.service.ts:76-108` |
| Retries | kafkajs `retries: 8`, `initialRetryTime: 100` | `kafka.service.ts:24-27` |
| Message key | `attendanceId` | `kafka.service.ts:199` |
| Message value | `{ eventType, timestamp, attendanceId, data }` | `kafka.service.ts:192-197` |

### Events

| eventType | Published by | `data` |
|---|---|---|
| `ATTENDANCE_CREATED` | single create, V1/V2 bulk create, V2 cohort-row creation | Full row re-read from the database after saving |
| `ATTENDANCE_UPDATED` | single update, V1/V2 bulk update, V2 cohort-row sync | Full row re-read from the database |
| `ATTENDANCE_DELETED` | bulk delete | `{ attendanceId, deletedAt }` only |

Delivery is **fire-and-forget**: publishing starts after the database write, is not awaited before the response, and every error is swallowed in `AttendanceService.publishAttendanceEvent` (`attendance.service.ts:1233-1272`, the logging is commented out). A broker outage therefore loses events silently **[Confirmed]**.

**Observations [Inferred]:**
- If `KAFKA_TOPIC` is not set in an environment, attendance events go to `user-topic`, mixed with user-microservice events (each message carries `eventType`, so consumers can tell them apart).
- A compacted topic keeps only the latest message per key in the long run. With `attendanceId` as the key that is coherent for attendance, but if this service is the one that creates a **shared** topic, compaction also applies to the other service's events.
- When a create fails inside `updateAttendance` (TD-ATT-02), an `ATTENDANCE_UPDATED` event is published with an undefined `attendanceId`.

## PostgreSQL [Confirmed]

`TypeOrmModule.forRootAsync` with `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DATABASE`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD`, `autoLoadEntities: true`; no pool settings, no `synchronize`, no migrations (`src/common/database/database.module.ts`). See [database-overview](../database/database-overview.md).

## Not integrated

No HTTP clients, no Keycloak calls, no Redis, no S3, no notification service. **Images:** `POST /attendance` sets `attendanceDto.image = image?.filename` from `@UploadedFile()`, but no `FileInterceptor` is configured anywhere, so `image` is always `undefined`. This **overwrites any `image` value sent in the body**, so the single-mark endpoint can never store an image name. The bulk endpoints do store the `image` string from each body item **[Confirmed — `attendance.controller.ts:69,79`; no `FileInterceptor` in `src/`]**.
