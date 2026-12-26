---
title: "BigQuery ML Hands-On Lab: Multiclass Classification"
description: "Build, train, evaluate, and use a multiclass logistic regression model with BigQuery ML and the public Iris dataset using gcloud and bq."
---

# BigQuery ML Hands-On Lab: Multiclass Classification

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "New to machine learning?"
    Complete the [Machine Learning Fundamentals for Complete Beginners](../../prerequisites/index.md) guide first. It explains features, labels, classification, model training, evaluation, and prediction with a small Iris example. You can then follow this BigQuery ML lab; no prior ML experience is required.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.1 — developing ML models using BigQuery ML or AutoML on Gemini Enterprise Agent Platform.

**Estimated time:** 45–60 minutes  
**Environment:** Your own Google Cloud project or an authorized training project  
**Services:** BigQuery and BigQuery ML  
**Dataset:** `bigquery-public-data.ml_datasets.iris`  
**Tools:** Google Cloud CLI (`gcloud`) and BigQuery CLI (`bq`)

## 1. Learning objectives

By the end of this lab, you will be able to:

- Enable the BigQuery API and create a BigQuery dataset in the correct location.
- Inspect a public BigQuery dataset using the `bq` command-line tool.
- Train a multiclass logistic regression model with BigQuery ML SQL.
- Evaluate classification metrics on held-out data.
- Generate predictions for new examples.
- Compare a logistic regression model with a boosted tree classifier.
- Clean up the BigQuery resources created during the lab.

This is an introductory practical exercise for objective 1.1. It does **not** cover all of Domain 1. You must also study regression, forecasting, clustering, feature engineering, AutoML, Gemini fine-tuning with BigQuery, AI APIs, Model Garden, and application optimization.

## 2. Scenario and architecture

A botanic research team has measurements for iris flowers and wants to predict each flower's species. The training dataset includes four numeric measurements and a known species label.

This is a supervised **multiclass classification** problem:

- Features: sepal length, sepal width, petal length, petal width.
- Label: species.
- Model: BigQuery ML logistic regression classifier.
- Output: one predicted species from the classes represented in the training data.

### Architecture

```mermaid
graph TD
    A["BigQuery public Iris dataset"] --> B["BigQuery query job"]
    B --> C["BigQuery ML model"]
    C --> D["Evaluation metrics"]
    C --> E["Predicted species"]

    classDef client fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A storage
    class B,C,D,E service
```

## 3. Prerequisites and project setup

You need:

