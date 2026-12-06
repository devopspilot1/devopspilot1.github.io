---
title: "Centralised CBOM Dashboard for Multiple Repositories and Applications"
description: "Design a central CBOM inventory to collect, store, analyse, and compare cryptographic assets across repositories and applications for PQC migration planning."
---

# Centralised CBOM Dashboard for Multiple Repositories and Applications

← [Back to SSL](../index.md)

---

## Overview

A CBOM generated in an individual repository provides visibility into that application's cryptographic usage. A centralised view combines reports from many repositories and applications so platform, security, and application teams can understand the organisation's overall cryptographic footprint.

This guide describes an architecture and setup approach. It separates the CBOM generation pipeline from the central collection and dashboard layers. The dashboard can use the CBOMkit service and viewer, or an organisation's own platform that ingests CycloneDX CBOM documents.

## Goals of a central inventory

A useful central view should answer:

- Which repositories and applications have a recent CBOM?
- Which cryptographic algorithms and libraries are in use?
- Which systems still depend on algorithms that need PQC migration assessment?
- Which applications have missing, stale, or failed scans?
- Which teams own the affected repositories and services?
- What changed between the current report and the previous report?
- Which applications are prioritised for migration, and what is their remediation status?

A central dashboard is not a substitute for source ownership, architecture records, risk assessment, or production runtime discovery.

## Reference architecture

```mermaid
graph TD
    A["Repository A CI"] --> D["CBOM generation"]
    B["Repository B CI"] --> E["CBOM generation"]
    C["Repository N CI"] --> F["CBOM generation"]
    D --> G["Central ingestion API"]
    E --> G
    F --> G
    G --> H["Validation and metadata enrichment"]
    H --> I["CBOM storage / database"]
    I --> J["Viewer and analytics dashboard"]
    J --> K["Security and platform teams"]
    J --> L["Application owners"]
    J --> M["PQC migration backlog"]
```

## Component responsibilities

| Layer | Responsibility |
|---|---|
| Repository pipelines | Build and scan each application and produce a CBOM |
| Transport | Securely publish the report to a central endpoint or approved storage |
| Ingestion | Authenticate the producer, validate payload size and schema, and accept the report |
| Metadata enrichment | Attach repository, application, team, commit, branch, environment, and scan provenance |
| Storage | Retain current and historical reports with access controls |
| Analysis | Parse cryptographic components, relationships, and policy findings |
| Dashboard | Show inventory coverage, trends, risk categories, ownership, and drill-down |
| Workflow integration | Create issues or tickets for findings and track remediation |

## Option A: Use the CBOMkit service and viewer

