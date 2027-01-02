---
title: "Model Selection, Interpretability & Tabular Workflows"
description: "Choose between ARIMA, DNNs, GBDTs, AutoML, BigQuery ML, and Custom Training while meeting latency, cost, and interpretability requirements for PMLE Objective 3.1."
---

# Model Selection, Interpretability & Tabular Workflows

← [Back to Domain 3](../index.md)

---

**Exam Objective 3.1** tests your ability to pick the **simplest, most cost-effective model and Google Cloud product** that satisfies accuracy, latency, scale, and interpretability requirements.

```mermaid
graph TD
    A["Business Problem"] --> B{"Data in BigQuery &<br/>Standard ML?"}
    B -- Yes --> C["BigQuery ML<br/>(SQL, Low Ops)"]
    B -- No --> D{"Standard Tabular / Vision / Text<br/>with Fast Time-to-Market?"}
    D -- Yes --> E["Agent Platform AutoML /<br/>Tabular Workflows"]
    D -- No --> F["Custom Training<br/>(PyTorch / XGBoost / JAX)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B,D route
    class C,E,F service
```

---

## 1. Choosing the Right Model Type

| Use Case | Best Model Family | Exam Clue |
|---|---|---|
| **Daily/hourly demand forecasting** | `ARIMA_PLUS` / `ARIMA_PLUS_XREG` | Seasonality, holiday effects, trend + external regressors |
| **Tabular churn / fraud / pricing** | Boosted Trees (XGBoost, LightGBM) or AutoML Tabular | Structured columns, mixed numeric/categorical data |
| **Unstructured audio, vision, complex sequences** | Deep Neural Networks (CNN, Transformer) | Millions of pixels, raw waveforms, custom loss functions |
| **Summarization, classification without labeled data, RAG** | Foundation LLMs (Gemini) | Zero-shot/few-shot reasoning over unstructured text |

## 2. Interpretability vs. Accuracy Trade-off

When regulated industries (healthcare, banking, credit scoring) require **human-understandable explanations**:

- **Inherently Interpretable Models:** Linear/Logistic Regression, shallow Decision Trees — coefficients and rules are directly inspectable.
- **Post-Hoc Explainability:** For Boosted Trees or DNNs, use **Vertex Explainable AI** (Sampled Shapley for tabular, Integrated Gradients / XRAI for images/text) or BigQuery ML `ML.EXPLAIN_PREDICT`.

## 3. BigQuery ML vs. AutoML vs. Tabular Workflows vs. Custom Training

| Product | Best When | Control vs. Effort |
|---|---|---|
| **BigQuery ML** | Data already lives in BigQuery; SQL team; rapid baseline | Lowest effort, SQL-only |
| **AutoML Tabular** | High accuracy needed on tabular data without writing model code | Managed architecture search |
| **Tabular Workflows** | Need AutoML-level tuning *plus* reproducible pipeline visibility, custom splits, and scaling to TBs | Managed pipeline + transparency |
| **Custom Training** | Custom PyTorch/TensorFlow loss, multi-modal inputs, custom architectures | Full code & hardware control |

---

## Hands-On: BigQuery ML Interpretability (`ML.EXPLAIN_PREDICT`) & Model Selection

