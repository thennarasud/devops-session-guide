# DevOps Session Guide — March 15, 2026

A step-by-step record of everything configured and explored in this session on the Lenovo ThinkBook workstation (`DESKTOP-F5J13A1`) running Windows 11 Pro.

---

## 1. System Overview

| Property | Value |
|---|---|
| Machine | Lenovo 21M8000CSG |
| OS | Windows 11 Pro (Build 26200) |
| CPU | Intel Core (Family 6 Model 170) ~1700 MHz |
| RAM | 15,849 MB |
| Time Zone | UTC+08:00 Kuala Lumpur, Singapore |
| Current User | `thennarasu` |

---

## 2. VS Code Configuration Reviewed

- VS Code theme: Dark (`vs-dark`)
- Workspace: `C:\Thenna\projects`
- DevOps repo: `C:\DevOps-Repo\imda\imda-platform-alz`

---

## 3. Local Users on the Machine

| User | Status |
|---|---|
| Administrator | Disabled |
| ckadmin | Enabled |
| DefaultAccount | Disabled |
| Guest | Disabled |
| thennarasu | Enabled |
| WDAGUtilityAccount | Disabled |

---

## 4. VS Code Extensions Installed/Enabled

### HashiCorp Terraform
- Extension ID: `hashicorp.terraform`
- Status: Already installed
- Purpose: Syntax highlighting, autocompletion and linting for Terraform/HCL files

### Remote - SSH
- Extension ID: `ms-vscode-remote.remote-ssh`
- Status: Installed in this session
- Purpose: Connect to remote machines over SSH and use VS Code's full feature set remotely

**How to use Remote SSH:**
1. Press `Ctrl+Shift+P`
2. Type `Remote-SSH: Connect to Host...`
3. Enter `user@hostname`

---

## 5. Azure CLI Setup

- Azure CLI version: **2.81.0**
- Authenticated as: **Service Principal** (`fb211456-eda8-4cf0-ae29-115dc656ab4b`)
- Tenant ID: `d780a08c-a803-45bb-b02f-2486179830fc`
- Default Subscription: `talent-lz-wenxiangfeng`

### Azure Subscriptions Available (20 of 20)

| Subscription Name | ID |
|---|---|
| talent-lz-wenxiangfeng (default) | 3a933853-eff7-42ec-9da0-aacc23d1e047 |
| talent-lz-tenant-09 | c37df967-8fa6-445d-920c-aefff2feb716 |
| talent-lz-tenant-10 | b2fcacb6-0142-435d-8af2-affa8a9baefb |
| talent-lz-tenant-11 | 92cf1036-112a-4a50-8621-bbe493250f16 |
| talent-lz-tenant-12 | 77972d7b-1232-44bf-85bd-898bfa77d1cc |
| talent-lz-tenant-13 | 35499c46-80d6-4f7d-8884-e31ac66f373b |
| talent-lz-tenant-14 | ae374770-5081-476d-9f55-02b32514724a |
| talent-lz-tenant-15 | 73efbe9d-cff6-4311-834d-0ea9830913a8 |
| talent-lz-tenant-16 | 8b88d78b-4d31-4270-8fc9-847ad69e80ee |
| talent-lz-tenant-17 | 530e6dc9-8fde-4dfe-bb65-7e30f290ba12 |
| talent-lz-tenant-18 | 662efabf-901a-4df3-bfc2-0ac99a2d229e |
| talent-lz-tenant-19 | 4f077ebf-f8ff-444a-8083-125f536a07ea |
| talent-lz-platform | 69db0c01-3104-4903-b27c-d97defe7ad76 |
| talent-lz-honglingto | fb3e5e60-ccaa-461d-b7bb-76441d62c5b9 |
| talent-lz-jeronpng | d1307a6f-68e3-4aee-9b1b-80f661f00d1a |
| talent-lz-qishengtan | c479d62c-f052-4ad4-8de7-0b3b92618ff8 |
| talent-lz-tenant-silverfort | ef6fa16e-ac0b-486f-a8a5-76474c69832a |
| talent-lz-tenant-innowave | 1932befd-ac7c-4d30-8c47-4ad4cc024096 |
| talent-lz-tenant-vebitai | 0a643186-34fb-4593-9572-c37377f731e4 |
| talent-lz-tenant-wiz-ai | 81aad283-07e7-4838-baa7-e1b1c395061d |

---

## 6. Azure DevOps Repository

- **Organization:** `talent-devorg`
- **Project:** `devops-talent-imda-lz`
- **Repo:** `imda-platform-alz`
- **Branch:** `main`
- **Remote URL:** `https://talent-devorg@dev.azure.com/talent-devorg/devops-talent-imda-lz/_git/imda-platform-alz`

### Repo Structure

