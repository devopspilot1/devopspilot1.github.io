---
title: "Anthropic Terraform Provider: CI/CD, OIDC Federation, and State Security"
description: "Secure the Anthropic Terraform provider in CI/CD using workload identity federation, service accounts, provider pinning, remote state, and safe operations."
---

# Anthropic Terraform Provider: CI/CD, OIDC Federation, and State Security

← [Anthropic Terraform Provider Overview](../index.md)

Once Terraform is managing Claude Platform resources, the next challenge is operating it safely across a team. This guide covers provider pinning, state protection, and the official provider's workload identity federation pattern.

## 1. Pin the provider version

The official provider is beta. Pin a reviewed version in your Terraform configuration:

```hcl
terraform {
  required_providers {
    anthropic = {
      source  = "anthropics/anthropic"
      version = "~> 0.1.0"
    }
  }
}
```

Run `terraform init` and commit `.terraform.lock.hcl`. Upgrade deliberately after reviewing the changelog and testing the new release.

The exact current version is published in the [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest).

## 2. Prefer workload identity federation over stored API keys

For supported CI systems, the official provider supports workload identity federation. A CI job obtains an OIDC token; Anthropic validates the token's issuer and claims against a configured federation rule and grants the mapped service account the configured scope.

```mermaid
sequenceDiagram
  participant CI as GitHub Actions
  participant OIDC as GitHub OIDC
  participant A as Anthropic Federation
  participant TF as Terraform Provider
  CI->>OIDC: Request short-lived identity token
  OIDC-->>CI: OIDC JWT
  CI->>A: Exchange token for Anthropic identity
  A->>A: Validate issuer and rule claims
  A-->>TF: Federated credentials
  TF->>A: Plan / apply Claude resources
```

The provider repository includes an organisation-level example that creates a workspace, service account, workspace binding, GitHub issuer, and federation rule.

## 3. Understand the GitHub Actions federation example

The following is a simplified excerpt based on the official provider example. It illustrates the key resources; consult the full upstream example and current authentication guide for all required workflow configuration.

```hcl
resource "anthropic_service_account" "ci" {
  name        = "platform-deploy"
  description = "CI identity for managing Claude resources."
}

resource "anthropic_workspace_service_account" "ci" {
  workspace_id       = anthropic_workspace.research.id
  service_account_id = anthropic_service_account.ci.id
  workspace_role     = "workspace_developer"
}

resource "anthropic_federation_issuer" "github" {
  name       = "github-actions"
  issuer_url = "https://token.actions.githubusercontent.com"
}

resource "anthropic_federation_rule" "deploy" {
  name      = "platform-deploy-main"
  issuer_id = anthropic_federation_issuer.github.id

  match = {
    audience = "https://api.anthropic.com"
    claims = {
      repository_id       = var.github_repository_id
      repository_owner_id = var.github_repository_owner_id
      ref                 = "refs/heads/main"
      event_name          = "push"
    }
  }

  oauth_scope = "workspace:developer"

  target = {
    service_account = {
      service_account_id = anthropic_service_account.ci.id
    }
  }

  workspace_id = anthropic_workspace.research.id
}
```

Important points:

- Use immutable repository and owner IDs in claims, not only repository names.
- Restrict the branch and event type that can obtain the identity.
- Avoid granting organisation-wide privileges to a routine deployment workflow.
- Keep the OIDC audience aligned with Anthropic's current documentation.
- Protect the workflow file and the target branch with review and branch protection.
- Do not allow untrusted pull-request code to run a privileged Terraform apply.

The official source example includes additional comments about event claim checks and safe service-account replacement. Read it before adapting this excerpt: [federated CI example](https://github.com/anthropics/terraform-provider-anthropic/blob/main/examples/organization/federated-ci/main.tf).

## 4. Separate plan and apply permissions

A practical pipeline separates:

1. Pull request validation: `terraform fmt -check`, `terraform init -lockfile=readonly`, `terraform validate`, and a plan using appropriately restricted credentials.
2. Review: publish a sanitised plan summary and require approval.
3. Apply: run only from a protected branch/environment with the required identity.
4. Audit: retain run metadata and link the applied commit to the change record.

Do not assume that a plan is always harmless. Provider reads and data sources still execute with the identity's permissions, and plan output can expose sensitive configuration.

## 5. Protect Terraform state and plans

Terraform state and plan files may contain sensitive values, including agent system prompts, tool schemas, memory content, skill files, MCP server URLs, and other configuration attributes.

Use:

- A remote backend with encryption at rest and in transit.
- Strict IAM/RBAC access to state and saved plans.
- State locking and versioning/backups.
- Separate state per environment and administrative boundary.
- Short-lived CI credentials and audit logs.
- Restricted artifact retention for plans and state exports.

Never commit `.tfstate`, saved `.tfplan` files, or credentials to Git. A `sensitive = true` marker hides values in normal CLI output but does not automatically remove them from state.

## 6. Handle write-only secrets correctly

Some resource arguments end in `_wo) and are designed as write-only secrets that are not stored in state. Terraform 1.11 or later is required for Terraform write-only arguments.

However, a saved plan can still contain a secret if it was passed through an ordinary variable or literal. Use ephemeral variables and the provider's documented write-only argument patterns where supported. Do not place secret values in ordinary outputs or logs.

## 7. Be careful with MCP server URLs

The official provider documentation warns that state can contain MCP server URLs for agents read by the provider. Avoid embedding tokens in URLs. Put credentials in supported vault credentials and follow the platform's current recommendations.

## 8. Use deletion protection and import deliberately

- Some resources are protected against accidental deletion or replacement.
- To destroy or replace a protected resource, the provider documentation requires setting `deletion_protection = false` and applying that change separately before the destructive operation.
- Import existing resources only after understanding their current configuration and the provider's import format.
- Use `moved` blocks when refactoring Terraform addresses and `removed` blocks with `lifecycle { destroy = false }` when ceasing management without deleting a remote resource, as appropriate.

See [provider operations](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/operations) and [provider behaviour](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior).

## 9. Operational checklist

- [ ] Official provider source and pinned version.
- [ ] Lock file committed.
- [ ] OIDC federation or narrowly scoped credentials.
- [ ] CI rules restrict branch, repository, owner, and event.
- [ ] Plan and apply permissions separated.
- [ ] Remote state encrypted, locked, backed up, and access-controlled.
- [ ] Plans, state, prompts, tool schemas, and skill files treated as sensitive.
- [ ] No tokens embedded in MCP URLs or source files.
- [ ] Deletion protection and import procedures documented.

## Next

Explore [real-world use cases and practice projects](../use-cases/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
