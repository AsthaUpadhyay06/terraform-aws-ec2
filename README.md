# Terraform EC2 Demo

This repository contains a **Terraform project to launch an AWS EC2 instance**.  
It is Free Tier compatible and demonstrates a simple workflow with Terraform.

---

## Project Overview

- Launch an EC2 instance using Terraform
- Instance type: `t3.micro` (Free Tier)
- Tags applied: `Terraform_Demo`
- Security group allows SSH access (port 22)
- Terraform state stored locally (can be extended to remote S3 backend)

---

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) installed
- AWS CLI installed and configured with credentials
- AWS Account (Free Tier recommended)

---

## Setup & Usage

1. **Clone the repository**
```bash
git clone https://github.com/AsthaUpadhyay06/terraform-ec2-demo.git
cd terraform-ec2-demo


2.Initialize Terraform

terraform init
Preview the changes

3.terraform plan

Apply Terraform configuration

4.terraform apply
# Type 'yes' when prompted

5.Destroy resources when done

terraform destroy
# Type 'yes' when prompted