Run this verified BigQuery ML workflow on the public Palmer Penguins dataset to train a `LOGISTIC_REG` model with in-model `TRANSFORM` scaling and inspect per-prediction feature attributions with `ML.EXPLAIN_PREDICT`:

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
[labuser@container ~]$ bq mk --location=US --dataset "${PROJECT_ID}:pmle_d3_live" 2>/dev/null || true
[labuser@container ~]$ bq query --location=US --use_legacy_sql=false "
CREATE OR REPLACE MODEL \`${PROJECT_ID}.pmle_d3_live.penguin_explain_model\`
TRANSFORM (
  ML.STANDARD_SCALER(culmen_length_mm) OVER() AS scaled_culmen_len,
  ML.STANDARD_SCALER(culmen_depth_mm) OVER() AS scaled_culmen_depth,
  ML.STANDARD_SCALER(flipper_length_mm) OVER() AS scaled_flipper_len,
  island,
  species
)
OPTIONS (
  MODEL_TYPE = 'LOGISTIC_REG',
  INPUT_LABEL_COLS = ['species'],
  DATA_SPLIT_METHOD = 'RANDOM',
  DATA_SPLIT_EVAL_FRACTION = 0.2
) AS
SELECT culmen_length_mm, culmen_depth_mm, flipper_length_mm, island, species
FROM \`bigquery-public-data.ml_datasets.penguins\`
WHERE species IS NOT NULL AND culmen_length_mm IS NOT NULL;
"
[labuser@container ~]$ bq query --location=US --use_legacy_sql=false "
SELECT precision, recall, accuracy, f1_score, roc_auc
FROM ML.EVALUATE(MODEL \`${PROJECT_ID}.pmle_d3_live.penguin_explain_model\`);
"
+-----------+--------+----------+----------+---------+
| precision | recall | accuracy | f1_score | roc_auc |
+-----------+--------+----------+----------+---------+
|       1.0 |    1.0 |      1.0 |      1.0 |     1.0 |
+-----------+--------+----------+----------+---------+
[labuser@container ~]$ bq query --location=US --use_legacy_sql=false "
SELECT predicted_species, probability, top_feature_attributions
FROM ML.EXPLAIN_PREDICT(
  MODEL \`${PROJECT_ID}.pmle_d3_live.penguin_explain_model\`,
  (SELECT 49.5 AS culmen_length_mm, 15.5 AS culmen_depth_mm, 222.0 AS flipper_length_mm, 'Biscoe' AS island),
  STRUCT(3 AS top_k_features)
);
"
+-----------------------------------+--------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
|         predicted_species         |    probability     |                                                                                      top_feature_attributions                                                                                      |
+-----------------------------------+--------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Gentoo penguin (Pygoscelis papua) | 0.9938078883779431 | [{"feature":"scaled_flipper_len","attribution":"1.8582585975198798"},{"feature":"scaled_culmen_depth","attribution":"1.0274159257096003"},{"feature":"island","attribution":"0.9462628257209246"}] |
+-----------------------------------+--------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
[labuser@container ~]$ bq rm -r -f -d "${PROJECT_ID}:pmle_d3_live"
```

Compare model interpretability vs. complexity locally using a simple decision rubric script:

```bash
[labuser@container ~]$ cat > model_selector.py << 'EOF'
def recommend(data_location, modality, custom_loss, interpretability_strict):
    if data_location == "bigquery" and modality == "tabular" and not custom_loss:
        return "BigQuery ML (LOGISTIC_REG / BOOSTED_TREE_CLASSIFIER + ML.EXPLAIN_PREDICT)"
    if modality == "tabular" and not custom_loss:
        return "Agent Platform AutoML / Tabular Workflows"
    if interpretability_strict and custom_loss:
        return "Custom Training + Explainable AI (Sampled Shapley / Integrated Gradients)"
    return "Custom Training on Agent Platform (PyTorch / XGBoost)"

print("Case 1:", recommend("bigquery", "tabular", False, True))
print("Case 2:", recommend("gcs", "image", True, True))
EOF
[labuser@container ~]$ python3 model_selector.py
Case 1: BigQuery ML (LOGISTIC_REG / BOOSTED_TREE_CLASSIFIER + ML.EXPLAIN_PREDICT)
Case 2: Custom Training + Explainable AI (Sampled Shapley / Integrated Gradients)
```

---

## 🧠 Quick Quiz - Model Selection

<quiz>
A bank needs a credit-approval model on 50 GB of data already stored in BigQuery, and regulators require feature-level explanations for every decision. Which option is fastest to implement with built-in explainability?

- [ ] Custom PyTorch transformer on TPU v5p
- [x] BigQuery ML with `ML.EXPLAIN_PREDICT`
- [ ] K-Means clustering on GKE
- [ ] Cloud Run with an uncalibrated LLM

Which product gives you AutoML Tabular quality while exposing the underlying pipeline stages for large-scale auditing and customization?

- [ ] Cloud Functions
- [x] Vertex AI / Agent Platform Tabular Workflows
- [ ] Cloud DNS
- [ ] Cloud Armor

When should you choose ARIMA_PLUS over a custom Deep Neural Network?

- [x] Forecasting univariate or multivariate business time-series with seasonality and holidays
- [ ] Classifying 100,000 high-resolution medical X-ray images
- [ ] Generating SQL queries from natural language prompts
- [ ] Detecting prompt injection in a chatbot
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
