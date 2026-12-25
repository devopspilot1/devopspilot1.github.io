---
title: "Train a Tabular Model with Agent Platform AutoML"
description: "Understand when and how to train managed tabular classification and regression models with Gemini Enterprise Agent Platform AutoML for PMLE Objective 1.1."
---

# Train a Tabular Model with Agent Platform AutoML

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "Prerequisites"
    Review [Domain 1 Prerequisites](../prerequisites/index.md) and [BigQuery ML Classification](../bigquery-ml-classification/index.md) first.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.1 — training models using Agent Platform AutoML.

## 1. BigQuery ML vs. AutoML vs. Custom Training

Choosing the right level of abstraction is a core PMLE exam skill:

| Approach | Best when | Control vs. Effort |
|---|---|---|
| **BigQuery ML** | Data is already in BigQuery and SQL-supported models (`LOGISTIC_REG`, `BOOSTED_TREE`, `ARIMA_PLUS`) meet accuracy needs | Lowest effort, SQL-first |
| **AutoML (Tabular / Image / Text / Video)** | You want higher accuracy via automated feature engineering and neural/ensemble architecture search without writing training code | Low effort, strong managed baseline |
| **Custom Training** | You need custom architectures (PyTorch/TensorFlow/JAX), custom loss functions, or specialized hardware | Highest control, highest engineering effort |

## 2. Architecture

```mermaid
graph TD
    A["BigQuery Table or GCS CSV"] --> B["Managed Tabular Dataset"]
    B --> C["AutoML Training Job (Budget in Node Hours)"]
    C --> D["Evaluated Model + Feature Importance"]
    D --> E["Endpoint (Online) or Batch Prediction"]

    classDef storage fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef client  fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f

    class A,B storage
    class C,D service
    class E client
```

## 3. Core concepts in AutoML Tabular

1. **Managed Dataset:** You point AutoML at a BigQuery table or CSV in Cloud Storage (`gs://...`), and AutoML inspects column types (numeric, categorical, timestamp, text).
2. **Target column & Objective:** You choose the label column and optimization objective (for example, `maximize-au-roc`, `minimize-log-loss`, `minimize-rmse`, or `minimize-mae`).
3. **Data split options:**
   - **Random split** (default 80/10/10 train/validation/test)
   - **Manual split** (you provide a column with `TRAIN`, `VALIDATE`, `TEST`)
   - **Time-based split** (critical when data has a time order to prevent data leakage!)
4. **Training budget:** Measured in **node hours** (minimum 1 node hour for Tabular). Higher budgets let AutoML search more architectures and hyperparameters.
5. **Explainability:** AutoML automatically computes global feature importance and supports online/batch feature attributions.

## 4. Workflow with `gcloud` / Python SDK

Enable the Vertex AI / Agent Platform API:

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"

gcloud services enable aiplatform.googleapis.com --project="$PROJECT_ID"
```

Example Python script using the Google Cloud AI Platform SDK (`google-cloud-aiplatform`) to register a BigQuery table as a Tabular Dataset and launch an AutoML training job:

```python
from google.cloud import aiplatform

aiplatform.init(project="YOUR_PROJECT_ID", location="us-central1")

# 1. Create a managed tabular dataset backed by BigQuery
dataset = aiplatform.TabularDataset.create(
    display_name="iris-tabular-dataset",
    bq_source="bq://bigquery-public-data.ml_datasets.iris",
)

# 2. Define the AutoML Tabular training job
job = aiplatform.AutoMLTabularTrainingJob(
    display_name="iris-automl-classification",
    optimization_prediction_type="classification",
    optimization_objective="minimize-log-loss",
)

