---
title: "Automated Retraining Policies & Event-Driven Triggers"
description: "Choose time-based, performance/drift-triggered, or data-volume retraining policies using Cloud Scheduler, Pub/Sub, and Eventarc (PMLE Objective 5.2)."
---

# Automated Retraining Policies & Event-Driven Triggers

← [Back to Domain 5](../index.md)

---

**Exam Objective 5.2** asks you to design **when** a model should retrain — balancing freshness against compute cost and stability.

---

## Retraining Trigger Patterns

| Trigger Type | GCP Services | Best When |
|---|---|---|
| **Schedule-Based (Cron)** | **Cloud Scheduler** → Pub/Sub / Cloud Run → Pipelines | Predictable business cycles (weekly/monthly demand or churn) |
| **Drift / Performance-Triggered** | **Model Monitoring Alert** → Cloud Monitoring → Pub/Sub → Pipelines | Unpredictable external shifts (fraud patterns, sudden market changes) |
| **Data-Arrival / Volume-Triggered** | **Cloud Storage / Eventarc** → Cloud Functions / Workflows → Pipelines | Streaming/batch drops where retraining runs once *N* new shards arrive |

!!! tip "Exam Guardrail"
    Always pair automated retraining with an **automated evaluation/blessing gate** (and optionally a human-approval or canary step) so a noisy retraining run never silently overwrites a healthy production model.

---

## Hands-On: Create a Weekly Retraining Schedule with Cloud Scheduler

```bash
[labuser@container ~]$ gcloud pubsub topics create pmle-retrain-trigger
[labuser@container ~]$ gcloud scheduler jobs create pubsub weekly-pmle-retrain \
  --location=us-central1 \
  --schedule="0 2 * * 0" \
  --topic=pmle-retrain-trigger \
  --message-body='{"pipeline":"pmle-e2e-pipeline","reason":"scheduled_weekly"}'
```

---

## 🧠 Quick Quiz - Retraining Policies

<quiz>
A fraud detection model experiences sudden drops in precision whenever attackers invent new patterns, even though data arrives continuously. Which retraining trigger is most appropriate?

- [ ] Annual manual retraining
- [x] Drift / performance-based trigger from Model Monitoring alerts
- [ ] Disabling Model Registry
- [ ] Switching to static CSV files

Which Google Cloud service pairs with Cloud Scheduler to decouple scheduled cron events from downstream pipeline runners?

- [x] Pub/Sub
- [ ] Cloud Armor
- [ ] Cloud DNS
- [ ] Filestore
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
