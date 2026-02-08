<h1 align="center">
  🎮 AWS EKS Project: Hosting 2048 Game with ALB Ingress Controller
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EKS-orange?style=for-the-badge&logo=amazon-aws" alt="AWS EKS"/>
  <img src="https://img.shields.io/badge/Kubernetes-Fargate-326CE5?style=for-the-badge&logo=kubernetes" alt="Kubernetes"/>
  <img src="https://img.shields.io/badge/Helm-Charts-0F1689?style=for-the-badge&logo=helm" alt="Helm"/>
  <img src="https://img.shields.io/badge/AWS-ALB-FF9900?style=for-the-badge&logo=amazon-aws" alt="AWS ALB"/>
</p>

<p align="center">
  <strong>A complete cloud-native deployment of the classic 2048 Game on AWS EKS using Fargate and ALB Ingress Controller</strong>
</p>

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Architecture Diagram](#-architecture-diagram)
- [Prerequisites](#-prerequisites)
- [Step-by-Step Implementation](#%EF%B8%8F-step-by-step-implementation)
  - [Step 1: Cluster Provisioning](#step-1-cluster-provisioning)
  - [Step 2: Configure Fargate Profile](#step-2-configure-fargate-profile)
  - [Step 3: Application Deployment](#step-3-application-deployment)
  - [Step 4: Configure IAM OIDC Provider](#step-4-configure-iam-oidc-provider)
  - [Step 5: Setup ALB Ingress Controller](#step-5-setup-alb-ingress-controller)
  - [Step 6: Final Verification & Access](#step-6-final-verification--access)
- [Running Application](#-running-application)
- [Challenges & Troubleshooting](#-challenges--troubleshooting)
- [Cleanup](#-cleanup)
- [Key Learnings](#-key-learnings)
- [References](#-references)

---

## 🎯 Project Overview

This project demonstrates a **cloud-native deployment** of the classic **2048 Game** on **AWS Elastic Kubernetes Service (EKS)**. Unlike standard EC2-based deployments, this project leverages:

| Technology | Purpose |
|------------|---------|
| **AWS EKS** | Managed Kubernetes control plane |
| **AWS Fargate** | Serverless compute (no worker node management) |
| **AWS ALB Ingress Controller** | Exposes application via Application Load Balancer |
| **Helm** | Package manager for Kubernetes |
| **IAM OIDC** | Secure pod-to-AWS service communication |
| **Kubernetes RBAC** | Role-based access control |

### Why Fargate?

✅ **No EC2 instances to manage** – AWS handles the underlying infrastructure  
✅ **Pay per pod** – Only pay for the compute resources your pods use  
✅ **Enhanced security** – Each pod runs in its own isolated environment  
✅ **Automatic scaling** – Pods are automatically scheduled on Fargate nodes

---

## 🏗️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AWS Cloud (us-east-1)                          │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                           Amazon VPC                                   │  │
│  │                                                                        │  │
│  │    ┌─────────────────┐         ┌─────────────────────────────────┐    │  │
│  │    │   Application   │         │         EKS Cluster             │    │  │
│  │    │  Load Balancer  │◄───────▶│        (2048-cluster)           │    │  │
│  │    │     (ALB)       │         │                                 │    │  │
│  │    └────────┬────────┘         │  ┌───────────────────────────┐  │    │  │
│  │             │                  │  │    Fargate Profile        │  │    │  │
│  │             │                  │  │    (game-2048 namespace)  │  │    │  │
│  │             │                  │  │                           │  │    │  │
│  │             │                  │  │  ┌─────┐ ┌─────┐ ┌─────┐  │  │    │  │
│  │             └──────────────────┼──┼─▶│Pod 1│ │Pod 2│ │Pod 3│  │  │    │  │
│  │                                │  │  │2048 │ │2048 │ │2048 │  │  │    │  │
│  │                                │  │  └─────┘ └─────┘ └─────┘  │  │    │  │
│  │                                │  └───────────────────────────┘  │    │  │
│  │    ┌─────────────────────────┐ │                                 │    │  │
│  │    │   ALB Controller        │ │  ┌───────────────────────────┐  │    │  │
│  │    │   (kube-system ns)      │◄┼──┤ IAM OIDC Provider         │  │    │  │
│  │    │                         │ │  │ (Service Account Binding) │  │    │  │
│  │    └─────────────────────────┘ │  └───────────────────────────┘  │    │  │
│  │                                └─────────────────────────────────┘    │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
            │
            ▼
    ┌───────────────┐
    │    Internet   │
    │    (Users)    │
    └───────────────┘
```

---

## 🛠️ Prerequisites

Before starting the deployment, ensure the following tools are installed and configured on your local machine:

### Required Tools

| Tool | Description | Installation Link |
|------|-------------|-------------------|
| **AWS CLI** | Command line tool for AWS services | [AWS CLI Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) |
| **kubectl** | Kubernetes command line tool | [kubectl Installation Guide](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html) |
| **eksctl** | EKS cluster management tool | [eksctl Installation Guide](https://docs.aws.amazon.com/eks/latest/userguide/eksctl.html) |
| **Helm** | Kubernetes package manager | [Helm Installation Guide](https://helm.sh/docs/intro/install/) |

### AWS Configuration

Configure the AWS CLI with your credentials:

```bash
aws configure
```

You will be prompted for:
- **AWS Access Key ID**: Your IAM user access key
- **AWS Secret Access Key**: Your IAM user secret key
- **Default region name**: `us-east-1` (or your preferred region)
- **Default output format**: `json`

### Verify Installation

```bash
# Verify AWS CLI
aws --version

# Verify kubectl
kubectl version --client

# Verify eksctl
eksctl version

# Verify Helm
helm version
```

---

## ⚙️ Step-by-Step Implementation

### Step 1: Cluster Provisioning

We begin by provisioning an EKS cluster in the `us-east-1` region using `eksctl`. Since we are using Fargate, we don't need to define managed node groups.

> [!IMPORTANT]
> Replace `<your-cluster-name>` with your desired cluster name (e.g., `2048-cluster`, `my-eks-cluster`, etc.) throughout this guide.

```bash
eksctl create cluster --name <your-cluster-name> --region us-east-1 --fargate
```

> [!NOTE]
> This command takes approximately **15-20 minutes** to complete. It creates:
> - An EKS control plane
> - A default Fargate profile for `default` and `kube-system` namespaces
> - VPC with public and private subnets
> - IAM roles and security groups

#### ✅ Verification

Verify the cluster was created successfully:

```bash
eksctl get cluster --name <your-cluster-name> --region us-east-1
```

![EKS Cluster Verification](docs/images/Screenshot%202026-02-08%20171838.png)
*Verification of the EKS cluster creation using `eksctl get cluster`*

---

### Step 2: Configure Fargate Profile

By default, Fargate only runs pods in the `default` and `kube-system` namespaces. To run our 2048 game in a custom namespace (`game-2048`), we need to create a dedicated Fargate profile.

```bash
eksctl create fargateprofile \
    --cluster <your-cluster-name> \
    --region us-east-1 \
    --name alb-sample-app \
    --namespace game-2048
```

> [!IMPORTANT]
> The Fargate profile must be created **before** deploying the application. Otherwise, pods in the `game-2048` namespace will remain in `Pending` state indefinitely.

#### ✅ Verification

Once the profile is active, Fargate nodes are automatically provisioned when pods are scheduled:

```bash
kubectl get nodes
```

![Fargate Nodes](docs/images/Screenshot%202026-02-08%20171819.png)
*`kubectl get nodes` showing the serverless Fargate nodes provisioned for our application*

---

### Step 3: Application Deployment

Deploy the 2048 game application using the standard Kubernetes manifest which includes:
- **Namespace**: `game-2048`
- **Deployment**: 5 replicas of the 2048 game container
- **Service**: NodePort service
- **Ingress**: ALB Ingress resource

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```

#### ✅ Verification

Check if all resources were created successfully:

```bash
# Check pods
kubectl get pods -n game-2048

# Check service
kubectl get svc -n game-2048

# Check ingress
kubectl get ingress -n game-2048
```

![Application Deployment](docs/images/Screenshot%202026-02-08%20171927.png)
*Deployment status showing running pods and the created Service/Ingress resources*

> [!WARNING]
> At this point, the Ingress **ADDRESS** will be empty. This is expected because the ALB Ingress Controller has not been installed yet.

---

### Step 4: Configure IAM OIDC Provider

The ALB Ingress Controller needs to communicate with AWS services (to create ALBs). This requires setting up IAM OIDC federation, which allows Kubernetes service accounts to assume IAM roles.

#### 4.1 Export Cluster Name

Replace `<your-cluster-name>` with your actual cluster name:

```bash
export cluster_name=<your-cluster-name>
```

#### 4.2 Get OIDC ID

```bash
oidc_id=$(aws eks describe-cluster --name $cluster_name --query "cluster.identity.oidc.issuer" --output text | cut -d '/' -f 5)
```

#### 4.3 Check Existing OIDC Provider

```bash
aws iam list-open-id-connect-providers | grep $oidc_id | cut -d "/" -f4
```

#### 4.4 Associate OIDC Provider (if not exists)

```bash
eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve
```

> [!TIP]
> The OIDC provider is essential for **IAM Roles for Service Accounts (IRSA)**. This is a security best practice that avoids using long-term IAM credentials in pods.

---

### Step 5: Setup ALB Ingress Controller

This is the most critical phase. The Ingress resource created in Step 3 remains "dormant" until an Ingress Controller is installed.

#### 5.1 Download IAM Policy

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
```

#### 5.2 Create IAM Policy

```bash
aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam_policy.json
```

> [!NOTE]
> If the policy already exists, you'll get an error. You can proceed to the next step.

#### 5.3 Create IAM Role and Service Account

Replace `<your-cluster-name>` and `<your-aws-account-id>` with your actual values:

```bash
eksctl create iamserviceaccount \
  --cluster=<your-cluster-name> \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<your-aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
```

#### 5.4 Install ALB Controller via Helm

Add the EKS Helm repository:

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
```

Get your VPC ID:

```bash
# Get VPC ID for your cluster (replace <your-cluster-name>)
vpc_id=$(aws eks describe-cluster --name <your-cluster-name> --query "cluster.resourcesVpcConfig.vpcId" --output text)
echo $vpc_id
```

Install the controller:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=<your-cluster-name> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=$vpc_id
```

#### ✅ Verification

Verify the controller is running:

```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```

Expected output:
```
NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
aws-load-balancer-controller   2/2     2            2           4m
```

---

### Step 6: Final Verification & Access

After installing the controller, it automatically detects the Ingress resource and provisions an AWS Application Load Balancer.

#### ✅ Get the ALB Address

```bash
kubectl get ingress -n game-2048
```

![Final Verification](docs/images/Screenshot%202026-02-08%20171727.png)
*The ALB Controller is running (Top) and the Ingress has been assigned a public Load Balancer Address (Bottom)*

The **ADDRESS** column now shows the ALB DNS name:
```
k8s-game2048-ingress2-xxxxxxxxxx.us-east-1.elb.amazonaws.com
```

---

## 🕹️ Running Application

Access the 2048 game by navigating to the ALB address in your web browser:

```
http://k8s-game2048-ingress2-xxxxxxxxxx.us-east-1.elb.amazonaws.com
```

> [!TIP]
> It may take **2-3 minutes** for the ALB to become fully operational and healthy. If you get a 503 error, wait a few minutes and refresh.

### 🎮 Game Demo

The 2048 game is now accessible from the public internet via the AWS Application Load Balancer!

![2048 Game Demo](docs/images/2048-app-demo.png)
*The 2048 Game accessible via the public AWS Application Load Balancer URL*

**How to Play:**
- Use arrow keys (↑ ↓ ← →) to move tiles
- When two tiles with the same number touch, they merge into one
- The goal is to create a tile with the number 2048

---

## ⚠️ Challenges & Troubleshooting

During implementation, we encountered specific "real-world" issues that required debugging:

### Challenge 1: IAM Role Stacks Creation Failure

| Aspect | Details |
|--------|---------|
| **Issue** | `eksctl create iamserviceaccount` failed with "CloudFormation stack already exists" error |
| **Root Cause** | A previous failed attempt left a "stale" CloudFormation stack |
| **Solution** | 1. Navigate to AWS CloudFormation Console<br>2. Find stack named `eksctl-2048-cluster-addon-iamserviceaccount-*`<br>3. Delete the stack manually<br>4. Re-run the command |

### Challenge 2: ALB Controller Pods Stuck at 0/2

| Aspect | Details |
|--------|---------|
| **Issue** | `aws-load-balancer-controller` pods stuck in `Pending` or crash loop |
| **Root Cause** | Service Account not correctly annotated with IAM Role |
| **Solution** | 1. Verify SA: `kubectl describe sa aws-load-balancer-controller -n kube-system`<br>2. Delete Helm release: `helm uninstall aws-load-balancer-controller -n kube-system`<br>3. Reinstall with `--set serviceAccount.create=false` |

### Challenge 3: Ingress Address Remains Empty

| Aspect | Details |
|--------|---------|
| **Issue** | `kubectl get ingress` shows empty ADDRESS even after controller installation |
| **Root Cause** | VPC ID not correctly passed to the Helm installation |
| **Solution** | Verify VPC ID and reinstall the Helm chart with correct `--set vpcId=<vpc-id>` |

### Challenge 4: Pods Stuck in Pending State

| Aspect | Details |
|--------|---------|
| **Issue** | 2048 game pods remain in `Pending` state |
| **Root Cause** | Fargate profile for `game-2048` namespace not created |
| **Solution** | Create the Fargate profile before deploying the application |

---

## 🧹 Cleanup

To avoid incurring charges, delete all resources when you're done:

### Step 1: Delete the Application

```bash
kubectl delete -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```

### Step 2: Uninstall ALB Controller

```bash
helm uninstall aws-load-balancer-controller -n kube-system
```

### Step 3: Delete the Cluster

```bash
eksctl delete cluster --name <your-cluster-name> --region us-east-1
```

> [!CAUTION]
> This will delete all resources including the VPC, subnets, and security groups. Make sure you've backed up any important data.

---

## 📚 Key Learnings

### Infrastructure as Code Benefits
- ✅ **Reproducibility**: The entire setup can be recreated with the same commands
- ✅ **Version Control**: All manifests can be stored in Git
- ✅ **Automation**: Pipeline-ready for CI/CD integration

### Fargate vs. EC2 Worker Nodes
| Aspect | Fargate | EC2 |
|--------|---------|-----|
| Node Management | AWS-managed | Self-managed |
| Pricing | Per pod (vCPU + memory) | Per instance |
| Scaling | Automatic | Requires configuration |
| DaemonSets | Not supported | Supported |

### Security Best Practices Implemented
- 🔒 **IRSA**: IAM Roles for Service Accounts instead of static credentials
- 🔒 **Namespace Isolation**: Application runs in dedicated namespace
- 🔒 **Least Privilege**: Controller only has required permissions

---

## 📖 References

- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/latest/userguide/)
- [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
- [eksctl Documentation](https://eksctl.io/)
- [Helm Documentation](https://helm.sh/docs/)
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [2048 Game Repository](https://github.com/gabrielecirulli/2048)

---

<p align="center">
  <strong>⭐ If you found this project helpful, please give it a star!</strong>
</p>

<p align="center">
  Made with ❤️ for the DevOps Community
</p>
