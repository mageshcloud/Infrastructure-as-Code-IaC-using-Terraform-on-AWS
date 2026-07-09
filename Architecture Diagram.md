# Infrastructure as Code (IaC) using Terraform on AWS

## Overview

This project demonstrates how to use **Terraform**, an Infrastructure as Code (IaC) tool developed by HashiCorp, to automate the deployment and management of AWS infrastructure.

The solution provisions an **Amazon EC2 instance** using Terraform configuration files, enabling repeatable, scalable, and version-controlled infrastructure deployments.

---

# Architecture Diagram

```mermaid
flowchart TD

A[Terraform Configuration Files]

A --> B[Terraform CLI]

B --> C[AWS Provider]

C --> D[AWS API]

D --> E[Amazon EC2 Instance]

E --> F[Application Hosting]

G[AWS IAM User]

G --> B
```

---

# High-Level Architecture

```text
+--------------------------------+
| Terraform Configuration        |
| main.tf                        |
+---------------+----------------+
                |
                ▼
+--------------------------------+
| Terraform CLI                  |
| init | validate | plan | apply |
+---------------+----------------+
                |
                ▼
+--------------------------------+
| AWS Provider                   |
+---------------+----------------+
                |
                ▼
+--------------------------------+
| AWS Infrastructure             |
| EC2 Instance                   |
+--------------------------------+
```

---

# End-to-End Deployment Workflow

```mermaid
flowchart LR

A[Write Terraform Code]

A --> B[terraform init]

B --> C[terraform validate]

C --> D[terraform plan]

D --> E[terraform apply]

E --> F[EC2 Instance Created]

F --> G[Verification]

G --> H[terraform destroy]
```

---

# Prerequisites

## Required Components

| Component | Purpose |
|------------|----------|
| AWS Account | Cloud Infrastructure |
| IAM User | AWS Authentication |
| Terraform | Infrastructure Automation |
| AWS CLI | AWS Access Configuration |
| Local Machine | Terraform Execution |

---

## Install and Configure AWS CLI

```bash
aws configure
```

Enter:

```text
AWS Access Key ID
AWS Secret Access Key
Default Region
Output Format
```
