# Three-Tier Web Application on AWS EKS

A production-style deployment of a full-stack three-tier web application built with **ReactJS**, **NodeJS**, and **MongoDB**, orchestrated on **AWS EKS**. This project covers everything from infrastructure provisioning to GitOps-based continuous delivery with monitoring.

---

## About the Project

I built this project to get hands-on experience with real-world cloud-native deployments. The idea was simple — take a full-stack application and deploy it the way it would actually run in production: containerized, orchestrated on Kubernetes, monitored, and delivered through GitOps practices.

The stack covers three distinct tiers:
- **Frontend** — ReactJS served as a containerized web app
- **Backend** — NodeJS REST API handling business logic
- **Database** — MongoDB for persistent data storage

Everything runs on AWS EKS with proper namespace isolation, load balancing through the AWS Load Balancer Controller, and observability via Prometheus and Grafana.

---

## What's Inside

```
├── Application-Code/          # Frontend (React) and Backend (Node) source code
├── Kubernetes-Manifests-Files/ # All K8s manifests for deployment
└── README.md
```

---

## Tools & Technologies

| Category | Tools |
|---|---|
| Infrastructure | AWS EKS, EC2, IAM, ECR |
| Containerization | Docker |
| Orchestration | Kubernetes, eksctl, kubectl |
| GitOps | ArgoCD |
| Monitoring | Helm, Prometheus, Grafana |
| Load Balancing | AWS Load Balancer Controller |

---

## Prerequisites

- AWS account with IAM permissions
- Basic understanding of Docker and Kubernetes
- AWS CLI, kubectl, eksctl installed on your machine

---

## Getting Started

### Step 1: IAM Configuration

Create a dedicated IAM user for EKS management:
- Username: `eks-admin`
- Permission: `AdministratorAccess`
- Generate an Access Key and Secret Access Key for CLI access

### Step 2: Launch an EC2 Instance

- Use Ubuntu (recommended: `t2.medium` or higher)
- Region: `us-west-2`
- SSH into the instance from your local machine

### Step 3: Install AWS CLI v2

```shell
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install -i /usr/local/aws-cli -b /usr/local/bin --update
aws configure
```

### Step 4: Install Docker

```shell
sudo apt-get update
sudo apt install docker.io
docker ps
sudo chown $USER /var/run/docker.sock
```

### Step 5: Install kubectl

```shell
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --short --client
```

### Step 6: Install eksctl

```shell
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

### Step 7: Create the EKS Cluster

```shell
eksctl create cluster --name three-tier-cluster --region us-west-2 --node-type t2.medium --nodes-min 2 --nodes-max 2
aws eks update-kubeconfig --region us-west-2 --name three-tier-cluster
kubectl get nodes
```

> Note: Cluster creation takes around 15–20 minutes. If eksctl times out, the cluster may still be provisioning in the background — check with `aws eks describe-cluster --name three-tier-cluster --region us-west-2 --query 'cluster.status'`.

### Step 8: Deploy the Application

```shell
kubectl create namespace workshop
kubectl apply -f .
```

To tear down:
```shell
kubectl delete -f .
```

### Step 9: Set Up AWS Load Balancer Controller

```shell
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json
eksctl utils associate-iam-oidc-provider --region=us-west-2 --cluster=three-tier-cluster --approve
eksctl create iamserviceaccount \
  --cluster=three-tier-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<YOUR_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve \
  --region=us-west-2
```

### Step 10: Deploy the Load Balancer via Helm

```shell
sudo snap install helm --classic
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=three-tier-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
kubectl get deployment -n kube-system aws-load-balancer-controller
kubectl apply -f full_stack_lb.yaml
```

---

## Monitoring

Prometheus and Grafana are deployed via Helm for cluster observability. Once set up, you can visualize pod health, resource usage, and request metrics through the Grafana dashboard.

---

## GitOps with ArgoCD

ArgoCD is used to manage deployments declaratively. Any change pushed to the Kubernetes manifests directory is automatically reconciled with the cluster state — no manual `kubectl apply` needed after initial setup.

---

## Cleanup

To avoid unnecessary AWS charges, clean up all resources after you're done:

```shell
# Delete the EKS cluster
eksctl delete cluster --name three-tier-cluster --region us-west-2

# Then manually:
# - Stop or terminate the EC2 instance
# - Delete the Load Balancer from the EC2 console
# - Remove any leftover security groups
```

---

## Project Highlights

- Deployed a production-style three-tier app end to end on AWS EKS
- Configured IAM roles and OIDC for secure service account binding
- Set up the AWS Load Balancer Controller using Helm
- Implemented GitOps delivery with ArgoCD
- Added cluster monitoring with Prometheus and Grafana

---

## Author

**Prathmesh Ughade**
GitHub: [@ughade-prathmesh](https://github.com/ughade-prathmesh)
# Updated by Prathmesh
