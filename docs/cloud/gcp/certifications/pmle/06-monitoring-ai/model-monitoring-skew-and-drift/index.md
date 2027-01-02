---
title: "Continuous Model Monitoring: Skew, Data Drift & Concept Drift"
description: "Configure Agent Platform Model Monitoring for training-serving skew, data drift, concept drift, and feature attribution drift (PMLE Objective 6.2)."
---

# Continuous Model Monitoring: Skew, Data Drift & Concept Drift

← [Back to Domain 6](../index.md)

---

**Exam Objective 6.2** requires knowing how **Vertex AI / Agent Platform Model Monitoring** detects distribution shifts and triggers alerts before business metrics collapse.

---

## Distance Metrics in Model Monitoring

- **Jensen-Shannon Divergence (JSD):** Measures distribution shift for **numerical** features (`0` = identical, larger = more drift).
- **L-infinity Distance (`L∞`):** Measures maximum frequency difference for **categorical** features (`0` = identical, `1` = disjoint).

## Monitoring Modes

1. **Skew Detection:** Compares live serving requests against the **training dataset** (catches pipeline bugs, unit mismatches, broken preprocessing).
2. **Drift Detection:** Compares recent serving requests against an **earlier serving baseline window** (catches real-world population shifts).
3. **Feature Attribution Drift:** Tracks whether top Shapley/IG feature importances shift unexpectedly over time.

---

## Hands-On: Create a Model Deployment Monitoring Job (`gcloud`)

```bash
[labuser@container ~]$ gcloud ai model-monitoring-jobs create \
  --region=us-central1 \
  --display-name=churn-endpoint-monitor \
  --endpoint=ENDPOINT_ID \
  --emails=mlops-alerts@example.com \
  --prediction-sampling-rate=0.2 \
  --monitoring-frequency=24 \
  --feature-skew-thresholds=monthly_spend=0.3,support_tickets=0.3 \
  --feature-drift-thresholds=monthly_spend=0.3,support_tickets=0.3
```

---

## 🧠 Quick Quiz - Model Monitoring

<quiz>
Which distance metric does Vertex AI Model Monitoring use for **categorical** features?

- [ ] Root Mean Squared Error
- [x] L-infinity (`L∞`) distance
- [ ] Cosine similarity only
- [ ] Perplexity

You deploy a model and Model Monitoring immediately triggers a **skew** alert on `account_age_days` on day 1. What is the most likely cause?

- [x] A training-serving preprocessing bug (e.g., training passed days, production passes seconds/years)
- [ ] Concept drift over 5 years
- [ ] GPU thermal throttling
- [ ] Too many replicas
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
