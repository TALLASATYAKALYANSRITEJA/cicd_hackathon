## Kubernetes deployment overview

This folder contains a minimal, batteries-included set of manifests for running the Tours & Travel application (frontend, backend, and MySQL) on any CNCF-compliant cluster.

### Layout

| File | Purpose |
| --- | --- |
| `namespace.yaml` | Creates the `travel-app` namespace used by the rest of the manifests. |
| `mysql-secret.yaml` | Stores the database credentials (root + application user). Change the defaults before applying! |
| `mysql-statefulset.yaml` | Runs MySQL 8.0 with a persistent volume claim (`5Gi`). |
| `backend-configmap.yaml` | Back-end service configuration (JDBC URL, Spring overrides, file storage path). |
| `backend-deployment.yaml` | Spring Boot deployment and ClusterIP service for API traffic. |
| `frontend-configmap.yaml` | Nginx configuration used by the static React bundle. Edit if you need custom headers. |
| `frontend-deployment.yaml` | React static site deployment and ClusterIP service. |
| `ingress.yaml` | Optional ingress that routes `/` → frontend and `/api` → backend on `travel.local`. |
| `kustomization.yaml` | Enables `kubectl apply -k k8s/` for simple roll-outs. |

### Prerequisites

1. A Kubernetes cluster (kind, k3s, AKS, EKS, GKE, etc.) and `kubectl`.
2. A storage class that can satisfy `ReadWriteOnce` claims for the MySQL StatefulSet.
3. Container images published somewhere the cluster can pull from:
   - Backend: build `travel_booking_backend-master/dockerfile` and push, then update `backend-deployment.yaml` `image`.

     ```bash
     cd travel_booking_backend-master
     mvn clean package -DskipTests
     docker build -t ghcr.io/<org>/travel-booking-backend:latest -f dockerfile .
     docker push ghcr.io/<org>/travel-booking-backend:latest
     ```

   - Frontend: build `travel_booking_frontend-master/dockerfile` after setting `REACT_APP_API_BASE_URL` (during `docker build`), push, then update `frontend-deployment.yaml` `image`.

     ```bash
     cd travel_booking_frontend-master
     docker build --build-arg REACT_APP_API_BASE_URL=https://travel.local/api \
       -t ghcr.io/<org>/travel-booking-frontend:latest -f dockerfile .
     docker push ghcr.io/<org>/travel-booking-frontend:latest
     ```

   > **Note**: the current React code calls `http://localhost:8989`. Update it (or inject an environment-based base URL) before deploying so the browser points to your ingress host instead of localhost.

### Deploy

```bash
kubectl apply -k k8s
```

Watch the pods spin up:

```bash
kubectl get pods -n travel-app -w
```

### Access options

- **Port-forward (dev friendly)**  
  ```
  kubectl port-forward svc/travel-frontend -n travel-app 3000:80
  kubectl port-forward svc/travel-backend -n travel-app 8989:8080
  ```
  Browse to http://localhost:3000 and keep a second terminal running the backend forward so the hard-coded API base keeps working.

- **Ingress (cluster wide)**  
  Install an ingress controller (Nginx, Traefik, etc.), then add a hosts entry (`127.0.0.1 travel.local` when using kind + ingress) and browse to `http://travel.local`. Update the React bundle to call `https://travel.local/api`.

### Configuration knobs

- Change MySQL capacity by editing `mysql-statefulset.yaml` → `volumeClaimTemplates`.
- Override Spring config via `backend-configmap.yaml` or attach secrets (JWT signing keys, SMTP passwords, etc.).
- Add TLS to the ingress by appending a `tls:` block and referencing a certificate secret.
- If you need persistent storage for uploaded images, replace the `emptyDir` in `backend-deployment.yaml` with a PVC.

### Clean up

```bash
kubectl delete -k k8s
```

