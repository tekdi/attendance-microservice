# Glossary

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Terms used in the attendance-microservice code and these documents.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Term | Meaning in this codebase | Evidence |
|---|---|---|
| **Attendance row** | One mark for one user, one context, one date | `attendance.entity.ts` |
| **attendance (status)** | `present`, `absent` or `on-leave` | `attendance.dto.ts:11-15` |
| **Context** | What the attendance is for; code treats `cohort` and `event` specially (case-insensitive) | `attendance.service.ts:1117-1124` |
| **contextId** | ID of the cohort or event (meaning depends on `context`) | entity |
| **Cohort** | A class or batch, owned by user-microservice | V2 `cohortId` |
| **Event** | A session within a day for a cohort; owner unknown | V2 logic |
| **Cohort–event sync** | V2 rule: a user's cohort row for the day becomes `present` if any of their event rows that day is `present`, otherwise `absent` | `attendance.service.ts:1081-1231` |
| **Scope** | Who the mark is for: `Learner` (default, marked by a teacher) or `self` | `attendance.dto.ts:17-20` |
| **Upsert** | Update the row for user + context + date if it exists, otherwise create it | `attendance.service.ts:652-686` |
| **Facet** | A column used to group search results with counts and percentages per status | `attendance.service.ts:237-334` |
| **tenantid** | Header carrying the tenant (program) UUID | controller |
| **V1 / V2** | `bulkAttendance` (no sync) / `bulkAttendanceV2` (with cohort sync) | controller |
| **Role permission** | Path-based permission record for the unused `PermissionMiddleware` | `rolePermissionMapping.ts` |