# 3. Run training (minimum budget_milli_node_hours = 1000 = 1 node hour)
model = job.run(
    dataset=dataset,
    target_column="species",
    training_fraction_split=0.8,
    validation_fraction_split=0.1,
    test_fraction_split=0.1,
    budget_milli_node_hours=1000,
    model_display_name="iris-automl-model",
)
```

### Chronological (Timestamp-Based) Splitting

For time-ordered business data (such as daily orders, fraud events, or churn records), **random splitting leaks future patterns into training**. Because the Iris dataset above does not have a timestamp column, this separate example uses a churn dataset (`YOUR_PROJECT_ID.churn_lab.customer_churn`) containing `customer_id`, `monthly_spend`, `event_timestamp` (RFC 3339 UTC, e.g., `"2026-06-01T00:00:00Z"`), and `churned`:

```python
# Separate dataset with a timestamp column and churned label
churn_dataset = aiplatform.TabularDataset.create(
    display_name="customer-churn-tabular",
    bq_source="bq://YOUR_PROJECT_ID.churn_lab.customer_churn",
)

churn_job = aiplatform.AutoMLTabularTrainingJob(
    display_name="churn-automl-chronological-job",
    optimization_prediction_type="classification",
    optimization_objective="minimize-log-loss",
)

churn_model = churn_job.run(
    dataset=churn_dataset,
    target_column="churned",
    timestamp_split_column_name="event_timestamp",
    training_fraction_split=0.8,
    validation_fraction_split=0.1,
    test_fraction_split=0.1,
    budget_milli_node_hours=1000,
    model_display_name="churn-automl-chronological",
)
```

!!! warning "Cost awareness"
    AutoML Tabular training bills per node hour (minimum `1000` milli-node-hours = 1 node hour). Always set a clear budget and delete unused Endpoints after testing so idle compute does not continue billing.

## 5. Deploying and predicting

Once trained, you can use the model in two ways:

- **Batch prediction** (`model.batch_predict(...)`): Best for scoring large tables in BigQuery or Cloud Storage asynchronously at lower cost.
- **Online prediction** (`model.deploy(...)` -> `endpoint.predict(...)`): Best for low-latency, real-time single-row requests over HTTPS.

## 6. When to choose AutoML on the PMLE exam

Choose **AutoML** when:

- The team has **labeled data** (tabular, images, text, or video) and wants **high accuracy with minimal ML code**.
- You need **automated feature engineering**, ensembling, and hyperparameter tuning.
- **Data is unstructured** (images, text, video) where BigQuery ML cannot train a vision/NLP classifier from scratch, and prebuilt APIs do not cover your custom labels.

---

## 🧠 Quick Quiz — Agent Platform AutoML

<quiz>
Your dataset contains daily customer churn records with timestamps, and you want to prevent future data from leaking into training. Which AutoML split strategy should you use?
- [ ] Random 80/10/10 split
- [x] Time-based split using the timestamp column
- [ ] K-means clustering split
- [ ] No split (train on 100% of rows)

`timestamp_split_column_name` splits rows chronologically so the model trains on older events and is tested only on newer events.
</quiz>

<quiz>
You need to classify 50,000 product images into 40 custom company-specific categories with minimal ML code. Which service is the best fit?
- [ ] BigQuery ML `LOGISTIC_REG`
- [x] AutoML Image Classification
- [ ] Cloud Translation API
- [ ] `ARIMA_PLUS`

AutoML Image Classification trains a custom vision model on your own labeled images without writing custom neural network training code.
</quiz>

<quiz>
How is an AutoML Tabular training job's search duration configured?
- [ ] Number of epochs only
- [x] Training budget in node hours (`budget_milli_node_hours`)
- [ ] Number of BigQuery slots
- [ ] `DATA_SPLIT_EVAL_FRACTION`

AutoML Tabular uses `budget_milli_node_hours` (minimum `1000` = 1 node hour) to control how long it searches architectures and hyperparameters.
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../../quiz/index.md).

## What to remember for the exam

1. AutoML bridges the gap between SQL-only BigQuery ML and full custom training.
2. Use **time-based splits** for time-ordered data to prevent leakage.
3. Use **batch prediction** for large offline scoring and **Endpoints** for real-time low-latency inference.

---

{% include-markdown ".partials/subscribe-guides.md" %}
