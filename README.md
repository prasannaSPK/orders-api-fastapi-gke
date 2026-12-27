# Orders API: FastAPI, PostgreSQL, Docker and GKE

A learning project: a REST API that creates and fetches orders, taken from my laptop to Google Kubernetes Engine.

## APP Hosted on GKE
<img width="3222" height="1942" alt="image" src="https://github.com/user-attachments/assets/5a675cd3-b392-496d-a2c2-dc70f52af33e" />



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

## proof we are on GKE ::
<img width="2124" height="1068" alt="image" src="https://github.com/user-attachments/assets/c31e0727-a4da-429c-b740-e3ebc1b35442" />

<img width="3360" height="1728" alt="image" src="https://github.com/user-attachments/assets/f93725e5-5ef0-49f8-be13-4f94bb7feaf9" />

<img width="3360" height="2100" alt="image" src="https://github.com/user-attachments/assets/a2b6f1c6-c5bc-4bf5-a8d5-2b301d062484" />

<img width="1662" height="2082" alt="image" src="https://github.com/user-attachments/assets/65474cf2-7c2e-4d6b-a19a-5fec762b1679" />

<img width="3360" height="1458" alt="image" src="https://github.com/user-attachments/assets/a3253671-fb59-4227-bfbb-69d5a874004f" />

<img width="2608" height="212" alt="image" src="https://github.com/user-attachments/assets/b421d83b-126d-48b6-bd3d-44442cb91b74" />



##list of GCP commands used 

# Install (Mac)
brew install --cask gcloud-cli
gcloud --version

# Sign in and select the project
gcloud auth login
gcloud projects list
gcloud config set project project-0e437bf2-73f1-430c-b6a
gcloud config get-value project
gcloud config list
PROJECT=$(gcloud config get-value project)
gcloud billing projects describe $PROJECT

# Enable services
gcloud services enable artifactregistry.googleapis.com container.googleapis.com

# Artifact Registry
gcloud artifacts repositories create apps --repository-format=docker --location=us-central1
gcloud auth configure-docker us-central1-docker.pkg.dev
gcloud artifacts docker images list us-central1-docker.pkg.dev/$PROJECT/apps --include-tags

# GKE
gcloud components install gke-gcloud-auth-plugin
gcloud container clusters create-auto lab --region=us-central1
gcloud container clusters list
gcloud container clusters get-credentials lab --region=us-central1
gcloud container clusters delete lab --region=us-central1

# Fix: let the cluster read images (only if you got 403)
NUMBER=$(gcloud projects describe $PROJECT --format='value(projectNumber)')
gcloud projects add-iam-policy-binding $PROJECT \
  --member=serviceAccount:$NUMBER-compute@developer.gserviceaccount.com \
  --role=roles/artifactregistry.reader










