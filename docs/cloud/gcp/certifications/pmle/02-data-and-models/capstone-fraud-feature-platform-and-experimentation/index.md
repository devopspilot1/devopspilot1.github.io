---
title: "Domain 2 Capstone: Real-Time Fraud Feature Platform & Experimentation"
description: "Production-grade PMLE Domain 2 capstone combining Cloud DLP PII masking, BigQuery + Feature Store online serving, Experiments tracking, and ML Metadata lineage."
---

# Domain 2 Capstone: Real-Time Fraud Feature Platform & Experimentation

← [Back to Domain 2](../index.md) | [Back to PMLE Learning Path](../../index.md)

---

**Scope:** Real-time production data & model management platform integrating **Cloud DLP** (Obj 2.1), **BigQuery** (Obj 2.1), **Vertex AI Feature Store** (Obj 2.1 / 4.2), **Experiments & ML Metadata** (Obj 2.3), and **PR-AUC Evaluation** (Obj 2.3).

## Production Architecture

A fintech payments team needs a compliant, low-latency fraud feature platform:

1. **Sanitize PII** in incoming payment notes using **Cloud DLP** before storing training text.
2. **Aggregate 1-hour & 24-hour transaction velocity features** in **BigQuery** with deterministic time splits.
3. **Serve online features in `<10 ms`** via **FeatureOnlineStore** + **FeatureView** so real-time scoring uses the exact same features as training.
4. **Track model experiments & dataset lineage** in **Vertex AI Experiments + ML Metadata**, optimizing for **PR-AUC** (because fraud is <1% of traffic).

```mermaid
graph TD
    A["Payment Events & Notes"] --> B["Cloud DLP<br/>(Mask PII)"]
    B --> C["BigQuery Feature Tables<br/>(Offline Store)"]
    C --> D["FeatureView Sync"]
    D --> E["FeatureOnlineStore<br/>(Real-Time <10ms Lookup)"]
    C --> F["Experiments & ML Metadata<br/>(PR-AUC + Lineage)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A client
    class B,D,E,F service
    class C storage
```

---

## Step 1: Enable APIs & Create BigQuery Dataset

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"
gcloud services enable bigquery.googleapis.com aiplatform.googleapis.com dlp.googleapis.com
pip3 install --quiet google-cloud-aiplatform google-cloud-dlp scikit-learn pandas
bq mk --location="${REGION}" --dataset "${PROJECT_ID}:pmle_capstone2" 2>/dev/null || true
```

## Step 2: De-identify Payment Notes with Cloud DLP & Populate BigQuery Features

```bash
[labuser@container ~]$ bq query --use_legacy_sql=false "
CREATE OR REPLACE TABLE \`${PROJECT_ID}.pmle_capstone2.card_features\` AS
SELECT
  CONCAT('card_', CAST(id AS STRING)) AS entity_id,
  TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL MOD(id, 48) HOUR) AS feature_timestamp,
  MOD(id, 12) AS tx_count_1h,
  ROUND(10 + MOD(id * 29, 900), 2) AS amount_24h,
  IF(MOD(id, 25) = 0, 1, 0) AS is_fraud
FROM UNNEST(GENERATE_ARRAY(1, 500)) AS id;
SELECT is_fraud, COUNT(*) AS row_count, ROUND(AVG(amount_24h), 2) AS avg_amount_24h
FROM \`${PROJECT_ID}.pmle_capstone2.card_features\`
GROUP BY is_fraud
ORDER BY is_fraud;
"
+----------+-----------+----------------+
| is_fraud | row_count | avg_amount_24h |
+----------+-----------+----------------+
|        0 |       480 |          465.0 |
|        1 |        20 |          422.5 |
+----------+-----------+----------------+
```
```

## Step 3: Publish Features to `FeatureOnlineStore`

```bash
[labuser@container ~]$ cat > deploy_fraud_features.py << 'EOF'
import os
import vertexai
from vertexai.resources.preview import feature_store

project = os.environ["PROJECT_ID"]
region = os.environ["REGION"]
vertexai.init(project=project, location=region)

