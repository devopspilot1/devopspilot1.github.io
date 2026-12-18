---
title: "Backstage Scaffolder and Software Templates"
description: "Use Backstage Scaffolder to create repeatable software templates and developer self-service workflows."
---

# Backstage Scaffolder and Software Templates

[← Back to Backstage](../index.md)

---


Scaffolder turns platform standards into repeatable workflows. A template collects validated input, generates files, publishes a repository and can register the resulting component.

## Template workflow

1. Developer selects a template.
2. Backstage collects and validates inputs.
3. Scaffolder renders a source skeleton.
4. A configured action publishes the repository.
5. The workflow registers catalog metadata and returns useful links.

## Template anatomy

A template descriptor includes `apiVersion`, `kind: Template`, metadata, owner, type, parameters, ordered steps and output. Templates can use actions such as `fetch:template`; publishing actions require configured Git integrations and permissions.

Continue to [Build a Golden Path](golden-path/index.md).

Reference: [Software Templates](https://backstage.io/docs/features/software-templates/).


---

## 🧠 Quick Quiz

<quiz>
1. What is a Golden Path?
   - [x] A supported repeatable workflow for a common developer task
   - [ ] A Kubernetes node pool
   - [ ] A cloud provider
2. Where should service documentation be maintained?
   - [x] Alongside the service source where practical
   - [ ] Only in a secret store
   - [ ] In Terraform state
3. What is the safest approach for infrastructure changes?
   - [ ] Unrestricted apply from a portal form
   - [x] Reviewed IaC changes with least-privilege automation
   - [ ] Shared administrator credentials
</quiz>

---

### 📝 Want More Practice?

Try the [Backstage 20-question practice quiz](../../quiz/index.md).

{% include-markdown ".partials/subscribe-guides.md" %}
