# Online Bookstore — Kubernetes and Monitoring

This project deploys the supplied React/Vite bookstore, Express API, and PostgreSQL database to Minikube in the required `bookstore` namespace. Prometheus scrapes backend request metrics and kube-state-metrics; Grafana is provisioned with a four-panel dashboard and a 5xx alert.

## Components and images

- Frontend: multi-stage build, `bookstore-frontend:local`
- Backend: production Node.js image, `bookstore-backend:local`
- Database: PostgreSQL 16 with a 2 GiB PVC
- Monitoring: Prometheus, kube-state-metrics, Grafana

The local image names are suitable for Minikube. To publish images, tag them with your Docker Hub account and push after authenticating (for example, `docker tag bookstore-backend:local YOUR_DOCKERHUB_USER/bookstore-backend:1.0`). A push to `aastha210/bookstore-backend:1.0` and `aastha210/bookstore-frontend:1.0` was attempted, but Docker Hub returned `insufficient_scope: authorization failed`; the built `:local` images remain available in Minikube.

## Build and run with Docker Compose

```sh
docker compose up --build
```

URLs: app `http://localhost:8080`, Prometheus `http://localhost:9090`, Grafana `http://localhost:3001` (default demo login `admin` / `admin`). Set `POSTGRES_PASSWORD` and `GRAFANA_PASSWORD` through the environment for non-demo use.

## Deploy to Minikube

```sh
minikube start --driver=docker
minikube addons enable metrics-server
# Build directly into Minikube's image cache (or load locally built images).
docker build -t bookstore-backend:local ./backend
docker build -t bookstore-frontend:local ./frontend
minikube image load bookstore-backend:local
minikube image load bookstore-frontend:local
kubectl apply -f k8s/
kubectl rollout status deployment/postgres -n bookstore
kubectl rollout status deployment/backend -n bookstore
kubectl rollout status deployment/frontend -n bookstore
kubectl rollout status deployment/prometheus -n bookstore
kubectl rollout status deployment/grafana -n bookstore
```

Frontend NodePort: `http://$(minikube ip):30080` (this cluster node is `192.168.49.2`, so the URL is `http://192.168.49.2:30080`); Grafana: `http://$(minikube ip):30030` (here, `http://192.168.49.2:30030`; demo login `admin` / `bookstore-local-demo`). If NodePort is not reachable from the host, use `kubectl port-forward -n bookstore svc/frontend 8080:80` and `kubectl port-forward -n bookstore svc/grafana 3000:3000`. Ingress is an optional alternative (`minikube addons enable ingress`, then apply `k8s/07-ingress.yaml`).

PostgreSQL credentials are supplied by `k8s/02-secret.yaml` for this local demonstration. Change them before a real deployment. The backend receives its `DATABASE_URL` using that Secret and the `bookstore-config` ConfigMap; PostgreSQL is reached over the `postgres` Service DNS name. The frontend serves API calls through its Nginx `/api/` proxy.

## Monitoring and verification

Prometheus target `bookstore-backend` scrapes `backend:3000/metrics`; the dashboard is provisioned from `grafana/dashboards/online-bookstore.json` and exported at the same path. Grafana provisioning files are in `grafana/provisioning/`. The alert named **Bookstore HTTP 5xx rate above 5 percent** evaluates every minute, requires the percentage to remain above 5 for two minutes, and clamps the request-rate denominator to avoid division by zero during no traffic.

Queries used:

```promql
sum(rate(http_requests_total[5m]))
sum by (status_code) (http_requests_total)
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

Dashboard readiness query: `sum(kube_pod_status_ready{namespace="bookstore",pod=~"backend-.*",condition="true"})`. The Kubernetes Prometheus ConfigMap in `k8s/09-monitoring.yaml` scrapes each backend Pod and cAdvisor through the API server proxy using a dedicated read-only ClusterRole; the standalone Kubernetes scrape config is `prometheus/kubernetes-scrape.yml`. The alert query is:

```promql
(sum(rate(http_requests_total{status_code=~"5.."}[5m])) / clamp_min(sum(rate(http_requests_total[5m])), 0.001)) * 100
```

Verification commands:

```sh
kubectl get pods,svc,pvc -n bookstore
kubectl get deployments -n bookstore
kubectl logs -n bookstore deployment/backend
curl "http://$(minikube ip):30080/api/books"
curl -X POST "http://$(minikube ip):30080/api/orders" -H 'Content-Type: application/json' -d '{"bookIds":[1]}'
kubectl port-forward -n bookstore svc/backend 3000:3000
curl http://localhost:3000/metrics
```

Live screenshots and command output belong in `evidence/`. They are added only after the services are running; no placeholder screenshots are included.


## Live verification captured in this workspace

The `bookstore` namespace was deployed to the local Minikube cluster. At verification, PostgreSQL, backend (3 replicas), frontend, Prometheus, Grafana, and kube-state-metrics were Ready; the PostgreSQL PVC was Bound. The frontend returned HTTP 200, `/api/books` returned the two seeded books, and `/api/orders` returned a successful demo order. Prometheus showed the backend, kube-state-metrics, Prometheus, and kubelet/cAdvisor targets UP. All four dashboard panels were provisioned, and the Grafana API listed the 5xx rule with a `2m` pending duration. The cAdvisor CPU query returned a non-empty result.

Captured live command/API outputs are in [`evidence/`](evidence/): `kubernetes-resources.txt`, `application-checks.txt`, `prometheus-checks.txt`, `grafana-checks.txt`, `alert-test.txt`, and `grafana-alert-status.txt`. The controlled alert test sent 120 invalid-price requests; all returned HTTP 500 without inserting rows. Prometheus measured a 36.36% 5xx rate and Grafana Alertmanager reported the rule active after its two-minute pending period. These files are raw verification outputs, not screenshots. No browser/screenshot capture executable is installed in this environment, so genuine PNG screenshots could not be captured without installing another tool; none have been fabricated.

For the Grafana UI, use `kubectl port-forward -n bookstore svc/grafana 3000:3000` and open `http://localhost:3000`. The app can be opened with `kubectl port-forward -n bookstore svc/frontend 8080:80` at `http://localhost:8080`.
