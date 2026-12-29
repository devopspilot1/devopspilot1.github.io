---
title: "Data Exploration & Preprocessing: BigQuery SQL, Dataflow, and Spark"
description: "PMLE Domain 2.1 hands-on guide: organize tabular, text, and image data on GCP and choose between pandas, BigQuery SQL, Dataflow, and Dataproc Spark."
---

# Data Exploration & Preprocessing: BigQuery SQL, Dataflow, and Spark

← [Back to Domain 2](../index.md) | [Domain 2 Prerequisites](../prerequisites/index.md)

---

**Exam mapping:** Domain 2 — Collaborating within and across teams to manage data and models (~16%); Objective 2.1 — organizing tabular, text, and image data, and selecting preprocessing tools based on scale and complexity.

## Tool Selection Decision Flow

```mermaid
graph TD
    A["Raw Dataset"] --> B{"Fits in single-VM RAM<br/>(< ~10 GB)?"}
    B -->|Yes| C["In-memory Python<br/>(pandas / Polars)"]
    B -->|No| D{"Structured SQL tables<br/>in BigQuery?"}
    D -->|Yes| E["BigQuery SQL"]
    D -->|No| F{"Streaming or Beam<br/>pipeline needed?"}
    F -->|Yes| G["Dataflow<br/>(Apache Beam)"]
    F -->|No| H["Dataproc / Serverless Spark"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B,D,F route
    class C,E,G,H service
```

## Comparing Preprocessing Options

| Tool | Best Data Shape | Scale | Key Exam Signal |
|---|---|---|---|
| **In-memory Python (`pandas`, `scikit-learn`)** | Small tabular/text datasets | Single machine RAM | Fast prototyping in notebooks; fails with OOM on hundreds of GBs |
| **BigQuery SQL** | Large structured/tabular warehouse data | Petabyte scale | Zero cluster ops; best for joins, aggregations, window functions, `ML.*` transforms |
| **Dataflow (Apache Beam)** | Complex unstructured text/image, event streams | Massive distributed | Unified **batch + streaming**; custom Python/Java DoFns; serverless autoscaling |
| **Dataproc (Apache Spark)** | Existing Spark/Hadoop/PySpark workloads | Massive distributed | Use **Dataproc Serverless** to avoid managing long-lived clusters |

## Organizing Tabular, Text, and Image Data on GCP

- **Tabular data:** Store in **BigQuery** (or **Parquet** in Cloud Storage partitioned by date/region).
- **Text data:** Store raw documents in Cloud Storage (`gs://bucket/raw/`) and index metadata + GCS URIs in BigQuery; tokenize or embed in Dataflow/Workbench.
- **Image/Video data:** Store original files in **Cloud Storage** (`gs://bucket/images/`), reference URIs + labels in a BigQuery table or CSV manifest, or shard into **TFRecord** / **WebDataset** files on GCS for high-throughput GPU/TPU training (avoids millions of tiny GCS API reads).

---

## Hands-On Lab: BigQuery Profiling + Dataflow & Serverless Spark Prep

### Step 1: Set Project Variables and Enable Required APIs

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"
export BUCKET="gs://${PROJECT_ID}-pmle-d2"
gcloud services enable bigquery.googleapis.com dataflow.googleapis.com dataproc.googleapis.com storage.googleapis.com
gsutil mb -l "${REGION}" "${BUCKET}" 2>/dev/null || true
bq mk --location=US --dataset "${PROJECT_ID}:pmle_d2" 2>/dev/null || true
```

### Step 2: Explore & Profile Tabular Data in BigQuery SQL

Before training any model, check row counts, nulls, and class balance directly in BigQuery (no data copied to a notebook):

```bash
[labuser@container ~]$ bq query --use_legacy_sql=false "
SELECT
  COUNT(*) AS total_rows,
  COUNTIF(trip_seconds IS NULL OR trip_seconds <= 0) AS invalid_duration,
  COUNTIF(fare IS NULL OR fare <= 0) AS invalid_fare,
  ROUND(AVG(fare), 2) AS avg_fare
FROM \`bigquery-public-data.chicago_taxi_trips.taxi_trips\`
WHERE trip_start_timestamp >= '2023-01-01'
"
+------------+------------------+--------------+----------+
| total_rows | invalid_duration | invalid_fare | avg_fare |
+------------+------------------+--------------+----------+
|    6430021 |           127627 |        17276 |    22.24 |
+------------+------------------+--------------+----------+
```

Create a clean, deterministic **train / eval / test** split using `ABS(MOD(FARM_FINGERPRINT(unique_key), 10))` so splits never shift across runs:

