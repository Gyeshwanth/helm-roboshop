# AWS Load Balancer Controller (ALB) on Amazon EKS

## 1. Introduction

The AWS Load Balancer Controller is a Kubernetes controller that manages AWS Elastic Load Balancers for applications running on an Amazon EKS cluster.

It helps Kubernetes applications expose themselves to external traffic using AWS load balancers.

### Load Balancer Types

- **Classic Load Balancer (CLB):** Legacy load balancer.
- **Network Load Balancer (NLB):** Operates at Layer 4 (TCP/UDP).
- **Application Load Balancer (ALB):** Operates at Layer 7 (HTTP/HTTPS).

### Kubernetes Service vs Ingress

- `Service type: LoadBalancer` provisions an AWS load balancer, depending on the controller and configuration.
- `Ingress` with AWS Load Balancer Controller provisions an Application Load Balancer (ALB).

## 2. Understanding OIDC and IRSA

### What is OIDC?

OIDC (OpenID Connect) establishes a trust relationship between the Kubernetes cluster and AWS IAM.

It allows Kubernetes workloads to authenticate with AWS services without storing AWS access keys inside pods.

### What is IRSA?

IRSA stands for IAM Roles for Service Accounts.

It connects:
1. Kubernetes Service Account.
2. AWS IAM Role.
3. AWS IAM Policy.

For example, the AWS Load Balancer Controller needs permission to communicate with AWS services such as EC2, ELB, and IAM.

To provide these permissions securely, we configure an OIDC provider, IAM role, and Kubernetes service account.

---

## 3. Install AWS Load Balancer Controller Using Helm

### Step 1: Set Cluster Details

Set your EKS cluster details as environment variables.

```bash
export CLUSTER_NAME=roboshop
export REGION=us-east-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### Step 2: Associate IAM OIDC Provider

Associate an IAM OIDC provider with your EKS cluster.

```bash
eksctl utils associate-iam-oidc-provider \
  --region $REGION \
  --cluster $CLUSTER_NAME \
  --approve
```

This establishes the trust relationship between AWS IAM and your EKS cluster.

### Step 3: Download AWS Load Balancer Controller IAM Policy

Download the IAM policy required by the AWS Load Balancer Controller.

```bash
curl -o iam-policy.json \
https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```

Create the IAM policy:

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam-policy.json
```

**Note:** If the policy already exists, retrieve its ARN instead of creating it again.

### Step 4: Create IAM Role and Kubernetes Service Account

Use `eksctl` to create the IAM role and Kubernetes service account.

```bash
eksctl create iamserviceaccount \
  --cluster $CLUSTER_NAME \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn arn:aws:iam::$ACCOUNT_ID:policy/AWSLoadBalancerControllerIAMPolicy \
  --override-existing-serviceaccounts \
  --region $REGION \
  --approve
```

This configures IRSA (IAM Roles for Service Accounts).

The AWS Load Balancer Controller can now use the IAM role associated with its Kubernetes service account to access the required AWS APIs.

### Step 5: Install AWS Load Balancer Controller Using Helm

Add the AWS EKS Helm repository.

```bash
helm repo add eks https://aws.github.io/eks-charts
```

Update the Helm repository.

```bash
helm repo update
```

Install the AWS Load Balancer Controller.

```bash
helm install aws-load-balancer-controller \
  eks/aws-load-balancer-controller \
  --namespace kube-system \
  --set clusterName=$CLUSTER_NAME \
  --set region=$REGION \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

**Explanation of Helm parameters:**

- `clusterName`: Specifies the EKS cluster name.
- `region`: Specifies the AWS region.
- `serviceAccount.create=false`: Prevents Helm from creating another service account.
- `serviceAccount.name`: Uses the existing service account configured with IRSA.

---

## 4. Verify AWS Load Balancer Controller

Check whether the controller pods are running.

```bash
kubectl get pods -n kube-system
```

Check the deployment.

```bash
kubectl get deployment aws-load-balancer-controller -n kube-system
```

Check the service account.

```bash
kubectl get serviceaccount aws-load-balancer-controller -n kube-system
```

Check controller logs.

```bash
kubectl logs -n kube-system \
  deployment/aws-load-balancer-controller
```

## 5. Architecture Overview

```text
                 AWS EKS Cluster
                       |
                       |
                  Kubernetes
                       |
                 Ingress Resource
                       |
                       |
          AWS Load Balancer Controller
                       |
                Service Account
                       |
                    IRSA
                       |
                 OIDC Provider
                       |
                   IAM Role
                       |
                  IAM Policy
                       |
                       |
                AWS API Services
                       |
                Application Load
                  Balancer (ALB)
                       |
                 Application Pods
```

## 6. Important Notes

- OIDC provider must be associated with the EKS cluster.
- IAM policy provides the required AWS permissions.
- IAM role is associated with the Kubernetes service account.
- AWS Load Balancer Controller uses IRSA to authenticate with AWS.
- Helm installs the controller into the `kube-system` namespace.
- An Ingress resource is used to provision and configure an ALB.
- Ensure the EKS cluster has the required networking configuration and subnet tags.
- For production installations, use the current official AWS Load Balancer Controller installation guide and matching IAM policy version.

## 7. Official Documentation

- AWS Load Balancer Controller: https://kubernetes-sigs.github.io/aws-load-balancer-controller/
- AWS EKS Helm Charts: https://aws.github.io/eks-charts
- IAM Roles for Service Accounts: https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html