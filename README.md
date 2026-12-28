# Three-tier Task Manager | GitOps Deployment

Kubernetes · Amazon EKS · Argo CD · Kustomize · EBS CSI · Docker Hub

[![Kubernetes](https://img.shields.io/badge/Kubernetes-GitOps-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/) [![Argo CD](https://img.shields.io/badge/Argo%20CD-Continuous%20Delivery-EF7B4D?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/) [![Docker Hub](https://img.shields.io/badge/Docker%20Hub-Images-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/arshadkhan007/3-tier-application)

I created this repo to keep my Kubernetes manifests separate from the application source code. The CI pipeline builds and pushes the Docker images, then updates the image tags here using yq. Argo CD watches this repo and deploys the changes.

I first deployed the app on a local kind cluster and then on Amazon EKS. Both use the same application images.

- [Application and CI repo](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App)
- [Successful CI run](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App/actions/runs/52065870847)
- [Image tag update commit](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/d573e9c9150cb17b6928aad2677db10800073abb)

## GitOps flow

```mermaid
flowchart TD
    Code[Application repo] --> CI[GitHub Actions: test, scan, build]
    CI --> Hub[(Docker Hub)]
    Hub --> YQ[yq updates image tags]
    YQ --> Git[This CD repo]
    Git --> KindArgo[Argo CD on kind]
    Git --> EKSArgo[Argo CD on EKS]
    KindArgo --> Kind[Local Kubernetes cluster]
    EKSArgo --> EKS[Amazon EKS cluster]
    Hub -.->|Image pulls| Kind
    Hub -.->|Image pulls| EKS
```

The CI pipeline does not need access to the Kubernetes API. It only updates Git after both scanned images have been published. Argo CD compares the desired state in Git with the actual cluster state and applies any changes. Keeping the manifests in a separate repo also makes it easier to review changes and roll back to a previous image tag.

## Live deployment proof

### Amazon EKS

On December 28, 2026, I deployed the same app on an AWS EKS cluster in us-east-1 (N. Virginia).

| Cluster setup | Details |
| --- | --- |
| Kubernetes | 1.37 |
| Compute | One managed t3.large On-Demand EC2 worker |
| Argo CD | Installed with Helm, v3.6.7 |
| Storage | MySQL StatefulSet with encrypted gp3 EBS PVC |
| IAM | EKS Pod Identity for the EBS CSI controller |
| Application access | kubectl port-forward |

At the time of the screenshot, Argo CD showed Healthy, Synced, 9 synced resources and 13 healthy resources. Two frontend pods, one backend pod, the MySQL StatefulSet, PVC and gp3 StorageClass were running or healthy.

![Argo CD Healthy and Synced on EKS](docs/images/eks-argocd-healthy.png)

[PR #4](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/pull/4) added the EKS configuration. The cluster synced to commit [631e112](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/631e1127b4253a91b6721206bec4f5784d7af945).

**EKS cluster and managed node group**

| EKS cluster | EC2 worker node |
| --- | --- |
| ![EKS cluster Active](docs/images/eks-cluster.png) | ![One t3.large node Ready](docs/images/eks-managed-node.png) |

**Task Manager running on EKS**

![Task Manager accessed using port-forward](docs/images/eks-task-manager.png)

I accessed the app through localhost:18080 using port-forwarding and checked that tasks were visible. The screenshots are from the actual demo; AWS account details and browser tabs are hidden.

### Local kind

Before moving to AWS, I deployed the app on kind. On December 27, 2026, Argo CD synced revision [b6298ac](https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/commit/b6298ac3fbe9268941cfbd09b4e9afdfba7129b9) and I confirmed the app could store records in MySQL.

![Healthy and Synced kind deployment](docs/images/argocd-healthy.png)

## Kubernetes architecture

```mermaid
flowchart TD
    Browser[Browser] -->|Port-forward or kind NodePort| FrontSvc[frontend-service :80]
    FrontSvc --> F1[Frontend pod 1]
    FrontSvc --> F2[Frontend pod 2]
    F1 -->|/api| BackSvc[backend-service :8000]
    F2 --> BackSvc
    BackSvc --> API[FastAPI backend pod]
    API --> DBService[mysql-service :3306]
    DBService --> DB[(MySQL StatefulSet)]
    DB --> PVC[1 GiB RWO PVC]
    PVC --> Local[Local storage on kind]
    PVC --> EBS[gp3 EBS on EKS]
    Config[ConfigMap] -.-> API
    Secret[MySQL Secret] -.-> API
    Secret -.-> DB
```

| Component | Kubernetes resource | Service |
| --- | --- | --- |
| Frontend | Deployment, 2 replicas | NodePort 30080 → port 80 |
| Backend | Deployment, 1 replica | ClusterIP :8000 |
| MySQL | StatefulSet, 1 replica | Headless Service :3306 |

All three workloads have CPU and memory requests and limits, plus readiness and liveness probes. Nginx forwards API requests to the internal backend Service, and the backend connects to MySQL through its Service. The database connection details come from a ConfigMap and a Secret.

### Local storage vs EBS storage

The original kind manifests use a 1 GiB PVC with the standard StorageClass and a local hostPath PV with Retain policy. On EKS, I used Kustomize to reuse the same manifests without the local PV. It changes the MySQL StorageClass to gp3 and sets the volume mount subPath to mysql so the database initializes in its own directory.

```mermaid
flowchart LR
    Argo[Argo CD] --> Kust[Kustomize]
    Kust --> STS[MySQL StatefulSet]
    Kust --> SC[gp3 StorageClass]
    STS --> PVC[MySQL PVC]
    PVC --> CSI[EBS CSI driver]
    SC --> CSI
    IAM[EKS Pod Identity] -.->|AWS permissions| CSI
    CSI --> EBS[(Encrypted gp3 EBS volume)]
    EBS --> DB[MySQL Pod]
```

The driver automatically creates the EBS volume when the PVC is requested and the pod is scheduled. The StorageClass has WaitForFirstConsumer, volume expansion enabled, and the Delete reclaim policy. You don't need to create an EBS volume manually. Be careful when deleting the PVC because that may delete the disk and its data.

## Repo structure

```text
.
├── argocd/
│   ├── application.yml         # kind application
│   └── application-eks.yml     # EKS application
├── K8s/
│   ├── namespace.yml
│   ├── frontend/
│   ├── backend/
│   └── mysql/
├── eks/
│   └── storageclass.yml        # EBS gp3
├── kustomization.yaml         # EKS entry point
├── examples/
│   └── mysql-secret.yml         # Example only
└── docs/images/                # Deployment screenshots
```

The CI pipeline still updates the image fields in K8s/frontend/deployment.yml and K8s/backend/deployment.yml. Both environments use those same files, so I don't need a separate CI pipeline for EKS.

## Deploy locally on kind

You need Docker, kind, kubectl and Argo CD. If you already have a local cluster, skip the kind create command.

```bash
git clone https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-.git
cd Three-Tier-Kubernetes-App-CD-
kind create cluster --name three-tier
kubectl config current-context
kubectl apply -f K8s/namespace.yml
```

### Create the MySQL Secret

The actual password is not stored in Git. You can use [examples/mysql-secret.yml](examples/mysql-secret.yml) as a reference, or create the Secret directly from the terminal.

```bash
read -rs MYSQL_PASSWORD
```

Type a new password and press Enter. It will not be displayed.

```bash
kubectl create secret generic mysql-secret -n task-manager \
  --from-literal=MYSQL_ROOT_PASSWORD="$MYSQL_PASSWORD" \
  --from-literal=MYSQL_DATABASE=task_manager
unset MYSQL_PASSWORD
```

The demo uses the MySQL root user. The backend reads DB_HOST, DB_PORT and DB_USER from the ConfigMap, and DB_PASSWORD and DB_NAME from the Secret. Updating a Secret alone won't change the password in an already initialized database. For a production app, use a separate restricted database user and external secret management.

### Create the Argo CD Application

Once Argo CD is installed on kind, apply the Application manifest once:

```bash
kubectl apply -f https://raw.githubusercontent.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/main/argocd/application.yml
```

The [kind Application](argocd/application.yml) watches the K8s directory on main, with directory recursion, automated sync and self-heal enabled. It deploys to the same cluster. Pruning is not enabled.

```bash
kubectl get applications -n argocd
kubectl get pods,svc,sts,pvc -n task-manager
kubectl get pv
kubectl port-forward -n task-manager svc/frontend-service 3000:80
```

Open http://localhost:3000. You can also use NodePort 30080 if the kind cluster has the correct host port mapping. For a manual demo without Argo CD, create the Secret and run kubectl apply -R -f K8s/. Avoid manual changes when Argo CD is managing the same resources.

## Deploy on Amazon EKS

I used the AWS Management Console to create the cluster for this demo. I kept it small with one managed EC2 worker node. Terraform is not part of this version.

### 1. Create the EKS cluster and worker node

- Select Custom configuration, with EKS Auto Mode off.
- Use an EKS cluster IAM role and a separate EC2 node IAM role.
- Select a VPC with at least two subnets in different Availability Zones.
- Create one managed node group, using t3.large On-Demand and desired capacity 1.
- Ensure the node has outbound access to Docker Hub and GitHub. No SSH access is needed.

For the storage setup, install the EKS Pod Identity Agent and Amazon EBS CSI Driver from the cluster's Add-ons section. Select EKS Pod Identity and create the recommended IAM role for ebs-csi-controller-sa in kube-system. That gives the CSI driver its own AWS permissions rather than assigning them to every node workload.

### 2. AWS CLI authentication (short-lived credentials)

I used a named CLI profile to connect from my laptop, without creating new permanent AWS access keys.

Run these commands with a recent AWS CLI v2 that supports aws login:

```bash
aws login --profile eks-lab
aws sts get-caller-identity --profile eks-lab
```

The first command opens browser login and gets temporary AWS credentials. The STS command confirms which AWS account and IAM identity the CLI is using. STS doesn't create the credentials here. If you get InvalidClientTokenId because of a deleted or expired access key, log in again and check the profile with aws configure list --profile eks-lab.

[Official AWS CLI login guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)

Connect to EKS using the authenticated profile:

```bash
aws eks update-kubeconfig --region us-east-1 --name task-manager-eks --profile eks-lab
kubectl config current-context
kubectl get nodes
kubectl get pods -n kube-system
kubectl get csidrivers
```

The kubeconfig lets kubectl and Helm communicate with the EKS API from my laptop. The API server and scheduler tell the worker node what to run, so I don't have to SSH into EC2 or create a local kind cluster.

### 3. Install Argo CD using Helm

Make sure kubectl is using the EKS context, not kind.

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace
kubectl get pods -n argocd
```

Open the Argo CD UI locally:

```bash
kubectl port-forward -n argocd svc/argocd-server 8080:443
```

Visit https://localhost:8080. Keep the admin interface private.

### 4. Deploy the app

Create the namespace on the EKS cluster, then create mysql-secret with the same commands from the local deployment section. Check the context first so you don't accidentally deploy to kind.

```bash
kubectl create namespace task-manager
kubectl kustomize 'https://github.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-?ref=main'
kubectl apply -f https://raw.githubusercontent.com/ArshadKhan-007/Three-Tier-Kubernetes-App-CD-/main/argocd/application-eks.yml
```

The [EKS Application](argocd/application-eks.yml) points to the root of this repo. The [Kustomize config](kustomization.yaml) includes [the gp3 StorageClass](eks/storageclass.yml) and patches the MySQL PVC. It leaves the kind hostPath PV out of the EKS deployment.

### 5. Verify and access the application

```bash
kubectl get applications -n argocd
kubectl get pods,svc,sts,pvc -n task-manager
kubectl get pv,storageclass
kubectl port-forward -n task-manager svc/frontend-service 18080:80
```

Open http://localhost:18080 and try creating, viewing and deleting tasks. Port-forwarding is only for local access; it doesn't expose the application publicly.

When you're done with the lab, save any data you need and remove the lab resources, EBS volumes, node group and cluster. AWS continues to charge for resources left running.

## Rollback and troubleshooting

Because the image tags are stored in Git, I can review and revert the relevant image update commit, then let Argo CD sync that version. Database schema or data rollback needs to be handled separately.

| Issue | What to check |
| --- | --- |
| OutOfSync | Argo CD repo, main branch, K8s path (kind) or root Kustomize (EKS) |
| CreateContainerConfigError | mysql-secret and backend-config exist in task-manager |
| Backend CrashLoopBackOff | Backend logs, MySQL readiness and correct DB password |
| PVC Pending | StorageClass, EBS CSI driver, Pod Identity and volume events |
| ImagePullBackOff | Correct image tag and access to Docker Hub |
| App not reachable | Service endpoints, port-forward and correct kubectl context |

## What I'd do next

The local and EKS deployments worked, but the current EKS demo runs on only one node. For a production setup, I'd add private worker networking, multiple nodes across Availability Zones, an ALB with HTTPS, a more resilient database or RDS, external secret management, application authentication and monitoring.

