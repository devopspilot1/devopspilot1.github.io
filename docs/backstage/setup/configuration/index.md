---
title: "Configure Backstage Safely"
description: "Understand app-config.yaml, environment configuration, GitHub integration and secure runtime secrets."
---

# Configure Backstage Safely

[← Back to Setup](../index.md)

---


## Configuration layers

- `app-config.yaml`: shared non-secret defaults.
- `app-config.local.yaml`: local developer overrides; exclude it from Git.
- Environment variables: deployment-specific values and secrets.
- Deployment configuration: probes, resource limits, networking and replicas.

Example non-secret configuration:

```yaml
app:
  title: DevOpsPilot Developer Portal
  baseUrl: http://localhost:3000
backend:
  baseUrl: http://localhost:7007
  listen:
    port: 7007
```

## Configure GitHub integration

```yaml
integrations:
  github:
    - host: github.com
      token: ${GITHUB_TOKEN}
```

Set `GITHUB_TOKEN` through your local shell or secret manager. For an organisation, evaluate GitHub App authentication and use narrowly scoped permissions. Separate read-only catalog access from repository-creation privileges when possible.

## Safe configuration practices

1. Never commit tokens, OAuth secrets, database passwords or signing keys.
2. Keep local configuration out of source control.
3. Use separate credentials for development, staging and production.
4. Validate callback URLs, base URLs and integration permissions.
5. Rotate credentials and audit privileged operations.

!!! danger "Credential handling"
    If a credential is committed or pasted into a public issue, treat it as compromised and rotate it immediately.

Reference: [Backstage configuration](https://backstage.io/docs/conf/).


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
