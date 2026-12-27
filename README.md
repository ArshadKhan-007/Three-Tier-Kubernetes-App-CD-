# Three-tier Task Manager | GitOps & Continuous Delivery

**Kubernetes manifests · Argo CD · Docker Hub · Declarative deployment**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-GitOps-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/) [![Argo CD](https://img.shields.io/badge/Argo%20CD-Continuous%20Delivery-EF7B4D?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/) [![Docker Hub](https://img.shields.io/badge/Docker%20Hub-Images-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/arshadkhan007/3-tier-application)

This repository is the deployment source of truth for the three-tier Task Manager. It contains declarative Kubernetes manifests, separate from the application source and CI workflows. Successful main CI runs update the frontend and backend image references here using `yq`; Argo CD can reconcile the desired state into a Kubernetes cluster.

**[Application and CI repository ↗](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App)** · **[Latest verified promotion example ↗](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/d573e9c9150cb17b6928aad2677db10800073abb)**

## GitOps delivery architecture

```mermaid
flowchart TD
    subgraph CI["Application repo — continuous integration"]
        Commit[Reviewed code merged to main] --> Checks[Tests · Gitleaks · SonarCloud · Trivy]
        Checks --> Build[Build and scan frontend + backend images]
        Build --> Push[Publish both SHA-tagged images]
    end
    Push --> Hub[(Docker Hub)]
    Push --> Update[yq + single Git commit]
    subgraph CD["This repository — desired state"]
        Update --> Manifests[main:K8s/<br/>frontend and backend image tags]
    end
    Manifests -->|watch / sync| Argo[Argo CD]
    Argo -->|reconcile manifests| Cluster[Kubernetes cluster]
    Hub -.->|kubelet pulls images| Cluster
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764;
    class Commit,Checks,Build,Push blue;
    class Hub,Update,Manifests green;
    class Argo,Cluster purple;
```

GitHub Actions publishes images and updates Git, not the Kubernetes API. Argo CD watches this repository and, once configured, detects changes and synchronizes the cluster. The two image references belong to the same source commit. Git provides the deployment history and enables rollback of desired state by reverting a promotion commit, followed by synchronization.

**Verification:** the [main CI run](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App/actions/runs/52065870847) passed all 10 jobs, published both images, and [promoted the image tags](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/d573e9c9150cb17b6928aad2677db10800073abb). On December 27, 2026, Argo CD synchronized [CD revision `b6298ac`](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/b6298ac3fbe9268941cfbd09b4e9afdfba7129b9) to a local kind cluster.

## Live deployment proof

![Argo CD showing Healthy and Synced task-manager resources on kind](docs/images/argocd-healthy.png)

*Argo CD v3.6.6: automatic sync enabled, cluster resources Healthy and Synced, two frontend pods, one backend pod, and MySQL with persistent storage. The running application and inserted MySQL records were verified locally.*

## Kubernetes runtime architecture

```mermaid
flowchart TD
    Browser([Browser]) -->|NodePort 30080| FrontSvc[frontend-service :80]
    subgraph Namespace["Kubernetes namespace: task-manager"]
        FrontSvc --> F1[Frontend replica 1<br/>React + Nginx :80]
        FrontSvc --> F2[Frontend replica 2<br/>React + Nginx :80]
        F1 -->|/api| BackSvc[backend-service<br/>ClusterIP :8000]
        F2 -->|/api| BackSvc
        BackSvc --> Backend[Backend Deployment<br/>FastAPI :8000, 1 replica]
        Backend -->|MySQL protocol| DBService[mysql-service<br/>Headless :3306]
        DBService --> MySQL[(mysql-0<br/>StatefulSet, MySQL 8)]
        MySQL --> PVC[(mysql-storage PVC<br/>1 GiB, RWO)]
        Config[backend-config<br/>ConfigMap] -.-> Backend
        Secret[mysql-secret<br/>created outside Git] -.-> Backend
        Secret -.-> MySQL
    end
    PVC --> PV[(Persistent volume<br/>StorageClass: standard)]
    classDef network fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef stateful fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef config fill:#ede9fe,stroke:#7c3aed,color:#3b0764;
    class FrontSvc,F1,F2,BackSvc,Backend,DBService network;
    class MySQL,PVC,PV stateful;
    class Config,Secret config;
```

Only the frontend Service is exposed through NodePort. Nginx forwards API traffic to the internal backend Service; MySQL is addressed through a headless Service. The manifests provide a single-node learning setup, not a production highly available database.

## Resource inventory

| Tier | Workload | Networking | Health checks |
| --- | --- | --- | --- |
| Frontend | Deployment, 2 replicas | NodePort `30080`, target port `80` | HTTP `/` readiness and liveness |
| Backend | Deployment, 1 replica | ClusterIP `8000` | HTTP `/health` readiness and liveness (process health) |
| MySQL | StatefulSet, 1 replica (`mysql-0`) | Headless Service, port `3306` | `mysqladmin ping` readiness and liveness |

CPU and memory requests/limits are set for all three workloads. MySQL uses `volumeClaimTemplates` for a 1 GiB `ReadWriteOnce` claim with StorageClass `standard`. A static `hostPath` PersistentVolume is also declared at `/var/lib/mysql-data` with reclaim policy `Retain`; inspect the claim's actual binding because the cluster may dynamically provision another suitable volume. HostPath is appropriate only for a local demo, not portable production storage.

## Repository structure

```text
.
├── argocd/
│   └── application.yml        # Declarative Application bootstrap
├── docs/
│   └── images/
│       └── argocd-healthy.png  # Local deployment proof
├── K8s/                        # Argo CD sync path
│   ├── namespace.yml
│   ├── frontend/
│   │   ├── deployment.yml
│   │   └── service.yml
│   ├── backend/
│   │   ├── ConfigMap.yml
│   │   ├── deployment.yml
│   │   └── service.yml
│   └── mysql/
│       ├── headless-service.yml
│       ├── pv.yml
│       └── statefulset.yml
└── examples/
    └── mysql-secret.yml        # Placeholder only; never synced by Argo CD
```

## Deploy locally

Prerequisites: Docker, kind, `kubectl`, and an installed Argo CD instance for GitOps synchronization. The images are publicly published to Docker Hub.

```bash
git clone https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-.git
cd Three-Tier-Kubernetes-App-CD-
kind create cluster --name three-tier
kubectl config current-context
kubectl apply -f K8s/namespace.yml
```

If you already have a suitable cluster, skip cluster creation and verify the active context before applying changes.

### 1. Create the database Secret

The Secret is intentionally not in the Argo CD sync directory. On a fresh cluster, copy [examples/mysql-secret.yml](examples/mysql-secret.yml) outside the checkout and replace the placeholder with a fresh password. Apply your local file before syncing the workloads:

```bash
kubectl apply -f /path/to/local-mysql-secret.yml
```

Use `MYSQL_DATABASE=task_manager`. The backend reads `DB_HOST`, `DB_PORT` and `DB_USER` from the ConfigMap; `DB_PASSWORD` and `DB_NAME` are read from the Secret. The demo uses the MySQL root user; a deployed production system should use a dedicated restricted database user. Do not commit real passwords, and do not overwrite an existing Secret unless intentionally rotating credentials. Updating the Secret alone does not change the password in an initialized MySQL database.

### 2. Configure Argo CD

With Argo CD installed, apply the tracked [Application manifest](argocd/application.yml) once to bootstrap the same-cluster application:

```bash
kubectl apply -f https://raw.githubusercontent.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/main/argocd/application.yml
```

The manifest is shown below. It lives outside the `K8s/` sync path; subsequent image updates are picked up automatically.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: task-manager
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-.git
    targetRevision: main
    path: K8s
    directory:
      recurse: true
  destination:
    server: https://kubernetes.default.svc
    namespace: task-manager
  syncPolicy:
    automated:
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Directory recursion is required because the manifests are nested. The sample enables automated sync and self-healing, but leaves pruning disabled; review deletion behavior before enabling pruning. Creation order does not guarantee inter-tier readiness: the backend creates its table on import and may restart until MySQL is reachable.

### 3. Verify and access the application

```bash
kubectl get applications -n argocd
kubectl get pods,svc,deploy,sts,pvc -n task-manager
kubectl get pv
kubectl rollout status deployment/frontend -n task-manager
kubectl rollout status deployment/backend -n task-manager
kubectl rollout status statefulset/mysql -n task-manager
kubectl port-forward svc/frontend-service 3000:80 -n task-manager
```

Open <http://localhost:3000> and create, list and delete a task to verify the complete request path. For direct access to NodePort on kind, map host port 30080 to node container port 30080 at cluster creation; port-forwarding avoids that extra configuration.

### Alternative: manual deployment (without Argo CD)

After creating the namespace and Secret, apply the manifests using `kubectl apply -R -f K8s/`. Wait for the pods to be ready and verify the app as above. Prefer Argo CD for ongoing changes; avoid applying competing edits by hand to resources under GitOps management.

## Release tracking and rollback

- Frontend and backend are published in the same Docker Hub repository with `frontend-<source SHA>` and `backend-<source SHA>` tags.
- The application CI updates `K8s/frontend/deployment.yml` and `K8s/backend/deployment.yml` together, after both image pushes succeed.
- To roll back an application image release, review and revert the relevant GitOps promotion commit (without reverting unrelated changes), then sync the resulting revision. Kubernetes performs a Deployment rollout. Database schema rollback is a separate concern.
- Argo CD does not change image tags on its own. The desired image versions are recorded in Git.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Application `OutOfSync` | Confirm Argo CD source URL, branch `main`, path `K8s`, recursion, and sync status. |
| `CreateContainerConfigError` | Check `mysql-secret` and `backend-config` exist in `task-manager`. |
| Backend restarts | Inspect logs and MySQL readiness; verify database name and credentials. |
| PVC pending | Inspect `kubectl describe pvc -n task-manager` and StorageClass/PV compatibility. |
| `ImagePullBackOff` | Verify the referenced SHA tag exists and Docker Hub is reachable. |
| Frontend not reachable | Check Service endpoints, readiness, NodePort mapping or use port-forwarding. |

## Production considerations

This is a local kind reference architecture. Production migration would require persistent storage backed by cloud CSI or managed MySQL, a dedicated DB account, external secret management, ingress with TLS, authentication and network policies, and appropriate replicas and availability controls. These are not claimed as implemented here.

## License

No license file is currently provided.
