# ER diagram

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Tables of the attendance-microservice and the external identifiers they reference.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

The two tables have **no relationship to each other**. External identifiers are shown as dotted references to systems outside this database; none is a declared foreign key **[Confirmed]**.

```mermaid
erDiagram
    Attendance {
        uuid attendanceId PK
        varchar tenantId "tenant (user-microservice)"
        varchar userId "user (user-microservice)"
        date attendanceDate
        varchar attendance "present | absent | on-leave"
        varchar context "cohort | event | other"
        varchar contextId "cohort or event id"
        varchar scope "Learner | self"
        numeric latitude
        numeric longitude
        varchar image
        jsonb metaData
        varchar session
        varchar syncTime
        varchar remark
        varchar createdBy
        varchar updatedBy
        timestamptz createdAt
        timestamptz updatedAt
    }
    RolePermission {
        uuid rolePermissionId PK
        varchar roleTitle
        varchar module
        varchar requestType
        varchar apiPath
        uuid createdBy
        uuid updatedBy
        timestamptz createdAt
        timestamptz updatedAt
    }
```

## Logical relationships (application level) [Inferred]

```mermaid
flowchart LR
    T["Tenant\n(user-microservice)"] -.->|tenantId| A["Attendance row"]
    U["User\n(user-microservice)"] -.->|userId| A
    C["Cohort\n(user-microservice)"] -.->|"contextId when context = cohort"| A
    E["Event\n(owner unknown)"] -.->|"contextId when context = event"| A
```

`contextId` is **polymorphic**: its meaning depends on `context`. In V2 bulk marking, one event-context request can also create or update a cohort-context row for the same user and day (see [bulk-attendance-and-cohort-sync](../business-logic/bulk-attendance-and-cohort-sync.md)).
