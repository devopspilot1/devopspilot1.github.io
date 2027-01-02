---
title: "Domain 3: Scaling Prototypes into ML Models"
description: "PMLE Domain 3 guide to model selection, custom training, hyperparameter tuning, foundation-model fine-tuning, and CPU, GPU, and TPU training."
---

# Domain 3: Scaling Prototypes into ML Models

← [Back to PMLE Learning Path](../index.md)

<small>Official exam weight: approximately 21% — the highest-weighted domain.</small>

## Before you start: prerequisites

Complete the [common Machine Learning Fundamentals guide](../prerequisites/index.md) and the [Domain 3 Prerequisites: Model Selection, Training & Accelerators](prerequisites/index.md) guide, including the hands-on Iris classification example.

Before working through custom training and tuning, be comfortable with:

- Writing and running small Python scripts and functions.
- Separating input features from the target label.
- Training a model and evaluating it on data it has not seen.
- The meaning of overfitting, underfitting, and hyperparameters.
- The high-level difference between CPU, GPU, and TPU hardware.

You do not need to implement neural networks or derive gradient-descent equations from scratch. Learn tensors, distributed training, and accelerator details in the relevant lessons.

## Official objectives

### 3.1 Build models for cost, complexity, latency, and scalability

- Choose an appropriate model type, such as ARIMA, deep neural networks (DNNs), or large language models (LLMs).
- Select a suitable product, such as Agent Platform AutoML, BigQuery ML, or Agent Platform Pipelines.
- Choose a deployment strategy.
- Select modeling techniques that meet interpretability requirements.

### 3.2 Train models

- Organize tabular, text, speech, image, and video training data in services such as Cloud Storage and BigQuery.
- Ingest structured and unstructured data into training pipelines.
- Understand Agent Platform custom training, Kubeflow on GKE, Agent Platform AutoML, and Tabular Workflows.
- Troubleshoot model training failures.
- Perform hyperparameter tuning.
- Understand when and how to fine-tune foundation models from Agent Platform and Model Garden.

### 3.3 Choose appropriate training hardware

- Evaluate CPU, GPU, and TPU options.
- Understand distributed training on GPUs and TPUs using data and model parallelism.

## Guided labs and practice

| Status | Chapter | Exam objective |
|---|---|---|
| Available | [Domain 3 Prerequisites: Model Selection, Training & Accelerators](prerequisites/index.md) | Foundations |
| Available | [Model Selection, Interpretability & Tabular Workflows](model-selection-and-tabular-workflows/index.md) | 3.1 |
| Available | [Custom Training Jobs, Data Ingestion & Packaging](custom-training-jobs-and-packaging/index.md) | 3.2 |
| Available | [Hyperparameter Tuning & Troubleshooting Training Failures](hyperparameter-tuning-and-troubleshooting/index.md) | 3.2 |
| Available | [Foundation Model Fine-Tuning (Prompting vs Tuning vs LoRA)](foundation-model-fine-tuning/index.md) | 3.2 |
| Available | [CPU, GPU, TPU & Distributed Training (Data vs Model Parallelism)](accelerators-and-distributed-training/index.md) | 3.3 |
| Available | [Capstone 3: Scalable Custom Training & Tuning Pipeline](capstone-scalable-training-pipeline/index.md) | 3.1–3.3 |

## Google Skills

[Open the official PMLE learning path](https://www.skills.google/paths/17) for the current training, model development, and accelerator activities.

## Exam focus

This is the largest exam domain. Practise selecting a model and training approach from requirements rather than memorizing product descriptions. Be able to discuss cost, complexity, latency, scalability, interpretability, data shape, and accelerator constraints.

---

{% include-markdown ".partials/subscribe-guides.md" %}
