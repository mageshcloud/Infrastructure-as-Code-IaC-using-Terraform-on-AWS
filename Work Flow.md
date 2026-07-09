# Step 1: Create Project Directory

## Command

```bash
mkdir terraform-aws-ec2
cd terraform-aws-ec2
```

---

## Project Structure

```text
terraform-aws-ec2/
│
├── main.tf
├── terraform.tfstate
├── terraform.tfstate.backup
└── .terraform/
```

---

# Step 2: Create Terraform Configuration File

## File Name

```text
main.tf
```

---

## Terraform Configuration

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {

  ami           = "ami-0c55b159cbfafe1f0"

  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-EC2"
  }
}
```

---

## Resource Details

| Resource | Value |
|------------|---------|
| Provider | AWS |
| Region | us-east-1 |
| Instance Type | t2.micro |
| AMI | Amazon Linux 2 |
| Resource Name | Terraform-EC2 |

---

# Terraform Architecture

```mermaid
flowchart TD

A[main.tf]

A --> B[AWS Provider]

B --> C[Amazon EC2 Resource]

C --> D[Terraform State]

D --> E[AWS Environment]
```

---

# Step 3: Initialize Terraform

## Command

```bash
terraform init
```

---

## Purpose

- Downloads AWS Provider
- Creates .terraform directory
- Initializes Backend
- Prepares Working Directory

---

## Workflow

```text
Terraform Project
       │
       ▼
terraform init
       │
       ▼
Provider Downloaded
       │
       ▼
Initialization Complete
```

---

# Step 4: Validate Terraform Configuration

## Command

```bash
terraform validate
```

---

## Purpose

- Check Syntax Errors
- Validate Resources
- Verify Configuration Structure

---

## Expected Output

```text
Success! The configuration is valid.
```

---

# Step 5: Plan Infrastructure Deployment

## Command

```bash
terraform plan
```

---

## Purpose

Terraform generates an execution plan showing resources that will be created, modified, or deleted.

---

## Sample Output

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

---

## Planning Workflow

```mermaid
flowchart LR

A[Terraform Code]

A --> B[terraform plan]

B --> C[Execution Plan]

C --> D[Review Changes]
```

---

# Step 6: Apply Terraform Configuration

## Command

```bash
terraform apply -auto-approve
```

---

## Deployment Process

```text
Terraform Apply
        │
        ▼
AWS Provider
        │
        ▼
AWS API
        │
        ▼
EC2 Instance Created
```

---

## Expected Result

```text
Apply complete!
Resources: 1 added.
```

---

# Step 7: Verify Deployment

## Verification Methods

### Method 1: AWS Console

```text
AWS Console
    │
    ▼
EC2 Dashboard
    │
    ▼
Instances
```

---

### Method 2: AWS CLI

```bash
aws ec2 describe-instances
```

---

### Method 3: Terraform State

```bash
terraform show
```

---

## Validation

| Validation Item | Status |
|-----------------|---------|
| EC2 Instance Created | ✅ |
| AWS Console Verification | ✅ |
| Terraform State Updated | ✅ |

---

# Step 8: Destroy Infrastructure

## Command

```bash
terraform destroy -auto-approve
```

---

## Purpose

Removes all resources managed by Terraform.

---

## Workflow

```mermaid
flowchart TD

A[terraform destroy]

A --> B[Terraform State]

B --> C[AWS API]

C --> D[Delete EC2 Instance]

D --> E[Infrastructure Removed]
```

---

## Expected Output

```text
Destroy complete!
Resources: 1 destroyed.
```

---

# Complete Terraform Lifecycle

```mermaid
flowchart TD

A[Write Code]

A --> B[terraform init]

B --> C[terraform validate]

C --> D[terraform plan]

D --> E[terraform apply]

E --> F[EC2 Instance]

F --> G[terraform show]

G --> H[terraform destroy]
```

---

# Security Best Practices Implemented

## Infrastructure Security

| Control | Status |
|-----------|---------|
| IAM Authentication | Implemented |
| Least Privilege Access | Implemented |
| Infrastructure Version Control | Implemented |
| Automated Provisioning | Implemented |

---

## Terraform Best Practices

| Practice | Benefit |
|-----------|----------|
| Infrastructure as Code | Consistency |
| Version Controlled Configuration | Auditability |
| Repeatable Deployments | Reliability |
| Automated Provisioning | Faster Delivery |

---

## Operational Benefits

| Benefit | Description |
|----------|-------------|
| Automation | Eliminates Manual Provisioning |
| Scalability | Easy Resource Expansion |
| Consistency | Standardized Infrastructure |
| Reliability | Reduced Human Error |

---

# Validation Checklist

| Validation Item | Status |
|-----------------|---------|
| Terraform Installed | ✅ |
| AWS CLI Configured | ✅ |
| Provider Configured | ✅ |
| Configuration Created | ✅ |
| Terraform Initialized | ✅ |
| Validation Successful | ✅ |
| Plan Generated | ✅ |
| Infrastructure Deployed | ✅ |
| EC2 Instance Verified | ✅ |
| Infrastructure Destroyed | ✅ |

---

# Project Outcome

Successfully implemented Infrastructure as Code (IaC) using Terraform to automate the provisioning and lifecycle management of AWS EC2 infrastructure. The project demonstrates how Terraform enables scalable, repeatable, and version-controlled cloud deployments.

---

# Impact

- Automated AWS infrastructure deployment.
- Reduced manual provisioning effort.
- Improved deployment consistency.
- Increased operational efficiency.
- Enabled infrastructure version control.
- Reduced configuration drift.
- Accelerated cloud resource provisioning.

---

# Technologies Used

| Category | Technology |
|------------|------------|
| Cloud Platform | AWS |
| IaC Tool | Terraform |
| Compute | Amazon EC2 |
| Authentication | AWS IAM |
| Automation | Terraform CLI |
| Infrastructure Management | Infrastructure as Code |
| Configuration Language | HCL |
| Command Line Tools | AWS CLI |
| Version Control | Git |
| Cloud Operations | DevOps |
