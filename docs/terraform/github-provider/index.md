---
title: "GitHub Terraform Provider: Manage Repositories and Governance as Code"
description: "Learn the GitHub Terraform provider, its resources, use cases, authentication, and beginner-friendly hands-on tutorials."
---

# GitHub Terraform Provider: Manage GitHub as Code

The **GitHub Terraform provider** allows platform and DevOps teams to manage GitHub repositories and organisation settings using Terraform. You can create repositories, configure teams and access, enforce branch protection, define repository rulesets, and manage selected GitHub Actions settings.

Official provider: [integrations/github on Terraform Registry](https://registry.terraform.io/providers/integrations/github/latest/docs) · [Provider source](https://github.com/integrations/terraform-provider-github).

!!! info "Provider source and version"
    This learning path uses the Registry source address `integrations/github`. The current Registry version at the time this guide was researched is 6.13.0. Review the Registry before starting and pin a version you have tested. The provider is community-supported; GitHub Support does not provide support for this integration.

## 1. What can you manage?

| Area | Example resources | Use |
|---|---|---|
| Repositories | `github_repository`, `github_repository_webhook` | Standardise repository creation and settings |
| Teams and access | `github_team`, `github_team_repository`, `github_membership` | Manage team structure and repository permissions |
| Branch governance | `github_branch_protection`, `github_repository_ruleset` | Require reviews, status checks, and protected branches |
| Actions configuration | `github_actions_secret`, `github_actions_variable`, environment resources | Configure selected workflow settings |
| Organisation settings | Organisation-level resources and data sources | Manage supported organisation policies |
| Repository metadata | Topics, deploy keys, webhooks, collaborators | Standardise integrations and metadata |

Check the Registry documentation for the exact resources and arguments supported by your pinned provider version.

## 2. Practical use cases

### Use case 1: Create standard repositories

Create new private or public repositories with consistent descriptions, topics, issue tracking, wiki, and merge settings.

### Use case 2: Enforce branch governance

Apply the same branch protection or repository ruleset across repositories. Require pull requests, approvals, status checks, and prevent accidental deletion or force pushes.

### Use case 3: Manage teams and access

Create teams for platform, application, and security groups, then grant the minimum repository permission required by each team.

### Use case 4: Configure GitHub Actions

Manage repository variables and selected Actions secrets using Terraform. Treat state as sensitive: marking a value `sensitive` hides normal CLI output but does not automatically remove it from state.

### Use case 5: Bootstrap repositories for new projects

Create a repository, apply team permissions, configure default branch governance, and attach webhooks or other supported integrations from one reviewed Terraform change.

### Use case 6: Manage GitHub Enterprise Server

The provider can work with GitHub.com and supported GitHub Enterprise Server installations. Configure the appropriate API base URL for Enterprise Server and validate resource support for your version.

## 3. What this provider does not do

- It does not provision cloud infrastructure such as AWS VPCs, Azure VNets, or GKE clusters.
- It does not replace Git itself or automatically write application source code.
- It does not execute GitHub Actions workflows; it manages supported GitHub-side configuration.
- It does not make every GitHub API endpoint available as a Terraform resource.

Use cloud providers for infrastructure, and use the GitHub provider for supported GitHub resources. A single Terraform configuration can use multiple providers.

## 4. How Terraform manages GitHub

```mermaid
flowchart TD
  A["Terraform HCL"] --> B["terraform init"]
  B --> C["GitHub provider"]
  C --> D["terraform plan"]
  D --> E{"Review approved?"}
  E -- No --> F["Update configuration"]
  F --> D
  E -- Yes --> G["terraform apply"]
  G --> H["GitHub REST / GraphQL APIs"]
  H --> I["Repositories / teams / rulesets"]
  I --> J["Terraform state"]
```

## 5. Beginner learning path

1. [Install and configure the provider](getting-started/index.md) — create a GitHub repository using Terraform.
2. [Repository governance and team access](repository-governance/index.md) — configure rulesets and repository permissions.
3. [GitHub Actions and security](actions-security/index.md) — manage Actions configuration and secure Terraform automation.
4. [Real-world use cases](use-cases/index.md) — practise a reusable repository bootstrap module.

## 6. Production checklist

- Pin a reviewed provider version and commit `.terraform.lock.hcl`.
- Use a fine-grained token or GitHub App installation with minimum required permissions.
- Keep credentials outside Terraform source files.
- Protect state and saved plan files; they can contain sensitive values.
- Use pull requests and reviewed plans for changes to organisation governance.
- Import existing repositories before managing them; do not accidentally recreate or destroy production repositories.
- Understand GitHub plan/apply API rate limits and provider behaviour.

## Official references

- [Terraform Registry: integrations/github](https://registry.terraform.io/providers/integrations/github/latest/docs)
- [Provider source and examples](https://github.com/integrations/terraform-provider-github)
- [GitHub REST API](https://docs.github.com/en/rest)
- [GitHub Apps documentation](https://docs.github.com/en/apps)

---

{% include-markdown ".partials/subscribe.md" %}
