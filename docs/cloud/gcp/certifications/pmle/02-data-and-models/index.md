---
title: "Domain 2: Collaborating to Manage Data and Models"
description: "PMLE Domain 2 guide to data exploration, preprocessing, Feature Store, notebooks, ML experiments, evaluation, artifacts, and lineage."
---

# Domain 2: Collaborating Within and Across Teams to Manage Data and Models

← [Back to PMLE Learning Path](../index.md)

<small>Official exam weight: approximately 16%</small>

## Before you start: prerequisites

Start with the [common Machine Learning Fundamentals guide](../prerequisites/index.md) and the [Domain 2 Prerequisites: ML Data, Python, and GCP Services](prerequisites/index.md) guide.

```mermaid
graph TD
    A["Raw Data<br/>(Tabular / Text / Images)"] --> B["BigQuery / Dataflow / Spark"]
    B --> C["Cloud DLP<br/>(PII Protection)"]
    C --> D["Feature Store<br/>(Offline + Online)"]
    D --> E["Workbench / Colab Enterprise"]
    E --> F["Experiments, ML Metadata & Eval"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d
    classDef storage  fill:#fce7f3,stroke:#f9a8d4,color:#831843

    class A client
    class B,C,E,F service
    class D storage
```

You should also be familiar with:

- Rows, columns, numerical and categorical data, and common data formats such as CSV.
- Basic Python variables, lists, functions, and package imports.
- Basic SQL filtering and aggregation.
- Missing values, duplicate records, and why training data must represent the real problem.
- The reason training and serving transformations must be consistent.

You can learn pandas, Dataflow, Spark, and managed feature services as you work through the relevant chapters; you do not need to master them beforehand.

## Official objectives

### 2.1 Exploring and preprocessing data for ML

- Organize tabular, text, and image data for experimentation, training, and serving.
- Select preprocessing tools based on scale and complexity: BigQuery SQL, Dataflow, Apache Spark, and in-memory Python frameworks.
- Create and consolidate features in Feature Store on Gemini Enterprise Agent Platform.
- Protect privacy and handle personally identifiable information (PII).

### 2.2 Model prototyping using notebooks

- Apply collaboration and security best practices to notebook environments.
- Prototype with Agent Platform Workbench or Colab Enterprise using PyTorch, scikit-learn, and JAX.
- Use foundation and open-source models from Model Garden in notebooks.

### 2.3 Tracking and running ML experiments

- Choose the right development and experiment environment, including Experiments on Agent Platform, Agent Platform Pipelines, and Kubeflow Pipelines.
- Evaluate predictive and generative AI solutions using appropriate metrics, including LLM-as-a-judge where appropriate.
- Track and compare model artifacts, versions, and lineage using Experiments and Agent Platform ML Metadata.

## Guided labs and practice

| Status | Chapter | Exam objective |
|---|---|---|
| Available | [Domain 2 Prerequisites: ML Data, Python & GCP Services](prerequisites/index.md) | Foundations |
| Available | [Data Exploration & Preprocessing: BigQuery SQL, Dataflow & Spark](data-preprocessing-bigquery-dataflow-spark/index.md) | 2.1 |
| Available | [Protecting Data Privacy and Handling PII (Cloud DLP)](pii-privacy-sensitive-data-protection/index.md) | 2.1 |
| Available | [Vertex AI Feature Store: Offline Training & Online Serving](feature-store-online-offline/index.md) | 2.1, 4.2 |
| Available | [Model Prototyping in Managed Notebooks (Workbench & Colab Enterprise)](managed-notebooks-workbench-colab/index.md) | 2.2 |
| Available | [Tracking ML Experiments, Pipelines & ML Metadata](experiments-pipelines-ml-metadata/index.md) | 2.3 |
| Available | [Evaluating Predictive & Generative AI Models (LLM-as-a-Judge)](evaluating-predictive-and-genai-models/index.md) | 2.3 |
| Available | [Capstone 2: Real-Time Fraud Feature Platform & Experimentation](capstone-fraud-feature-platform-and-experimentation/index.md) | 2.1–2.3 |

## Google Skills

[Open the official PMLE learning path](https://www.skills.google/paths/17) and select the activities covering data preparation, notebooks, experimentation, and model evaluation.

## Exam focus

Be prepared to justify tool selection. For example, BigQuery SQL may be the simplest choice for large analytical tables, while Dataflow or Spark may be more appropriate for complex or distributed transformations. Understand feature consistency, access control, data privacy, and lineage—not just the commands.

---

{% include-markdown ".partials/subscribe-guides.md" %}
