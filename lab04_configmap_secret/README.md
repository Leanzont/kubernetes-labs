# Lab04 — ConfigMap and Secret

In this lab we managed environment variables in Kubernetes using ConfigMaps and Secrets — the Kubernetes equivalent of `.env` files in Docker.

---

## Why Not Hardcode Values in the YAML?

The same reason you don't hardcode credentials in Docker Compose — if you change a value, you have to edit and reapply every manifest that uses it. Separating configuration from the app definition makes it easier to maintain, reuse, and keep secure.

---

## ConfigMap vs Secret

| | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive data (passwords, tokens, keys) |
| Storage | Plain text | Base64 encoded, encrypted at rest |
| Examples | `APP_COLOR`, `APP_MESSAGE`, URLs, ports | `DB_PASSWORD`, API keys, certificates |
| Docker equivalent | Regular variables in `.env` | Sensitive variables in `.env` |

The reason Kubernetes separates them into two objects is **security** — not just organization. Secrets are stored encrypted in etcd (Kubernetes internal database). In production you can give a Pod permission to read ConfigMaps but not Secrets, or control exactly which Secrets each Pod can access.

---

## How It Works

Three files work together:

```
configmap.yaml  ──→  pod-with-config.yaml  ←──  secret.yaml
                           │
                           ▼
                     configured-pod
                     (variables injected at runtime)
```

The Pod does not read the files directly. Kubernetes reads the ConfigMap and Secret objects from the cluster and injects the values as environment variables into the container when it starts.

---

## Commands Used

```bash
# Generate base64 values for the Secret
echo -n "admin" | base64
echo -n "supersecret123" | base64

# Apply all three manifests
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f pod-with-config.yaml

# Verify the objects were created
kubectl get configmaps
kubectl get secrets
kubectl get pods

# Verify the variables were injected into the Pod
kubectl exec configured-pod -- env | grep -E "APP_COLOR|APP_MESSAGE|DB_USER|DB_PASSWORD"
```

---

## How to Run

```bash
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f pod-with-config.yaml
kubectl exec configured-pod -- env | grep -E "APP_COLOR|APP_MESSAGE|DB_USER|DB_PASSWORD"
```

Expected output:
```
APP_COLOR=blue
APP_MESSAGE=Hello from ConfigMap
DB_USER=admin
DB_PASSWORD=supersecret123
```

Kubernetes automatically decodes the base64 values from the Secret before injecting them into the Pod. The container sees the real value, not the encoded one.

---

## configmap.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: blue
  APP_MESSAGE: "Hello from ConfigMap"
```

### Field breakdown

| Field | Purpose |
|---|---|
| `kind: ConfigMap` | Tells Kubernetes this is a ConfigMap object |
| `metadata.name` | The name used to reference this ConfigMap from other manifests |
| `data` | Key-value pairs — the environment variables and their values |

---

## secret.yaml

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  DB_USER: YWRtaW4=
  DB_PASSWORD: c3VwZXJzZWNyZXQxMjM=
```

### Field breakdown

| Field | Purpose |
|---|---|
| `kind: Secret` | Tells Kubernetes this is a Secret object |
| `type: Opaque` | Generic secret type — used for arbitrary key-value pairs |
| `data` | Key-value pairs with values encoded in base64 |

Values must be base64 encoded. To encode:
```bash
echo -n "your-value" | base64
```

---

## pod-with-config.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configured-pod
spec:
  containers:
    - name: configured-pod
      image: nginx
      env:
        - name: APP_COLOR
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_COLOR
        - name: APP_MESSAGE
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_MESSAGE
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_USER
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_PASSWORD
```

### Field breakdown

| Field | Purpose |
|---|---|
| `env` | List of environment variables to inject into the container |
| `name` | The name of the environment variable as seen inside the container |
| `valueFrom` | Tells Kubernetes to get the value from an external object, not hardcoded |
| `configMapKeyRef` | Reference to a ConfigMap |
| `secretKeyRef` | Reference to a Secret |
| `name` (inside ref) | The name of the ConfigMap or Secret object |
| `key` | The specific variable key inside that ConfigMap or Secret |

### How the reference works

```
env:
  - name: APP_COLOR          ← variable name inside the container
    valueFrom:
      configMapKeyRef:
        name: app-config     ← which ConfigMap to read from
        key: APP_COLOR       ← which key inside that ConfigMap
```

The `name` inside `configMapKeyRef` must match `metadata.name` in `configmap.yaml`.
The `key` must match one of the keys defined under `data` in that ConfigMap.
Same logic applies for `secretKeyRef` and `secret.yaml`.
