# OpsFusion-Platform
OpsFusion Platform is an end-to-end DevOps system that integrates CI/CD, containerization, Kubernetes orchestration, GitOps-based deployments, and observability into a unified automated workflow from development to production.

This project follows the One2N SRE Bootcamp Exercises, which take an application from local development to a production-style environment through a series of hands-on milestones.

Reference: https://one2n.io/sre-bootcamp/sre-bootcamp-exercises

---

##  Architecture diagram

<img width="1551" height="1014" alt="architecture" src="https://github.com/user-attachments/assets/5e2281bd-5853-466b-9195-e021b106e1fb" />

---

# Milestone 1 – REST API

The first milestone focuses on building a REST API for managing student records.

## Features

- Flask-based REST API
- Student CRUD operations
- Versioned API endpoints using `/api/v1`
- Health check endpoint
- SQLite database integration
- Environment-based configuration
- Application logging

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/healthcheck` | Check application health |
| POST | `/api/v1/students` | Create a student |
| GET | `/api/v1/students` | Get all students |
| GET | `/api/v1/students/<id>` | Get a student by ID |
| PUT | `/api/v1/students/<id>` | Update a student |
| DELETE | `/api/v1/students/<id>` | Delete a student |

## Local Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Sandeepkulkarni77/OpsFusion-Platform.git
cd OpsFusion-Platform
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
```

Activate the virtual environment:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r app/requirements.txt
```

### 4. Run the Application

```bash
cd app
python app.py
```

The application will be available at:

```text
http://localhost:8000
```

### 5. Verify Application Health

```bash
curl http://localhost:8000/healthcheck
```

Expected response:

```json
{
  "status": "ok"
}
```

## REST API Examples

### Create a Student

```bash
curl -X POST http://localhost:8000/api/v1/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Sandeep","email":"sandeep@example.com","age":22}'
```

### Get All Students

```bash
curl http://localhost:8000/api/v1/students
```

### Get Student by ID

```bash
curl http://localhost:8000/api/v1/students/1
```

### Update Student

```bash
curl -X PUT http://localhost:8000/api/v1/students/1 \
  -H "Content-Type: application/json" \
  -d '{"age":23}'
```

### Delete Student

```bash
curl -X DELETE http://localhost:8000/api/v1/students/1
```

---

# Milestone 2 – Containerization

The second milestone focuses on containerizing the REST API using Docker.

## What Was Implemented

- Created a Dockerfile for the Flask application
- Built a Docker image
- Ran the application inside a Docker container
- Exposed the application on port `8000`
- Verified the containerized application
- Added a Makefile for common Docker operations
- Added `.gitignore` for local and generated files

## Dockerfile

The application is packaged using a lightweight Python image.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 8000

ENV PORT=8000

CMD ["python", "app.py"]
```

## Build the Docker Image

Run the following command from the project root:

```bash
docker build -t opsfusion-api:1.0.0 .
```

## Run the Docker Container

```bash
docker run -d \
  --name opsfusion-api \
  -p 8000:8000 \
  opsfusion-api:1.0.0
```

## Verify the Container

Check whether the container is running:

```bash
docker ps
```

Test the application:

```bash
curl http://localhost:8000/healthcheck
```

Expected response:

```json
{
  "status": "ok"
}
```

## View Container Logs

```bash
docker logs opsfusion-api
```

## Stop the Container

```bash
docker stop opsfusion-api
```

## Remove the Container

```bash
docker rm opsfusion-api
```

## Makefile

The project includes a Makefile to simplify commonly used Docker commands.

### Build

```bash
make build
```

### Run

```bash
make run
```

### Stop and Remove

```bash
make stop
```

---

# Milestone 3 – PostgreSQL, Docker Compose & Database Migrations

The third milestone focuses on replacing the local SQLite database with PostgreSQL and creating a reproducible local development environment using Docker Compose and Flask-Migrate.

## What Was Implemented

- Replaced SQLite with PostgreSQL for the containerized application
- Added PostgreSQL 16 as a Docker Compose service
- Added Docker Compose for running the API and database together
- Added environment-based database configuration
- Added Flask-SQLAlchemy PostgreSQL integration
- Added Flask-Migrate and Alembic for database migrations
- Created the initial `students` table migration
- Added migration files to version control
- Updated the API Dockerfile to include migrations
- Added Makefile commands for database startup, migrations, API builds and API startup
- Verified API-to-PostgreSQL connectivity
- Verified CRUD operations against PostgreSQL
- Added a one-command workflow to start the database, run migrations and start the API

## Architecture

The application now follows this architecture:

```text
                    ┌─────────────────────┐
                    │       Client        │
                    │       curl          │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Flask REST API   │
                    │    API Container    │
                    └──────────┬──────────┘
                               │
                               │ SQL
                               ▼
                    ┌─────────────────────┐
                    │     PostgreSQL      │
                    │    DB Container     │
                    └─────────────────────┘
```

---

## Docker Compose

The application now uses two services:

```text
API
 │
 └── PostgreSQL
```

The `docker-compose.yml` defines:

- `db` — PostgreSQL 16 database
- `api` — Flask REST API

The API connects to PostgreSQL using the `DATABASE_URL` environment variable.

```yaml
services:
  db:
    image: postgres:16
    env_file:
      - .env

  api:
    build:
      context: .
      dockerfile: app/Dockerfile
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
```

---

## Environment Variables

Database credentials are stored locally in `.env` and are **not committed to Git**.

Example:

```env
POSTGRES_DB=opsfusion
POSTGRES_USER=opsfusion
POSTGRES_PASSWORD=localdevpassword
```

The `.env` file is included in `.gitignore`.

Verify that Git ignores the file:

```bash
git check-ignore -v .env
```

The password is therefore not stored directly in `docker-compose.yml` or committed to the repository.

---

# Database Migrations

Flask-Migrate and Alembic are used to manage database schema changes.

## Initialize Migrations

```bash
flask --app app.app db init
```

## Create a Migration

```bash
flask --app app.app db migrate -m "create students table"
```

## Apply Migrations

```bash
flask --app app.app db upgrade
```

