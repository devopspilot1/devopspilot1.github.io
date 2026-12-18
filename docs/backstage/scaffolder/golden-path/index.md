---
title: "Build a Backstage Golden Path Template"
description: "Design a service template that generates a repository, CI workflow, catalog metadata and documentation."
---

# Build a Backstage Golden Path Template

[← Back to Backstage](../index.md)

---


## Goal

Create a standard Go or Node.js service repository with source code, tests, Dockerfile, GitHub Actions workflow, README, catalog descriptor and TechDocs skeleton.

## Step 1 — Define inputs

Collect only what the platform needs: service name, description, owning team and runtime. Validate names with a pattern such as `^[a-z0-9-]+$`. Restrict owner choices to known teams.

## Step 2 — Create a skeleton

```text
skeleton/
├── catalog-info.yaml
├── README.md
├── Dockerfile
├── .github/workflows/ci.yaml
├── docs/index.md
└── src/
```

Use template variables for names and descriptions. Never generate credentials into source files.

## Step 3 — Define the template

This illustrates the template structure. Add publishing and registration steps only after configuring the Git provider and reviewing the action permissions.

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: go-service
  title: Create a Go service
  description: Standard Go service starter
spec:
  owner: group:default/platform-team
  type: service
  parameters:
    - title: Service details
      required:
        - name
      properties:
        name:
          title: Service name
          type: string
          pattern: '^[a-z0-9-]+$'
  steps:
    - id: fetch
      name: Generate source
      action: fetch:template
      input:
        url: ./skeleton
        values:
          name: ${{ parameters.name }}
```

## Step 4 — Add governance

Restrict repository destinations, require an approved owner, include security scanning, configure branch protection and use a narrowly scoped GitHub App identity. Keep cloud provisioning in a separate reviewed IaC pipeline.

## Step 5 — Test the complete journey

Create a test repository, inspect generated files, run CI, verify catalog registration and test invalid inputs and failure paths. Ask a developer unfamiliar with the template to complete it without assistance.

!!! important
    A template is not production-ready merely because it creates a repository. The full path from source creation to deployment and operational ownership must work.


---

## 🧠 Quick Quiz

<quiz>
1. What is a Golden Path?
   - [X] A supported repeatable workflow for a common developer task
   - [ ] A Kubernetes node pool
   - [ ] A cloud provider
2. Where should service documentation be maintained?
   - [X] Alongside the service source where practical
   - [ ] Only in a secret store
   - [ ] In Terraform state
3. What is the safest approach for infrastructure changes?
   - [ ] Unrestricted apply from a portal form
   - [X] Reviewed IaC changes with least-privilege automation
   - [ ] Shared administrator credentials
</quiz>

---

### 📝 Want More Practice?

Try the [Backstage 20-question practice quiz](../../quiz/index.md).

{% include-markdown ".partials/subscribe-guides.md" %}
