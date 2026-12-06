---
title: "JFrog Artifactory Tutorial Series | DevopsPilot"
description: "Comprehensive JFrog Artifactory tutorials covering repositories, CI/CD integration, AI/ML artifact management, certifications, and the JFrog Academy — all on JFrog SaaS."
---

# JFrog Artifactory

← [Back to Home](../index.md)

---

JFrog Artifactory is the world's leading **universal artifact repository manager**, trusted by thousands of organizations to manage, secure, and distribute software artifacts across the entire software supply chain.

```mermaid
graph TD
    Registry[Public Registries] --> Artifactory[JFrog Artifactory]
    Artifactory <--> Xray[JFrog Xray]
    Artifactory --> CI[CI/CD Pipelines]
    Artifactory --> Dev[Developers]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef gateway  fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef external fill:#f1f5f9,stroke:#94a3b8,color:#1e293b

    class Dev,CI client
    class Artifactory gateway
    class Xray service
    class Registry external
```

This tutorial series covers everything from creating your first repository on **JFrog SaaS** to advanced topics like ML model storage, build promotion, and certification preparation.

---

## 🚀 What You'll Learn

- How to manage **Local, Remote, and Virtual repositories** for every package type
- How to integrate JFrog with **CI/CD pipelines** (Jenkins, GitHub Actions)
- How to use **JFrog CLI** to automate artifact operations
- How to secure your software supply chain with **JFrog Xray and Curation**
- How to manage **AI/ML models and packages** as first-class artifacts
- How to prepare for **JFrog Associate Certifications**

---

## 📚 Sections

### [Tutorials](./tutorials/index.md)
Step-by-step tutorials from getting started on JFrog SaaS to advanced artifact management workflows.

| Tutorial | Description |
|---|---|
| [What is JFrog Artifactory?](./tutorials/what-is-jfrog/index.md) | Overview of the JFrog Platform and SaaS offering |
| [Key Concepts](./tutorials/key-concepts/index.md) | Local, Remote, and Virtual repositories explained |
| [Getting Started with JFrog SaaS](./tutorials/getting-started-saas/index.md) | Sign up, navigate the UI, create your first repo |
| [Maven Repositories](./tutorials/maven-repositories/index.md) | Local, Remote, Virtual Maven repos with examples |
| [Docker Repositories](./tutorials/docker-repositories/index.md) | Push/pull Docker images via JFrog SaaS |
| [npm Repositories](./tutorials/npm-repositories/index.md) | npm package management with Artifactory |
| [PyPI Repositories](./tutorials/pypi-repositories/index.md) | Python package management with Artifactory |
| [Helm Repositories](./tutorials/helm-repositories/index.md) | Store and distribute Helm charts |
| [Gradle Repositories](./tutorials/gradle-repositories/index.md) | Gradle build integration |
| [Terraform Repositories](./tutorials/terraform-repositories/index.md) | Terraform provider and module management |
| [Generic Repositories](./tutorials/generic-repositories/index.md) | Store any binary artifact |
| [JFrog CLI Basics](./tutorials/jfrog-cli/index.md) | Automate artifact operations from the command line |
| [Permissions & Users](./tutorials/permissions-users/index.md) | Access control, groups, and permission targets |
| [Build Info & Promotion](./tutorials/build-info-promotion/index.md) | Publish build metadata and promote across environments |

---

### Terraform Provider Management (Infrastructure as Code)

Manage JFrog Cloud configuration using Terraform: Artifactory repositories, JFrog Projects, access permissions, Xray policies, and CI/CD identity.

Start here: [JFrog Terraform Providers — beginner-to-advanced hands-on tutorials](../terraform/jfrog-provider/index.md).

This learning path complements the JFrog UI and CLI tutorials. It focuses on managing JFrog configuration declaratively, while the existing [Terraform Repositories tutorial](./tutorials/terraform-repositories/index.md) explains how to store and consume Terraform modules and providers in Artifactory.

---

### [AI & ML](./ai-ml/index.md)
JFrog as the backbone for your MLOps pipeline — store, version, secure, and distribute AI/ML models and packages.

| Tutorial | Description |
|---|---|
| [ML Model Repositories](./ai-ml/ml-model-repositories/index.md) | Store GGUF, ONNX, safetensors as versioned artifacts |
| [MLOps Pipeline with JFrog](./ai-ml/mlops-pipeline/index.md) | Integrate JFrog into your training-to-deployment pipeline |
| [AI/ML Security with Xray](./ai-ml/ai-security/index.md) | Scan and block vulnerable AI packages |
| [Curating AI/ML Packages](./ai-ml/curation-ai-packages/index.md) | Approve/block AI library versions organization-wide |

---

### [Certifications](./certifications/index.md)
Validate your JFrog expertise with official Associate-level certifications from JFrog Academy.

| Certification | Exam Format | Price |
|---|---|---|
| [Associate Artifactory](./certifications/associate-artifactory/index.md) | 48 MCQ + Hands-on Lab | $200 |
| [Associate HA & DR](./certifications/associate-ha-dr/index.md) | 30 MCQ | Free |
| [Associate Security](./certifications/associate-security/index.md) | 50 MCQ + Hands-on Lab | $200 |

---

### [JFrog Academy](./academy/index.md)
The official online learning platform from JFrog. Discover free courses, learning paths, and certification tracks.

---

{% include-markdown "../.partials/subscribe-guides.md" %}
