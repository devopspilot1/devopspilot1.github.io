---
title: "Generate a Cryptographic BOM with CBOMkit and SonarQube"
description: "Set up the Sonar Cryptography Plugin in SonarQube, enable CBOM generation, run a project scan, and review the resulting cryptographic inventory."
---

# Generate a Cryptographic BOM with CBOMkit and SonarQube

← [Back to SSL](../index.md)

---

## Overview

The [Sonar Cryptography Plugin](https://github.com/cbomkit/sonar-cryptography), also known as CBOMkit-hyperion, adds cryptography-focused rules to SonarQube. When its **Cryptographic Inventory (CBOM)** rule is enabled, a source scan can create a CycloneDX CBOM file named `cbom.json` in the scanner working directory.

This guide demonstrates the source-code scanning path. It assumes you already have a reachable SonarQube instance and a working SonarScanner setup.

## Architecture

```mermaid
graph TD
    A["Git repository"] --> B["Build application"]
    B --> C["SonarScanner"]
    D["SonarQube with Sonar Cryptography Plugin"] --> C
    C --> E["Cryptography rules and CBOM inventory"]
    E --> F["SonarQube analysis"]
    E --> G["cbom.json artifact"]
    G --> H["Archive or publish CBOM"]
```

## Prerequisites

- SonarQube instance with administrator access to install the plugin.
- A supported SonarQube version as documented by the plugin release you install.
- SonarScanner configured for the project.
- A supported language/library combination. Review the [plugin's support matrix](https://github.com/cbomkit/sonar-cryptography#supported-languages-and-cryptographic-libraries) before scanning.
- A CI job or local build environment that can produce the application's build outputs where relevant.

!!! warning
    Check compatibility between the SonarQube server version, plugin release, and scanner before installation. Do not assume a plugin built for one SonarQube release is compatible with every server version.

## Step 1: Install the Sonar Cryptography Plugin

Download a release compatible with your SonarQube version from the [Sonar Cryptography Plugin releases](https://github.com/cbomkit/sonar-cryptography/releases).

Install the plugin using your organisation's standard SonarQube plugin deployment procedure. In a self-managed SonarQube installation, this normally means placing the plugin JAR in the extensions/plugins directory and restarting the server. For SonarQube Cloud or managed offerings, verify whether custom plugins are supported before planning this approach.

After restart, confirm that the cryptography rules are available in the SonarQube UI.

## Step 2: Enable the Cryptographic Inventory rule

The plugin adds language-specific cryptography rule repositories, including:

- `sonar-java-crypto`
- `sonar-python-crypto`
- `sonar-go-crypto`

Open the relevant Quality Profile for your project's language and activate **Cryptographic Inventory (CBOM)**.

!!! important
    Enabling the Cryptographic Inventory (CBOM) rule is mandatory for producing `cbom.json`. Other cryptography rules, such as detecting MD5 use for cryptographic purposes, can raise SonarQube issues but do not themselves generate the CBOM file.

## Step 3: Configure the project

The plugin documents the following project property:

| Property | Default | Purpose |
|---|---|---|
| `sonar.cryptoScanner.cbom` | `cbom` | Output file base name; the scan writes `<name>.json` |
| `sonar.cryptoScanner.behaviors` | `false` | Enables experimental behavior annotations |

You can set the output name in `sonar-project.properties`:

```properties
sonar.projectKey=my-application
sonar.projectName=My Application
sonar.sources=.
sonar.cryptoScanner.cbom=cbom
```

The resulting report is `cbom.json`. The experimental behavior annotations option can be enabled separately:

```properties
sonar.cryptoScanner.behaviors=false
```

Keep the experimental setting disabled unless you have reviewed the plugin's current documentation and accepted that the behavior annotations use a draft CycloneDX taxonomy that may change.

## Step 4: Build and run the scan

Build the application first where the language and plugin benefit from compiled artifacts. Then execute the scanner using your existing project authentication and server configuration.

```bash
[labuser@container ~]$ mvn clean verify
[labuser@container ~]$ sonar-scanner
```

For a project using the Maven SonarScanner integration, invoke the scanner through the configured Maven goal instead. Use your organisation's secret manager or CI secret store for the SonarQube token; do not commit tokens to the repository.

## Step 5: Locate and inspect cbom.json

After a successful scan, locate `cbom.json` in the scanner working directory. Validate that the file exists and contains a CycloneDX CBOM document. The exact set of components depends on the code, dependencies, language support, and activated rules.

A generated CBOM can include cryptographic algorithms, libraries, and relationships or code-location details as supported by the plugin.

Do not treat an empty or small CBOM as proof that the application has no cryptography. Check the scan logs, supported APIs, build context, source paths, and rule activation.

## Step 6: Review findings and plan remediation

Review the inventory with application owners and security teams:

- Identify RSA, elliptic-curve, and other public-key algorithm usage that needs PQC migration assessment.
- Check protocol and certificate dependencies, including systems outside the source repository.
- Record library and framework ownership, upgrade paths, and vendor support.
- Prioritise findings based on data sensitivity, confidentiality lifetime, exposure, and replacement lead time.
- Track remediation as engineering work with tests and deployment evidence.

## Limitations and operational notes

!!! warning
    A source-code CBOM scan is not a complete runtime inventory. It may miss unsupported languages or libraries, dynamic code paths, configuration-only cryptography, managed cloud services, and assets in deployed images. Combine it with filesystem/container analysis and infrastructure inventory where needed.

The CBOMkit project also notes that scanning without building first can reduce completeness for Java because some symbol resolution depends on build outputs. Run the scanner in the application pipeline after its build where practical.

## Next steps

- [Use CBOMkit with GitHub Actions](../cbomkit-github-actions/index.md) to automate scans and retain CBOM artifacts.
- [Set up a central CBOM dashboard](../cbomkit-central-dashboard/index.md) to analyse reports from multiple repositories.

## Quick Quiz - CBOMkit and SonarQube

<quiz>
Which rule must be enabled to generate cbom.json?
- [x] Cryptographic Inventory (CBOM)
- [ ] MD5 Detection
- [ ] Sonar Way
- [ ] Code Coverage

The dedicated inventory rule is responsible for writing the CBOM report.
</quiz>

<quiz>
Why should a Java project usually be built before scanning?
- [x] Build outputs can help resolve symbols and improve scan completeness
- [ ] SonarQube requires a Docker image for every Java project
- [ ] It creates a private key for the scan
- [ ] It automatically converts RSA to ML-KEM

Build context can improve symbol resolution; it does not itself migrate cryptography.
</quiz>

<quiz>
Where should the SonarQube token be stored in CI?
- [ ] In a committed sonar-project.properties file
- [x] In the CI platform's secret store
- [ ] In the generated cbom.json file
- [ ] In a public repository variable

Tokens should be injected securely at runtime and never committed to source control.
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
