# FastAPI Deployment on KOps (AWS)

This project provisions a production-grade Kubernetes cluster using **KOps** on AWS and deploys a containerized **FastAPI** application.

## Technology Stack
- **Infrastructure**: Terraform (S3 Backend), KOps (Cluster Management)
- **Containerization**: Docker (Multi-stage builds, BuildKit)
- **Orchestration**: Kubernetes v1.35 (via KOps)
- **Application**: FastAPI (Python 3.12)
- **CI/CD**: Shell-based automation

## Project Structure
```text
infrastructure/
├── terraform/       # S3 bucket for KOps state
├── kops/            # Cluster configuration
app/                 # FastAPI code & Dockerfile (Optimized)
k8s/                 # K8s manifests (Namespace, Deployment, Service)
scripts/             # Automation (deploy.sh, destroy.sh)
screenshots/         # Project verification screenshots
README.md            # Documentation
```

## Prerequisites
1. **AWS CLI** configured.
2. **KOps** and **kubectl** installed.
3. **Terraform** v1.14+.
4. **Docker** installed.
5. **SSH Key**: Ensure `~/.ssh/id_rsa.pub` exists.

### Pro-Tip: Automated State Management
To avoid setting the state store manually in every session, add this to your `~/.bashrc`:
```bash
echo 'export KOPS_STATE_STORE="s3://s3-kops-nate247"' >> ~/.bashrc
source ~/.bashrc
```

## Deployment Instructions

### 1. Provision Infrastructure & Application
The `deploy.sh` script automates the S3 bucket creation, Docker build/push, and cluster provisioning:
```bash
bash scripts/deploy.sh
```

### 2. Manual Cluster Provisioning (Reference)
If running manually, use these verified 2026 flags:
```bash
kops create cluster \
    --name=cluster.k8s.local \
    --zones=us-east-1a \
    --node-count=1 \
    --node-size=t3.micro \
    --control-plane-size=t3.small \
    --yes
```

### 3. Verification
```bash
kubectl get pods -n curadocs
kubectl get svc -n curadocs
```
Access the health endpoint: `http://<LB_EXTERNAL_IP>/health`

## Cleanup & Infrastructure Destruction
To avoid ongoing AWS charges, use the automated destruction script:

```bash
bash scripts/destroy.sh
```

### Manual Cleanup (Alternative)
Perform these steps in order:

#### 1. Delete the Kubernetes Cluster
This terminates EC2 instances, Load Balancers, and ASGs.
```bash
kops delete cluster --name=cluster.k8s.local --yes
```

### 2. Destroy the S3 State Store
Empty the bucket first, then destroy the Terraform-managed infrastructure:
```bash
# Empty the bucket (KOps leaves files behind)
aws s3 rm s3://s3-kops-nate247 --recursive

# Destroy S3 bucket via Terraform
cd infrastructure/terraform
terraform destroy -auto-approve
```

### 3. Local Cleanup
```bash
kubectl config delete-context cluster.k8s.local
```

### 4. Instant Cleanup Script
```bash
scripts/destroy.sh
```

## Challenges & Solutions

| Challenge | Impact | Solution |
|-----------|--------|----------|
| **Control Plane Instability** | `t3.micro` (1GB RAM) caused API server OOM and TLS handshake timeouts. | Upgraded control plane to **`t3.small`** (2GB RAM). |
| **Deprecated KOps Flags** | `--dns=gossip` and `--master-size` caused creation errors. | Removed `--dns` (automatic for `.local`) and switched to `--control-plane-size`. |
| **Slow Docker Builds** | Initial builds took 10+ minutes due to redundant layers. | Implemented **Multi-stage builds** and **BuildKit cache mounts**. |
| **Script Pathing** | `cd` commands failed when script was run from subdirectories. | Implemented dynamic `ROOT_DIR` detection in `deploy.sh`. |
| **Unresponsive API Update** | Cluster wouldn't update because API was down. | Used `kops rolling-update --cloudonly` to force instance replacement via AWS. |

## Security Hardening
- **Non-Root User**: Application runs as UID 10001.
- **ReadOnly Filesystem**: Root filesystem is read-only.
- **Resource Limits**: CPU/Memory limits applied (100m/128Mi requests).
- **Seccomp**: `RuntimeDefault` profile enabled.
- **Network Security**: App exposed via secure LoadBalancer.
