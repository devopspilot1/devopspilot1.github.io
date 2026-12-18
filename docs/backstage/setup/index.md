---
title: "Backstage Setup and Configuration"
description: "Prepare a local environment, install Backstage and configure a development portal safely."
---

# Backstage Setup and Configuration

[← Back to Backstage](../index.md)

---


This module creates a local Backstage application and introduces safe configuration practices.

## Tutorials

- [Local installation](local-installation/index.md)
- [Configuration and environments](configuration/index.md)

## Setup sequence

1. Install a supported Node.js release, Yarn, Git and Docker.
2. Generate an application with the official Backstage scaffolder.
3. Start frontend and backend locally.
4. Configure integrations using development-only credentials.
5. Keep local and production configuration separate.

!!! warning
    The generated standalone app is for evaluation and development. It is not a production deployment.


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
