# Lab06 — Namespaces

In this lab we created a Namespace to isolate resources within the cluster, and deployed a Pod inside that Namespace to demonstrate how isolation works.

---

## What is a Namespace and Why Use It?

A Namespace divides the cluster into separate sections. Without Namespaces, all resources — Pods, Deployments, Services — live in the same space and are visible to everyone.

In real environments, a single cluster is shared across multiple teams or environments. Namespaces keep things organized and isolated:

```
Cluster
├── Namespace: frontend
│   ├── Pod nginx
│   └── Service frontend-svc
├── Namespace: backend
│   ├── Pod api
│   └── Service backend-svc
└── Namespace: database
    ├── Pod postgres
    └── PVC db-storage
```

Each team works in their own space, isolated from the rest.

Common use cases:

- Separate environments: `development`, `staging`, `production` in the same cluster
- Separate teams or projects
- Apply resource limits per team or namespace

---

## Default Namespaces in Kubernetes

Every cluster comes with these Namespaces out of the box:

|Namespace|Purpose|
|---|---|
|`default`|Where resources go if no Namespace is specified — where all previous labs ran|
|`kube-system`|Internal Kubernetes resources — DNS, scheduler, controller manager. Never touch this|
|`kube-public`|Public cluster resources — rarely used|
|`kube-node-lease`|Manages node availability. Internal use only|
|`local-path-storage`|kind's StorageClass provisioner — this is why we didn't need to create a PV manually in lab05|

---

## Key Behavior — Namespace Isolation

When you run `kubectl get pods` without specifying a Namespace, it only shows the `default` Namespace. Pods in other Namespaces are invisible unless you explicitly ask for them.

```bash
kubectl get pods                      # only shows default namespace
kubectl get pods -n lab-namespace     # shows pods in lab-namespace
kubectl get pods --all-namespaces     # shows pods across all namespaces
```

This is exactly how it works in production — teams only see their own resources unless they have explicit permissions to view others.

---

## Commands Used

```bash
# See all namespaces in the cluster
kubectl get namespaces

# Apply the namespace manifest
kubectl apply -f namespace.yaml

# Apply the pod manifest
kubectl apply -f pod-in-namespace.yaml

# See pods in the default namespace (namespace-pod won't appear here)
kubectl get pods

# See pods in a specific namespace
kubectl get pods -n lab-namespace

# See pods across all namespaces
kubectl get pods --all-namespaces
```

---

## How to Run

```bash
kubectl apply -f namespace.yaml
kubectl apply -f pod-in-namespace.yaml
kubectl get pods -n lab-namespace
```

---

## namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: lab-namespace
```

### Field breakdown

|Field|Purpose|
|---|---|
|`kind: Namespace`|Tells Kubernetes this is a Namespace object|
|`metadata.name`|The name of the Namespace — used to reference it in other manifests and commands|

---

## pod-in-namespace.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: namespace-pod
  namespace: lab-namespace
spec:
  containers:
    - name: namespace-pod
      image: nginx
      ports:
        - containerPort: 80
```

### Field breakdown

|Field|Purpose|
|---|---|
|`metadata.name`|The name of the Pod|
|`metadata.namespace`|The Namespace where this Pod will be created — this is the key field|
|`containers.name`|Name of the container inside the Pod|
|`image`|Docker image to run|
|`containerPort`|Port the container listens on|

The only new field compared to previous labs is `metadata.namespace`. Without it, the Pod goes to `default`. With it, Kubernetes places it in the specified Namespace.

---

## Proof of Isolation

```bash
kubectl get pods
# namespace-pod does NOT appear here — it lives in lab-namespace, not default

kubectl get pods -n lab-namespace
# NAME            READY   STATUS    RESTARTS   AGE
# namespace-pod   1/1     Running   0          2m

kubectl get pods --all-namespaces
# Shows everything — default, kube-system, lab-namespace, local-path-storage
```
