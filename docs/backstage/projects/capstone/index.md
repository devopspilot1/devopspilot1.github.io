---
title: "Capstone: Build an Enterprise Internal Developer Platform"
description: "Build a production-minded Backstage IDP using GitHub, Terraform, Kubernetes, Argo CD, TechDocs and observability."
---

# Capstone: Build an Enterprise Internal Developer Platform

[← Back to Backstage](../index.md)

---


## Scenario

An organisation has multiple application teams and dozens of microservices. Teams request repositories, CI pipelines, namespaces and deployment access through tickets. Build a portal that makes the common path self-service while preserving security and operational controls.

## Target architecture

```mermaid
graph TD
    A["Developer"] --> B["Backstage portal"]
    B --> C["GitHub template and CI"]
    C --> D["Terraform PR and approval"]
    D --> E["Argo CD and Kubernetes"]
    E --> F["Metrics, logs and TechDocs"]
    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef gateway  fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef pods     fill:#ffedd5,stroke:#fdba74,color:#7c2d12
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef external fill:#f1f5f9,stroke:#94a3b8,color:#1e293b
    class A client
    class B gateway
    class C service
    class D route
    class E pods
    class F storage
```

## Phase 1 — Foundations

Deploy Backstage in a development environment. Configure authentication, database, GitHub integration and a small set of Groups and Users. Define entity naming, ownership and lifecycle conventions.

**Acceptance:** engineers can sign in; catalog entities resolve to real owners; no production credentials are used.

## Phase 2 — Catalog

Register three sample services, two teams, one system and at least one API. Add repository, documentation and dashboard links.

**Acceptance:** a developer can find each service, owner, docs and repository.

## Phase 3 — Golden Path

Create a template that collects name, description, owner and runtime. Generate source, tests, Dockerfile, README, catalog descriptor, TechDocs and GitHub Actions workflow. Publish to a test organisation and register the entity.

**Acceptance:** a developer creates a working repository without manually copying boilerplate; CI passes.

## Phase 4 — Infrastructure and delivery

Template output creates a Terraform pull request for an approved namespace or cloud resource. Run format, validate, policy and plan checks. Require review before apply. Configure Argo CD to deploy from Git and link the application to the catalog component.

**Acceptance:** no unreviewed cloud changes; Git remains the desired-state source of truth; deployment state is visible.

## Phase 5 — Runtime and documentation

Enable read-only Kubernetes visibility. Publish TechDocs with setup instructions, architecture, runbook, alerts and rollback procedures. Link dashboards and logs.

**Acceptance:** service owners can inspect workload health and find operational docs without elevated cluster access.

## Phase 6 — Production readiness

Add permission policies, audit events, backup/restore, health checks, resource limits, TLS, secret rotation, plugin upgrade tests and incident runbooks.

**Acceptance:** security review passes; restore is tested; the platform team has clear ownership and support objectives.

## Deliverables

1. Architecture diagram and ADRs.
2. Backstage configuration with secrets externalised.
3. Catalog descriptors and ownership model.
4. Scaffolder template and generated sample repository.
5. CI workflow and Terraform pull-request workflow.
6. Argo CD application and Kubernetes manifests.
7. TechDocs site and operational runbook.
8. Threat model, RBAC matrix and recovery evidence.
9. Developer experience baseline and post-project measurements.

!!! warning "Control cloud spend"
    Use local Kubernetes or a disposable development cluster. Set budgets, use short-lived resources and destroy cloud resources after testing. Never connect the learning project to production DevOpsPilot infrastructure.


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
