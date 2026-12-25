---
title: "Fine-Tune and Invoke Gemini Models Using BigQuery"
description: "Connect BigQuery to remote Gemini models using AI.GENERATE_TEXT and run end-to-end supervised fine-tuning in SQL for PMLE Objective 1.1."
---

# Fine-Tune and Invoke Gemini Models Using BigQuery

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "Prerequisites"
    Review [Domain 1 Prerequisites](../prerequisites/index.md) and [BigQuery ML Classification](../bigquery-ml-classification/index.md) first.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.1 — using and fine-tuning Gemini models from BigQuery.

## 1. Why use Gemini inside BigQuery?

When your text data (support tickets, product reviews, logs, descriptions) already lives in BigQuery, moving millions of rows out to a separate Python service adds latency and pipeline complexity.

BigQuery ML lets you:

1. Create a **Cloud Resource Connection** linking BigQuery to Vertex AI / Gemini.
2. Register a **remote model** (`REMOTE WITH CONNECTION`) pointing to a Gemini endpoint.
3. Run **`AI.GENERATE_TEXT`** directly in SQL to summarize, classify, or extract structured fields.
4. Run **supervised fine-tuning** directly in SQL (`CREATE OR REPLACE MODEL ... AS SELECT ...`) on labeled `(prompt, label)` rows, then evaluate and invoke the tuned model.

## 2. Architecture

```mermaid
graph TD
    A["BigQuery Table (Prompts & Labels)"] --> B["Cloud Resource Connection"]
    B --> C["Remote Gemini Model"]
    C --> D["AI.GENERATE_TEXT (Zero-Shot / Few-Shot)"]
    C --> E["CREATE MODEL (Supervised Tuning)"]
    E --> F["ML.EVALUATE & AI.GENERATE_TEXT"]

    classDef storage fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef gateway fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d

    class A storage
    class B gateway
    class C,D,E,F service
```

## 3. Set up the Cloud Resource Connection

Enable the required APIs, create a dedicated dataset and Cloud Resource Connection in the same region, and grant the connection's service account `roles/aiplatform.user`:

!!! note "Run setup and cleanup in the same shell session"
    `CREATED_DATASET` and `CREATED_CONNECTION` are exported shell variables used by Cleanup to delete only resources created by this run. Run setup and cleanup in the **same** terminal session (if you open a new session, cleanup will safely skip deleting existing resources).

```bash
set -euo pipefail

export PROJECT_ID="$(gcloud config get-value project)"
export DATASET_ID="pmle_gemini_tuning_lab"
export LOCATION="US"
export CONNECTION_ID="gemini_conn"
export CREATED_DATASET="false"
export CREATED_CONNECTION="false"

gcloud services enable \
  bigquery.googleapis.com \
  bigqueryconnection.googleapis.com \
  aiplatform.googleapis.com \
  --project="$PROJECT_ID"

if bq show --dataset "$PROJECT_ID:$DATASET_ID" >/dev/null 2>&1; then
  echo "Dataset $PROJECT_ID:$DATASET_ID already exists. Choose a different DATASET_ID to avoid modifying existing data." >&2
  return 1 2>/dev/null || exit 1
fi
bq mk --dataset --location="$LOCATION" "$PROJECT_ID:$DATASET_ID"
export CREATED_DATASET="true"

if bq show --connection "$PROJECT_ID.$LOCATION.$CONNECTION_ID" >/dev/null 2>&1; then
  echo "Connection $PROJECT_ID.$LOCATION.$CONNECTION_ID already exists. Choose a different CONNECTION_ID to avoid modifying existing resources." >&2
  return 1 2>/dev/null || exit 1
fi
bq mk --connection \
  --location="$LOCATION" \
  --project_id="$PROJECT_ID" \
  --connection_type=CLOUD_RESOURCE \
  "$CONNECTION_ID"
export CREATED_CONNECTION="true"
```

```bash
export CONN_SA="$(bq show --format=prettyjson --connection "$PROJECT_ID.$LOCATION.$CONNECTION_ID" | python3 -c 'import json,sys; print(json.load(sys.stdin)["cloudResource"]["serviceAccountId"])')"

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$CONN_SA" \
  --role="roles/aiplatform.user"
```

