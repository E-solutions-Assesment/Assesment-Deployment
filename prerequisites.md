# Infrastructure & Deployment Prerequisites

Since the actual Google Cloud Platform (GCP) account has not been provisioned yet for this assessment, this document outlines the exact infrastructure requirements and GitHub Actions configurations needed before the deployment pipelines can be run. The application codebase, Dockerfiles, and CI/CD pipelines have been fully developed and are perfectly structured to deploy once this infrastructure is ready.

## 1. Infrastructure Requirements (GCP)

To meet the security and architecture requirements of the assessment, the following Google Cloud infrastructure must be provisioned (e.g., via Terraform):

- **Network Configuration:** 
  - A Custom VPC with private subnets.
  - Least privilege firewall rules restricted to necessary ingress/egress.
- **Google Kubernetes Engine (GKE):**
  - Private GKE Clusters for both Dev and Prod.
  - Restricted control plane access.
  - Node Auto-scaling enabled.
  - **Workload Identity** enabled to map Kubernetes Service Accounts to Google Service Accounts securely without exporting JSON keys directly to pods.
- **Identity & Access Management (IAM):**
  - Dedicated service accounts per workload using least privilege.
- **Container Registry:**
  - Google Artifact Registry (name: `esol-repo`) configured with vulnerability scanning enabled.
- **Naming Conventions:**
  - Base Application Name: `esol-assmnt`
  - Dev Environment Suffixes: `-dev` (e.g., namespace `esol-assmnt-dev`, cluster `esol-dev-cluster`)
  - Prod Environment Suffixes: `-prod` (e.g., namespace `esol-assmnt-prod`, cluster `esol-prod-cluster`)

---

## 2. GitHub Repository Secrets & Variables

To achieve a successful zero-downtime deployment via the provided GitHub Actions, you must configure the following **Secrets** and **Variables** in your GitHub Repository (`Settings` -> `Secrets and variables` -> `Actions`).

## 1. Repository Secrets

These values must be added as **Secrets** to protect sensitive infrastructure information and credentials.

| Secret Name | Description | Example / Dummy Value |
| :--- | :--- | :--- |
| **`GCP_CREDENTIALS`** | The JSON key for the Google Cloud Service Account. This account requires permissions to push to Artifact Registry and deploy to GKE. | ```json<br>{<br>  "type": "service_account",<br>  "project_id": "esol-assessment-project",<br>  "private_key_id": "1234abcd...",<br>  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",<br>  "client_email": "github-actions@esol-assessment-project.iam.gserviceaccount.com"<br>}<br>``` |
| **`GKE_DEV_CLUSTER`** | The exact name of the Development GKE cluster. | `esol-dev-cluster` |
| **`GKE_DEV_ZONE`** | The GCP zone or region where the Dev cluster resides. | `us-central1-c` |
| **`GKE_PROD_CLUSTER`** | The exact name of the Production GKE cluster. | `esol-prod-cluster` |
| **`GKE_PROD_ZONE`** | The GCP zone or region where the Prod cluster resides. | `us-central1-a` |

## 2. Repository Variables

These values are not strictly sensitive and should be added as **Variables** (in the tab next to Secrets).

| Variable Name | Description | Example / Dummy Value |
| :--- | :--- | :--- |
| **`ARTIFACT_REPO`** | The full URL path to the Google Artifact Registry where the Docker image will be stored. | `us-central1-docker.pkg.dev/esol-assessment-project/esol-repo/esol-assmnt` |

---

### Deployment Flow Readiness
Once these prerequisites are populated:
1. Pushing to the `develop` branch will automatically build the image, push to Artifact Registry, and rollout to the **Dev** cluster in the `esol-assmnt-dev` namespace.
2. Pushing to the `main` branch will perform the same actions targeting the **Prod** cluster in the `esol-assmnt-prod` namespace.
