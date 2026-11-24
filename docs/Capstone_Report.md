# Capstone Project Report
## End-to-End DevOps Automation Platform

| | |
|---|---|
| **Name** | Amit |
| **Roll No** | 2301010471 |
| **Group** | Group 1 |
| **GitHub** | https://github.com/AMit090912/Capstone-Project---Amit |

---

## 1. Problem Statement

Manual software delivery is slow and error-prone. Developers build, test and deploy by hand, there is no consistent security check, failures are noticed late, and rolling back a bad release takes time and causes downtime.

**Objective:** build one end-to-end DevOps platform that automatically takes an application from a code commit to a production deployment, with version control, CI/CD, containerization, Kubernetes orchestration, infrastructure as code, monitoring, logging, security and an advanced (blue-green) deployment strategy, so that the whole process is reproducible, observable, secure and recoverable.

**Chosen application:** a small *Task Manager REST API* written in Python (Flask). It lets users list, create and read tasks and exposes health, readiness and Prometheus metrics endpoints.

---

## 2. Tools and Technologies

| Area | Tool |
|---|---|
| Version control | Git, GitHub |
| CI/CD | GitHub Actions |
| Application | Python 3.12, Flask, Gunicorn |
| Testing / quality | Pytest, Flake8 |
| Containerization | Docker (multi-stage build), Docker Compose |
| Registry | GitHub Container Registry (GHCR) |
| Orchestration | Kubernetes (kind) |
| Infrastructure as code | Terraform (tehcyx/kind provider) |
| Monitoring | Prometheus, Grafana |
| Logging | Structured JSON logs, kubectl logs |
| Security | Bandit, Trivy, Kubernetes security context, Secrets |
| Deployment strategy | Blue-green with smoke tests and rollback |

---

## 3. Design and Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub Repo]
    GH --> CI[GitHub Actions]
    subgraph Pipeline
      CI --> T[Lint + Bandit + Pytest]
      CI --> V[Terraform validate]
      T --> B[Docker build]
      V --> B
      B --> S[Trivy image scan]
      S --> R[(GHCR registry)]
      R --> D[Blue-green deploy]
    end
    D --> K8s
    subgraph K8s[Kubernetes cluster - namespace capstone]
      SVC[Service task-api] -->|selector color| BLUE[Deployment BLUE]
      SVC -.->|switch| GREEN[Deployment GREEN]
      P[Prometheus] -->|scrape /metrics| SVC
      G[Grafana] --> P
    end
    User[User] --> SVC