The initial migration creates the `students` table.

Migration files are stored under:

```text
migrations/
├── README
├── alembic.ini
├── env.py
├── script.py.mako
└── versions/
    └── 714610d08115_create_students_table.py
```

---

# Makefile Commands

The Makefile was extended to simplify the development workflow.

## Start PostgreSQL

```bash
make db-start
```

This starts the PostgreSQL container.

## Run Database Migrations

```bash
make db-migrate
```

This runs the pending migrations against PostgreSQL.

## Build the API Image

```bash
make api-build
```

This builds the Flask API Docker image.

## Start the Complete Application

```bash
make api-run
```

The `api-run` target performs the following steps:

```text
Start PostgreSQL
      ↓
Run database migrations
      ↓
Start API
```

This provides a single command to start the complete local environment.

---

# Verify the Environment

## Check Running Containers

```bash
docker compose ps
```

Expected services:

```text
opsfusion-platform-api-1
opsfusion-platform-db-1
```

Both containers should show a running status.

---

# Verify API Health

```bash
curl http://localhost:8000/healthcheck
```

Expected response:

```json
{
  "status": "ok"
}
```

The health check executes a database query to verify that the API can communicate with PostgreSQL.

---

# Test Student Creation

Create a student:

```bash
curl -X POST http://localhost:8000/api/v1/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Sandeep","email":"sandeep@example.com","age":22}'
```

Expected response:

```json
{
  "age": 22,
  "email": "sandeep@example.com",
  "id": 1,
  "name": "Sandeep"
}
```

---

# Verify Data

Retrieve all students:

```bash
curl http://localhost:8000/api/v1/students
```

Example response:

```json
[
  {
    "age": 22,
    "email": "sandeep@example.com",
    "id": 1,
    "name": "Sandeep"
  }
]
```

This confirms that the API can successfully write to and read from PostgreSQL.

---

# Database Migration Workflow

When the database schema changes, the workflow is:

```text
Modify SQLAlchemy Model
          ↓
flask db migrate
          ↓
Migration File Created
          ↓
Review Migration
          ↓
flask db upgrade
          ↓
Database Schema Updated
```

Migration files are committed to Git so that other developers and environments can reproduce the same database schema.

---

# Current Project Structure

```text
OpsFusion-Platform/
│
├── app/
│   ├── app.py
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── Makefile
│   └── requirements.txt
│
├── migrations/
│   ├── README
│   ├── alembic.ini
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       └── 714610d08115_create_students_table.py
│
├── docker-compose.yml
├── Dockerfile
├── Makefile
├── .gitignore
└── README.md
```

---

# Development Workflow

The current recommended workflow is:

```bash
# Start the database, run migrations and start the API
make api-run
```

Verify the environment:

```bash
docker compose ps
```

Check API health:

```bash
curl http://localhost:8000/healthcheck
```

Test the API:

```bash
curl http://localhost:8000/api/v1/students
```

---

# Milestone 4 — CI Pipeline with GitHub Actions

The fourth milestone focuses on implementing a CI pipeline using GitHub Actions and a self-hosted GitHub Actions runner.

The pipeline automatically validates the application, runs tests and linting, builds the Docker image, and publishes the image to Docker Hub.

## What Was Implemented

- GitHub Actions CI workflow
- Self-hosted GitHub Actions runner
- API build stage
- Automated unit testing
- Automated code linting using Ruff
- Docker Buildx
- Secure Docker Hub authentication using GitHub Secrets
- Docker image build and push
- Path-based CI triggering
- Manual workflow triggering
- Versioned Docker image publishing

---

## CI Pipeline Flow

```text
Developer
    │
    │ git push
    ▼
GitHub Repository
    │
    ▼
GitHub Actions
    │
    ├── Checkout Code
    │
    ├── Build API
    │
    ├── Run Tests
    │
    ├── Run Lint
    │
    ├── Setup Docker Buildx
    │
    ├── Login to Docker Hub
    │
    ├── Build Docker Image
    │
    └── Push Docker Image
              │
              ▼
          Docker Hub
```

---

## GitHub Actions Workflow

The CI workflow is defined in:

```text
.github/workflows/ci.yml
```

The pipeline runs on a self-hosted GitHub Actions runner:

```yaml
runs-on: self-hosted
```

---

## Pipeline Stages

### 1. Checkout Code

The workflow checks out the repository source code using:

```yaml
- name: Checkout Code
  uses: actions/checkout@v4
```

---

### 2. Build API

The API build stage uses the Makefile:

```bash
make build
```

This installs the application dependencies required for testing and validation.

---

### 3. Run Tests

Unit tests are executed using:

```bash
make test
```

The test target runs the Python unit test suite:

```bash
python3 -m unittest discover -s app -p "test_*.py"
```

---

### 4. Run Lint

Ruff is used for Python code linting:

```bash
make lint
```

The linting stage validates the application source code before the Docker image is built.

---

### 5. Setup Docker Buildx

Docker Buildx is configured using:

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3
```

Buildx provides the Docker build functionality used by the CI pipeline.

---

### 6. Docker Hub Authentication

Docker Hub credentials are stored securely as GitHub repository secrets:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

The credentials are never hardcoded in the workflow.

```yaml
- name: Login to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}
```

---

### 7. Build and Push Docker Image

The Docker image is built and pushed using:

```yaml
- name: Build and Push Image
  uses: docker/build-push-action@v6
  with:
    context: .
    file: app/Dockerfile
    push: true
    tags: Sandeepkulkarni77/opsfusion-api:1.0.0
```

The image is published to Docker Hub using a semantic version tag:

```text
Sandeepkulkarni77/opsfusion-api:1.0.0
```

---

## CI Trigger Conditions

The pipeline automatically runs when changes are pushed to the `main` branch and the changes are inside the application directory:

```yaml
on:
  push:
    branches:
      - main
    paths:
      - 'app/**'
