# System overview

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Where the attendance-microservice sits in the Pratham / Shiksha platform, based on this repository.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## What it is

A small, single-purpose service: it stores **one attendance mark per user, per context, per day**, and answers questions about those marks **[Confirmed]**. A *context* is what the attendance is for — in code, a **cohort** (class or batch) or an **event** (a session within the day). Each row records who marked it (`createdBy`/`updatedBy`), optional location (`latitude`, `longitude`), an optional image name, free-form `metaData`, `session` and `syncTime` (both free text — likely used by offline-capable apps **[Inferred]**).

## Context diagram

```mermaid
flowchart TB
    T(["Teacher / facilitator"])
    L(["Learner (self attendance)"])
    subgraph Platform["Pratham / Shiksha platform"]
        APP["Frontend apps"]
        GW["Gateway [Inferred]"]
        ATT["attendance-microservice"]
        UMS["user-microservice"]
        OTH["Reporting / other consumers\n[Needs confirmation]"]
    end
    DB[("PostgreSQL")]
    K[["Kafka"]]
    T --> APP
    L --> APP
    APP --> GW --> ATT
    APP --> UMS
    ATT --> DB
    ATT --> K --> OTH
```

## Key facts

| Topic | Fact | Evidence |
|---|---|---|
| Who marks | `scope` is `Learner` (default; teacher marking students) or `self` | `attendance.dto.ts:17-20`, `attendance.controller.ts:80` **[Confirmed]** |
| One row per day | Upsert key is user + context + date (application-level, no unique constraint) | `attendance.service.ts:223-235` **[Confirmed]** |
| Future dates | Rejected: date must not be after "today" in IST (+5:30 hard-coded) | `attendance.dto.ts:23-31` **[Confirmed]** |
| Past dates | Accepted with no limit (backdated marking allowed) | No lower bound in DTOs **[Confirmed]** |
| Multi-tenancy | `tenantid` header stored and used as a filter; not checked against the caller | controller, service **[Confirmed]** |
| Deployment | Dev server via SSH; QA/prod on AWS EKS, 1 replica | workflows, `manifest/attendance-service.yaml` **[Confirmed]** |

## Not established from this repository

- Whether a gateway authenticates requests (the service itself does not) **[Needs confirmation]**
- Which service owns events and who consumes attendance events **[Needs confirmation]**
- Whether this service shares a database with user-microservice (`RolePermission` exists in both codebases) **[Needs confirmation]**
