---
title: "Backstage Software Catalog"
description: "Learn how the Software Catalog represents services, APIs, resources, systems, teams and ownership."
---

# Backstage Software Catalog

[← Back to Backstage](../index.md)

---


The Software Catalog creates a searchable map of the software an organisation builds and operates.

## Common entity kinds

- **Component:** A service, website, library, job or other software unit.
- **API:** An interface exposed or consumed by software.
- **Resource:** An infrastructure resource associated with software.
- **System:** A collection of components and resources.
- **Domain:** A broad business or technical area.
- **Group and User:** Teams and people represented in the catalog.

## Entity descriptor example

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: orders-api
  description: Order management API
  annotations:
    github.com/project-slug: YOUR_ORG/orders-api
spec:
  type: service
  lifecycle: experimental
  owner: group:default/commerce-team
```

Entity references connect components to owners, systems and APIs. Use stable names and namespaces. Define naming conventions before importing a large number of repositories.

## Data quality

Decide who owns descriptors, which metadata is mandatory, how stale entities are detected and how team ownership changes are reflected. Prefer reliable discovery integrations over manual portal edits.

Official reference: [Software Catalog](https://backstage.io/docs/features/software-catalog/).

Continue to [Register a component](register-component/index.md).


---

## 🧠 Quick Quiz

<quiz>
1. Which command creates a Backstage application?
   - [x] npx @backstage/create-app@latest
   - [ ] kubectl create backstage
   - [ ] npm init portal
2. Which file commonly describes a catalog entity?
   - [x] catalog-info.yaml
   - [ ] Dockerfile
   - [ ] package.json
3. Where should production credentials be stored?
   - [ ] Committed YAML
   - [x] Protected runtime secrets or a secret manager
   - [ ] Catalog annotations
</quiz>

---

### 📝 Want More Practice?

Try the [Backstage 20-question practice quiz](../../quiz/index.md).

{% include-markdown ".partials/subscribe-guides.md" %}
