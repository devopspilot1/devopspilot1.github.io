---
title: "Domain 2 Prerequisites: ML Data, Python, and GCP Services"
description: "A beginner-friendly guide to Domain 2 ML concepts (data formats, leakage, training-serving skew, PII, lineage) and GCP services (GCS, BigQuery, Dataflow, Dataproc, Feature Store, Workbench, DLP)."
---

# Domain 2 Prerequisites: ML Data, Python, and GCP Services

← [Back to Domain 2](../index.md) | [Common ML Fundamentals](../../prerequisites/index.md)

---

Before diving into Domain 2 hands-on labs, this guide explains every core **ML data concept** and **Google Cloud service** you will use—with plain-English definitions and small runnable examples.

```mermaid
graph TD
    A["Raw Data<br/>(CSV / Logs / Images)"] --> B["Cloud Storage & BigQuery"]
    B --> C["Preprocess & Mask PII<br/>(SQL / Dataflow / DLP)"]
    C --> D["Feature Store<br/>(Offline + Online)"]
    D --> E["Workbench / Colab<br/>(PyTorch / scikit-learn)"]
    E --> F["Experiments & ML Metadata"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A client
    class B,D storage
    class C,E,F service
```

---

## Part 1: Core ML Data & MLOps Terms (With Examples)

### 1. Data Modalities & File Formats

| Term | Meaning | Example |
|---|---|---|
| **Tabular data** | Rows and columns (like a spreadsheet) | Customer ID, age, monthly spend, churn label |
| **Unstructured data** | Text, images, audio, or video without fixed columns | Support tickets, product photos, PDF invoices |
| **Parquet** | Compressed, **columnar** file format for analytics & ML | Reads only 3 needed columns out of 200 in seconds |
| **TFRecord** | Binary sequence-of-records format optimized for TensorFlow/PyTorch streaming | Streams millions of images from GCS without opening millions of tiny files |

### 2. Data Leakage (Target Leakage)

**Definition:** Using information during training that would **not** be available at prediction time. The model looks great in testing and fails in production.

**Example:** Suppose you want to predict whether an online order will be canceled. If you include the column `refund_issued_date` in training, the model gets 99% accuracy—because refunds only happen *after* cancellation! At checkout time, `refund_issued_date` does not exist yet.

### 3. Training-Serving Skew

**Definition:** A mismatch between how features are computed during **training** versus during **online serving**.

**Example:** During training, your notebook normalizes `price` by dividing by the training dataset's mean (`$50`). During serving, a microservice forgets to divide and passes raw `price` (`$120`). Model accuracy collapses silently.

!!! tip "How GCP solves this"
    **Feature Store** (and `TRANSFORM` clauses in BigQuery ML / preprocessing pipelines) computes and serves the exact same feature definitions for both training and serving.

### 4. Point-in-Time Correctness

**Definition:** Joining historical features as of the exact timestamp of an event, without accidentally peeking into the future.

**Example:** A user makes a purchase at `10:00 AM`. To build training data, you must fetch the user's `7_day_spend` as of `09:59 AM`, **not** their total at the end of the day.

### 5. PII & Quasi-Identifiers

- **Direct PII (Personally Identifiable Information):** Directly identifies a person (`email`, `phone_number`, `SSN`, `full_name`).
- **Quasi-identifier:** Harmless alone, but identifies someone when combined (`zip_code` + `birth_date` + `gender`).
- **k-Anonymity:** A dataset satisfies *k*-anonymity if every combination of quasi-identifiers appears in at least *k* rows (e.g., generalizing exact age `34` to `30-39`).

### 6. Experiment Tracking vs. Lineage (ML Metadata)

- **Experiment Tracking:** Logging hyperparameters (`learning_rate=0.01`), metrics (`roc_auc=0.91`), and run comparisons so a team can pick the best model.
- **Lineage:** Recording the full chain of *which dataset snapshot* + *which code* + *which preprocessing job* produced *which model artifact*.

### 7. LLM-as-a-Judge

**Definition:** Using a strong foundation model (such as Gemini) with a clear rubric to score outputs from another generative AI model on dimensions like **groundedness**, **relevance**, and **safety** when exact string matching fails.

