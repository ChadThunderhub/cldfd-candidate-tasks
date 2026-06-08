# Task 1: PostgreSQL Deployment on Kubernetes

## Overview
This solution provides a production-ready PostgreSQL deployment on Kubernetes leveraging the **Operator Pattern** via **CloudNativePG (CNPG)**.

## Architecture & Tech Decisions

### CloudNativePG Operator 
Selected as the control plane for the database to automate failovers, replication, and backups.

### High Availability (HA) 
The cluster is configured with 3 instances (1 Primary, 2 Replicas) to guarantee zero downtime and data redundancy.

### Data Protection (PITR)
Integrated Barman Object Store configuration to continuously stream Write-Ahead Logs (WAL) and base backups to an S3-compatible object storage. This enables Point-In-Time Recovery (PITR). *Note: Configured using the native Barman block for manifest readability, though aware of its upcoming deprecation in favor of the Barman Cloud Plugin in v1.30.0.*

### FinOps / Cost Optimization
Implemented a 30-day retention policy for backups to prevent infinite storage growth and optimize cloud costs.

## Prerequisites
* A running Kubernetes cluster.
* **Helm 3** installed.

## Deployment Steps

### 1. Install the CloudNativePG Operator
Deploy the operator using the official Helm chart.
```bash
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update
helm upgrade --install cnpg cnpg/cloudnative-pg --namespace cnpg-system --create-namespace
```

### 2. Deploy the Database Cluster
Wait for the operator pod to be Running, then create the database namespace and apply the provided manifest:
```bash
kubectl create namespace database
kubectl apply -f postgres-prod.yaml
```

### 3. Verification
Verify that the primary and replica instances are successfully provisioned and running:
```bash
kubectl get pods -n database -w
```