---
title: "Register a Component in Backstage"
description: "Add catalog-info.yaml to a repository and register the component with correct ownership and metadata."
---

# Register a Component in Backstage

[← Back to Catalog](../index.md)

---


## Step 1 — Add catalog-info.yaml

Create this file in the root of a sample service repository:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: hello-platform-api
  description: Sample API for the platform engineering course
  annotations:
    github.com/project-slug: YOUR_ORG/hello-platform-api
spec:
  type: service
  lifecycle: experimental
  owner: group:default/platform-team
```

Replace the organisation, repository and owner with values that exist in your Backstage catalog.

## Step 2 — Commit and push

```bash
[labuser@container ~]$ git add catalog-info.yaml
[labuser@container ~]$ git commit -m "Add Backstage catalog descriptor"
[labuser@container ~]$ git push
```

## Step 3 — Register the descriptor

In Backstage, open the catalog and choose the option to register an existing component. Supply the repository or descriptor URL supported by your configured Git provider.

## Step 4 — Verify

Confirm the entity appears with the expected name, type, lifecycle, owner and repository link. Make sure the Group entity referenced by `spec.owner` exists.

## Step 5 — Scale the pattern

For enterprise adoption, use approved discovery providers or Scaffolder workflows. Establish a process for stale records, ownership changes and descriptor reviews.

!!! tip
    A smaller catalog with accurate owners is more useful than a large catalog full of stale or unowned entities.


---

## 🧠 Quick Quiz

<quiz>
1. Which command creates a Backstage application?
   - [X] npx @backstage/create-app@latest
   - [ ] kubectl create backstage
   - [ ] npm init portal
2. Which file commonly describes a catalog entity?
   - [X] catalog-info.yaml
   - [ ] Dockerfile
   - [ ] package.json
3. Where should production credentials be stored?
   - [ ] Committed YAML
   - [X] Protected runtime secrets or a secret manager
   - [ ] Catalog annotations
</quiz>

---

### 📝 Want More Practice?

Try the [Backstage 20-question practice quiz](../../quiz/index.md).

{% include-markdown ".partials/subscribe-guides.md" %}
