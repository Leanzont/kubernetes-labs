# Lab05 — PersistentVolume and PersistentVolumeClaim

In this lab we created persistent storage in Kubernetes using PersistentVolumes and PersistentVolumeClaims, and proved that data survives Pod deletion.

---

## Why Volumes?

When a Pod crashes and Kubernetes recreates it through self-healing, the new Pod starts completely empty. Any data that existed inside the previous Pod is lost — even if the app is back up, the data is gone.

This matters for databases, file uploads, logs, or any app that writes data. Volumes solve this by storing data **outside the Pod**. When a new Pod is created, it mounts the same storage and finds the data exactly as it was left.

---

## Volume vs PersistentVolume

| Concept | What it is |
|---|---|
| **Volume** | Temporary storage — exists only while the Pod is alive |
| **PersistentVolume (PV)** | Permanent storage — survives Pod deletion and recreation |

In this lab we used PersistentVolume — the one that actually solves the data loss problem.

---

## PV and PVC — How They Work Together

**PersistentVolume (PV)** — the physical storage. You tell Kubernetes "this disk space is available."

**PersistentVolumeClaim (PVC)** — the storage request. A Pod never uses a PV directly — it requests storage through a PVC. Kubernetes connects the PVC to an available PV automatically.

**Pod** — mounts the storage using the PVC.

```
PersistentVolume (the disk)
        ↑
PersistentVolumeClaim (the request)
        ↑
Pod (uses the storage)
```

A good analogy: the PV is a hard disk with available space. The PVC is the request that says "I need 500Mi from whatever disk is available." Kubernetes matches them.

---

## Important Note — kind and StorageClass

With kind, you do not need to create the PV manually. kind has a built-in StorageClass (`standard`) with `WaitForFirstConsumer` binding mode — it creates the storage automatically when a Pod first uses the PVC. The PVC stays in `Pending` status until a Pod claims it, which is expected behavior.

---

## Commands Used

```bash
# Apply the manifests
kubectl apply -f persistent-volume-claim.yaml
kubectl apply -f pod-with-volume.yaml

# Verify PVC is bound
kubectl get pvc

# Verify Pod is running
kubectl get pods

# Write data to the volume
kubectl exec volume-pod -- sh -c "echo 'Hello from volume' > /usr/share/nginx/html/index.html"

# Delete the Pod
kubectl delete pod volume-pod

# Recreate the Pod
kubectl apply -f pod-with-volume.yaml

# Verify data survived
kubectl exec volume-pod -- cat /usr/share/nginx/html/index.html
```

---

## How to Run

```bash
kubectl apply -f persistent-volume-claim.yaml
kubectl apply -f pod-with-volume.yaml
kubectl get pvc
kubectl get pods
```

---

## Persistence Test

```bash
# Write data into the Pod
kubectl exec volume-pod -- sh -c "echo 'Hello from volume' > /usr/share/nginx/html/index.html"

# Delete the Pod completely
kubectl delete pod volume-pod

# Recreate it from scratch
kubectl apply -f pod-with-volume.yaml

# Data is still there
kubectl exec volume-pod -- cat /usr/share/nginx/html/index.html
# Output: Hello from volume
```

The Pod was deleted and recreated from scratch. The file survived because it was stored in the PVC — not inside the Pod. This is exactly what PersistentVolumes are for.

---

## persistent-volume-claim.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: lab-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 500Mi
```

### Field breakdown

| Field | Purpose |
|---|---|
| `kind: PersistentVolumeClaim` | Tells Kubernetes this is a storage request |
| `metadata.name` | The name used to reference this PVC from the Pod |
| `accessModes: ReadWriteOnce` | Only one Pod can write to this storage at a time |
| `storageClassName: standard` | Which StorageClass to use — must match what the cluster provides |
| `resources.requests.storage` | How much storage to request — must be less than or equal to the PV size |

---

## pod-with-volume.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-pod
spec:
  containers:
    - name: volume-pod
      image: nginx
      volumeMounts:
        - name: lab-storage
          mountPath: /usr/share/nginx/html
  volumes:
    - name: lab-storage
      persistentVolumeClaim:
        claimName: lab-pvc
```

### Field breakdown

| Field | Purpose |
|---|---|
| `volumeMounts` | Defines where the volume is mounted inside the container |
| `volumeMounts.name` | Must match the name defined in `volumes` |
| `mountPath` | The path inside the container where the volume is accessible |
| `volumes` | Declares which volumes the Pod uses |
| `volumes.name` | The name used to connect `volumeMounts` and `volumes` |
| `persistentVolumeClaim.claimName` | The name of the PVC to use — must match `metadata.name` in the PVC |

### How the connection works

```
volumes:
  - name: lab-storage              ← volume name (internal reference)
    persistentVolumeClaim:
      claimName: lab-pvc           ← connects to the PVC object

volumeMounts:
  - name: lab-storage              ← must match volumes.name
    mountPath: /usr/share/nginx/html  ← where it appears inside the container
```
