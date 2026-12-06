---
title: "GitHub Terraform Provider: Actions Secrets, Variables, and Secure Automation"
description: "Manage GitHub Actions repository configuration with Terraform and secure provider authentication, state, and CI/CD workflows."
---

# GitHub Terraform Provider: Actions Secrets, Variables, and Secure Automation

← [GitHub Terraform Provider Overview](../index.md)

The GitHub Terraform provider can manage selected GitHub Actions configuration, including repository secrets and variables. This is useful for standardising repository setup, but secret management needs special care because Terraform state may retain secret values.

## 1. Configure a repository variable

A repository variable is non-secret configuration that workflows can read. For example, use a variable for a deployment environment or non-sensitive feature flag.

```hcl
resource "github_actions_variable" "deployment_environment" {
  repository    = github_repository.demo.name
  variable_name = "DEPLOYMENT_ENVIRONMENT"
  value         = "staging"
}
```

Confirm the exact resource schema and scope options in the Registry. Organisation and environment-scoped variables have different resource types and permission requirements.

## 2. Understand Actions secrets and Terraform state

The provider documents `github_actions_secret` for repository-level secrets. The resource accepts secret values and encrypts them for GitHub.

Important: the provider marks the `value` attribute as sensitive, but this does **not** guarantee the plaintext is absent from Terraform state. A sensitive marker mainly controls normal CLI display.

Safer approaches:

- Avoid placing plaintext secret values directly in HCL.
- Retrieve secret material from an approved secret manager at runtime.
- Review the provider's encrypted-value options and public-key workflow for the pinned version.
- Restrict backend access, state downloads, saved plans, logs, and CI artifacts.
- Consider whether the secret should be managed in GitHub at all or injected by an external secret-management system.

Do not use real production credentials in this learning lab.

## 3. Authentication choices

The provider supports several authentication approaches. Common options include:

1. A GitHub token supplied through `GITHUB_TOKEN`.
2. GitHub App installation authentication using App ID, installation ID, and private key material.
3. GitHub CLI authentication in supported local workflows.

For production automation, a GitHub App is usually preferable to a personal access token because its installation and permissions can be scoped to selected repositories. Follow the current provider authentication documentation for the exact configuration.

Example provider configuration for GitHub App environment variables:

```hcl
provider "github" {
  owner = var.github_owner
  app_auth {}
}
```

The provider reads the corresponding `GITHUB_APP_ID`, `GITHUB_APP_INSTALLATION_ID`, and `GITHUB_APP_PEM_FILE` environment variables when configured for environment-based App authentication.

## 4. Example GitHub Actions workflow for Terraform

A typical repository-governance pipeline can:

1. Run on pull requests that change Terraform files.
2. Install a pinned Terraform CLI version.
3. Run `terraform fmt -check` and `terraform validate`.
4. Generate a plan using a restricted identity.
5. Require review and protected-environment approval before apply.
6. Apply only from a trusted branch.

Illustrative workflow skeleton:

```yaml
name: Terraform GitHub Governance

on:
  pull_request:
    paths:
      - "terraform/github/**"
  push:
    branches: [main]
    paths:
      - "terraform/github/**"

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.10.5"
      - run: terraform fmt -check -recursive
      - run: terraform init -backend=false
      - run: terraform validate
```

This is a validation-only skeleton. It intentionally does not include credentials, backend configuration, or an apply job. Pin third-party Actions to reviewed full commit SHAs in production, and add a separate protected deployment workflow.

## 5. GitHub Actions OIDC versus provider authentication

Do not confuse two identity flows:

- **Terraform authenticating to GitHub:** the GitHub provider needs credentials that let it manage GitHub resources. Use a GitHub App installation or a suitably scoped token.
- **GitHub Actions authenticating to another platform:** the workflow can request an OIDC token and exchange it with a cloud or SaaS platform that trusts GitHub's issuer and claims.

OIDC does not automatically replace the GitHub provider's credentials. Configure each trust relationship independently.

## 6. State and pipeline security checklist

- [ ] Provider version is pinned and lock file is committed.
- [ ] GitHub App/token permissions are least privilege.
- [ ] Private key and token values are not committed.
- [ ] Remote state is encrypted, locked, backed up, and access-controlled.
- [ ] Saved plans and logs are treated as sensitive.
- [ ] Pull requests cannot access privileged apply credentials.
- [ ] Apply runs only from a protected branch/environment.
- [ ] Third-party workflow actions are pinned and reviewed.
- [ ] Destructive repository changes require explicit review.

## Next

Explore [real-world repository automation projects](../use-cases/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
