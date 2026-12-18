---
title: "Install and Run Backstage Locally"
description: "Create a Backstage application using the official scaffolder and run it on your workstation."
---

# Install and Run Backstage Locally

[← Back to Setup](../index.md)

---


## Step 1 — Check prerequisites

The current official guide recommends Node.js 24 or 26. The Backstage v1.57 release notes specify Node.js 24.15.0+ or 26.13.0+ for newly scaffolded apps. Re-check the [official prerequisites](https://backstage.io/docs/getting-started/create-an-app/) before installing because supported versions change.

A practical baseline is 6 GB available memory, 20 GB free disk, Git, Docker, build tools and ports 3000 and 7007 available.

```bash
[labuser@container ~]$ node --version
v24.15.0
[labuser@container ~]$ corepack enable
[labuser@container ~]$ yarn set version 4.4.1
[labuser@container ~]$ yarn --version
4.4.1
```

The version output is illustrative; use a currently supported version.

## Step 2 — Generate the application

```bash
[labuser@container ~]$ npx @backstage/create-app@latest
? Enter a name for the app [required] devopspilot-portal
```

The generator creates the project structure, installs dependencies and performs initial type checking.

## Step 3 — Start Backstage

```bash
[labuser@container ~]$ cd devopspilot-portal
[labuser@container ~/devopspilot-portal]$ yarn start
[0] Frontend compiled successfully
[1] Backend listening on port 7007
```

Open [http://localhost:3000](http://localhost:3000). The frontend uses port 3000 and the backend normally uses port 7007.

## Step 4 — Inspect the generated project

- `app-config.yaml`: application configuration.
- `catalog-info.yaml`: initial catalog metadata.
- `packages/app`: frontend application.
- `packages/backend`: backend application and plugins.
- `package.json` and `yarn.lock`: workspace dependencies.

## Troubleshooting

Check Node and Yarn compatibility first, confirm ports are free, and inspect the complete dependency error before changing lockfiles. Avoid copying old plugin setup instructions without checking compatibility with your app version.

Official guide: [Create a Backstage app](https://backstage.io/docs/getting-started/create-an-app/).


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
