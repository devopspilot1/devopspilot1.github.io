---
title: "Domain 4 Prerequisites: Inference, Containers & Serving Scale"
description: "PMLE Domain 4 prerequisites covering batch vs online inference, latency/throughput, containers, Model Registry, public vs private endpoints, and gcloud APIs."
---

# Domain 4 Prerequisites: Inference, Containers & Serving Scale

← [Back to Domain 4](../index.md) | [Common ML Fundamentals](../../prerequisites/index.md)

---

Before deploying models in Domain 4, review the **serving terminology** and **Google Cloud APIs** used for Model Registry, Endpoints, Cloud Run, and GKE inference.

```mermaid
graph TD
    A["Trained Model<br/>(GCS / SavedModel / .pt)"] --> B["Model Registry<br/>(Versioned & Aliased)"]
    B --> C["Batch Prediction<br/>(Async BigQuery / GCS)"]
    B --> D["Online Endpoint<br/>(Public or Private PSC)"]
    B --> E["Custom Container<br/>(Cloud Run / GKE)"]

    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A storage
    class B,C,D,E service
```

---

## Part 1: Required `gcloud` Services

```bash
[labuser@container ~]$ gcloud services enable \
  aiplatform.googleapis.com \
  artifactregistry.googleapis.com \
  run.googleapis.com \
  container.googleapis.com \
  compute.googleapis.com
```

---

## Part 2: Core Serving Concepts

### 1. Batch vs. Online Inference

| Dimension | Batch Prediction | Online Prediction |
|---|---|---|
| **Latency requirement** | Minutes to hours (async) | Milliseconds (real-time HTTP/gRPC) |
| **Input source** | BigQuery tables or JSONL/CSV in Cloud Storage | Single or micro-batch JSON requests |
| **Cost profile** | Pay only while batch job runs; scales to zero | Persistent endpoint nodes (`min_replica_count >= 1`) or Cloud Run scale-to-zero |
| **Example** | Nightly churn scoring for 5M users | Real-time fraud check during checkout |

### 2. Latency Metrics (p50 vs. p95 vs. p99)

- **p50 (Median):** Half of requests are faster than this.
- **p95 / p99 (Tail Latency):** 95% or 99% of requests complete within this bound. Production SLAs almost always target **p95/p99** rather than average latency because averages hide slow outliers (e.g., cold starts or GC pauses).

### 3. Prebuilt vs. Custom Serving Containers

- **Prebuilt Containers:** Ready-to-use Google containers for TensorFlow, PyTorch, XGBoost, and scikit-learn.
- **Custom Containers:** Needed when you run custom preprocessing/postprocessing libraries, custom FastAPI/Triton servers, or unsupported frameworks. Must expose `/health` and `/predict` on `AIP_HTTP_PORT` (default `8080`).

### 4. Public vs. Private Endpoints

- **Public Endpoint:** Accessible over HTTPS with IAM/OAuth authentication.
- **Private Endpoint (VPC Peering or Private Service Connect / PSC):** Traffic never leaves Google's private VPC network — required for regulated healthcare/finance workloads or VPC Service Controls perimeters.

---

## Part 3: Quick Local Hands-On (Serving Latency & Throughput Check)

```bash
[labuser@container ~]$ cat > domain4_serving_check.py << 'EOF'
latencies_ms = [12, 15, 14, 18, 13, 16, 19, 14, 15, 145]  # 10th request had a cold start!
sorted_lat = sorted(latencies_ms)
mean_ms = sum(sorted_lat) / len(sorted_lat)
p50 = sorted_lat[int(0.50 * len(sorted_lat)) - 1]
p95 = sorted_lat[int(0.95 * len(sorted_lat)) - 1]

print(f"mean={mean_ms:.1f}ms | p50={p50}ms | p95={p95}ms")
EOF
[labuser@container ~]$ python3 domain4_serving_check.py
mean=28.1ms | p50=15ms | p95=19ms
```

---

## 🧠 Quick Quiz - Domain 4 Prerequisites

<quiz>
An e-commerce site needs fraud predictions within 40 ms while a customer clicks "Pay". Which inference mode should you choose?

- [ ] Nightly BigQuery batch prediction
- [x] Online prediction endpoint
- [ ] Cloud Scheduler + Dataflow batch job
- [ ] Manual CSV export

Which two HTTP routes must a Vertex AI / Agent Platform custom prediction container implement?

- [ ] `/login` and `/metrics`
- [x] A health route (e.g., `/health`) and a predict route (e.g., `/predict`)
- [ ] `/train` and `/export`
- [ ] `/graphql` and `/ws`

Which endpoint type keeps prediction traffic entirely inside your VPC without traversing the public internet?

- [ ] Cloud CDN endpoint
- [x] Private endpoint using VPC Peering or Private Service Connect (PSC)
- [ ] Public regional endpoint with default firewall
- [ ] Cloud Storage signed URL
</quiz>

---

### 📝 Want More Practice?

Continue to: **[Batch vs. Online Inference & Service Selection](../batch-vs-online-inference/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
