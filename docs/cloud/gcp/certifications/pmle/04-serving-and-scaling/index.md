---
title: "Domain 4: Serving and Scaling Models"
description: "PMLE Domain 4 guide to batch and online inference, model packaging, Model Registry, rollout strategies, endpoints, and serving scale."
---

# Domain 4: Serving and Scaling Models

← [Back to PMLE Learning Path](../index.md)

<small>Official exam weight: approximately 20%</small>

## Before you start: prerequisites

Complete the [common Machine Learning Fundamentals guide](../prerequisites/index.md) and the [Domain 4 Prerequisites: Inference, Containers & Serving Scale](prerequisites/index.md) guide. Make sure you can explain the difference between training a model and using it to make predictions (inference).

Also review these concepts:

- **Batch inference:** process a collection of prediction requests together.
- **Online inference:** return a prediction in response to an individual request.
- Basic HTTP/API concepts: request, response, endpoint, and status code.
- What a container image is and why an application may be packaged in a container.
- The meaning of latency, throughput, availability, and scaling.

You can learn the Google Cloud serving products and deployment options inside this domain.

## Official objectives

### 4.1 Serving models

- Deploy batch and online inference using appropriate services such as Agent Platform, Model Garden, Cloud Run, and GKE.
- Package and serve models such as PyTorch and XGBoost using prebuilt or custom containers.
- Organize and version models in Gemini Enterprise Agent Platform Model Registry.
- Implement A/B testing and canary deployments to compare model versions.
- Develop inference preprocessing and postprocessing.

### 4.2 Scaling online model serving

- Manage and serve features with Agent Platform Feature Store.
- Deploy models to public and private endpoints.
- Choose CPU, GPU, TPU, or edge hardware.
- Scale the serving backend based on throughput, including Agent Platform Inference and containerized serving.
- Tune models for production training and serving requirements.

## Guided labs and practice

| Status | Chapter | Exam objective |
|---|---|---|
| Available | [Domain 4 Prerequisites: Inference, Containers & Serving Scale](prerequisites/index.md) | Foundations |
| Available | [Batch vs. Online Inference & Service Selection](batch-vs-online-inference/index.md) | 4.1 |
| Available | [Model Registry, Versioning & Custom Serving Containers](custom-containers-and-model-registry/index.md) | 4.1 |
| Available | [Traffic Splitting, Canary Rollouts & Pre/Postprocessing](traffic-splitting-canary-ab-rollouts/index.md) | 4.1 |
| Available | [Private Endpoints, Hardware Sizing & Autoscaling](private-endpoints-and-autoscaling/index.md) | 4.2 |
| Available | [Capstone 4: Multi-Version Canary Serving Platform](capstone-production-serving-platform/index.md) | 4.1–4.2 |

## Google Skills

[Open the official PMLE learning path](https://www.skills.google/paths/17) for the current model deployment, prediction, and serving activities.

## Exam focus

Be ready to choose batch versus online prediction, managed versus containerized serving, and public versus private access. Understand how preprocessing, model versioning, rollout safety, hardware, latency, throughput, and cost affect the design.

---

{% include-markdown ".partials/subscribe-guides.md" %}
