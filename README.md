# Mattermost on Kubernetes (NodePort)

<p align="center">
  <img src="assets/mattermost-logo.jpg" alt="Mattermost Logo" width="180" />
</p>

Deploy **Mattermost Team Edition** on Kubernetes, exposed via a **NodePort** service, with PostgreSQL as the database.

## Architecture

| Component   | Image                                      | Service type | Port   |
|-------------|--------------------------------------------|--------------|--------|
| Mattermost  | `mattermost/mattermost-team-edition:9.11.2` | NodePort     | 30665  |
| PostgreSQL  | `postgres:16-alpine`                       | ClusterIP    | 5432   |

```
Browser  --->  NodeIP:30665  --->  Mattermost Pod (:8065)
                                      |
                                      +--->  PostgreSQL (:5432)
```

## Prerequisites

- A running Kubernetes cluster (`minikube`, `kind`, `k3s`, etc.)
- `kubectl` configured for that cluster
- A default StorageClass (for PVCs), or edit the PVC specs as needed

## Project layout

```
.
├── README.md
├── assets/
│   └── mattermost-logo.jpg
└── k8s/
    ├── kustomization.yaml
    ├── namespace.yaml
    ├── postgres/
    │   ├── secret.yaml
    │   ├── pvc.yaml
    │   ├── deployment.yaml
    │   └── service.yaml
    └── mattermost/
        ├── secret.yaml
        ├── configmap.yaml
        ├── pvc.yaml
        ├── deployment.yaml
        └── service.yaml
```

## Deploy

Apply everything with Kustomize:

```bash
kubectl apply -k k8s/
```

Or apply files in order:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/postgres/
kubectl apply -f k8s/mattermost/
```

Wait until pods are ready:

```bash
kubectl get pods -n mattermost -w
```

Check the NodePort service:

```bash
kubectl get svc -n mattermost mattermost
```

## Access Mattermost

Open:

```text
http://<NODE_IP>:30665
```

Examples:

| Environment | How to get the address |
|-------------|------------------------|
| minikube    | `minikube service mattermost -n mattermost --url` |
| kind        | Use the node IP + port `30665` |
| bare metal / VMs | Use any worker node IP + port `30665` |

On first visit, create the system admin account in the Mattermost setup wizard.

## Configuration

### Site URL

Edit `k8s/mattermost/configmap.yaml` and set `MM_SERVICESETTINGS_SITEURL` to your real URL, for example:

```yaml
MM_SERVICESETTINGS_SITEURL: "http://192.168.1.10:30665"
```

Then re-apply:

```bash
kubectl apply -f k8s/mattermost/configmap.yaml
kubectl rollout restart deployment/mattermost -n mattermost
```

### Credentials (dev defaults)

| Setting            | Default        |
|--------------------|----------------|
| Postgres user      | `mattermost`   |
| Postgres password  | `mattermost`   |
| Postgres database  | `mattermost`   |
| NodePort           | `30665`        |

Change passwords in:

- `k8s/postgres/secret.yaml`
- `k8s/mattermost/secret.yaml` (keep the datasource string in sync)

**Do not use these defaults in production.**

### Change NodePort

Edit `k8s/mattermost/service.yaml`:

```yaml
nodePort: 30665   # valid range: 30000-32767
```

## Useful commands

```bash
# Status
kubectl get all,pvc -n mattermost

# Logs
kubectl logs -n mattermost -l app=mattermost -f
kubectl logs -n mattermost -l app=postgres -f

# Shell into Mattermost
kubectl exec -it -n mattermost deploy/mattermost -- /bin/sh
```

## Uninstall

```bash
kubectl delete -k k8s/
```

Note: depending on your StorageClass, PVCs (and data) may remain until you delete them explicitly:

```bash
kubectl delete pvc -n mattermost --all
```

## Notes

- This setup is intended for **lab / development** use.
- PostgreSQL and Mattermost data use PersistentVolumeClaims.
- For production, prefer Secrets from a vault, managed Postgres, object storage for files, TLS (Ingress), and the [Mattermost Operator](https://docs.mattermost.com/deployment-guide/server/deploy-kubernetes.html).
