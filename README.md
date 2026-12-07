<div align="center">
  <h1>OpsFusion-Platform</h1>
  <p><strong>An end-to-end DevOps, GitOps and observability platform</strong></p>
  <p>Taking a Flask REST API from local development to a production-style Kubernetes environment through automated CI/CD, infrastructure provisioning, GitOps deployments, monitoring and centralized logging.</p>
</div>

<p align="center">
  <img width="1551" height="1014" alt="OpsFusion architecture" src="https://github.com/user-attachments/assets/5e2281bd-5853-466b-9195-e021b106e1fb" />

</p>

## Table of Contents

- [Project Overview](#project-overview)
- [Project Structure](#project-structure)
- [Milestone 1: REST API](#milestone-1-rest-api)
- [Milestone 2: Containerization](#milestone-2-containerization)
- [Milestone 3: PostgreSQL, Docker Compose and Database Migrations](#milestone-3-postgresql-docker-compose-and-database-migrations)
- [Milestone 4: Continuous Integration with GitHub Actions](#milestone-4-continuous-integration-with-github-actions)
- [Milestone 5: VM Deployment with Vagrant](#milestone-5-vm-deployment-with-vagrant)
- [Milestone 6: Kubernetes Cluster Setup](#milestone-6-kubernetes-cluster-setup)
- [Milestone 7: Kubernetes Application Deployment](#milestone-7-kubernetes-application-deployment)
- [Milestone 8: Helm Charts](#milestone-8-helm-charts)
- [Milestone 9: GitOps with Argo CD](#milestone-9-gitops-with-argo-cd)
- [Milestone 10: Observability and Centralized Logging](#milestone-10-observability-and-centralized-logging)
- [Milestone 11: Dashboards and Alerts](#milestone-11-dashboards-and-alerts)
- [Reference](#reference)

## Project Overview

**OpsFusion-Platform** is a hands-on DevOps project based on the [One2N SRE Bootcamp Exercises](https://one2n.io/sre-bootcamp/sre-bootcamp-exercises). It evolves a student-management REST API into a production-style application platform.

The implementation brings together:

- **Application:** Python, Flask, SQLAlchemy and PostgreSQL.
- **Packaging and runtime:** Docker, Docker Compose and Nginx.
- **Infrastructure:** Vagrant, VirtualBox and a three-node Minikube cluster.
- **CI/CD:** GitHub Actions, a self-hosted runner, Docker Buildx and Docker Hub.
- **Kubernetes delivery:** Kubernetes manifests, Helm, Argo CD, HashiCorp Vault and External Secrets Operator.
- **Observability:** Prometheus, Grafana, Node Exporter, kube-state-metrics, PostgreSQL Exporter, Blackbox Exporter, Grafana Alloy and Loki.
- **Alerting:** Prometheus alert rules, Alertmanager and Slack incoming webhooks.

## Project Structure

```text
OpsFusion-Platform/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── app.py
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── Makefile
│   ├── requirements.txt
│   └── test_*.py
├── argocd/
│   └── applications.yaml
├── helm/
│   ├── opsfusion-api/
│   │   ├── templates/
│   │   ├── Chart.yaml
│   │   └── values.yaml
│   └── opsfusion-database/
│       ├── templates/
│       ├── Chart.yaml
│       └── values.yaml
├── k8s/
│   ├── namespace.yml
│   ├── api.yml
│   ├── database.yml
│   ├── secretstore.yaml
│   └── externalsecret.yaml
├── migrations/
│   ├── README
│   ├── alembic.ini
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       └── 714610d08115_create_students_table.py
├── observability/
│   ├── namespace.yaml
│   ├── prometheus/values.yaml
│   ├── grafana/values.yaml
│   ├── postgres-exporter/values.yaml
│   ├── loki/values.yaml
│   └── alloy/values.yaml
├── postman/
│   └── OpsFusion-Milestone5.postman_collection.json
├── scripts/
│   └── provision.sh
├── screenshots/
│   └── observability/
├── docker-compose.yml
├── Dockerfile
├── Makefile
├── .env.example
├── .gitignore
└── README.md
```

## Milestone 1: REST API

The application is a Flask REST API for managing student records. SQLite was used in the initial API milestone; the containerized application was subsequently migrated to PostgreSQL.

### API endpoints

The API is available on port `8000` when run directly or through the local Compose workflow. In the Vagrant deployment, Nginx exposes it on port `8080`.

| Method   | Endpoint                | Purpose                               | Success status   |
| -------- | ----------------------- | ------------------------------------- | ---------------- |
| `GET`    | `/healthcheck`          | Application and database health check | `200 OK`         |
| `POST`   | `/api/v1/students`      | Create a student                      | `201 Created`    |
| `GET`    | `/api/v1/students`      | List students                         | `200 OK`         |
| `GET`    | `/api/v1/students/{id}` | Retrieve a student                    | `200 OK`         |
| `PUT`    | `/api/v1/students/{id}` | Update a student                      | `200 OK`         |
| `DELETE` | `/api/v1/students/{id}` | Delete a student                      | `204 No Content` |

A request for a student that does not exist returns `404 Not Found`. The health check verifies database connectivity with a query.

## Milestone 2: Containerization

The Flask API is packaged in a lightweight `python:3.12-slim` image. The image exposes port `8000` and runs the application with `python app.py`.

Build and start the container from the repository root:

```bash
docker build -t opsfusion-api:1.0.0 .

docker run -d \
  --name opsfusion-api \
  -p 8000:8000 \
  opsfusion-api:1.0.0
```

Verify the container and API, and inspect its logs when needed:

```bash
docker ps
curl http://localhost:8000/healthcheck
docker logs opsfusion-api
```

Stop and remove the container with `docker stop opsfusion-api` and `docker rm opsfusion-api`. The Makefile also provides `make build`, `make run` and `make stop` for the container workflow.

## Milestone 3: PostgreSQL, Docker Compose and Database Migrations

### Database and migrations

PostgreSQL 16 runs as a Docker Compose service alongside the API. The application uses `DATABASE_URL` for its connection configuration, SQLAlchemy for database access, and Flask-Migrate/Alembic for schema versioning. Migration files are committed so the schema can be reproduced across environments.

Create and apply a schema migration from the repository root:

```bash
flask --app app.app db migrate -m "describe schema change"
flask --app app.app db upgrade
```

The initial migration creates the `students` table.

### Prerequisites

- Python 3 and `pip`
- Docker and the Docker Compose plugin
- `make`

### Configure and start

Create a local environment file and set the PostgreSQL values. Keep `.env` out of Git:

```bash
cp .env.example .env
```

Example variables:

```env
POSTGRES_DB=opsfusion
POSTGRES_USER=opsfusion
POSTGRES_PASSWORD=change-this-password
```

Start the database, apply pending migrations and run the API with the project workflow:

```bash
make api-run
```

The Makefile also provides the following focused targets:

| Command           | Purpose                                          |
| ----------------- | ------------------------------------------------ |
| `make db-start`   | Start PostgreSQL                                 |
| `make db-migrate` | Apply database migrations                        |
| `make api-build`  | Build the API image                              |
| `make api-run`    | Start the database, migrate it and start the API |

Verify the API:

```bash
curl http://localhost:8000/healthcheck
curl http://localhost:8000/api/v1/students
```

The project also includes unit tests, run with `make test`:

```bash
python3 -m unittest discover -s app -p "test_*.py"
```

## Milestone 4: Continuous Integration with GitHub Actions

The workflow is defined in `.github/workflows/ci.yml` and runs on a **self-hosted Ubuntu x64 GitHub Actions runner**.

### Pipeline

<p align="center">
  <img width="1528" height="817" alt="GitHub Actions CI pipeline execution" src="https://github.com/user-attachments/assets/a627d32b-6ed7-41b4-863e-4fdf610cd42f" />

</p>

On a push to `main` that changes files under `app/**`, or when manually triggered with `workflow_dispatch`, the workflow:

1. Checks out the repository and builds the API dependencies.
2. Runs unit tests with `make test` and linting with Ruff through `make lint`.
3. Configures Docker Buildx and authenticates to Docker Hub.
4. Builds and publishes the Docker image.
5. In the GitOps workflow, tags the image with the Git commit SHA and updates `helm/opsfusion-api/values.yaml` with that tag.

Configure these GitHub repository secrets before running the workflow:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

The credentials are consumed through GitHub Secrets and are not hardcoded in the workflow. The GitOps update is committed to the repository; Argo CD then detects the change and deploys the new image.

## Milestone 5: VM Deployment with Vagrant

Milestone 5 provisions an Ubuntu VM with Vagrant. The provisioning script installs Docker, the Docker Compose plugin and GNU Make. The VM runs PostgreSQL with persistent Docker storage, two Flask API containers (`api1` and `api2`), and Nginx as a reverse proxy using round-robin load balancing.

### Prerequisites

- VirtualBox and Vagrant
- Approximately 2 GB of free RAM for the VM
- Host port `8080` available
- Postman, or Node.js with Newman

### Deploy

Run on the **host**, from the repository root:

```bash
cp .env.example .env
# Set POSTGRES_PASSWORD in .env before starting the VM.
vagrant up
```

Connect to the VM and deploy:

```bash
vagrant ssh
cd /vagrant
make deploy
```

`make deploy` starts PostgreSQL, waits for its health check, applies database migrations, and then builds and starts `api1`, `api2` and `nginx`.

> The project directory is synced one way into the VM. After editing files on the host, run `vagrant rsync` on the host before deploying the changes again.

### Verify the deployment

Run these commands inside the VM unless noted otherwise:

```bash
make status
curl -i http://localhost:8080/healthcheck
```

Check that Nginx distributes requests between both API containers:

```bash
for i in 1 2 3 4; do
  curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/healthcheck
done
docker compose logs --tail 8 nginx
```

The health requests should return `200`; the Nginx access log's `upstream=` field should show both API container addresses. Application logs can be inspected with:

```bash
docker compose logs api1 api2
```

The Postman collection is `postman/OpsFusion-Milestone5.postman_collection.json`. Its requests cover health, student CRUD operations and not-found handling, with assertions for expected status codes and response fields.

### Stop and clean up

Inside the VM, stop the stack and return to the host:

```bash
make stop
exit
```

On the host:

```bash
vagrant halt
```

`make stop` removes the containers and network but keeps the PostgreSQL data volume. To remove the database data, run `docker compose down -v` inside the VM. To remove the VM, run `vagrant destroy` on the host.

### Deployment architecture

<p align="center">
  <img width="607" height="455" alt="Vagrant VM deployment architecture" src="https://github.com/user-attachments/assets/e866acef-e591-467b-8393-b0316e62905b" />

</p>

## Milestone 6: Kubernetes Cluster Setup

### Cluster setup

A three-node Minikube cluster is created with the Docker driver:

```bash
minikube start --nodes=3 --driver=docker
```

The nodes are labelled to separate application, database and supporting workloads:

| Node           | Label                     | Workloads                                 |
| -------------- | ------------------------- | ----------------------------------------- |
| `minikube`     | `type=application`        | Student API                               |
| `minikube-m02` | `type=database`           | PostgreSQL                                |
| `minikube-m03` | `type=dependent_services` | Vault, Argo CD and observability services |

Apply the labels:

```bash
kubectl label node minikube type=application
kubectl label node minikube-m02 type=database
kubectl label node minikube-m03 type=dependent_services
```

## Milestone 7: Kubernetes Application Deployment

The Kubernetes deployment moves the API and PostgreSQL from Docker Compose to the cluster. The API runs with two replicas and a Service; PostgreSQL runs as a StatefulSet with persistent storage. Init containers wait for the database and run Flask migrations before the API starts.

Vault and External Secrets Operator (ESO) manage the database credentials. The Vault KV v2 path is `secret/student-api/database` and contains `POSTGRES_USER` and `POSTGRES_PASSWORD`. ESO syncs these values into the `database-credentials` Secret in the `student-api` namespace.

The application manifests are maintained in `k8s/`:

| Manifest              | Resources                                                                  |
| --------------------- | -------------------------------------------------------------------------- |
| `namespace.yml`       | `student-api` namespace and `ops-fusion` ServiceAccount                    |
| `api.yml`             | API ConfigMap, Deployment, Service and init containers                     |
| `database.yml`        | PostgreSQL ConfigMap, headless Service, StatefulSet and persistent storage |
| `secretstore.yaml`    | ESO SecretStore backed by Vault                                            |
| `externalsecret.yaml` | Syncs database credentials into a Kubernetes Secret                        |

### Deploy the manifests

Ensure the three-node cluster, Vault and ESO are ready. Build or load the API image into Minikube, then apply resources in dependency order:

```bash
minikube image load opsfusion-api:milestone7

kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/secretstore.yaml
kubectl apply -f k8s/externalsecret.yaml
kubectl apply -f k8s/database.yml
kubectl apply -f k8s/api.yml
```

Check the secret synchronization and workload status:

```bash
kubectl get secretstore,externalsecret -n student-api
kubectl get pods,svc,pvc -n student-api -o wide
kubectl rollout status statefulset/postgres -n student-api
kubectl rollout status deployment/student-api -n student-api
```

Forward the API Service and test it:

```bash
kubectl port-forward -n student-api svc/student-api 8080:80
```

In another terminal:

```bash
curl -i http://localhost:8080/healthcheck
curl -i http://localhost:8080/api/v1/students
```

For troubleshooting, inspect pod events and the init-container logs:

```bash
kubectl describe pod -n student-api <pod-name>
kubectl logs -n student-api <pod-name> -c database-migrations
kubectl logs -n student-api <pod-name> -c wait-for-database
kubectl describe externalsecret database-credentials -n student-api
```

Confirm Vault is reachable, the SecretStore is `Ready`, and the ExternalSecret has synced before investigating database credential errors. If a pod is pending, check node labels and available resources.

## Milestone 8: Helm Charts

The application and database are packaged as separate charts under `helm/`:

- **`opsfusion-database`** — PostgreSQL StatefulSet, headless Service, ConfigMap and a 2 Gi persistent volume claim.
- **`opsfusion-api`** — Flask API Deployment, ClusterIP Service and ConfigMap; the Service exposes port `80` and forwards to container port `8000`.

Both charts use the existing `database-credentials` Secret. Init containers wait for PostgreSQL and run database migrations before the API starts.

Build the image for Minikube and install the charts in dependency order:

```bash
minikube image build -t opsfusion-api:milestone7 .

helm upgrade --install opsfusion-database ./helm/opsfusion-database \
  --namespace student-api --create-namespace

helm upgrade --install opsfusion-api ./helm/opsfusion-api \
  --namespace student-api
```

Verify releases and workloads:

```bash
helm list -n student-api
kubectl get pods,deploy,svc,pvc -n student-api
```

Helm supports repeatable upgrades, release history and rollback:

```bash
helm history opsfusion-api -n student-api
helm rollback opsfusion-api <REVISION> -n student-api
```

## Milestone 9: GitOps with Argo CD

Argo CD is installed declaratively with Kustomize. Its workloads are scheduled on the `type=dependent_services` node:

```bash
kubectl apply -k argocd/
kubectl get pods -n argocd -o wide
```

The applications are defined in `argocd/applications.yaml`:

| Argo CD application  | Chart                     | Namespace     |
| -------------------- | ------------------------- | ------------- |
| `opsfusion-api`      | `helm/opsfusion-api`      | `student-api` |
| `opsfusion-database` | `helm/opsfusion-database` | `student-api` |

Both applications use automated synchronization with pruning and self-healing. The GitHub repository is public, so no additional repository credentials are required.

Access the Argo CD UI with port forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080`. Retrieve the initial admin password and change it after the first login:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

The GitOps delivery flow is:

1. GitHub Actions builds, tests and lints the application, then pushes a Docker image tagged with the commit SHA.
2. The workflow updates `helm/opsfusion-api/values.yaml` with the image tag and pushes the change to GitHub.
3. Argo CD detects the Git change and reconciles the cluster to the desired Helm release state.

This is a pull-based deployment model: GitHub Actions does not directly deploy to Kubernetes.

<p align="center">
  <img width="1912" height="933" alt="Argo CD applications synchronized and healthy" src="https://github.com/user-attachments/assets/27010586-783c-40f2-8413-94bae13a9141" />
</p>

# Milestone 10: Setup an Observability Stack

Implemented an observability stack for the OpsFusion Kubernetes environment using Prometheus and Grafana for metrics monitoring, and Grafana Alloy and Loki for centralized application logging.

## 1. Architecture

The monitoring stack runs in the `observability` namespace, while PostgreSQL Exporter runs in the `student-api` namespace.

**Prometheus + Grafana — Metrics Monitoring**

Node Exporter + kube-state-metrics + PostgreSQL Exporter + Blackbox Exporter → Prometheus → Grafana

## 2. Deployment

Create the namespace:

```bash
kubectl apply -f observability/namespace.yaml
```

Deploy the monitoring components:

```bash
# Deploy Prometheus
helm upgrade --install prometheus prometheus-community/prometheus \
  --namespace observability \
  --version 31.0.2 \
  --values observability/prometheus/values.yaml

# Deploy PostgreSQL Exporter
helm upgrade --install postgres-exporter \
  prometheus-community/prometheus-postgres-exporter \
  --namespace student-api \
  --version 8.3.0 \
  --values observability/postgres-exporter/values.yaml

# Deploy Blackbox Exporter
helm upgrade --install blackbox \
  prometheus-community/prometheus-blackbox-exporter \
  --namespace observability \
  --version 12.0.0 \
  --set nodeSelector.type=dependent_services

# Deploy Grafana
helm upgrade --install grafana grafana/grafana \
  --namespace observability \
  --values observability/grafana/values.yaml
```

Prometheus is configured with persistent storage, resource limits, and scraping for Kubernetes and exporter metrics. PostgreSQL Exporter reuses the existing `database-credentials` Kubernetes Secret. Blackbox Exporter probes the Student API, Argo CD, and Vault.

Grafana uses Prometheus as its default data source and is configured with persistent storage and resource limits.

## 3. Accessing Monitoring Tools

**Grafana**

```bash
kubectl port-forward -n observability svc/grafana 3000:80
```

Open [http://localhost:3000](http://localhost:3000).

**Prometheus**

```bash
kubectl port-forward -n observability svc/prometheus-server 9090:80
```

Open [http://localhost:9090](http://localhost:9090) and verify scrape targets under **Status → Targets**.

## 4. Grafana Monitoring Dashboards

The project includes dashboards for Kubernetes node metrics, Kubernetes object state, PostgreSQL performance, endpoint availability, and application error logs.

| Dashboard                   | Data Source         | Grafana Dashboard ID |
| --------------------------- | ------------------- | -------------------- |
| Node Metrics                | Node Exporter       | `1860`               |
| Kubernetes State            | kube-state-metrics  | `13332`              |
| PostgreSQL Metrics          | PostgreSQL Exporter | `9628`               |
| Blackbox (Uptime & Latency) | Blackbox Exporter   | `7587`               |
| Application Error Logs      | Loki                | Custom               |

The following panels provide a closer look at the implemented monitoring metrics. Each includes a brief explanation and an expandable PromQL query.

\<table> \<tr> \<td width="50%" valign="top">

**CPU Utilization**

\<img src="./screenshots/observability/Screenshot%20From%202026-12-05%2018-35-32.png" alt="CPU Utilization" width="100%"/>

Measures CPU utilization for each Kubernetes node.

\<details> \<summary>View PromQL Query\</summary>

```promql
100 * (
  1 - avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

**What it does:** Calculates CPU usage by subtracting the average idle CPU percentage from 100% over a 5-minute window.

\</details> \</td> \<td width="50%" valign="top">

**Memory Utilization**

\<img src="./screenshots/observability/Screenshot%20From%202026-12-05%2018-35-57.png" alt="Memory Utilization" width="100%"/>

Shows memory consumption across Kubernetes nodes.

\<details> \<summary>View PromQL Query\</summary>

```promql
100 * (
  1 - (
    node_memory_MemAvailable_bytes
    /
    node_memory_MemTotal_bytes
  )
)
```

**What it does:** Calculates used memory as a percentage of total memory using available and total memory metrics.

\</details>
\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

**Disk Utilization**

\<img src="./screenshots/observability/Screenshot%20From%202026-12-05%2018-36-28.png" alt="Disk Utilization" width="100%"/>

Tracks filesystem usage across Kubernetes nodes.

\<details> \<summary>View PromQL Query\</summary>

```promql
100 * (
  1 - (
    node_filesystem_avail_bytes
    /
    node_filesystem_size_bytes
  )
)
```

**What it does:** Calculates the percentage of filesystem capacity currently in use.

\</details> \</td> \<td width="50%" valign="top">

**Network Transmit**

\<img src="./screenshots/observability/Screenshot%20From%202026-12-05%2018-36-48.png" alt="Network Transmit" width="100%"/>

Measures outgoing network traffic in bytes per second.

\<details> \<summary>View PromQL Query\</summary>

```promql
sum by (instance) (
  rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|br-.*"}[5m])
)
```

**What it does:** Calculates outgoing network traffic per node over 5 minutes, excluding loopback and common virtual interfaces.

\</details> \</td> \</tr> \<tr> \<td width="50%" valign="top">

**Network Receive**

\<img src="./screenshots/observability/Screenshot%20From%202026-12-05%2018-37-00.png" alt="Network Receive" width="100%"/>

Measures incoming network traffic in bytes per second.

\<details> \<summary>View PromQL Query\</summary>

```promql
sum by (instance) (
  rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|br-.*"}[5m])
)
```

**What it does:** Calculates incoming network traffic per node over 5 minutes, excluding loopback and common virtual interfaces.

\</details> \</td> \<td width="50%" valign="top">

**PostgreSQL Monitoring**

\<img src="./screenshots/observability/Screenshot%20From%202026-12-05%2018-37-21.png" alt="PostgreSQL Monitoring" width="100%"/>

Monitors database connections and transaction activity for `opsfusion`.

\<details> \<summary>Active Database Connections\</summary>

```promql
pg_stat_database_numbackends{datname="opsfusion"}
```

**What it does:** Returns the number of PostgreSQL backends currently connected to the database.

\</details>

\<details> \<summary>Transaction Commits per Second\</summary>

```promql
sum by (datname) (
  rate(pg_stat_database_xact_commit{datname="opsfusion"}[5m])
)
```

**What it does:** Calculates the average rate of committed database transactions per second over 5 minutes.

\</details> \</td> \</tr> \</table>

## 5. Centralized Application Logging

Implemented centralized application logging using Grafana Alloy and Grafana Loki.

**Centralized Logging Architecture**

Student API Pods → Grafana Alloy → Loki → Grafana

Alloy discovers Kubernetes application pods, collects logs from the `api` container in the `student-api` namespace, and forwards them to Loki for storage and querying through Grafana.

**Deploy Loki**

```bash
helm upgrade --install loki grafana/loki \
  --namespace observability \
  --values observability/loki/values.yaml \
  --set minio.enabled=false
```

Loki uses SingleBinary mode, filesystem storage, a 5 Gi persistent volume, and seven-day log retention.

**Deploy Grafana Alloy**

```bash
helm upgrade --install alloy grafana/alloy \
  --namespace observability \
  --values observability/alloy/values.yaml
```

Configure Loki in Grafana using the internal service URL:

```text
http://loki.observability.svc.cluster.local:3100
```

**LogQL Queries**

All Student API logs:

```logql
{namespace="student-api", container="api"}
```

Filter logs containing `INFO`:

```logql
{namespace="student-api", container="api"} |= "INFO"
```

**Centralized Logging Result**



# Milestone 11: Dashboards & Alerts

Implemented Prometheus alert rules and Alertmanager integration with Slack to detect infrastructure issues and application-level failures.

**Alerting Flow:** Student API `/metrics` + Exporters → Prometheus → Alertmanager → Slack `#alerts`.

## 1. Prometheus Alert Rules

The Student API exposes a `/metrics` endpoint with request counts, error counts, and request-duration metrics:

- `http_requests_total`
- `http_request_errors_total`
- `http_request_duration_seconds`

Prometheus scrapes individual API pods through the `student-api` job. Alert rules are maintained in `observability/prometheus/values.yaml` under `serverFiles.alerting_rules.yml`.

| Alert                      | Condition                                                     |
| -------------------------- | ------------------------------------------------------------- |
| `HighCPUUsage`             | CPU usage above 80% for 5 minutes                             |
| `HighDiskUsage`            | Disk usage above 80% for 5 minutes                            |
| `ErrorRateSpike`           | More than 5 server errors in 10 minutes                       |
| `HighLatencyP90/P95/P99`   | Latency above 0.5s / 1s / 2s for 2 minutes                    |
| `HighRequestRate`          | More than 5 requests/second (5-minute average) for 1 minute   |
| `CriticalServiceRestarted` | PostgreSQL, Vault, or Argo CD pod restarted within 10 minutes |

## 2. Slack Notifications

Alertmanager sends firing and resolved alerts to the Slack `#alerts` channel using an Incoming Webhook.

The webhook URL is stored in a Kubernetes Secret rather than committed to Git.

```bash
read -p "Paste Slack webhook URL: " URL

kubectl create secret generic slack-webhook \
  -n observability \
  --from-literal=url="$URL"

unset URL
```

Alertmanager reads the mounted Secret from:

```text
/etc/alertmanager/secrets/slack/url
```

Apply the updated Prometheus configuration:

```bash
helm upgrade prometheus prometheus-community/prometheus \
  --namespace observability \
  --version 31.0.2 \
  --values observability/prometheus/values.yaml
```

## 3. Alert Verification

Send a test alert to Alertmanager:

```bash
kubectl run am-test --rm -it --restart=Never -n observability \
  --image=curlimages/curl -- \
  curl -s -XPOST \
    -H 'Content-Type: application/json' \
    http://prometheus-alertmanager.observability.svc.cluster.local:9093/api/v2/alerts \
    -d '[{"labels":{"alertname":"TestAlert","severity":"info"},"annotations":{"summary":"Test alert","description":"Alertmanager to Slack works."}}]'
```

Check alert states:

```bash
kubectl port-forward -n observability svc/prometheus-server 9191:80
```

Open [http://localhost:9191/alerts](http://localhost:9191/alerts).

### Alerting Screenshots

<table>
<tr>
<td width="50%" valign="top">

<strong>Slack Notifications</strong>

<img src="./screenshots/m11-slack-alerts.png" alt="Slack Notifications" width="100%"/>

</td>
<td width="50%" valign="top">

<strong>Prometheus Alerts</strong>

<img src="./screenshots/m11-prometheus-alerts.png" alt="Prometheus Alerts" width="100%"/>

</td>
</tr>
</table>
---

## Reference

This project follows the practical milestones in the [One2N SRE Bootcamp Exercises](https://one2n.io/sre-bootcamp/sre-bootcamp-exercises).

## Author

**Sandeep Kulkarni**

