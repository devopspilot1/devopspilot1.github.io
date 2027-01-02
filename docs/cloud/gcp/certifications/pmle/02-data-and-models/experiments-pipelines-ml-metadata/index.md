---
title: "Tracking ML Experiments, Pipelines, and ML Metadata"
description: "PMLE Domain 2.3 hands-on guide: compare Vertex AI Experiments, Pipelines, and Kubeflow Pipelines, and track parameters, metrics, and artifact lineage with ML Metadata."
---

# Tracking ML Experiments, Pipelines, and ML Metadata

← [Back to Domain 2](../index.md) | [Domain 2 Prerequisites](../prerequisites/index.md)

---

**Exam mapping:** Domain 2 — Objective 2.3 — selecting development/experiment environments (Experiments, Pipelines, Kubeflow Pipelines) and tracking model artifacts, versions, and lineage with ML Metadata.

## Experiments, Pipelines, and ML Metadata

```mermaid
graph TD
    A["Notebook Prototype"] --> B["Vertex AI Experiments<br/>(Runs, Params, Metrics)"]
    B --> C["Best Run Selected"]
    C --> D["Vertex AI Pipelines / KFP<br/>(Reproducible DAG)"]
    D --> E["ML Metadata<br/>(Dataset -> Job -> Model Lineage)"]
    E --> F["Model Registry"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A client
    class B,C,D service
    class E,F storage
```

## Choosing the Right Experiment & Workflow Tool

| Tool | When to Use It | Key Strength |
|---|---|---|
| **Vertex AI Experiments** | Interactive prototyping in notebooks/scripts | Lightweight logging of hyperparameters (`log_params`), metrics (`log_metrics`), and run comparison tables |
| **Vertex AI Pipelines** | Productionizing repeatable multi-step workflows | Serverless managed **Kubeflow Pipelines (KFP)** execution with automatic **ML Metadata** lineage |
| **Self-managed Kubeflow Pipelines on GKE** | Strict custom Kubernetes/on-prem/multi-cloud requirements | Full cluster control at the cost of managing GKE nodes and KFP upgrades |
| **Vertex AI ML Metadata** | Auditing which dataset + code + run produced a model | Automatic graph of **Artifacts** (datasets, models), **Executions** (steps), and **Contexts** (experiments/runs) |

---

## Hands-On Lab: Log Runs & Lineage with Vertex AI Experiments + ML Metadata

### Step 1: Enable Vertex AI API

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"
gcloud services enable aiplatform.googleapis.com
pip3 install --quiet google-cloud-aiplatform scikit-learn
```

### Step 2: Run Multiple Experiments & Log Params, Metrics, and Artifact Lineage

```bash
[labuser@container ~]$ cat > run_experiments.py << 'EOF'
import os
from google.cloud import aiplatform
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score, f1_score

project = os.environ["PROJECT_ID"]
region = os.environ["REGION"]
aiplatform.init(project=project, location=region, experiment="pmle-d2-churn-exp")

X, y = load_breast_cancer(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Log a dataset artifact into ML Metadata so every run links back to it
dataset_artifact = aiplatform.Artifact.create(
    schema_title="system.Dataset",
    display_name="breast-cancer-demo-v1",
    uri=f"gs://{project}-pmle-d2/datasets/v1",
)

for c_val in [0.1, 1.0, 10.0]:
    run_name = f"logreg-c-{str(c_val).replace('.', '-')}"
    with aiplatform.start_run(run=run_name):
        model = LogisticRegression(C=c_val, max_iter=5000).fit(X_train, y_train)
        probs = model.predict_proba(X_test)[:, 1]
        preds = model.predict(X_test)

        aiplatform.log_params({"model_type": "LogisticRegression", "C": c_val})
        aiplatform.log_metrics({
            "roc_auc": float(roc_auc_score(y_test, probs)),
            "f1": float(f1_score(y_test, preds)),
        })
        with aiplatform.start_execution(
            schema_title="system.ContainerExecution",
            display_name=f"train-{run_name}",
        ) as execution:
            execution.assign_input_artifacts([dataset_artifact])

# Compare all runs in a single DataFrame
df = aiplatform.get_experiment_df("pmle-d2-churn-exp")
print(df[["run_name", "param.C", "metric.roc_auc", "metric.f1"]])
EOF
python3 run_experiments.py
        run_name  param.C  metric.roc_auc  metric.f1
0  logreg-c-10-0     10.0        0.995742   0.965517
1   logreg-c-1-0      1.0        0.997707   0.965517
2   logreg-c-0-1      0.1        0.998035   0.972222
```

### Step 3: Clean Up the Demo Experiment

```bash
[labuser@container ~]$ python3 -c "
import os
from google.cloud import aiplatform
aiplatform.init(project=os.environ['PROJECT_ID'], location=os.environ['REGION'])
exp = aiplatform.Experiment('pmle-d2-churn-exp')
exp.delete(delete_backing_tensorboard_runs=True)
"
```

---

## 🧠 Quick Quiz - Experiments & ML Metadata

<quiz>
Your compliance auditor asks which exact dataset snapshot and hyperparameters produced Model Version 7 currently serving in production. Which GCP capability answers this question?

- [ ] Cloud Monitoring uptime checks
- [x] Vertex AI ML Metadata (Artifacts, Executions, and Contexts lineage graph)
- [ ] Cloud Logging HTTP access logs
- [ ] Cloud Build trigger history

When should you graduate from Vertex AI Experiments in a notebook to Vertex AI Pipelines?

- [ ] When you only need to run a one-off `SELECT` query
- [x] When you need automated, repeatable, scheduled multi-step training with built-in caching and lineage
- [ ] When you want to disable IAM permissions
- [ ] When your dataset fits in 10 rows
</quiz>

---

### 📝 Next Step

Continue to **[Evaluating Predictive & Generative AI Models (Including LLM-as-a-Judge)](../evaluating-predictive-and-genai-models/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
