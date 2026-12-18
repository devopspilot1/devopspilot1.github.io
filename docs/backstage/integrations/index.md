---
title: "Backstage Integrations"
description: "Connect Backstage to GitHub, CI/CD, Kubernetes, infrastructure provisioning and observability tools."
---

# Backstage Integrations

[← Back to Backstage](../index.md)

---


Backstage is most valuable when it joins up existing tools rather than replacing them.

| System | Responsibility |
|---|---|
| Backstage | Portal, catalog and developer workflow |
| GitHub | Source repositories and pull requests |
| GitHub Actions | Build, test and policy checks |
| Terraform | Infrastructure as code |
| Argo CD | GitOps delivery |
| Kubernetes | Runtime orchestration |
| Prometheus/Grafana | Metrics and dashboards |

## Integration principles

Keep each system authoritative for its own data. Use stable catalog identifiers to link repositories, workflows, clusters, dashboards and docs. Start with read-only integrations and add write actions only when a clear workflow requires them.

See the [official plugin configuration guide](https://backstage.io/docs/getting-started/configure-app-with-plugins/).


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
