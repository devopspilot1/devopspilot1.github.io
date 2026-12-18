---
title: "Backstage Practice Quiz"
description: "Twenty questions covering Backstage, platform engineering, catalog, Scaffolder, TechDocs, integrations and security."
---

# Backstage Practice Quiz

[← Back to Backstage](../index.md)

---

<quiz>
1. What is Backstage?
   - [ ] A Kubernetes distribution
   - [X] An open-source framework for developer portals
   - [ ] A cloud provider
2. What is platform engineering?
   - [ ] Managing CI runners only
   - [X] Building shared capabilities that enable software teams
   - [ ] Replacing application engineering
3. What is an IDP?
   - [X] Integrated self-service capabilities consumed by developers
   - [ ] Only a portal homepage
   - [ ] A public SaaS catalogue
4. What is a Golden Path?
   - [ ] A mandatory workflow with no exceptions
   - [X] A supported repeatable route for a common task
   - [ ] A Kubernetes node pool
5. Which feature models software ownership?
   - [ ] TechDocs
   - [X] Software Catalog
   - [ ] Argo CD
6. Which file commonly describes a catalog entity?
   - [X] catalog-info.yaml
   - [ ] Dockerfile
   - [ ] package.json
7. Which entity kind commonly represents a microservice?
   - [X] Component
   - [ ] Group
   - [ ] Domain
8. What does a Group entity represent?
   - [ ] A Kubernetes namespace
   - [X] A team or organisational group
   - [ ] A Git branch
9. What is Scaffolder used for?
   - [X] Executing templates that create software
   - [ ] Scheduling pods
   - [ ] Collecting metrics
10. What do template parameters do?
    - [X] Collect and validate developer input
    - [ ] Store production secrets
    - [ ] Replace catalog entities
11. Which action renders template skeleton files?
    - [ ] kubernetes:apply
    - [X] fetch:template
    - [ ] techdocs:publish
12. Why restrict publishing actions?
    - [ ] They only change the UI
    - [X] They can create repositories and trigger privileged workflows
    - [ ] They disable CI
13. What is TechDocs?
    - [ ] A container scanner
    - [X] Documentation-as-code integrated with Backstage
    - [ ] A Terraform provider
14. Where should service docs be maintained?
    - [X] Alongside service source where practical
    - [ ] Only in a spreadsheet
    - [ ] In Kubernetes Secrets
15. What does the Kubernetes plugin provide?
    - [X] Workload visibility associated with catalog entities
    - [ ] A replacement API server
    - [ ] Terraform state management
16. What is Terraform's role in an IDP?
    - [ ] Display ownership
    - [X] Provision infrastructure through IaC
    - [ ] Replace the catalog
17. What is Argo CD responsible for?
    - [ ] Building Backstage
    - [X] GitOps delivery and reconciliation
    - [ ] User identity
18. Where should production credentials be stored?
    - [ ] catalog-info.yaml
    - [ ] Committed app-config.yaml
    - [X] Protected secret manager or runtime secret mechanism
19. Which metric measures a Golden Path outcome?
    - [ ] Number of portal colors
    - [X] Time to first successful deployment
    - [ ] Number of plugins installed
20. What is the best starting point for IDP adoption?
    - [ ] Build every feature before feedback
    - [X] Solve one high-friction workflow and measure impact
    - [ ] Force all teams to use every plugin
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
