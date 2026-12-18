---
title: "Backstage and Platform Engineering"
description: "A practical learning path for Backstage, internal developer portals, golden paths and enterprise platform engineering."
---

# Backstage and Platform Engineering

[← Back to Home](../index.md)

---


Welcome to the DevOpsPilot Backstage course. This curriculum takes you from the fundamentals of developer portals to a working Internal Developer Platform (IDP) design using Backstage, GitHub, Terraform, Kubernetes, Argo CD and observability.

## What you will learn

- Why platform engineering and developer experience matter.
- What Backstage is, how it works and where it fits.
- How to install and configure Backstage locally.
- How to model teams, services, APIs and ownership in the Software Catalog.
- How to create Scaffolder templates and Golden Paths.
- How to publish documentation with TechDocs.
- How to integrate CI/CD, Kubernetes and infrastructure automation.
- How to secure and operate a production portal.

## Learning path

1. [Fundamentals](fundamentals/index.md)
2. [Setup and configuration](setup/index.md)
3. [Software Catalog](catalog/index.md)
4. [Scaffolder and Golden Paths](scaffolder/index.md)
5. [TechDocs](techdocs/index.md)
6. [Integrations](integrations/index.md)
7. [Security and best practices](security/index.md)
8. [Capstone project](projects/capstone/index.md)

## Reference architecture


```mermaid
graph TD
    A["Developer"] --> B["Backstage portal"]
    B --> C["Platform automation"]
    C --> D["Cloud and Kubernetes"]
    D --> E["Runtime visibility"]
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
    class D pods
    class E storage
```


## Prerequisites

You should know Git, GitHub, Linux, Docker, Kubernetes basics, CI/CD and infrastructure as code. TypeScript/Node.js is useful for custom plugin development but is not required for the initial portal tutorials.

!!! tip "Safe learning environment"
    Use a disposable local environment or dedicated development account. Do not connect the tutorial portal to production cloud accounts or production credentials.


---

## 🧠 Quick Quiz

<quiz>
1. What is Backstage?
   - [ ] A Kubernetes distribution
   - [x] An open-source developer portal framework
   - [ ] A cloud provider

2. What does the Software Catalog primarily provide?
   - [x] Discoverability, metadata and ownership for software
   - [ ] Container scheduling
   - [ ] Infrastructure provisioning

3. Should production credentials be committed to configuration files?
   - [ ] Yes
   - [x] No, use protected runtime secrets
</quiz>

---

### 📝 Want More Practice?

Try the [Backstage 20-question practice quiz](../quiz/index.md).

{% include-markdown ".partials/subscribe-guides.md" %}
