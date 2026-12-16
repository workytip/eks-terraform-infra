# eks-terraform-infra

Terraform for the infrastructure of my DEPI DevOps graduation project: a VPC and an AWS EKS cluster that runs Jenkins and the applications.

Part of a three-repo project: **eks-terraform-infra** (this repo), [k8s-applications](https://github.com/workytip/k8s-applications) (manifests and the Jenkins pipeline) and [sample-node-apps](https://github.com/workytip/sample-node-apps) (the apps).
Project docs: https://k8s-ci-cd-blueprint.lovable.app

## Architecture

```mermaid
flowchart LR
  subgraph AWS["AWS eu-central-1"]
    subgraph VPC["VPC 10.0.0.0/16"]
      subgraph Pub["Public subnets (2 AZs)"]
        LB[Load balancers]
        NAT[NAT gateway]
      end
      subgraph Priv["Private subnets (2 AZs)"]
        NG["EKS managed node group<br/>2 x t3.small"]
      end
    end
    CP[EKS control plane 1.28]
    IAM[IAM roles: cluster, nodes]
  end
  TF[Terraform] --> VPC & CP & IAM
  CP --- NG
  NG --> NAT
  LB --> NG
  NG --> J[Jenkins + apps<br/>see k8s-applications]
```

## What it creates

- **VPC** (`terraform-aws-modules/vpc`): two availability zones, public subnets `10.0.101.0/24` and `10.0.102.0/24`, private subnets `10.0.1.0/24` and `10.0.2.0/24`
- **EKS cluster** (`terraform-aws-modules/eks` v19), Kubernetes 1.28, managed node group of 2 × `t3.small` in the private subnets
- **IAM** roles for the cluster and the nodes with the AWS-managed EKS, CNI and ECR policies
- **Security groups** for the control plane and the nodes
- **Jenkins** namespace, deployment and service through the Kubernetes provider
- Outputs: cluster name, endpoint, security group and region

| File | What |
|---|---|
| `providers.tf` | AWS (~> 5.0) and Kubernetes (~> 2.23) providers |
| `vpc.tf` | Network |
| `eks.tf` | Cluster and node group |
| `iam.tf` | Roles and policy attachments |
| `security-groups.tf` | Cluster and node security groups |
| `main.tf` | Jenkins on the cluster |
| `variables.tf` / `outputs.tf` | Inputs (region `eu-central-1`, cluster name, version) and outputs |

## Use

```bash
terraform init
terraform plan
terraform apply
aws eks update-kubeconfig --name $(terraform output -raw cluster_name) --region $(terraform output -raw region)
kubectl get nodes
```

Destroy when done to avoid charges (EKS control plane, NAT gateway and nodes are billed hourly):

```bash
terraform destroy
```

## What I would improve for production

- Remote state in S3 with DynamoDB locking
- Separate environments with workspaces or per-environment folders
- Install the EBS CSI driver as an EKS add-on from Terraform (currently commented out)