## 4. Register a remote Gemini model and run `AI.GENERATE_TEXT`

Create the remote model in BigQuery ML:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_gemini_tuning_lab.gemini_remote`
REMOTE WITH CONNECTION `us.gemini_conn`
OPTIONS (
  ENDPOINT = 'gemini-2.5-flash'
);
SQL
```

Invoke **`AI.GENERATE_TEXT`** (the current recommended BigQuery generative AI function with simplified output columns; `ML.GENERATE_TEXT` remains supported as the older compatible alternative):

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  prompt,
  result AS classification
FROM
  AI.GENERATE_TEXT(
    MODEL `pmle_gemini_tuning_lab.gemini_remote`,
    (
      SELECT
        'Classify this ticket into Billing, Access, or Bug: User cannot reset password.' AS prompt
    ),
    STRUCT(
      0.2 AS temperature,
      64 AS max_output_tokens
    )
  );
SQL
```

## 5. End-to-end supervised fine-tuning in SQL

Start with **prompt engineering** and **few-shot examples** first. When you need consistent domain formatting, tone, or higher accuracy on specialized inputs, run **supervised fine-tuning** directly in BigQuery ML.

### Step 1 — Create a labeled training table

BigQuery ML requires at least **10 training rows after data splitting** (check the current Gemini supervised tuning documentation for model-specific dataset recommendations). Create a small sample table with `prompt` and `label` columns:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE TABLE `pmle_gemini_tuning_lab.support_tuning_data` AS
SELECT prompt, label FROM UNNEST([
  STRUCT('Classify ticket: Invoice charged twice' AS prompt, 'Billing' AS label),
  STRUCT('Classify ticket: Need VAT receipt PDF' AS prompt, 'Billing' AS label),
  STRUCT('Classify ticket: Refund status for order 44' AS prompt, 'Billing' AS label),
  STRUCT('Classify ticket: Credit card declined' AS prompt, 'Billing' AS label),
  STRUCT('Classify ticket: SSO login returns 403' AS prompt, 'Access' AS label),
  STRUCT('Classify ticket: Cannot reset MFA token' AS prompt, 'Access' AS label),
  STRUCT('Classify ticket: Need IAM role for BigQuery' AS prompt, 'Access' AS label),
  STRUCT('Classify ticket: API key expired error' AS prompt, 'Access' AS label),
  STRUCT('Classify ticket: Page crashes on submit' AS prompt, 'Bug' AS label),
  STRUCT('Classify ticket: Export CSV button unresponsive' AS prompt, 'Bug' AS label),
  STRUCT('Classify ticket: Search filter returns 500' AS prompt, 'Bug' AS label),
  STRUCT('Classify ticket: Chart labels overlap on mobile' AS prompt, 'Bug' AS label),
  STRUCT('Classify ticket: Webhook retries infinitely' AS prompt, 'Bug' AS label),
  STRUCT('Classify ticket: Dashboard timeout after 30s' AS prompt, 'Bug' AS label)
]);
SQL
```

### Step 2 — Train the fine-tuned Gemini model

Use `CREATE OR REPLACE MODEL` with `PROMPT_COL`, `INPUT_LABEL_COLS`, and `DATA_SPLIT_METHOD = 'RANDOM'`:

!!! note "Why `RANDOM` instead of `AUTO_SPLIT` here"
    BigQuery ML's default `AUTO_SPLIT` uses **all** rows for training when a dataset has fewer than 500 rows. Setting `DATA_SPLIT_METHOD = 'RANDOM'` with `DATA_SPLIT_EVAL_FRACTION = 0.2` forces a held-out evaluation split for this 14-row teaching example so `ML.EVALUATE` has unseen rows to score. Because the split is tiny, treat the evaluation output as illustrative rather than statistically reliable.

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_gemini_tuning_lab.gemini_support_tuned`
REMOTE WITH CONNECTION `us.gemini_conn`
OPTIONS (
  ENDPOINT = 'gemini-2.5-flash',
  PROMPT_COL = 'prompt',
  INPUT_LABEL_COLS = ['label'],
  DATA_SPLIT_METHOD = 'RANDOM',
  DATA_SPLIT_EVAL_FRACTION = 0.2
) AS
SELECT
  prompt,
  label
FROM
  `pmle_gemini_tuning_lab.support_tuning_data`;
SQL
```