The CBOMkit project provides a CBOM generation toolset, a viewer experience (CBOMkit-coeus), compliance checks, and a database/API for collecting reports. Review the current deployment instructions in the [CBOMkit repository](https://github.com/cbomkit/cbomkit).

A typical setup is:

1. Deploy the CBOMkit service using the supported deployment method in its documentation.
2. Configure its database and access controls according to the current deployment guide.
3. Generate CBOM reports from each repository with SonarQube integration or CBOMkit-action.
4. Publish the reports through the supported ingestion interface.
5. Use the viewer to explore cryptographic assets and run the available compliance checks.
6. Configure user access, retention, backups, and monitoring for the central service.

The viewer and service capabilities can evolve. Confirm current API routes, authentication, deployment requirements, and compatibility from the upstream project's current documentation rather than relying on hard-coded endpoints in an old tutorial.

## Option B: Build an organisation-specific dashboard

For a custom platform, the ingestion service should accept a CycloneDX CBOM document and persist both the original report and a normalised searchable representation.

### Suggested report metadata

Store the following alongside each report:

| Field | Example | Why it matters |
|---|---|---|
| `organisation_id` | `org-001` | Tenant or business boundary |
| `application_id` | `payments-api` | Stable application identity |
| `repository_url` | Repository URL | Traceability to source |
| `branch` | `main` | Identifies scanned branch |
| `commit_sha` | Full commit SHA | Reproducible source revision |
| `team_owner` | `payments-platform` | Remediation ownership |
| `environment` | `production` | Scope/context of the application |
| `scanner_name` | `cbomkit-action` | Scanner provenance |
| `scanner_version` | Pinned release | Reproducibility |
| `schema_version` | CycloneDX version | Parser compatibility |
| `scan_status` | `success` / `failed` | Coverage and freshness |
| `scanned_at` | UTC timestamp | Recency and audit trail |

Treat application identity as a controlled mapping rather than relying only on repository names, which may change.

### Suggested dashboard views

**1. Portfolio overview**

- Total registered applications and repositories.
- Number and percentage with a successful recent scan.
- Number of stale reports and failed scans.
- Cryptographic component counts by algorithm family and asset type.
- Applications requiring PQC migration assessment.

**2. Cryptographic inventory**

- Algorithm, key type, protocol, library, and certificate summaries.
- Source component and dependency relationships.
- Repository, application, file/location, and scanner provenance.
- Ability to drill down to the source report.

**3. Migration prioritisation**

- Classical public-key algorithms requiring assessment.
- Data sensitivity and confidentiality lifetime.
- Internet exposure and system criticality.
- Vendor/product readiness and upgrade lead time.
- Named application owner, target date, and remediation status.

**4. Scan coverage and history**

- Last successful scan per repository/application.
- Reports generated per day or release.
- New and removed cryptographic assets.
- Scanner/schema versions and failed uploads.
- Policy exceptions with approval and expiry.

## Suggested ingestion lifecycle

1. A repository pipeline builds and scans a specific commit.
2. The pipeline uploads the CBOM and trusted provenance metadata over an authenticated channel.
3. The ingestion API validates the payload size, JSON structure, CycloneDX schema, and required metadata.
4. The service stores the immutable original report and normalises searchable component data.
5. The analytics layer evaluates approved policies and calculates coverage indicators.
6. The dashboard displays the report with links back to the source repository, commit, workflow run, and owner.
7. A finding creates or updates a remediation ticket; subsequent reports show whether the issue remains.

## Security and governance

!!! important
    CBOM reports can reveal details about internal cryptographic implementations. Protect the central inventory as security-sensitive engineering data.

- Authenticate each repository or pipeline producer; use short-lived credentials or workload identity where possible.
- Enforce authorisation by organisation, application, and team.
- Validate schema and payload size; reject malformed or unsupported reports.
- Store original reports immutably with provenance and an auditable history.
- Encrypt data in transit and at rest and back up the inventory.
- Do not ingest private key material, secret values, access tokens, or raw credentials.
- Define retention, deletion, access review, and incident-response policies.
- Track exceptions with an owner, reason, approval, and expiry date.

## Rollout plan

| Phase | Deliverable |
|---|---|
| 1. Pilot | Select a few representative repositories and validate scanner coverage |
| 2. Standardise | Create a reusable workflow, naming convention, metadata contract, and report retention policy |
| 3. Centralise | Deploy the CBOMkit service or an approved ingestion and storage platform |
| 4. Expand | Onboard repositories in waves and monitor scan coverage |
| 5. Prioritise | Map cryptographic assets to application owners, data criticality, and PQC migration plans |
| 6. Govern | Add policy checks, exception handling, periodic reviews, and audit reporting |

## What success looks like

A useful central CBOM programme is measured by coverage and action, not simply by the number of JSON files collected. Track the proportion of production applications with a recent successful scan, the percentage of findings with an owner, the age of unresolved high-priority migration items, and the time taken to onboard a new repository.

## Quick Quiz - Central CBOM Dashboard

<quiz>
Why centralise CBOM reports from multiple repositories?
- [x] To create portfolio-wide visibility, compare reports, and coordinate migration
- [ ] To store private keys in one place
- [ ] To avoid scanning application repositories
- [ ] To replace all application ownership metadata

Central collection enables cross-application analysis while each repository remains responsible for generating an accurate report.
</quiz>

<quiz>
Which identifier is most useful for tracing a CBOM back to the exact source revision?
- [ ] Repository display name only
- [x] Commit SHA
- [ ] Dashboard title
- [ ] User's browser session ID

The commit SHA identifies the source revision that was scanned.
</quiz>

<quiz>
Should a central CBOM dashboard be treated as proof that production runtime cryptography has been fully discovered?
- [ ] Yes, every source scan covers runtime infrastructure automatically
- [x] No, source and image scans have scope limitations and should be supplemented with runtime/infrastructure discovery
- [ ] Yes, if the dashboard shows a green status
- [ ] No, because CBOM data cannot be analysed

A dashboard is only as complete as the reports and discovery methods feeding it.
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