```bash
[labuser@container ~]$ bq query --use_legacy_sql=false "
CREATE OR REPLACE TABLE \`${PROJECT_ID}.pmle_d2.taxi_clean\` AS
SELECT
  unique_key,
  trip_seconds,
  trip_miles,
  payment_type,
  fare,
  CASE
    WHEN ABS(MOD(FARM_FINGERPRINT(unique_key), 10)) < 8 THEN 'TRAIN'
    WHEN ABS(MOD(FARM_FINGERPRINT(unique_key), 10)) = 8 THEN 'EVAL'
    ELSE 'TEST'
  END AS data_split
FROM \`bigquery-public-data.chicago_taxi_trips.taxi_trips\`
WHERE trip_start_timestamp >= '2023-01-01'
  AND trip_seconds > 60 AND trip_miles > 0.1 AND fare BETWEEN 2 AND 500
LIMIT 50000
"
Created devopspilot-pmle-labs.pmle_d2.taxi_clean
[labuser@container ~]$ bq query --use_legacy_sql=false "
SELECT data_split, COUNT(*) AS row_count
FROM \`${PROJECT_ID}.pmle_d2.taxi_clean\`
GROUP BY data_split
ORDER BY data_split
"
+------------+-----------+
| data_split | row_count |
+------------+-----------+
| EVAL       |      4947 |
| TEST       |      5112 |
| TRAIN      |     39941 |
+------------+-----------+
```

### Step 3: Preprocess Text / Complex Rows with Dataflow (Apache Beam)

Use Dataflow when transformations require custom Python logic, external NLP tokenization, or unified batch + streaming ingestion:

```bash
[labuser@container ~]$ cat > beam_preprocess.py << 'EOF'
import apache_beam as beam
from apache_beam.options.pipeline_options import PipelineOptions
import os, re

def clean_record(line):
    parts = line.strip().split(",", 1)
    if len(parts) != 2:
        return None
    label, text = parts[0].strip(), re.sub(r"\s+", " ", parts[1].lower()).strip()
    return f"{label}\t{text}"

project = os.environ["PROJECT_ID"]
bucket = os.environ["BUCKET"]

options = PipelineOptions(
    runner="DataflowRunner",
    project=project,
    region=os.environ["REGION"],
    temp_location=f"{bucket}/tmp",
    staging_location=f"{bucket}/staging",
)

with beam.Pipeline(options=options) as p:
    (
        p
        | "ReadCSV" >> beam.io.ReadFromText(f"{bucket}/input/tickets.csv", skip_header_lines=1)
        | "NormalizeText" >> beam.Map(clean_record)
        | "FilterEmpty" >> beam.Filter(lambda x: x is not None)
        | "WriteClean" >> beam.io.WriteToText(f"{bucket}/processed/tickets", file_name_suffix=".tsv")
    )
EOF
printf "label,text\nbilling,Double   charged on invoice\nauth,Cannot   reset MFA\n" | gsutil cp - "${BUCKET}/input/tickets.csv"
```

!!! tip "Local test before DataflowRunner"
    During development, test with `runner="DirectRunner"` on a 100-row sample to catch syntax/logic bugs in seconds before submitting a distributed `DataflowRunner` job.

### Step 4: Submit a PySpark Preprocessing Job to Dataproc Serverless

When your team already maintains Spark dataframe transforms, run them with **Dataproc Serverless** (`gcloud dataproc batches submit pyspark`)—zero cluster provisioning required:

```bash
[labuser@container ~]$ cat > spark_prep.py << 'EOF'
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, when
import sys

spark = SparkSession.builder.appName("pmle-d2-prep").getOrCreate()
df = spark.read.option("header", True).csv(sys.argv[1])
clean = df.withColumn("is_urgent", when(col("label") == "auth", 1).otherwise(0))
clean.write.mode("overwrite").parquet(sys.argv[2])
EOF
gsutil cp spark_prep.py "${BUCKET}/code/spark_prep.py"
gcloud dataproc batches submit pyspark "${BUCKET}/code/spark_prep.py" \
  --region="${REGION}" \
  -- "${BUCKET}/input/tickets.csv" "${BUCKET}/parquet/tickets/"
```

### Step 5: Clean Up Lab Resources

```bash
[labuser@container ~]$ bq rm -r -f -d "${PROJECT_ID}:pmle_d2"
gsutil -m rm -r "${BUCKET}"
```

---

## 🧠 Quick Quiz - Data Exploration & Preprocessing

<quiz>
You have 4 TB of structured clickstream data already stored in BigQuery and need to compute rolling 7-day user aggregations and deterministic train/test splits. Which tool is the simplest, most cost-effective choice?

- [ ] Load all data into a pandas DataFrame in Workbench
- [x] BigQuery SQL using window functions and `FARM_FINGERPRINT`
- [ ] Export to CSV and process with `awk`
- [ ] Create a custom GKE Spark cluster manually

Why are millions of small JPEG files often packaged into sharded TFRecord files in Cloud Storage before large-scale distributed training?

- [ ] TFRecord automatically labels unlabeled images
- [x] Sequential reads of larger shards eliminate per-object GCS API request overhead and I/O bottlenecks
- [ ] Cloud Storage cannot store `.jpg` files over 100 KB
- [ ] TFRecord encrypts PII automatically

Which statement best distinguishes Dataflow from Dataproc on Google Cloud?

- [ ] Dataflow only runs SQL; Dataproc only runs streaming jobs
- [x] Dataflow runs serverless Apache Beam for unified batch/streaming pipelines; Dataproc runs managed Apache Spark/Hadoop workloads
- [ ] Dataproc cannot read from Cloud Storage
- [ ] Dataflow requires manual VM sizing before every run
</quiz>

---

### 📝 Next Step

Continue to **[Handling PII & Sensitive Training Data with Cloud DLP](../pii-privacy-sensitive-data-protection/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