```

This prevents unrelated changes outside the application directory from automatically triggering CI.

The workflow also supports manual execution:

```yaml
workflow_dispatch:
```

This allows the developer to manually trigger the CI pipeline from GitHub Actions whenever required.

---

## Self-Hosted GitHub Actions Runner

The CI pipeline runs on a self-hosted GitHub Actions runner configured on an Ubuntu machine.

```text
Runner Type : Self-hosted
Operating System : Ubuntu
Architecture : x64
```

The runner is registered with the GitHub repository and executes the CI workflow locally instead of using GitHub-hosted infrastructure.

---

## CI Pipeline Result

The complete CI pipeline successfully completed all required stages:

```text
┌─────────────────────────────┬──────────┐
│ CI Stage                    │ Status   │
├─────────────────────────────┼──────────┤
│ Checkout Code               │ ✔ PASSED │
│ Build API                   │ ✔ PASSED │
│ Run Tests                   │ ✔ PASSED │
│ Run Lint                    │ ✔ PASSED │
│ Setup Docker Buildx         │ ✔ PASSED │
│ Docker Login                │ ✔ PASSED │
│ Docker Build                │ ✔ PASSED │
│ Docker Push                 │ ✔ PASSED │
└─────────────────────────────┴──────────┘
```
## CI Pipeline Execution 

<img width="1528" height="817" alt="image" src="https://github.com/user-attachments/assets/a627d32b-6ed7-41b4-863e-4fdf610cd42f" />

---

**Milestone 4 outcome.**

The project now has an automated CI pipeline that:

```text
Code Change
    ↓
GitHub Actions
    ↓
Build
    ↓
Test
    ↓
Lint
    ↓
Docker Build
    ↓
Docker Hub
```

The pipeline runs on a self-hosted GitHub Actions runner and securely publishes the versioned Docker image to Docker Hub.

## Milestone 5: Deploy REST API and Dependent Services on Bare Metal

### Overview

This milestone extends OpsFusion-Platform with a multi-container deployment, Nginx load balancing, and Vagrant-based VM provisioning. The Vagrant VM is treated as the production environment: a Bash script provisions it, and Docker Compose and a Makefile deploy the stack.

### Architecture

- **Vagrant:** Provisions an Ubuntu VM.
- **Bash provisioning script:** Installs Docker, the Docker Compose plugin, and Make.
- **PostgreSQL:** Stores student records in a persistent Docker volume.
- **API 1 and API 2:** Run two instances of the Flask REST API.
- **Nginx:** Distributes incoming requests across both API instances.
- **Docker Compose:** Manages the application and its dependent services.
- **Makefile:** Provides deployment, status, logging, and cleanup commands.
- **Postman:** Tests API endpoints and validates HTTP status codes.

#### Deployment Architecture

<img width="607" height="455" alt="image" src="https://github.com/user-attachments/assets/e866acef-e591-467b-8393-b0316e62905b" />

### Prerequisites

On the host machine:
- VirtualBox and Vagrant
- Host port 8080 free (Vagrant will refuse to start the VM if something else is using it)
- About 2 GB of free RAM for the VM
- Postman, or Node.js to run the collection with newman

 Tested with VirtualBox 7.2.6, Vagrant 2.4.9, and the bento/ubuntu-22.04 box. The VM runs Docker 29.9.3, Docker Compose v5.7.0, and GNU Make 4.3.

### Deployment

### 1. Create the environment file

Run on the **host**, from the **project root**:

```bash
cp .env.example .env
```

Then edit `.env` and set **`POSTGRES_PASSWORD`**. This must be done **before `vagrant up`**, because the project folder is copied into the VM when it boots. `.env` is **git-ignored** and never committed.

### 2. Start and provision the virtual machine

```bash
vagrant up
```

The first run downloads the box image and runs `scripts/provision.sh`, so it takes **several minutes**.

### 3. Connect to the VM and deploy

```bash
vagrant ssh
cd /vagrant
make deploy
```

`make deploy` starts **PostgreSQL**, waits for its **health check** to pass, applies the **database migrations**, then builds and starts **`api1`**, **`api2`**, and **`nginx`**.

> **Note:** The project is copied into the VM with **one-way rsync**. If you edit files on the host, run `vagrant rsync` (on the host) before deploying again.

## Verification

Run these **inside the VM**.

### Check the containers

Check that **PostgreSQL is healthy** and that **`api1`**, **`api2`**, and **`nginx`** are running:

```bash
make status        # same as: docker compose ps
```

### Test the health endpoint

```bash
curl -i http://localhost:8080/healthcheck
```

**Expected:** `HTTP 200 OK` with a JSON response indicating the service is healthy.

### Verify load balancing

Send several requests, then look at which API container handled each one:

```bash
for i in 1 2 3 4; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/healthcheck; done
docker compose logs --tail 8 nginx
```

**Expected:** four `200` responses, and Nginx log lines whose **`upstream=`** address **alternates between two different containers**:

```
nginx-1  | 10.0.2.2 - GET /healthcheck HTTP/1.1 upstream=172.18.0.3:8000 status=200
nginx-1  | 10.0.2.2 - GET /healthcheck HTTP/1.1 upstream=172.18.0.4:8000 status=200
nginx-1  | 10.0.2.2 - GET /healthcheck HTTP/1.1 upstream=172.18.0.3:8000 status=200
nginx-1  | 10.0.2.2 - GET /healthcheck HTTP/1.1 upstream=172.18.0.4:8000 status=200
```

The exact IPs on your machine will differ; what matters is that **two addresses alternate**. The `10.0.2.2` client address appears when requests come from the host machine through the Vagrant port forward.

### Application logs

```bash
docker compose logs api1 api2
```

### API Endpoints

The REST API is exposed through Nginx on port `8080`.

**Base URL:** `http://localhost:8080`

| Method | Endpoint | Expected Status |
|---|---|---|
| GET | `/healthcheck` | 200 OK |
| POST | `/api/v1/students` | 201 Created |
| GET | `/api/v1/students` | 200 OK |
| GET | `/api/v1/students/{id}` | 200 OK |
| PUT | `/api/v1/students/{id}` | 200 OK |
| DELETE | `/api/v1/students/{id}` | 204 No Content |
| GET | `/api/v1/students/999999` | 404 Not Found |

