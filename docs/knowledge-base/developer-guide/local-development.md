# Local development guide

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Running the attendance-microservice locally, alone or alongside user-microservice.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Dependency | Needed for | Local option |
|---|---|---|
| PostgreSQL | Everything | Local Postgres or a container; schema from the team |
| Kafka | Events only | Leave `KAFKA_ENABLED` unset |
| user-microservice | Nothing at runtime | Only needed to obtain real user, tenant and cohort IDs for realistic data |
| Token | `@GetUserId` | Any JWT with a `sub` claim works locally because the signature is not verified. Use a token from your local Keycloak rather than crafting one, so local testing matches the real flow |

Port clash: both this service and user-microservice listen on **3000**. To run both locally, run one in Docker with a different host port (for example `-p 3001:3000`) **[Inferred]**.

Debugging: `npm run start:debug` (Node inspector, default port 9229). Logs go to the console and to `error.log` / `combined.log` in the working directory.

Safety: never point a local instance at a shared database; `DELETE /attendance/bulkDelete` is a hard delete.
