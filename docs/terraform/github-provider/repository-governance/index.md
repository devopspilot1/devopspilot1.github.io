---
title: "GitHub Terraform Provider: Team Access, Branch Protection, and Rulesets"
description: "Manage GitHub teams, repository permissions, branch protection, and repository rulesets using Terraform."
---

# GitHub Terraform Provider: Team Access, Branch Protection, and Rulesets

← [GitHub Terraform Provider Overview](../index.md)

A repository is only the first step. Platform teams also need consistent access controls and branch governance. This tutorial demonstrates how to define a team, grant repository access, and protect the default branch with a repository ruleset.

## 1. Understand the resources

| Requirement | Terraform resource |
|---|---|
| Create an organisation team | `github_team` |
| Grant a team repository access | `github_team_repository` |
| Protect a branch | `github_branch_protection` |
| Apply repository rules | `github_repository_ruleset` |
| Read existing users or teams | Relevant GitHub data sources |

Resource arguments can change between provider versions. Confirm the schema in the Registry for the version pinned in your configuration.

## 2. Create a team

Add the following to a test organisation configuration:

```hcl
resource "github_team" "platform" {
  name        = "platform-engineering"
  description = "Platform engineering team managed by Terraform"
  privacy     = "closed"
}
```

Team creation requires organisation-level permissions. A personal GitHub account cannot create an organisation team.

## 3. Grant the team access to a repository

Assuming `github_repository.demo` is defined in the same Terraform configuration:

```hcl
resource "github_team_repository" "platform_repo" {
  team_id    = github_team.platform.id
  repository = github_repository.demo.name
  permission = "maintain"
}
```

Use the lowest permission that supports the team's responsibilities. Common repository permissions include pull, triage, push, maintain, and admin; confirm the accepted values in the provider documentation.

## 4. Protect the default branch with a ruleset

A repository ruleset provides a centrally reviewable way to define branch rules. The following example targets all branches in the repository and enables core protections.

```hcl
resource "github_repository_ruleset" "main_protection" {
  name        = "default-branch-governance"
  repository  = github_repository.demo.name
  target      = "branch"
  enforcement = "active"

  conditions {
    ref_name {
      include = ["~ALL"]
      exclude = []
    }
  }

  rules {
    creation                = true
    update                  = true
    deletion                = true
    required_linear_history = true

    pull_request {
      required_approving_review_count = 1
      dismiss_stale_reviews_on_push   = true
      require_code_owner_review       = true
    }
  }
}
```

This is a starting point, not a universal policy. Check the exact nested schema for your provider version and the GitHub plan/organisation features available to you. For a narrower policy, target a specific branch pattern rather than `~ALL`.

## 5. Alternative: branch protection resource

The provider also documents `github_branch_protection` for branch protection rules. It can configure required approvals, code-owner reviews, status checks, restrictions, and related branch settings.

Choose either the ruleset approach or branch-protection resources based on your organisation's governance model. Avoid managing overlapping policies through multiple Terraform resources unless you understand how GitHub evaluates them.

## 6. Apply safely

Run:

```bash
terraform fmt -recursive
terraform validate
terraform plan -out=governance.tfplan
```

Review the plan for:

- Correct organisation and repository.
- Team identity and access permission.
- Branch or tag scope.
- Required approvals and status-check names.
- Bypass actors and enforcement mode.

Then apply only after review:

```bash
terraform apply governance.tfplan
```

## 7. Avoid access lockouts

Before enforcing organisation-wide rules:

- Keep at least one tested administrative recovery path.
- Confirm required status-check context names match actual workflow checks.
- Check whether administrators and automation apps are subject to the rules.
- Configure bypass actors narrowly and document why they exist.
- Test the policy on a non-production repository first.

## Hands-on exercises

1. Create a second team called `developers`.
2. Give the team `push` access to the demo repository.
3. Change the ruleset to require two approvals.
4. Add the required CI status check after verifying its exact name in GitHub.
5. Test a direct push and a pull request to confirm the rules behave as expected.

## Next

Learn how to manage [GitHub Actions settings and secure Terraform automation](../actions-security/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
