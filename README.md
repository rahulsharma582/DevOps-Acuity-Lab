# DevOps Acuity Lab

[![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform)
[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-CI-0078D7?logo=azuredevops&logoColor=white)](https://azure.microsoft.com/products/devops/)

A Terraform and Azure DevOps lab focused on reusable network/security modules and Infrastructure as Code validation.

## Current infrastructure scope

The Terraform root under `terraform/` currently defines:

- A tagged Azure Resource Group
- A security module for Network Security Group configuration
- A network module for a Virtual Network and application subnet

The pipeline under `pipelines/azure-pipelines.yml` runs formatting, initialization, validation, TFLint and Checkov checks.

## Architecture

```mermaid
flowchart TB
  Commit[Git Commit / Pull Request] --> Pipeline[Azure DevOps CI]
  Pipeline --> Format[terraform fmt]
  Format --> Validate[terraform init and validate]
  Validate --> Lint[TFLint]
  Lint --> Scan[Checkov]
  Scan --> IaC[Terraform Configuration]
  IaC --> RG[Azure Resource Group]
  RG --> Network[VNet and Subnet]
  RG --> Security[Network Security Group]
```

## Prerequisites

- Terraform CLI compatible with the provider constraint
- Azure CLI for any authenticated plan or deployment
- Azure DevOps agent pool named `Default`, or update the pipeline pool
- TFLint and Checkov installed on the agent (or installed by the pipeline)

## Local validation

```bash
cd terraform
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
tflint --init
tflint
checkov -d . --framework terraform
```

## Pipeline configuration

The YAML expects an Azure DevOps agent pool named `Default`. Ensure Terraform, TFLint and Checkov are available to the agent. The current pipeline is a validation/security pipeline; it does not apply infrastructure.

## Security and operating standards

- Use remote state with restricted access for team deployments.
- Keep secrets out of Git and pass them through secure pipeline variables or managed identity.
- Use least-privilege RBAC and restrict NSG rules to required traffic.
- Require approval for any future apply stage.
- Review Checkov findings and document accepted exceptions.

## Current scope

This repository is a lab baseline. Confirm all module implementations and run validation in your own environment before using it for real Azure resources.

## License

See repository license information.
