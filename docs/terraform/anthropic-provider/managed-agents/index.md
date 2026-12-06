---
title: "Terraform Hands-on: Create a Claude Managed Agent and Environment"
description: "Step-by-step tutorial to provision a Claude Managed Agents environment and agent with the official Anthropic Terraform provider."
---

# Terraform Hands-on: Create a Claude Managed Agent and Environment

← [Anthropic Terraform Provider Overview](../index.md)

In this lab, you will provision a managed execution environment and an agent using the official Anthropic provider. You will inspect the Terraform plan, apply the resources, capture their IDs, and understand safe cleanup.

!!! warning "Access and beta requirements"
    This tutorial uses beta resources `anthropic_beta_environment` and `anthropic_beta_agent`. Your Anthropic organisation must have access to Claude Managed Agents. The provider is beta, and resource schemas can change. Follow the official example for your pinned release.

## What you will create

- A cloud environment in which the agent's tools run.
- Limited networking that allows package managers, as in the official quickstart example.
- An agent definition with a model, system prompt, and built-in tool configuration.
- Terraform outputs for the agent ID, version, and environment ID.

## Architecture

```mermaid
flowchart TD
  A["Terraform configuration"] --> B["Anthropic provider"]
  B --> C["Claude Platform"]
  C --> D["Managed Agent Environment"]
  C --> E["Agent definition"]
  D --> F["Isolated tool execution"]
  E --> F
  F --> G["Agent sessions via SDK or ant CLI"]
```

## Step 1: Check access and prerequisites

Complete the [first workspace tutorial](../getting-started/index.md) or confirm you have already configured:

- Terraform CLI and the official Anthropic provider.
- An organisation ID.
- Authentication using a supported API key or `ant` CLI profile.
- Access to Claude Managed Agents in the target organisation.

For this lab, use a fresh directory:

```bash
mkdir anthropic-managed-agent-lab
cd anthropic-managed-agent-lab
```

## Step 2: Configure Terraform

Create `main.tf`:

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

variable "organization_id" {
  description = "Anthropic organisation ID"
  type        = string
}

provider "anthropic" {
  organization_id = var.organization_id
}
```

Create `terraform.tfvars`:

```hcl
organization_id = "00000000-0000-0000-0000-000000000000"
```

Replace the example ID with your actual organisation ID. Do not store credentials in this file.

## Step 3: Create an execution environment

Add to `main.tf`:

```hcl
resource "anthropic_beta_environment" "sandbox" {
  name        = "devopspilot-lab"
  description = "Isolated tool environment for a Terraform learning lab."

  config = {
    cloud = {
      networking = {
        limited = {
          allow_package_managers = true
        }
      }
    }
  }
}
```

The configuration follows the official provider quickstart pattern. The limited networking setting is not a general-purpose internet allowlist; verify the current environment networking semantics and restrictions in the platform documentation before relying on it.

## Step 4: Define the agent

Add the following resource:

```hcl
resource "anthropic_beta_agent" "assistant" {
  name        = "devopspilot-lab-agent"
  description = "A learning assistant provisioned with Terraform."

  model = {
    id = "claude-opus-5"
  }

  system = <<-PROMPT
    You are a careful DevOps learning assistant.
    Explain commands before suggesting execution.
    Prefer small, verifiable steps.
    Never claim that a command succeeded unless its output confirms it.
  PROMPT

  tools = [
    {
      agent_toolset_20260401 = {
        configs = [
          { web_search = { enabled = false } },
          { web_fetch = { enabled = false } },
        ]
      }
    },
  ]
}
```

The model ID and tool configuration above follow the official provider repository's Managed Agents quickstart at the time this guide was researched. Confirm that the model is available to your organisation and that the tool schema matches your pinned provider version. Do not assume that a model identifier in an example is enabled for every account.

## Step 5: Add outputs

Add:

```hcl
output "agent_id" {
  description = "ID of the managed agent"
  value       = anthropic_beta_agent.assistant.id
}

output "agent_version" {
  description = "Published version of the agent"
  value       = anthropic_beta_agent.assistant.version
}

output "environment_id" {
  description = "ID of the execution environment"
  value       = anthropic_beta_environment.sandbox.id
}
```

## Step 6: Initialise and validate

```bash
terraform init
terraform fmt -recursive
terraform validate
```

Check that Terraform installed the official `anthropics/anthropic` provider and that validation passes.

## Step 7: Review the plan

```bash
terraform plan -out=agent.tfplan
```

Review:

- The organisation selected by the provider.
- Environment networking configuration.
- Agent model and system instructions.
- Enabled/disabled tools.
- Any replacement or deletion operations.

Treat the plan file as sensitive because plans can contain configuration values and other sensitive data.

## Step 8: Apply

```bash
terraform apply agent.tfplan
```

Read the outputs:

```bash
terraform output
terraform state list
```

You should see the agent and environment resources in Terraform state. The agent output includes its ID and version; the environment output supplies the environment ID needed when starting a session.

## Step 9: Understand how to use the agent

Terraform provisions the agent definition and environment. It does not itself run a conversation or start an agent session.

Use the supported Claude Managed Agents SDK or `ant` CLI workflow to start a session, passing the agent ID and environment ID where required. Follow the [Managed Agents documentation](https://platform.claude.com/docs/en/managed-agents/overview) for session creation and runtime interaction.

The conceptual flow is:

1. Terraform creates or updates the agent and environment.
2. The agent version is published.
3. Your application or CLI starts a session using the agent and environment identifiers.
4. The runtime executes the configured tools in the managed environment.
5. Your application handles the response and session lifecycle.

## Step 10: Experiment with a controlled change

Change the agent description or system instructions. Run:

```bash
terraform plan
terraform apply
```

Observe that changes to the agent definition publish a new version according to the provider's current behaviour. Record the version output after applying.

## Step 11: Clean up safely

The official quickstart notes that environment and agent deletion cannot be undone unless deletion protection is first disabled and applied separately.

Before deleting:

1. Check whether any active sessions or applications depend on the agent/environment.
2. Review the provider's current deletion protection documentation.
3. If protection is enabled, set `deletion_protection = false` on the affected resource and apply that change separately.
4. Review the destroy plan, then run `terraform destroy` only when you are certain.

Do not use this cleanup procedure against shared or production resources.

## Hands-on extension exercises

1. Create a second environment with a different name and compare its configuration.
2. Add a skill using the currently supported `anthropic_beta_skill` resource; review the resource schema first.
3. Explore vaults and vault credentials, using write-only secret arguments where supported.
4. Create separate development and staging configurations with different state and permissions.
5. Add a code review gate that requires an approved Terraform plan before applying agent changes.

## Lab checklist

- [ ] Created an isolated environment.
- [ ] Defined a Managed Agent with model and instructions.
- [ ] Validated the Terraform configuration.
- [ ] Reviewed and applied the plan.
- [ ] Captured agent ID, version, and environment ID.
- [ ] Understood that Terraform provisions the definition, while an SDK/CLI starts sessions.
- [ ] Reviewed deletion protection before cleanup.

## Next

Learn [CI/CD authentication, workload identity federation, and state security](../ci-cd-security/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