Successful deletion returns `204 No Content`, while requesting a student that does not exist returns `404 Not Found`. Invalid requests may return other appropriate error codes.

When testing from the **host machine**, use the same base URL because Vagrant forwards host port `8080` to port `8080` inside the VM.

### Nginx Load Balancing

Nginx acts as a reverse proxy and distributes incoming requests across two API containers using its default round-robin load-balancing behavior:

- `api1:8000`
- `api2:8000`

The API containers communicate with PostgreSQL over the Docker Compose network. Nginx access logs can be used to verify which upstream handled each request.

### Postman Testing

From Postman on the host machine, import:

`postman/OpsFusion-Milestone5.postman_collection.json`

Set the collection's base URL to `http://localhost:8080` if needed, then run the requests in order. The collection tests the health check, student creation, listing, retrieval, update, deletion, and not-found handling. Automated assertions validate expected status codes and selected response fields.

### Troubleshooting

| Problem | Fix |
| ------- | --- |
| `vagrant up` says "Machine already provisioned" but `docker` is not found in the VM | Run `vagrant provision` on the host. |
| `make deploy` fails because `.env` is missing or a variable is not set | Create `.env` on the host (step 1), run `vagrant rsync`, then deploy again. |
| `vagrant up` fails because port 8080 is in use | Free the port (for example, `docker compose down` for any earlier local stack), then run `vagrant up` again. |
| Changes made on the host are not visible in the VM | Run `vagrant rsync` on the host. |
| VirtualBox cannot load its kernel module (`Key was rejected by service`) | Secure Boot is blocking the unsigned module. Enroll the module signing key with `mokutil --import` and reboot, or disable Secure Boot module validation. |

### Cleanup

**1. Stop the application containers — inside the VM:**

```bash
make stop
exit
```
make stop runs docker compose down, which removes the containers and network but keeps the PostgreSQL data volume. The exit command returns you to the host machine.

**2. Halt the virtual machine — on the host machine:**

```bash
vagrant halt
```

To delete the database data as well, run docker compose down -v inside the VM instead of make stop. To remove the VM entirely, run `vagrant destroy` on the host machine. This removes the virtual machine but does not delete the project files in your repository.

## Milestone 6 – Setup Kubernetes Cluster

### Overview

The objective of this milestone was to set up a three-node Kubernetes cluster using Minikube. The cluster will be used as the production-like environment for deploying the application, database, and dependent services in upcoming milestones.

### Cluster Setup

A three-node Minikube cluster was created using the Docker driver:

```bash
minikube start --nodes=3 --driver=docker
```

The cluster was verified using:

```bash
kubectl get nodes
```

### Node Configuration

Each node was assigned a label based on its intended workload:

| Node | Purpose | Label |
|---|---|---|
| `minikube` | Application workloads | `type=application` |
| `minikube-m02` | Database workloads | `type=database` |
| `minikube-m03` | Dependent services | `type=dependent_services` |

The labels were added using:

```bash
kubectl label node minikube type=application
kubectl label node minikube-m02 type=database
kubectl label node minikube-m03 type=dependent_services
```

The final configuration was verified with:

```bash
kubectl get nodes --show-labels
```


## Milestone 7 — Deploy OpsFusion-Platform on Kubernetes

This milestone moves the Flask Student REST API and PostgreSQL from Docker Compose to a three-node Minikube cluster. The deployment uses Kubernetes manifests, node placement, persistent storage, database migration init containers, and Vault with External Secrets Operator (ESO) for database credentials.

### Architecture

```text
Client / Postman
      |
Kubernetes Service (student-api:80)
      |
Student API Deployment (2 replicas; application node)
      |  init: wait for PostgreSQL → run Flask migrations
      |
PostgreSQL Service → PostgreSQL StatefulSet + PVC (database node)

Vault (vault namespace) → ESO (external-secrets namespace)
                       → SecretStore / ExternalSecret
                       → database-credentials Kubernetes Secret
```

### Node placement

| Node | Label | Workload |
|---|---|---|
| `minikube` | `type=application` | Student API |
| `minikube-m02` | `type=database` | PostgreSQL |
| `minikube-m03` | `type=dependent_services` | Vault and supporting services |

### Kubernetes manifests

All Milestone 7 manifests are in `k8s/`.

| File | Resources / purpose |
|---|---|
| `namespace.yml` | `student-api` namespace and `ops-fusion` ServiceAccount |
| `api.yml` | API ConfigMap, Deployment, and Service; migration and database-wait init containers |
| `database.yml` | PostgreSQL ConfigMap, headless Service, StatefulSet, and persistent storage |
| `secretstore.yaml` | ESO SecretStore configured to use Vault |
| `externalsecret.yaml` | Syncs database credentials from Vault into a Kubernetes Secret |

### Prerequisites

- Three-node Minikube cluster with the node labels shown above
- `kubectl`, Docker, and Minikube
- Vault and External Secrets Operator installed and configured in their own namespaces
- Vault KV v2 path `secret/student-api/database` containing `POSTGRES_USER` and `POSTGRES_PASSWORD`
- A locally built API image available to Minikube, tagged `opsfusion-api:milestone7`

> Do not commit `.env` files, Vault tokens, or credentials.

### Deploy

Run these commands from the repository root. Ensure the cluster is running and Vault/ESO are ready before applying the application resources.

Load the locally built image into Minikube, if it is not already available:

```bash
minikube image load opsfusion-api:milestone7
```

Apply resources in dependency order:

```bash
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/secretstore.yaml
kubectl apply -f k8s/externalsecret.yaml
kubectl apply -f k8s/database.yml
kubectl apply -f k8s/api.yml
```

Wait for the ExternalSecret to sync and the workloads to become ready:

```bash
kubectl get secretstore,externalsecret -n student-api
kubectl get pods,svc,pvc -n student-api -o wide
kubectl rollout status statefulset/postgres -n student-api
kubectl rollout status deployment/student-api -n student-api
```

### Verify the API

Forward the Service port in one terminal:

```bash
kubectl port-forward -n student-api svc/student-api 8080:80
```

In another terminal, run:

```bash
curl -i http://localhost:8080/healthcheck
curl -i http://localhost:8080/api/v1/students
```

