# terraform-aws-infrastructure

Production-grade AWS infrastructure modules built with Terraform. Covers VPC networking, EKS cluster provisioning, RDS, IAM roles, and multi-account setup using AWS Organisations.

## Modules

| Module | Description |
|--------|-------------|
| `modules/vpc` | Multi-AZ VPC with public/private subnets, NAT gateways, and flow logs |
| `modules/eks` | EKS cluster with managed node groups, IRSA, and cluster autoscaler |
| `modules/rds` | RDS PostgreSQL with Multi-AZ, automated backups, and parameter groups |
| `modules/iam` | Reusable IAM roles and policies following least-privilege principle |
| `environments/dev` | Dev environment composition |
| `environments/staging` | Staging environment composition |
| `environments/prod` | Production environment composition |

## Architecture

```
┌─────────────────────────────────────────┐
│              AWS Account                │
│  ┌──────────────────────────────────┐   │
│  │              VPC                 │   │
│  │  ┌─────────────┐ ┌────────────┐  │   │
│  │  │ Public Subnet│ │Private Sub │  │   │
│  │  │  (ALB, NAT) │ │(EKS, RDS) │  │   │
│  │  └─────────────┘ └────────────┘  │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

## Prerequisites

- Terraform >= 1.5.0
- AWS CLI configured
- kubectl

## Usage

```hcl
module "vpc" {
  source = "./modules/vpc"

  name             = "production"
  cidr             = "10.0.0.0/16"
  azs              = ["eu-west-2a", "eu-west-2b", "eu-west-2c"]
  private_subnets  = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets   = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = false
}

module "eks" {
  source = "./modules/eks"

  cluster_name    = "production-eks"
  cluster_version = "1.29"
  vpc_id          = module.vpc.vpc_id
  subnet_ids      = module.vpc.private_subnets

  node_groups = {
    general = {
      instance_types = ["t3.medium"]
      min_size       = 2
      max_size       = 10
      desired_size   = 3
    }
  }
}
```

## Remote State

```hcl
terraform {
  backend "s3" {
    bucket         = "your-terraform-state-bucket"
    key            = "production/terraform.tfstate"
    region         = "eu-west-2"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

## Environments

```bash
# Deploy dev
cd environments/dev
terraform init
terraform plan
terraform apply

# Deploy production
cd environments/prod
terraform init
terraform plan -var-file="prod.tfvars"
terraform apply -var-file="prod.tfvars"
```

## Cost Optimisation

This module includes tagging strategy for FinOps:

```hcl
default_tags = {
  Environment = var.environment
  Project     = var.project
  ManagedBy   = "terraform"
  CostCentre  = var.cost_centre
}
```

## Author

Shiva Kumar Reddy Kotha — [linkedin.com/in/shiva-kotha](https://linkedin.com/in/shiva-kotha)
