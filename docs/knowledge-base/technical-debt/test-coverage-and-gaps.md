# Test coverage and gaps

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Existing automated tests, what they cover, whether they run, and the highest-value gaps.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Existing tests (run on 2026-12-02) [Confirmed]

| File | Tests | Covers | Runs with `npm test`? |
|---|---|---|---|
| `src/modules/attendance/attendance.bulk-v2.spec.ts` | 4 | V2 cohort sync: any present event → cohort present; correcting the only present event → absent; another present event keeps present; event without `cohortId` saves nothing. Uses an in-memory fake repository | **No** — fails to load: `Cannot find module 'src/common/utils/date.validator'` |
| `src/common/logger/logger.service.spec.ts` | 1 | Service is defined | Yes |
| `test/app.e2e-spec.ts` | 1 | Nest starter: `GET /` returns "Hello World!" — boots `AppModule`, so needs a database | Not run |

With `npx jest --moduleNameMapper='{"^src/(.*)$":"<rootDir>/$1"}'`, **both unit suites pass (5/5)**. The fix is to add that mapping to the `jest` block of `package.json`.

`nest build` also succeeds.

## Gaps (recommended order)

| Priority | Area | Why | Suggested tests |
|---|---|---|---|
| 1 | Upsert error handling | TD-ATT-02 false success | Repository `save` throws → endpoint returns 500, no "updated" event |
| 2 | Tenant isolation | TD-ATT-03 | Same user/context/date in two tenants → each tenant updates only its own row |
| 3 | Authentication | TD-ATT-01 (after a guard is added) | Unsigned or expired token → 401 |
| 4 | Search pagination | TD-ATT-05 | `limit`/`page` return correct slices with a total; facet percentages |
| 5 | Bulk delete | Data loss path | Tenant scoping; `contextId` vs `contextIds`; not-found reporting |
| 6 | Date rule | IST boundary | Dates around midnight IST |
| 7 | Kafka payloads | Consumer contract | Snapshot of each `eventType` payload |