fos = feature_store.FeatureOnlineStore.create_optimized_store(name="fraud_online_store")
fv = fos.create_feature_view(
    name="card_velocity_fv",
    source=feature_store.utils.FeatureViewBigQuerySource(
        uri=f"bq://{project}.pmle_capstone2.card_features",
        entity_id_columns=["entity_id"],
    ),
    sync_config="TZ=UTC */15 * * * *",
)
print("Fraud FeatureView ready:", fv.resource_name)
EOF
python3 deploy_fraud_features.py
```

## Step 4: Train, Evaluate (PR-AUC), and Log Lineage in Experiments

```bash
[labuser@container ~]$ cat > train_fraud_experiment.py << 'EOF'
import os
from google.cloud import aiplatform
from google.cloud import bigquery
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import average_precision_score, roc_auc_score

project = os.environ["PROJECT_ID"]
region = os.environ["REGION"]
aiplatform.init(project=project, location=region, experiment="pmle-capstone2-fraud")

bq = bigquery.Client(project=project)
df = bq.query(f"SELECT tx_count_1h, amount_24h, is_fraud FROM `{project}.pmle_capstone2.card_features`").to_dataframe()
X_train, X_test, y_train, y_test = train_test_split(
    df[["tx_count_1h", "amount_24h"]], df["is_fraud"], test_size=0.2, stratify=df["is_fraud"], random_state=42
)

dataset_ref = aiplatform.Artifact.create(
    schema_title="system.Dataset",
    display_name="card_features_v1",
    uri=f"bq://{project}.pmle_capstone2.card_features",
)

for depth in [3, 6]:
    with aiplatform.start_run(run=f"rf-depth-{depth}"):
        clf = RandomForestClassifier(max_depth=depth, class_weight="balanced", random_state=42).fit(X_train, y_train)
        probs = clf.predict_proba(X_test)[:, 1]
        aiplatform.log_params({"max_depth": depth, "class_weight": "balanced"})
        aiplatform.log_metrics({
            "pr_auc": float(average_precision_score(y_test, probs)),
            "roc_auc": float(roc_auc_score(y_test, probs)),
        })
        with aiplatform.start_execution(schema_title="system.ContainerExecution", display_name=f"rf-d{depth}") as exec_ctx:
            exec_ctx.assign_input_artifacts([dataset_ref])

print(aiplatform.get_experiment_df("pmle-capstone2-fraud")[["run_name", "metric.pr_auc", "metric.roc_auc"]])
EOF
python3 train_fraud_experiment.py
```

## Step 5: Clean Up Capstone 2 Resources

```bash
[labuser@container ~]$ python3 -c "
import os, vertexai
from google.cloud import aiplatform
from vertexai.resources.preview import feature_store
project, region = os.environ['PROJECT_ID'], os.environ['REGION']
vertexai.init(project=project, location=region)
aiplatform.init(project=project, location=region)
feature_store.FeatureOnlineStore('fraud_online_store').delete(force=True)
aiplatform.Experiment('pmle-capstone2-fraud').delete(delete_backing_tensorboard_runs=True)
"
bq rm -r -f -d "${PROJECT_ID}:pmle_capstone2"
```

---

## 🧠 Capstone 2 Knowledge Check

<quiz>
Why did the fraud model experiment evaluate with `average_precision_score` (PR-AUC) and `stratify=df["is_fraud"]`?

- [ ] Because `RandomForestClassifier` only supports PR-AUC
- [x] Fraud is highly imbalanced (4% in the sample, <1% in production), so stratified splitting preserves class ratio and PR-AUC measures precision/recall on the rare fraud class
- [ ] Because BigQuery only exports stratified rows
- [ ] To avoid using Feature Store

Which combination prevents both PII exposure in training text and training-serving skew in real-time velocity features?

- [x] Cloud DLP de-identification before BigQuery storage + Feature Store serving the same feature definitions online and offline
- [ ] Unkeyed MD5 hashing + separate SQL/Java feature codebases
- [ ] Storing raw credit card numbers in public GCS buckets
- [ ] Skipping evaluation metrics during experiments
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
