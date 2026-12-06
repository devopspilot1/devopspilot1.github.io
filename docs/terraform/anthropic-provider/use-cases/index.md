---
title: "Anthropic Terraform Provider: Real-World Use Cases and Practice Projects"
description: "Explore practical platform engineering patterns for Claude workspaces, Managed Agents, service accounts, OIDC federation, skills, vaults, and governance."
---

# Anthropic Terraform Provider: Real-World Use Cases and Practice Projects

← [Anthropic Terraform Provider Overview](../index.md)

This page turns the provider's resources into platform engineering scenarios. The provider is public beta, so check the current schema and resource availability before implementing these patterns.

## Use case 1: Workspace per team

**Problem:** Multiple engineering teams share one Anthropic organisation. Manual workspace setup and membership changes are inconsistent.

**Terraform approach:**

- Create a workspace for each team.
- Assign existing organisation users with workspace roles.
- Use variables or maps to standardise names and ownership.
- Keep each team's access and state boundary clear.

**Practice:** Extend the [first workspace lab](../getting-started/index.md) to create a second workspace for a platform team. Review the plan before applying and confirm that membership is scoped correctly.

## Use case 2: Standardised DevOps support agent

**Problem:** Teams want a consistent internal assistant for deployment runbooks and operational guidance.

**Terraform approach:**

- Define a managed environment with the required network restrictions.
- Define an agent with an approved model, system instructions, and tool configuration.
- Version the agent definition in Git.
- Promote tested changes through separate workspaces/environments.

**Practice:** Complete the [Managed Agents hands-on lab](../managed-agents/index.md), then create a second agent with a different system prompt and compare the plan.

## Use case 3: GitHub Actions without a long-lived API key

**Problem:** CI needs to update Claude resources, but storing an organisation Admin API key as a GitHub secret increases credential risk.

**Terraform approach:**

- Create a dedicated service account.
- Bind it to only the required workspace and role.
- Configure a GitHub OIDC federation issuer.
- Add a rule matching the trusted repository, owner, branch, event, and audience.
- Configure the CI job to request the OIDC token and authenticate according to Anthropic's federation guide.

**Practice:** Read the [CI/CD and federation tutorial](../ci-cd-security/index.md) and compare your rule with the [official GitHub federation example](https://github.com/anthropics/terraform-provider-anthropic/tree/main/examples/organization/federated-ci).

## Use case 4: Reusable agent modules

**Problem:** Several teams need similar agent environments with only names, model choices, and policies varying.

**Terraform approach:**

- Build a reusable module around supported environment and agent resources.
- Expose only reviewed inputs.
- Pin the provider version in the root module and declare the provider source in modules that use its resources.
- Keep separate state and permissions for each deployment boundary.

**Practice:** Refactor the environment and agent from the hands-on lab into a local module. Instantiate it twice with different names. Inspect the plan to ensure each instance has a distinct resource address.

## Use case 5: Manage skills and vault-backed credentials

**Problem:** Agent instructions and external tool credentials need controlled lifecycle management.

**Terraform approach:**

- Use the currently supported skill resource for versioned skill content.
- Use vault and vault-credential resources for supported secret integration.
- Prefer write-only secret arguments ending in `_wo) where the resource exposes them.
- Use Terraform 1.11+ for write-only arguments.
- Ensure state, plans, logs, and CI artifacts are protected.

**Practice:** Inspect the current `anthropic_beta_skill`, `anthropic_beta_vault`, and `anthropic_beta_vault_credential` resource documentation in the [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs). Do not use real production secrets in a lab.

## Use case 6: Manage Claude platform on cloud-hosted platforms

The official provider documents platform-specific configuration for Claude on AWS, Google Cloud, and Amazon Bedrock for supported Managed Agents resources. These modes have different provider arguments, authentication, and resource availability.

Do not assume that setting `platform = "aws"` means Terraform creates an AWS account, VPC, IAM role, or Bedrock model access. Those prerequisites and cloud resources are managed separately, usually with the relevant cloud provider. Follow [Anthropic's cloud platform guidance](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform) and the resource availability matrix.

## Capstone: A governed Claude agent delivery pipeline

Build a small non-production project with these stages:

1. **Foundation:** Create a workspace and a dedicated service account.
2. **Identity:** Configure a federation issuer and a rule restricted to the repository's protected main branch.
3. **Agent:** Provision a managed environment and agent with approved tools.
4. **Review:** Use pull requests to review Terraform changes and publish a plan summary.
5. **Apply:** Apply only from the protected branch/environment using federated credentials.
6. **Audit:** Retain the commit SHA, workflow run ID, provider version, and deployment outputs.
7. **Lifecycle:** Test a safe update and document deletion protection before any destroy operation.

### Capstone acceptance criteria

- [ ] Only the intended repository and branch can federate.
- [ ] CI uses a dedicated least-privilege identity.
- [ ] The agent and environment are defined as code.
- [ ] Provider version and lock file are controlled.
- [ ] State and plans are stored securely.
- [ ] Apply requires review and protected-environment approval.
- [ ] Resource ownership and cleanup are documented.

## Further learning

- [Official provider repository and examples](https://github.com/anthropics/terraform-provider-anthropic)
- [Terraform Registry: anthropics/anthropic](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs)
- [Anthropic Terraform provider guide](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform)
- [Terraform state documentation](https://developer.hashicorp.com/terraform/language/state)
- [Terraform modules documentation](https://developer.hashicorp.com/terraform/language/modules)

---

{% include-markdown ".partials/subscribe.md" %}
