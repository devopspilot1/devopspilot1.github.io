---
title: "Integrate Kubernetes, Terraform and Argo CD"
description: "Design a portal that connects catalog services to Kubernetes visibility, Terraform provisioning and Argo CD GitOps delivery."
---

# Integrate Kubernetes, Terraform and Argo CD

[← Back to Backstage](../index.md)

---


## Responsibilities by tool

- Backstage: developer entry point, catalog and workflow experience.
- Terraform: declarative infrastructure provisioning.
- GitHub Actions: CI, tests, image build and policy checks.
- Argo CD: GitOps deployment and reconciliation.
- Kubernetes: runtime orchestration.
- Prometheus/Grafana: metrics and dashboards.

## Kubernetes visibility

The Backstage Kubernetes plugin associates catalog components with Kubernetes workloads using annotations and configured cluster access. Configure read-only access wherever possible. Do not give the portal cluster-admin credentials simply to display workload status.

## Terraform provisioning

A Scaffolder workflow can trigger a controlled pipeline that opens a pull request containing Terraform changes. CI runs formatting, validation, security checks and a plan. Human approval and protected credentials govern apply. Avoid unrestricted Terraform apply directly from a user-editable template.

## Argo CD delivery

Backstage can link catalog entities to Argo CD applications and surface deployment status through a supported plugin. Keep Git as the desired-state source of truth and let Argo CD reconcile clusters.

## End-to-end flow

```mermaid
graph TD
    A["Developer request"] --> B["Backstage template"]
    B --> C["Terraform pull request"]
    C --> D["CI checks and approval"]
    D --> E["Argo CD and Kubernetes"]
    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef gateway  fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef pods     fill:#ffedd5,stroke:#fdba74,color:#7c2d12
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef external fill:#f1f5f9,stroke:#94a3b8,color:#1e293b
    class A client
    class B gateway
    class C route
    class D service
    class E pods
```

## Verification checklist

Confirm catalog ownership, least-privilege cluster access, Terraform plan review, protected apply, Argo CD sync status, workload health and audit records.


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
