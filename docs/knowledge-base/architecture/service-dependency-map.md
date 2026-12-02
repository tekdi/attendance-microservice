# Service dependency map

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Which systems the attendance-microservice calls or is called by, with evidence for each edge.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Solid lines are confirmed in code; dotted lines are inferred.

```mermaid
flowchart LR
    FE["Frontend apps\n(teacher / learner)"]
    GW["Interface gateway\n(routeConfig.js)"]
    ATT["attendance-microservice\n(NestJS, port 3000)"]
    PG[("PostgreSQL\nAttendance, RolePermission")]
    KF[["Kafka\nKAFKA_TOPIC"]]
    UMS["user-microservice\n(owns users, tenants, cohorts)"]
    CON["Event consumers\n(unknown)"]

    FE -.-> GW -.-> ATT
    FE -.-> ATT
    ATT --> PG
    ATT -->|"ATTENDANCE_* events"| KF
    KF -.-> CON
    UMS -. "IDs referenced, not called" .- ATT
```

| From → To | Purpose | Evidence | Status |
|---|---|---|---|
| ATT → PostgreSQL | All persistence | `src/common/database/database.module.ts` | **[Confirmed]** |
| ATT → Kafka | Publish attendance events, fire-and-forget | `src/kafka/kafka.service.ts`, `attendance.service.ts:1233-1272` | **[Confirmed]** |
| Gateway → ATT | 5 routes mapped to `shiksha-attendance` | `src/constant/routeConfig.js` (not imported) | **[Inferred]** |
| ATT ↔ user-microservice | No runtime call. `userId`, `tenantId` and cohort `contextId` values are user-microservice IDs | Column names; V2 `cohortId` | **[Inferred]** |
| Kafka → consumers | Who reads `ATTENDANCE_*` | Not in repo | **[Needs confirmation]** |

The service makes **no outbound HTTP calls**: `src/common/middleware/axios.middleware.ts` defines an Axios helper that is never imported **[Confirmed]**.
