---
title: "BigQuery ML: Regression, Forecasting, and Clustering"
description: "Build regression, ARIMA_PLUS time-series forecasting, and KMEANS clustering models in BigQuery ML for PMLE Domain 1 Objective 1.1."
---

# BigQuery ML: Regression, Forecasting, and Clustering

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "Prerequisites"
    Review [Domain 1 Prerequisites](../prerequisites/index.md) (SQL basics and `bq` CLI) and [ML Fundamentals](../../prerequisites/index.md) before starting. Your `gcloud` and `bq` CLI tools are assumed to be configured to your learning project.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.1 — matching classification, regression, forecasting, and clustering tasks to BigQuery ML model types.

## 1. Choosing the right BigQuery ML model type

| Task | Goal | BigQuery ML `MODEL_TYPE` | Key evaluation function / metrics |
|---|---|---|---|
| **Regression** | Predict a continuous number (e.g., fare, price, duration) | `LINEAR_REG`, `BOOSTED_TREE_REGRESSOR` | `ML.EVALUATE` (`mean_absolute_error`, `root_mean_squared_error`, `r2_score`) |
| **Forecasting** | Predict future values over time | `ARIMA_PLUS`, `ARIMA_PLUS_XREG` | `ML.EVALUATE`, `ML.FORECAST` |
| **Clustering** | Group similar rows without labels | `KMEANS` | `ML.EVALUATE` (`davies_bouldin_index`, `mean_squared_distance`) |

## 2. Architecture

```mermaid
graph TD
    A["BigQuery Public Tables"] --> B["BigQuery ML SQL"]
    B --> C["LINEAR_REG (Regression)"]
    B --> D["ARIMA_PLUS (Forecasting)"]
    B --> E["KMEANS (Clustering)"]
    C --> F["ML.EVALUATE & ML.PREDICT"]
    D --> G["ML.FORECAST"]
    E --> H["ML.PREDICT (Cluster ID)"]

    classDef storage fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef client  fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f

    class A storage
    class B,C,D,E service
    class F,G,H client
```

## 3. Set environment variables

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export DATASET_ID="pmle_lab"
export LOCATION="US"

bq mk --dataset --location="$LOCATION" "$PROJECT_ID:$DATASET_ID" 2>/dev/null || true
```

## 4. Regression with `LINEAR_REG`

Use regression when the label is a **number** (for example, predicting trip duration or taxi fare). Here we predict penguin body mass (`body_mass_g`) from flipper length and culmen measurements using the public Palmer Penguins dataset:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_lab.penguin_mass_reg`
OPTIONS (
  MODEL_TYPE = 'LINEAR_REG',
  INPUT_LABEL_COLS = ['body_mass_g'],
  DATA_SPLIT_METHOD = 'RANDOM',
  DATA_SPLIT_EVAL_FRACTION = 0.2
) AS
SELECT
  culmen_length_mm,
  culmen_depth_mm,
  flipper_length_mm,
  sex,
  body_mass_g
FROM
  `bigquery-public-data.ml_datasets.penguins`
WHERE
  body_mass_g IS NOT NULL;
SQL
```

Evaluate the regression model and predict body mass for a new measurement:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT *
FROM ML.EVALUATE(MODEL `pmle_lab.penguin_mass_reg`);
SQL
```

**Output (observed):**

```text
+---------------------+--------------------+------------------------+-----------------------+--------------------+--------------------+
| mean_absolute_error | mean_squared_error | mean_squared_log_error | median_absolute_error |      r2_score      | explained_variance |
+---------------------+--------------------+------------------------+-----------------------+--------------------+--------------------+
|    304.546543318826 | 138157.26138589188 |   0.008763653849302314 |     273.4418399293904 | 0.7996116669116388 | 0.8002707552530881 |
+---------------------+--------------------+------------------------+-----------------------+--------------------+--------------------+
```

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT *
FROM ML.PREDICT(
  MODEL `pmle_lab.penguin_mass_reg`,
  (
    SELECT
      45.0 AS culmen_length_mm,
      17.0 AS culmen_depth_mm,
      200.0 AS flipper_length_mm,
      'MALE' AS sex
  )
);
SQL
```

**Output (observed):**

```text
+-----------------------+------------------+-----------------+-------------------+------+
| predicted_body_mass_g | culmen_length_mm | culmen_depth_mm | flipper_length_mm | sex  |
+-----------------------+------------------+-----------------+-------------------+------+
|     4439.203358358679 |             45.0 |            17.0 |             200.0 | MALE |
+-----------------------+------------------+-----------------+-------------------+------+
```

- Look at `mean_absolute_error` (average error in grams) and `r2_score` (how well the features explain variance, closer to `1.0` is better).

## 5. Time-series forecasting with `ARIMA_PLUS`

Use `ARIMA_PLUS` when you want to forecast future values along a **timestamp column**. Unlike regression, forecasting models trend, seasonality, and holidays over time.

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_lab.ga_sessions_forecast`
OPTIONS (
  MODEL_TYPE = 'ARIMA_PLUS',
  TIME_SERIES_TIMESTAMP_COL = 'parsed_date',
  TIME_SERIES_DATA_COL = 'total_visits',
  AUTO_ARIMA = TRUE,
  HOLIDAY_REGION = 'US'
) AS
SELECT
  PARSE_DATE('%Y%m%d', date) AS parsed_date,
  COUNT(*) AS total_visits
