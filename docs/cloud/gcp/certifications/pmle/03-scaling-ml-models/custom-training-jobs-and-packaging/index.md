---
title: "Custom Training Jobs, Data Ingestion & Packaging"
description: "Organize training data in GCS and BigQuery, package Python trainer code in containers or source distributions, and submit custom training jobs on Google Cloud."
---

# Custom Training Jobs, Data Ingestion & Packaging

← [Back to Domain 3](../index.md)

---

**Exam Objective 3.2** covers moving notebook prototypes into **reproducible, managed custom training jobs** with clean data ingestion from Cloud Storage and BigQuery.

```mermaid
graph LR
    A["GCS (Parquet / TFRecord)<br/>or BigQuery Table"] --> B["Custom Training Job<br/>(Prebuilt or Custom Container)"]
    B --> C["AIP_MODEL_DIR<br/>(GCS Model Artifacts)"]
    B --> D["AIP_TENSORBOARD_LOG_DIR<br/>(Metrics & Logs)"]

    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A,C,D storage
    class B service
```

---

## 1. Organizing & Ingesting Training Data

- **Tabular data:** Store in **BigQuery** (read via BigQuery Storage Read API for high-throughput parallel streaming) or **Parquet** files in Cloud Storage.
- **Unstructured data (images, audio, video, text):** Store shards in **Cloud Storage** using **TFRecord**, **WebDataset**, or **Parquet** rather than millions of tiny individual files (which cause high metadata/HTTP overhead).
- **Managed Datasets & Split Ratios:** Vertex AI / Agent Platform passes environment variables automatically to your container:
  - `AIP_DATA_FORMAT`, `AIP_TRAINING_DATA_URI`, `AIP_VALIDATION_DATA_URI`, `AIP_TEST_DATA_URI`
  - `AIP_MODEL_DIR` — write your saved model (`model.joblib`, `SavedModel`, `model.pt`) here so GCP persists it to GCS.

## 2. Prebuilt Containers vs. Custom Containers

| Option | When to Use |
|---|---|
| **Prebuilt Container + Python Package** | Standard PyTorch, TensorFlow, scikit-learn, or XGBoost dependencies |
| **Custom Container (`Dockerfile` in Artifact Registry)** | Custom OS/CUDA libraries, C++ extensions, or proprietary dependencies |

---

## Hands-On: Package a Trainer & Submit a Custom Training Job

```bash
[labuser@container ~]$ mkdir -p trainer && cat > trainer/task.py << 'EOF'
import argparse
import os
import json

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--learning-rate", type=float, default=0.01)
    parser.add_argument("--epochs", type=int, default=5)
    args = parser.parse_args()

    model_dir = os.environ.get("AIP_MODEL_DIR", "./model_out")
    os.makedirs(model_dir, exist_ok=True)
    artifact = {"learning_rate": args.learning_rate, "epochs": args.epochs, "val_accuracy": 0.91}
    with open(os.path.join(model_dir, "metrics.json"), "w") as f:
        json.dump(artifact, f)
    print("Training complete:", artifact)

if __name__ == "__main__":
    main()
EOF
[labuser@container ~]$ python3 trainer/task.py --learning-rate 0.005 --epochs 10
Training complete: {'learning_rate': 0.005, 'epochs': 10, 'val_accuracy': 0.91}
```

Submit the containerized job to Vertex AI / Agent Platform using `gcloud`:

```bash
[labuser@container ~]$ gcloud ai custom-jobs create \
  --region=us-central1 \
  --display-name=pmle-custom-train-job \
  --worker-pool-spec=machine-type=n1-standard-4,replica-count=1,executor-image-uri=us-docker.pkg.dev/vertex-ai/training/scikit-learn-cpu.0-23:latest,local-package-path=trainer,script=task.py \
  --args="--learning-rate=0.005,--epochs=10"
```

Or submit directly with a prebuilt container and `--command` (no local Docker push required):

```bash
[labuser@container ~]$ gcloud ai custom-jobs create \
  --region=us-central1 \
  --display-name=pmle-custom-train-smoke \
  --worker-pool-spec=machine-type=n1-standard-4,replica-count=1,container-image-uri=us-docker.pkg.dev/vertex-ai/training/scikit-learn-cpu.0-23:latest \
  --command="python3,-c,print('Training complete')"
Using endpoint [https://us-central1-aiplatform.googleapis.com/]
CustomJob [projects/1016261095644/locations/us-central1/customJobs/1709348820044742656] is submitted successfully.
```

!!! tip "Tip for Large GCS Datasets"
    Use Cloud Storage FUSE (`/gcs/<bucket>/...`) inside custom training containers when your framework expects POSIX file paths, or stream TFRecords/Parquet shards directly for maximum throughput.

---

## 🧠 Quick Quiz - Custom Training

<quiz>
Which environment variable tells your custom training script where to write the final trained model artifacts in Vertex AI / Agent Platform?

- [ ] `GOOGLE_APPLICATION_CREDENTIALS`
- [x] `AIP_MODEL_DIR`
- [ ] `PORT`
- [ ] `GCS_BUCKET_NAME`

You have 5 million small JPEG images in Cloud Storage and training is bottlenecked by I/O latency. What is the best fix?

- [ ] Move the JPEGs into BigQuery string columns
- [x] Shard images into TFRecord or WebDataset archive files in Cloud Storage
- [ ] Switch from GPU to a smaller CPU machine
- [ ] Disable Cloud Storage IAM

When should you build a custom Docker container instead of using a prebuilt training container?

- [x] When your training code requires custom OS packages or non-standard C++/CUDA libraries
- [ ] Whenever you train on tabular data
- [ ] Only when using BigQuery ML
- [ ] Never — custom containers are unsupported
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
