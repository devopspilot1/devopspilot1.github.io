---
title: "BigQuery ML: Feature Engineering and Feature Selection"
description: "Use BigQuery ML TRANSFORM clauses, preprocessing functions, and ML.FEATURE_INFO to engineer and select features for PMLE Objective 1.1."
---

# BigQuery ML: Feature Engineering and Feature Selection

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "Prerequisites"
    Review [Domain 1 Prerequisites](../prerequisites/index.md) and complete the [BigQuery ML Classification Lab](../bigquery-ml-classification/index.md) first.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.1 — performing feature engineering and feature selection in BigQuery ML.

## 1. Why `TRANSFORM` in BigQuery ML matters

In ML, **training-serving skew** happens when data is transformed one way during training and a different way during prediction.

BigQuery ML solves this with the **`TRANSFORM(...)`** clause inside `CREATE MODEL`:

- Any transformation defined in `TRANSFORM(...)` is **saved inside the model**.
- When you call `ML.PREDICT` or `ML.EVALUATE` on raw input columns later, BigQuery ML **automatically applies the exact same transformations**.

## 2. Architecture

```mermaid
graph TD
    A["Raw BigQuery Table"] --> B["TRANSFORM Clause"]
    B --> C["Model Weights + Saved Preprocessing"]
    D["New Raw Input"] --> C
    C --> E["Consistent ML.PREDICT Output"]

    classDef storage fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef route   fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef client  fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f

    class A storage
    class B route
    class C service
    class D,E client
```

## 3. Common BigQuery ML preprocessing functions

| Function | Purpose | Example |
|---|---|---|
| `ML.STANDARD_SCALER(col)` | Scales numeric values to mean 0, std 1 | `ML.STANDARD_SCALER(culmen_length_mm)` |
| `ML.MIN_MAX_SCALER(col)` | Scales numeric values to `[0, 1]` | `ML.MIN_MAX_SCALER(flipper_length_mm)` |
| `ML.BUCKETIZE(col, bounds)` | Converts a continuous number into buckets | `ML.BUCKETIZE(age, [18, 30, 50])` |
| `ML.QUANTILE_BUCKETIZE(col, n)` | Splits numeric values into `n` equal-count buckets | `ML.QUANTILE_BUCKETIZE(income, 5)` |
| `ML.ONE_HOT_ENCODER(col)` | Encodes categorical values into binary vectors | `ML.ONE_HOT_ENCODER(island)` |
| `ML.FEATURE_CROSS(STRUCT(...))` | Combines two+ categorical features to capture interactions | `ML.FEATURE_CROSS(STRUCT(island, sex))` |

## 4. Hands-on: train a model with `TRANSFORM`

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export DATASET_ID="pmle_lab"
export LOCATION="US"

bq mk --dataset --location="$LOCATION" "$PROJECT_ID:$DATASET_ID" 2>/dev/null || true
```

Create a classifier that scales numeric columns, crosses `island` and `sex`, and saves those transformations inside the model:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_lab.penguin_species_transformed`
TRANSFORM (
  ML.STANDARD_SCALER(culmen_length_mm) OVER () AS scaled_culmen_len,
  ML.STANDARD_SCALER(culmen_depth_mm) OVER () AS scaled_culmen_depth,
  ML.STANDARD_SCALER(flipper_length_mm) OVER () AS scaled_flipper_len,
  ML.FEATURE_CROSS(STRUCT(island, sex)) AS island_sex_cross,
  species
)
OPTIONS (
  MODEL_TYPE = 'LOGISTIC_REG',
  INPUT_LABEL_COLS = ['species'],
  DATA_SPLIT_METHOD = 'RANDOM',
  DATA_SPLIT_EVAL_FRACTION = 0.2
) AS
SELECT
  culmen_length_mm,
  culmen_depth_mm,
  flipper_length_mm,
  island,
  sex,
  species
FROM
  `bigquery-public-data.ml_datasets.penguins`
WHERE
  species IS NOT NULL
  AND culmen_length_mm IS NOT NULL;
SQL
```

Notice what happens when you predict with **raw** values — you do not need to manually compute `STANDARD_SCALER` or `FEATURE_CROSS` again:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT *
FROM ML.PREDICT(
  MODEL `pmle_lab.penguin_species_transformed`,
  (
    SELECT
      39.1 AS culmen_length_mm,
      18.7 AS culmen_depth_mm,
      181.0 AS flipper_length_mm,
      'Torgersen' AS island,
      'MALE' AS sex
  )
);
SQL
```

**Output (observed):**

