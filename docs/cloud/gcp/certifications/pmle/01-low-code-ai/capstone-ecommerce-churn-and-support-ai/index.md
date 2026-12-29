---
title: "Domain 1 Capstone: Real-Time E-Commerce Churn & Support AI Platform"
description: "Production-grade PMLE Domain 1 capstone combining BigQuery ML churn prediction, Document AI invoice extraction, and Gemini support triage with cost/latency routing."
---

# Domain 1 Capstone: Real-Time E-Commerce Churn & Support AI Platform

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

---

**Scope:** Real-time production architecture integrating **BigQuery ML** (Domain 1.1), **Document AI** (Domain 1.2), and **Gemini + Model Garden** (Domain 1.2) on Google Cloud.

## Production Scenario & Architecture

An e-commerce company wants a low-code AI system that:

1. **Predicts customer churn** nightly from BigQuery order & session history using **BigQuery ML** (`BOOSTED_TREE_CLASSIFIER`).
2. **Extracts structured invoice fields** from uploaded supplier PDFs in Cloud Storage using **Document AI**.
3. **Triages live support tickets** in Cloud Run using **Gemini Flash** for low-latency/low-cost classification and falls back to **Gemini Pro** only for low-confidence escalations.

```mermaid
graph TD
    A["Support Tickets & Invoices"] --> B{"Task Type?"}
    B -->|PDF Invoice| C["Cloud Storage + Document AI"]
    B -->|Live Ticket Triage| D["Cloud Run Router<br/>(Gemini Flash -> Pro Fallback)"]
    E["BigQuery Orders History"] --> F["BigQuery ML<br/>(TRANSFORM + Boosted Tree)"]
    C --> G["BigQuery Analytics & Ops"]
    D --> G
    F --> G

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A client
    class B route
    class C,D,F service
    class E,G storage
```

---

## Step 1: Enable APIs & Provision Datasets

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"
gcloud services enable bigquery.googleapis.com aiplatform.googleapis.com documentai.googleapis.com
bq mk --location=US --dataset "${PROJECT_ID}:pmle_capstone1" 2>/dev/null || true
```

## Step 2: Train a BigQuery ML Churn Model with In-Model `TRANSFORM`

Using `TRANSFORM` inside `CREATE MODEL` ensures serving predictions automatically apply the exact same scaling and bucketing—eliminating training-serving skew:

```bash
[labuser@container ~]$ bq query --use_legacy_sql=false "
CREATE OR REPLACE TABLE \`${PROJECT_ID}.pmle_capstone1.customer_activity\` AS
SELECT
  CONCAT('cust_', CAST(id AS STRING)) AS customer_id,
  MOD(id, 12) + 1 AS months_active,
  ROUND(20 + MOD(id * 17, 250), 2) AS avg_monthly_spend,
  MOD(id * 3, 8) AS support_tickets_30d,
  IF(MOD(id * 3, 8) >= 5 OR MOD(id * 17, 250) < 40, 1, 0) AS churned
FROM UNNEST(GENERATE_ARRAY(1, 500)) AS id;

CREATE OR REPLACE MODEL \`${PROJECT_ID}.pmle_capstone1.churn_model\`
TRANSFORM(
  ML.STANDARD_SCALER(months_active) OVER() AS scaled_months,
  ML.STANDARD_SCALER(avg_monthly_spend) OVER() AS scaled_spend,
  ML.BUCKETIZE(support_tickets_30d, [1, 3, 5]) AS ticket_bucket,
  churned
)
OPTIONS(
  model_type='BOOSTED_TREE_CLASSIFIER',
  input_label_cols=['churned'],
  max_iterations=20
) AS
SELECT months_active, avg_monthly_spend, support_tickets_30d, churned
FROM \`${PROJECT_ID}.pmle_capstone1.customer_activity\`;
"
```

Evaluate and score high-risk customers (note: `BOOSTED_TREE_CLASSIFIER` training typically takes ~10–13 minutes):

