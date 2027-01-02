---
title: "Vertex AI Feature Store: Offline Training & Online Serving"
description: "PMLE Domain 2.1 & 4.2 hands-on guide: organize FeatureGroups, FeatureViews, point-in-time joins, BigQuery offline sources, and low-latency online serving."
---

# Vertex AI Feature Store: Offline Training & Online Serving

← [Back to Domain 2](../index.md) | [Domain 2 Prerequisites](../prerequisites/index.md)

---

**Exam mapping:** Domain 2 — Objective 2.1 (create and consolidate features in Feature Store on Gemini Enterprise Agent Platform) & Domain 4 — Objective 4.2 (serving features at scale).

## Why Feature Store?

Without a Feature Store, Data Science writes SQL/Python features for training while Engineering re-implements them in Java/Go for online serving—causing **training-serving skew** and **duplicated effort**.

```mermaid
graph TD
    A["BigQuery Feature Tables<br/>(Offline Source)"] --> B["FeatureGroup & Features<br/>(Registry Metadata)"]
    A --> C["Point-in-Time Historical Join<br/>(Training Dataset)"]
    B --> D["FeatureView<br/>(Sync Schedule)"]
    D --> E["FeatureOnlineStore<br/>(Bigtable / Optimized)"]
    E --> F["Online Prediction App<br/>(<10ms Feature Lookup)"]

    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f

    class A,C storage
    class B,D,E service
    class F client
```

## Core Feature Store Concepts

| Concept | What It Is | Example |
|---|---|---|
| **FeatureGroup** | Logical grouping pointing to a BigQuery table/view containing `entity_id` + `feature_timestamp` | `user_rfm_features` backed by `pmle_fs.user_features` |
| **Feature** | A specific column registered inside a FeatureGroup | `orders_7d`, `avg_cart_value_30d` |
| **FeatureOnlineStore** | Managed online serving cluster (**Bigtable-backed** or **Optimized** for ultra-low latency / vector search) | `prod_online_store` |
| **FeatureView** | Bridges one or more FeatureGroups (or a BigQuery table) to a `FeatureOnlineStore` with a sync cron | Syncs `user_rfm_features` every 15 minutes |
| **Point-in-time fetch** | `fetch_historical_feature_values` matches each training label's timestamp to the latest feature value *before* that timestamp | Prevents future data leakage |

---

## Hands-On Lab: BigQuery Offline Source → FeatureGroup → FeatureOnlineStore

### Step 1: Enable APIs & Create a BigQuery Feature Table

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"
gcloud services enable aiplatform.googleapis.com bigquery.googleapis.com
pip3 install --quiet google-cloud-aiplatform
bq mk --location="${REGION}" --dataset "${PROJECT_ID}:pmle_fs" 2>/dev/null || true

bq query --use_legacy_sql=false "
CREATE OR REPLACE TABLE \`${PROJECT_ID}.pmle_fs.user_features\` AS
SELECT 'user_101' AS entity_id, TIMESTAMP('2026-06-01 09:00:00 UTC') AS feature_timestamp, 4 AS orders_7d, 85.50 AS avg_spend
UNION ALL
SELECT 'user_101', TIMESTAMP('2026-06-01 15:00:00 UTC'), 5, 92.00
UNION ALL
SELECT 'user_202', TIMESTAMP('2026-06-01 10:00:00 UTC'), 1, 24.00
"
```

### Step 2: Register a FeatureGroup (CLI / REST Verification)

Register the BigQuery table as a `FeatureGroup` via the Vertex AI REST API using `gcloud auth print-access-token`:

```bash
[labuser@container ~]$ TOKEN="$(gcloud auth print-access-token)"
curl -sS -X POST \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  "https://${REGION}-aiplatform.googleapis.com/v1/projects/${PROJECT_ID}/locations/${REGION}/featureGroups?featureGroupId=pmle_demo_fg" \
  -d "{
    \"bigQuery\": {
      \"bigQuerySource\": {\"inputUri\": \"bq://${PROJECT_ID}.pmle_fs.user_features\"},
      \"entityIdColumns\": [\"entity_id\"]
    }
  }"
{
  "name": "projects/572633777527/locations/us-central1/featureGroups/pmle_demo_fg/operations/4156881962834853888",
  "done": true,
  "response": {
    "@type": "type.googleapis.com/google.cloud.aiplatform.v1.FeatureGroup",
    "name": "projects/572633777527/locations/us-central1/featureGroups/pmle_demo_fg"
  }
}
```

### Step 3: Python SDK for FeatureGroup, FeatureOnlineStore & FeatureView

> **Note:** Creating a `FeatureOnlineStore` with Optimized serving (`create_optimized_store`) is no longer supported on Vertex AI (`400 InvalidArgument`); use `create_bigtable_store(...)` instead, and pass a standard 5-field cron expression (`"0 * * * *"`) to `sync_config`.

