# Lab01 — First Pod

In this lab we set up a local Kubernetes cluster using kind and deployed the first Pod manually using a YAML manifest.

---

## What is Kubernetes?

Kubernetes is a container orchestrator. It works with Docker containers the same way Docker Compose does, but at a much larger scale and with automation that Compose cannot provide.

Docker runs containers on **one machine**. Kubernetes runs containers across **multiple machines** and manages them automatically:

- **Self-healing** — restarts crashed containers automatically
- **Auto-scaling** — launches more copies of your app when traffic increases
- **Rolling updates** — updates your app with zero downtime
- **Load balancing** — distributes traffic across multiple copies of your app

---

## Clusters and Nodes

**Cluster** — the full group of machines that Kubernetes manages. It is the whole system.

**Node** — one individual machine inside the cluster. It can be a physical machine, a VM, or a Docker container (what we use locally with kind).

There are two types of nodes:

| Type | Role |
|---|---|
| **Control Plane** | The brain. Makes decisions — where to run things, what to do when something fails |
| **Worker** | The muscle. Where your applications actually run |

In production you have multiple worker nodes. In our local setup we have a single node that acts as both control plane and worker.

---

## Local vs Production

| | Local (learning) | Production |
|---|---|---|
| Cost | Free | Paid (by the hour) |
| Tool | kind / minikube | AWS EKS / GCP GKE / Azure AKS |
| Nodes | 1 (all-in-one) | Multiple workers |
| kubectl target | localhost | Remote server |

The `kubectl` commands are identical in both environments. Only the cluster they point to changes.

---

## What is a Pod?

A Pod is a Docker container wrapped in a Kubernetes layer. In the simplest case, one Pod = one container. Your app runs inside it, just like in Docker.

In Docker you run containers directly. In Kubernetes you never run containers directly — you always define them inside a Pod. The Pod is the minimum unit that Kubernetes understands and manages.

### Docker vs Kubernetes equivalents

| Docker | Kubernetes |
|---|---|
| container | Pod |
| `docker run` | `kubectl apply` |
| `docker ps` | `kubectl get pods` |
| `docker logs` | `kubectl logs` |
| `docker exec` | `kubectl exec` |

---

## Our Local Setup — How It Works

We chose **kind** (Kubernetes IN Docker) because:
- Docker was already installed
- We are running inside a VMware VM — nesting another VM inside would cause problems
- kind uses Docker directly, no extra VM needed

```
Physical machine
└── VMware (VM running Arch Linux)
    └── Docker
        └── Docker container = our single Node
            └── Pods (our apps) run here
```

The cluster is not a layer inside a node. The cluster IS the group of nodes. With one node it is still a valid cluster — minimal, but enough for learning.

---

## What We Installed

### kubectl
- The CLI for Kubernetes, like `docker` is the CLI for Docker
- Used to send commands to the cluster
- Does not create the cluster — it just talks to it
- Installed with: `sudo pacman -S kubectl`

### kind
- Creates and manages the local cluster
- Runs each Kubernetes node as a Docker container using the `kindest/node` image
- Not available in Arch official repos — installed by downloading the binary directly

---

## How to Run

### 1. Create the cluster

```bash
kind create cluster --name k8s-labs
```

What each step means:
```
✓ Ensuring node image (kindest/node:v1.32.2)  → pulled the Docker image for the node
✓ Preparing nodes                              → created the container that will be the node
✓ Writing configuration                        → wrote the cluster config files
✓ Starting control-plane                       → started the brain of the cluster
✓ Installing CNI                               → installed the network plugin
✓ Installing StorageClass                      → installed the storage system
Set kubectl context to "kind-k8s-labs"         → told kubectl to point to this cluster
```

### 2. Verify the node

```bash
kubectl get nodes
```

```
NAME                     STATUS   ROLES           AGE   VERSION
k8s-labs-control-plane   Ready    control-plane   36s   v1.32.2
```

| Field | Meaning |
|---|---|
| NAME | The node name (the Docker container created by kind) |
| STATUS: Ready | The node is healthy and can accept work |
| ROLES: control-plane | This node is the brain (also acts as worker in our setup) |
| VERSION | Kubernetes version running on that node |

### 3. Apply the manifest

```bash
kubectl apply -f pod.yaml
```

### 4. Verify the Pod

```bash
kubectl get pods
```

```
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          34s
```

| Field | Meaning |
|---|---|
| READY: 1/1 | 1 container ready out of 1 total |
| STATUS: Running | The Pod is running |
| RESTARTS: 0 | It has not crashed or restarted |

### 5. Inspect and check logs

```bash
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

- `kubectl describe` — equivalent to `docker inspect`. Shows full details: which node the Pod is running on, its internal IP, restart history, and events.
- `kubectl logs` — equivalent to `docker logs`. Shows the output of the container running inside the Pod.

---

## pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx-pod
      image: nginx
      ports:
        - containerPort: 80
```

Every Kubernetes manifest requires these four top-level fields:

| Field | Purpose |
|---|---|
| `apiVersion` | Which version of the Kubernetes API to use |
| `kind` | What type of object to create (Pod, Deployment, Service, etc.) |
| `metadata` | Information about the object — name, labels |
| `spec` | The specification — what you want Kubernetes to do |

---

## Self-Healing in Action

The Pod was created on June 18. When the VM was powered off, the cluster shut down. When the VM was powered back on, Kubernetes detected that the Pod was down and restarted it automatically — without any manual intervention. That is self-healing working exactly as expected.
