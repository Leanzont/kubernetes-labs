# Lab03 — Service (NodePort)

In this lab we created a Kubernetes Service to expose the nginx Deployment from lab02. The Service provides a stable entry point to the Pods, distributes traffic across all replicas, and stays reachable even when individual Pods are replaced.

---

## What is a Service?

When a Pod crashes and Kubernetes creates a new one, that new Pod gets a different IP address. Any app pointing to the old IP breaks immediately.

A Service solves this by providing a **fixed IP that never changes**, regardless of what happens to the Pods underneath. It acts as a stable door in front of the Pods — traffic goes to the Service, and the Service forwards it to the available Pods automatically.

A Service also works as a **load balancer** — it distributes incoming traffic across all matching Pods.

### How the Service finds its Pods

The Service uses the same `selector` and `labels` system as the Deployment. It looks for Pods with a matching label and automatically includes or excludes them as they come and go.

---

## Service Types

| Type | Purpose |
|---|---|
| **ClusterIP** | Accessible only inside the cluster. Default type. |
| **NodePort** | Exposes the Service on a port of the node — accessible from outside the cluster |
| **LoadBalancer** | Creates an external load balancer — used in cloud production (AWS, GCP, Azure) |

In this lab we used **NodePort** — the best option for local learning since it allows access from your own machine.

---

## Traffic Flow

```
Your machine
    │
    │ curl http://172.18.0.2:30080
    ▼
nodePort (30080)      ← entry point from outside the cluster
    │
    ▼
Service "lab-service" ← stable fixed IP inside the cluster
    │
    ├──→ Pod 1 (app: pods-deployment)
    ├──→ Pod 2 (app: pods-deployment)
    └──→ Pod 3 (app: pods-deployment)
```

---

## How to Run

```bash
# Apply the manifest
kubectl apply -f service.yaml

# Verify the Service is running
kubectl get services

# Get the node's internal IP
kubectl get nodes -o wide

# Test the Service
curl http://<node-ip>:30080
```

---

## service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: lab-service
spec:
  type: NodePort
  selector:
    app: pods-deployment
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### Field breakdown

| Field | Purpose |
|---|---|
| `kind: Service` | Tells Kubernetes this is a Service object |
| `type: NodePort` | Exposes the Service on a port of the node, accessible from outside the cluster |
| `metadata.name` | The name of the Service |
| `selector.app` | The label used to find the target Pods — must match the label defined in the Deployment |
| `port` | The port of the Service inside the cluster |
| `targetPort` | The port the container is listening on inside the Pod |
| `nodePort` | The external port exposed on the node (range: 30000–32767) |

### The three ports explained

```
Your machine
    │ curl :30080
    ▼
nodePort (30080)   ← external entry point from outside the cluster
    │
    ▼
port (80)          ← Service port inside the cluster (used by other Pods internally)
    │
    ▼
targetPort (80)    ← container port inside the Pod (where nginx is listening)
```

These three values can be different. In this lab they are all `80` (or `30080`) but understanding what each one represents is what matters.

---

## Verification

```bash
kubectl get services
```

```
NAME          TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes    ClusterIP   10.96.0.1       <none>        443/TCP        40h
lab-service   NodePort    10.96.234.221   <none>        80:30080/TCP   19s
```

```bash
curl http://172.18.0.2:30080
```

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

The Service is reachable. nginx responded through the NodePort — traffic was routed from the node port through the Service to one of the three running Pods.
