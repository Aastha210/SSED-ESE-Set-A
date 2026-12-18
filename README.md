# Online Bookstore — Kubernetes and Monitoring

This project deploys the supplied React/Vite bookstore, Express API, and PostgreSQL database to Minikube in the required `bookstore` namespace. Prometheus collects backend HTTP request metrics and Kubernetes/container metrics, while Grafana provides a four-panel monitoring dashboard and an alert for HTTP 5xx errors.

## Components and Images

- **Frontend:** React/Vite application with a multi-stage Docker build.
- **Backend:** Optimized Node.js/Express production Docker image.
- **Database:** PostgreSQL 16 with persistent storage using a 2 GiB PVC.
- **Monitoring:** Prometheus, kube-state-metrics, and Grafana.

### Published Docker Images

The following images have been published to Docker Hub:

- Backend: `aasthasri/bookstore-backend:1.0`
- Frontend: `aasthasri/bookstore-frontend:1.0`

## Build and Run with Docker Compose

To run the application locally using Docker Compose:

```bash
docker compose up --build
```

The Docker Compose services are accessible at:

- Application: http://localhost:8080
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001

The default demo Grafana credentials for the Compose setup are `admin` / `admin`.

For non-demo use, configure `POSTGRES_PASSWORD` and `GRAFANA_PASSWORD` through environment variables.

## Deploy to Minikube

### Prerequisites

- Docker Desktop
- Minikube
- kubectl

### Start Minikube

```bash
minikube start --driver=docker
minikube addons enable metrics-server
```

### Deploy Kubernetes Resources

The Kubernetes manifests are available in the `k8s/` directory. The frontend and backend deployments use the published Docker Hub images.

Apply all manifests:

```bash
kubectl apply -f k8s/
```

Wait for the deployments to become ready:

```bash
kubectl rollout status deployment/postgres -n bookstore
kubectl rollout status deployment/backend -n bookstore
kubectl rollout status deployment/frontend -n bookstore
kubectl rollout status deployment/prometheus -n bookstore
kubectl rollout status deployment/grafana -n bookstore
```

### Kubernetes Configuration

The deployment includes:

- A dedicated `bookstore` namespace.
- ConfigMap for application configuration.
- Secret for PostgreSQL credentials.
- PostgreSQL PersistentVolumeClaim with 2 GiB storage.
- ClusterIP services for backend and PostgreSQL.
- Frontend service for application access.
- CPU and memory requests and limits for frontend and backend.
- Backend liveness and readiness probes using `/health`.
- Kubernetes service DNS for backend-to-PostgreSQL communication.

PostgreSQL credentials are supplied through `k8s/02-secret.yaml` for this local demonstration. Change the demo credentials before using the configuration in a real production environment.

The backend receives its database connection configuration through the Secret and `bookstore-config` ConfigMap. PostgreSQL is accessed through the `postgres` Service DNS name. The frontend uses its Nginx `/api/` proxy to communicate with the backend.

## Access the Services

Use the following commands in separate terminals to access the services through port forwarding.

### Frontend

```bash
kubectl port-forward -n bookstore svc/frontend 13000:80
```

URL: http://localhost:13000

### Prometheus

```bash
kubectl port-forward -n bookstore svc/prometheus 19090:9090
```

URL: http://localhost:19090

Prometheus targets: http://localhost:19090/targets

### Grafana

```bash
kubectl port-forward -n bookstore svc/grafana 13030:3000
```

URL: http://localhost:13030

Grafana demo credentials:

- Username: `admin`
- Password: `bookstore-local-demo`

## Monitoring and Verification

### Prometheus

Prometheus scrapes backend metrics from:

```text
backend:3000/metrics
```

The monitoring configuration is defined in `k8s/09-monitoring.yaml`. It includes backend Pod scraping and cAdvisor metrics collection through the Kubernetes API server proxy using a dedicated read-only ClusterRole.

The standalone Kubernetes scrape configuration is available at:

```text
prometheus/kubernetes-scrape.yml
```

### Grafana Dashboard

