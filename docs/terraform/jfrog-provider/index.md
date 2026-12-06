---
title: "JFrog Terraform Providers: Manage Artifactory, Projects, Xray, and Platform"
description: "Understand the JFrog Terraform provider ecosystem and learn to manage Artifactory repositories, projects, permissions, Xray policies, and platform configuration."
---

# JFrog Terraform Providers: Manage JFrog Cloud as Code

JFrog publishes a **set of Terraform providers** for managing different parts of the JFrog Platform. They allow DevOps and platform teams to manage Artifactory repositories, projects, permissions, Xray policies and watches, and supported platform configuration using HCL.

Official documentation: [JFrog HashiCorp Integrations](https://docs.jfrog.com/integrations/docs/hashicorp-integrations).

!!! important "JFrog is a provider family, not one provider"
    JFrog's Terraform integrations are split into separate providers. The main providers covered here are `jfrog/artifactory`, `jfrog/project`, `jfrog/xray`, and `jfrog/platform`. Install only the providers required by your use case and check their individual compatibility and licensing requirements.

## 1. Understand the provider family

| Provider source | What it manages | Typical examples |
|---|---|---|
| `jfrog/artifactory` | Artifactory configuration | Local, remote, virtual, and federated repositories; users, groups, permissions, webhooks |
| `jfrog/project` | JFrog Projects | Project creation, members, roles, repository assignment, storage limits |
| `jfrog/xray` | Xray security and license governance | Security policies, license policies, watches, ignore rules |
| `jfrog/platform` | Platform-level configuration | Users, groups, global roles, permissions, authentication providers, OIDC, workers |

The resources available depend on the provider release, JFrog product version, and subscription. Confirm the Registry resource reference before using a specific resource.

## 2. Real-world use cases

### Use case 1: Standardise artifact repositories

Create local repositories for Docker, Maven, npm, PyPI, Helm, and other supported package types. Configure naming, retention, and repository settings consistently.

### Use case 2: Proxy external package registries

Create remote repositories that proxy public registries such as Maven Central, npm, PyPI, or Docker Hub. Use virtual repositories to provide developers with a single endpoint that combines local and remote repositories.

### Use case 3: Manage projects and team access

Create a JFrog Project for each application or business unit. Assign members, roles, repositories, and permissions using code.

### Use case 4: Enforce software supply-chain policies

Manage Xray security and license policies, then attach watches to the repositories or resources that need scanning and enforcement.

### Use case 5: Manage JFrog platform access

Use the Platform provider for supported users, groups, global roles, permissions, and OIDC integration configuration.

### Use case 6: Publish and consume Terraform modules

Use Artifactory Terraform repositories as a private registry for Terraform providers and modules. Artifactory can also proxy remote registries and aggregate repositories using a virtual repository.

## 3. How the providers fit together

```mermaid
flowchart TD
  A["Terraform configuration"] --> B["Artifactory provider"]
  A --> C["Project provider"]
  A --> D["Xray provider"]
  A --> E["Platform provider"]
  B --> F["Repositories and artifacts"]
  C --> G["Projects and project access"]
  D --> H["Security / license policies and watches"]
  E --> I["Users / groups / roles / OIDC"]
  F --> J["JFrog Platform"]
  G --> J
  H --> J
  I --> J
```

A single root module can declare multiple JFrog providers. Keep each provider's credentials, endpoint, permissions, and lifecycle requirements clear.

## 4. Important prerequisites and licensing

JFrog's HashiCorp integration documentation describes Pro or Enterprise licensing and administrative privileges for several provider capabilities. Xray resources also require an available Xray service. Exact prerequisites vary by provider and resource.

Before starting:

- Confirm your JFrog Cloud subscription includes the APIs and features you intend to manage.
- Identify the correct JFrog Cloud URL for your tenant.
- Obtain a scoped access token with the required permissions.
- Confirm whether the task requires Platform Admin or a narrower role.
- Check provider and Artifactory/Xray compatibility.

Do not assume every provider resource is available on every JFrog plan.

## 5. Beginner learning path

1. [Set up authentication and your first repository](getting-started/index.md).
2. [Manage repositories, projects, and permissions](repositories-projects/index.md).
3. [Manage Xray security and license policies](xray-security/index.md).
4. [Use JFrog in CI/CD and Terraform registry workflows](ci-cd-registry/index.md).

## 6. What these providers do not do

- They do not provision your AWS, Azure, or GCP infrastructure.
- They do not replace JFrog CLI for uploading and downloading artifacts during application builds.
- They do not automatically scan every artifact unless repository indexing, policies, watches, and the relevant Xray features are configured.
- They do not remove the need to design repository naming, permissions, retention, and promotion workflows.

Use Terraform to manage supported JFrog configuration; use JFrog CLI and build tools to publish, resolve, and promote artifacts in delivery pipelines.

## Official references

- [JFrog HashiCorp Integrations](https://docs.jfrog.com/integrations/docs/hashicorp-integrations)
- [Artifactory provider Registry](https://registry.terraform.io/providers/jfrog/artifactory/latest/docs)
- [Project provider Registry](https://registry.terraform.io/providers/jfrog/project/latest/docs)
- [Xray provider Registry](https://registry.terraform.io/providers/jfrog/xray/latest/docs)
- [Platform provider Registry](https://registry.terraform.io/providers/jfrog/platform/latest/docs)
- [Terraform repositories in Artifactory](https://docs.jfrog.com/artifactory/docs/terraform-opentofu-and-terraform-backend-repositories)

---

{% include-markdown ".partials/subscribe.md" %}
