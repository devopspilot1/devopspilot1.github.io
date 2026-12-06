---
title: "Anthropic Terraform Provider: Beginner Setup and First Workspace"
description: "Install Terraform and the Anthropic CLI, authenticate securely, configure the official provider, and create your first Claude workspace step by step."
---

# Anthropic Terraform Provider: Beginner Setup and First Workspace

← [Anthropic Terraform Provider Overview](../index.md)

This hands-on tutorial creates a Claude Platform workspace and adds an existing organisation user as a workspace member. It uses the official provider's organisation quickstart pattern.

!!! warning "Beta and account requirements"
    The Anthropic provider is public beta. You need an Anthropic organisation with the required Admin API permissions, and the account must be eligible to use the resources in this tutorial. Creating workspaces or changing membership may affect a real organisation. Start in a non-production workspace and review every plan.

## What you will build

```mermaid
flowchart LR
  A["Your laptop"] --> B["Terraform CLI"]
  B --> C["Official Anthropic provider"]
  C --> D["Claude Platform"]
  D --> E["research workspace"]
  D --> F["workspace member"]
```

## Step 1: Install the prerequisites

Install:

- [Terraform CLI](https://developer.hashicorp.com/terraform/install).
- [Anthropic Console access](https://console.anthropic.com/).
- [Anthropic CLI (`ant`)](https://platform.claude.com/docs/en/cli-sdks-libraries/cli).
- Git (recommended, for version control).

The official provider currently requires Terraform 1.0 or later; Terraform 1.11 or later is required for Terraform's write-only secret support used by some resources. The Managed Agents examples and current platform documentation may have additional requirements. Use a current supported Terraform release.

Verify:

```bash
terraform version
ant --version
```

## Step 2: Find your organisation ID

Sign in to the Claude Console and open your organisation settings. Copy the organisation ID. You can also inspect the active CLI identity:

```bash
ant auth status
```

Keep the organisation ID available; it is an identifier, not a secret. Do not copy an API key into a Terraform file.

## Step 3: Authenticate

For this beginner local exercise, create/use an Anthropic Admin API key with the required permissions and export it into your shell environment:

macOS/Linux:

```bash
export ANTHROPIC_API_KEY="your-admin-api-key"
```

PowerShell:

```powershell
$env:ANTHROPIC_API_KEY = "your-admin-api-key"
```

Do not commit the key, paste it into source code, or put it in a `.tfvars` file. Use a secure shell/session and revoke the key when no longer needed. Anthropic also documents CLI profiles and federation-based authentication; see [provider authentication](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication).

## Step 4: Create a project directory

```bash
mkdir anthropic-terraform-lab
cd anthropic-terraform-lab
```

Create these files:

```text
anthropic-terraform-lab/
├── versions.tf
├── provider.tf
├── variables.tf
├── main.tf
├── outputs.tf
└── terraform.tfvars
```

## Step 5: Configure the provider

Create `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    anthropic = {
      source  = "anthropics/anthropic"
      version = "~> 0.1.0"
    }
  }
}
```

This pins the configuration to the 0.1.x release line. Because the provider is beta, review release notes and change the constraint deliberately when upgrading.

Create `provider.tf`:

```hcl
provider "anthropic" {
  organization_id = var.organization_id
}
```

The provider reads credentials from supported environment variables or CLI profiles. The organisation ID pin helps ensure that plans and applies target the intended organisation.

## Step 6: Declare variables

Create `variables.tf`:

```hcl
variable "organization_id" {
  description = "Anthropic organisation ID from Claude Console"
  type        = string
}

variable "member_email" {
  description = "Email of an existing organisation user to add to the workspace"
  type        = string
}
```

Create `terraform.tfvars`:

```hcl
organization_id = "00000000-0000-0000-0000-000000000000"
member_email    = "developer@example.com"
```

Replace both values with real values from your test organisation. The email must identify an existing organisation user with a supported role.

Add `terraform.tfvars` and local Terraform state to `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars
.terraform.lock.hcl.backup
```

Commit `.terraform.lock.hcl` after initialisation; it records the selected provider package checksums and version.

## Step 7: Create a workspace and add a member

Create `main.tf`:

```hcl
resource "anthropic_workspace" "research" {
  name = "research"
}

data "anthropic_organization_user" "member" {
  find_one_by = {
    email = var.member_email
  }
}

resource "anthropic_workspace_member" "member" {
  workspace_id   = anthropic_workspace.research.id
  user_id        = data.anthropic_organization_user.member.id
  workspace_role = "workspace_developer"
}
```

Create `outputs.tf`:

```hcl
output "workspace_id" {
  description = "ID of the created workspace"
  value       = anthropic_workspace.research.id
}

output "member_id" {
  description = "Organisation user ID assigned to the workspace"
  value       = data.anthropic_organization_user.member.id
}
```

This example creates a workspace and assigns the existing user the `workspace_developer` role. Confirm the current supported roles and permissions in the provider documentation.

## Step 8: Initialise Terraform

```bash
terraform init
```

Terraform downloads the official provider from the registry and creates `.terraform.lock.hcl`. Inspect the output and commit the lock file.

## Step 9: Format and validate

```bash
terraform fmt -recursive
terraform validate
```

Fix syntax or validation errors before continuing.

## Step 10: Review the plan

```bash
terraform plan -out=tfplan
```

Read the plan carefully. Confirm the organisation, workspace name, member identity, and role. A saved plan can contain sensitive values; keep it out of source control and restrict access to it.

## Step 11: Apply the configuration

```bash
terraform apply tfplan
```

After a successful apply:

```bash
terraform output
terraform state list
```

Open the Claude Console and verify the workspace and membership. Terraform state should now track the resources it created.

## Step 12: Make a controlled change

Change the workspace name from `research` to `research-platform` in `main.tf`. Then run:

```bash
terraform plan
terraform apply
```

Observe the proposed update. Terraform should reconcile the declared configuration with the remote resource, subject to the provider's update semantics.

## Step 13: Clean up the lab safely

**Do not run destroy blindly.** The official provider quickstart warns that destroying a workspace cannot be undone and requires deletion protection to be disabled first.

Before cleanup:

1. Check whether the workspace contains API keys, members, projects, or other resources.
2. Review the provider's current [deletion protection guidance](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/operations).
3. If the workspace has `deletion_protection` enabled, first set it to `false` and apply that change on its own.
4. Only after confirming the impact, run `terraform destroy` and review the plan.

If this is a shared or production workspace, do not destroy it as part of a learning exercise.

## Troubleshooting

| Error | What to check |
|---|---|
| Provider not found | Verify the exact source `anthropics/anthropic` and run `terraform init` |
| Authentication failed | Check `ANTHROPIC_API_KEY`, key permissions, expiry, and selected CLI profile |
| Wrong organisation | Verify `organization_id` and the identity shown by `ant auth status` |
| User lookup returns no result | Confirm the email belongs to an existing organisation user |
| Resource argument not recognised | Check the documentation for the exact pinned provider version; beta schemas can change |
| Destroy is blocked | Review deletion protection and the provider's safe-destruction procedure |

## Lab checklist

- [ ] Installed Terraform and `ant`.
- [ ] Located the organisation ID.
- [ ] Authenticated without committing credentials.
- [ ] Configured the official provider source.
- [ ] Created a workspace and assigned a member.
- [ ] Reviewed plan, apply, outputs, and state.
- [ ] Read the deletion protection instructions.

## Next

Continue with [Create a Claude Managed Agent using Terraform](../managed-agents/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
