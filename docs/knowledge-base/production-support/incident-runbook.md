# Incident runbook

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** First response for attendance-microservice incidents. Contacts and SLAs must be added by the team.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## 1. Triage

1. **Scope:** marking, listing, deleting, or events only?
2. **Pods:** `kubectl get pods -n microservices -l app=attendancemanagement` (prod) or `-n microservices-qa`; `kubectl logs <pod>`.
3. **Recent deploys:** last run of `Attendance-TAG-BASED-DEPLOYMENT` (tag) and recent pushes to `main` (dev).
4. **Dependencies:** PostgreSQL, Kafka.

## 2. Common incidents

| Incident | Action | Rollback |
|---|---|---|
| Bad release | Re-run the manual EKS deploy with the previous tag | Previous image tag |
| Database outage | Service cannot work; no cache | — |
| Kafka outage | API keeps working; **events are lost silently**. Record the time window so consumers can be reconciled | Manual re-publish **[Needs confirmation]** |
| Wrong marks reported as saved (TD-ATT-02) | Collect request times and users; verify rows read-only; ask users to re-submit after the database issue is resolved | — |
| Data written to the wrong tenant (TD-ATT-03) | Identify affected rows read-only; correction needs the owner's approval | — |

## 3. Do not

- Call `DELETE /attendance/bulkDelete` to "fix" data — it is a permanent delete and does not re-sync cohort rows.
- Call `DELETE /role-permission/delete` with a partial body — it deletes every matching row.
- Leave `KAFKA_ENABLED` off in production to "stop errors" — consumers would silently stop receiving events.

## 4. To be completed by the team [Needs confirmation]

On-call contacts, escalation, SLAs, dashboards, log locations, backup and restore procedure.