- A Google Cloud account and an existing Google Cloud project.
- Billing enabled on that project. BigQuery public data is hosted by Google, but query jobs in your project can incur charges. Review the [BigQuery pricing page](https://cloud.google.com/bigquery/pricing).
- Permission to enable APIs, or an administrator who can enable the BigQuery API.
- BigQuery permissions:
  - **BigQuery User** (`roles/bigquery.user`) on the project, to create datasets and run query jobs.
  - **BigQuery Data Editor** (`roles/bigquery.dataEditor`) on the lab dataset, to create and manage BigQuery ML models.

The BigQuery Data Editor role can be granted on the lab dataset rather than across the whole project. If you do not have these permissions, ask your Google Cloud administrator to grant them. Do not grant yourself additional IAM roles unless you are authorized to administer the project.

Your Google Cloud CLI (`gcloud`) and BigQuery CLI (`bq`) are assumed to be installed, authenticated, and configured to use the project where you will run this lab. You do not need to initialize the CLI, sign in, or set the active project again.

Set the lab variables using your already configured project:

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export DATASET_ID="pmle_lab"
export LOCATION="US"
```

Check that `PROJECT_ID` contains your intended project ID before continuing:

```bash
echo "$PROJECT_ID"
```

**Output (example):**

```text
devopspilot-pmle-labs
```

!!! warning "Use a project you are authorized to use"
    This lab creates a BigQuery dataset and trains ML models. Use a dedicated learning project where you have permission to create resources. Do not run the cleanup commands against a shared or production dataset.

## 4. Enable the BigQuery API

Enable the BigQuery API in the selected project:

```bash
gcloud services enable bigquery.googleapis.com --project="$PROJECT_ID"
```

Verify that it is enabled:

```bash
gcloud services list \
  --enabled \
  --project="$PROJECT_ID" \
  --filter="config.name:bigquery.googleapis.com" \
  --format="value(config.name)"
```

Expected output:

```text
bigquery.googleapis.com
```

If the command returns a permission error, ask a project administrator to enable the API. The account running the lab must also have an active billing account linked to the project.

## 5. Inspect the source data

Use `bq query` to run GoogleSQL from your terminal. You do **not** need your own BigQuery dataset yet to run these read-only queries, and you do **not** need to copy the Iris data:

- `bigquery-public-data.ml_datasets.iris` lives in Google's **publicly shared project** (`bigquery-public-data`), which any Google Cloud user can read using its full three-part name (`project.dataset.table`).
- The `--project_id="$PROJECT_ID"` flag tells BigQuery which project runs and bills the **query job** (your `devopspilot-pmle-labs` project).

Preview the first ten rows:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false \
  '
  SELECT *
  FROM `bigquery-public-data.ml_datasets.iris`
  LIMIT 10;
  '
```

**Output (sample first 5 rows):**

```text
+--------------+-------------+--------------+-------------+------------+
| sepal_length | sepal_width | petal_length | petal_width |  species   |
+--------------+-------------+--------------+-------------+------------+
|          5.1 |         2.5 |          3.0 |         1.1 | versicolor |
|          5.0 |         2.0 |          3.5 |         1.0 | versicolor |
|          5.7 |         2.6 |          3.5 |         1.0 | versicolor |
|          6.0 |         2.2 |          4.0 |         1.0 | versicolor |
|          5.8 |         2.6 |          4.0 |         1.2 | versicolor |
+--------------+-------------+--------------+-------------+------------+
```

Count the records for each species:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false \
  '
  SELECT
    species,
    COUNT(*) AS row_count
  FROM `bigquery-public-data.ml_datasets.iris`
  GROUP BY species
  ORDER BY species;
  '
```

**Output:**

```text
+------------+-----------+
|  species   | row_count |
+------------+-----------+
| setosa     |        50 |
| versicolor |        50 |
| virginica  |        50 |
+------------+-----------+
```

You should see three species classes in the dataset.

### Understand the ML problem

| Column | Role | Why |
|---|---|---|
| `sepal_length` | Feature | Measurement used to predict species |
| `sepal_width` | Feature | Measurement used to predict species |
| `petal_length` | Feature | Measurement used to predict species |
| `petal_width` | Feature | Measurement used to predict species |
| `species` | Label | Known answer the model learns to predict |

Because the label contains more than two possible classes, this is multiclass classification.

## 6. Create the BigQuery dataset

Now that you have explored the public data, create an empty dataset (`pmle_lab`) in your project to **save your trained models** in Step 7 (because you only have read access to `bigquery-public-data`).

The public Iris table is stored in the US multi-region. Create the destination dataset in the same location so that the training query can read the source table and create the model in a compatible location.

Create the dataset:

```bash
bq mk \
  --dataset \
  --location="$LOCATION" \
  --description="PMLE BigQuery ML hands-on lab dataset" \
  "$PROJECT_ID:$DATASET_ID"
```

**Output:**

```text
Dataset 'devopspilot-pmle-labs:pmle_lab' successfully created.
```

Verify that the dataset exists:

```bash
bq ls --datasets=true --project_id="$PROJECT_ID"
```

**Output:**

```text
  datasetId  
 ----------- 
  pmle_lab   
```

Inspect the dataset metadata:

```bash
bq show --format=prettyjson "$PROJECT_ID:$DATASET_ID"
```

Confirm that the dataset location is `US`.

!!! note "Dataset location matters"
    BigQuery does not let a query job freely combine datasets from incompatible locations. The source table `bigquery-public-data.ml_datasets.iris` is in the US multi-region, so this lab uses `LOCATION=US`. If you choose a different source table in another region, create your destination dataset in a compatible location.

## 7. Train a multiclass logistic regression model

Run the following command. The SQL is passed to `bq query` through a quoted here-document, so the shell does not modify the SQL before BigQuery receives it.

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_lab.iris_logistic_model`
OPTIONS (
  MODEL_TYPE = 'LOGISTIC_REG',
  INPUT_LABEL_COLS = ['species'],
  DATA_SPLIT_METHOD = 'RANDOM',
  DATA_SPLIT_EVAL_FRACTION = 0.2
) AS
SELECT
  sepal_length,
  sepal_width,
  petal_length,
  petal_width,
  species
FROM
  `bigquery-public-data.ml_datasets.iris`;
SQL
```

The query job trains the model. Wait for it to finish successfully before moving to the next step.

List the models in the dataset (`-m` / `--models` lists ML models instead of tables, because a BigQuery dataset can store tables, views, and ML models side by side):

```bash
bq ls -m "$PROJECT_ID:$DATASET_ID"
```

**Output:**

```text
          Id                Model Type        Labels    Creation Time   
 --------------------- --------------------- -------- ----------------- 
  iris_logistic_model   LOGISTIC_REGRESSION            25 Dec 22:20:57  
```

Inspect the model metadata:

```bash
bq show --model --format=prettyjson \
  "$PROJECT_ID:$DATASET_ID.iris_logistic_model"
```

### Understand the SQL

| SQL option | Purpose |
|---|---|
| `CREATE OR REPLACE MODEL` | Creates the model or replaces a model with the same name |
| `MODEL_TYPE = 'LOGISTIC_REG'` | Selects logistic regression for classification |
| `INPUT_LABEL_COLS = ['species']` | Identifies the target label |
| `DATA_SPLIT_METHOD = 'RANDOM'` | Splits data randomly into training and evaluation sets (required when setting `DATA_SPLIT_EVAL_FRACTION`) |
| `DATA_SPLIT_EVAL_FRACTION = 0.2` | Holds out 20% of rows as evaluation (test) data and uses 80% for training |

BigQuery ML determines whether logistic regression is binary or multiclass from the number of distinct label values. You do not need a separate multiclass model type.

!!! tip "Why start with BigQuery ML?"
    BigQuery ML is useful when data is already in BigQuery and the task can be handled by a supported model type. It lets you create and use models with SQL without first exporting the training data to a separate custom training environment. It is not automatically the best option for every ML workload.

## 8. Evaluate the model

Run `ML.EVALUATE` against the model. Because the model was created with an automatic data split, BigQuery ML uses the reserved evaluation data when no separate evaluation table or query is supplied.

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  *
FROM
  ML.EVALUATE(
    MODEL `pmle_lab.iris_logistic_model`
  );
SQL
```

**Output:**

```text
+--------------------+--------------------+--------------------+--------------------+---------------------+-------------------+
|     precision      |       recall       |      accuracy      |      f1_score      |      log_loss       |      roc_auc      |
+--------------------+--------------------+--------------------+--------------------+---------------------+-------------------+
| 0.9777777777777777 | 0.9722222222222222 | 0.9777777777777779 | 0.9740129935032483 | 0.15304447078597086 | 0.999008325008325 |
+--------------------+--------------------+--------------------+--------------------+---------------------+-------------------+
```

For classification, review the metrics returned by `ML.EVALUATE`:

| Metric | Meaning | When it matters |
|---|---|---|
| Accuracy | Fraction of predictions that are correct | Useful as an overall measure, but can hide weak minority-class results |
| Precision | Correct positive predictions divided by all positive predictions | Important when false positives are costly |
| Recall | Correct positive predictions divided by all actual positive examples | Important when false negatives are costly |
| F1 score | Harmonic mean of precision and recall | Useful when balancing precision and recall |
| Log loss | Penalizes incorrect and overconfident probability predictions | Lower is generally better |

The exact metrics returned depend on the model type and evaluation task. Do not memorize a target score for this small dataset. Focus on what each metric means and which business consequence it represents. Accuracy alone is not enough when classes are imbalanced or the cost of errors differs by class.

## 9. Generate a prediction

Run a prediction for a new flower measurement:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  *
FROM
  ML.PREDICT(
    MODEL `pmle_lab.iris_logistic_model`,
    (
      SELECT
        5.1 AS sepal_length,
        3.5 AS sepal_width,
        1.4 AS petal_length,
        0.2 AS petal_width
    )
  );
SQL
```

**Output:**

```text
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------+-------------+--------------+-------------+
| predicted_species |                                                                  predicted_species_probs                                                                   | sepal_length | sepal_width | petal_length | petal_width |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------+-------------+--------------+-------------+
| setosa            | [{"label":"setosa","prob":"0.9852273559315265"},{"label":"versicolor","prob":"0.014771408036647511"},{"label":"virginica","prob":"1.2360318260043452E-6"}] |          5.1 |         3.5 |          1.4 |         0.2 |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------+-------------+--------------+-------------+
```

Inspect the returned columns:

- `predicted_species` is the model's predicted class.
- `predicted_species_probs` contains the class probability information returned by BigQuery ML.
- The input features are included in the prediction output.

A probability is a model estimate, not a guarantee that the prediction is correct.

## 10. Optional extension: compare another classifier

Create a boosted tree classifier using the same source data:

!!! note "Expected training time (5–15+ minutes)"
    Unlike `LOGISTIC_REG` (which trains in seconds inside BigQuery slots), `BOOSTED_TREE_CLASSIFIER` provisions managed XGBoost training workers in the background. Even on a 150-row dataset, it commonly takes **5 to 15+ minutes** to finish (in our test run, it took ~15m 30s). Wait for the `bq query` job to complete.

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_lab.iris_boosted_tree`
OPTIONS (
  MODEL_TYPE = 'BOOSTED_TREE_CLASSIFIER',
  INPUT_LABEL_COLS = ['species'],
  DATA_SPLIT_METHOD = 'RANDOM',
  DATA_SPLIT_EVAL_FRACTION = 0.2
) AS
SELECT
  sepal_length,
  sepal_width,
  petal_length,
  petal_width,
  species
FROM
  `bigquery-public-data.ml_datasets.iris`;
SQL
```

Evaluate the second model:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  *
FROM
  ML.EVALUATE(
    MODEL `pmle_lab.iris_boosted_tree`
  );
SQL
```

**Output (example from a random 80/20 split):**

```text
+--------------------+--------------------+--------------------+--------------------+--------------------+--------------------+
|     precision      |       recall       |      accuracy      |      f1_score      |      log_loss      |      roc_auc       |
+--------------------+--------------------+--------------------+--------------------+--------------------+--------------------+
| 0.9292207792207792 | 0.9206349206349206 | 0.9333333333333333 | 0.9241652067739025 | 0.2777779124643645 | 0.9636257076257077 |
+--------------------+--------------------+--------------------+--------------------+--------------------+--------------------+
```

Compare the metrics and training characteristics. Do not choose a model based on a single metric alone. In a real project, use representative data, a split strategy that reflects the production use case, and a validation process that avoids leakage.

## 11. Troubleshooting

| Problem | What to check |
|---|---|
| Wrong project selected | Confirm `gcloud config get-value project` points to the project you intend to use, then refresh `PROJECT_ID` |
| API not enabled | Enable `bigquery.googleapis.com` and verify the active project |
| Access denied when creating a dataset | Confirm `bigquery.datasets.create` permission; ask for BigQuery User or an appropriate custom role |
| Access denied when creating a model | Confirm `bigquery.jobs.create` and model permissions; ask for BigQuery Data Editor on the lab dataset |
| Dataset location error | Create the destination dataset in US, matching the public source table location |
| Project not found | Check that `PROJECT_ID` is the project ID, not its display name |
| Model not visible | Run `bq ls -m "$PROJECT_ID:$DATASET_ID"` and confirm the query job succeeded |
| SQL syntax error | Confirm `--use_legacy_sql=false` is set and the SQL here-document ends with `SQL` on its own line |
| Billing or quota error | Check project billing, quotas, and BigQuery job details; avoid repeatedly launching training jobs |

To list recent BigQuery jobs for the active project:

```bash
bq ls -j --project_id="$PROJECT_ID" --max_results=10
```

## 12. Cleanup

Delete the dataset only after you have finished the lab and confirmed it contains no resources you need. The command below removes the dataset and its contents, including both models created in this exercise.

```bash
bq rm \
  --recursive \
  --force \
  --dataset \
  "$PROJECT_ID:$DATASET_ID"
```

Verify that the dataset no longer appears:

```bash
bq ls --datasets=true --project_id="$PROJECT_ID"
```

!!! danger "Destructive command"
    The recursive dataset removal command permanently deletes the dataset and its contents. Double-check `PROJECT_ID` and `DATASET_ID` before running it. Do not run it against a shared or production dataset.

## 13. Quick Quiz — BigQuery ML Classification

<quiz>
Which BigQuery ML model type supports binary and multiclass classification?
- [ ] `LINEAR_REG`
- [x] `LOGISTIC_REG`
- [ ] `KMEANS`
- [ ] `ARIMA_PLUS`

`LOGISTIC_REG` automatically handles both binary (2 classes) and multiclass (3+ classes) classification based on the distinct values in `INPUT_LABEL_COLS`.
</quiz>

<quiz>
A fraud model misses too many fraudulent transactions. Which metric should you examine closely?
- [x] Recall
- [ ] Training duration
- [ ] Storage size
- [ ] Query bytes processed

Recall measures how many of the actual positive cases (fraudulent transactions) the model caught rather than missed.
</quiz>

<quiz>
Which BigQuery ML function generates predictions from a trained model?
- [x] `ML.PREDICT`
- [ ] `ML.TRAIN`
- [ ] `ML.DEPLOY`
- [ ] `ML.SERVE`

`ML.PREDICT` runs inference on new input rows using a trained BigQuery ML model (`ML.EVALUATE` scores held-out data, and `CREATE MODEL` trains it).
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../../quiz/index.md). The certification-specific PMLE question bank will be expanded as the course grows.

