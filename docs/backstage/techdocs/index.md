---
title: "Backstage TechDocs: Documentation as Code"
description: "Publish service documentation from source repositories and make it discoverable from Backstage catalog entities."
---

# Backstage TechDocs: Documentation as Code

[← Back to Backstage](../index.md)

---


TechDocs brings documentation close to the software it describes. Teams maintain Markdown in their service repositories; Backstage builds and presents the docs alongside catalog entities.

## Step 1 — Create the docs structure

```text
service-repo/
├── catalog-info.yaml
├── mkdocs.yml
└── docs/
    └── index.md
```

## Step 2 — Configure MkDocs

```yaml
site_name: Orders API
nav:
  - Home: index.md
```

Write setup instructions, architecture, API details, runbooks and support procedures in `docs/index.md`.

## Step 3 — Add the catalog annotation

```yaml
metadata:
  annotations:
    backstage.io/techdocs-ref: dir:.
```

The source reference must match the repository layout and TechDocs configuration.

## Step 4 — Choose the build and publishing model

TechDocs supports local generation or external CI generation with publishing to configured storage. For production, consider generating documentation in CI and publishing to object storage, then configuring Backstage to read the published docs. Follow the current official guide for builder, generator and publisher settings.

## Step 5 — Verify

Register the component, open its TechDocs tab, verify navigation and images, and confirm updates are published after repository changes.

Reference: [TechDocs getting started](https://backstage.io/docs/features/techdocs/getting-started/).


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