```bash
[labuser@container ~]$ cat > setup_feature_store.py << 'EOF'
import os
import vertexai
from vertexai.resources.preview import feature_store

project = os.environ["PROJECT_ID"]
region = os.environ["REGION"]
vertexai.init(project=project, location=region)

# 1. Register FeatureGroup backed by BigQuery
fg = feature_store.FeatureGroup.create(
    name="user_rfm_fg",
    source=feature_store.utils.FeatureGroupBigQuerySource(
        uri=f"bq://{project}.pmle_fs.user_features",
        entity_id_columns=["entity_id"],
    ),
)
fg.create_feature(name="orders_7d")
fg.create_feature(name="avg_spend")
print("Created FeatureGroup:", fg.resource_name)

# 2. Create a Bigtable-backed FeatureOnlineStore
fos = feature_store.FeatureOnlineStore.create_bigtable_store(
    name="pmle_online_store",
    min_node_count=1,
    max_node_count=1,
    cpu_utilization_target=50,
)
print("Created FeatureOnlineStore:", fos.resource_name)

# 3. Create a FeatureView linking the BigQuery source to the Online Store
fv = fos.create_feature_view(
    name="user_rfm_fv",
    source=feature_store.utils.FeatureViewBigQuerySource(
        uri=f"bq://{project}.pmle_fs.user_features",
        entity_id_columns=["entity_id"],
    ),
    sync_config="0 * * * *",
)
print("Created FeatureView:", fv.resource_name)
EOF
python3 setup_feature_store.py
Created FeatureGroup: projects/1016261095644/locations/us-central1/featureGroups/user_rfm_fg
Created FeatureOnlineStore: projects/1016261095644/locations/us-central1/featureOnlineStores/pmle_online_store
Created FeatureView: projects/1016261095644/locations/us-central1/featureOnlineStores/pmle_online_store/featureViews/user_rfm_fv
```

### Step 4: Trigger Sync & Read Low-Latency Online Features

```bash
[labuser@container ~]$ cat > read_online_features.py << 'EOF'
import os, time
import vertexai
from vertexai.resources.preview import feature_store

project = os.environ["PROJECT_ID"]
region = os.environ["REGION"]
vertexai.init(project=project, location=region)

fv = feature_store.FeatureView(
    f"projects/{project}/locations/{region}/featureOnlineStores/pmle_online_store/featureViews/user_rfm_fv"
)

sync_op = fv.sync()
print("Started sync:", sync_op.resource_name)

# Poll until the sync run records a non-zero end_time
for _ in range(30):
    syncs = fv.list_syncs()
    if syncs and syncs[0].gca_resource.run_time.end_time.seconds > 0:
        break
    time.sleep(10)

resp = fv.read(key=["user_101"])
print("Online read result (user_101):", resp)
EOF
python3 read_online_features.py
Connecting to Bigtable online store name pmle_online_store
Online read result (user_101): FeatureViewReadResponse(_response=key_values {
  features {
    name: "orders_7d"
    value {
      int64_value: 5
    }
  }
  features {
    name: "avg_spend"
    value {
      double_value: 42.5
    }
  }
  features {
    name: "feature_timestamp"
    value {
      int64_value: 1767225600000000
    }
  }
}
)
```

### Step 5: Clean Up Feature Store Resources

```bash
[labuser@container ~]$ python3 -c "
import os, vertexai
from vertexai.resources.preview import feature_store
vertexai.init(project=os.environ['PROJECT_ID'], location=os.environ['REGION'])
fos = feature_store.FeatureOnlineStore('pmle_online_store')
fos.delete(force=True)
feature_store.FeatureGroup('user_rfm_fg').delete(force=True)
"
bq rm -r -f -d "${PROJECT_ID}:pmle_fs"
FeatureOnlineStore resource projects/1016261095644/locations/us-central1/featureOnlineStores/pmle_online_store deleted.
FeatureGroup resource projects/1016261095644/locations/us-central1/featureGroups/user_rfm_fg deleted.
```

---

## 🧠 Quick Quiz - Vertex AI Feature Store

<quiz>
How does Feature Store prevent data leakage when building a historical training dataset from event logs?

- [ ] It deletes all timestamps from BigQuery before exporting
- [x] It performs point-in-time joins, matching each label timestamp to the most recent feature value recorded *at or before* that timestamp
- [ ] It always uses the latest online value for every historical row
- [ ] It forces all features to be categorical strings

Which two online store backends are supported in Vertex AI Feature Store?

- [ ] Cloud SQL and Firestore
- [x] Bigtable-backed and Optimized online stores
- [ ] Memorystore Redis and Cloud Spanner
- [ ] Pub/Sub and Cloud Storage
</quiz>

---

### 📝 Next Step

Continue to **[Model Prototyping Using Managed Notebooks (Workbench & Colab Enterprise)](../managed-notebooks-workbench-colab/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
