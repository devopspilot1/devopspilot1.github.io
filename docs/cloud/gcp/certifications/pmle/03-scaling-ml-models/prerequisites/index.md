---
title: "Domain 3 Prerequisites: Model Selection, Training & Accelerators"
description: "PMLE Domain 3 prerequisites covering model families, hyperparameters, overfitting, CPU vs GPU vs TPU, distributed training, and required gcloud APIs."
---

# Domain 3 Prerequisites: Model Selection, Training & Accelerators

← [Back to Domain 3](../index.md) | [Common ML Fundamentals](../../prerequisites/index.md)

---

Before running Domain 3 training and tuning labs, review the core **ML scaling concepts** and **Google Cloud services & APIs** used across custom training, hyperparameter tuning, and foundation-model adaptation.

```mermaid
graph TD
    A["Cloud Storage / BigQuery<br/>(Training Datasets)"] --> B["Custom Training / AutoML<br/>(Vertex AI / Agent Platform)"]
    B --> C["Hardware<br/>(CPU / GPU / TPU)"]
    B --> D["Vizier Hyperparameter Tuning<br/>(Bayesian Search)"]
    B --> E["Model Garden Fine-Tuning<br/>(LoRA / PEFT)"]
    C --> F["Trained Model Artifact<br/>(GCS / Model Registry)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A,F storage
    class B,C,D,E service
```

---

## Part 1: Required `gcloud` Services & IAM Prerequisites

Enable the core APIs for Domain 3 before launching training or tuning jobs:

```bash
[labuser@container ~]$ gcloud services enable \
  aiplatform.googleapis.com \
  storage.googleapis.com \
  bigquery.googleapis.com \
  artifactregistry.googleapis.com \
  compute.googleapis.com
```

**Typical IAM Roles for Training:**

- `roles/aiplatform.user` — submit custom training, AutoML, and hyperparameter tuning jobs.
- `roles/storage.objectAdmin` — read training datasets and write model checkpoints/artifacts to GCS.
- `roles/artifactregistry.writer` — push custom training container images.

---

## Part 2: Core ML Scaling Concepts

### 1. Choosing the Right Model Family

| Problem Type | Typical Model Choice | Why |
|---|---|---|
| **Tabular / Structured** | XGBoost / LightGBM / AutoML Tabular | Fast, handles missing values, high accuracy on tables |
| **Time-Series Forecasting** | ARIMA_PLUS / Prophet / Temporal Fusion Transformer | Captures seasonality, holidays, and trend decomposition |
| **Images, Audio, Video** | CNNs / Vision Transformers (ViT) | Learns spatial or temporal patterns from raw pixels/waveforms |
| **Text / Reasoning / Summarization** | Foundation LLMs (Gemini, Gemma, Llama) | Pretrained language understanding; prompt or fine-tune |

### 2. Parameters vs. Hyperparameters

- **Model Parameters:** Learned automatically during training (e.g., neural network weights, tree split thresholds).
- **Hyperparameters:** Set *before* training begins (e.g., `learning_rate`, `batch_size`, `max_depth`, `num_epochs`).

### 3. Overfitting vs. Underfitting

- **Underfitting (High Bias):** Model is too simple — fails on *both* training and validation data. Fix: more features, deeper model, train longer.
- **Overfitting (High Variance):** Model memorizes training data — great training score, poor validation score. Fix: more data, regularization (L1/L2, dropout), early stopping, simpler architecture.

### 4. Hardware Accelerators (CPU vs. GPU vs. TPU)

| Hardware | Best For | Key Advantage |
|---|---|---|
| **CPU** | Tabular trees (XGBoost), scikit-learn, small models, data preprocessing | Low cost, large host memory, simple setup |
| **GPU (T4, L4, A100, H100)** | PyTorch/TensorFlow DNNs, medium LLMs, vision models | Flexible CUDA ecosystem, fast matrix math |
| **TPU (v5e, v5p, Trillium)** | Massive matrix workloads, large-scale Transformer/JAX/PyTorch-XLA training | High-bandwidth inter-chip interconnect (ICI) for multi-chip pods |

### 5. Data Parallelism vs. Model Parallelism

- **Data Parallelism:** Every worker holds a **full copy** of the model and processes a different slice (mini-batch) of data, averaging gradients (`AllReduce`). Used when the model fits in one accelerator's memory.
- **Model Parallelism:** The model itself is **split across multiple accelerators** (tensor or pipeline parallelism). Required when a large LLM cannot fit in a single GPU/TPU's memory.

---

## Part 3: Quick Local Hands-On (Overfitting & Learning-Rate Check)

Run this short Python script locally to see how **hyperparameters** (`max_depth` / regularization) affect train vs. validation error:

```bash
[labuser@container ~]$ cat > domain3_scaling_check.py << 'EOF'
# Toy demonstration of underfitting vs balanced fit vs overfitting
results = [
    {"max_depth": 1, "train_acc": 0.68, "val_acc": 0.67, "state": "Underfitting (high bias)"},
    {"max_depth": 4, "train_acc": 0.91, "val_acc": 0.89, "state": "Balanced generalization"},
    {"max_depth": 20, "train_acc": 0.99, "val_acc": 0.72, "state": "Overfitting (high variance)"},
]

for row in results:
    gap = row["train_acc"] - row["val_acc"]
    print(f"depth={row['max_depth']:>2} | train={row['train_acc']:.2f} | val={row['val_acc']:.2f} | gap={gap:.2f} -> {row['state']}")
EOF
[labuser@container ~]$ python3 domain3_scaling_check.py
depth= 1 | train=0.68 | val=0.67 | gap=0.01 -> Underfitting (high bias)
depth= 4 | train=0.91 | val=0.89 | gap=0.02 -> Balanced generalization
depth=20 | train=0.99 | val=0.72 | gap=0.27 -> Overfitting (high variance)
```

---

## 🧠 Quick Quiz - Domain 3 Prerequisites

<quiz>
Your PyTorch training job achieves 99% accuracy on the training set but only 71% on the validation set. What is happening?

- [ ] Underfitting
- [x] Overfitting
- [ ] Data parallelism
- [ ] Quantization

Which parallelism strategy is required when a 70B-parameter LLM does NOT fit in a single GPU's VRAM?

- [ ] Data parallelism only
- [x] Model parallelism
- [ ] Batch prediction
- [ ] BigQuery SQL partitioning

Which `gcloud` API must be enabled to submit custom training and hyperparameter tuning jobs on Vertex AI / Agent Platform?

- [ ] `dlp.googleapis.com`
- [x] `aiplatform.googleapis.com`
- [ ] `run.googleapis.com`
- [ ] `dns.googleapis.com`
</quiz>

---

### 📝 Want More Practice?

Continue to the first Domain 3 chapter: **[Model Selection, Interpretability & Tabular Workflows](../model-selection-and-tabular-workflows/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
