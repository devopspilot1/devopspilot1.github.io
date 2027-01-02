---
title: "Data & Model Validation Gates & Preprocessing Parity"
description: "Validate dataset schemas and model blessing thresholds in ML pipelines while guaranteeing identical preprocessing between training and serving (PMLE Objective 5.1)."
---

# Data & Model Validation Gates & Preprocessing Parity

← [Back to Domain 5](../index.md)

---

Automated pipelines must **fail fast** if incoming data is corrupt or a newly trained model is worse than the current production champion.

```mermaid
graph LR
    A["New Training Data"] --> B["Data Validation Gate<br/>(Schema / Nulls / Ranges)"]
    B -- Pass --> C["Shared Transform<br/>(Feature Store / BQML TRANSFORM / CPR)"]
    C --> D["Train & Evaluate"]
    D --> E{"Model Blessing Gate<br/>(Challenger > Champion)"}
    E -- Yes --> F["Deploy"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class E route
    class B,C,D,F service
```

---

## 1. Two Mandatory Pipeline Gates

1. **Data Validation Gate (e.g., TensorFlow Data Validation / Great Expectations / custom Python):**
   - Checks required columns, data types, null-rate thresholds, and valid value ranges *before* spending GPU hours training.
2. **Model Validation / Blessing Gate (e.g., TFMA or KFP condition `dsl.If`):**
   - Compares challenger metrics against the production champion **and** checks sliced metrics (e.g., accuracy across regions or user segments), not just overall average!

## 2. Keeping Training & Serving Preprocessing Consistent

- **BigQuery ML `TRANSFORM(...)`:** Embeds SQL feature transformations directly inside the exported model.
- **Vertex AI Feature Store:** Computes features once and serves identical values offline and online.
- **tf.Transform / Scikit-learn `Pipeline` / CPR:** Saves fitted scalers/vocabularies alongside model weights inside one versioned artifact.

---

## Hands-On: Schema Validation Gate & Verified BigQuery ML `TRANSFORM` Parity

First, run a Python schema and null-rate validation gate before training:

```bash
[labuser@container ~]$ cat > data_gate.py << 'EOF'
def validate_batch(rows, max_null_rate=0.10):
    required = {"user_id", "spend", "label"}
    if not rows:
        raise ValueError("Empty dataset")
    if not required.issubset(rows[0].keys()):
        raise ValueError(f"Missing columns: {required - set(rows[0].keys())}")
    null_spend = sum(1 for r in rows if r["spend"] is None)
    rate = null_spend / len(rows)
    if rate > max_null_rate:
        raise ValueError(f"Null rate {rate:.2%} exceeds threshold {max_null_rate:.2%}")
    return True

sample = [{"user_id": 1, "spend": 42.0, "label": 0}, {"user_id": 2, "spend": 18.5, "label": 1}]
print("Data gate passed:", validate_batch(sample))
EOF
[labuser@container ~]$ python3 data_gate.py
Data gate passed: True
```

Notice how `TRANSFORM (ML.STANDARD_SCALER(...) OVER() ...)` inside BigQuery ML guarantees serving inputs receive the exact training scaling statistics (`Gentoo penguin`, probability `0.9938`, verified output from Domain 3's `ML.EXPLAIN_PREDICT` run) without duplicating scaler code in serving pipelines.

---

## 🧠 Quick Quiz - Validation & Parity

<quiz>
Why should a model blessing gate check **sliced metrics** (e.g., per region or device type) in addition to overall accuracy?

- [ ] Overall accuracy is always zero
- [x] A model can improve overall accuracy while severely degrading on an important minority segment
- [ ] Cloud Build requires sliced metrics to build Dockerfiles
- [ ] Sliced metrics replace training datasets

Which BigQuery ML clause automatically applies identical preprocessing during both `ML.TRAIN` and `ML.PREDICT`?

- [ ] `GROUP BY`
- [x] `TRANSFORM(...)`
- [ ] `ORDER BY`
- [ ] `MERGE`
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
