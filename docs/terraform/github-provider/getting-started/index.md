---
title: "GitHub Terraform Provider: Beginner Setup and First Repository"
description: "Install the GitHub Terraform provider, configure authentication, and create your first GitHub repository step by step."
---

# GitHub Terraform Provider: Beginner Setup and First Repository

← [GitHub Terraform Provider Overview](../index.md)

In this tutorial, you will use Terraform to create a GitHub repository, configure its settings, and inspect the resource in Terraform state.

!!! warning "Use a test repository or organisation"
    Creating, changing, or deleting GitHub repositories affects a real account. Start with a test organisation or a repository name that does not already exist. Do not run `terraform destroy` against a repository containing important code.

## What you will build

- A Terraform project using the official Registry provider source `integrations/github`.
- Authentication through an environment variable.
- A private GitHub repository with a description and standard settings.
- Terraform outputs and state inspection.

## Step 1: Install prerequisites

Install:

- [Terraform CLI](https://developer.hashicorp.com/terraform/install).
- [Git](https://git-scm.com/downloads).
- A GitHub account or test organisation.
- A GitHub fine-grained personal access token or GitHub App installation with the required repository permissions.

Verify Terraform:

```bash
terraform version
```

## Step 2: Create a GitHub token

For a local learning exercise, create a fine-grained personal access token scoped only to the test repository or test organisation. Grant only the permissions required to create and administer the repository resources in this tutorial.

The exact token permissions depend on the resources you manage. Consult the provider's authentication documentation and GitHub's token permission model. For production automation, prefer a GitHub App installation over a long-lived personal token where practical.

Set the token as an environment variable.

macOS/Linux:

```bash
export GITHUB_TOKEN="github_pat_replace_me"
```

PowerShell:

```powershell
$env:GITHUB_TOKEN = "github_pat_replace_me"
```

Do not paste the token into a Terraform file, commit it, or store it in a normal `.tfvars` file.

## Step 3: Create a Terraform project

```bash
mkdir github-terraform-lab
cd github-terraform-lab
```

Create this structure:

```text
github-terraform-lab/
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
└── outputs.tf
```

## Step 4: Pin the provider

Create `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    github = {
      source  = "integrations/github"
      version = "~> 6.13"
    }
  }
}
```

The constraint allows compatible patch releases in the 6.13 line. Review the Registry and choose a version that you have tested. Commit the generated `.terraform.lock.hcl` file.

## Step 5: Configure the provider

Create `provider.tf`:

```hcl
variable "github_owner" {
  description = "GitHub user or organisation that owns the repository"
  type        = string
}

provider "github" {
  owner = var.github_owner
}
```

The provider reads `GITHUB_TOKEN` from the environment. The `owner` value identifies the user or organisation whose resources Terraform manages.

## Step 6: Declare repository inputs

Create `variables.tf`:

```hcl
variable "repository_name" {
  description = "Name for the new GitHub repository"
  type        = string
  default     = "terraform-managed-demo"
}

variable "repository_description" {
  description = "Description for the new repository"
  type        = string
  default     = "A GitHub repository managed using Terraform"
}
```

## Step 7: Create the repository

Create `main.tf`:

```hcl
resource "github_repository" "demo" {
  name        = var.repository_name
  description = var.repository_description
  visibility  = "private"

  has_issues   = true
  has_projects = false
  has_wiki     = false

  allow_merge_commit = false
  allow_squash_merge = true
  allow_rebase_merge = true

  delete_branch_on_merge = true
  auto_init              = true
}
```

The example creates a private repository and initialises it with a README. Change the settings to match your organisation's standards.

Create `outputs.tf`:

```hcl
output "repository_name" {
  value = github_repository.demo.name
}

output "repository_html_url" {
  value = github_repository.demo.html_url
}

output "repository_node_id" {
  value = github_repository.demo.node_id
}
```

## Step 8: Initialise and validate

```bash
terraform init
terraform fmt -recursive
terraform validate
```

Terraform downloads the provider and records the selected version and checksums in `.terraform.lock.hcl`.

## Step 9: Review the plan

```bash
terraform plan -out=github.tfplan
```

Confirm all of the following before applying:

- The correct GitHub owner or organisation is selected.
- The repository name is correct and does not conflict with an existing repository.
- Visibility is set to the intended value.
- Merge and feature settings match your requirements.

Treat the saved plan as sensitive and do not commit it.

## Step 10: Apply the configuration

```bash
terraform apply github.tfplan
```

Inspect the outputs and state:

```bash
terraform output
terraform state list
terraform state show github_repository.demo
```

Open GitHub and verify the repository settings.

## Step 11: Change a repository setting

For example, change `has_issues` or the description in `main.tf`. Run:

```bash
terraform plan
terraform apply
```

Terraform compares the declared configuration with the remote repository and proposes the required change.

## Step 12: Import an existing repository

If a repository already exists, do not create a second repository with the same name. Import it into Terraform state after writing a matching resource configuration.

Example command:

```bash
terraform import github_repository.demo existing-repository-name
```

Use the import ID documented for the exact resource and provider version. After import, run `terraform plan` and reconcile the configuration with the existing settings before applying.

## Step 13: Clean up safely

Only for a disposable lab repository:

1. Confirm the repository contains no required code, issues, packages, or settings.
2. Review the destroy plan.
3. Run `terraform destroy` only when you intentionally want Terraform to delete the repository.

Never use a blanket destroy operation against a production Terraform workspace.

## Troubleshooting

| Error | What to check |
|---|---|
| Authentication failed | Confirm `GITHUB_TOKEN` is exported and not expired |
| Resource permission denied | Check token/App permissions and organisation policies |
| Repository already exists | Import it or choose a different name |
| API rate limit | Reduce parallelism and avoid unnecessary refreshes |
| Provider source not found | Verify `integrations/github` and rerun `terraform init` |

## Next

Continue with [repository governance and team access](../repository-governance/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
