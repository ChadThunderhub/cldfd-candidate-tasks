# Task 2: CI/CD Process Concept (GitOps Architecture)

## Overview
This solution proposes CI/CD pipeline using **GitHub Actions** for Continuous Integration and **ArgoCD** for Continuous Deployment.

## Architecture Flow Diagram

```mermaid
graph TD
    classDef dev fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff
    classDef stage fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    classDef prod fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
    classDef ci fill:#6366f1,stroke:#4f46e5,stroke-width:2px,color:#fff
    classDef sec fill:#ef4444,stroke:#dc2626,stroke-width:2px,color:#fff

    Dev((Developer)) -->|1. Push PR| Repo[App Source Code Repo]
    Repo -->|2. Trigger| Actions(GitHub Actions CI):::ci

    subgraph CI Pipeline [Continuous Integration - Build & Test]
        Actions -->|Lint & SAST| Test[Run Tests]
        Test -->|Pass| Build[Build Docker Image]
        Build -->|Push| Registry[(Container Registry)]
    end

    Registry -->|3. Update Image Tag| GitOpsRepo[GitOps Manifests Repo]
    
    subgraph CD Pipeline [Continuous Deployment - GitOps via ArgoCD]
        GitOpsRepo -->|4a. Auto Sync| ArgoDev[ArgoCD - Dev]
        GitOpsRepo -->|4b. Manual/Auto Sync| ArgoStage[ArgoCD - Stage]
        GitOpsRepo -->|4c. Manual Approval Sync| ArgoProd[ArgoCD - Prod]
    end

    ArgoDev -->|Applies| K8s_Dev[Dev Cluster]:::dev
    ArgoStage -->|Applies| K8s_Stage[Staging Cluster]:::stage
    ArgoProd -->|Applies| K8s_Prod[Prod Cluster]:::prod

    K8s_Prod -.->|Rollback: Revert Git Commit| GitOpsRepo

    Vault{External Secrets<br>AWS/HashiCorp}:::sec -.->|Injects Secrets| K8s_Dev
    Vault -.->|Injects Secrets| K8s_Stage
    Vault -.->|Injects Secrets| K8s_Prod
```

## Concept Description

### 1. Pipeline Steps

#### CI Phase:

* Commit: A developer pushes code to the app repository.

* Static Checks & Tests: GitHub Actions runs SAST (Static Application Security Testing via Bandit), code linters (Flake8), and unit tests (Pytest).

* Build & Push: Upon PR merge, the pipeline builds the container image and pushes it to an external Container Registry.

* Manifest Update: The pipeline updates the image tag in a separate gitops-manifests repository.

### CD Phase:

* GitOps Sync: ArgoCD, running directly inside the Kubernetes cluster, detects the change in the manifest repo.

* Apply: ArgoCD monitors the manifest repo and synchronizes the cluster state based on the environment's specific policy (Auto-Sync for Dev, Manual Sync for Prod).

### 2. Environment Strategy

* Development: ArgoCD is set to Auto-Sync. Every merge to main updates this environment for rapid feedback.

* Staging: A pre-production replica. Deployments are triggered by tagging a release candidate (e.g., v1.2.0-rc). Used for QA testing.

* Production: ArgoCD auto-sync is disabled. Deployments require a manual approval step ensuring full control over the release timing.

### 3. Rollback Mechanism

* To rollback a bad deployment, perform a git revert on the specific commit in the GitOps repository.

* ArgoCD detects the reverted state and restores the Kubernetes cluster to the previous, stable version.

### 4. Secret Management Approach

* External Secrets Operator: Integrated with an external enterprise vault (e.g., HashiCorp Vault or AWS Secrets Manager).

* Workflow: The GitOps repository contains only ExternalSecret custom resources. ESO fetches the actual sensitive data dynamically and injects them into native Kubernetes Secrets at runtime.