FROM
  `bigquery-public-data.google_analytics_sample.ga_sessions_*`
GROUP BY
  parsed_date;
SQL
```

Forecast the next 7 days using `ML.FORECAST`:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  forecast_timestamp,
  ROUND(forecast_value, 1) AS forecast_visits,
  ROUND(prediction_interval_lower_bound, 1) AS lower_bound,
  ROUND(prediction_interval_upper_bound, 1) AS upper_bound
FROM
  ML.FORECAST(
    MODEL `pmle_lab.ga_sessions_forecast`,
    STRUCT(7 AS horizon, 0.90 AS confidence_level)
  )
ORDER BY
  forecast_timestamp;
SQL
```

**Output (observed):**

```text
+---------------------+-----------------+-------------+-------------+
| forecast_timestamp  | forecast_visits | lower_bound | upper_bound |
+---------------------+-----------------+-------------+-------------+
| 2017-08-02 00:00:00 |          2523.2 |      2200.5 |      2845.8 |
| 2017-08-03 00:00:00 |          2567.8 |      2186.7 |      2948.8 |
| 2017-08-04 00:00:00 |          2342.8 |      1934.4 |      2751.1 |
| 2017-08-05 00:00:00 |          1690.6 |      1256.8 |      2124.5 |
| 2017-08-06 00:00:00 |          1792.4 |      1334.4 |      2250.4 |
| 2017-08-07 00:00:00 |          2530.4 |      2049.5 |      3011.3 |
| 2017-08-08 00:00:00 |          2595.2 |      2092.4 |      3098.0 |
+---------------------+-----------------+-------------+-------------+
```

- `horizon` controls how many future time steps to predict.
- `confidence_level` (`0.90`) sets the width of the prediction interval (`lower_bound` to `upper_bound`).

## 6. Unsupervised clustering with `KMEANS`

Use `KMEANS` when you have **no label column** and want to discover natural groups (for example, segmenting customers or grouping similar items).

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_lab.iris_clusters`
OPTIONS (
  MODEL_TYPE = 'KMEANS',
  NUM_CLUSTERS = 3,
  STANDARDIZE_FEATURES = TRUE
) AS
SELECT
  sepal_length,
  sepal_width,
  petal_length,
  petal_width
FROM
  `bigquery-public-data.ml_datasets.iris`;
SQL
```

Assign each flower to its nearest cluster (`CENTROID_ID`) and inspect cluster quality:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  CENTROID_ID,
  COUNT(*) AS flowers_in_cluster
FROM
  ML.PREDICT(
    MODEL `pmle_lab.iris_clusters`,
    (
      SELECT
        sepal_length,
        sepal_width,
        petal_length,
        petal_width
      FROM `bigquery-public-data.ml_datasets.iris`
    )
  )
GROUP BY
  CENTROID_ID
ORDER BY
  CENTROID_ID;
SQL
```

**Output (observed):**

```text
+-------------+--------------------+
| CENTROID_ID | flowers_in_cluster |
+-------------+--------------------+
|           1 |                 55 |
|           2 |                 49 |
|           3 |                 46 |
+-------------+--------------------+
```

- Notice `INPUT_LABEL_COLS` is **not** specified because clustering is unsupervised.
- `STANDARDIZE_FEATURES = TRUE` ensures features with larger numeric scales do not dominate distance calculations.

## 7. Cleanup

```bash
bq rm -r -f -d "$PROJECT_ID:$DATASET_ID"
```

---

## 🧠 Quick Quiz — BigQuery ML Model Types

<quiz>
Which BigQuery ML model type is designed for time-series forecasting with automatic seasonality and holiday handling?
- [ ] `LINEAR_REG`
- [x] `ARIMA_PLUS`
- [ ] `KMEANS`
- [ ] `LOGISTIC_REG`

`ARIMA_PLUS` models trend, seasonality, and holiday effects over a timestamp column (`TIME_SERIES_TIMESTAMP_COL`).
</quiz>

<quiz>
Why is `STANDARDIZE_FEATURES = TRUE` recommended for `KMEANS` clustering?
- [ ] It converts text labels into numbers
- [x] It prevents features with larger numeric ranges from dominating distance calculations
- [ ] It automatically chooses `NUM_CLUSTERS`
- [ ] It splits data into 80/20 train and test sets

`KMEANS` groups rows using Euclidean distance, so unscaled features with larger numeric values would otherwise dominate cluster assignment.
</quiz>

<quiz>
Which BigQuery ML function generates future predictions from an `ARIMA_PLUS` model?
- [ ] `ML.PREDICT`
- [ ] `ML.EVALUATE`
- [x] `ML.FORECAST`
- [ ] `ML.CENTROIDS`

Time-series models (`ARIMA_PLUS`) use `ML.FORECAST(MODEL ..., STRUCT(horizon, confidence_level))` to generate future predictions and prediction intervals.
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../../quiz/index.md).

## What to remember for the exam

1. `LINEAR_REG` / `BOOSTED_TREE_REGRESSOR` predict continuous numbers; `LOGISTIC_REG` / `BOOSTED_TREE_CLASSIFIER` predict categories.
2. `ARIMA_PLUS` is for time-series forecasting (`ML.FORECAST`); `ARIMA_PLUS_XREG` adds external regressors.
3. `KMEANS` is unsupervised clustering (no `INPUT_LABEL_COLS`), evaluated with `davies_bouldin_index` (lower is better).

---

{% include-markdown ".partials/subscribe-guides.md" %}
