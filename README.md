# E-Solution Application Deployment (CI/CD)

This repository contains the containerized application code, Kubernetes manifests, and the GitHub Actions CI/CD pipelines to automatically deploy the application to Google Kubernetes Engine (GKE).

> **Prerequisite:** You must successfully provision the GCP infrastructure using the `Assesment-Infra` repository before proceeding with these steps.

## Step-by-Step Deployment Guide

Follow these steps to deploy the application to your newly created GCP infrastructure.

### Step 1: Gather Infrastructure Details
From your completed infrastructure provisioning, you should have:
1. A Google Cloud Service Account JSON Key (with permissions to push to Artifact Registry and deploy to GKE).
2. The exact names and zones of your Dev and Prod GKE clusters.
3. The Artifact Registry URL (e.g., `us-central1-docker.pkg.dev/project-id/esol-repo/esol-assmnt`).

### Step 2: Configure GitHub Secrets & Variables
Navigate to your GitHub Repository -> **Settings** -> **Secrets and variables** -> **Actions**.

**Create the following Repository Secrets:**
- `GCP_CREDENTIALS`: Paste the raw JSON key of your Service Account.
- `GKE_DEV_CLUSTER`: The name of your Dev cluster (e.g., `esol-dev-cluster`).
- `GKE_DEV_ZONE`: The zone of your Dev cluster (e.g., `us-central1`).
- `GKE_PROD_CLUSTER`: The name of your Prod cluster (e.g., `esol-prod-cluster`).
- `GKE_PROD_ZONE`: The zone of your Prod cluster.

**Create the following Repository Variable:**
- `ARTIFACT_REPO`: The full URL to your Artifact Registry image path.

### Step 3: Trigger the Development Pipeline
The CI/CD pipeline is entirely automated.
1. Make a code change or simply push a commit to the **`develop`** branch.
2. Navigate to the **Actions** tab in GitHub to watch the `Deploy_dev_app` workflow run.
3. It will securely authenticate, build the Docker image, push it to Artifact Registry, and perform a zero-downtime rolling K8s deployment to the `esol-assmnt-dev` namespace.

### Step 4: Trigger the Production Pipeline
1. Create a Pull Request from `develop` to `main`, and merge it (or push directly to `main`).
2. The `Deploy_prod_app` workflow will trigger and deploy the application to the Production cluster in the `esol-assmnt-prod` namespace.

### Step 5: Verify the Deployment
Once the GitHub Action completes successfully, authenticate with your GKE cluster from your local terminal:
```bash
gcloud container clusters get-credentials esol-dev-cluster --region us-central1 --project <YOUR_GCP_PROJECT_ID>
```

Verify the pods are running smoothly:
```bash
kubectl get pods -n esol-assmnt-dev
kubectl get svc -n esol-assmnt-dev
```
You can now port-forward the service to view your premium UI locally or access it via the configured K8s Ingress IP!