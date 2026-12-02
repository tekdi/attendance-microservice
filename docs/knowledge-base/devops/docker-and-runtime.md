# Docker and runtime infrastructure

> **Repository:** `tekdi/attendance-microservice` · **Branch:** `main` · **Commit:** `dcf1d0d` · **Documented:** 2026-12-02
>
> **Purpose:** Runtime configuration from the Dockerfile and Kubernetes manifest.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Kubernetes (`manifest/attendance-service.yaml`) [Confirmed]

| Item | Value |
|---|---|
| Deployment / label | `attendancemanagement` / `app: attendancemanagement` |
| Replicas | 1 |
| Container | `attendance-service`, image `${ECR_REPOSITORY}:${IMAGE_TAG}`, `imagePullPolicy: Always`, port 3000 |
| Configuration | `envFrom.secretRef: attendance-service-config` |
| Service | `ClusterIP` `attendancemanagement` port 3000 (internal to the cluster) |
| Probes | **None** — and the app has no health endpoint |
| Resources | **None** (`resources: {}`) |
| Log shipping | No sidecar (user-microservice has a Fluent Bit sidecar); logs reach CloudWatch only if the cluster collects stdout **[Needs confirmation]** |

## In-container files

Winston writes `error.log` and `combined.log` to the container's working directory (`/app`) with no rotation or size limit (`logger.service.ts:27-28`). They grow until the pod restarts and are lost on restart **[Confirmed / Inferred]**.

## Background work

| Work | Mechanism | Risk |
|---|---|---|
| Kafka publishing | Fire-and-forget after the response | Lost on crash or restart |
| Topic creation | On startup if the topic is missing (`kafka.service.ts:76-108`) | Creates a compacted topic with replication factor 1 |

No cron jobs, no queues, no caches.
