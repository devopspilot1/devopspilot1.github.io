---
title: "Backstage Practice Quiz"
description: "Twenty questions covering Backstage, platform engineering, catalog, Scaffolder, TechDocs, integrations and security."
---

# Backstage Practice Quiz

[← Back to Backstage](../index.md)

---

<quiz>
What is Backstage?
- [ ] A Kubernetes distribution
- [x] An open-source framework for developer portals
- [ ] A cloud provider
</quiz>

<quiz>
What is platform engineering?
- [ ] Managing CI runners only
- [x] Building shared capabilities that enable software teams
- [ ] Replacing application engineering
</quiz>

<quiz>
What is an IDP?
- [x] Integrated self-service capabilities consumed by developers
- [ ] Only a portal homepage
- [ ] A public SaaS catalogue
</quiz>

<quiz>
What is a Golden Path?
- [ ] A mandatory workflow with no exceptions
- [x] A supported repeatable route for a common task
- [ ] A Kubernetes node pool
</quiz>

<quiz>
Which feature models software ownership?
- [ ] TechDocs
- [x] Software Catalog
- [ ] Argo CD
</quiz>

<quiz>
Which file commonly describes a catalog entity?
- [x] catalog-info.yaml
- [ ] Dockerfile
- [ ] package.json
</quiz>

<quiz>
Which entity kind commonly represents a microservice?
- [x] Component
- [ ] Group
- [ ] Domain
</quiz>

<quiz>
What does a Group entity represent?
- [ ] A Kubernetes namespace
- [x] A team or organisational group
- [ ] A Git branch
</quiz>

<quiz>
What is Scaffolder used for?
- [x] Executing templates that create software
- [ ] Scheduling pods
- [ ] Collecting metrics
</quiz>

<quiz>
What do template parameters do?
- [x] Collect and validate developer input
- [ ] Store production secrets
- [ ] Replace catalog entities
</quiz>

<quiz>
Which action renders template skeleton files?
- [ ] kubernetes:apply
- [x] fetch:template
- [ ] techdocs:publish
</quiz>

<quiz>
Why restrict publishing actions?
- [ ] They only change the UI
- [x] They can create repositories and trigger privileged workflows
- [ ] They disable CI
</quiz>

<quiz>
What is TechDocs?
- [ ] A container scanner
- [x] Documentation-as-code integrated with Backstage
- [ ] A Terraform provider
</quiz>

<quiz>
Where should service docs be maintained?
- [x] Alongside service source where practical
- [ ] Only in a spreadsheet
- [ ] In Kubernetes Secrets
</quiz>

<quiz>
What does the Kubernetes plugin provide?
- [x] Workload visibility associated with catalog entities
- [ ] A replacement API server
- [ ] Terraform state management
</quiz>

<quiz>
What is Terraform's role in an IDP?
- [ ] Display ownership
- [x] Provision infrastructure through IaC
- [ ] Replace the catalog
</quiz>

<quiz>
What is Argo CD responsible for?
- [ ] Building Backstage
- [x] GitOps delivery and reconciliation
- [ ] User identity
</quiz>

<quiz>
Where should production credentials be stored?
- [ ] catalog-info.yaml
- [ ] Committed app-config.yaml
- [x] Protected secret manager or runtime secret mechanism
</quiz>

<quiz>
Which metric measures a Golden Path outcome?
- [ ] Number of portal colors
- [x] Time to first successful deployment
- [ ] Number of plugins installed
</quiz>

<quiz>
What is the best starting point for IDP adoption?
- [ ] Build every feature before feedback
- [x] Solve one high-friction workflow and measure impact
- [ ] Force all teams to use every plugin
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
