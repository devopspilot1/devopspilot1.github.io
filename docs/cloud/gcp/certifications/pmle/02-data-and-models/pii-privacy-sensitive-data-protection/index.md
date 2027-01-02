---
title: "Protecting Data Privacy and Handling PII for ML on GCP"
description: "PMLE Domain 2.1 hands-on guide: discover, redact, tokenize, and govern PII in ML datasets using Cloud DLP (Sensitive Data Protection), BigQuery policy tags, and IAM."
---

# Protecting Data Privacy and Handling PII for ML on GCP

← [Back to Domain 2](../index.md) | [Domain 2 Prerequisites](../prerequisites/index.md)

---

**Exam mapping:** Domain 2 — Collaborating within and across teams to manage data and models (~16%); Objective 2.1 — protecting data privacy and handling personally identifiable information (PII).

## Privacy Architecture for ML Pipelines

```mermaid
graph TD
    A["Raw Ingestion<br/>(GCS / BigQuery)"] --> B["Sensitive Data Protection<br/>(Cloud DLP Inspect)"]
    B --> C{"De-identification<br/>Strategy"}
    C -->|Drop / Redact| D["Text Masking / Redaction"]
    C -->|Preserve Join Key| E["Deterministic Tokenization<br/>(FFX-FPE / Crypto Hash)"]
    D --> F["Curated ML Dataset"]
    E --> F
    F --> G["BigQuery Column-Level<br/>Policy Tags + IAM"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A client
    class C route
    class B,D,E,G service
    class F storage
```

## Key Privacy Concepts (Exam Essentials)

| Technique | How It Works | Best ML Use Case |
|---|---|---|
| **Redaction / Replacement** | Replaces detected PII with `[EMAIL_ADDRESS]` or `***` | Training text classifiers or LLM fine-tuning on support tickets |
| **Crypto Hash (`CRYPTO_HASH`)** | One-way keyed HMAC-SHA256 hash | Grouping events by `user_id` without ever needing to reverse the ID |
| **Format-Preserving Encryption (`FFX-FPE`)** | Encrypts values while keeping original format (e.g. 10-digit ID stays 10 digits) | Downstream schemas expecting strict format/type validation, reversible with key |
| **Generalization / Bucketing** | Turns exact age `34` into `30-39`, or ZIP `94107` into `941**` | Reducing re-identification risk from **quasi-identifiers** (*k*-anonymity) |
| **BigQuery Policy Tags** | Column-level access control via Data Catalog taxonomies | Allowing ML engineers to read anonymized features while blocking `ssn` / `email` |

!!! warning "Never use raw unkeyed SHA-256 for PII"
    Small domains like phone numbers or SSNs can be brute-forced with rainbow tables. Always use a **keyed cryptographic hash** or **Cloud KMS-wrapped key** via Sensitive Data Protection (Cloud DLP).

---

## Hands-On Lab: Inspect & De-identify Text with Sensitive Data Protection (Cloud DLP)