## 14. Completion checklist

- [ ] Confirmed the preconfigured Google Cloud project is the intended project.
- [ ] Enabled the BigQuery API.
- [ ] Created the dataset in the US location.
- [ ] Inspected the public Iris dataset and its label distribution.
- [ ] Trained the logistic regression classifier.
- [ ] Evaluated the model on held-out data.
- [ ] Generated a prediction.
- [ ] Optionally trained and evaluated the boosted tree classifier.
- [ ] Completed the knowledge check.
- [ ] Deleted the lab dataset after confirming it was safe to remove.

## 15. What to remember for the exam

1. BigQuery ML is a good fit when the data is in BigQuery and a supported SQL-based model meets the requirement.
2. Logistic regression can perform binary and multiclass classification.
3. Understand the difference between features and labels.
4. Know the purpose of `CREATE MODEL`, `ML.EVALUATE`, and `ML.PREDICT`.
5. Select metrics based on the impact of false positives and false negatives.
6. Know when to move beyond BigQuery ML to AutoML, custom training, or a foundation model.

## Official references

- [BigQuery command-line tool reference](https://cloud.google.com/bigquery/docs/reference/bq-cli-reference)
- [Use the bq tool](https://cloud.google.com/bigquery/docs/quickstarts/load-data-bq)
- [Create a BigQuery ML model using SQL](https://cloud.google.com/bigquery/docs/create-machine-learning-model)
- [BigQuery ML model types](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create)
- [BigQuery ML evaluation function](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-evaluate)
- [BigQuery ML prediction function](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict)
- [BigQuery IAM roles and permissions](https://cloud.google.com/bigquery/docs/access-control)
- [BigQuery pricing](https://cloud.google.com/bigquery/pricing)

---

{% include-markdown ".partials/subscribe-guides.md" %}
