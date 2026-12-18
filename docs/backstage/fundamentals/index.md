---
title: "Backstage Fundamentals"
description: "Learn the foundations of Backstage, platform engineering, developer experience and internal developer platforms."
---

# Backstage Fundamentals

[← Back to Backstage](../index.md)

---


This module establishes the concepts and architecture before you start installing software.

## Chapters

- [What is Backstage?](what-is-backstage/index.md)
- [Platform Engineering and IDPs](platform-engineering/index.md)

## Important distinction

Platform engineering is the discipline. An IDP is the integrated set of self-service capabilities developers consume. Backstage is a framework for building the portal experience and connecting those capabilities. The portal alone is not the platform.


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
