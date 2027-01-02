---
title: "Domain 6 Prerequisites: AI Security, Drift, Skew & Observability"
description: "PMLE Domain 6 prerequisites covering skew vs data drift vs concept drift vs attribution drift, Model Armor, explainability, and required gcloud APIs."
---

# Domain 6 Prerequisites: AI Security, Drift, Skew & Observability

← [Back to Domain 6](../index.md) | [Common ML Fundamentals](../../prerequisites/index.md)

---

Before configuring monitoring and guardrails in Domain 6, review the **four drift/skew concepts**, **GenAI security risks**, and **Google Cloud APIs** for Model Monitoring, Explainable AI, and Model Armor.

```mermaid
graph TD
    A["Production Requests"] --> B["Model Armor / Safety Filters<br/>(Prompt & PII Defense)"]
    B --> C["Serving Endpoint<br/>(Predictions + Explanations)"]
    C --> D["Model Monitoring<br/>(Skew / Drift / Attributions)"]
    D --> E["Cloud Monitoring Alerts<br/>& Retraining Trigger"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef gateway  fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B gateway
    class C,D,E service
```

---

## Part 1: Required `gcloud` Services

```bash
[labuser@container ~]$ gcloud services enable \
  aiplatform.googleapis.com \
  modelarmor.googleapis.com \
  dlp.googleapis.com \
  logging.googleapis.com \
  monitoring.googleapis.com
```

---

## Part 2: The Four Monitoring Concepts (Must Know for Exam!)

| Concept | What Changed? | Example |
|---|---|---|
| **Training-Serving Skew** | Production inputs differ from the **training** baseline | Training used `km`, serving sends `miles` |
| **Data Drift (Covariate Shift)** | Production inputs change over **time** compared to recent production traffic | Seasonal holiday surge shifts `order_value` upward |
| **Concept Drift** | The relationship between **inputs and true target label** changes | A `$500` transaction used to look normal, now often signals fraud |
| **Feature Attribution Drift** | *Which features* drive the model's predictions shifts over time | `device_type` suddenly outweighs `credit_score` |

---

## Part 3: Quick Local Hands-On (Detecting Simple Mean Shift / Drift)

```bash
[labuser@container ~]$ cat > domain6_drift_check.py << 'EOF'
train_baseline = [50, 52, 48, 51, 49]
prod_window = [110, 115, 108, 120, 112]

train_mean = sum(train_baseline) / len(train_baseline)
prod_mean = sum(prod_window) / len(prod_window)
shift_pct = abs(prod_mean - train_mean) / train_mean * 100

print(f"train_mean={train_mean:.1f}, prod_mean={prod_mean:.1f}, shift={shift_pct:.1f}% -> ALERT={shift_pct > 25}")
EOF
[labuser@container ~]$ python3 domain6_drift_check.py
train_mean=50.0, prod_mean=113.0, shift=126.0% -> ALERT=True
```

---

## 🧠 Quick Quiz - Domain 6 Prerequisites

<quiz>
During training, feature `age` was scaled to `0..1`, but the production API sends raw ages (`18..80`). Which issue does Model Monitoring flag?

- [ ] Concept drift
- [x] Training-serving skew
- [ ] Underfitting
- [ ] Over-regularization

When the distribution of input features stays similar, but the true relationship between inputs and labels changes (e.g., inflation changes what income predicts loan default), what is occurring?

- [x] Concept drift
- [ ] Training-serving skew
- [ ] Container OOM
- [ ] Data leakage

Which Google Cloud service inspects LLM prompts and responses for prompt injection, jailbreaks, and sensitive data leaks?

- [ ] Cloud Build
- [x] Model Armor
- [ ] Cloud Scheduler
- [ ] Artifact Registry
</quiz>

---

### 📝 Want More Practice?

Continue to: **[AI Security, Prompt Injection Defense & Model Armor](../ai-security-safety-and-model-armor/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
