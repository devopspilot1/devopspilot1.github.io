---
title: "Generate CBOMs in CI/CD with CBOMkit and GitHub Actions"
description: "Integrate CBOMkit into GitHub Actions to scan source code, generate CycloneDX cryptographic inventories, and preserve reports as workflow artifacts."
---

# Generate CBOMs in CI/CD with CBOMkit and GitHub Actions

← [Back to SSL](../index.md)

---

## Overview

[CBOMkit-action](https://github.com/cbomkit/cbomkit-action) provides a GitHub Actions integration for generating a Cryptographic Bill of Materials. It allows teams to make cryptographic discovery part of the normal CI workflow instead of relying on occasional manual scans.

This guide gives a workflow structure and an integration pattern. **Action inputs and output names can change between releases**; check the action's README and pin a reviewed release or commit SHA before adopting it in production.

## Pipeline flow

```mermaid
graph TD
    A["Push or pull request"] --> B["Checkout source"]
    B --> C["Set up build toolchain"]
    C --> D["Build and test"]
    D --> E["Run CBOMkit Action"]
    E --> F["Generate CBOM report"]
    F --> G["Validate and archive artifact"]
    G --> H["Optional central inventory ingestion"]
```

## Prerequisites

- A GitHub repository with Actions enabled.
- A supported language and cryptographic library for the selected scanner version.
- A reproducible application build.
- A reviewed CBOMkit-action release or commit SHA.
- A retention policy for generated reports.
- No hard-coded credentials in workflow files.

## Step 1: Review the action interface

Start from the official [CBOMkit-action repository](https://github.com/cbomkit/cbomkit-action). Confirm its current:

- Required inputs and supported configuration.
- Supported language and repository scanning modes.
- Output file name and location.
- Runner and Java/toolchain requirements.
- Supported version and release notes.

Pin the action to a full commit SHA in production. Replace the placeholder in the example below with a verified immutable SHA from the release you have reviewed.

## Step 2: Add a workflow

The following workflow shows the intended pipeline sequence. The action step is intentionally a clearly marked placeholder because the exact `uses`, inputs, and outputs must match the version you select from the official action documentation.

```yaml
name: Build and Generate CBOM

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  cbom:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      # Add language-specific setup and build steps here.
      # Example: configure JDK/Python/Go, restore dependencies,
      # and build/test the application before cryptographic scanning.

      - name: Build application
        run: |
          echo "Replace with the repository's real build and test commands"

      # Replace this placeholder with the documented action invocation.
      # Pin to a reviewed full commit SHA, not a moving branch or tag.
      - name: Generate cryptographic bill of materials
        uses: cbomkit/cbomkit-action@<REPLACE_WITH_REVIEWED_FULL_COMMIT_SHA>
        with:
          # Add only inputs documented by the selected action version.
          # Do not assume input names from another release.
          example-placeholder: "replace-with-documented-input"

      - name: Upload CBOM report
        uses: actions/upload-artifact@v4
        with:
          name: cryptographic-bom
          path: cbom.json
          if-no-files-found: error
          retention-days: 30
```

!!! warning
    The action invocation above is a template, not a copy-paste-ready workflow: replace the placeholder reference and input with the actual interface from the release you reviewed. Confirm the report's output path before using the artifact upload step. The workflow should fail clearly when an expected report is not generated.

## Step 3: Build before scanning

Where the scanner benefits from compiled artifacts, build and test the application before running CBOM generation. For example, a Java workflow may need dependency resolution and compilation before the scanner can resolve symbols.

Keep the build command specific to each repository. Avoid a generic build step that exits successfully without actually compiling or testing the project.

## Step 4: Store and identify the report

Upload the generated CBOM as a workflow artifact or publish it to an approved central inventory service. Associate the report with metadata such as:

- Repository and application name.
- Branch, commit SHA, and workflow run ID.
- Scan timestamp and scanner/action version.
- Build status and source revision.
- Report schema version.

Do not publish private keys, secret values, or tokens. Ensure artifact access and retention follow your security policy.

## Step 5: Add quality controls

A practical rollout can begin as an informational scan, then add policy gates after you understand the normal inventory and false-positive patterns.

Potential checks include:

- Confirm that a report was generated and is valid against the expected CycloneDX CBOM schema.
- Detect new use of disallowed or deprecated cryptographic algorithms.
- Require review for new cryptographic libraries or protocols.
- Compare the current report with the previous baseline.
- Create a tracked remediation item when a policy is violated.

Do not fail builds merely because a known legacy algorithm appears in the initial inventory. First establish an owner, risk classification, exception process, and migration plan.

## Step 6: Reuse the workflow across repositories

For an organisation with many repositories, place the common logic in a reusable workflow or composite action. Let each repository supply only its build commands and minimal metadata. Keep action versions, policy rules, report handling, and artifact naming consistent.

## Troubleshooting

| Symptom | What to check |
|---|---|
| No `cbom.json` is produced | Confirm selected action version, rule/configuration, scanner logs, and expected output path |
| Report is incomplete | Check supported language/library coverage and whether the build ran before scanning |
| Artifact upload fails | Confirm the report path and use `if-no-files-found: error` while validating the workflow |
| Different repositories create inconsistent reports | Standardise action version, scanner configuration, build context, and metadata |
| Workflow exposes credentials | Move tokens to GitHub Actions secrets or OIDC-based access where supported |

## Next steps

- [Integrate CBOMkit with SonarQube](../cbomkit-sonarqube/index.md) for source-code analysis.
- [Create a central CBOM dashboard](../cbomkit-central-dashboard/index.md) for cross-repository visibility.

## Quick Quiz - CBOMkit and GitHub Actions

<quiz>
Why should the CBOM workflow build the application before scanning when supported?
- [x] Build outputs may improve cryptographic symbol resolution and scan completeness
- [ ] It makes all algorithms post-quantum safe
- [ ] It removes the need to pin action versions
- [ ] It stores the generated report in the source tree automatically

Build context can improve analysis for supported languages and tools.
</quiz>

<quiz>
Why pin a GitHub Action to a full commit SHA?
- [x] To make the workflow use a specific reviewed version of the action
- [ ] To make the workflow run only on one branch
- [ ] To encrypt the CBOM report
- [ ] To avoid running checkout

A full SHA is an immutable reference to the reviewed action revision.
</quiz>

<quiz>
What metadata should accompany a centrally collected CBOM?
- [ ] Only the report filename
- [x] Repository, commit, scan time, tool version, and application identity
- [ ] A private key
- [ ] The runner's GitHub token

Provenance metadata makes reports traceable and comparable across repositories.
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
