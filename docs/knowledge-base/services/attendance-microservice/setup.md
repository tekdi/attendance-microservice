# Setup — attendance-microservice

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Local setup derived from the repository files, with the parts that were verified marked.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

> **Verification status:** `npm ci`, `nest build` and the unit tests were run in an isolated environment on 2026-12-02 against commit `dcf1d0d` **[Confirmed]**. Starting the service against a database was **not** done (no database or credentials available), so steps 4–6 are **[Inferred — unverified]**.

## Prerequisites

| Tool | Version | Evidence |
|---|---|---|
| Node.js | 22 (Docker image `node:22.23.4-alpine`); not pinned in `package.json` | `Dockerfile` |
| npm | Comes with Node 22; `package-lock.json` present | — |
| PostgreSQL | Not specified | — |
| Kafka | Optional | `KAFKA_ENABLED` |

## Steps

1. Clone and check out `main`:
   ```bash
   git clone https://github.com/tekdi/attendance-microservice.git
   cd attendance-microservice
   ```
2. Install: `npm ci` **[Confirmed — succeeds]**
3. Build: `npm run build` **[Confirmed — succeeds]**
4. Create `.env` with the `POSTGRES_*` variables ([configuration.md](configuration.md)).
5. Create the schema. The repository has **no migrations**, so ask the team for a schema-only dump of a non-production database **[Needs confirmation]**.
6. Run `npm run start:dev`, then open `http://localhost:3000/api-docs`.

## Commands

| Command | Notes |
|---|---|
| `npm run build` | `nest build` |
| `npm run start:dev` / `start:debug` | Watch mode / with inspector |
| `npm run start:prod` | `node dist/main` |
| `npm test` | **Fails one of two suites** — see below |
| `npm run test:e2e` | Runs the untouched Nest starter test; needs a database because it boots `AppModule` **[Inferred]** |
| `npm run lint` | ESLint **with `--fix`** (modifies files) |

### Running the unit tests

`npm test` currently reports **1 failed, 1 passed**: `attendance.bulk-v2.spec.ts` cannot load because Jest cannot resolve imports that start with `src/` (no `moduleNameMapper` in the Jest config in `package.json`). With the mapping supplied on the command line, all 5 tests pass **[Confirmed]**:

```bash
npx jest --moduleNameMapper='{"^src/(.*)$":"<rootDir>/$1"}'
```

## Docker

```bash
docker build -t attendance-microservice .
docker run --env-file .env -p 3000:3000 attendance-microservice
```

Multi-stage build; the runtime stage installs production dependencies only and runs `node dist/main.js` **[Confirmed]**.