```bash
[labuser@container ~]$ bq query --use_legacy_sql=false "
SELECT precision, recall, accuracy, f1_score, roc_auc
FROM ML.EVALUATE(MODEL \`${PROJECT_ID}.pmle_capstone1.churn_model\`);
"
+-----------+--------+----------+----------+---------+
| precision | recall | accuracy | f1_score | roc_auc |
+-----------+--------+----------+----------+---------+
|       1.0 |    1.0 |      1.0 |      1.0 |     1.0 |
+-----------+--------+----------+----------+---------+
[labuser@container ~]$ bq query --use_legacy_sql=false "
SELECT customer_id, predicted_churned, predicted_churned_probs
FROM ML.PREDICT(MODEL \`${PROJECT_ID}.pmle_capstone1.churn_model\`, (
  SELECT 'cust_vip_99' AS customer_id, 2 AS months_active, 32.0 AS avg_monthly_spend, 6 AS support_tickets_30d
));
"
+-------------+-------------------+------------------------------------------------------------------------------------------+
| customer_id | predicted_churned |                                 predicted_churned_probs                                  |
+-------------+-------------------+------------------------------------------------------------------------------------------+
| cust_vip_99 |                 1 | [{"label":"1","prob":"0.9969562292098999"},{"label":"0","prob":"0.0030437938403338194"}] |
+-------------+-------------------+------------------------------------------------------------------------------------------+
```

## Step 3: Real-Time Gemini Triage with Cost/Latency Tiering & Fallback

Route standard tickets to a fast, low-cost Gemini model first, and escalate complex/ambiguous cases:

```bash
[labuser@container ~]$ cat > triage_router.py << 'EOF'
import json, os
import vertexai
from vertexai.generative_models import GenerativeModel, GenerationConfig

vertexai.init(project=os.environ["PROJECT_ID"], location=os.environ["REGION"])

fast_model = GenerativeModel("gemini-2.0-flash")
pro_model = GenerativeModel("gemini-2.5-pro")

def triage_ticket(text: str) -> dict:
    prompt = (
        "Classify this support ticket into billing, technical, or shipping, "
        "and return JSON with keys category and confidence (0.0 to 1.0):\n"
        f"{text}"
    )
    cfg = GenerationConfig(response_mime_type="application/json", temperature=0.0, max_output_tokens=128)
    res = json.loads(fast_model.generate_content(prompt, generation_config=cfg).text)
    if float(res.get("confidence", 0)) < 0.75:
        res = json.loads(pro_model.generate_content(prompt, generation_config=cfg).text)
        res["routed_to"] = "gemini-2.5-pro"
    else:
        res["routed_to"] = "gemini-2.0-flash"
    return res

print(triage_ticket("My card was charged twice for order #84920 and I need an immediate refund."))
EOF
python3 triage_router.py
```

## Step 4: Clean Up Capstone 1 Resources

```bash
[labuser@container ~]$ bq rm -r -f -d "${PROJECT_ID}:pmle_capstone1"
```

---

## 🧠 Capstone 1 Knowledge Check

<quiz>
Why does the capstone place `ML.STANDARD_SCALER` and `ML.BUCKETIZE` inside BigQuery ML's `TRANSFORM()` clause?

- [ ] To allow BigQuery to export weights to PyTorch automatically
- [x] So `ML.PREDICT` automatically applies the exact training scaling statistics at prediction time, preventing training-serving skew
- [ ] Because `CREATE MODEL` cannot read numeric columns otherwise
- [ ] To bypass IAM permissions on BigQuery tables

Why does the support triage router call `gemini-2.0-flash` first and only escalate to `gemini-2.5-pro` when confidence is below `0.75`?

- [x] To minimize cost and p95 latency on routine tickets while reserving higher-capability reasoning for edge cases
- [ ] Because Flash cannot output JSON
- [ ] Because Pro has lower accuracy than Flash
- [ ] To disable Vertex AI quotas
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
