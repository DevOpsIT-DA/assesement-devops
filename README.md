# DevOps Assessment

This repository contains an assessment for a new DevOps role. The assessment involves setting up infrastructure and deploying a mock application using AWS services, CloudFormation, Terraform, and containerization.

## Assessment Tasks

### 1. CloudFormation Resources

Create AWS resources using CloudFormation templates:

#### 1.1 EKS IAM Resources
- Create a CloudFormation template for EKS prerequisites
- Include necessary IAM roles and policies required for Terraform EKS setup
- Location: `cloudformation/eks-iam.yaml`

#### 1.2 RDS in Private Network
- Create a CloudFormation template for an RDS instance
- RDS should be deployed in a private network (VPC)
- Include VPC, subnets, security groups, and RDS instance configuration
- Location: `cloudformation/rds-private.yaml`

### 2. Terraform EKS Setup

Create Terraform configuration for Amazon EKS:

#### Requirements
- Support separate environments: staging and production
- Both environments should have the same setup
- EKS nodes should be able to pull images from Amazon ECR
- Configure node roles with appropriate permissions
- Enable VPC peering between EKS VPC and RDS VPC
- Allow applications in the EKS cluster to connect to RDS through private network

#### Structure
- Use Terraform workspaces or modules for environment separation
- Include VPC, subnets, security groups, EKS cluster, and node groups
- Configure VPC peering connection
- Location: `terraform/eks/`

### 3. Mock Application

Create a simple mock application:

#### Requirements
- Use any programming language
- Application should be containerized (Docker)
- Connect to the RDS database through private network
- No advanced features required - basic connectivity demonstration
- Location: `app/`

#### Deployment
- Application will be deployed to EKS cluster
- Use Kubernetes manifests or Helm charts
- Location: `k8s/` or `helm/`

## Prerequisites

- AWS CLI configured with appropriate permissions
- Terraform installed
- Docker for containerization
- kubectl for Kubernetes management

## Usage

### 1. Deploy CloudFormation Stacks

```bash
# Deploy EKS IAM roles
aws cloudformation deploy --template-file cloudformation/eks-iam.yaml --stack-name eks-iam-stack --capabilities CAPABILITY_NAMED_IAM

# Deploy RDS in private network
aws cloudformation deploy --template-file cloudformation/rds-private.yaml --stack-name rds-private-stack --parameter-overrides DBPassword=<YOUR_DB_PASSWORD>
```

### 2. Initialize and Apply Terraform Configurations

```bash
cd terraform/eks

# Initialize Terraform
terraform init

# Create staging environment
terraform workspace select staging || terraform workspace new staging
terraform plan
terraform apply

# Create production environment
terraform workspace select production || terraform workspace new production
terraform plan
terraform apply
```

### 3. Build and Deploy the Mock Application

```bash
cd app

# Build Docker image
docker build -t mock-app .

# Create ECR repository (if not exists)
aws ecr create-repository --repository-name mock-app --region <REGION>

# Login to ECR
aws ecr get-login-password --region <REGION> | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com

# Tag and push image
docker tag mock-app:latest <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mock-app:latest
docker push <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/mock-app:latest

# Deploy to Kubernetes
cd ../k8s
# Update deployment.yaml with actual values
kubectl apply -f deployment.yaml
```

## Environments

- **Staging**: Use `terraform workspace select staging`
- **Production**: Use `terraform workspace select production`

Both environments have identical configurations but separate resources.

## Evaluation Criteria

- Infrastructure as Code best practices
- Security configurations (IAM, networking)
- Environment separation
- Containerization and deployment
- Private network connectivity
- Code organization and documentation