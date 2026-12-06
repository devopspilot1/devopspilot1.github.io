---
title: "JFrog Terraform Providers: Repositories, Projects, and Permissions"
description: "Manage Artifactory local and remote repositories, JFrog Projects, and access permissions using Terraform."
---

# JFrog Terraform Providers: Repositories, Projects, and Permissions

← [JFrog Terraform Providers Overview](../index.md)

Artifactory stores and distributes packages and container images. JFrog Projects provide a way to organise resources and access for teams. The Terraform provider family lets you manage supported parts of this configuration as code.

## 1. Understand repository types

| Type | Purpose | Example |
|---|---|---|
| Local | Store packages produced by your organisation | `docker-local`, `maven-release-local` |
| Remote | Proxy and cache an external registry | Maven Central, npm, PyPI |
| Virtual | Aggregate local and remote repositories behind one endpoint | `maven-all` |
| Federated | Share repository content across supported JFrog instances | Multi-site package distribution |

Choose the repository type based on how packages enter and leave your organisation. A virtual repository is an access endpoint; it does not itself store a second copy of every package.

## 2. Create repositories using Artifactory resources

The provider has package-specific resource types. The official quick-start uses a local PyPI repository:

```hcl
resource "artifactory_local_pypi_repository" "python_local" {
  key         = "python-local"
  description = "Internal Python packages"
}
```

The Xray provider's official sample also demonstrates a local Docker v2 repository:

```hcl
resource "artifactory_local_docker_v2_repository" "docker_local" {
  key             = "docker-local"
  description     = "Internal Docker images"
  tag_retention   = 3
  max_unique_tags = 5
  xray_index      = true
}
```

Resource fields differ by package type. Consult the Artifactory Registry documentation for the exact resource you need, such as Maven, Docker, npm, PyPI, Helm, or generic repositories.

## 3. Create a JFrog Project

The separate Project provider manages supported project-level entities. A basic project resource follows the official provider example:

```hcl
terraform {
  required_providers {
    project = {
      source  = "jfrog/project"
      version = "~> 1.9"
    }
  }
}

provider "project" {
  # Use PROJECT_URL and PROJECT_ACCESS_TOKEN environment variables
}

resource "project" "payments" {
  key          = "payments"
  display_name = "Payments"
  description  = "Repositories and artifacts for the payments team"

  admin_privileges {
    manage_members   = true
    manage_resources = true
    index_resources  = true
  }
}
```

Check the current Project provider version and resource schema. The example is a starting point; project administrator privileges should be limited to the people responsible for that project.

## 4. Manage project membership and repository assignment

The Project provider supports project membership, groups, custom roles, repository assignment, and permissions. Use these capabilities to:

- Give project administrators control only over their project.
- Assign developer and release teams the access they need.
- Associate the relevant local, remote, virtual, or federated repositories.
- Apply storage limits and project configuration where supported.

Review the exact resource documentation for each membership and permission resource before adding it to production.

## 5. Combine multiple providers

A root module can declare Artifactory and Project providers together:

```hcl
terraform {
  required_providers {
    artifactory = {
      source  = "jfrog/artifactory"
      version = "~> 12.11"
    }
    project = {
      source  = "jfrog/project"
      version = "~> 1.9"
    }
  }
}

provider "artifactory" {}
provider "project" {}

resource "artifactory_local_pypi_repository" "payments" {
  key         = "payments-pypi-local"
  description = "Payments Python packages"
}
```

This illustrates provider declarations and the repository resource. Add the project resource and repository assignment only after confirming the exact Project provider schema and your account's permissions.

## 6. Apply and review

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=platform.tfplan
terraform apply platform.tfplan
```

Review the plan for repository keys, project identifiers, membership, and permission changes. Avoid changing existing repository keys without understanding their effect on build pipelines and consumers.

## Hands-on exercises

1. Create a local Docker repository and enable Xray indexing if your plan supports it.
2. Create a remote Maven repository for Maven Central.
3. Create a virtual Maven repository that aggregates your local and remote repositories.
4. Create a Project for a sample application team.
5. Assign only the repositories and permissions needed by that team.

## Next

Learn to manage [JFrog Xray security and license policies](../xray-security/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
