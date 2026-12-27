# orders-api-fastapi-gke
This learning project takes a small Orders API from a laptop to the cloud. It is built with FastAPI, stores data in PostgreSQL and runs on Docker, a local kind cluster and Google Kubernetes Engine. It covers health checks, rolling updates, scaling, database replication and troubleshooting.


# Orders API: FastAPI, PostgreSQL, Docker and GKE

A learning project: a REST API that creates and fetches orders, taken from my laptop to Google Kubernetes Engine.

## Tech stack
Python, FastAPI, PostgreSQL, Docker, Docker Compose, Kubernetes (kind and GKE), CloudNativePG, Google Artifact Registry

## What I did
- Built the API with input validation and a `/health` endpoint
- Containerized it and ran it with PostgreSQL using Docker Compose
- Deployed it to a local `kind` cluster, then to GKE Autopilot
- Ran 3 API replicas with health checks and resource limits
- Ran PostgreSQL with 1 primary and 2 replicas

## Files
| File | Purpose |
|---|---|
| `main_db.py` | API code |
| `Dockerfile` | Builds the image |
| `compose.yaml` | Runs the app locally |
| `api.yaml`, `api-gke.yaml` | Kubernetes setup (local and GKE) |
| `pg.yaml` | Database cluster (needs the CloudNativePG operator) |

## Run locally
```bash
docker compose up --build -d
```
Open http://localhost:8000/docs, and stop with `docker compose down`.

## Problems I solved
- `ImagePullBackOff`: GKE couldn't download the image until the registry setup was fixed
- Pods restarting: the image lacked `/health`, so I added it and pushed a new tag

## Next steps
CI/CD with GitHub Actions
