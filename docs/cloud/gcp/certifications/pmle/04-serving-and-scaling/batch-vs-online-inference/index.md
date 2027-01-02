---
title: "Batch vs. Online Inference & Service Selection"
description: "Choose between Agent Platform Endpoints, Batch Prediction, BigQuery ML, Cloud Run, and GKE for model serving in PMLE Objective 4.1."
---

# Batch vs. Online Inference & Service Selection

← [Back to Domain 4](../index.md)

---

**Exam Objective 4.1** focuses on picking the right Google Cloud serving runtime based on latency, concurrency, payload size, and cost.

```mermaid
graph TD
    A["Inference Requirement"] --> B{"Real-Time ms<br/>Response?"}
    B -- No --> C["Batch Prediction<br/>(Agent Platform Batch / BQML ML.PREDICT)"]
    B -- Yes --> D{"GPU/TPU or Managed<br/>Model Monitoring Needed?"}
    D -- Yes --> E["Agent Platform Online Endpoint"]
    D -- No --> F{"Scale-to-Zero HTTP<br/>or Full K8s Control?"}
    F -- Scale-to-Zero --> G["Cloud Run"]
    F -- Full K8s Control --> H["GKE (Triton / vLLM)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B,D,F route
    class C,E,G,H service
```

---

## Service Comparison Matrix

| Service | Best When | Watch Out For |
|---|---|---|
| **Agent Platform Online Endpoint** | Managed autoscaling, traffic splitting, Model Monitoring, Explainable AI, GPU/TPU | Minimum 1 replica when GPU/dedicated nodes are active |
| **Agent Platform Batch Prediction** | Large offline scoring (millions of rows/images) stored in GCS or BigQuery | Not suitable for interactive user requests |
| **BigQuery `ML.PREDICT`** | Data + model already in BigQuery, zero data movement | Higher latency (~seconds); not for <50 ms API calls |
| **Cloud Run** | Lightweight CPU models (scikit-learn, small ONNX) with spiky traffic & scale-to-zero | Cold starts if model weights are huge; limited GPU regions |
| **GKE (with Triton / vLLM)** | Multi-model GPU sharing, custom sidecars, existing Kubernetes platform | Higher operational management than managed Endpoints |

---

## Hands-On: Submit a Batch Prediction Job (`gcloud`)

```bash
[labuser@container ~]$ gcloud ai batch-prediction-jobs create \
  --region=us-central1 \
  --display-name=nightly-churn-batch \
  --model=projects/PROJECT_ID/locations/us-central1/models/MODEL_ID \
  --gcs-source=gs://BUCKET/batch/inputs.jsonl \
  --gcs-destination-prefix=gs://BUCKET/batch/outputs/ \
  --machine-type=n1-standard-4 \
  --starting-replica-count=2 \
  --max-replica-count=10
```

---

## 🧠 Quick Quiz - Batch vs Online Inference

<quiz>
A marketing team scores 12 million customer records once every night at 2:00 AM and writes scores back to BigQuery. Which option is most cost-effective?

- [ ] 10-replica GPU online endpoint running 24/7
- [x] Batch Prediction job (or BigQuery `ML.PREDICT`) that spins up, scores, and terminates
- [ ] Cloud Run with `min-instances=10`
- [ ] Manual notebook execution

Why might you serve a lightweight scikit-learn classifier on Cloud Run instead of GKE?

- [x] Serverless scale-to-zero, zero cluster management, and simple HTTPS container deployment
- [ ] Cloud Run supports TPU v5p pods
- [ ] Cloud Run automatically configures Vertex Model Monitoring
- [ ] GKE does not support Docker containers
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
