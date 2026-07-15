# Subscription Tracker — Kubernetes Deployment

A production-style Kubernetes deployment of a full-stack MERN subscription tracking application, built end-to-end on a local `kind` (Kubernetes IN Docker) cluster. This project was built to demonstrate hands-on, practical Kubernetes competency across deployment, autoscaling, and reliability engineering — not just YAML familiarity, but the debugging, failure recovery, and operational judgment that comes with running real workloads.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Phase 1: Foundations](#phase-1-foundations)
- [Phase 2: Scalability](#phase-2-scalability)
- [Phase 3: Reliability](#phase-3-reliability)
- [Monitoring (In Progress)](#monitoring-in-progress)
- [Key Engineering Decisions](#key-engineering-decisions)
- [Incidents & Debugging Log](#incidents--debugging-log)
- [Setup & Local Development](#setup--local-development)
- [Future Work](#future-work)

---

## Architecture Overview

```
                        ┌─────────────────────────────┐
                        │      kind Cluster (k8s)     │
                        │                              │
   Browser  ──────────► │  frontend (nginx, 2 pods)    │
                        │        │                     │
                        │        ▼ (Service DNS)       │
                        │  backend (Node/Express,      │
                        │  2–6 pods, HPA-managed)       │
                        │        │                     │
                        └────────┼─────────────────────┘
                                 ▼
                        MongoDB Atlas (external, cloud-hosted)
```

- **Frontend**: React app built with Vite, served via Nginx, reverse-proxying `/api/` calls to the backend Service.
- **Backend**: Node.js/Express REST API handling auth, subscriptions, and user management, connected to MongoDB Atlas.
- **Database**: MongoDB Atlas (managed, external to the cluster).
- **Cluster**: Local `kind` cluster used to simulate a real Kubernetes environment for development and demonstration.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Nginx |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB Atlas |
| Auth / Security | JWT, Arcjet (rate limiting & bot detection) |
| Async Jobs | Upstash QStash |
| Email | Nodemailer |
| Container Orchestration | Kubernetes (via `kind`) |
| Autoscaling | Horizontal Pod Autoscaler (HPA) + metrics-server |
| Monitoring | Prometheus, Grafana, Alertmanager (via `kube-prometheus-stack` Helm chart) |
| Load Testing | `hey` |

---

## Project Structure

```
k8s/
├── backend/
│   └── .env
├── frontend/
│   └── .env
├── backend-deployment.yaml
├── backend-pdb.yaml
├── backend-servicemonitor.yaml
├── frontend-deployment.yaml
├── prometheus-rbac.yaml
└── services.yaml
```

---

## Phase 1: Foundations

Establishing a working, correctly networked deployment from scratch.

**What was built:**
- Local `kind` cluster (`kind-config.yaml`) with control-plane and worker node roles.
- Docker images for frontend and backend, loaded directly into the cluster with `kind load docker-image`.
- Separate Kubernetes Secrets for backend and frontend environment variables (`backend-env`, `frontend-env`), generated via `kubectl create secret --from-env-file`.
- Deployments for both services, with explicit `imagePullPolicy: IfNotPresent` (required for `kind`, which doesn't pull from a remote registry by default) and defined `resources.requests` / `resources.limits`.
- Services: `ClusterIP` for the backend (internal-only, never exposed to the internet by design) and `NodePort` for the frontend (reachable externally via `kubectl port-forward` in local dev).

**Result:** frontend successfully proxies API requests to the backend, which connects to MongoDB Atlas — a complete, working request path from browser to database.

---

## Phase 2: Scalability

Proving the deployment can respond to real load automatically, not just run statically.

**What was built:**
- `metrics-server` installed (with the `--kubelet-insecure-tls` flag required for `kind`'s self-signed certs) to enable resource-based autoscaling.
- A **Horizontal Pod Autoscaler** targeting the backend Deployment: `min=2`, `max=6`, target CPU utilization `50%`.
- A DB-aware `/health` endpoint (checks live `mongoose.connection.readyState`, not just process uptime) wired into both:
  - **Readiness probe** — prevents a pod from receiving traffic before its DB connection is live.
  - **Liveness probe** — restarts a pod only if it's genuinely unresponsive, decoupled from transient DB issues.

**Proof of concept — live load test:**

Using `hey` to fire 100 concurrent requests at the (bcrypt-hashing) sign-in endpoint for 90 seconds:

```
TARGETS        REPLICAS
cpu: 16%/50%   2
cpu: 217%/50%  2
cpu: 256%/50%  4
cpu: 257%/50%  6   ← scaled to max under sustained load
cpu: 136%/50%  6
cpu: 95%/50%   6
cpu: 77%/50%   6   ← stabilization window holding before scale-down
```

Followed by a full scale-down back to 2 replicas once load stopped and the default 5-minute stabilization window elapsed — confirming the complete autoscaling loop (idle → detect load → scale up → absorb load → scale down) works as designed.

---

## Phase 3: Reliability

Proving the deployment survives failure and bad changes gracefully — not just that it runs, but that it recovers.

**What was built:**

### Rolling Updates & Rollback
Kubernetes' default rolling update strategy was verified directly by deploying a deliberately broken image tag (`v99`, which doesn't exist):

- Existing healthy pods were **never killed** — Kubernetes correctly refused to terminate working pods until replacements were confirmed ready, meaning the application experienced **zero downtime** despite the bad deploy.
- The new pod cycled through `ErrImagePull` / `ImagePullBackOff` with exponential retry backoff.
- `kubectl rollout undo` cleanly reverted the Deployment, and `kubectl rollout history` (with meaningful `--change-cause` annotations) preserved a readable audit trail of what changed and when.

### Namespaces
All application resources were migrated from `default` into a dedicated `subscription-tracker` namespace, with monitoring tooling isolated in its own `monitoring` namespace — separating application workloads from observability infrastructure, as is standard practice in production clusters.

### PodDisruptionBudget
A `PodDisruptionBudget` (`minAvailable: 1`) was applied to the backend Deployment, guaranteeing at least one pod remains available during any voluntary disruption (e.g., node maintenance). Verified via `kubectl get pdb`, confirming Kubernetes correctly computed `ALLOWED DISRUPTIONS: 1` against the 2-replica baseline.

> Note: a live node-drain test was not performed, since this cluster runs single-node — draining the only node would not meaningfully demonstrate pod redistribution. The PDB configuration itself was verified as correctly computed and enforced.

### RBAC (Role-Based Access Control)
A dedicated `ServiceAccount`, `ClusterRole`, and `ClusterRoleBinding` were created to scope Prometheus's cluster permissions to exactly what's required for service discovery — read-only (`get`, `list`, `watch`) access to pods, services, and endpoints, with no write or delete permissions.

Verified directly with impersonation:
```bash
kubectl auth can-i list pods --as=system:serviceaccount:monitoring:prometheus-sa
# yes
kubectl auth can-i delete pods --as=system:serviceaccount:monitoring:prometheus-sa
# no
```

---

## Monitoring (Updated)

The `kube-prometheus-stack` Helm chart (Prometheus + Grafana + Alertmanager) is deployed into the `monitoring` namespace. Core cluster components (API server, kubelet, CoreDNS, etcd, kube-state-metrics) are actively scraped and visible in Prometheus.

**Completed work:**
- Scoped Prometheus cluster permissions using RBAC configuration (`prometheus-rbac.yaml`) for secure service discovery.
- Finalized and deployed `ServiceMonitor` (`backend-servicemonitor.yaml`) to scrape the backend's own `/metrics` endpoint (exposed via `prom-client`) correctly.

**Remaining work:**
- Build Grafana dashboards visualizing backend CPU/memory and request metrics.
- Re-run the Phase 2 load test with live Grafana visualization as a visual complement to the raw HPA proof above.
- Configure 1–2 basic Alertmanager rules (e.g., sustained high CPU, pod restart spikes).

---

## Key Engineering Decisions

- **`ClusterIP` for backend, `NodePort` for frontend** — the backend is never directly reachable from outside the cluster, by design; only the frontend needs external access.
- **Service-name-based internal DNS, not hardcoded IPs** — nginx's `proxy_pass` and all inter-service communication resolve via Kubernetes' internal DNS (CoreDNS), which only registers **Services**, not Deployments or Pods — a deliberate design choice in Kubernetes to keep service discovery stable across pod churn.
- **Separate Secrets per service** — backend and frontend secrets are kept isolated to limit blast radius; frontend secrets were also audited for anything that would be exposed client-side at build time (build-time env vars bundled into a JS bundle are not meaningfully "secret," regardless of being stored as a Kubernetes Secret).
- **Explicit resource requests/limits from day one** — required not just for scheduling, but as the direct input to HPA's scaling math (HPA calculates target replicas as a percentage of the *requested* value, not an absolute number).
- **Liveness and readiness probes kept intentionally different in scope** — readiness checks real DB connectivity (a stricter, more meaningful check), while liveness deliberately avoids DB-dependent logic, to prevent a transient database blip from causing unnecessary pod restarts.

---

## Incidents & Debugging Log

Real problems encountered and resolved during this build — kept here deliberately, since debugging judgment is as much a part of this project as the final working state.

### 1. Quoted `.env` values silently breaking Kubernetes Secrets
**Symptom:** Sign-in requests returned `500 Internal Server Error`; backend logs showed `MongooseError: Operation users.findOne() buffering timed out` and `Invalid scheme, expected connection string to start with "mongodb://"`.

**Root cause:** the `.env` file used quoted values (e.g., `DB_URI="mongodb+srv://..."`), which `dotenv` strips automatically at runtime — but `kubectl create secret --from-env-file` does **not** strip quotes. The Secret ended up storing the literal `"` character as part of the connection string, which Mongoose correctly rejected as an invalid scheme.

**Fix:** removed all surrounding quotes from `.env` values (with special handling for the Gmail App Password, which contains spaces), then recreated the Secret and restarted the Deployment.

**Lesson:** local tooling (`dotenv`) and cluster tooling (`kubectl create secret`) can silently disagree on file parsing conventions — a value that "works locally" isn't proof it will work identically once ingested by a different tool.

### 2. Nginx failing to resolve the backend hostname
**Symptom:** frontend pods crash-looped on startup with `nginx: [emerg] host not found in upstream "backend"`.

**Root cause:** the nginx config's `proxy_pass` referenced a hostname (`backend`) that didn't match any actual Kubernetes Service name — Kubernetes' internal DNS only creates records for **Services**, never for Deployments or Pods directly, since Services are the stable, addressable construct while pods are ephemeral by design.

**Fix:** renamed the backend Service to match the hostname nginx expected (an equally valid alternative to editing nginx.conf and rebuilding the image).

**Lesson:** in Kubernetes, "what can I reach this by" always means "what Service exists with this name" — never the Deployment name.

### 3. YAML syntax errors during early manifest authoring
Multiple early manifests contained subtle YAML formatting bugs — missing spaces after `:` and `-`, incorrect camelCase (`matchlabels` vs `matchLabels`), and an incorrect `apiVersion` (`v1` instead of `apps/v1` for Deployments). Each was caught via `kubectl apply` validation errors and corrected before proceeding — a reminder that YAML's whitespace sensitivity is a common, low-drama source of real deployment failures.

---

## Setup & Local Development

**Prerequisites:** Docker Desktop with WSL2 integration enabled, `kind`, `kubectl`, `helm`.

```bash
# 1. Create the cluster
kind create cluster --name k8s --config kind-config.yaml

# 2. Build and load images
docker build -t thepremkumar/subscriptiontracker-backend:latest ./backend
docker build -t thepremkumar/subscriptiontracker-frontend:latest ./frontend
kind load docker-image thepremkumar/subscriptiontracker-backend:latest --name k8s
kind load docker-image thepremkumar/subscriptiontracker-frontend:latest --name k8s

# 3. Create namespace and secrets
kubectl create namespace subscription-tracker
kubectl create secret generic backend-env --from-env-file=backend/.env -n subscription-tracker
kubectl create secret generic frontend-env --from-env-file=frontend/.env -n subscription-tracker

# 4. Deploy
kubectl apply -f backend-deployment.yaml -n subscription-tracker
kubectl apply -f frontend-deployment.yaml -n subscription-tracker
kubectl apply -f services.yaml -n subscription-tracker
kubectl apply -f backend-pdb.yaml -n subscription-tracker

# 5. Enable autoscaling
kubectl autoscale deployment backend --cpu-percent=50 --min=2 --max=6 -n subscription-tracker

# 6. Access locally
kubectl port-forward svc/frontend-service 8080:80 -n subscription-tracker
kubectl port-forward svc/backend 3001:3000 -n subscription-tracker
```

---

## Future Work

- Complete Prometheus scraping of application-level metrics and build Grafana dashboards.
- Configure Alertmanager rules for CPU, memory, and restart-count thresholds.
- Rebuild the cluster with multiple worker nodes to properly demonstrate pod rescheduling during node drains.
- Explore GitOps-style deployment (e.g., ArgoCD) to move from manual `kubectl apply` to a declarative, Git-driven pipeline.
- Evaluate database connection pooling behavior under the max-replica (6-pod) load scenario to identify any Atlas connection-limit bottlenecks.

---

*This project was built as a hands-on portfolio piece to demonstrate practical Kubernetes deployment, autoscaling, and reliability engineering — including the real debugging process behind each working feature, not just the final configuration.*