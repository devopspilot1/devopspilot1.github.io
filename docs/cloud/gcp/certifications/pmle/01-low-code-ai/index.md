---
title: "Domain 1: Architecting Low-Code AI Solutions"
description: "Prepare for PMLE exam Domain 1 with BigQuery ML, Agent Platform AutoML, Google Cloud AI APIs, Model Garden, and foundation models."
---

# Domain 1: Architecting Low-Code AI Solutions

← [Back to PMLE Learning Path](../index.md)

<small>Official exam weight: approximately 13%</small>

This domain tests your ability to choose and build low-code AI solutions that fit a business problem. It is broader than MLOps: you must recognize when SQL-based ML, AutoML, a prebuilt AI API, or a foundation model is the right approach.

## Choosing the right low-code AI option

```mermaid
graph TD
    A["Business Problem"] --> B{"Prebuilt API fits?"}
    B -->|Yes| C["Vision / Document AI / Translate"]
    B -->|No| D{"Data in BigQuery & SQL model fits?"}
    D -->|Yes| E["BigQuery ML"]
    D -->|No| F{"Need custom tabular/image/text model?"}
    F -->|Yes| G["AutoML"]
    F -->|No| H["Model Garden / Gemini"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B,D,F route
    class C,E,G,H service
```

## Before you start: prerequisites

Start with the [common Machine Learning Fundamentals guide](../prerequisites/index.md) and the [Domain 1 Prerequisites: SQL & Low-Code AI Basics](prerequisites/index.md) guide. In particular, understand:

- Classification (predicting a category) versus regression (predicting a number).
- The meaning of features, labels, training, evaluation, and prediction.
- The difference between classification, forecasting, and clustering.
- Basic SQL concepts: `SELECT`, `FROM`, `WHERE`, `GROUP BY`, and working with tables (`project.dataset.table`).

**For the BigQuery ML lab:** your Google Cloud CLI and project are assumed to be already configured. You will use BigQuery SQL and the `bq` command-line tool. No previous ML model-building experience is required.

## Official objectives

### 1.1 BigQuery ML and AutoML on Gemini Enterprise Agent Platform

Prepare to:

- Match classification, regression, forecasting, and clustering tasks to appropriate model types.
- Perform feature engineering and feature selection in BigQuery ML.
- Generate predictions with BigQuery ML.
- Train models using Agent Platform AutoML.
- Fine-tune Gemini models using BigQuery.

### 1.2 Google Cloud AI APIs and foundation models

Prepare to:

- Select models from Gemini Enterprise Agent Platform Model Garden.
- Choose industry APIs such as Document AI, Vision, and Translate.
- Build or tune solutions using Gemini, Imagen, Veo, and models as a service in Model Garden.
- Balance cost, latency, and availability in Gemini-based applications.

## Guided labs and practice

| Status | Chapter | Exam objective |
|---|---|---|
| Available | [Build a multiclass classification model with BigQuery ML](bigquery-ml-classification/index.md) | 1.1 |
| Available | [BigQuery ML regression, forecasting, and clustering](bigquery-ml-regression-forecasting-clustering/index.md) | 1.1 |
| Available | [Feature engineering and feature selection with BigQuery ML](bigquery-ml-feature-engineering/index.md) | 1.1 |
| Available | [Train a tabular model with Agent Platform AutoML](automl-tabular/index.md) | 1.1 |
| Available | [Fine-tune and invoke Gemini models using BigQuery](bigquery-gemini-fine-tuning/index.md) | 1.1 |
| Available | [Select and invoke a foundation model from Model Garden](model-garden-foundation-models/index.md) | 1.2 |
| Available | [Build an AI API solution with Document AI or Vision](ai-apis-document-vision/index.md) | 1.2 |
| Available | [Evaluate Gemini application cost, latency, and availability](gemini-cost-latency-availability/index.md) | 1.2 |
| Available | [Capstone 1: Real-Time E-Commerce Churn & Support AI Platform](capstone-ecommerce-churn-and-support-ai/index.md) | 1.1–1.2 |

## Official training

[Open the Google Skills PMLE learning path](https://www.skills.google/paths/17). Select activities relevant to low-code ML, BigQuery, AutoML, and foundation models. The Skills path contains 17 activities overall; it is not divided into these exact six exam-domain pages.

## Knowledge checkpoint

Before moving on, make sure you can explain:

1. When BigQuery ML is a better fit than a custom training job.
2. How classification, regression, forecasting, and clustering differ.
3. When to choose an industry AI API versus a foundation model.
4. How cost, latency, and availability influence model selection.

---

{% include-markdown ".partials/subscribe-guides.md" %}