### Step 3 — Evaluate and invoke the tuned model

Evaluate the fine-tuned model on the held-out `RANDOM` evaluation split:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT *
FROM ML.EVALUATE(MODEL `pmle_gemini_tuning_lab.gemini_support_tuned`);
SQL
```

Generate predictions using the fine-tuned model with `AI.GENERATE_TEXT`:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  prompt,
  result AS predicted_category
FROM
  AI.GENERATE_TEXT(
    MODEL `pmle_gemini_tuning_lab.gemini_support_tuned`,
    (
      SELECT 'Classify ticket: Cannot download monthly invoice' AS prompt
    ),
    STRUCT(0.0 AS temperature, 16 AS max_output_tokens)
  );
SQL
```

## 6. Cleanup

Run cleanup in the **same shell session** as setup. Each resource is deleted only if this tutorial created it (`CREATED_CONNECTION="true"` / `CREATED_DATASET="true"`):

```bash
if [ "${CREATED_CONNECTION:-false}" = "true" ]; then
  bq rm --connection --location="$LOCATION" "$PROJECT_ID.$LOCATION.$CONNECTION_ID"
else
  echo "Skipping connection deletion because $PROJECT_ID.$LOCATION.$CONNECTION_ID was not created by this run."
fi

if [ "${CREATED_DATASET:-false}" = "true" ]; then
  bq rm -r -f -d "$PROJECT_ID:$DATASET_ID"
else
  echo "Skipping dataset deletion because $PROJECT_ID:$DATASET_ID was not created by this run."
fi
```

---

## 🧠 Quick Quiz — Gemini in BigQuery

<quiz>
Which BigQuery ML options identify the input prompt and expected output columns during Gemini supervised fine-tuning?
- [ ] `TIME_SERIES_TIMESTAMP_COL` and `TIME_SERIES_DATA_COL`
- [x] `PROMPT_COL` and `INPUT_LABEL_COLS`
- [ ] `NUM_CLUSTERS` and `STANDARDIZE_FEATURES`
- [ ] `L1_REG` and `L2_REG`

`PROMPT_COL` names the input prompt column and `INPUT_LABEL_COLS` names the expected target response column in your training query.
</quiz>

<quiz>
Which BigQuery SQL function is currently recommended for generating text with a remote Gemini model?
- [ ] `ML.FORECAST`
- [ ] `ML.FEATURE_INFO`
- [x] `AI.GENERATE_TEXT` (with `ML.GENERATE_TEXT` as the older compatible alternative)
- [ ] `ML.CENTROIDS`

`AI.GENERATE_TEXT` is Google Cloud's current recommended BigQuery generative AI function with simplified output columns (`result`), while `ML.GENERATE_TEXT` remains supported.
</quiz>

<quiz>
What is the minimum number of training rows required after data splitting for Gemini supervised fine-tuning in BigQuery ML?
- [ ] At least 1 row
- [x] At least 10 training rows after splitting
- [ ] At least 100,000 rows
- [ ] No training rows are required

BigQuery ML requires at least 10 training rows remaining after the train/eval split to run Gemini supervised fine-tuning.
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../../quiz/index.md).

## What to remember for the exam

1. BigQuery remote models (`REMOTE WITH CONNECTION`) require a Cloud Resource Connection whose service account has `roles/aiplatform.user`.
2. Use `AI.GENERATE_TEXT` for SQL-based text generation (`ML.GENERATE_TEXT` is the older compatible function).
3. Supervised fine-tuning in BigQuery ML uses `CREATE OR REPLACE MODEL ... OPTIONS (ENDPOINT = ..., PROMPT_COL = ..., INPUT_LABEL_COLS = ...)` and can be evaluated with `ML.EVALUATE`.

---

{% include-markdown ".partials/subscribe-guides.md" %}
