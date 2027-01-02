---
title: "Domain 6: Monitoring AI Solutions"
description: "PMLE Domain 6 guide to AI security, responsible AI, explainability, model monitoring, drift, skew, and generative AI evaluation."
---

# Domain 6: Monitoring AI Solutions

← [Back to PMLE Learning Path](../index.md)

<small>Official exam weight: approximately 13%</small>

## Before you start: prerequisites

Complete the [common Machine Learning Fundamentals guide](../prerequisites/index.md) and the [Domain 6 Prerequisites: AI Security, Drift, Skew & Observability](prerequisites/index.md) guide, especially its sections on classification/regression metrics, model evaluation, and the ML lifecycle.

Review these concepts before the monitoring lessons:

- Mean, percentages, distributions, and why data values can change over time.
- Accuracy, precision, recall, and the difference between a model error and an infrastructure error.
- **Bias:** systematic differences in model outcomes across groups.
- **Data drift:** a change in the input data distribution.
- **Training-serving skew:** a mismatch between the data used for training and the data supplied at prediction time.
- Basic security ideas such as sensitive data, access control, and prompt injection.

The domain lessons explain how to identify and respond to these risks in AI systems.

## Official objectives

### 6.1 Identify risks to AI solutions

- Protect systems from data or model leaks and unintentional exploitation, including data exfiltration, malicious prompting, and sharing sensitive data with LLMs.
- Understand controls such as regular expressions, safety filters, and Model Armor.
- Align with responsible AI practices, including monitoring for bias.
- Understand model explainability on Agent Platform, including Agent Platform Inference.

### 6.2 Monitor, test, and troubleshoot AI solutions

- Configure Model Monitoring on Gemini Enterprise Agent Platform for continuous evaluation metrics on production models.
- Monitor training-serving skew, data drift, concept drift, and feature attribution drift.
- Monitor, test, and evaluate generative AI solutions.

## Guided labs and practice

| Status | Chapter | Exam objective |
|---|---|---|
| Available | [Domain 6 Prerequisites: AI Security, Drift, Skew & Observability](prerequisites/index.md) | Foundations |
| Available | [AI Security, Prompt Injection Defense & Model Armor](ai-security-safety-and-model-armor/index.md) | 6.1 |
| Available | [Responsible AI, Bias Monitoring & Model Explainability](responsible-ai-and-explainability/index.md) | 6.1 |
| Available | [Continuous Model Monitoring: Skew, Data Drift & Concept Drift](model-monitoring-skew-and-drift/index.md) | 6.2 |
| Available | [Monitoring, Testing & Troubleshooting Generative AI](monitoring-and-evaluating-genai/index.md) | 6.2 |
| Available | [Capstone 6: End-to-End AI Guardrails & Drift Monitoring](capstone-ai-observability-and-guardrails/index.md) | 6.1–6.2 |

## Google Skills

[Open the official PMLE learning path](https://www.skills.google/paths/17) for the current model monitoring, evaluation, and responsible AI activities.

## Exam focus

Be able to distinguish training-serving skew, data drift, concept drift, and feature attribution drift. Also understand that AI monitoring includes security, responsible AI, explainability, and generative AI evaluation—not only infrastructure metrics.

---

{% include-markdown ".partials/subscribe-guides.md" %}
