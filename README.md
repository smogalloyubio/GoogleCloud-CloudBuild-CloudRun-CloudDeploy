# Cloud-Native Web Application on Google Kubernetes Engine (GKE)
## Infrastructure as Code | CI/CD | GitOps | Disaster Recovery

<p align="center">
<img src="https://skillicons.dev/icons?i=gcp" width="60"/>
<img src="https://skillicons.dev/icons?i=kubernetes" width="60"/>
<img src="https://skillicons.dev/icons?i=docker" width="60"/>
<img src="https://skillicons.dev/icons?i=terraform" width="60"/>
<img src="https://skillicons.dev/icons?i=githubactions" width="60"/>
<img src="https://skillicons.dev/icons?i=git" width="60"/>
<img src="https://skillicons.dev/icons?i=typescript" width="60"/>
<img src="https://skillicons.dev/icons?i=nodejs" width="60"/>
<img src="https://skillicons.dev/icons?i=react" width="60"/>
</p>

---

## 1. Project Overview

This project demonstrates the deployment and operation of a cloud-native Netflix-style web application on **Google Kubernetes Engine (GKE)**.

It brings together several core DevOps and cloud-native practices to demonstrate how application infrastructure can be provisioned, containerized, delivered, deployed, and recovered using automation and declarative configuration.

The platform uses:

- **Terraform** to provision Google Cloud infrastructure.
- **Google Kubernetes Engine (GKE)** to orchestrate application containers.
- **Docker** to package the React application into a container image.
- **GitHub Actions** to automate application builds and container image publishing.
- **Google Artifact Registry** to store container images.
- **Argo CD** to implement GitOps-based Kubernetes deployment.
- **Velero** to back up and restore Kubernetes resources.
- **Google Cloud Storage (GCS)** as the documented cloud backup destination.

## 2. Project Objectives

The main objectives are to:

1. Provision cloud infrastructure using Terraform.
2. Create a custom Google Cloud VPC and subnet.
3. Deploy a managed Kubernetes cluster using GKE.
4. Containerize a React application using Docker.
5. Automate image building and publishing with GitHub Actions.
6. Store application images in Google Artifact Registry.
7. Deploy Kubernetes workloads using declarative manifests.
8. Configure Argo CD to manage application deployment through GitOps.
9. Implement Kubernetes backup and recovery using Velero.
10. Validate the recovery process by backing up and restoring application resources.