The health check and list endpoint should return HTTP `200`.

The Student API also supports:

| Method | Endpoint | Expected success status |
|---|---|---|
| `POST` | `/api/v1/students` | `201` |
| `GET` | `/api/v1/students` | `200` |
| `GET` | `/api/v1/students/{id}` | `200` |
| `PUT` | `/api/v1/students/{id}` | `200` |
| `DELETE` | `/api/v1/students/{id}` | `204` |

Use the existing Postman collection to exercise the CRUD endpoints.

### Troubleshooting

Inspect a pod:

```bash
kubectl describe pod -n student-api <pod-name>
```

Check init-container logs:

```bash
kubectl logs -n student-api <pod-name> -c database-migrations
kubectl logs -n student-api <pod-name> -c wait-for-database
```

Inspect the ExternalSecret:

```bash
kubectl describe externalsecret database-credentials -n student-api
```

Check that Vault is reachable, the SecretStore is `Ready`, and the ExternalSecret has synced before troubleshooting database credentials. If a pod is pending, verify node labels and available resources.

### Cleanup

```bash
kubectl delete -f k8s/api.yml
kubectl delete -f k8s/database.yml
kubectl delete -f k8s/externalsecret.yaml
kubectl delete -f k8s/secretstore.yaml
kubectl delete -f k8s/namespace.yml
```

> Deleting the database PVC may delete its data. Keep or remove persistent data deliberately; do not delete the namespace if you need to retain it.

# Milestone 8 – Helm Charts

## Overview

This milestone introduces Helm charts to deploy and manage the OpsFusion-Platform application and its PostgreSQL database on Kubernetes.

Two Helm charts are maintained independently:

- **opsfusion-database** – Deploys PostgreSQL using a StatefulSet, headless Service, ConfigMap, and persistent storage.
- **opsfusion-api** – Deploys the Flask REST API using a Deployment, Service, and ConfigMap.

Helm simplifies application deployment, configuration management, upgrades, and rollbacks.

## Helm Chart Structure

```text
helm/
├── opsfusion-api/
│   ├── templates/
│   ├── Chart.yaml
│   └── values.yaml
│
└── opsfusion-database/
    ├── templates/
    ├── Chart.yaml
    └── values.yaml
```

## Deployment Architecture

The deployment consists of:

- PostgreSQL running as a StatefulSet with a 2 Gi persistent volume claim.
- A headless Service named `postgres-headless` for database connectivity.
- Two Flask API replicas managed by a Kubernetes Deployment.
- A ClusterIP Service named `student-api` exposing the API on port 80 and forwarding traffic to container port 8000.
- Vault and External Secrets Operator managing database credentials through the `database-credentials` Kubernetes Secret.
- Init containers that wait for PostgreSQL and execute database migrations before starting the application.

## Prerequisites

Before deploying the Helm charts, ensure the following components are available:

- A running Kubernetes cluster.
- Helm installed and configured.
- Vault and External Secrets Operator configured as part of Milestone 7.
- The `database-credentials` Secret synchronized in the `student-api` namespace.
- Kubernetes nodes labeled for application and database workloads.

Verify the node labels:

```bash
kubectl get nodes -L type
```

Verify the database credentials Secret:

```bash
kubectl get secret database-credentials -n student-api
```

## Build the Application Image

The API chart uses the image `opsfusion-api:milestone7` with the `IfNotPresent` pull policy.

For Minikube, build the image directly into the cluster:

```bash
minikube image build -t opsfusion-api:milestone7 .
```

## Deploy Using Helm

Deploy the database chart first, followed by the API chart.

### 1. Deploy PostgreSQL

```bash
helm upgrade --install opsfusion-database ./helm/opsfusion-database \
  --namespace student-api \
  --create-namespace
```

Verify the PostgreSQL StatefulSet:

```bash
kubectl rollout status statefulset/postgres -n student-api
kubectl get pods -n student-api
kubectl get pvc -n student-api
```

### 2. Deploy the REST API

Once PostgreSQL is running, deploy the API chart:

```bash
helm upgrade --install opsfusion-api ./helm/opsfusion-api \
  --namespace student-api
```

Verify the API Deployment:

```bash
kubectl rollout status deployment/student-api -n student-api
```

## Verify the Deployment

Check the Helm releases:

```bash
helm list -n student-api
```

Check the Kubernetes resources:

```bash
kubectl get pods,deploy,svc,pvc -n student-api
```

The expected application state is:

- PostgreSQL: 1/1 Running.
- Student API: 2 replicas, each 1/1 Running.
- PostgreSQL PVC: Bound.

### Test the API Health Endpoint

Forward the Kubernetes Service to the local machine:

```bash
kubectl port-forward svc/student-api 8080:80 -n student-api
```

In another terminal, execute:

```bash
curl http://127.0.0.1:8080/healthcheck
```

Expected response:

```json
{
  "status": "ok"
}
```

## Helm Upgrade

Helm allows changes to chart configuration and templates to be applied without manually recreating Kubernetes resources.

Upgrade the database chart:

```bash
helm upgrade opsfusion-database ./helm/opsfusion-database \
  --namespace student-api
```

Upgrade the API chart:

```bash
helm upgrade opsfusion-api ./helm/opsfusion-api \
  --namespace student-api
```

## Helm Release Management

List deployed releases:

```bash
helm list -n student-api
```

Inspect a release:

```bash
helm status opsfusion-api -n student-api
```

View release history:

```bash
helm history opsfusion-api -n student-api
```

Rollback to a previous revision:

```bash
helm rollback opsfusion-api <REVISION> -n student-api
```

## Troubleshooting

Inspect pod status:

```bash
kubectl get pods -n student-api
```

Describe a pod:

```bash
kubectl describe pod <POD_NAME> -n student-api
```

Inspect application logs:

```bash
kubectl logs <POD_NAME> -n student-api -c api
```

Inspect PostgreSQL logs:

```bash
kubectl logs postgres-0 -n student-api
```

Validate Helm chart configuration:

```bash
helm lint ./helm/opsfusion-database
helm lint ./helm/opsfusion-api
```

