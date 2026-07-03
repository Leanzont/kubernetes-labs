# kubernetes-labs

Hands-on Kubernetes labs built from scratch on Arch Linux using kind (Kubernetes IN Docker).

Each lab has its own folder with a dedicated README explaining what was built, key concepts, and how to run it.

---

## Labs

| Lab | Name | Concepts |
|-----|------|----------|
| [lab01](./lab01_first_pod/) | First Pod | Cluster setup, Nodes, Pods, YAML manifests, kubectl basics |
| [lab02](./lab02_deployment/) | Deployment | Deployments, replicas, self-healing, rolling updates, labels, selectors |
| [lab03](./lab03_services/) | Service (NodePort) | Services, ClusterIP, NodePort, LoadBalancer, selectors, port mapping |
| [lab04](./lab04_configmap_secret/) | ConfigMap and Secret | ConfigMaps, Secrets, base64, environment variables, valueFrom |
| [lab05](./lab05_volumes/) | PersistentVolume and PVC | PersistentVolumes, PersistentVolumeClaims, StorageClass, data persistence |
| [lab06](./lab06_namespaces/) | Namespaces | Namespaces, resource isolation, multi-team environments, -n flag |
| [lab07](./lab07_go_app/) | Go App from Docker Hub | End-to-end deployment, personal image, Deployment + NodePort Service |

---

## Tech Stack

- Kubernetes v1.32.2
- kind v0.27.0
- kubectl v1.36.2
- Arch Linux (VMware VM)

---

## Local Setup

This repo uses **kind** (Kubernetes IN Docker) as the local cluster tool.

```bash
# Create the cluster
kind create cluster --name k8s-labs

# Verify the node is ready
kubectl get nodes
```

No cloud account needed. All labs run locally inside a Docker container acting as a Kubernetes node.