The Grafana dashboard is provisioned from:

```text
grafana/dashboards/online-bookstore.json
```

Grafana provisioning configurations are available in:

```text
grafana/provisioning/
```

The dashboard is named **Online Bookstore Monitoring** and contains four panels:

1. HTTP Request Rate
2. Requests by Status Code
3. Backend CPU Usage
4. Backend Pod Availability/Readiness

### Prometheus Queries

The following PromQL queries are used for monitoring.

**1. HTTP Request Rate**

```promql
sum(rate(http_requests_total[5m]))
```

**2. Requests by HTTP Status Code**

```promql
sum by (status_code) (http_requests_total)
```

**3. Backend/Container CPU Usage**

```promql
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

**4. Backend Pod Readiness**

```promql
sum(kube_pod_status_ready{namespace="bookstore",pod=~"backend-.*",condition="true"})
```

### Alert Configuration

An alert named **Bookstore HTTP 5xx rate above 5 percent** is configured in Grafana.

- Evaluation interval: 1 minute.
- Threshold: HTTP 5xx error rate greater than 5%.
- Pending duration: 2 minutes.
- The query uses `clamp_min` to avoid division by zero during periods with no traffic.

Alert query:

```promql
(
  sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  /
  clamp_min(sum(rate(http_requests_total[5m])), 0.001)
) * 100
```

## Verification Commands

Check Kubernetes resources:

```bash
kubectl get pods,svc,pvc -n bookstore
kubectl get deployments -n bookstore
```

Check backend logs:

```bash
kubectl logs -n bookstore deployment/backend
```

Check the application catalogue:

```bash
curl http://localhost:13000/api/books
```

Submit a demo order:

```bash
curl -X POST http://localhost:13000/api/orders \
  -H 'Content-Type: application/json' \
  -d '{"bookIds":[1]}'
```

Check backend health and metrics using a separate port-forward terminal:

```bash
kubectl port-forward -n bookstore svc/backend 3000:3000
```

Then run:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/metrics
```

## Live Verification Results

The `bookstore` namespace was successfully deployed to the local Minikube cluster.

The following checks were performed:

- PostgreSQL, backend, frontend, Prometheus, Grafana, and kube-state-metrics became ready.
- The PostgreSQL PVC reached the `Bound` state.
- The frontend returned HTTP 200.
- The `/api/books` endpoint returned the seeded book catalogue.
- The `/api/orders` endpoint successfully processed a demo order.
- Backend health and metrics endpoints were verified.
- Prometheus showed the backend, kube-state-metrics, Prometheus, and kubelet/cAdvisor targets as UP.
- All four Grafana dashboard panels were provisioned.
- The Grafana API listed the 5xx alert rule with a `2m` pending duration.
- The cAdvisor CPU query returned a non-empty result.

### Alert Testing

A controlled alert test was performed by sending 120 invalid-price requests to the backend.

- All requests returned HTTP 500.
- No database rows were inserted by these invalid requests.
- Prometheus measured a 36.36% HTTP 5xx rate.
- Grafana Alertmanager reported the alert as active after the two-minute pending period.

## Evidence and Screenshots

The `evidence/` directory contains command and API verification outputs, including:

- `kubernetes-resources.txt`
- `application-checks.txt`
- `prometheus-checks.txt`
- `grafana-checks.txt`
- `alert-test.txt`
- `grafana-alert-status.txt`
- `image-build.txt`
- `prometheus-cadvisor-check.txt`

Screenshots of the following should be included in `evidence/screenshots/`:

- Online Bookstore application.
- Kubernetes resources and running Pods.
- Prometheus targets showing UP.
- Grafana monitoring dashboard.
- Grafana alert showing Firing.

These screenshots provide visual evidence alongside the saved command/API outputs.

## Repository

GitHub Fork: https://github.com/Aastha210/SSED-ESE-Set-A

Docker Hub Images:

- https://hub.docker.com/r/aasthasri/bookstore-backend
- https://hub.docker.com/r/aasthasri/bookstore-frontend