```
imda-platform-alz/
├── azure-kv.tf                    # Azure Key Vault config
├── azure-vnet-manager.tf          # Azure VNet Manager / IPAM module call
├── backend.tf                     # Remote Terraform state (Azure Storage)
├── provider.tf                    # Azure provider + SP credentials
├── vnet-mgr-variables.tf          # Variable definitions
├── vnet-mgr-variables.tfvars      # Variable values
├── imda-platform-mgmt-service-deployment-pipeline.yml  # Azure DevOps CI/CD
├── modules/
│   └── azure-kv/
│       ├── azure-kv.tf
│       ├── provider.tf
│       └── variables.tf
└── vnet-mgr-module/
    ├── vnet-mgr.tf
    ├── vnet-mgr-variables.tf
    └── readme.md
```

### Key Infrastructure

- **Azure Key Vault** (`akv-imda-001`) in `rg-akv-imda-001`
- **Azure VNet Manager / IPAM** (`ipam-imda-001`) in `rg-imda-ipam-001`
- **IP Pool CIDR:** `172.18.0.0/15`
- **Region:** Southeast Asia
- **State Storage:** `satfbeimdamgmt` storage account, container `satfbecontainer`

---

## 7. GitHub CLI Integration

### Installation
- GitHub CLI (`gh`) was already installed: **v2.88.1**
- PATH refreshed to make `gh` available in current session

### Authentication
- Authenticated via browser device code flow (`https://github.com/login/device`)
- **Logged in as:** `thennarasud`
- **Git protocol:** HTTPS

```powershell
# Command used
gh auth login --web --git-protocol https
```

### GitHub Repositories (29 total)

| Repo | Visibility |
|---|---|
| thennarasud/aks-demo | public |
| thennarasud/tfe-demo | public |
| thennarasud/appservice-demo | public |
| thennarasud/devopsprojects | public |
| thennarasud/k8s-deployment | public |
| thennarasud/kubearmor | public |
| thennarasud/existing-vnet | private |
| thennarasud/ckirastf | private |
| thennarasud/aws_automation | private |
| thennarasud/learn-terraform-provision-eks-cluster | public |
| ... and 19 more | |

---

## 8. AKS Demo Repo Analysis (`thennarasud/aks-demo`)

### Current Terraform Configuration

| Setting | Value |
|---|---|
| Resource Group | `aks_tf_rg` |
| Location | West Europe |
| Cluster Name | `demo-aks` |
| Kubernetes Version | `1.25.6` |
| Node Count | 2 |
| VM Size | `Standard_B2s` |
| ACR Name | `capgdemoacr1222` |
| Identity | SystemAssigned |
| Network Plugin | Azure CNI |
| Load Balancer | Standard |

### Current Kubernetes Manifests

- `azure-vote-back` — Redis (`bitnami/redis:6.0.8`)
- `azure-vote-front` — Azure Vote front-end app (port 80)
- Both exposed via `LoadBalancer` service type

### Gaps Identified for OSS Ingress + 2 Apps Setup

| Gap | Recommendation |
|---|---|
| No Ingress Controller | Add NGINX Ingress Controller via Helm |
| Only 1 app | Add a 2nd application |
| No Ingress rules | Add `Ingress` resources for both apps |
| Old provider version (`~3.0.2`) | Upgrade to `~3.56+` |
| Old Kubernetes version (`1.25.6`) | Upgrade to `1.29+` |
| No autoscaling | Enable `enable_auto_scaling = true` |

---

## 9. Next Steps — AKS with OSS Ingress

### Plan
1. Clone `thennarasud/aks-demo` locally
2. Update Terraform provider and Kubernetes version
3. Add NGINX Ingress Controller via Helm Terraform provider
4. Add a 2nd sample application (e.g., NGINX hello-world)
5. Add `Ingress` resources to expose both apps through the ingress controller
6. Push changes back to GitHub

### Commands to Clone

```powershell
cd C:\Thenna\projects
gh repo clone thennarasud/aks-demo
```

### Sample Ingress Resource (to be added)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: apps-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - http:
      paths:
      - path: /vote
        pathType: Prefix
        backend:
          service:
            name: azure-vote-front
            port:
              number: 80
      - path: /app2
        pathType: Prefix
        backend:
          service:
            name: app2-service
            port:
              number: 80
```

---

## 10. Useful Commands Reference

```powershell
# Azure CLI
az account show                          # Current subscription
az account list                          # List all subscriptions
az account set --subscription "<name>"   # Switch subscription

# GitHub CLI
gh auth status                           # Check login status
gh repo list                             # List repos
gh repo clone <owner>/<repo>             # Clone a repo
gh repo create <name> --public           # Create new repo

# Terraform
terraform init                           # Initialize
terraform plan -var-file="*.tfvars"      # Preview changes
terraform apply -var-file="*.tfvars"     # Apply changes

# kubectl (after AKS deploy)
az aks get-credentials --resource-group aks_tf_rg --name demo-aks
kubectl get nodes
kubectl get pods -A
kubectl get ingress -A
```
