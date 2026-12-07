<div align="center">

# OpsFusion Platform

**An end-to-end DevOps system that unifies CI/CD, containerization, Kubernetes orchestration, GitOps deployments and observability into one automated workflow, from development to production.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

[Architecture](#architecture) •
[Project Structure](#project-structure) •
[Local Development](#local-development) •
[CI Pipeline](#ci-pipeline) •
[Vagrant Deployment](#vagrant-deployment) •
[Kubernetes](#kubernetes) •
[Helm](#helm-charts) •
[GitOps](#gitops-with-argo-cd) •
[Observability](#observability)

</div>

This project follows the [One2N SRE Bootcamp Exercises](https://one2n.io/sre-bootcamp/sre-bootcamp-exercises), taking a Student REST API from local development to a production-style Kubernetes environment through eleven hands-on milestones.

---

## Architecture

<div align="center">

<img width="1551" height="1014" alt="architecture" src="https://github.com/user-attachments/assets/5e2281bd-5853-466b-9195-e021b106e1fb" />

</div>

| Layer | Tools |
|---|---|
| Application | Python, Flask, Flask-SQLAlchemy, Flask-Migrate / Alembic |
| Database | SQLite (plain local run), PostgreSQL 16 (containers and Kubernetes) |
| Containers | Docker, Docker Compose, Nginx |
| CI | GitHub Actions (self-hosted runner), Ruff, Docker Buildx, Docker Hub |
| Orchestration | Kubernetes (3-node Minikube), Helm |
| GitOps | Argo CD (installed with Kustomize) |
| Secrets | Vault, External Secrets Operator (ESO) |
| Observability | Prometheus, Alertmanager, Grafana, Loki, Grafana Alloy, Node Exporter, kube-state-metrics, PostgreSQL Exporter, Blackbox Exporter |
| Provisioning | Vagrant, VirtualBox, Bash |

---

## Project Structure

```text
OpsFusion-Platform/
├── .github/workflows/ci.yml            # CI pipeline (self-hosted runner)
├── app/                                # Flask REST API
│   ├── app.py
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── Makefile
│   ├── requirements.txt
│   └── test_*.py                       # Unit tests
├── migrations/                         # Flask-Migrate / Alembic
│   └── versions/
│       └── 714610d08115_create_students_table.py
├── k8s/                                # Raw manifests (Milestone 7)
│   ├── namespace.yml
│   ├── api.yml
│   ├── database.yml
│   ├── secretstore.yaml
│   └── externalsecret.yaml
├── helm/
│   ├── opsfusion-api/                  # Chart.yaml, values.yaml, templates/
│   └── opsfusion-database/             # Chart.yaml, values.yaml, templates/
├── argocd/                             # Kustomize install + applications.yaml
├── observability/
│   ├── namespace.yaml
│   ├── prometheus/values.yaml          # Scrape config, alert rules, Alertmanager
│   ├── grafana/values.yaml
│   ├── postgres-exporter/values.yaml
│   ├── loki/values.yaml
│   └── alloy/values.yaml
├── scripts/provision.sh                # Vagrant VM provisioning
├── postman/OpsFusion-Milestone5.postman_collection.json
├── screenshots/                        # Dashboard and alert screenshots
├── Vagrantfile
├── docker-compose.yml
├── Dockerfile
├── Makefile
├── .env.example
├── .gitignore
└── README.md
```

---

## Local Development

*Milestones 1–3: REST API, containerization, PostgreSQL and migrations.*

### REST API

A Flask REST API for managing student records, with versioned endpoints under `/api/v1`, a health check that queries the database, environment-based configuration and application logging.

| Method | Endpoint | Description | Success |
|---|---|---|---|
| `GET` | `/healthcheck` | Check application health | `200` |
| `POST` | `/api/v1/students` | Create a student | `201` |
| `GET` | `/api/v1/students` | List all students | `200` |
| `GET` | `/api/v1/students/<id>` | Get a student by ID | `200` |
| `PUT` | `/api/v1/students/<id>` | Update a student | `200` |
| `DELETE` | `/api/v1/students/<id>` | Delete a student | `204` |

Requesting a student that does not exist returns `404 Not Found`.

| Environment | Base URL |
|---|---|
| Local / Docker / Compose | `http://localhost:8000` |
| Vagrant VM (via Nginx) | `http://localhost:8080` |
| Kubernetes (via port-forward) | `http://localhost:8080` |

```bash
curl http://localhost:8000/healthcheck                                   # {"status": "ok"}

curl -X POST http://localhost:8000/api/v1/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Sandeep","email":"sandeep@example.com","age":22}'

curl http://localhost:8000/api/v1/students
curl http://localhost:8000/api/v1/students/1
curl -X PUT http://localhost:8000/api/v1/students/1 \
  -H "Content-Type: application/json" -d '{"age":23}'
curl -X DELETE http://localhost:8000/api/v1/students/1
```

### Run with Python

```bash
git clone https://github.com/Sandeepkulkarni77/OpsFusion-Platform.git
cd OpsFusion-Platform
python3 -m venv venv && source venv/bin/activate
pip install -r app/requirements.txt
cd app && python app.py            # http://localhost:8000
```

### Run with Docker

The image is built from `python:3.12-slim`, installs `app/requirements.txt`, exposes port `8000` and starts `python app.py`.

```bash
docker build -t opsfusion-api:1.0.0 .
docker run -d --name opsfusion-api -p 8000:8000 opsfusion-api:1.0.0
docker logs opsfusion-api
docker stop opsfusion-api && docker rm opsfusion-api
```

Makefile shortcuts: `make build`, `make run`, `make stop`.

### Run with Docker Compose and PostgreSQL

`docker-compose.yml` defines two services: `db` (PostgreSQL 16) and `api` (Flask). The API reads its connection string from `DATABASE_URL`, assembled from variables in a git-ignored `.env` file (`.env.example` is provided):

```env
POSTGRES_DB=opsfusion
POSTGRES_USER=opsfusion
POSTGRES_PASSWORD=localdevpassword
```

| Command | Description |
|---|---|
| `make db-start` | Start the PostgreSQL container |
| `make db-migrate` | Apply pending database migrations |
| `make api-build` | Build the API image |
| `make api-run` | Start PostgreSQL, run migrations, then start the API |

```bash
make api-run
docker compose ps                  # opsfusion-platform-api-1 and opsfusion-platform-db-1 running
curl http://localhost:8000/healthcheck
```

### Database Migrations

[Flask-Migrate](https://flask-migrate.readthedocs.io/) and Alembic manage the schema. Migration files live in `migrations/` and are committed to Git so every environment reproduces the same schema.

```bash
flask --app app.app db init                           # one-time setup
flask --app app.app db migrate -m "create students table"
flask --app app.app db upgrade
```

Workflow: modify the SQLAlchemy model → `db migrate` → review the generated migration → `db upgrade`.

---

## CI Pipeline

*Milestone 4, extended by Milestone 9: GitHub Actions on a self-hosted runner.*

The workflow in `.github/workflows/ci.yml` runs on a self-hosted Ubuntu x64 runner (`runs-on: self-hosted`). It triggers on pushes to `main` that touch `app/**`, and can also be started manually with `workflow_dispatch`.

```text
git push → Checkout → Build → Test → Lint → Docker Buildx → Docker Hub login
        → Build & push image (tagged with the Git commit SHA)
        → Update image tag in helm/opsfusion-api/values.yaml and push to GitHub
        → Argo CD detects the change and deploys it
```

| Stage | Details |
|---|---|
| Build | `make build` installs application dependencies |
| Test | `make test` → `python3 -m unittest discover -s app -p "test_*.py"` |
| Lint | `make lint` runs Ruff |
| Image | `docker/build-push-action@v6` with `file: app/Dockerfile`, pushed to Docker Hub |
| Auth | `docker/login-action@v3` using the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` (never hardcoded) |

<div align="center">

<h3>CI Pipeline Execution</h3>

<img width="1528" height="817" alt="image" src="https://github.com/user-attachments/assets/a627d32b-6ed7-41b4-863e-4fdf610cd42f" />

</div>

---

## Vagrant Deployment

*Milestone 5: deploy the API and its dependencies on a VM treated as bare metal.*

A Bash script (`scripts/provision.sh`) provisions an Ubuntu VM (`bento/ubuntu-22.04`) with Docker, the Docker Compose plugin and Make. Docker Compose then runs PostgreSQL (persistent volume), two API instances (`api1`, `api2`) and Nginx, which round-robins requests between them. A Makefile wraps deployment, status, logs and cleanup.

<div align="center">

<h3>Deployment Architecture</h3>

<img width="607" height="455" alt="image" src="https://github.com/user-attachments/assets/e866acef-e591-467b-8393-b0316e62905b" />

</div>

**Prerequisites:** VirtualBox, Vagrant, host port `8080` free, about 2 GB of free RAM, and Postman (or Node.js for `newman`). Tested with VirtualBox 7.2.6, Vagrant 2.4.9, Docker 29.9.3, Docker Compose v5.7.0 and GNU Make 4.3.

### Deploy

```bash
# On the host, from the project root: set POSTGRES_PASSWORD before booting the VM,
# because the project folder is copied into the VM at boot.
cp .env.example .env
vagrant up                         # first run downloads the box and provisions the VM

vagrant ssh
cd /vagrant
make deploy                        # PostgreSQL → health check → migrations → api1, api2, nginx
```

> The project is synced into the VM with one-way rsync. After editing files on the host, run `vagrant rsync` before deploying again.

### Verify

Run inside the VM:

```bash
make status                        # same as: docker compose ps
curl -i http://localhost:8080/healthcheck          # HTTP 200 OK

# Load balancing: the upstream address in the Nginx log should alternate between two containers
for i in 1 2 3 4; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/healthcheck; done
docker compose logs --tail 8 nginx
docker compose logs api1 api2
```

```text
nginx-1  | 10.0.2.2 - GET /healthcheck HTTP/1.1 upstream=172.18.0.3:8000 status=200
nginx-1  | 10.0.2.2 - GET /healthcheck HTTP/1.1 upstream=172.18.0.4:8000 status=200
```

IPs will differ on your machine; what matters is that two addresses alternate. Because Vagrant forwards host port `8080` into the VM, the same base URL also works from the host.

**Postman:** import `postman/OpsFusion-Milestone5.postman_collection.json`, set the base URL to `http://localhost:8080` and run the requests in order. The collection covers health check, create, list, get, update, delete and not-found handling, with assertions on status codes and selected response fields.

<details>
<summary><b>Troubleshooting</b></summary>

| Problem | Fix |
|---|---|
| `vagrant up` says "Machine already provisioned" but `docker` is missing in the VM | Run `vagrant provision` on the host |
| `make deploy` fails because `.env` is missing or a variable is unset | Create `.env` on the host, run `vagrant rsync`, deploy again |
| `vagrant up` fails because port 8080 is in use | Free the port (e.g. `docker compose down` for an earlier local stack) and retry |
| Host changes are not visible in the VM | Run `vagrant rsync` on the host |
| VirtualBox cannot load its kernel module (`Key was rejected by service`) | Secure Boot is blocking the unsigned module: enroll the signing key with `mokutil --import` and reboot, or disable Secure Boot module validation |

</details>

<details>
<summary><b>Cleanup</b></summary>

```bash
make stop                          # inside the VM: docker compose down, keeps the PostgreSQL volume
exit
vagrant halt                       # on the host: stop the VM
```

Run `docker compose down -v` inside the VM instead of `make stop` to also delete the database data. Run `vagrant destroy` on the host to remove the VM; your repository files are not affected.

</details>

---

## Kubernetes

*Milestones 6–7: a three-node Minikube cluster hosting the API, PostgreSQL and Vault-managed secrets.*

### Cluster

```bash
minikube start --nodes=3 --driver=docker

kubectl label node minikube     type=application
kubectl label node minikube-m02 type=database
kubectl label node minikube-m03 type=dependent_services

kubectl get nodes --show-labels
```

| Node | Label | Workloads |
|---|---|---|
| `minikube` | `type=application` | Student API |
| `minikube-m02` | `type=database` | PostgreSQL |
| `minikube-m03` | `type=dependent_services` | Vault, Argo CD, observability stack and other supporting services |

```text
Client / Postman
      |
Service student-api:80
      |
Student API Deployment (2 replicas, application node)
      |  init containers: wait for PostgreSQL → run Flask migrations
      |
Service → PostgreSQL StatefulSet + PVC (database node)

Vault (vault ns) → ESO (external-secrets ns) → SecretStore / ExternalSecret
                 → database-credentials Secret (student-api ns)
```

### Manifests (`k8s/`)

| File | Resources |
|---|---|
| `namespace.yml` | `student-api` namespace and `ops-fusion` ServiceAccount |
| `api.yml` | API ConfigMap, Deployment and Service, with database-wait and migration init containers |
| `database.yml` | PostgreSQL ConfigMap, headless Service, StatefulSet and persistent storage |
| `secretstore.yaml` | ESO SecretStore pointing at Vault |
| `externalsecret.yaml` | Syncs database credentials from Vault into a Kubernetes Secret |

**Prerequisites:** the labeled cluster above; `kubectl`, Docker and Minikube; Vault and ESO installed and configured in their own namespaces; Vault KV v2 path `secret/student-api/database` holding `POSTGRES_USER` and `POSTGRES_PASSWORD`; and the API image `opsfusion-api:milestone7` available to Minikube (`minikube image load opsfusion-api:milestone7`). Never commit `.env` files, Vault tokens or credentials.

### Deploy and Verify

```bash
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/secretstore.yaml
kubectl apply -f k8s/externalsecret.yaml
kubectl apply -f k8s/database.yml
kubectl apply -f k8s/api.yml

kubectl get secretstore,externalsecret -n student-api
kubectl get pods,svc,pvc -n student-api -o wide
kubectl rollout status statefulset/postgres -n student-api
kubectl rollout status deployment/student-api -n student-api

kubectl port-forward -n student-api svc/student-api 8080:80
curl -i http://localhost:8080/healthcheck           # in a second terminal
curl -i http://localhost:8080/api/v1/students
```

Use the existing Postman collection to exercise the remaining CRUD endpoints.

<details>
<summary><b>Troubleshooting and cleanup</b></summary>

```bash
kubectl describe pod -n student-api <pod-name>
kubectl logs -n student-api <pod-name> -c wait-for-database
kubectl logs -n student-api <pod-name> -c database-migrations
kubectl describe externalsecret database-credentials -n student-api
```

Confirm Vault is reachable, the SecretStore is `Ready` and the ExternalSecret has synced before debugging credentials. For a pending pod, check node labels and available resources.

```bash
kubectl delete -f k8s/api.yml -f k8s/database.yml -f k8s/externalsecret.yaml \
               -f k8s/secretstore.yaml -f k8s/namespace.yml
```

Deleting the database PVC may delete its data. Do not delete the namespace if you need to retain it.

</details>

---

## Helm Charts

*Milestone 8: the API and database are packaged as two independent Helm releases.*

| Chart | Resources |
|---|---|
| `opsfusion-database` | PostgreSQL StatefulSet with a 2 Gi PVC, headless Service `postgres-headless`, ConfigMap |
| `opsfusion-api` | Deployment with 2 replicas, ClusterIP Service `student-api` (port 80 → container port 8000), ConfigMap, and init containers that wait for PostgreSQL and run migrations |

Credentials come from the `database-credentials` Secret synced by Vault and ESO (Milestone 7), so the Vault/ESO resources in `k8s/` remain in place.

**Prerequisites:** a running cluster, Helm, the synced `database-credentials` Secret (`kubectl get secret database-credentials -n student-api`), and labeled nodes (`kubectl get nodes -L type`). The API chart uses `opsfusion-api:milestone7` with `IfNotPresent`; build it into Minikube with:

```bash
minikube image build -t opsfusion-api:milestone7 .
```

### Deploy

Deploy the database first, then the API:

```bash
helm upgrade --install opsfusion-database ./helm/opsfusion-database \
  --namespace student-api --create-namespace
kubectl rollout status statefulset/postgres -n student-api

helm upgrade --install opsfusion-api ./helm/opsfusion-api --namespace student-api
kubectl rollout status deployment/student-api -n student-api
```

Expected state: PostgreSQL `1/1 Running`, two Student API pods `1/1 Running`, PVC `Bound`.

```bash
helm list -n student-api
kubectl get pods,deploy,svc,pvc -n student-api
kubectl port-forward svc/student-api 8080:80 -n student-api
curl http://127.0.0.1:8080/healthcheck             # {"status": "ok"}
```

### Upgrade, Rollback and Debugging

```bash
helm upgrade opsfusion-api ./helm/opsfusion-api --namespace student-api
helm status opsfusion-api -n student-api
helm history opsfusion-api -n student-api
helm rollback opsfusion-api <REVISION> -n student-api

helm lint ./helm/opsfusion-api ./helm/opsfusion-database
helm template opsfusion-api ./helm/opsfusion-api
kubectl logs <POD_NAME> -n student-api -c api
kubectl logs postgres-0 -n student-api
```

---

## GitOps with Argo CD

*Milestone 9: pull-based continuous deployment.*

GitHub Actions builds and publishes versioned images, GitHub remains the single source of truth for the desired state, and Argo CD continuously reconciles the cluster with the Helm charts in the repository. CI never deploys to Kubernetes directly.

### Install

Argo CD is installed declaratively with Kustomize, and all seven of its workloads run on the `type=dependent_services` node.

```bash
kubectl apply -k argocd/
kubectl get pods -n argocd -o wide

kubectl port-forward svc/argocd-server -n argocd 8080:443       # https://localhost:8080
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d; echo              # login: admin
```

Change the initial admin password after logging in.

### Applications

`argocd/applications.yaml` declares both applications. They use automated sync with pruning and self-healing, and need no repository credentials because the repository is public.

| Application | Chart | Namespace |
|---|---|---|
| `opsfusion-api` | `helm/opsfusion-api` | `student-api` |
| `opsfusion-database` | `helm/opsfusion-database` | `student-api` |

<div align="center">

<h3>Argo CD Applications: Synced and Healthy</h3>

<img width="1912" height="933" alt="Argo CD Applications - Synced and Healthy" src="https://github.com/user-attachments/assets/27010586-783c-40f2-8413-94bae13a9141" />

</div>

```bash
kubectl get applications -n argocd
kubectl get pods -n student-api -o wide
kubectl get deployment student-api -n student-api \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="api")].image}{"\n"}'     # deployed image
```

---

## Observability

*Milestones 10–11: metrics, logs, dashboards and Slack alerting.*

Everything runs in the `observability` namespace on the `type=dependent_services` node, except PostgreSQL Exporter, which runs next to the database in `student-api`.

```text
Metrics:  Node Exporter · kube-state-metrics · PostgreSQL Exporter · Blackbox Exporter · API /metrics
              → Prometheus → Grafana
                          → Alertmanager → Slack #alerts
Logs:     Student API pods → Grafana Alloy → Loki → Grafana
```

| Component | Responsibility |
|---|---|
| Prometheus | Collects and stores time-series metrics (persistent storage, resource limits) |
| Alertmanager | Routes firing and resolved alerts to Slack |
| Grafana | Dashboards and log exploration, with Prometheus as default data source |
| Node Exporter | Linux host metrics |
| kube-state-metrics | Kubernetes object and workload state |
| PostgreSQL Exporter | Database metrics, using the existing `database-credentials` Secret |
| Blackbox Exporter | HTTP availability probes for the Student API, Argo CD and Vault |
| Grafana Loki | Log storage: SingleBinary mode, 5 Gi PVC, filesystem storage, 7-day retention |
| Grafana Alloy | Discovers pods in `student-api`, collects logs from the `api` container with `loki.source.kubernetes` and forwards them with `loki.write` |

### Deploy

Charts come from the `prometheus-community` and `grafana` Helm repositories.

```bash
kubectl apply -f observability/namespace.yaml

helm upgrade --install prometheus prometheus-community/prometheus \
  --namespace observability --version 31.0.2 --values observability/prometheus/values.yaml

helm upgrade --install postgres-exporter prometheus-community/prometheus-postgres-exporter \
  --namespace student-api --version 8.3.0 --values observability/postgres-exporter/values.yaml

helm upgrade --install blackbox prometheus-community/prometheus-blackbox-exporter \
  --namespace observability --version 12.0.0 --set nodeSelector.type=dependent_services

helm upgrade --install grafana grafana/grafana \
  --namespace observability --values observability/grafana/values.yaml

helm upgrade --install loki grafana/loki \
  --namespace observability --values observability/loki/values.yaml --set minio.enabled=false

helm upgrade --install alloy grafana/alloy \
  --namespace observability --values observability/alloy/values.yaml
```

### Access

```bash
kubectl port-forward -n observability svc/grafana 3000:80              # http://localhost:3000
kubectl port-forward -n observability svc/prometheus-server 9090:80    # http://localhost:9090
```

In Prometheus, open **Status → Targets** to confirm the scrape targets: Kubernetes API server, nodes, cAdvisor, pods and service endpoints, plus Node Exporter, PostgreSQL Exporter and the Blackbox probes.

### Metrics Dashboards

<div align="center">

<h3>Kubernetes Infrastructure</h3>

</div>

| CPU Utilization | Memory Utilization | Disk Utilization |
|:---:|:---:|:---:|
| ![CPU Utilization](screenshots/observability/Screenshot%20From%202026-12-05%2018-35-32.png) | ![Memory Utilization](screenshots/observability/Screenshot%20From%202026-12-05%2018-35-57.png) | ![Disk Utilization](screenshots/observability/Screenshot%20From%202026-12-05%2018-36-28.png) |

| Network Transmit | Network Receive | PostgreSQL Monitoring |
|:---:|:---:|:---:|
| ![Network Transmit](screenshots/observability/Screenshot%20From%202026-12-05%2018-36-48.png) | ![Network Receive](screenshots/observability/Screenshot%20From%202026-12-05%2018-37-00.png) | ![PostgreSQL Monitoring](screenshots/observability/Screenshot%20From%202026-12-05%2018-37-21.png) |

<details>
<summary><b>PromQL behind each panel</b></summary>

**CPU utilization (% per node)**

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

**Memory utilization (%)**

```promql
100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))
```

**Disk utilization (%)**

```promql
100 * (1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes))
```

**Network transmit / receive (bytes per second)**

```promql
sum by (instance) (rate(node_network_transmit_bytes_total{device!~"lo|veth.*|docker.*|br-.*"}[5m]))
sum by (instance) (rate(node_network_receive_bytes_total{device!~"lo|veth.*|docker.*|br-.*"}[5m]))
```

**PostgreSQL: active connections and commits per second**

```promql
pg_stat_database_numbackends{datname="opsfusion"}
sum by (datname) (rate(pg_stat_database_xact_commit{datname="opsfusion"}[5m]))
```

</details>

### Imported Dashboards

Import via Grafana → Dashboards → New → Import, enter the ID and select the Prometheus data source.

| Dashboard | Source | Grafana ID |
|---|---|---|
| Node metrics | Node Exporter | 1860 |
| Kube-state metrics | kube-state-metrics | 13332 |
| DB metrics | PostgreSQL Exporter | 9628 |
| Blackbox (uptime, latency) | Blackbox Exporter | 7587 |
| Application error logs | Loki | custom |

| Node | Kube-state | DB |
|:---:|:---:|:---:|
| ![Node](screenshots/node-dashboard.png) | ![Kube-state](screenshots/kube-state-dashboard.png) | ![DB](screenshots/db-dashboard.png) |

| Blackbox | Error logs |
|:---:|:---:|
| ![Blackbox](screenshots/blackbox-dashboard.png) | ![Error logs](screenshots/error-logs-dashboard.png) |

### Centralized Logging

Add Loki in Grafana under **Connections → Data Sources → Add data source → Loki** with the URL `http://loki.observability.svc.cluster.local:3100`. Alloy pushes to `http://loki.observability.svc.cluster.local:3100/loki/api/v1/push`.

Query logs in Grafana Explore with LogQL:

```logql
{namespace="student-api", container="api"}
{namespace="student-api", container="api"} |= "INFO"
{namespace="student-api"} |~ `(?i)error|exception|traceback|" [45][0-9]{2} -`    # error-logs dashboard panel
```

```bash
kubectl get pods,statefulsets,svc -n observability
kubectl logs -n observability deployment/alloy -c alloy --since=5m
```

<div align="center">

<h3>Centralized Logging</h3>

![Centralized Logging](screenshots/observability/centralized%20logging)

</div>

### Alerting

The API exposes `/metrics` (`http_requests_total`, `http_request_errors_total`, `http_request_duration_seconds`), which Prometheus scrapes from each pod through the `student-api` job. Alert rules live in `observability/prometheus/values.yaml` under `serverFiles.alerting_rules.yml`.

| Alert | Condition |
|---|---|
| `HighCPUUsage` | CPU > 80% for 5m |
| `HighDiskUsage` | Disk > 80% for 5m |
| `ErrorRateSpike` | More than 5 server errors in 10m |
| `HighLatencyP90` / `P95` / `P99` | > 0.5s / 1s / 2s for 2m |
| `HighRequestRate` | > 5 req/s (5-minute average) for 1m |
| `CriticalServiceRestarted` | Postgres, Vault or Argo CD pod restarted in 10m |

**Slack notifications:** create a Slack app with Incoming Webhooks and add a webhook for `#alerts`. Store the URL as a Secret so it never reaches Git. Alertmanager mounts it, reads `/etc/alertmanager/secrets/slack/url`, and posts firing and resolved alerts.

```bash
read -p "Paste Slack webhook URL: " URL
kubectl create secret generic slack-webhook -n observability --from-literal=url="$URL"
unset URL && clear

helm upgrade prometheus prometheus-community/prometheus \
  --namespace observability --version 31.0.2 --values observability/prometheus/values.yaml
```

**Test the pipeline:**

```bash
kubectl run am-test --rm -it --restart=Never -n observability --image=curlimages/curl -- \
  curl -s -XPOST -H 'Content-Type: application/json' \
  http://prometheus-alertmanager.observability.svc.cluster.local:9093/api/v2/alerts \
  -d '[{"labels":{"alertname":"TestAlert","severity":"info"},"annotations":{"summary":"Test alert","description":"Alertmanager to Slack works."}}]'

kubectl port-forward -n observability svc/prometheus-server 9191:80    # http://localhost:9191/alerts
```

| Slack Alerts | Prometheus Alerts |
|:---:|:---:|
| ![Slack alerts](screenshots/m11-slack-alerts.png) | ![Prometheus alerts](screenshots/m11-prometheus-alerts.png) |
