---
title: "JFrog Terraform Providers: Setup, Authentication, and First Repository"
description: "Configure JFrog Terraform providers, authenticate to JFrog Cloud, and create a local Artifactory repository step by step."
---

# JFrog Terraform Providers: Setup, Authentication, and First Repository

← [JFrog Terraform Providers Overview](../index.md)

This hands-on tutorial configures the Artifactory provider and creates a local PyPI repository in a JFrog Cloud instance. It introduces the workflow before adding projects, permissions, and Xray.

!!! warning "Check your JFrog plan and permissions"
    JFrog documents Pro/Enterprise licensing and administrative API permissions for several Terraform provider capabilities. Confirm your tenant's plan and the permissions needed for repository administration before running this lab. Start with a test repository.

## Step 1: Install Terraform

Install [Terraform CLI](https://developer.hashicorp.com/terraform/install) and verify:

```bash
terraform version
```

## Step 2: Prepare JFrog Cloud details

You need:

- Your JFrog Cloud base URL, for example `https://mycompany.jfrog.io`.
- A JFrog access token with the permissions required to manage repositories.
- Access to the Artifactory APIs for your subscription.

Do not assume the example URL is your tenant URL. Copy the actual URL from your JFrog Cloud account.

## Step 3: Export credentials

The Artifactory provider supports environment-based configuration. Set the URL and access token in your shell.

macOS/Linux:

```bash
export JFROG_URL="https://your-company.jfrog.io"
export JFROG_ACCESS_TOKEN="replace-with-scoped-token"
```

PowerShell:

```powershell
$env:JFROG_URL = "https://your-company.jfrog.io"
$env:JFROG_ACCESS_TOKEN = "replace-with-scoped-token"
```

Use a scoped token, not a permanent administrator password. Do not commit credentials or store them in HCL.

## Step 4: Create the project directory

```bash
mkdir jfrog-terraform-lab
cd jfrog-terraform-lab
```

Create `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    artifactory = {
      source  = "jfrog/artifactory"
      version = "~> 12.11"
    }
  }
}
```

The version constraint follows the 12.11 release line shown in the Registry when this guide was researched. Always check the current Registry version and Artifactory compatibility before upgrading.

## Step 5: Configure the provider

Create `provider.tf`:

```hcl
provider "artifactory" {
  # Reads JFROG_URL and JFROG_ACCESS_TOKEN from environment variables.
}
```

The provider's exact URL and token configuration options are documented in the Registry. Environment variables keep credentials out of source code.

## Step 6: Create a local repository

Create `main.tf`:

```hcl
resource "artifactory_local_pypi_repository" "python_packages" {
  key         = "terraform-python-local"
  description = "Python packages managed using Terraform"
}
```

This resource follows the official Artifactory provider quick-start example. The `key` is the repository identifier used in Artifactory URLs and configuration.

## Step 7: Initialise, format, and validate

```bash
terraform init
terraform fmt -recursive
terraform validate
```

Terraform downloads `jfrog/artifactory` and creates `.terraform.lock.hcl`. Commit the lock file so future runs use the reviewed provider build.

## Step 8: Review the plan

```bash
terraform plan -out=jfrog.tfplan
```

Confirm the target JFrog URL, repository key, and resource type. A saved plan can contain sensitive values; protect it and do not commit it.

## Step 9: Apply

```bash
terraform apply jfrog.tfplan
```

Open the JFrog Platform UI and verify the local repository. The Terraform state should now track the resource:

```bash
terraform state list
terraform state show artifactory_local_pypi_repository.python_packages
```

## Step 10: Add an output

```hcl
output "repository_key" {
  description = "Artifactory repository key"
  value       = artifactory_local_pypi_repository.python_packages.key
}
```

Run `terraform output` to inspect it.

## Step 11: Clean up safely

A repository can contain important packages and build dependencies. Before removing it:

1. Confirm it is only a disposable learning repository.
2. Check whether any builds, projects, virtual repositories, or pipelines depend on it.
3. Review the destroy plan carefully.
4. Delete it only if the repository is no longer needed.

Do not run `terraform destroy` against a shared Artifactory environment.

## Troubleshooting

| Error | What to check |
|---|---|
| Authentication failed | Check token expiry, scope, and `JFROG_ACCESS_TOKEN` |
| URL or endpoint error | Confirm `JFROG_URL` is your JFrog Cloud tenant URL |
| Permission denied | Check the required Artifactory admin/API privileges |
| Resource type not found | Verify provider source/version and run `terraform init -upgrade` only after reviewing version changes |
| API unavailable | Check subscription, service availability, and product version compatibility |

## Next

Continue with [repositories, projects, and permissions](../repositories-projects/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
