---
title: "Platform Engineering and Internal Developer Platforms"
description: "Understand platform engineering, developer experience, IDPs, Golden Paths and platform team responsibilities."
---

# Platform Engineering and Internal Developer Platforms

[← Back to Fundamentals](../index.md)

---


## Platform engineering

Platform engineering is the discipline of designing, building and operating shared capabilities that help application teams deliver software safely and efficiently. The platform team treats developers as customers and the platform as a product.

## IDP, portal and platform tools

- **Internal Developer Platform (IDP):** The integrated capabilities developers consume: workflows, environments, infrastructure interfaces, security controls and operational visibility.
- **Developer portal:** The user-facing entry point. Backstage, Port and Compass are examples.
- **Platform services:** APIs and automation behind the portal, such as Terraform pipelines, Kubernetes, secrets, CI/CD and observability.

## Golden Paths

A Golden Path is a supported and repeatable route for a common task. For example, creating a Go API with a standard repository, CI workflow, security checks, deployment manifests, catalog metadata and documentation.

Golden Paths should be opinionated but not unnecessarily restrictive. Provide a supported default and a documented escape hatch for valid exceptions.

## How teams work together

The platform team owns shared capabilities, reliability and roadmap. Application teams own their application code and consume the platform. Security and SRE teams collaborate on controls, threat models and operational readiness.

## Measure developer experience

Useful measures include onboarding time, time to first successful deployment, self-service completion rate, workflow failure rate, lead time for changes and developer satisfaction. Do not use portal page views as the only success metric.

!!! tip
    Start with one repeated developer pain point, solve it end-to-end, measure the improvement, then expand.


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
