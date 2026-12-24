---
title: "Fine-Tune and Invoke Gemini Models Using BigQuery"
description: "Connect BigQuery to remote Gemini foundation models using ML.GENERATE_TEXT and supervised fine-tuning for PMLE Objective 1.1."
---

# Fine-Tune and Invoke Gemini Models Using BigQuery

← [Back to Domain 1](../index.md) | [Back to PMLE Learning Path](../../index.md)

!!! tip "Prerequisites"
    Review [Domain 1 Prerequisites](../prerequisites/index.md) and [BigQuery ML Classification](../bigquery-ml-classification/index.md) first.

**Exam mapping:** Domain 1 — Architecting low-code AI solutions (~13%); objective 1.1 — using and fine-tuning Gemini models from BigQuery.

## 1. Why use Gemini inside BigQuery?

When your text data (support tickets, product reviews, logs, descriptions) already lives in BigQuery, moving millions of rows out to a separate Python service adds latency and pipeline complexity.

BigQuery ML lets you:

1. Create a **Cloud Resource Connection** linking BigQuery to Gemini / Agent Platform.
2. Register a **remote model** (`REMOTE WITH CONNECTION`) pointing to a Gemini endpoint.
3. Run **`ML.GENERATE_TEXT`** directly in SQL to summarize, classify, or extract structured fields — or **fine-tune** a Gemini model on labeled `(prompt, output)` rows stored in a BigQuery table.

## 2. Architecture

```mermaid
graph TD
    A["BigQuery Table (Text Rows)"] --> B["BigQuery Cloud Resource Connection"]
    B --> C["Remote Gemini Model"]
    C --> D["ML.GENERATE_TEXT / Fine-Tuned Model"]
    D --> E["BigQuery Results Table"]

    classDef storage fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef gateway fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef service fill:#dcfce7,stroke:#86efac,color:#14532d

    class A,E storage
    class B gateway
    class C,D service
```

## 3. Set up the Cloud Resource Connection

Enable the BigQuery Connection and AI Platform APIs, then create a connection in the same region as your dataset:

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export LOCATION="US"
export CONNECTION_ID="gemini_conn"

gcloud services enable \
  bigquery.googleapis.com \
  bigqueryconnection.googleapis.com \
  aiplatform.googleapis.com \
  --project="$PROJECT_ID"

bq mk --connection \
  --location="$LOCATION" \
  --project_id="$PROJECT_ID" \
  --connection_type=CLOUD_RESOURCE \
  "$CONNECTION_ID"
```

Inspect the connection's service account and grant it the **Vertex AI User** (`roles/aiplatform.user`) role so BigQuery can invoke Gemini on your behalf:

```bash
export CONN_SA="$(bq show --format=prettyjson --connection "$PROJECT_ID.$LOCATION.$CONNECTION_ID" | python3 -c 'import json,sys; print(json.load(sys.stdin)["cloudResource"]["serviceAccountId"])')"

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$CONN_SA" \
  --role="roles/aiplatform.user"
```

## 4. Register a remote Gemini model and run `ML.GENERATE_TEXT`

Create the remote model in BigQuery ML:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
CREATE OR REPLACE MODEL `pmle_lab.gemini_remote`
REMOTE WITH CONNECTION `us.gemini_conn`
OPTIONS (
  ENDPOINT = 'gemini-2.5-flash'
);
SQL
```

Invoke `ML.GENERATE_TEXT` on rows in a BigQuery table:

```bash
bq query \
  --project_id="$PROJECT_ID" \
  --location="$LOCATION" \
  --use_legacy_sql=false <<'SQL'
SELECT
  ml_generate_text_llm_result AS summary
FROM
  ML.GENERATE_TEXT(
    MODEL `pmle_lab.gemini_remote`,
    (
      SELECT
        CONCAT('Classify sentiment (Positive, Neutral, Negative) in one word: ', review_text) AS prompt
      FROM
        `pmle_lab.customer_reviews`
      LIMIT 10
    ),
    STRUCT(
      0.2 AS temperature,
      64 AS max_output_tokens,
      TRUE AS flatten_json_output
    )
  );
SQL
```

- `flatten_json_output = TRUE` extracts `ml_generate_text_llm_result` directly as a readable string column instead of raw JSON.

## 5. Supervised fine-tuning with BigQuery data

When zero-shot prompting is not consistent enough for your domain format or tone, you can **fine-tune** Gemini using labeled examples (`input_text` / `output_text`) in BigQuery:

- **When to prompt vs. fine-tune:**
  - Start with **prompt engineering** + **few-shot examples** (fastest, no training cost).
  - Use **supervised fine-tuning** when you have hundreds of high-quality `(prompt, expected_output)` examples and need consistent formatting, domain style, or higher task accuracy.
- In BigQuery ML / Agent Platform, supervised tuning uses your BigQuery table (or GCS JSONL export) as the training dataset and produces a tuned Gemini endpoint you can call via `ENDPOINT` in `CREATE MODEL` or the Gemini SDK.

## 6. Cleanup

```bash
bq rm --connection --location="$LOCATION" "$PROJECT_ID.$LOCATION.$CONNECTION_ID"
bq rm -r -f -d "$PROJECT_ID:pmle_lab"
```

---

## 🧠 Quick Quiz — Gemini in BigQuery

<quiz>
### Question 1

What is required in BigQuery before creating a `REMOTE WITH CONNECTION` model that calls Gemini?

- [ ] Exporting all tables to CSV on a local laptop
- [x] A Cloud Resource Connection whose service account has `roles/aiplatform.user`
- [ ] A Cloud SQL instance
- [ ] Switching `MODEL_TYPE` to `KMEANS`

### Question 2

Which BigQuery ML function runs a Gemini prompt across rows of a BigQuery table?

- [ ] `ML.FORECAST`
- [ ] `ML.FEATURE_INFO`
- [x] `ML.GENERATE_TEXT`
- [ ] `ML.CENTROIDS`

### Question 3

When should you try prompt engineering before fine-tuning Gemini?

- [x] Always — start with prompting/few-shot examples first, and fine-tune only if you need more consistent domain behavior or format
- [ ] Never — fine-tuning is always required before prompting
- [ ] Only for `KMEANS` clustering
- [ ] Only when there is no text data
</quiz>

---

### Want More Practice?

Continue with the [DevopsPilot quiz hub](../../../../../quiz/index.md).

## What to remember for the exam

1. BigQuery remote models (`REMOTE WITH CONNECTION`) let SQL analysts call Gemini directly on BigQuery tables without building ETL pipelines.
2. The BigQuery connection's service account must have `roles/aiplatform.user` (Vertex AI User).
3. Start with prompting/few-shot examples; move to supervised fine-tuning when you need consistent output style or higher accuracy on specialized examples.

---

{% include-markdown ".partials/subscribe-guides.md" %}
