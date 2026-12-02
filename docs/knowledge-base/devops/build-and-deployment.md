# Build and deployment

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** How the attendance-microservice is built and deployed, from the CI/CD and infrastructure files in the repository.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Pipelines [Confirmed]

| Workflow | Trigger | What it does | File |
|---|---|---|---|
| "QA Attendance Service Deployment" | Push to `main` | SSH to the host in `HOST_NAME_DEV`, `cd` to `TARGET_DIR_DEV`, run `./deloy.sh` | `.github/workflows/pratham-dev-deployment.yaml` |
| "Tag-based Build Image" | Tag `v*` or manual (`environment`, `tag`) | `docker build` and push to AWS ECR (`ECR_REPOSITORY:<tag>`) | `.github/workflows/build.yaml` |
| "Attendance-TAG-BASED-DEPLOYMENT" | Manual (`environment`, `tag`) | Decode secret `ENV_FILE_CONTENT` into `manifest/configmap.yaml`, `envsubst` the image tag, `kubectl apply` to `microservices` (prod) or `microservices-qa`, `rollout restart`, `rollout status` | `.github/workflows/qa-prod-deployment.yaml` |

```mermaid
flowchart LR
    P[Push to main] --> DEV["SSH to dev/QA host\n./deloy.sh"]
    T[Tag v* or manual] --> B[Docker build] --> ECR[(AWS ECR)]
    M["Manual: env + tag"] --> K["kubectl apply\nmicroservices / microservices-qa"]
    ECR --> K
```

## Observations

- **No quality gate [Confirmed]:** no workflow runs build, lint or tests before deploying; `main` deploys on every push.
- **Naming [Confirmed]:** the push workflow's file is `pratham-dev-deployment.yaml` but its display name says "QA". Which environment the SSH host is → **[Needs confirmation]** (Q-ATT-07).
- **`./deloy.sh` [Confirmed]:** spelled without the "p"; the script lives on the server, not in the repo. What it does (git pull, docker build, restart?) → **[Needs confirmation]**.
- **Secrets file kind [Needs confirmation]:** the workflow writes decoded secret content to `manifest/configmap.yaml`, while the Deployment reads `secretRef: attendance-service-config`. If the decoded file is a `ConfigMap`, credentials would be stored unencrypted.
- `build.yaml` uses `actions/checkout@v2`; the others use v3/v4.
- No image scanning, no SBOM.

## Docker image [Confirmed]

Multi-stage `Dockerfile`: build stage `node:22.23.4-alpine` runs `npm ci` and `npm run build`; runtime stage installs production dependencies only (`npm ci --only=production`) and runs `node dist/main.js` on port 3000. Good practice compared with user-microservice. Gaps: runs as root (no `USER`), no `.dockerignore` in the repository, `--only=production` is a deprecated npm flag (`--omit=dev` is current).

## Release and versioning

Image tag = Git tag or manual input; `package.json` version `0.0.1` unused; no changelog.
