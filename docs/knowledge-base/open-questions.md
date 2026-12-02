# Open questions for the project team

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Everything this review could not answer from the attendance-microservice code, with the documents each answer affects.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| # | Question | Why it matters | Affects |
|---|---|---|---|
| Q-ATT-01 | Does the gateway (interface layer) verify tokens and enforce roles for attendance routes? Can the service be reached without it (the Kubernetes Service is ClusterIP)? | The service itself has no authentication | [authentication-authorization](architecture/authentication-authorization.md), TD-ATT-01 |
| Q-ATT-02 | Is the `role-permission` module needed in this service, or is permission management owned by user-microservice? Do both services share the `RolePermission` table / database? | Duplicate, broken, unauthenticated endpoints | [role-permission](business-logic/role-permission.md), TD-ATT-11 |
| Q-ATT-03 | For users in several cohorts, should V2 sync count only events belonging to the given cohort? | Cohort attendance may be marked present wrongly | [bulk-attendance-and-cohort-sync](business-logic/bulk-attendance-and-cohort-sync.md), TD-ATT-07 |
| Q-ATT-04 | Which clients still call V1 `bulkAttendance`? Should it be retired in favour of V2? | V1 skips cohort sync | [bulk-attendance-and-cohort-sync](business-logic/bulk-attendance-and-cohort-sync.md) |
| Q-ATT-05 | Can the same user and context (cohort/event) IDs appear under two tenants? | Decides the impact of the tenant-less upsert | TD-ATT-03 |
| Q-ATT-06 | Can we get a schema-only dump? Is there a unique index on `(tenantId, userId, contextId, attendanceDate)`? How is the schema changed? | Duplicates, indexes, migrations | [database-overview](database/database-overview.md), TD-ATT-06, TD-ATT-19 |
| Q-ATT-07 | Which environment does the push-to-`main` SSH deploy target (file says "pratham-dev", job says "QA")? What does `deloy.sh` do? | Release safety | [build-and-deployment](devops/build-and-deployment.md) |
| Q-ATT-08 | What is `KAFKA_TOPIC` in each environment, who consumes `ATTENDANCE_*` events, and who created the topic? | Shared topic and compaction | [integration-overview](architecture/integration-overview.md), TD-ATT-10 |
| Q-ATT-09 | Which service owns events (`context = event`)? | Domain model | [system-overview](architecture/system-overview.md) |
| Q-ATT-10 | Is `half-day` a planned attendance status (it appears in a validation message)? Are there rules for which statuses learners vs teachers may use (a code comment suggests so)? | Business rules | `attendance.dto.ts:9-10, 169` |
| Q-ATT-11 | Should deleting event attendance re-sync the cohort row? Is hard delete required? | Data consistency | [bulk-delete](business-logic/bulk-delete.md), TD-ATT-08 |
| Q-ATT-12 | Is there a limit on how far back attendance may be marked (backdating is currently unlimited)? | Business rule | [mark-attendance](business-logic/mark-attendance.md) |
| Q-ATT-13 | Are `session`, `syncTime` and `metaData` used by an offline app? What values do they hold? | Field meaning | [data-dictionary](database/data-dictionary.md) |
| Q-ATT-14 | Logs, dashboards, on-call contacts, backup and restore for this service | Runbook completeness | [incident-runbook](production-support/incident-runbook.md) |
