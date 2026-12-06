---
title: "CBOMkit Explained: CBOM Components, Types, and Architecture"
description: "Learn what a Cryptographic Bill of Materials is, explore CBOMkit tools and scanning approaches, and understand how CBOM supports cryptographic discovery and PQC readiness."
---

# CBOMkit Explained: CBOM Components, Types, and Architecture

← [Back to SSL](../index.md)

---

## What is a CBOM?

A **Cryptographic Bill of Materials (CBOM)** is a structured inventory of cryptographic assets used by an application or system. It extends the idea of a Software Bill of Materials (SBOM): instead of focusing mainly on software components and package dependencies, it describes cryptographic algorithms, protocols, keys, certificates, libraries, and their relationships.

CBOM is standardised as part of the [CycloneDX specification](https://cyclonedx.org/capabilities/cbom/). A CBOM can help teams discover cryptographic usage, assess exposure to weak or quantum-vulnerable algorithms, and plan remediation.

A CBOM is evidence for analysis, not a security certification. A scan can miss dynamically loaded code, runtime configuration, inaccessible components, or cryptographic operations outside its supported detection coverage.

## What is CBOMkit?

[CBOMkit](https://github.com/cbomkit/cbomkit) is an open-source toolset for generating, viewing, checking, and storing Cryptographic Bills of Materials. The project includes several complementary components.

| Component | Main responsibility |
|---|---|
| CBOMkit-hyperion / Sonar Cryptography Plugin | Source-code cryptographic usage detection through SonarQube |
| CBOMkit-theia | Finds cryptographic assets in directories and container images, including certificates, keys, secrets, and crypto configuration |
| CBOMkit-action | Runs CBOM generation from a GitHub Actions workflow |
| CBOMkit-coeus | Web-based CBOM viewer and analysis experience |
| CBOMkit service / database | Collects CBOMs, applies compliance checks, and exposes stored inventory through an API |

Project repositories: [CBOMkit](https://github.com/cbomkit/cbomkit) · [Sonar Cryptography Plugin](https://github.com/cbomkit/sonar-cryptography) · [CBOMkit-theia](https://github.com/cbomkit/cbomkit-theia) · [CBOMkit-action](https://github.com/cbomkit/cbomkit-action).

## Understand the different CBOM discovery approaches

The word “types” can refer to both the types of assets represented in a CBOM and the different ways a CBOM is generated. These are related but distinct concepts.

### 1. Source-code CBOM

Source scanning identifies cryptographic API usage in application code. The Sonar Cryptography Plugin adds language-specific rules to SonarQube and can generate a `cbom.json` file when its **Cryptographic Inventory (CBOM)** rule is enabled.

The documented coverage includes Java JCA, selected Bouncy Castle APIs, Python `pyca/cryptography`, and Go standard-library crypto packages, with coverage limitations for some libraries and languages. Always check the plugin's current support matrix before relying on scan completeness.

### 2. Filesystem and container-image CBOM

CBOMkit-theia scans directories and container images for cryptographic assets that source-code scanning may not find. Its documented capabilities include certificate discovery, key and secret discovery, OpenSSL configuration analysis, and enrichment of an existing CBOM.

It supports local directories and a range of Docker/OCI image sources. It does not replace source-code scanning; the project explicitly describes it as a complementary scanner.

### 3. Repository and pipeline-generated CBOM

CBOM generation can be integrated into a build pipeline so that the inventory is produced alongside a specific source revision or build. CBOMkit-action provides a GitHub Actions route. Running after a build can improve source scanning context for languages where build outputs help resolve symbols.

### 4. Aggregated and centrally stored CBOM

A repository-level CBOM is useful for a single application. A central inventory brings results from many repositories and applications together so teams can compare findings, track ownership, detect changes, and prioritise migration across a portfolio.

The central view depends on publishing, storing, and associating each report with reliable metadata such as repository, branch, commit, application, environment, and scan time.

## What cryptographic assets can appear in a CBOM?

A CBOM may describe assets such as:

| Asset area | Examples |
|---|---|
| Algorithms and primitives | RSA, ECDSA, AES, SHA-256, key derivation and key exchange algorithms |
| Protocols and cipher suites | TLS versions, configured cipher suites, SSH and other protocol settings |
| Cryptographic libraries | Java Cryptography Architecture, Bouncy Castle, Python cryptography, Go crypto packages |
| Keys | Public, private, and symmetric keys, where detectable and safe to inventory |
| Certificates | X.509 certificates, public-key algorithms, signature algorithms, validity metadata |
| Cryptographic services | HSMs, KMS integrations, providers, and crypto-related platform components when represented by the scanner |
| Relationships and locations | Dependencies, source locations, and relationships between cryptographic components |

Do not place raw secret material or private key contents into a CBOM or a central dashboard. Inventory metadata should identify and locate sensitive assets without disclosing the secret itself.

## How CBOMkit fits together

```mermaid
graph TD
    A["Application repositories"] --> B["Source-code scan"]
    A --> C["Build and container image"]
    B --> D["Sonar Cryptography Plugin / Hyperion"]
    C --> E["CBOMkit-theia"]
    D --> F["CycloneDX CBOM"]
    E --> G["Enriched CBOM"]
    F --> H["Central collection"]
    G --> H
    H --> I["Viewer and compliance analysis"]
```

The exact deployment can vary. For example, a pipeline may generate a source-code CBOM and optionally enrich it with filesystem or image findings before publishing the resulting document.

## Important limitations

!!! important
    CBOMkit's output depends on the scanners, language support, build context, and assets accessible at scan time. The CBOMkit project notes that its hosted service does not build repositories before scanning; for Java in particular, missing build outputs can reduce symbol resolution and scan completeness. Prefer a pipeline that builds the application and runs the scanner with the required context.

- A source-code scan does not automatically inspect every runtime host, managed cloud service, or deployed container.
- A filesystem scan does not provide full semantic understanding of every application's source code.
- A successful scan does not mean every asset is quantum-safe.
- Keep scanner versions, supported-language coverage, ignore rules, and scan provenance under review.

## Next steps

1. [Integrate CBOMkit with SonarQube](../cbomkit-sonarqube/index.md) for source-code scanning.
2. [Generate CBOMs with GitHub Actions](../cbomkit-github-actions/index.md) in CI.
3. [Build a central CBOM dashboard](../cbomkit-central-dashboard/index.md) for multiple repositories and applications.

## Quick Quiz - CBOMkit

<quiz>
What is the main purpose of a CBOM?
- [x] To inventory cryptographic assets and their relationships
- [ ] To replace an SBOM for all software components
- [ ] To store private keys in a central location
- [ ] To certify that an application is quantum-safe

A CBOM supports cryptographic discovery and assessment; it is not a certification.
</quiz>

<quiz>
Which CBOMkit component is designed to scan directories and container images?
- [ ] CBOMkit-coeus
- [x] CBOMkit-theia
- [ ] GitHub Dependabot
- [ ] SonarQube Quality Gate

Theia discovers cryptographic assets in filesystems and images, complementing source-code scanning.
</quiz>

<quiz>
What is the benefit of generating a CBOM after building an application?
- [x] Build outputs can improve source analysis and symbol resolution for some languages
- [ ] It automatically replaces all vulnerable algorithms
- [ ] It guarantees 100% scan coverage
- [ ] It removes the need for inventory metadata

Build context may improve analysis, but scan limitations still need to be understood.
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
