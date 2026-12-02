# API reference — app

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Endpoint reference for the `app` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are not documented beyond the envelope unless confirmed in code; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `GET /api/v1`

- **Handler:** `AppController.getHello()` — [`src/app.controller.ts:8`](https://github.com/tekdi/attendance-microservice/blob/dcf1d0d/src/app.controller.ts#L8)
- **Authentication in this service:** none — no guard is applied **[Confirmed]**. No token is read at all.
- **Validation pipe:** n/a
- **Delegates to:** `appService.getHello()`
- **Response body:** standard envelope; payload shape needs verification against a running environment.

