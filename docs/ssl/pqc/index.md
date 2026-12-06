---
title: "Post-Quantum Cryptography (PQC): What It Is and Why It Matters Now"
description: "Understand quantum computing risks to current cryptography, NIST PQC standards, harvest-now-decrypt-later threats, and how to plan a practical migration."
---

# Post-Quantum Cryptography (PQC): What It Is and Why It Matters Now

← [Back to SSL](../index.md)

---

## What is Post-Quantum Cryptography?

**Post-Quantum Cryptography (PQC)** is a family of cryptographic algorithms designed to protect data against attacks from both conventional computers and sufficiently capable quantum computers.

Today's widely deployed public-key cryptography relies on mathematical problems such as integer factorisation and the discrete logarithm problem. Algorithms such as RSA, Diffie–Hellman, and elliptic-curve cryptography are used for key establishment, digital signatures, certificates, TLS, software signing, and identity systems.

A large, fault-tolerant quantum computer running Shor's algorithm could undermine the security assumptions behind RSA and elliptic-curve based public-key cryptography. This is not the same as saying that every encryption algorithm becomes instantly breakable: symmetric cryptography and hash functions have different quantum risk profiles and can often be addressed through appropriate parameter choices.

PQC replaces vulnerable public-key mechanisms with algorithms designed to resist known quantum attacks. It is also commonly called **quantum-resistant cryptography**.

## Why is PQC needed now?

### 1. Harvest now, decrypt later

An attacker can collect encrypted network traffic or stored data today and retain it for a future time when a cryptographically relevant quantum computer may be available. This is often called the *harvest-now, decrypt-later* (HNDL) threat.

This matters most for information that must remain confidential for many years: personal records, intellectual property, financial information, government data, healthcare records, and long-lived backups.

### 2. Cryptographic migrations take time

Public-key cryptography is embedded in more than application code. It appears in TLS termination, certificates, VPNs, service-to-service communication, identity providers, HSMs, databases, code signing, device firmware, third-party libraries, and vendor products.

An organisation must first discover where cryptography is used, identify owners and dependencies, assess business impact, and then coordinate upgrades across systems and suppliers. That inventory and migration work can take years.

### 3. Long-lived systems create hidden dependencies

A service may use a cryptographic algorithm indirectly through a framework, library, operating system, container image, or managed service. Searching only application source code is not enough to understand the full cryptographic footprint.

A repeatable inventory and ownership process makes these hidden dependencies easier to find and track.

## NIST PQC standards

On August 13, 2024, NIST published three initial PQC standards:

| Standard | Algorithm | Purpose |
|---|---|---|
| FIPS 203 | ML-KEM | Key encapsulation / establishing shared secrets |
| FIPS 204 | ML-DSA | Digital signatures |
| FIPS 205 | SLH-DSA | Stateless hash-based digital signatures |

These standards are the starting point for organisations planning migration. Algorithm selection must still consider protocol support, implementation maturity, performance, interoperability, and applicable compliance requirements.

References: [NIST announcement of the three PQC standards](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [NIST PQC standardisation project](https://csrc.nist.gov/projects/post-quantum-cryptography).

## What should engineering teams do?

A practical migration is an engineering programme, not a one-time algorithm replacement.

1. **Discover** cryptographic usage across source code, dependencies, container images, hosts, certificates, protocols, and managed services.
2. **Inventory** algorithms, key sizes, protocols, libraries, certificates, locations, owners, and system relationships.
3. **Prioritise** systems using data lifetime, sensitivity, exposure, cryptographic dependency, and replacement lead time.
4. **Plan crypto agility** so algorithms, keys, certificates, and protocol settings can be changed without redesigning an entire application.
5. **Test interoperability and performance** with supported PQC or hybrid mechanisms in non-production environments.
6. **Migrate in stages** with vendor-supported implementations and documented rollback plans.
7. **Continuously monitor** the inventory as code, dependencies, infrastructure, and standards evolve.

!!! warning
    Do not simply replace RSA or ECDSA with an algorithm name found in a blog or enable experimental cryptography in production. Use standards-based, vendor-supported implementations and validate protocol compatibility, key management, and compliance requirements.

## Where does CBOM fit?

A **Cryptographic Bill of Materials (CBOM)** records cryptographic assets and their relationships in a system. It helps answer questions such as:

- Which applications use RSA, elliptic-curve cryptography, or older hash algorithms?
- Which libraries and services provide those cryptographic operations?
- Where are certificates, keys, and cryptographic protocols configured?
- Which repositories and applications should be prioritised for PQC migration?

A CBOM is an inventory and discovery input. It does **not** prove that a system is secure, that every cryptographic use has been found, or that a migration is complete.

Continue with the [CBOMkit overview](../cbomkit/index.md) to learn how to generate and analyse a CBOM.

## Quick Quiz - PQC

<quiz>
Why is the harvest-now, decrypt-later threat relevant today?
- [x] Attackers may store encrypted data now and attempt to decrypt it when quantum capabilities improve
- [ ] Quantum computers can currently decrypt every TLS session
- [ ] It only affects data that is already public
- [ ] It means symmetric encryption is immediately obsolete

HNDL creates a present-day risk for information that needs long-term confidentiality.
</quiz>

<quiz>
Which NIST standard specifies ML-KEM?
- [x] FIPS 203
- [ ] FIPS 204
- [ ] FIPS 205
- [ ] FIPS 140

FIPS 203 standardises the Module-Lattice-Based Key-Encapsulation Mechanism.
</quiz>

<quiz>
Does generating a CBOM prove an application is quantum-safe?
- [ ] Yes, a CBOM is a security certification
- [x] No, it is an inventory that supports assessment and migration planning
- [ ] Yes, if the file is valid JSON
- [ ] No, because CBOMs only list software package versions

A CBOM provides visibility into cryptographic assets; risk assessment and migration validation are separate activities.
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
