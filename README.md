# Terraform MultiCloud

Enterprise-grade Terraform project provisioning AWS and GCP infrastructure using reusable modules with DEV / QA / PROD environments.

## Architecture

AWS:
- VPC
- IAM
- EKS

GCP:
- VPC
- Service Accounts
- GKE

Managed using Terraform modules.

## Repository Structure

modules/
envs/
scripts/

## Features

- Multi-cloud provisioning
- Modular Terraform design
- DEV / QA / PROD environments
- EKS + GKE clusters
- Reusable Infrastructure as Code

## Deploy

terraform init
terraform apply -var-file=envs/dev/terraform.tfvars

## Skills

Terraform • AWS • GCP • Kubernetes • IaC • DevOps

## Author

Umamaheswar Reddy
