# Workflow: attendance search and facets

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** How POST /api/v1/attendance/list filters, sorts, paginates and computes per-value attendance percentages.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Entry point

`POST /api/v1/attendance/list` → `searchAttendance()` (`attendance.service.ts:29-221`). Requires `tenantid` and a decodable Bearer token; the token's user is **not** used to restrict results **[Confirmed]**.

Request (`AttendanceSearchDto`): `limit` (number, default 20, no maximum), `page`, `filters`, `facets` (array of column names), `sort` (`[column, "asc"|"desc"]`).

## Mode 1 — list (no facets)

1. `WHERE tenantId = <header>` plus each filter:
   - a filter key that is an entity column → equality, or `IN (...)` if the value is an array;
   - `attendanceDate` → `IN (value, NULL)` (`:63`) — the `NULL` never matches in SQL, so in practice this is equality **[Inferred]**;
   - `fromDate` + `toDate` (both required) → `attendanceDate BETWEEN` (`:68-73`);
   - any other key, or only one of `fromDate`/`toDate` → **400** "Please Enter Valid Key to Search".
2. Optional `sort` on any column.
3. **All matching rows are loaded** (`repository.find` without `take`/`skip`, `:116-119`), then the requested page is cut out in memory with `slice` (`:120-123`) **[Confirmed]**.
4. Response: `data.attendanceList` — the page only; **no total count** is returned.

## Mode 2 — facets

For each facet column (must be an entity column, e.g. `userId`, `contextId`, `attendanceDate`):

```text
data.result.<facet>.<value> = {
  "<status>": <count>, "<status>_percentage": "<nn.nn>", ...
}
```

Example meaning: facet `userId` gives, per user, how many days they were `present` / `absent` / `on-leave` and the percentage of each within the filtered set (`facetedSearch`, `:237-334`). Percentages are strings rounded to 2 decimals; zero percentages are removed from the output **[Confirmed]**.

With facets, `sort` must be `<status>_percentage` (e.g. `present_percentage`, `absent_percentage`, or any status present in the data) and orders the facet values; otherwise 400 (`:305-316`). Facets ignore `limit` and `page` and always process **every** matching row **[Confirmed]**.

## Observations

- Memory and response time grow with the number of matching rows, not with `limit` (TD-ATT-05).
- The page has no total count, so clients cannot build page controls without another request **[Inferred]**.
- Filtering is limited to the tenant in the header; any caller can query any tenant (see [authentication-authorization](../architecture/authentication-authorization.md)).
