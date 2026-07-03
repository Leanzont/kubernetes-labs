# Lab07 — Deploying a Real App from Docker Hub

In this lab we deployed a real Go application to Kubernetes using a personal Docker Hub image built in the Docker labs. This lab combines everything learned so far — Deployments, Services, labels, and selectors — applied to a real image instead of nginx.

---

## What Was Deployed

The image `leanzont/go-multi:v1` was built in docker-labs/lab04 using a multi-stage build. It is a lightweight Go HTTP server (~26MB) that responds with:

```
Hello from a multi-stage Go container!
```

The image is public on Docker Hub and pulled automatically by Kubernetes when the Deployment is applied.

---

## Architecture

```
Docker Hub (leanzont/go-multi:v1)
        │
        │ pulled automatically by Kubernetes
        ▼
Deployment "go-app"
        │
        ├── Pod 1 (go-app-[hash])
        └── Pod 2 (go-app-[hash])
                │
                ▼
        Service "lab-go-service" (NodePort 30081)
                │
                ▼
        curl http://172.18.0.2:30081
```

---

## Commands Used

```bash
# Apply both manifests
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Verify everything is running
kubectl get deployments
kubectl get pods
kubectl get services

# Get the node IP (INTERNAL-IP column)
kubectl get nodes -o wide

# Test the app
curl http://172.18.0.2:30081
```

Expected output:
```
Hello from a multi-stage Go container!
```

---

## How to Run

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
curl http://172.18.0.2:30081
```

---

## deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: go-app
  template:
    metadata:
      labels:
        app: go-app
    spec:
      containers:
        - name: go-docker-deployment
          image: leanzont/go-multi:v1
          ports:
            - containerPort: 8080
```

### Field breakdown

| Field | Purpose |
|---|---|
| `replicas: 2` | Keep 2 Pods running at all times — self-healing included |
| `matchLabels.app: go-app` | The Deployment manages Pods with this label |
| `template.labels.app: go-app` | Label applied to each Pod — must match `matchLabels` |
| `image: leanzont/go-multi:v1` | Personal image from Docker Hub built in docker-labs/lab04 |
| `containerPort: 8080` | Port where the Go app listens inside the container |

---

## service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: lab-go-service
spec:
  type: NodePort
  selector:
    app: go-app
  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 30081
```

### Field breakdown

| Field | Purpose |
|---|---|
| `type: NodePort` | Exposes the Service on a port of the node — accessible from outside the cluster |
| `selector.app: go-app` | Connects the Service to Pods with this label — must match `matchLabels` in the Deployment |
| `port: 8080` | Service port inside the cluster |
| `targetPort: 8080` | Port the Go container is listening on — must match `containerPort` in the Deployment |
| `nodePort: 30081` | External port on the node — 30081 because 30080 was already allocated by lab03 |

### Port flow

```
curl http://172.18.0.2:30081
        │
        ▼
nodePort 30081     ← entry from outside the cluster
        │
        ▼
port 8080          ← Service port inside the cluster
        │
        ▼
targetPort 8080    ← Go app listening inside the container
```

### How the Service connects to the Deployment

```
Deployment:              Service:
matchLabels:             selector:
  app: go-app    ←────    app: go-app
```

The `selector.app` in the Service must match `matchLabels.app` in the Deployment. This is how the Service knows which Pods to route traffic to.

---

## In Production

In a real cloud environment (AWS, GCP, Azure) the Service type would be `LoadBalancer` instead of `NodePort`. The cloud provider creates an external load balancer automatically and assigns a public IP. The rest of the manifest stays identical.
