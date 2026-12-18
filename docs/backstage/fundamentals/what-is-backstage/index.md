---
title: "What is Backstage?"
description: "Understand Backstage, its importance, core features and the tools it integrates with."
---

# What is Backstage?

[← Back to Fundamentals](../index.md)

---


Backstage is an open-source framework for building an internal developer portal. It originated at Spotify and is now a CNCF project. It provides a common interface for discovering software, understanding ownership, reading documentation and launching approved workflows.

## Why it matters

In a growing engineering organisation, information is spread across GitHub, CI/CD, cloud consoles, Kubernetes, monitoring, ticketing and documentation. Developers waste time finding service owners, deployment instructions and operational context. Backstage creates a consistent entry point.

## Core features

| Feature | Purpose |
|---|---|
| Software Catalog | Discover services, APIs, resources, systems, teams and ownership |
| Software Templates / Scaffolder | Create repositories and services consistently |
| TechDocs | Publish documentation from source repositories |
| Plugins | Integrate CI/CD, Kubernetes, monitoring and other systems |

## What Backstage does not replace

Backstage is not Kubernetes, Terraform, Jenkins, GitHub Actions or Argo CD. Those systems remain responsible for their own functions. Backstage integrates them and presents a coherent developer experience.

## When is it worth adopting?

It is especially useful when many teams operate many services, onboarding is repetitive, ownership is unclear, or platform workflows are inconsistent. A small team with only a few services may be better served by simpler documentation and automation first.

References: [Backstage documentation](https://backstage.io/docs/) and [architecture overview](https://backstage.io/docs/overview/architecture-overview/).


---

## 🧠 Quick Quiz

<quiz>
1. What is Backstage?
   - [ ] A Kubernetes distribution
   - [X] An open-source developer portal framework
   - [ ] A cloud provider

2. What does the Software Catalog primarily provide?
   - [X] Discoverability, metadata and ownership for software
   - [ ] Container scheduling
   - [ ] Infrastructure provisioning

3. Should production credentials be committed to configuration files?
   - [ ] Yes
   - [X] No, use protected runtime secrets
</quiz>

---

### 📝 Want More Practice?

Try the [Backstage 20-question practice quiz](../quiz/index.md).

{% include-markdown ".partials/subscribe-guides.md" %}
