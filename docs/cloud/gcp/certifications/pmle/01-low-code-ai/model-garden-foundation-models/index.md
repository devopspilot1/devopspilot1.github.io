---
title: "Select and Invoke a Foundation Model from Model Garden"
description: "Explore Google Cloud Model Garden, compare MaaS vs self-deployed open weights, and invoke Gemini, Imagen, and Veo for PMLE Objective 1.2."
---

# Select and Invoke a Foundation Model from Model Garden

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "Prerequisites"
    Review [Domain 1 Prerequisites](../prerequisites/index.md) and [Domain 1 Overview](../index.md) first.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.2 — selecting and using models from Model Garden (Gemini, Imagen, Veo, and Models as a Service).

## 1. What is Model Garden?

**Model Garden** is Google Cloud's central catalog for discovering, testing, tuning, and deploying:

1. **First-party Google models:** Gemini (multimodal text/code/reasoning), Imagen (image generation/editing), Veo (video generation), and embeddings models.
2. **Partner & Open-weight models:** Gemma, Llama, Mistral, Claude, and domain-specific open models.

## 2. Deployment options: MaaS vs. Self-Managed Endpoints

| Option | How it works | When to choose it |
|---|---|---|
| **Model as a Service (MaaS)** | Serverless pay-per-token API managed by Google (no GPUs/TPUs to provision) | Fastest time to market, variable/unpredictable traffic, zero infrastructure management |
| **Self-deployed Endpoint (vLLM / TGI on GKE or Vertex Endpoint)** | You deploy open-weight model containers onto dedicated GPUs/TPUs | Strict data residency/VPC isolation, custom serving weights, or predictable high-throughput workloads |

## 3. Architecture

```mermaid
graph TD
    A["Application / Client"] --> B["Model Garden Catalog"]
    B --> C["MaaS Serverless API (Gemini / Imagen / Veo)"]
    B --> D["Self-Deployed Endpoint (Open Weights on GPUs)"]
    C --> E["Pay-per-token Response"]
    D --> F["Dedicated Replica Response"]

    classDef client  fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef gateway fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef pods    fill:#ffedd5,stroke:#fdba74,color:#7c2d12

    class A,E,F client
    class B gateway
    class C service
    class D pods
```

## 4. Matching Google foundation models to modalities

| Modality / Task | Google Model | Typical Use Case |
|---|---|---|
| Text, code, audio, PDF/video understanding | **Gemini** (for example, Flash and Pro tiers) | Summarization, RAG, structured JSON extraction, coding |
| Image generation & editing | **Imagen** | Marketing assets, product mockups, inpainting |
| Video generation | **Veo** | Short promotional clips, storyboarding |
| Semantic search / similarity | **Text Embedding** (for example, `text-embedding-005`) | Vector search, clustering, RAG retrieval |

!!! note "Checking model versions, lifecycle, and regions"
    Foundation model IDs and regional availability evolve over time, and older versions eventually reach deprecation. Before hardcoding a model ID in production, verify its **lifecycle status** (Preview, GA, or Deprecated) and **supported regions** in the Vertex AI Model Garden console or official model-versions documentation.

## 5. Invoke a MaaS model via REST / `gcloud`

Enable the AI Platform API and call a Gemini MaaS endpoint with `curl` using your active `gcloud` credentials:

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export LOCATION="us-central1"
export MODEL_ID="gemini-2.5-flash"

gcloud services enable aiplatform.googleapis.com --project="$PROJECT_ID"

curl -s -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  "https://${LOCATION}-aiplatform.googleapis.com/v1/projects/${PROJECT_ID}/locations/${LOCATION}/publishers/google/models/${MODEL_ID}:generateContent" \
  -d '{
    "contents": [{
      "role": "user",
      "parts": [{"text": "Explain Model Garden MaaS vs self-deployed open models in 2 sentences."}]
    }]
  }'
```

Or using the Google Gen AI Python SDK (`google-genai`):

```python
from google import genai

client = genai.Client(
    vertexai=True,
    project="YOUR_PROJECT_ID",
    location="us-central1",
)

response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Explain Model Garden MaaS vs self-deployed open models in 2 sentences.",
)
print(response.text)
```

---

## 🧠 Quick Quiz — Model Garden

<quiz>
A startup wants to call Llama or Gemini with zero GPU management and pay only per token used. Which deployment model should they choose in Model Garden?
- [x] Model as a Service (MaaS)
- [ ] Self-deployed GPU endpoint with manual autoscaling
- [ ] BigQuery `KMEANS`
- [ ] Cloud Translation Basic

Model as a Service (MaaS) provides serverless pay-per-token endpoints managed by Google with no GPU provisioning or scaling required.
</quiz>

<quiz>
Which Google foundation model family in Model Garden is built for generating and editing images from text prompts?
- [ ] Veo
- [x] Imagen
- [ ] `ARIMA_PLUS`
- [ ] Document AI

Imagen is Google's image generation and editing model family, whereas Veo generates video and Gemini handles multimodal reasoning/text.
</quiz>

<quiz>
When is self-deploying an open-weight model from Model Garden onto dedicated GPUs preferred over MaaS?
- [ ] When you want zero infrastructure operations
- [x] When you need custom serving weights or dedicated/isolated GPU capacity
- [ ] When you only have SQL tables in BigQuery
- [ ] When you only need to translate web pages

Self-deployed endpoints give you control over custom weights, serving engines (such as vLLM), and dedicated/VPC-isolated GPU capacity.
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../../quiz/index.md).

## What to remember for the exam

1. **MaaS** = serverless, pay-per-token, zero GPU management.
2. **Self-deployed** = full control over open-weight models, GPU type, and VPC/isolation, but you manage capacity and scaling.
3. Know the model families: **Gemini** (multimodal reasoning/text), **Imagen** (images), **Veo** (video), **Embeddings** (vector search).

---

{% include-markdown ".partials/subscribe-guides.md" %}
