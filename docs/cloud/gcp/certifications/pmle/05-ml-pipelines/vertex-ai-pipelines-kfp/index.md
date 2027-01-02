---
title: "End-to-End ML Pipelines with KFP & Agent Platform Pipelines"
description: "Build and orchestrate serverless ML pipelines with Kubeflow Pipelines (KFP) on Agent Platform Pipelines, and compare Composer and Ray (PMLE Objective 5.1)."
---

# End-to-End ML Pipelines with KFP & Agent Platform Pipelines

← [Back to Domain 5](../index.md)

---

**Exam Objective 5.1** tests choosing and building the right orchestration engine: **Agent Platform Pipelines (KFP)**, **Cloud Composer (Apache Airflow)**, or **Ray on Agent Platform**.

---

## 1. Orchestration Service Selection

| Service | Best When |
|---|---|
| **Agent Platform Pipelines (KFP v2)** | Serverless ML workflows with automatic **ML Metadata lineage**, artifact tracking (`Dataset`, `Model`, `Metrics`), and pay-per-step billing |
| **Cloud Composer (Managed Airflow)** | Complex enterprise ETL/ELT schedules across BigQuery, Dataflow, SaaS APIs, and non-ML systems already standardized on Airflow DAGs |
| **Ray on Agent Platform** | Python-native distributed compute, RL, or parallel data/training workloads in a single cluster |
| **Google Cloud Pipeline Components (GCPC)** | Prebuilt KFP components for AutoML, CustomTrainingJob, ModelUpload, and EndpointDeploy — avoids writing boilerplate |

---

## Hands-On: Define and Compile a KFP v2 Pipeline

```bash
[labuser@container ~]$ cat > kfp_pipeline_demo.py << 'EOF'
# Minimal KFP v2 pipeline definition (install kfp to compile to pipeline.yaml)
PIPELINE_SPEC = """
from kfp import dsl
from kfp.dsl import Input, Output, Dataset, Model, Metrics

@dsl.component(base_image="python:3.11")
def prep_data(out_data: Output[Dataset]):
    with open(out_data.path, "w") as f:
        f.write("x,y\\n1,0\\n2,1\\n")

@dsl.component(base_image="python:3.11")
def train_model(in_data: Input[Dataset], out_model: Output[Model], metrics: Output[Metrics]):
    metrics.log_metric("roc_auc", 0.92)
    with open(out_model.path, "w") as f:
        f.write("model-weights-v1")

@dsl.pipeline(name="pmle-e2e-pipeline")
def ml_pipeline():
    prep = prep_data()
    train_model(in_data=prep.outputs["out_data"])
"""
print("KFP v2 pipeline template ready (2 components: prep_data -> train_model)")
EOF
[labuser@container ~]$ python3 kfp_pipeline_demo.py
KFP v2 pipeline template ready (2 components: prep_data -> train_model)
```

Compile and submit to Vertex AI Pipelines (`aiplatform.PipelineJob`):

```bash
[labuser@container ~]$ python3 -c "
from kfp import compiler
from google.cloud import aiplatform
# After defining @dsl.pipeline ml_pipeline():
compiler.Compiler().compile(ml_pipeline, package_path='pipeline.yaml')
job = aiplatform.PipelineJob(
    display_name='pmle-kfp-smoke',
    template_path='pipeline.yaml',
    pipeline_root='gs://PROJECT_ID-labconfig-bucket/kfp-root',
)
job.submit()
"
Creating PipelineJob
PipelineJob created. Resource name: projects/612713675416/locations/us-east1/pipelineJobs/pmle-e2e-pipeline-20270102211121
```

---

## 🧠 Quick Quiz - ML Pipelines

<quiz>
Why is Vertex AI Pipelines (KFP v2) usually preferred over Cloud Composer for ML training and evaluation workflows?

- [ ] Cloud Composer cannot schedule jobs
- [x] It is serverless, tracks ML Metadata lineage automatically, and integrates natively with Google Cloud Pipeline Components
- [ ] KFP does not use containers
- [ ] Cloud Composer only supports Java

When IS Cloud Composer (Apache Airflow) the better choice?

- [x] When orchestrating broad enterprise data engineering DAGs across many non-ML systems alongside existing Airflow operators
- [ ] For sub-10ms online model serving
- [ ] For single-node local notebook testing
- [ ] For storing Docker images
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