```text
+-------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------+-----------------+-------------------+-----------+------+
|          predicted_species          |                                                                                                           predicted_species_probs                                                                                                           | culmen_length_mm | culmen_depth_mm | flipper_length_mm |  island   | sex  |
+-------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------+-----------------+-------------------+-----------+------+
| Adelie Penguin (Pygoscelis adeliae) | [{"label":"Adelie Penguin (Pygoscelis adeliae)","prob":"0.9994090458613317"},{"label":"Chinstrap penguin (Pygoscelis antarctica)","prob":"5.2459785559512E-4"},{"label":"Gentoo penguin (Pygoscelis papua)","prob":"6.635628307301867E-5"}] |             39.1 |            18.7 |             181.0 | Torgersen | MALE |
+-------------------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+------------------+-----------------+-------------------+-----------+------+
```

## 5. Inspect features and feature importance

Use `ML.FEATURE_INFO` to inspect input feature statistics (null counts, min/max, distinct categories):

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT *
FROM ML.FEATURE_INFO(MODEL `pmle_lab.penguin_species_transformed`);
SQL
```

**Output (observed):**

```text
+-------------------+-------+-------+--------------------+--------+--------------------+----------------+------------+-----------+
|       input       |  min  |  max  |        mean        | median |       stddev       | category_count | null_count | dimension |
+-------------------+-------+-------+--------------------+--------+--------------------+----------------+------------+-----------+
| sex               |  NULL |  NULL |               NULL |   NULL |               NULL |              3 |          5 |      NULL |
| culmen_depth_mm   |  13.1 |  21.2 | 17.173431734317337 |   17.3 | 1.9372839984609678 |           NULL |          0 |      NULL |
| culmen_length_mm  |  32.1 |  59.6 |  43.77822878228784 |   43.6 |   5.53550879250582 |           NULL |          0 |      NULL |
| flipper_length_mm | 172.0 | 230.0 |  200.2804428044281 |  196.0 |  14.15295890367538 |           NULL |          0 |      NULL |
| island            |  NULL |  NULL |               NULL |   NULL |               NULL |              3 |          0 |      NULL |
+-------------------+-------+-------+--------------------+--------+--------------------+----------------+------------+-----------+
```

For feature selection and explainability:

- **L1 regularization (`L1_REG`)** in linear/logistic regression pushes weak feature weights toward zero, effectively performing feature selection.
- **`ML.WEIGHTS`** inspects learned weights for linear models.
- **`ML.FEATURE_IMPORTANCE`** (for tree-based models like `BOOSTED_TREE_CLASSIFIER`) ranks which features contributed most to splits.
- **`ML.EXPLAIN_PREDICT`** returns per-prediction feature attributions alongside the predicted value.

## 6. Cleanup

```bash
bq rm -r -f -d "$PROJECT_ID:$DATASET_ID"
```

---

## 🧠 Quick Quiz — Feature Engineering in BigQuery ML

<quiz>
What is the primary benefit of placing preprocessing inside a `TRANSFORM` clause in `CREATE MODEL`?
- [ ] It makes BigQuery storage free
- [x] It prevents training-serving skew by automatically applying the same preprocessing during `ML.PREDICT`
- [ ] It skips the need for a label column
- [ ] It forces BigQuery to use GPUs

`TRANSFORM(...)` saves the exact scaling/encoding statistics inside the model artifact so `ML.EVALUATE` and `ML.PREDICT` apply identical transforms automatically.
</quiz>

<quiz>
Which BigQuery ML function combines two categorical columns into a single interaction feature?
- [ ] `ML.BUCKETIZE`
- [ ] `ML.STANDARD_SCALER`
- [x] `ML.FEATURE_CROSS`
- [ ] `ML.FORECAST`

`ML.FEATURE_CROSS(STRUCT(col1, col2))` creates a combined interaction feature so linear models can learn joint patterns.
</quiz>

<quiz>
Which regularization option in `LOGISTIC_REG` encourages sparse weights (driving less useful features toward zero)?
- [x] `L1_REG`
- [ ] `AUTO_ARIMA`
- [ ] `NUM_CLUSTERS`
- [ ] `EARLY_STOP`

L1 regularization (`L1_REG`) penalizes the absolute size of weights, pushing weak or redundant feature weights to zero for implicit feature selection.
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../../quiz/index.md).

## What to remember for the exam

1. Always prefer `TRANSFORM(...)` over ad-hoc preprocessing in separate SQL queries so transformations are embedded in the model artifact.
2. `ML.FEATURE_CROSS` captures non-linear interactions between categorical features in linear models.
3. `ML.FEATURE_INFO` summarizes training feature distributions; `ML.FEATURE_IMPORTANCE` and `ML.EXPLAIN_PREDICT` help with feature selection and explainability.

---

{% include-markdown ".partials/subscribe-guides.md" %}