## 3. Architecture Overview
![project architectural diagram](https://github.com/smogalloyubio/gke-gitops-disaster-recovery/blob/main/picture/velero-minio.jpg)

The project is organised around three main areas:

| Layer | Technologies | Responsibility |
|---|---|---|
| Infrastructure | Terraform, Google Cloud VPC, GKE | Provision cloud resources and Kubernetes infrastructure |
| Application delivery | React, TypeScript, Docker, GitHub Actions, Artifact Registry | Build and publish the application image |
| Deployment and recovery | Kubernetes, Argo CD, Velero, GCS | Deploy workloads, manage desired state, and support recovery |

### Architecture Diagram

![Achitecturela Diagram]()

The intended application delivery workflow is:

1. Application source code is maintained in GitHub.
2. GitHub Actions checks out the source code and builds the Docker image.
3. The container image is published to a container registry.
4. Kubernetes manifests define the desired application deployment.
5. Argo CD monitors the configured Git repository and synchronizes the manifests with GKE.
6. Velero creates Kubernetes backups and stores them in the configured backup storage.
7. A restore operation can recreate backed-up Kubernetes resources when recovery is required.

---

# 4. Application Development and Containerization

## Application Overview

The application is a Netflix-style movie browsing interface built with React and TypeScript.

The frontend includes:

- Navigation interface.
- Featured movie banner.
- Movie categories and content rows.
- Movie cards.
- Movie details modal.
- Movie data loading through a Gemini integration.
- Mock movie data as a fallback when no Gemini API key is configured.

The application uses Vite as its frontend build tool.

### Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| TypeScript | Application development |
| Vite | Development server and production build |
| Google Gemini API | Optional generated movie data |
| Docker | Container packaging |
| NGINX | Serving the production frontend |

## Run the Application Locally

### Prerequisites

Install the following:

- Git
- Node.js and npm
- Docker and Docker Compose
- A Google Gemini API key (optional)

### Clone the Repository

```bash
git clone https://github.com/smogalloyubio/gke-gitops-disaster-recovery.git

cd gke-gitops-disaster-recovery
```

### Install Dependencies

```bash
npm install
```

### Configure the Environment

The repository provides an example environment file.

Create your local environment file:

```bash
cp .env.local.example .env.local
```

Add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

The application can also use mock movie data when the API key is not configured.

### Start the Development Server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

### Build the Application

```bash
npm run build
```

Vite generates the production build in the `dist` directory.

## Run with Docker Compose

The repository includes a Dockerfile and Docker Compose configuration.

Build and start the application:

```bash
docker compose up --build -d
```

Check the running container:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Access the application:

```text
http://localhost:8080
```

Stop the application:

```bash
docker compose down
```

The Dockerfile uses a multi-stage build:

1. A Node.js build stage installs dependencies and builds the React application.
2. An NGINX runtime stage serves the generated static files.

---

# 5. Infrastructure Provisioning with Terraform

## Objective

The infrastructure layer provides the cloud foundation required to run the application on GKE.

Terraform is used to define and provision the Google Cloud resources through Infrastructure as Code.

This approach makes infrastructure configuration repeatable and version-controlled.

### Infrastructure Components

| Resource | Purpose |
|---|---|
| Google Cloud VPC | Provides the network foundation |
| Subnet | Defines the IP address range for the cluster |
| GKE Cluster | Provides managed Kubernetes orchestration |
| GKE Node Pool | Provides compute capacity for application workloads |
| IAM and Google Cloud authentication | Supports access to Google Cloud resources |

### Terraform Project Structure

```text
terraform/
├── main.tf
├── provider.tf
├── variable.tf
├── terraform.tfvars
├── output.tf
└── modules/
    ├── compute/
    │   ├── main.tf
    │   ├── output.tf
    │   └── variable.tf
    └── network/
        ├── main.tf
        ├── output.tf
        └── varaible.tf
```

The Terraform configuration separates network and compute resources into reusable modules.

### Terraform Deployment

![Terraform Deployment](https://github.com/smogalloyubio/GoogleCloud-Disaster-Recovery-project-/blob/main/picture/Screenshot%202026-01-24%20at%2011.47.27.png)

### Configure Google Cloud Authentication

Authenticate with Google Cloud:

```bash
gcloud auth login
gcloud auth application-default login
```

Set the active Google Cloud project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Ensure that the project ID in `terraform/terraform.tfvars` matches your Google Cloud project.

### Install Terraform

On Ubuntu:

```bash
sudo apt-get update

sudo apt-get install -y \
  gnupg \
  software-properties-common

wget -O- https://apt.releases.hashicorp.com/gpg | \
  gpg --dearmor | \
  sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt-get update

sudo apt-get install terraform
```

### Initialise Terraform

Navigate to the Terraform directory:

```bash
cd terraform
```

Initialise the working directory:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review the execution plan:

```bash
terraform plan
```

Provision the infrastructure:

```bash
terraform apply
```

Review the proposed changes and confirm the deployment when prompted.

### Terraform Provisioning Evidence

![Terraform  apply command](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2012.18.12.png):**

![Terraform  modoles](https://github.com/smogalloyubio/Googlecloud-Disaster-project-01/blob/main/picture/Screenshot%202026-01-24%20at%2012.25.09.png)

---

# 6. CI/CD Automation with GitHub Actions

## Objective

The CI/CD stage automates the application build and container image publishing process.

Instead of manually building and pushing Docker images, GitHub Actions executes the configured workflow when changes are pushed to the repository.

### Pipeline Responsibilities

The configured workflows include:

- Checking out application source code.
- Building the React application.
- Building a Docker image.
- Tagging the image.
- Authenticating with the relevant container registry.
- Publishing the image.

### GitHub Actions Workflow

The repository contains two workflow files:

```text
.github/
└── workflows/
    ├── google-cloud-deployment.yml
    └── google-cloud-pipeline.yml
```

The Docker Hub workflow builds and publishes the application image to Docker Hub.

The Google Cloud workflow is intended to build and publish the application image to Google Artifact Registry.

### CI/CD Pipeline

**![Gitaction pipeline](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2011.12.05.png)**

## Google Artifact Registry

Google Artifact Registry is used as the container image repository for the GKE deployment.

It provides a central location for storing and retrieving application images.

![artifact registry](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2011.11.50.png)

![Artifact  registry image](https://github.com/smogalloyubio/Googlecloud-Disaster-project-01/blob/main/picture/Screenshot%202026-01-24%20at%2013.42.09.png)

---

# 7. Kubernetes Deployment on GKE

## Objective

After provisioning the GKE cluster and publishing the application image, the next stage is to deploy the application using Kubernetes manifests.

The repository contains Kubernetes Deployment and Service definitions.

### Kubernetes Resources

| Resource | Responsibility |
|---|---|
| Deployment | Manages application replicas |
| Service | Exposes the application through a stable endpoint |
| Namespace | Provides logical workload separation |

### Kubernetes Manifest Structure

```text
manifest/
├── deployment.yml
└── service.yml
```

The deployment manifest defines the application image, replica count, labels, and container port.

The Service manifest exposes the application through a Google Cloud load balancer.

### GKE Cluster

![Google kubernstes cluster](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2012.33.10.png)

### Verify Cluster Access

After configuring your Kubernetes credentials:

```bash
kubectl get nodes
```

Check the available namespaces:

```bash
kubectl get namespaces
```

Inspect the application resources:

```bash
kubectl get deployments --all-namespaces
kubectl get services --all-namespaces
```

---

# 8. GitOps Deployment with Argo CD

## Objective

Argo CD is used to implement GitOps-based application deployment.

Git acts as the source of truth for the Kubernetes manifests, while Argo CD monitors the configured repository and reconciles the cluster with the desired application configuration.

This approach improves deployment consistency, visibility, and traceability.

### Why GitOps?

Traditional Kubernetes deployment often requires engineers to manually apply configuration changes.

GitOps introduces a declarative deployment model where:

- Kubernetes configuration is stored in Git.
- Changes are reviewed and version-controlled.
- Argo CD monitors the configured repository.
- Argo CD synchronizes the desired configuration with the cluster.
- Self-healing and pruning can be enabled to manage configuration drift and removed resources.

## Install Argo CD

Create a dedicated namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply \
  -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify the installation:

```bash
kubectl get pods -n argocd
```

### Argo CD Architecture

![Argocd Diagram](https://github.com/smogalloyubio/Googlecloud-Disaster-project-01/blob/main/picture/Screenshot%202026-01-24%20at%2012.35.26.png)

## Expose the Argo CD Interface

For this demonstration, the Argo CD server Service is changed to a LoadBalancer:

```bash
kubectl patch svc argocd-server \
  -n argocd \
  -p '{"spec":{"type":"LoadBalancer"}}'
```

Check the Service:

```bash
kubectl get svc -n argocd
```

## Retrieve the Initial Administrator Password

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

## Authenticate with Argo CD CLI

```bash
argocd login <ARGOCD_SERVER_IP> \
  --username admin \
  --password <PASSWORD> \
  --insecure
```

Use the repository URL and the correct manifest directory when registering the application in Argo CD.

The repository contains application manifests under:

```text
argocd/
├── deployment.yml
└── service.yml
```

## Configure Automated Synchronization

After creating the Argo CD application, automated synchronization can be enabled:

```bash
argocd app set webapp \
  --sync-policy automated
```

Enable self-healing:

```bash
argocd app set webapp \
  --self-heal
```

Enable automatic pruning:

```bash
argocd app set webapp \
  --auto-prune
```

## Verify GitOps Deployment

Check application status:

```bash
argocd app get webapp
```

Check Kubernetes resources:

```bash
kubectl get all -n dev
```

### Argo CD Deployment

![argocd cd](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-23%20at%2023.38.26.png)

## Application Deployment Workflow

The GitOps deployment process follows this sequence:

1. Application and Kubernetes configuration are maintained in GitHub.
2. The container image is published to the configured registry.
3. Argo CD monitors the configured manifest directory.
4. Argo CD synchronizes the application configuration with GKE.
5. Kubernetes creates and manages the application pods.
6. Deployment status can be monitored through Argo CD and `kubectl`.

```bash
kubectl get pods -n dev
kubectl get services -n dev
kubectl get deployments -n dev
```

**![ argocd  deployment](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-23%20at%2023.45.03.png):**

---

# 9. Kubernetes Deployment Strategies: Canary Deployment

The repository also includes Kubernetes manifests for a canary deployment configuration.

Canary deployment is a release strategy that introduces a new application version alongside the existing version.

Instead of replacing all application replicas at once, a smaller set of replicas can be used to test the new version before increasing its exposure.

The repository contains:

```text
canary-deployment/
├── deploymentv1.yml
├── deploymentv2.yml
└── service.yml
```

The manifests define stable and canary deployment versions and a Service for application traffic.

This configuration provides an opportunity to explore progressive application delivery and version management in Kubernetes.

---

# 10. Disaster Recovery with Velero

## Objective

A Kubernetes platform needs more than application deployment automation. It also needs a recovery strategy for accidental deletion, configuration loss, and cluster-related incidents.

This project uses **Velero** to demonstrate Kubernetes backup and restore operations.

Velero provides a way to back up Kubernetes resources and restore them when required.

For this project, Google Cloud Storage (GCS) is documented as the cloud backup storage destination.

### Disaster Recovery Capabilities

The recovery workflow is designed to support:

- Kubernetes resource backup.
- Namespace-level backup.
- Application resource restoration.
- Backup storage outside the cluster.
- Recovery validation.

### Disaster Recovery Architecture

The workflow connects the Kubernetes cluster, Velero, and the configured backup storage.

---

# 11. Install the Velero CLI

Download the Velero client:

```bash
wget https://github.com/vmware-tanzu/velero/releases/download/v1.15.0/velero-v1.15.0-linux-amd64.tar.gz
```

Extract the archive:

```bash
tar -xvf velero-v1.15.0-linux-amd64.tar.gz
```

Move the binary into the system path:

```bash
sudo mv velero-v1.15.0-linux-amd64/velero /usr/local/bin/
```

Verify the client:

```bash
velero version --client-only
```

## Configure Velero with Google Cloud Storage

Velero requires a configured backup storage location and appropriate Google Cloud credentials.

The installation command documented for this project is:

```bash
velero install \
  --provider gcp \
  --plugins velero/velero-plugin-for-gcp:v1.8.0 \
  --bucket <GCS_BUCKET_NAME> \
  --secret-file ./credentials-velero
```

Replace the bucket placeholder with your actual GCS bucket name.

The credentials file must contain the appropriate service account credentials and should never be committed to a public repository.

## Verify Velero Installation

Check Velero pods:

```bash
kubectl get pods -n velero
```

![Velero backup](https://github.com/smogalloyubio/Googlecloud-Disaster-project-01/blob/main/picture/Screenshot%202026-01-24%20at%2013.20.24.png)

Check the backup storage location:

```bash
velero backup-location get
```

The backup storage location should report an available status before proceeding with backup operations.

![Velero Installation and Backup Configuration](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2013.22.31.png)

---

# 12. Create a Kubernetes Backup

## Objective

The next step is to create a backup of the application namespace.

For this example, the application namespace is `dev`.

Create the backup:

```bash
velero backup create webapp-backup \
  --include-namespaces dev
```

Check the backup:

```bash
velero backup get
```

Inspect the backup details:

```bash
velero backup describe webapp-backup --details
```

The backup operation captures the Kubernetes resources selected by the backup configuration.

These may include:

- Deployments.
- Services.
- ConfigMaps.
- Secrets.
- Namespace resources.
- Persistent volume-related resources, subject to the configured backup method.

![Velero Backup Created](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2013.21.54.png)

![Velero deployment](https://github.com/smogalloyubio/Googlecloud-Disaster-project-01/blob/main/picture/Screenshot%202026-01-24%20at%2013.26.08.png)

## Backup Validation

Before simulating a failure, confirm that the backup completed successfully.

```bash
velero backup get
velero backup describe webapp-backup --details
```

**![velero backup](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2013.22.31.png):**

---

# 13. Simulate a Disaster Recovery Scenario

## Objective

To validate the recovery process, an application failure scenario can be simulated by deleting the application namespace after confirming that the backup is complete.

> Perform destructive testing only in a test environment. Do not delete production namespaces or cluster components.

Check the namespaces:

```bash
kubectl get namespaces
```

Delete the application namespace used for the test:

```bash
kubectl delete namespace dev
```

Confirm that it has been removed:

```bash
kubectl get namespaces
```

![check  namespace](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2013.26.08.png)

---

# 14. Restore the Application from Backup

Once the failure scenario has been simulated, use Velero to restore the application resources.

Create the restore:

```bash
velero restore create \
  --from-backup webapp-backup
```

Check the restore operation:

```bash
velero restore get
```

Inspect the restore details:

```bash
velero restore describe <RESTORE_NAME> --details
```

Verify the restored Kubernetes resources:

```bash
kubectl get all -n dev
```

Check the application pods:

```bash
kubectl get pods -n dev
```

**![retore namespace](https://github.com/smogalloyubio/02-Devops-project-NetflixClone-app/blob/main/picture/Screenshot%202026-01-24%20at%2013.36.05.png):**

---

# 15. Disaster Recovery Validation

The recovery exercise demonstrates the use of Velero to restore backed-up Kubernetes resources.

The validation process consists of:

1. Creating a backup of the application namespace.
2. Confirming that the backup completed successfully.
3. Simulating a failure by deleting the test namespace.
4. Initiating a restore from the stored backup.
5. Checking the restored Kubernetes resources.
6. Verifying the application deployment and Service.

The expected validation checks include:

- Application Deployment resources recreated.
- Kubernetes Services restored.
- Application pods recreated.
- Namespace resources restored.
- Application availability checked after recovery.

### Google Cloud Storage Backup Evidence

![storage bucket for velero backup](https://github.com/smogalloyubio/GoogleCloud-Disaster-Recovery-project-/blob/main/picture/Screenshot%202026-01-24%20at%2013.40.09.png)

---

# 16. Repository Structure

The main repository structure is organised as follows:

```text
gke-gitops-disaster-recovery/
│
├── .github/
│   └── workflows/
│       ├── google-cloud-deployment.yml
│       └── google-cloud-pipeline.yml
│
├── argocd/
│   ├── deployment.yml
│   └── service.yml
│
├── canary-deployment/
│   ├── deploymentv1.yml
│   ├── deploymentv2.yml
│   └── service.yml
│
├── components/
│   ├── Banner.tsx
│   ├── Icons.tsx
│   ├── MovieCard.tsx
│   ├── MovieDetailsModal.tsx
│   ├── MovieRow.tsx
│   └── Navbar.tsx
│
├── docker/
│   └── nginx.conf
│
├── manifest/
│   ├── deployment.yml
│   └── service.yml
│
├── picture/
│   └── Project screenshots
│
├── services/
│   ├── geminiService.ts
│   └── mockData.ts
│
├── terraform/
│   ├── main.tf
│   ├── provider.tf
│   ├── variable.tf
│   ├── terraform.tfvars
│   └── modules/
│       ├── compute/
│       └── network/
│
├── velero/
│   └── deployment.yml
│
├── App.tsx
├── Dockerfile
├── docker-compose.yml
├── package.json
├── index.html
├── index.tsx
├── types.ts
├── vite.config.ts
└── README.md
```

---

# 17. Security and Operational Considerations

The project demonstrates important cloud-native and DevOps practices. Before using similar configurations in a production environment, the following areas should be reviewed:

- **Credentials:** Store Google Cloud service account credentials and API keys in GitHub Secrets or an appropriate secret manager.
- **Terraform state:** Store Terraform state securely in a remote backend rather than committing state files to a public repository.
- **IAM:** Apply least-privilege permissions to service accounts used by GitHub Actions, GKE, and Velero.
- **Container images:** Prefer immutable image tags or digests over relying only on `latest`.
- **Kubernetes access:** Restrict access to cluster administration interfaces.
- **Backup storage:** Configure appropriate bucket permissions, retention, and backup validation.
- **Persistent volumes:** Configure and test volume backup and restore separately from Kubernetes resource backups.
- **Production readiness:** Validate application health checks, resource requests and limits, network access, and recovery procedures before production use.

---

# 18. Key Learning Outcomes

This project provides hands-on experience with:

- Google Cloud infrastructure provisioning.
- Terraform modules and Infrastructure as Code.
- GKE cluster configuration.
- React application containerization.
- GitHub Actions workflow automation.
- Google Artifact Registry.
- Kubernetes Deployments and Services.
- GitOps deployment with Argo CD.
- Canary deployment concepts.
- Kubernetes backup and restore with Velero.
- Disaster recovery planning and validation.

It demonstrates how infrastructure automation, containerization, GitOps, and backup strategies can work together to support a cloud-native application platform.
---