---

## Part 2: Google Cloud Services Used in Domain 2

| GCP Service | Role in Domain 2 | When to Choose It |
|---|---|---|
| **Cloud Storage (GCS)** | Object storage for raw files, images, Parquet, TFRecords, model artifacts | Unstructured data, training checkpoints, pipeline staging |
| **BigQuery** | Serverless SQL data warehouse | Structured/tabular data exploration, SQL preprocessing, offline feature tables |
| **Dataflow (Apache Beam)** | Fully managed unified **batch + streaming** processing | Complex row/text/image transforms at scale, streaming window aggregations |
| **Dataproc (Apache Spark)** | Managed Spark/Hadoop clusters (or Serverless Spark) | Existing PySpark/Spark SQL jobs or heavy distributed dataframe pipelines |
| **Sensitive Data Protection (Cloud DLP)** | Managed PII discovery, redaction, masking, tokenization | Scanning GCS/BigQuery for PII and de-identifying before ML training |
| **Vertex AI / Agent Platform Feature Store** | Centralized feature repository with offline & low-latency online serving | Sharing reusable features across teams and preventing training-serving skew |
| **Workbench & Colab Enterprise** | Managed Jupyter notebooks with IAM, VPC, and Git integration | Secure, collaborative prototyping in PyTorch, scikit-learn, and JAX |
| **Experiments & ML Metadata** | Managed run comparison + artifact/lineage graph | Tracking parameters, metrics, datasets, and model provenance |

---

## Part 3: Quick Local Hands-On (Python & Data Prep Basics)

Run this short Python script locally to practice **train/test splitting**, **missing-value imputation**, and **detecting training-serving skew** before touching GCP services:

```bash
[labuser@container ~]$ cat > domain2_prep_check.py << 'EOF'
import statistics

# Toy tabular dataset: (monthly_spend, support_tickets, churned)
rows = [
    (45.0, 1, 0),
    (None, 4, 1),   # missing value in monthly_spend
    (120.0, 0, 0),
    (15.0, 6, 1),
    (80.0, 1, 0),
    (20.0, 5, 1),
]

# 1. Split first (never compute imputation stats across test data -> prevents leakage!)
train_rows = rows[:4]
test_rows = rows[4:]

# 2. Compute training mean ONLY on train_rows
valid_spends = [r[0] for r in train_rows if r[0] is not None]
train_mean = statistics.mean(valid_spends)
print(f"Training mean spend: ${train_mean:.2f}")

# 3. Apply the SAME training mean to both train and test (prevents training-serving skew)
clean_train = [(train_mean if r[0] is None else r[0], r[1], r[2]) for r in train_rows]
clean_test = [(train_mean if r[0] is None else r[0], r[1], r[2]) for r in test_rows]
print("Clean train sample:", clean_train[1])
print("Clean test sample :", clean_test[0])
EOF
python3 domain2_prep_check.py
Training mean spend: $60.00
Clean train sample: (60.0, 4, 1)
Clean test sample : (80.0, 1, 0)
```

---

## 🧠 Quick Quiz - Domain 2 Prerequisites

<quiz>
Why should you split your dataset into training and test sets *before* calculating the mean for missing-value imputation?

- [ ] Because Python cannot calculate means on large datasets
- [x] To prevent data leakage from the test set into the training transformation
- [ ] Because BigQuery only supports imputation on split tables
- [ ] To reduce Cloud Storage egress charges

Which Google Cloud service provides unified managed **batch and streaming** data preprocessing using Apache Beam?

- [ ] BigQuery ML
- [ ] Cloud Build
- [x] Dataflow
- [ ] Artifact Registry

What problem does Feature Store primarily solve when serving real-time predictions?

- [ ] Automatic GPU driver installation
- [x] Training-serving skew and duplicated feature engineering across teams
- [ ] Generating SQL schemas from raw PNG images
- [ ] Replacing Cloud IAM permissions
</quiz>

---

### 📝 Want More Practice?

Continue to the first Domain 2 hands-on guide: **[Data Exploration & Preprocessing: BigQuery, Dataflow, and Spark](../data-preprocessing-bigquery-dataflow-spark/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
