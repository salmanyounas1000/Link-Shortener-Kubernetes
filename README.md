# URL Shortener on Multi-Node Kubernetes

A production-style, containerized **URL Shortener** application deployed on a **multi-node Kubernetes cluster** using **GitOps (ArgoCD)**, **HashiCorp Vault** for secrets management, **GitHub Actions + GHCR** for CI/CD, and **NGINX Ingress + cert-manager** for automated HTTPS.

---

## Architecture Overview

![Multi-Node Kubernetes Architecture](docs/architecture.svg)

### How Everything Works Together

1. **Multi-Node Kubernetes Cluster (`v1.34.10`, `containerd`)**
   - **Control Plane Node (`10.0.0.208`)**: Manages cluster state (`kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `etcd`).
   - **Worker Node (`10.0.0.147`)**: Runs all application workloads, ingress, TLS, and storage inside the `url-shortener` namespace.

2. **Application Microservices (`url-shortener` namespace)**
   - **Frontend (`frontend-deployment`)**: A lightweight, responsive web UI built with HTML, CSS, and JavaScript, served via **Nginx** on port `80`.
   - **Backend (`backend`)**: A **FastAPI** (Python) REST API on port `8000` using **SQLAlchemy** and **Alembic** for database migrations.
   - **Database (`postgres`)**: **PostgreSQL 17** running with persistent storage backed by a `PersistentVolumeClaim` (`local-path-storage`).

3. **Ingress & Automated HTTPS**
   - **NGINX Ingress Controller**: Routes incoming traffic for `project.salmandevops.dpdns.org` — `/` goes to `frontend-service:80` and `/api` goes to `backend-service:8000`.
   - **cert-manager**: Automatically issues and renews **Let's Encrypt** TLS certificates (`letsencrypt-prod`) and enforces HTTP-to-HTTPS redirection.

4. **External HashiCorp Vault (Separate Server)**
   - Database credentials (`POSTGRES_USER` and `POSTGRES_PASSWORD`) are stored securely in an **external HashiCorp Vault** server.
   - The **Vault Agent Injector** inside the cluster authenticates via Kubernetes ServiceAccount (`vault-auth`) and injects secrets directly into the PostgreSQL pod at `/vault/secrets/username` and `/vault/secrets/password`.

5. **External ArgoCD (Separate Server — GitOps CD)**
   - **ArgoCD** runs on a separate server, watches this GitHub repository (`master` branch), and automatically syncs Kubernetes manifests to the cluster whenever changes are pushed.

6. **CI/CD Pipeline (GitHub Actions + GHCR)**
   - On every push or pull request to `master`, `.github/workflows/ci.yml` detects changes in `backend/` or `frontend/`, builds multi-architecture Docker images (`linux/amd64` and `linux/arm64`), and pushes them to **GitHub Container Registry (`ghcr.io`)**.

---

## Project Structure

```text
.
├── .github/workflows/
│   └── ci.yml                  # GitHub Actions CI pipeline (multi-arch builds -> GHCR)
├── argocd-setup/               # ArgoCD configuration & RBAC patches
├── cluster-setup/              # Cluster-level custom resources
├── code/
│   ├── backend/                # FastAPI application, Alembic migrations, Dockerfile
│   └── frontend/               # Static HTML/CSS/JS UI, Nginx config, Dockerfile
├── docs/
│   └── architecture.svg        # Multi-node architecture diagram
├── kubernetes/
│   ├── backend/                # Backend Deployment & Service
│   ├── common/                 # ConfigMap, Secrets, ServiceAccounts, Vault Auth
│   ├── frontend/               # Frontend Deployment & Service
│   ├── ingress/                # NGINX Ingress, ArgoCD Ingress, Let's Encrypt ClusterIssuer
│   └── postgres/               # PostgreSQL Deployment (Vault-injected), Service, PVC
├── docker-compose.yml          # Local development setup
└── README.md
```

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/shorten` | Create a short URL from a JSON body `{"url": "https://example.com"}` |
| `GET` | `/{short_code}` | Redirect to the original URL (`HTTP 302`) |
| `GET` | `/health` | Health check endpoint (`{"status": "ok"}`) |

---

## Running Locally (Docker Compose)

If you want to run the application locally for development or testing:

1. **Start the services**
   ```bash
   docker compose up -d --build
   ```

2. **Access the application**
   - **Frontend UI**: `http://localhost:8080`
   - **Backend API**: `http://localhost:8000`
   - **Swagger API Docs**: `http://localhost:8000/docs`

3. **Stop the services**
   ```bash
   docker compose down
   ```
   *(Add `-v` if you also want to remove the local PostgreSQL data volume.)*
