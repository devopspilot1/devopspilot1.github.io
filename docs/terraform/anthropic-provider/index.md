---
title: "Anthropic Terraform Provider: Manage Claude Platform as Code"
description: "Beginner-friendly guide to the official Anthropic Terraform provider, its use cases, resources, setup, and hands-on learning path."
---

# Anthropic Terraform Provider: Manage Claude Platform as Code

The **Anthropic Terraform provider** lets platform and DevOps teams manage selected Claude Platform organisation resources and Claude Managed Agents resources using Terraform. Instead of creating these resources manually in the Claude Console, you define the desired configuration in HCL, review it with `terraform plan`, and apply it through a controlled workflow.

Official provider: [anthropics/anthropic on GitHub](https://github.com/anthropics/terraform-provider-anthropic) · [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) · [Anthropic Terraform documentation](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform).

!!! warning "Public beta"
    As of December 6, 2026, Anthropic publishes this provider as a **public beta**. Resource types, arguments, and behaviour may change and may require configuration updates. Review the current provider release notes and terms before using it in production. Pin the provider version and commit `.terraform.lock.hcl`.

## 1. What does the provider manage?

The official provider source address is:

```hcl
source = "anthropics/anthropic"
```

It manages resources in two broad areas:

| Area | Examples | Why it matters |
|---|---|---|
| Organisation and workspace administration | Workspaces, service accounts, workspace membership, RBAC groups, compliance settings | Standardise team boundaries and access |
| Identity and federation | Federation issuers and rules, service-account bindings | Give automation controlled access without long-lived API keys |
| Claude Managed Agents | Agents, environments, skills, vaults and vault credentials | Provision agent definitions and their execution dependencies |
| Agent connectivity | MCP tunnels and tunnel certificates | Manage supported connectivity resources |
| Additional beta/platform resources | Spend limits, memory stores, telemetry destinations, deployments and platform-specific resources | Automate supported operational configuration |

The exact availability and maturity of a resource depend on the current provider version and platform. Consult the [Terraform Registry resource reference](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) before building around a particular resource.

## 2. What are the real-world use cases?

### Use case 1: Standardise Claude workspaces for teams

Create a workspace for each application team or business unit, and manage workspace membership through code. This helps make access changes reviewable and repeatable.

### Use case 2: Provision AI agents consistently

Define an agent's model, system instructions, tools, and environment in Terraform. Promote reviewed changes through development, staging, and production workspaces using separate variables and state.

### Use case 3: Create isolated agent execution environments

Manage the cloud environment in which agent tools execute. Configure supported networking restrictions and package-manager access rather than leaving the environment's access implicit.

### Use case 4: Manage skills and vault-backed credentials

Version agent skills as code and manage supported vault and credential resources. Keep secret values out of ordinary Terraform state wherever write-only arguments are available.

### Use case 5: Secure CI/CD access with workload identity federation

Connect a supported CI identity provider to an Anthropic federation issuer and rule. A GitHub Actions or HCP Terraform run can authenticate using short-lived OIDC identity rather than a stored long-lived API key, when configured according to Anthropic's federation guide.

### Use case 6: Apply consistent governance

Use code review and Terraform plans to review changes to workspace membership, service accounts, agent definitions, and supported governance settings.

## 3. What this provider does not do

It is important to understand the boundary:

- It does not replace the AWS, Azure, or Google Cloud Terraform providers.
- It does not provision your Kubernetes clusters, VMs, VPCs, or application infrastructure.
- It is not a Terraform wrapper for every Claude API inference request.
- It does not automatically make an application AI-enabled; your application still needs to call the relevant Claude API or Managed Agents interface.
- It only manages resources exposed by the selected provider version and supported Claude Platform/API surface.

For example, use the AWS provider to create an EKS cluster, and use the Anthropic provider to manage supported Claude Platform resources. A single Terraform root module can use both providers if the architecture and credentials are designed safely.

## 4. How the workflow fits together

```mermaid
flowchart TD
  A["Terraform HCL"] --> B["terraform init"]
  B --> C["Anthropic provider plugin"]
  C --> D["terraform plan"]
  D --> E{"Review approved?"}
  E -- No --> F["Update configuration"]
  F --> D
  E -- Yes --> G["terraform apply"]
  G --> H["Claude Platform API"]
  H --> I["Workspace / identity / agent resources"]
  I --> J["Terraform state"]
```

Terraform state is important: it records resource identities and attributes. Protect it like sensitive infrastructure data.

## 5. Beginner learning path

Follow these pages in order:

1. [Prerequisites and first workspace](getting-started/index.md) — install tools, authenticate, configure the provider, and create a workspace.
2. [Managed Agents hands-on](managed-agents/index.md) — create an environment and agent, inspect outputs, and clean up safely.
3. [CI/CD authentication and operations](ci-cd-security/index.md) — learn OIDC federation, state protection, version pinning, and safe team workflows.
4. [Use cases and project exercises](use-cases/index.md) — practise organisation, agent, and platform automation patterns.

## 6. Before using it in production

- Confirm that the provider is still beta and check the latest compatibility requirements.
- Use only the official `anthropics/anthropic` provider source.
- Pin a reviewed version and commit the lock file.
- Use least-privilege identities and workload identity federation where supported.
- Use a remote encrypted backend with access controls, locking, backups, and audit logs.
- Review plan output and protect state and saved plan files.
- Understand deletion protection and resource replacement behaviour before applying changes.

## Official references

- [Anthropic Terraform provider documentation](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform)
- [Authentication](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/authentication)
- [Provider operations](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/operations)
- [Provider behaviour and credentials](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior)
- [Official provider source and examples](https://github.com/anthropics/terraform-provider-anthropic)

---

{% include-markdown ".partials/subscribe.md" %}
