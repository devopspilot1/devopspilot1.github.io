---
title: "Domain 5: Automating and Orchestrating ML Pipelines"
description: "PMLE Domain 5 guide to data and model validation, pipeline orchestration, preprocessing consistency, retraining policies, and CI/CD/CT."
---

# Domain 5: Automating and Orchestrating ML Pipelines

← [Back to PMLE Learning Path](../index.md)

<small>Official exam weight: approximately 18%</small>

## Before you start: prerequisites

Complete the [common Machine Learning Fundamentals guide](../prerequisites/index.md) and the [Domain 5 Prerequisites: DAGs, Orchestration & CI/CD/CT](prerequisites/index.md) guide, particularly the end-to-end ML workflow and the distinction between training, evaluation, and inference.

You should also understand:

- What a repeatable script or automated task does.
- Basic Python scripts, functions, and command-line execution.
- The idea of a dependency: one step may need the output of an earlier step.
- Basic YAML or JSON configuration.
- CI/CD fundamentals such as source control, build, test, and deployment.

You do not need prior experience with an ML pipeline product. This domain introduces orchestration and continuous training step by step.

## Official objectives

### 5.1 Develop end-to-end ML pipelines

- Validate data and models.
- Build and orchestrate pipelines using managed or unmanaged services, templates, or custom solutions.
- Understand Agent Platform Pipelines, Managed Service for Apache Airflow, and Ray on Agent Platform.
- Ensure preprocessing is consistent between training and serving.

### 5.2 Automate model retraining

- Determine an appropriate retraining policy.
- Deploy models through continuous integration, continuous delivery, and continuous training (CI/CD/CT) pipelines, including Cloud Build.

## Guided labs and practice

| Status | Chapter | Exam objective |
|---|---|---|
| Available | [Domain 5 Prerequisites: DAGs, Orchestration & CI/CD/CT](prerequisites/index.md) | Foundations |
| Available | [End-to-End ML Pipelines with KFP & Agent Platform Pipelines](vertex-ai-pipelines-kfp/index.md) | 5.1 |
| Available | [Data & Model Validation Gates & Preprocessing Parity](data-model-validation-and-preprocessing-parity/index.md) | 5.1 |
| Available | [Automated Retraining Policies & Event-Driven Triggers](continuous-training-retraining-policies/index.md) | 5.2 |
| Available | [CI/CD/CT Workflows with Cloud Build](cicd-ct-with-cloud-build/index.md) | 5.2 |
| Available | [Capstone 5: Automated CI/CD/CT Retraining Pipeline](capstone-automated-ct-pipeline/index.md) | 5.1–5.2 |

## Google Skills

[Open the official PMLE learning path](https://www.skills.google/paths/17) for the current pipeline and MLOps activities.

## Exam focus

Understand the distinction between a standalone training job and a repeatable multi-step pipeline. Be able to choose managed or self-managed orchestration, determine when retraining should occur, and explain how CI/CD/CT reduces manual and inconsistent model releases.

---

{% include-markdown ".partials/subscribe-guides.md" %}
