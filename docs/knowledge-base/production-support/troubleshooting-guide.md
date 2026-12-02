# Production troubleshooting guide

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Safe, read-only diagnosis steps for common symptoms, mapped to the code.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

> Diagnosis only. Do not call write or delete endpoints in production without the owner's approval. Steps are derived from code and are **[Inferred — not validated in production]**.

| Symptom | Possible causes | Safe checks |
|---|---|---|
| All requests fail with 500 | Database unreachable | Pod logs; there is no health endpoint, so check DB connectivity from the pod |
| Pod running but not serving | Hung process; no probes, so Kubernetes will not restart it | `kubectl logs`, `kubectl describe pod` |
| Teacher sees "updated successfully" but the mark did not change | TD-ATT-02: database error returned as success | Pod logs around the request time; compare the row in the database (read-only) |
| A user's mark appears in the wrong tenant, or `tenantId` changed | TD-ATT-03: upsert lookup ignores tenant | Read-only query for that `userId`, `contextId`, `attendanceDate` across tenants |
| Duplicate rows for the same user, context and day | No unique constraint; concurrent submissions (double-tap, offline sync) | Read-only `GROUP BY userId, contextId, attendanceDate HAVING count(*) > 1` |
| Cohort attendance does not match event attendance | V2 sync failed (`Error in batch cohort sync`), V1 used instead of V2, event rows deleted later, or events from another cohort counted | Logs; which endpoint the client calls |
| Downstream reports miss changes | `KAFKA_ENABLED` off, wrong `KAFKA_TOPIC`, or broker errors (swallowed) | Startup logs `Kafka is disabled` / `Failed to initialize Kafka`; topic contents |
| `/list` slow or memory spikes | Search loads all matching rows (TD-ATT-05) | Request filters; narrow by `contextId` and date range |
| Pod storage grows | `combined.log` / `error.log` inside the container | `kubectl exec ... ls -la /app` |
| 400 "Attendance date must not be after today" around midnight | IST-based rule (+5:30) vs the client's local date | Client timezone |
