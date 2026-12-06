---
title: "JFrog Terraform Providers: CI/CD, OIDC, and Private Terraform Registry"
description: "Integrate JFrog Terraform providers into CI/CD, authenticate using short-lived credentials, and publish Terraform modules and providers to Artifactory."
---

# JFrog Terraform Providers: CI/CD, OIDC, and Private Terraform Registry

← [JFrog Terraform Providers Overview](../index.md)

JFrog is useful in two different parts of a Terraform workflow:

1. **Terraform providers manage JFrog itself** — repositories, projects, permissions, policies, and platform configuration.
2. **Artifactory stores Terraform artifacts** — private Terraform modules and providers, remote registry caching, and remote state backends.

These are related but different workflows. This guide explains both.

## 1. Use JFrog in a CI/CD pipeline

A typical pipeline:

```mermaid
flowchart TD
  A["Developer commits Terraform"] --> B["CI pipeline"]
  B --> C["terraform fmt / validate"]
  C --> D["terraform plan"]
  D --> E{"Approval"}
  E -- Approved --> F["terraform apply"]
  E -- Rejected --> G["Revise pull request"]
  F --> H["JFrog Platform APIs"]
  H --> I["Repositories / projects / policies"]
```

The CI identity should have only the JFrog permissions required for the resources in that pipeline. Separate read/plan access from apply permissions where your workflow and provider behaviour allow it.

## 2. Authenticate with scoped tokens

The JFrog providers support access-token authentication through provider configuration and environment variables. The Artifactory provider commonly reads `JFROG_URL` and `JFROG_ACCESS_TOKEN`; other providers can expose provider-specific URL and token variables.

For CI:

- Use a scoped, short-lived token where supported.
- Do not place tokens in HCL, `.tfvars`, source control, or command-line arguments.
- Store CI secrets in an approved secret manager.
- Rotate credentials and audit their usage.
- Keep plan/apply identities and permissions appropriately separated.

## 3. Workload identity federation with HCP Terraform

JFrog Platform provider documentation describes an OIDC integration with HCP Terraform. In this pattern:

1. Configure HCP Terraform as an OIDC identity provider in JFrog.
2. Define an audience and identity mapping/claims that restrict which workspace can authenticate.
3. Configure the HCP Terraform workspace to request a workload identity token for that audience.
4. Configure the JFrog Platform provider with the OIDC provider name.
5. The provider exchanges the workload identity token for a short-lived JFrog access token.

Illustrative provider configuration:

```hcl
terraform {
  required_providers {
    platform = {
      source  = "jfrog/platform"
      version = "~> 2.2"
    }
  }
}

provider "platform" {
  url                = "https://your-company.jfrog.io"
  oidc_provider_name = "terraform-cloud"
}
```

The HCP Terraform workspace must be configured with the matching audience and workload identity settings. Do not set a static `access_token` when using the documented OIDC exchange flow. Follow the current JFrog Platform provider authentication guide for all setup steps.

This is an HCP Terraform-specific documented flow. Do not assume the same environment variables or setup automatically apply to GitHub Actions or another CI platform.

## 4. Use Artifactory as a Terraform registry

Artifactory supports Terraform repositories for storing private modules and providers, proxying/caching remote sources, and aggregating repositories through virtual repositories.

A common design:

- Local Terraform repository: store internal modules/providers.
- Remote Terraform repository: proxy an upstream module/provider registry or supported source.
- Virtual Terraform repository: provide a single endpoint that aggregates local and remote sources.

See [JFrog's Terraform/OpenTofu repository guide](https://docs.jfrog.com/artifactory/docs/terraform-opentofu-and-terraform-backend-repositories) for repository setup and supported endpoint formats.

## 5. Publish modules and providers with JFrog CLI

JFrog CLI supports Terraform module/provider publishing through `jf terraform`. The documented workflow is:

1. Configure a JFrog server with `jf config add`.
2. Create a local Terraform repository in Artifactory.
3. Run `jf terraform-config` in the module/project directory.
4. Use `jf terraform` to package and publish the Terraform module/provider artifacts and collect build information where configured.

Important distinction: JFrog documents that `jf terraform` packages and publishes Terraform artifacts; it does **not** wrap `terraform init` or `terraform plan`, and it does not require the Terraform CLI binary for the publishing operation itself.

Follow the [JFrog CLI Terraform publishing guide](https://docs.jfrog.com/artifactory/docs/jf-terraform) for exact commands and repository setup.

## 6. Remote state considerations

Artifactory can store Terraform modules and providers. Do not assume that a Terraform package repository is automatically a supported remote state backend. Configure state storage using a Terraform backend that explicitly supports your chosen backend service and follow its locking, encryption, and access-control requirements.

Treat state and saved plans as sensitive. They can include resource attributes, credentials, and other configuration values.

## 7. Production checklist

- [ ] Provider sources and versions are pinned.
- [ ] `.terraform.lock.hcl` is committed.
- [ ] JFrog token scopes match the managed resources.
- [ ] OIDC trust is restricted by issuer, audience, and identity claims where supported.
- [ ] CI plan and apply permissions are controlled.
- [ ] Terraform state backend is secure and supports the required locking behaviour.
- [ ] Artifactory local/remote/virtual repository roles are clear.
- [ ] Module publishing is separated from Terraform execution.
- [ ] Xray policy changes are tested before enforcement.
- [ ] Provider, Artifactory, Project, and Xray compatibility is reviewed before upgrades.

## Capstone: Secure internal Terraform module registry

Build a complete non-production workflow:

1. Create a local Terraform repository in Artifactory.
2. Configure a remote or virtual Terraform repository for approved upstream modules.
3. Publish a reusable internal module using JFrog CLI.
4. Consume that module from a separate Terraform project.
5. Use a scoped CI identity or supported OIDC federation.
6. Enable Xray policy coverage for the relevant repositories if licensed.
7. Document module versioning, promotion, access, and state backend boundaries.

## Further learning

- [JFrog HashiCorp Integrations](https://docs.jfrog.com/integrations/docs/hashicorp-integrations)
- [Artifactory Terraform repositories](https://docs.jfrog.com/artifactory/docs/terraform-opentofu-and-terraform-backend-repositories)
- [Publish Terraform modules with JFrog CLI](https://docs.jfrog.com/artifactory/docs/jf-terraform)
- [JFrog Platform provider authentication](https://registry.terraform.io/providers/jfrog/platform/latest/docs)
- [Artifactory provider Registry](https://registry.terraform.io/providers/jfrog/artifactory/latest/docs)
- [Xray provider Registry](https://registry.terraform.io/providers/jfrog/xray/latest/docs)

---

{% include-markdown ".partials/subscribe.md" %}
