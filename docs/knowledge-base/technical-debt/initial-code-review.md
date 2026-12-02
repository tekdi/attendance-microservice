# Initial code review

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Summary of the first-pass review: strengths, main risks and next investigations. Evidence is in the technical debt register.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Scope and method

Static review of `src/`, configuration, CI/CD and infrastructure at commit `dcf1d0d`; endpoints, DTOs and entities extracted with the TypeScript compiler API; flows traced manually. `npm ci`, `nest build` and the unit tests were run in an isolated environment; nothing was run against a database or any shared environment.

## Strengths [Confirmed]

- **Small and focused:** one domain, two tables, no outbound HTTP, no raw SQL (so no SQL-injection surface from string building).
- **V2 cohort sync is well designed for performance:** one query for all users' rows of the day and batched saves (`batchSyncCohortAttendanceFromEvents`), with **real unit tests** for the rule.
- **Bulk delete is tenant-scoped and batched** (one select, one delete).
- **Good Docker build:** multi-stage, production dependencies only.
- **Clear DTO validation on the marking endpoints:** UUIDs, date format, real calendar dates, no future dates, enum statuses.

## Main risks

| Category | Findings | IDs |
|---|---|---|
| Security | No authentication or authorization; unverified token decode; unauthenticated role-permission endpoints | TD-ATT-01, TD-ATT-11 |
| Correctness | Failed updates reported as success; image dropped; hard-coded IST | TD-ATT-02, TD-ATT-16, TD-ATT-17 |
| Data integrity | Upsert ignores tenant; client-settable IDs; no unique constraint; delete without re-sync | TD-ATT-03, TD-ATT-04, TD-ATT-06, TD-ATT-08 |
| Business rules | Cross-cohort events in V2 sync (to confirm) | TD-ATT-07 |
| Performance | Search loads all rows | TD-ATT-05 |
| Integration | Silent event loss; shared default topic, compaction | TD-ATT-09, TD-ATT-10 |
| Quality | Real tests do not run under `npm test`; no CI gate | TD-ATT-12 |
| Operations | No health endpoint, probes, limits; log files in container | TD-ATT-13, TD-ATT-14, TD-ATT-21 |
| Hygiene | Validation gaps, dependencies, dead code, schema outside Git, response shapes | TD-ATT-15, 18, 19, 20, 22 |

## Recommended next steps

1. **Q-ATT-01** (gateway authentication) — decides how urgent TD-ATT-01 is.
2. **Fix TD-ATT-02** — a one-line change with a large effect on data trust.
3. **Fix the Jest mapping (TD-ATT-12)** so the existing tests run, then add a CI test step.
4. **Check production for duplicates and cross-tenant rows** (read-only queries in the troubleshooting guide).
5. **Confirm the V2 rule for multi-cohort users (Q-ATT-03).**

## Comparison with user-microservice

Both services share the same patterns: no enforced authorization, an unregistered `PermissionMiddleware`, the same `RolePermission` table, the same `user-topic` default and unused `KAFKA_HOST`. A shared fix (a common auth guard and permission module) would address both.
