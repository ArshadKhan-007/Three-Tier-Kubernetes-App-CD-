# Three-tier Task Manager | GitOps & Continuous Delivery

**Kubernetes · Amazon EKS · Argo CD · Kustomize · EBS CSI · Docker Hub**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-GitOps-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/) [![Argo CD](https://img.shields.io/badge/Argo%20CD-Continuous%20Delivery-EF7B4D?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/) [![Docker Hub](https://img.shields.io/badge/Docker%20Hub-Images-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/arshadkhan007/3-tier-application)

This repository is the deployment source of truth for the three-tier Task Manager. It contains declarative Kubernetes manifests, separate from the application source and CI workflows. Successful main CI runs update the frontend and backend image references here using `yq`; Argo CD reconciles the desired state into either a local kind cluster or Amazon EKS. Both environments reuse the same CI-promoted image references; EKS-specific storage is configured through Kustomize.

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
    Manifests -->|direct directory sync| KindArgo[Argo CD on kind]
    Manifests -->|Kustomize render| EKSArgo[Argo CD on EKS]
    KindArgo --> Kind[Local kind cluster]
    EKSArgo --> EKS[Amazon EKS managed node group]
    Hub -.->|image pulls| Kind
    Hub -.->|image pulls| EKS
    classDef blue fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef purple fill:#ede9fe,stroke:#7c3aed,color:#3b0764;
    class Commit,Checks,Build,Push blue;
    class Hub,Update,Manifests green;
    class KindArgo,EKSArgo,Kind,EKS purple;
```

GitHub Actions publishes images and updates Git, not the Kubernetes API. Argo CD watches this repository and, once configured, detects changes and synchronizes the cluster. The two image references belong to the same source commit. Git provides the deployment history and enables rollback of desired state by reverting a promotion commit, followed by synchronization.

**Verification:** the [main CI run](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App/actions/runs/52065870847) passed all 10 jobs, published both images, and [promoted the image tags](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/d573e9c9150cb17b6928aad2677db10800073abb). On December 27, 2026, Argo CD synchronized [CD revision `b6298ac`](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/b6298ac3fbe9268941cfbd09b4e9afdfba7129b9) to a local kind cluster.

## Live deployment proof

### Amazon EKS (December 28, 2026)

[Deployment PR #4](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/pull/4) was synchronized at [revision `631e112`](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/631e1127b4253a91b6721206bec4f5784d7af945) to an Amazon EKS cluster in `us-east-1` (N. Virginia), Kubernetes 1.37. The cluster had one managed `t3.large` On-Demand EC2 worker; Argo CD v3.6.7 reported **Healthy** and **Synced**, with 9 synced resources, 13 healthy resources, and no degraded or missing resources. The frontend served the task manager through port-forwarding, with task records visible in the UI.

![Argo CD on EKS showing Healthy and Synced resources including gp3 and MySQL PVC](docs/images/eks-argocd-healthy.png)

| EKS cluster status | Managed node group |
| --- | --- |
| ![Active EKS cluster with one worker and Pod Identity](docs/images/eks-cluster.png) | ![One Ready t3.large managed EC2 node](docs/images/eks-managed-node.png) |

![Task Manager application running on EKS through local port-forward](docs/images/eks-task-manager.png)

*Screenshots captured during the lab deployment, with browser chrome and AWS account identifiers, endpoints and internal node name cropped or redacted. This demonstrates a real cloud deployment; a public endpoint, high availability and Terraform provisioning were not part of this lab.*

### Local kind (December 27, 2026)

![Argo CD showing Healthy and Synced task-manager resources on kind](docs/images/argocd-healthy.png)

*Argo CD v3.6.6: automatic sync enabled, cluster resources Healthy and Synced, two frontend pods, one backend pod, and MySQL with persistent storage. The running application and inserted MySQL records were verified locally.*

## Kubernetes runtime architecture

```mermaid
flowchart TD
    Browser([Browser]) -->|kubectl port-forward or kind NodePort| FrontSvc[frontend-service :80]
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
    PVC --> PV[(Persistent volume)]
    PV --> KindDisk["kind: local hostPath / standard"]
    PV --> EBSDisk["EKS: encrypted gp3 EBS"]
    classDef network fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef stateful fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef config fill:#ede9fe,stroke:#7c3aed,color:#3b0764;
    class FrontSvc,F1,F2,BackSvc,Backend,DBService network;
    class MySQL,PVC,PV,KindDisk,EBSDisk stateful;
    class Config,Secret config;
```

The frontend Service is a NodePort; in the EKS lab it was accessed through `kubectl port-forward`, not a public load balancer. Nginx forwards API traffic to the internal backend Service; MySQL is addressed through a headless Service. Both deployments are learning environments, not production HA systems.

## Resource inventory

| Tier | Workload | Networking | Health checks |
| --- | --- | --- | --- |
| Frontend | Deployment, 2 replicas | NodePort `30080`, target port `80` | HTTP `/` readiness and liveness |
| Backend | Deployment, 1 replica | ClusterIP `8000` | HTTP `/health` readiness and liveness (process health) |
| MySQL | StatefulSet, 1 replica (`mysql-0`) | Headless Service, port `3306` | `mysqladmin ping` readiness and liveness |

CPU and memory requests/limits are set for all three workloads. MySQL uses `volumeClaimTemplates` for a 1 GiB `ReadWriteOnce` PVC. In kind the class is `standard`, with a declared static `hostPath` PV (`Retain`). In EKS the root Kustomization omits the hostPath PV, patches the claim to `gp3`, and mounts a `mysql` subdirectory to avoid filesystem initialization conflicts. EBS CSI dynamically provisions an encrypted AWS volume in the appropriate AZ; `WaitForFirstConsumer` ensures topology-aware provisioning. The cloud StorageClass allows expansion and uses `Delete` reclaim policy, so deleting the PVC can delete its backing volume.

## Repository structure

```text
.
├── argocd/
│   ├── application.yml        # kind bootstrap
│   └── application-eks.yml    # EKS bootstrap
├── docs/
│   └── images/
│       ├── argocd-healthy.png  # kind evidence
│       └── eks-*.png           # EKS evidence
├── eks/
│   └── storageclass.yml        # Encrypted gp3 EBS
├── kustomization.yaml          # EKS render entry point
├── K8s/                        # Shared manifests and kind sync path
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

## Deploy on Amazon EKS

The demonstrated EKS lab uses a separately provisioned managed control plane and one On-Demand EC2 node (`t3.large`, desired capacity 1). EKS was configured manually through the AWS console; Terraform and public ingress are not included.

### 1. Prepare EKS infrastructure

- Create a standard EKS cluster (Auto Mode disabled) in a VPC with subnets in at least two Availability Zones, using a dedicated cluster IAM role. Add a managed node group with a separate EC2 node IAM role, outbound access to Docker Hub/GitHub, and no public SSH access.
- Enable EKS Pod Identity Agent and Amazon EBS CSI Driver add-ons. Associate the driver controller service account `kube-system/ebs-csi-controller-sa` with its recommended EBS IAM role through EKS Pod Identity. Restrict storage permissions to the driver rather than assigning them to every workload.
### AWS CLI authentication (short-lived credentials)

Use a recent AWS CLI v2 release that supports `aws login`. Instead of creating permanent access keys, authenticate with the existing AWS console session and store the temporary credentials under a dedicated profile:

```bash
aws login --profile eks-lab
aws sts get-caller-identity --profile eks-lab
```

The first command opens browser authentication and obtains temporary AWS credentials. The second command calls AWS STS to verify the authenticated account and IAM principal; it does not generate credentials itself. Use the same identity that created the cluster, or an identity explicitly granted EKS access. If a stale saved profile produces `InvalidClientTokenId`, authenticate again and check the profile with `aws configure list --profile eks-lab`. Do not create root access keys or commit any credentials. See [AWS CLI console login documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html).

Connect kubectl to the EKS API using that profile:

```bash
aws eks update-kubeconfig --region us-east-1 --name task-manager-eks --profile eks-lab
kubectl config current-context
kubectl get nodes
kubectl get pods -n kube-system
kubectl get csidrivers
```

The kubeconfig records the EKS API endpoint, certificate information and AWS CLI authentication configuration; kubectl obtains an EKS authentication token using the configured AWS identity. No SSH connection to the EC2 worker is needed.

The cluster and node should be Active/Ready; `ebs.csi.aws.com` should be registered.

### 2. Install Argo CD using Helm

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace
kubectl get pods -n argocd
```

Use a local port-forward for the Argo CD UI rather than exposing its administrative interface publicly.

```bash
kubectl port-forward -n argocd svc/argocd-server 8080:443
```

### 3. Bootstrap the GitOps application

Create the `task-manager` namespace and `mysql-secret` as described in the local deployment section. Use a fresh password on a fresh cluster, and keep credentials outside Git.

```bash
kubectl create namespace task-manager
read -rs MYSQL_PASSWORD
```

Type the password at the prompt (it will not be displayed), then run:

```bash
kubectl create secret generic mysql-secret -n task-manager \
  --from-literal=MYSQL_ROOT_PASSWORD="$MYSQL_PASSWORD" \
  --from-literal=MYSQL_DATABASE=task_manager
unset MYSQL_PASSWORD
kubectl apply -f https://raw.githubusercontent.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/main/argocd/application-eks.yml
```

The [EKS Application](argocd/application-eks.yml) tracks `main` at the repository root as a Kustomize source. [kustomization.yaml](kustomization.yaml) composes the shared app manifests and [eks/storageclass.yml](eks/storageclass.yml), without including the local PV. No separate Docker image or CI workflow is necessary.

```mermaid
flowchart LR
    Git[CD repo main] --> Argo[Argo CD on EKS]
    Argo --> Kust[Kustomize render]
    Kust --> Workloads[Shared app deployments]
    Kust --> SC[gp3 StorageClass]
    Workloads --> STS[MySQL StatefulSet]
    STS --> PVC[MySQL PVC]
    SC --> CSI[EBS CSI controller]
    PVC --> CSI
    Identity[EKS Pod Identity] -.->|scoped IAM credentials| CSI
    CSI --> EBS[(Encrypted gp3 volume)]
    EBS --> STS
```

### 4. Verify the cloud deployment

```bash
kubectl get applications -n argocd
kubectl get pods,svc,sts,pvc -n task-manager
kubectl get pv,storageclass
kubectl port-forward -n task-manager svc/frontend-service 18080:80
```

Open <http://localhost:18080> and exercise task creation, listing and deletion. The port-forward is local to your laptop; it does not open a public endpoint. The EKS screenshots above show the healthy synchronized deployment and the working task list.

When finished with a disposable lab, preserve any necessary data or screenshots, remove the lab workloads and confirm EBS volumes are cleaned up before deleting the node group and EKS cluster. AWS resources may incur charges until deleted.

## Release tracking and rollback

- Frontend and backend are published in the same Docker Hub repository with `frontend-<source SHA>` and `backend-<source SHA>` tags.
- The application CI updates `K8s/frontend/deployment.yml` and `K8s/backend/deployment.yml` together, after both image pushes succeed.
- To roll back an application image release, review and revert the relevant GitOps promotion commit (without reverting unrelated changes), then sync the resulting revision. Kubernetes performs a Deployment rollout. Database schema rollback is a separate concern.
- Argo CD does not change image tags on its own. The desired image versions are recorded in Git.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Application `OutOfSync` | Confirm repository/branch and source type: `K8s/` directory (kind) or root Kustomize (EKS). |
| `CreateContainerConfigError` | Check `mysql-secret` and `backend-config` exist in `task-manager`. |
| Backend restarts | Inspect logs and MySQL readiness; verify database name and credentials. |
| PVC pending | Inspect `kubectl describe pvc -n task-manager` and StorageClass/PV compatibility. |
| `ImagePullBackOff` | Verify the referenced SHA tag exists and Docker Hub is reachable. |
| Frontend not reachable | Check Service endpoints, readiness, NodePort mapping or use port-forwarding. |

## Production considerations

This project demonstrates both local kind and a single-node managed EKS deployment with encrypted EBS-backed MySQL. Production hardening would require private worker networking, a multi-AZ node group and database resilience or managed RDS, a dedicated database user, external secret management, ALB/Ingress with TLS, authentication, network policies and production observability. These are not claimed as implemented here.

## License

No license file is currently provided.
