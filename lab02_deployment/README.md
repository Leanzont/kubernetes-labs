# Lab02 — Deployment

In this lab we created a Kubernetes Deployment to run nginx with 3 replicas. A Deployment adds self-healing and rolling updates on top of basic Pods.

---

## What is a Deployment?

A Deployment is a Kubernetes object that manages Pods automatically. Instead of creating Pods directly, you tell Kubernetes what you want — how many replicas, which image, which port — and the Deployment keeps that state running at all times.

The difference from a direct Pod (lab01):

| | Direct Pod | Deployment |
|---|---|---|
| Pod crashes | Disappears forever | Kubernetes creates a new one automatically |
| Replicas | Always 1 | As many as you define |
| Update image | Delete and recreate manually | Rolling update automatically |
| Used in production | Never | Always |

---

## Self-Healing

If a Pod goes down — for any reason — the Deployment detects it and creates a replacement immediately. You do nothing.

This was tested in the lab by deleting a Pod manually:

```bash
kubectl delete pod nginx-deployment-6bbf9ccd46-28mpc
```

Kubernetes detected the missing Pod and created a new one within seconds. The Deployment always maintains the defined number of replicas.

---

## Rolling Update

When you update the image of a Deployment, Kubernetes does not take everything down and bring it back up at once. It replaces Pods one at a time, so there is always at least one Pod running and receiving traffic.

```
Step 1: [v1] [v1] [v1]  → new Pod starts (ContainerCreating)
Step 2: [v2] [v1] [v1]  → new Pod is Running, one v1 is Terminating
Step 3: [v2] [v2] [v1]  → replacement continues
Step 4: [v2] [v2] [v2]  → all Pods updated, zero downtime
```

This was tested in the lab by updating the image from `nginx` to `nginx:1.25`:

```bash
kubectl set image deployment/nginx-deployment nginx-deployment=nginx:1.25
```

---

## How the Stack Works

```
Your machine
└── Docker
    └── Docker container = Node (k8s-labs-control-plane)
        └── containerd (node's internal runtime)
            └── Deployment
                ├── Pod 1 → nginx container (managed by containerd)
                ├── Pod 2 → nginx container (managed by containerd)
                └── Pod 3 → nginx container (managed by containerd)
```

kind runs the Kubernetes node as a Docker container. Inside that node, the container runtime is **containerd** — not Docker. containerd is what actually runs the containers inside each Pod.

---

## Commands Used

```bash
# Apply the manifest and create the Deployment
kubectl apply -f deployment.yaml

# Check the Deployment status
kubectl get deployments

# Check all running Pods
kubectl get pods

# Delete a Pod manually (to test self-healing)
kubectl delete pod <pod-name>

# Update the image (triggers a rolling update)
kubectl set image deployment/nginx-deployment nginx-deployment=nginx:1.25

# View cluster info
kubectl cluster-info

# View nodes
kubectl get nodes
```

---

## How to Run

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods
```

---

## deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pods-deployment
  template:
    metadata:
      labels:
        app: pods-deployment
    spec:
      containers:
        - name: nginx-deployment
          image: nginx
          ports:
            - containerPort: 80
```

### Field breakdown

| Field | Purpose |
|---|---|
| `apiVersion: apps/v1` | Deployments belong to the `apps` API group, not the core `v1` group like Pods |
| `kind: Deployment` | Tells Kubernetes this is a Deployment, not a Pod or Service |
| `metadata.name` | The name of the Deployment |
| `spec.replicas` | How many Pod copies to keep running at all times |
| `spec.selector.matchLabels` | Tells the Deployment which Pods it is responsible for — it looks for Pods with this label |
| `template` | The blueprint for each Pod the Deployment creates |
| `template.metadata.labels` | The label applied to each Pod — must match `matchLabels` exactly |
| `template.spec.containers` | The containers that run inside each Pod |
| `image` | The Docker image to use |
| `containerPort` | The port the container listens on |

### Why `selector` and `labels` must match

The Deployment uses `selector.matchLabels` to find and track its Pods. If the label in `template.metadata.labels` does not match `selector.matchLabels`, Kubernetes cannot connect the Deployment to its Pods and will throw an error.

```yaml
selector:
  matchLabels:
    app: pods-deployment   ← must match ↓

template:
  metadata:
    labels:
      app: pods-deployment ← must match ↑
```