```

**Flow:**
1. The developer pushes code to GitHub.
2. GitHub Actions runs linting, a code security scan (Bandit) and unit tests, and validates the Terraform code.
3. A Docker image is built and scanned with Trivy. If no critical vulnerability is found it is pushed to GHCR.
4. The image is deployed to Kubernetes using the blue-green strategy.
5. Prometheus collects metrics from the application; Grafana shows them on a dashboard; alert rules detect downtime and high error rates.
6. Application logs are written as JSON to stdout and read with `kubectl logs`; the pipeline also saves them as an artifact.

**Blue-green deployment design:** two identical deployments (`task-api-blue` and `task-api-green`) exist. The Kubernetes Service sends traffic only to the colour in its selector. A new version is always deployed to the idle colour, tested, and only then does the Service switch to it. The old colour keeps running so a rollback is a single, instant selector change.

---

## 4. Implementation

### 4.1 Version control
All source code, pipeline, Docker, Kubernetes, Terraform and monitoring configurations are stored in one GitHub repository with regular, meaningful commits. A `.gitignore` excludes caches, Terraform state and local secrets.

### 4.2 Application (`app/app.py`)
- Endpoints: `/`, `/health`, `/ready`, `/api/tasks` (GET/POST), `/api/tasks/<id>`, `/metrics`.
- Loads sample data from `sample-data/tasks.json`.
- Exposes Prometheus metrics `app_requests_total` and `app_request_latency_seconds`.
- Writes one structured JSON log line per request.

### 4.3 Containerization (`Dockerfile`)
- Multi-stage build to keep the image small.
- Runs with Gunicorn as a non-root user (UID 1000).
- Docker `HEALTHCHECK` on `/health`.
- `docker-compose.yml` runs the app with Prometheus and Grafana locally.

### 4.4 Infrastructure as code (`terraform/`)
Terraform creates a 2-node kind Kubernetes cluster (1 control-plane, 1 worker) and maps the ports for the app (8080), Prometheus (9090) and Grafana (3000) to the host.

### 4.5 Kubernetes (`k8s/`)
- `namespace.yaml` – `capstone` namespace.
- `deployment.yaml` – template used for blue and green: 2 replicas, liveness and readiness probes, CPU/memory limits, non-root, read-only root filesystem, all capabilities dropped.
- `service.yaml` – NodePort Service whose `color` selector controls live traffic.
- `monitoring/` – Prometheus and Grafana deployments and services.

### 4.6 CI/CD pipeline (`.github/workflows/ci-cd.yml`)

| Job | What it does |
|---|---|
| test | flake8 → Bandit → pytest |
| validate-infra | terraform fmt check and validate |
| build-scan-push | docker build → Trivy scan → push to GHCR |
| deploy | create kind cluster → deploy BLUE → deploy GREEN → rollback test → upload logs |

### 4.7 Monitoring and logging
- Prometheus scrapes `/metrics` every 15 seconds.
- Alert rules: `TaskApiDown` (app unreachable for 1 minute) and `HighErrorRate` (more than 5% 5xx responses).
- Grafana dashboard: app up, requests per second, p95 latency, responses by status code.
- Logs: JSON lines with time, level, method, path, status, duration, version and colour.

### 4.8 Security
- Bandit static code analysis and Trivy image scanning in the pipeline (build fails on critical issues).
- Hardened container and pod security context.
- Grafana password kept in a Kubernetes Secret, never committed to Git.
- Pipeline uses only the built-in `GITHUB_TOKEN`.

### 4.9 Recoverability
- Liveness/readiness probes and 2 replicas give self-healing.
- Automatic rollback when the live smoke test fails after a traffic switch.
- Manual instant rollback with `scripts/rollback.sh`.

---

## 5. Testing

| Test | Tool | Result |
|---|---|---|
| Unit tests (7 tests) | pytest | 7 passed (`logs/test-results.log`) |
| Code style | flake8 | No issues |
| Code security | Bandit | No issues |
| Image vulnerabilities | Trivy | 0 CRITICAL |
| Terraform | terraform validate | Configuration is valid |
| Container smoke test | `scripts/smoke-test.sh` | /health, /ready, /api/tasks OK |
| Blue deployment | `scripts/deploy.sh` | Passed (`logs/deploy-blue.log`) |
| Green deployment + traffic switch | `scripts/deploy.sh` | Passed (`logs/deploy-green.log`) |
| Rollback | `scripts/rollback.sh` | Traffic moved back from green to blue |
| Monitoring | Prometheus | Target `up`, 2 alert rules loaded |
| Dashboard | Grafana | *Task API Dashboard* provisioned |

---

## 6. Screenshots / Results

> Add your screenshots below each heading.

1. **GitHub repository and commit history**
   *[Screenshot: repository home page and the Commits page]*

2. **GitHub Actions pipeline – all jobs green**
   *[Screenshot: Actions tab → latest run showing test, validate-infra, build-scan-push, deploy]*

3. **Unit tests and security scans in the pipeline**
   *[Screenshot: test job log showing pytest passed and Bandit result; Trivy step showing 0 CRITICAL]*

4. **Image in GitHub Container Registry**
   *[Screenshot: Packages → task-api]*

5. **Terraform apply creating the cluster**
   *[Screenshot: `terraform apply` output and `kubectl get nodes`]*

6. **Blue deployment**
   *[Screenshot: `./scripts/deploy.sh` output and `curl localhost:8080` showing color blue]*

7. **Green deployment (traffic switch)**
   *[Screenshot: deploy output and `curl localhost:8080` showing color green]*

8. **Rollback**
   *[Screenshot: `./scripts/rollback.sh` output and curl showing blue again]*

9. **Kubernetes resources**
   *[Screenshot: `kubectl -n capstone get all`]*

10. **Prometheus targets and alerts**
    *[Screenshot: localhost:9090 → Status → Targets, and the Alerts page]*

11. **Grafana dashboard**
    *[Screenshot: localhost:3000 → Task API Dashboard]*

12. **Application logs**
    *[Screenshot: `kubectl -n capstone logs -l app=task-api --tail=20`]*

---

## 7. Conclusion

This project delivers a working, end-to-end DevOps platform. Every push to GitHub is automatically linted, tested, security-scanned, built into a Docker image, scanned again, pushed to a registry and deployed to Kubernetes using a blue-green strategy. The cluster itself is created with Terraform, so the environment is reproducible. Prometheus, Grafana and structured logs make the system observable, while probes, automatic rollback and the always-ready previous colour make it recoverable with zero downtime.

**Learning outcomes:** CI/CD design with GitHub Actions, writing secure Dockerfiles, Kubernetes deployments and services, infrastructure as code with Terraform, monitoring with Prometheus/Grafana, and zero-downtime release strategies.

**Future scope:** deploy to a managed cloud cluster (EKS/AKS/GKE), add a database, centralised logging with Loki or ELK, and GitOps with Argo CD.
