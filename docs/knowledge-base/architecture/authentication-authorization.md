# Authentication and authorization

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Every authentication and authorization mechanism in the attendance-microservice and what it actually protects.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Summary [Confirmed]

| Mechanism | What it does | Applied to |
|---|---|---|
| Authentication guard | — none exists in `src/` (no `UseGuards`, no Passport strategy; `passport-jwt` is installed but unused) | Nothing |
| `@GetUserId` | Reads `Authorization: Bearer <jwt>`, **decodes** it with `jwt-decode`, returns `sub`. Missing header, malformed token or missing `sub` → 401. **The signature and expiry are not checked** | All 5 attendance endpoints |
| `tenantid` header | Required by the 5 attendance endpoints (400 if absent); not checked against the caller | All 5 attendance endpoints |
| `PermissionMiddleware` | Would read the `user_roles` claim (base64-decoded, unverified) and look up `RolePermission` by role and path pattern | **Nothing — never registered** |
| Role-permission endpoints | — no token required at all | 4 endpoints |

## What this means in practice [Inferred from code]

- Anyone who can reach the service can send a self-made token string with any `sub` and mark, overwrite, search or delete attendance for **any tenant** by changing the `tenantid` header.
- `createdBy` / `updatedBy` record whatever `sub` the caller puts in the token, so the audit trail can be forged.
- The role-permission table can be created, updated and deleted without any token.
- `scope = self` (learner self-attendance) is not tied to the caller: nothing checks that the `userId` in the body equals the token's `sub`.

## Possible compensating control [Needs confirmation]

`src/constant/routeConfig.js` maps 5 gateway routes (`/interface/v1/...`) to this service, which suggests requests normally pass through an interface/gateway layer. If that layer verifies tokens and enforces privileges, and the service is not reachable otherwise (the Kubernetes Service is `ClusterIP`, which is internal), the practical risk is lower. This is the same open question as Q1 for user-microservice.

## Flow as implemented

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as attendance-microservice
    participant DB as PostgreSQL
    C->>A: POST /api/v1/attendance (Authorization: Bearer token, tenantid)
    A->>A: jwtDecode(token).sub, no signature check
    A->>A: tenantid present? else 400
    A->>DB: find / save Attendance
    A-->>C: 200 / 201 envelope
```