Render chart templates locally:

```bash
helm template opsfusion-database ./helm/opsfusion-database
helm template opsfusion-api ./helm/opsfusion-api
```

## Outcome

Successfully migrated the Kubernetes application and database deployment to Helm charts.

The application is managed through two independent Helm releases, making deployments, upgrades, and rollbacks easier to manage while preserving persistent PostgreSQL storage and integrating with the existing Vault and External Secrets configuration.

# Milestone 9 – GitOps with Argo CD

## Overview

This milestone introduces **Argo CD** to OpsFusion-Platform to implement GitOps-based continuous deployment.

Argo CD continuously monitors the GitHub repository and reconciles the Kubernetes cluster with the desired state defined in the repository's Helm charts.

## Argo CD Setup

Argo CD is installed declaratively using Kustomize. All seven Argo CD workloads are configured to run on the dedicated node labeled `type=dependent_services`.

### Prerequisites

- A running Kubernetes cluster.
- A node labeled `type=dependent_services`.
- `kubectl` installed.

### Install Argo CD

From the repository root, apply the Argo CD configuration:

```bash
kubectl apply -k argocd/
```

Verify the installation:

```bash
kubectl get pods -n argocd -o wide
```

### Access Argo CD UI

Start port forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080`.

Retrieve the initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Log in using username `admin` and the retrieved password. Change the initial password after logging in.

## Argo CD Applications

Two applications are managed declaratively through `argocd/applications.yaml`:

| Application | Helm Chart | Namespace |
|---|---|---|
| opsfusion-api | `helm/opsfusion-api` | student-api |
| opsfusion-database | `helm/opsfusion-database` | student-api |

Both applications use automated synchronization with pruning and self-healing enabled.

The GitHub repository is public, so Argo CD does not require additional repository credentials.

## CI/CD Integration

The GitHub Actions workflow is defined in `.github/workflows/ci.yml`.

It uses a self-hosted runner and requires the following GitHub repository secrets:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

The pipeline performs the following steps:

1. Builds the application and runs tests and linting.
2. Builds and pushes the Docker image to Docker Hub using the Git commit SHA as its tag.
3. Updates `helm/opsfusion-api/values.yaml` with the new image tag.
4. Commits and pushes the updated Helm values file to GitHub.
5. Argo CD detects the Git change and automatically deploys the updated application.

The workflow triggers on pushes to `main` affecting `app/**`. Manual execution is also supported through `workflow_dispatch`.

## Argo CD Deployment Status

Both applications are successfully synchronized and healthy.

<img width="1912" height="933" alt="Argo CD Applications - Synced and Healthy" src="https://github.com/user-attachments/assets/27010586-783c-40f2-8413-94bae13a9141" />

## Verification

Check application synchronization and health:

```bash
kubectl get applications -n argocd
```

Check application and database pods:

```bash
kubectl get pods -n student-api -o wide
```

Verify the deployed API image:

```bash
kubectl get deployment student-api -n student-api \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="api")].image}{"\n"}'
```

## GitOps Deployment Workflow

The deployment process follows a **pull-based GitOps model**:

- GitHub Actions handles continuous integration and publishes versioned Docker images.
- GitHub remains the single source of truth for the desired Kubernetes configuration.
- Argo CD continuously monitors the repository and detects configuration changes.
- Automated synchronization reconciles the Kubernetes cluster with the latest Helm configuration.

This eliminates the need for GitHub Actions to directly deploy applications to Kubernetes and enables Argo CD to continuously maintain the desired application state.

 

# Milestone 10 – Setup an observability stack

## Overview

This milestone introduces metrics-based monitoring for the OpsFusion-Platform Kubernetes environment using Prometheus and Grafana.

The observability stack collects infrastructure, Kubernetes, application endpoint, and PostgreSQL metrics to provide visibility into service health and resource utilization.

## Architecture

The observability components are deployed in the `observability` namespace, with workloads scheduled on the node labeled `type=dependent_services`.

PostgreSQL Exporter runs alongside the database workload in the `student-api` namespace.

```text
                    Kubernetes Cluster
                           |
             +-------------+-------------+
             |                           |
             v                           v
      Observability Namespace      student-api Namespace
             |                           |
       +-----+------+                    |
       |            |                    |
       v            v                    v
   Prometheus    Grafana          PostgreSQL Exporter
       |            |                    |
       |            |                    v
       |            |                PostgreSQL
       |            |
       +------------+
        Prometheus
        Data Source
```

## Components Implemented

| Component | Responsibility |
|---|---|
| Prometheus | Collects and stores time-series metrics |
| Grafana | Visualizes metrics through dashboards |
| Node Exporter | Exposes Linux host-level metrics |
| kube-state-metrics | Exposes Kubernetes object and workload state metrics |
| PostgreSQL Exporter | Exposes PostgreSQL database metrics |
| Blackbox Exporter | Probes internal HTTP endpoints for availability |

## Deployment Configuration

Configuration files are maintained under:

```text
observability/
├── namespace.yaml
├── prometheus/
│   └── values.yaml
├── grafana/
│   └── values.yaml
└── postgres-exporter/
    └── values.yaml
```

### 1. Create the Observability Namespace

```bash
kubectl apply -f observability/namespace.yaml
```

### 2. Deploy Prometheus

Prometheus is deployed using the `prometheus-community/prometheus` Helm chart.

```bash
helm upgrade --install prometheus prometheus-community/prometheus \
  --namespace observability \
  --version 31.0.2 \
  --values observability/prometheus/values.yaml
```

The Prometheus configuration includes:

- Persistent storage.
- Resource requests and limits.
- Node selection for the `dependent_services` node.
- Node Exporter and kube-state-metrics monitoring.
- PostgreSQL Exporter scraping.
- Blackbox HTTP probing.

### 3. Deploy PostgreSQL Exporter

PostgreSQL Exporter collects database statistics from PostgreSQL.

It uses the existing `database-credentials` Kubernetes Secret rather than storing database credentials directly in the configuration file.

```bash
helm upgrade --install postgres-exporter \
  prometheus-community/prometheus-postgres-exporter \
  --namespace student-api \
  --version 8.3.0 \
  --values observability/postgres-exporter/values.yaml
```

The exporter is scheduled on the database node and exposes metrics through its Kubernetes Service.

### 4. Deploy Blackbox Exporter

Blackbox Exporter is used to probe internal HTTP endpoints.

```bash
helm upgrade --install blackbox \
  prometheus-community/prometheus-blackbox-exporter \
  --namespace observability \
  --version 12.0.0 \
  --set nodeSelector.type=dependent_services
```

The configured HTTP probe targets are:

- Student REST API
- Argo CD server
- Vault

Prometheus uses the `blackbox-http` scrape job to collect probe results.

### 5. Deploy Grafana

Grafana is deployed using the Grafana Helm chart.

```bash
helm upgrade --install grafana grafana/grafana \
  --namespace observability \
  --values observability/grafana/values.yaml
```

Grafana is configured with:

- Persistent storage.
- Resource requests and limits.
- Node selection for the `dependent_services` node.
- Prometheus as its default data source.

## Accessing the Monitoring Dashboards

Use port forwarding to access Grafana locally:

```bash
kubectl port-forward -n observability svc/grafana 3000:80
```

Open:

```text
http://localhost:3000
```

Log in using the configured Grafana administrator credentials.

## Prometheus Verification

Access the Prometheus UI:

```bash
kubectl port-forward -n observability svc/prometheus-server 9090:80
```

Open:

```text
http://localhost:9090
```

Verify scrape targets under:

```text
Status → Targets
```

The configured monitoring targets include:

- Kubernetes API server
- Kubernetes nodes
- Kubernetes cAdvisor
- Kubernetes pods
- Kubernetes service endpoints
- Node Exporter
- PostgreSQL Exporter
- Blackbox Exporter probes

## PostgreSQL Metrics

PostgreSQL Exporter exposes database-level metrics that can be queried using PromQL.

### Active Database Connections

```promql
pg_stat_database_numbackends{datname="opsfusion"}
```

Returns the number of active connections associated with the `opsfusion` database.

### Transaction Commits per Second

```promql
sum by (datname) (
  rate(pg_stat_database_xact_commit{datname="opsfusion"}[5m])
)
```

Calculates the per-second rate of committed transactions over a five-minute window.

### Total Committed Transactions

```promql
pg_stat_database_xact_commit{datname="opsfusion"}
```

Returns the cumulative number of committed transactions since PostgreSQL statistics were last reset.

## Current Implementation Status

- Prometheus deployed and collecting metrics.
- Grafana deployed with Prometheus configured as its data source.
- Node Exporter and kube-state-metrics targets configured.
- PostgreSQL Exporter deployed and successfully scraped.
- Blackbox HTTP probes configured for the API, Argo CD, and Vault.
- Kubernetes infrastructure dashboard created.
- PostgreSQL monitoring dashboard under development.

### Grafana Monitoring Dashboards

#### 1. CPU Utilization

![CPU Utilization](screenshots/observability/Screenshot%20From%202026-12-05%2018-35-32.png)

**What it monitors:** Shows CPU utilization percentage for each Kubernetes node, helping identify nodes experiencing high CPU usage.

**PromQL:**
```promql
100 * (
  1 - avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

#### 2. Memory Utilization

![Memory Utilization](screenshots/observability/Screenshot%20From%202026-12-05%2018-35-57.png)

**What it monitors:** Displays memory utilization across Kubernetes nodes, helping identify memory pressure and potential resource constraints.

**PromQL:**
```promql
100 * (
  1 -
  (
    node_memory_MemAvailable_bytes
    /
    node_memory_MemTotal_bytes
  )
)
```

#### 3. Disk Utilization

![Disk Utilization](screenshots/observability/Screenshot%20From%202026-12-05%2018-36-28.png)

**What it monitors:** Tracks filesystem disk usage and helps identify storage capacity issues.

**PromQL:**
```promql
100 * (
  1 -
  (
    node_filesystem_avail_bytes
    /
    node_filesystem_size_bytes
  )
)
```

#### 4. Network Transmit

![Network Transmit](screenshots/observability/Screenshot%20From%202026-12-05%2018-36-48.png)

**What it monitors:** Measures outgoing network traffic from Kubernetes nodes in bytes per second.

**PromQL:**
```promql
sum by (instance) (
  rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|br-.*"}[5m])
)
```

#### 5. Network Receive

![Network Receive](screenshots/observability/Screenshot%20From%202026-12-05%2018-37-00.png)

**What it monitors:** Measures incoming network traffic to Kubernetes nodes in bytes per second.

**PromQL:**
```promql
sum by (instance) (
  rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|br-.*"}[5m])
)
```

#### 6. PostgreSQL Monitoring

![PostgreSQL Monitoring](screenshots/observability/Screenshot%20From%202026-12-05%2018-37-21.png)

**What it monitors:** Tracks PostgreSQL database activity, including active connections and transaction throughput, using PostgreSQL Exporter metrics.

**Active Database Connections:**
```promql
pg_stat_database_numbackends{datname="opsfusion"}
```

**Transaction Commits per Second:**
```promql
sum by (datname) (
  rate(pg_stat_database_xact_commit{datname="opsfusion"}[5m])
)
```
---

## Centralized Application Logging

Centralized application logging is implemented using Grafana Alloy and Grafana Loki.

Grafana Alloy discovers Kubernetes application pods and collects their logs. The collected logs are forwarded to Grafana Loki, where they are stored and queried through Grafana.

### Logging Architecture

```text
       Student API Pods
       (student-api namespace)
                 |
                 | Application Logs
                 v
           Grafana Alloy
       (Kubernetes Discovery)
                 |
                 | Log Forwarding
                 v
            Grafana Loki
          (Log Storage)
                 |
                 | LogQL Queries
                 v
              Grafana
           (Log Visualization)
```

### Components

| Component | Responsibility |
|---|---|
| Grafana Alloy | Discovers Kubernetes pods and collects application logs |
| Grafana Loki | Receives and stores application log streams |
| Grafana | Queries and visualizes logs using LogQL |

### 1. Deploy Grafana Loki

Loki is deployed in the `observability` namespace using the Grafana Loki Helm chart.

```bash
helm upgrade --install loki grafana/loki \
  --namespace observability \
  --values observability/loki/values.yaml \
  --set minio.enabled=false
```

**Configuration:**
- SingleBinary deployment mode.
- Persistent storage using a 5 Gi PVC.
- Filesystem-based storage.
- Seven-day log retention.
- Resource requests and limits.
- Scheduled on the `dependent_services` node.

Loki exposes its HTTP API on port `3100`.

Internal service endpoint:

```text
http://loki.observability.svc.cluster.local:3100
```

### 2. Deploy Grafana Alloy

Grafana Alloy is deployed as a Kubernetes Deployment in the `observability` namespace.

```bash
helm upgrade --install alloy grafana/alloy \
  --namespace observability \
  --values observability/alloy/values.yaml
```

Alloy uses Kubernetes service discovery to identify application pods and collect their logs.

The Alloy configuration:
- Discovers Kubernetes pods through the Kubernetes API.
- Filters application logs from the `student-api` namespace.
- Selects the `api` container.
- Uses `loki.source.kubernetes` to collect logs.
- Uses `loki.write` to forward logs to Loki.

Loki push endpoint:

```text
http://loki.observability.svc.cluster.local:3100/loki/api/v1/push
```

### 3. Configure Loki as a Grafana Data Source

Loki is configured as a data source in Grafana.

Navigate to:

`Connections → Data Sources → Add data source → Loki`

Configure the following URL:

```text
http://loki.observability.svc.cluster.local:3100
```

Save and test the data source.

### 4. Query Application Logs Using LogQL

Grafana Explore is used to query and inspect application logs stored in Loki.

Select the Loki data source and execute the following query to retrieve Student API logs:

```logql
{namespace="student-api", container="api"}
```

To filter logs containing `INFO`:

```logql
{namespace="student-api", container="api"} |= "INFO"
```

These queries allow application logs to be filtered using Kubernetes labels and log content.

### 5. Verify Centralized Logging

Check the Alloy deployment:

```bash
kubectl get pods -n observability
```

Inspect Alloy logs:

```bash
kubectl logs -n observability deployment/alloy -c alloy --since=5m
```

Check Loki resources:

```bash
kubectl get pods,statefulsets,svc -n observability
```

Verify log collection by executing the LogQL queries in Grafana Explore.

### Centralized Logging Result

The centralized application logging pipeline is successfully implemented:

**Application Logs → Grafana Alloy → Grafana Loki → Grafana**

![Centralized Logging](screenshots/observability/centralized%20logging)

# Milestone 11: Dashboards & Alerts

Grafana dashboards, Prometheus alert rules, and Slack notifications through Alertmanager.

**Flow:** Student API `/metrics` + exporters → Prometheus → Alertmanager → Slack `#alerts`.
**Logs:** pods → Grafana Alloy → Loki → Grafana.

## 1. Dashboards

| Dashboard | Source | Grafana ID |
|---|---|---|
| Node metrics | Node Exporter | 1860 |
| Kube-state metrics | kube-state-metrics | 13332 |
| DB metrics | PostgreSQL exporter | 9628 |
| Blackbox (uptime, latency) | Blackbox Exporter | 7587 |
| Application error logs | Loki | custom |

Import: Grafana → Dashboards → New → Import → enter the ID → select the Prometheus data source.

Error logs panel query (matches error keywords and HTTP 4xx/5xx status codes):

```logql
{namespace="student-api"} |~ `(?i)error|exception|traceback|" [45][0-9]{2} -`
```

![Node](screenshots/node-dashboard.png)
![Kube-state](screenshots/kube-state-dashboard.png)
![DB](screenshots/db-dashboard.png)
![Blackbox](screenshots/blackbox-dashboard.png)
![Error logs](screenshots/error-logs-dashboard.png)

## 2. Alert rules

The API exposes `/metrics` (`http_requests_total`, `http_request_errors_total`, `http_request_duration_seconds`) and Prometheus scrapes each pod directly (`student-api` job). Rules are defined in `observability/prometheus/values.yaml` under `serverFiles.alerting_rules.yml`.

| Alert | Condition |
|---|---|
| HighCPUUsage | CPU > 80% for 5m |
| HighDiskUsage | Disk > 80% for 5m |
| ErrorRateSpike | > 5 server errors in 10m |
| HighLatencyP90 / P95 / P99 | > 0.5s / 1s / 2s for 2m |
| HighRequestRate | > 5 req/s (5m average) for 1m |
| CriticalServiceRestarted | Postgres, Vault or Argo CD pod restarted in 10m |

## 3. Slack notifications

Create a Slack app with Incoming Webhooks and add a webhook for `#alerts`. Store the URL as a Secret so it never goes into Git:

```bash
read -p "Paste Slack webhook URL: " URL
kubectl create secret generic slack-webhook -n observability --from-literal=url="$URL"
unset URL && clear
```

Alertmanager (configured in `observability/prometheus/values.yaml`) mounts the Secret, reads the URL from `/etc/alertmanager/secrets/slack/url`, and posts firing and resolved alerts to Slack. Apply:

```bash
helm upgrade prometheus prometheus-community/prometheus \
  --namespace observability --version 31.0.2 \
  --values observability/prometheus/values.yaml
```

## 4. Testing

```bash
# Send a test alert to Alertmanager
kubectl run am-test --rm -it --restart=Never -n observability --image=curlimages/curl -- \
  curl -s -XPOST -H 'Content-Type: application/json' \
  http://prometheus-alertmanager.observability.svc.cluster.local:9093/api/v2/alerts \
  -d '[{"labels":{"alertname":"TestAlert","severity":"info"},"annotations":{"summary":"Test alert","description":"Alertmanager to Slack works."}}]'

# Watch alert states (http://localhost:9191/alerts)
kubectl port-forward -n observability svc/prometheus-server 9191:80
```

![Slack alerts](screenshots/m11-slack-alerts.png)
![Prometheus alerts](screenshots/m11-prometheus-alerts.png)