### Step 1: Enable the Cloud DLP API

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
gcloud services enable dlp.googleapis.com
pip3 install --quiet google-cloud-dlp
```

### Step 2: Inspect & De-identify Unstructured Text Using Cloud DLP

You can test Cloud DLP directly with `gcloud auth print-access-token` and `curl` (no extra Python ADC setup needed), or using the Python SDK:

```bash
[labuser@container ~]$ TOKEN="$(gcloud auth print-access-token)"
curl -sS -X POST \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "X-Goog-User-Project: ${PROJECT_ID}" \
  -H "Content-Type: application/json" \
  "https://dlp.googleapis.com/v2/projects/${PROJECT_ID}/locations/global/content:deidentify" \
  -d '{
    "inspectConfig": {"infoTypes": [{"name": "EMAIL_ADDRESS"}, {"name": "PHONE_NUMBER"}, {"name": "PERSON_NAME"}]},
    "deidentifyConfig": {"infoTypeTransformations": {"transformations": [{"primitiveTransformation": {"replaceWithInfoTypeConfig": {}}}]}},
    "item": {"value": "Customer Jane Doe (jane.doe@example.com, phone 415-555-0199) reported a billing error."}
  }'
{
  "item": {
    "value": "Customer [PERSON_NAME] ([PERSON_NAME][EMAIL_ADDRESS][PERSON_NAME], phone [PHONE_NUMBER]) reported a billing error."
  },
  "overview": {
    "transformedBytes": "47",
    "transformationSummaries": [
      {
        "infoType": {"name": "EMAIL_ADDRESS"},
        "results": [{"count": "1", "code": "SUCCESS"}],
        "transformedBytes": "20"
      },
      {
        "infoType": {"name": "PERSON_NAME"},
        "results": [{"count": "3", "code": "SUCCESS"}],
        "transformedBytes": "15"
      },
      {
        "infoType": {"name": "PHONE_NUMBER"},
        "results": [{"count": "1", "code": "SUCCESS"}],
        "transformedBytes": "12"
      }
    ]
  }
}
```

Notice in the real output above that `PERSON_NAME` matched `Jane Doe` as well as `jane` and `doe` inside the email address, which is why ordering/scoping `infoTypes` matters in production DLP templates.

### Step 3: Python SDK Equivalent (`inspect_content` & `deidentify_content`)

Replace sensitive tokens with type placeholders so LLM fine-tuning or NLP models never memorize customer PII:

```bash
[labuser@container ~]$ cat > dlp_deidentify.py << 'EOF'
import os
from google.cloud import dlp_v2

dlp = dlp_v2.DlpServiceClient()
parent = f"projects/{os.environ['PROJECT_ID']}/locations/global"

sample_text = "Customer Jane Doe (jane.doe@example.com, phone 415-555-0199) reported a billing error."
inspect_config = {
    "info_types": [{"name": "EMAIL_ADDRESS"}, {"name": "PHONE_NUMBER"}, {"name": "PERSON_NAME"}]
}
deidentify_config = {
    "info_type_transformations": {
        "transformations": [
            {"primitive_transformation": {"replace_with_info_type_config": {}}}
        ]
    }
}

response = dlp.deidentify_content(
    request={
        "parent": parent,
        "inspect_config": inspect_config,
        "deidentify_config": deidentify_config,
        "item": {"value": sample_text},
    }
)
print("Sanitized text:", response.item.value)
EOF
python3 dlp_deidentify.py
Sanitized text: Customer [PERSON_NAME] ([PERSON_NAME][EMAIL_ADDRESS][PERSON_NAME], phone [PHONE_NUMBER]) reported a billing error.
```

### Step 4: Enforce BigQuery Dynamic Data Masking (SQL Example)

For tabular datasets in BigQuery, combine **Policy Tags** with **Dynamic Data Masking** (e.g., `SHA256` or `DEFAULT_MASKING_VALUE`) so analysts/ML pipelines see masked values while authorized compliance auditors see clear text.

---

## 🧠 Quick Quiz - Data Privacy & PII

<quiz>
You are training a customer support intent classifier on chat transcripts that contain customer emails and phone numbers. Which Cloud DLP transformation removes PII while keeping sentences readable for NLP?

- [ ] Format-preserving encryption (`FFX-FPE`)
- [x] `replace_with_info_type_config` (replacing matches with `[EMAIL_ADDRESS]`, `[PHONE_NUMBER]`)
- [ ] Deleting every row that contains any text
- [ ] Exporting transcripts to a public Cloud Storage bucket

Your team needs to join user clickstreams across multiple BigQuery tables for ML training using `customer_id`, without exposing the real ID and without ever needing to reverse the pseudonym. Which transformation fits best?

- [x] Keyed cryptographic hash (`CRYPTO_HASH`)
- [ ] Redaction to `***`
- [ ] Unsalted MD5
- [ ] Removing `customer_id` completely before joining
</quiz>

---

### 📝 Next Step

Continue to **[Feature Store: Offline Training & Online Serving](../feature-store-online-offline/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
