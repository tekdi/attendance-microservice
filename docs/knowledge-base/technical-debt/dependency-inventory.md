# Dependency inventory

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Direct dependencies, their use in code, and npm audit results against the committed lock file.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Method

Versions from `package.json`; use = imports found in `src/`; advisories from `npm audit --package-lock-only --omit=dev` on 2026-12-02 at commit `dcf1d0d`. Advisories are not proof of exploitability **[Confirmed run / Inferred relevance]**.

## Runtime dependencies

| Package | Declared | Used | Notes |
|---|---|---|---|
| `@nestjs/common`, `core`, `platform-express` | ^10.0.0 (resolved core 10.4.17) | Yes | NestJS 11 is current; `@nestjs/core` moderate advisory |
| `@nestjs/config` | ^3.2.2 | Yes | |
| `@nestjs/typeorm`, `typeorm` | ^10.0.2, ^0.3.20 | Yes | typeorm high/moderate advisories |
| `pg` | ^8.11.3 | Yes (driver) | |
| `@nestjs/swagger` | ^7.3.1 | Yes | transitive `js-yaml`, `lodash` advisories |
| `kafkajs` | ^2.2.4 | Yes | Upstream maintenance status **[Needs confirmation]** |
| `class-validator`, `class-transformer` | ^0.14.1, ^0.5.1 | Yes | transitive `validator` advisories |
| `date-fns` | ^3.6.0 | Yes | |
| `jwt-decode` | ^4.0.0 | Yes | Decodes without verifying (TD-ATT-01) |
| `winston` | ^3.13.0 | Yes | |
| `axios` | ^1.6.8 | Only in the unused Axios helper | high/moderate advisories in resolved version |
| `reflect-metadata`, `rxjs` | | Framework | |
| `@nestjs/cache-manager`, `cache-manager-memory-store` | | **No** (cache commented out) | remove or use |
| `@nestjs/passport`, `passport-jwt` | | **No** | needed if a guard is added |
| `in-memory-faceted-search` | ^1.0.1 | **No** | faceting is hand-written |
| `moment` | ^2.30.1 | **No** | moderate advisory |
| `uuid` | **not declared** | **Yes** (`src/common/utils/response.ts:1`) | Resolves only as a transitive dependency (9.0.1) — would break if a parent stops depending on it |

Dev dependency of note: `@appland/appmap-agent-js` (recording agent; check whether it is still used).

## Audit summary (production dependencies)

| Severity | Count |
|---|---|
| Critical | 4 (`cross-spawn`, `form-data`, `proxy-addr`, `sha.js` — transitive) |
| High | 16 |
| Moderate | 10 |
| Low | 1 |
| **Total** | **31** |

Direct dependencies flagged: `@nestjs/cache-manager`, `@nestjs/common`, `@nestjs/config`, `@nestjs/core`, `@nestjs/platform-express`, `@nestjs/swagger`, `@nestjs/typeorm`, `axios`, `moment`, `typeorm`. Removing the unused packages and upgrading NestJS/TypeORM would clear most of them. Re-run `npm audit` before acting.
