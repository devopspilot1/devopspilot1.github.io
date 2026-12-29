---
title: "Build an AI API Solution with Document AI or Vision"
description: "Compare Google Cloud prebuilt industry AI APIs (Document AI, Vision AI, Cloud Translation, Speech-to-Text) for PMLE Objective 1.2."
---

# Build an AI API Solution with Document AI or Vision

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "Prerequisites"
    Review [Domain 1 Prerequisites](../prerequisites/index.md) and [Domain 1 Overview](../index.md) first.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.2 — choosing industry AI APIs such as Document AI, Vision, and Translate.

## 1. Why prebuilt AI APIs?

When a standard task already has a battle-tested Google Cloud API, **do not train a custom ML model from scratch**. Prebuilt APIs give you production-ready accuracy immediately with a single REST or SDK call.

| Need | Best Prebuilt API | Why not train custom? |
|---|---|---|
| Extract structured fields from invoices, receipts, IDs, or tax forms | **Document AI** | Prebuilt specialized parsers understand tables, key-value pairs, and layouts |
| Detect objects, faces, labels, or run OCR on general images | **Cloud Vision AI** | Pretrained on millions of images; supports SafeSearch & OCR out of the box |
| Translate text/documents across 100+ languages | **Cloud Translation API** | Supports glossaries and batch document translation |
| Transcribe audio to text | **Cloud Speech-to-Text** | Handles streaming audio, diarization, and domain adaptation |

## 2. Document AI vs. Vision AI vs. Gemini

A classic PMLE exam distinction:

- **Vision AI:** General-purpose image understanding (labels, logos, SafeSearch, raw OCR text blocks).
- **Document AI:** Purpose-built for **documents** (PDFs, scanned forms, invoices, W-2s) where you need **structured key-value fields**, checkboxes, and tables—plus optional Human-in-the-Loop (HITL) review.
- **Gemini (Multimodal):** Best when document layouts vary wildly, require reasoning/summarization across pages, or need custom JSON schemas without training a specialized parser.

## 3. Architecture

```mermaid
graph TD
    A["Uploaded PDF / Image (Cloud Storage)"] --> B{"Document Structure?"}
    B -->|"Standard Form / Invoice"| C["Document AI Processor"]
    B -->|"General Image / OCR"| D["Cloud Vision API"]
    C --> E["Structured JSON Fields"]
    D --> F["Labels / Bounding Boxes / Text"]

    classDef storage fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef route   fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef client  fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f

    class A storage
    class B route
    class C,D service
    class E,F client
```

## 4. Hands-on: call Cloud Vision API from the CLI

Enable the Vision API and inspect labels or text in an image:

```bash
export PROJECT_ID="$(gcloud config get-value project)"

gcloud services enable vision.googleapis.com --project="$PROJECT_ID"
```

Detect labels on a public Cloud Storage image using `gcloud ml vision`:

```bash
gcloud ml vision detect-labels \
  gs://cloud-samples-data/vision/label/wakeupcat.jpg
```

**Output (observed, truncated to top labels):**

```json
{
  "responses": [
    {
      "labelAnnotations": [
        {
          "description": "Cat",
          "mid": "/m/01yrx",
          "score": 0.9920812,
          "topicality": 0.7783918
        },
        {
          "description": "Felidae",
          "mid": "/m/0307l",
          "score": 0.9801672,
          "topicality": 0.08924206
        },
        {
          "description": "Felinae",
          "mid": "/m/07k6w8",
          "score": 0.9661918,
          "topicality": 0.052736573
        }
      ]
    }
  ]
}
```

Run OCR (text detection) on an image:

```bash
gcloud ml vision detect-text \
  gs://cloud-samples-data/vision/ocr/sign.jpg
```

## 5. Calling Document AI (Python pattern)

For structured PDFs/invoices, create a **Processor** in Document AI (for example, `FORM_PARSER_PROCESSOR` or `INVOICE_PROCESSOR`) and send documents to it:

```python
from google.cloud import documentai_v1 as documentai

client = documentai.DocumentProcessorServiceClient()
processor_name = client.processor_path("YOUR_PROJECT_ID", "us", "YOUR_PROCESSOR_ID")

with open("invoice.pdf", "rb") as f:
    raw_document = documentai.RawDocument(
        content=f.read(),
        mime_type="application/pdf",
    )

request = documentai.ProcessRequest(name=processor_name, raw_document=raw_document)
result = client.process_document(request=request)

for entity in result.document.entities:
    print(f"{entity.type_}: {entity.mention_text} (confidence={entity.confidence:.2f})")
```

- **Online processing** (`process_document`): Synchronous, for single documents/low latency.
- **Batch processing** (`batch_process_documents`): Asynchronous, reads/writes from Cloud Storage for large document volumes.

---

## 🧠 Quick Quiz — Google Cloud AI APIs

<quiz>
An accounting team needs to extract vendor name, invoice date, line items, and total amount from thousands of PDF invoices with minimal ML engineering. Which service is the best fit?
- [ ] BigQuery ML `LINEAR_REG`
- [x] Document AI (Invoice Parser)
- [ ] Cloud Vision SafeSearch
- [ ] AutoML Tabular

Document AI provides specialized prebuilt parsers (such as Invoice Parser) that extract structured key-value fields and line items from PDFs.
</quiz>

<quiz>
You need to moderate user-uploaded photos for explicit content and detect common objects. Which API provides this out of the box?
- [x] Cloud Vision AI (SafeSearch + Label Detection)
- [ ] `ARIMA_PLUS`
- [ ] Cloud Translation API
- [ ] BigQuery ML `KMEANS`

Cloud Vision AI includes SafeSearch moderation and general object/label detection with a single API call.
</quiz>

<quiz>
When should you use Document AI `batch_process_documents` instead of `process_document`?
- [ ] When a user is waiting synchronously on a single 1-page receipt
- [x] When processing large volumes of PDFs asynchronously from Cloud Storage
- [ ] When translating text into Spanish
- [ ] When training a `KMEANS` model

`batch_process_documents` processes large document batches asynchronously from Cloud Storage, while `process_document` is for synchronous single-document requests.
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../../quiz/index.md).

## What to remember for the exam

1. Always check if a **prebuilt AI API** (Vision, Document AI, Translate, Speech) solves the problem before building a custom model.
2. **Document AI** = structured extraction from forms, invoices, IDs, and PDFs (with optional HITL).
3. **Cloud Vision AI** = general image labels, SafeSearch moderation, face/landmark detection, and raw OCR.

---

{% include-markdown ".partials/subscribe-guides.md" %}
