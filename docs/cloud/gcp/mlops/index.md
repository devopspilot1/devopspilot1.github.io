---
title: "Google Cloud Professional Machine Learning Engineer Learning Path"
description: "A practical, exam-aligned Google Cloud Professional Machine Learning Engineer course with guided command-line labs and scenario-based practice."
---

# Google Cloud Professional Machine Learning Engineer

← [Back to Google Cloud](../index.md)

This learning path is designed to help you build practical skills across the full machine learning lifecycle on Google Cloud and prepare for the **Professional Machine Learning Engineer (PMLE)** certification.

The course follows Google's **Professional Machine Learning Engineer exam guide as of June 1, 2026**. It covers traditional ML and generative AI, not only MLOps. The six exam domains include low-code AI, data and model collaboration, scaling model development, serving, pipeline automation, and monitoring.

!!! important "Use the current exam guide"
    The June 1, 2026 exam guide uses **Gemini Enterprise Agent Platform** terminology. Older tutorials and product documentation may still use names such as Vertex AI. Use the [official product-name mapping](https://docs.cloud.google.com/gemini-enterprise-agent-platform/vertex-ai-name-changes) when you encounter older terminology.

## Official certification resources

- **[Official PMLE certification page](https://cloud.google.com/learn/certification/machine-learning-engineer)** — exam format, registration, recommended experience, and preparation information.
- **[Official exam guide — June 1, 2026](https://services.google.com/fh/files/misc/professional_machine_learning_engineer_exam_guide_english_new.pdf)** — authoritative list of exam domains and objectives.

Use the official exam guide as the source of truth for exam coverage. The DevOpsPilot material provides practical implementation walkthroughs and validation steps for selected objectives.

## Course structure

| Domain | Exam weight | Focus |
|---|---:|---|
| [1. Architecting low-code AI solutions](01-low-code-ai/index.md) | ~13% | BigQuery ML, Agent Platform AutoML, AI APIs, foundation models |
| [2. Collaborating to manage data and models](02-data-and-models/index.md) | ~16% | Data preparation, features, notebooks, experiments, evaluation, lineage |
| [3. Scaling prototypes into ML models](03-scaling-ml-models/index.md) | ~21% | Model choice, custom training, tuning, foundation-model fine-tuning, accelerators |
| [4. Serving and scaling models](04-serving-and-scaling/index.md) | ~20% | Batch/online inference, containers, Model Registry, rollout, endpoints |
| [5. Automating and orchestrating ML pipelines](05-ml-pipelines/index.md) | ~18% | Validation, orchestration, preprocessing consistency, retraining, CI/CD/CT |
| [6. Monitoring AI solutions](06-monitoring-ai/index.md) | ~13% | AI security, responsible AI, explainability, drift, skew, GenAI evaluation |

## Start here if you are new to machine learning

If you are starting from zero, begin with the **[Machine Learning Fundamentals for Complete Beginners](prerequisites/index.md)** guide before studying the exam domains. It introduces Python and data basics, the essential ML vocabulary, beginner-level mathematics, the model lifecycle, evaluation metrics, and a complete local Iris classification example.

You do not need to be a data scientist before starting. Complete the beginner guide, then follow the six domains in order. Each domain also includes a short list of additional prerequisites relevant to that topic.

## Recommended learning sequence

1. Read the [exam objective map](exam-guide/index.md) before starting.
2. Complete the [first BigQuery ML classification lab](01-low-code-ai/bigquery-ml-classification/index.md).
3. Complete the remaining guided labs as they are added to each domain.
4. Practise scenario-based questions and explain why the selected service or design is appropriate.

## Lab environment and cost

The practical labs use Google Cloud services directly. Unless a chapter says otherwise, use your own dedicated learning project or an authorized training project, and follow the commands and resource names shown in each lab. Do not use production projects or shared datasets.

Some exam topics require real managed Google Cloud services; local emulators do not reproduce the full behavior of managed training, serving, pipeline, IAM, or monitoring services. Review pricing before running a lab, follow resource limits, and delete billable resources after each exercise.

## How each guided lab is structured

Each practical chapter aims to include:

- Exam domain and objective mapping
- Scenario, architecture, and learning outcomes
- Prerequisites and lab environment
- Numbered implementation steps with commands or SQL
- Expected outputs and validation checks
- Troubleshooting and cleanup
- A short knowledge check and exam-style reasoning

## First lab

[Build a multiclass classification model with BigQuery ML](01-low-code-ai/bigquery-ml-classification/index.md)

This lab introduces SQL-based model creation, evaluation, and prediction using a public dataset through the `gcloud` and `bq` command-line tools. It is an introductory exercise for Domain 1.1, not a substitute for the broader AutoML, forecasting, clustering, and Gemini fine-tuning objectives.

---

{% include-markdown ".partials/subscribe-guides.md" %}
