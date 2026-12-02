# Configuration — attendance-microservice

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Every environment variable the code reads. Names only — never values.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Extracted by searching `src/` for `process.env.*` and `configService.get(...)` **[Confirmed]**. There is no `.env.example`, no config validation, and `.env` is git-ignored. In Kubernetes all variables come from secret `attendance-service-config` (`manifest/attendance-service.yaml`).

| Variable | Purpose | Required | Default | Used in |
|---|---|---|---|---|
| `POSTGRES_HOST` | Database host | Yes | — | `src/common/database/database.module.ts:11` |
| `POSTGRES_PORT` | Database port | Yes | — | `database.module.ts:12` |
| `POSTGRES_DATABASE` | Database name | Yes | — | `database.module.ts:13` |
| `POSTGRES_USERNAME` | Database user | Yes | — | `database.module.ts:14` |
| `POSTGRES_PASSWORD` | Database password (secret) | Yes | — | `database.module.ts:15` |
| `KAFKA_ENABLED` | `true` turns on event publishing | No | off | `src/kafka/kafka.config.ts:3` |
| `KAFKA_BROKERS` | Comma-separated broker list | When Kafka is on | `localhost:9092` | `src/kafka/kafka.service.ts:16` |
| `KAFKA_CLIENT_ID` | Kafka client ID | No | `attendance-service` | `kafka.service.ts:17` |
| `KAFKA_TOPIC` | Topic for attendance events | Should be set | `user-topic` | `kafka.service.ts:78, 175` |
| `KAFKA_HOST` | Read into config but **never used** | No | `localhost:9092` | `kafka.config.ts:4` |

## Hard-coded values

| Value | Location |
|---|---|
| Port `3000`, prefix `api/v1`, Swagger path `api-docs` | `src/main.ts` |
| IST offset `+5.5` hours for the "not after today" rule | `src/modules/attendance/dto/attendance.dto.ts:25` |
| Default search `limit` 20 | `attendance.service.ts:38-40` |
| Kafka topic settings: 3 partitions, replication 1, `cleanup.policy=compact` | `kafka.service.ts:85-98` |
| Log files `error.log`, `combined.log` | `src/common/logger/logger.service.ts:27-28` |

## Safe local configuration

Create a local `.env` with your own local PostgreSQL values and leave `KAFKA_ENABLED` unset. Shared-environment values come from the team's secret store (Kubernetes secret `attendance-service-config`, GitHub environment secrets) and must never be copied into documentation or Postman.
