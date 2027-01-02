---
title: "Hyperparameter Tuning & Troubleshooting Training Failures"
description: "Configure Bayesian hyperparameter tuning with Vizier and diagnose common training failures (OOM, NaN loss, quota, IAM) for PMLE Objective 3.2."
---

# Hyperparameter Tuning & Troubleshooting Training Failures

← [Back to Domain 3](../index.md)

---

Manually guessing hyperparameters is slow and error-prone. Google Cloud provides **Vertex AI Vizier** to automate hyperparameter search, while exam scenarios frequently test how to **diagnose failing training jobs**.

---

## 1. Hyperparameter Tuning Strategies

| Algorithm | How It Works | Best When |
|---|---|---|
| **Bayesian Optimization (Default)** | Uses results from previous trials to pick promising regions | Most jobs with continuous/discrete hyperparameters |
| **Random Search** | Samples uniformly across the search space | High-dimensional spaces or quick parallel exploration |
| **Grid Search** | Evaluates every combination exhaustively | Very small search spaces (2–3 discrete values) |

**Key Configuration Details:**

- Emit the target metric from your training script using `cloudml-hypertune` (`hypertune.HyperTune().report_hyperparameter_tuning_metric(...)`).
- Set `max_trial_count` (total trials) and `parallel_trial_count` (concurrency — higher concurrency finishes faster, lower concurrency lets Bayesian search learn more from prior trials!).

## 2. Troubleshooting Common Training Failures

| Failure Symptom | Root Cause | Fix |
|---|---|---|
| **`CUDA out of memory` / Exit code `137`** | `batch_size` or model too large for GPU/host RAM | Reduce `batch_size`, enable gradient accumulation or mixed precision (`fp16`/`bf16`), or upgrade machine/GPU |
| **`NaN` or `Inf` loss** | Learning rate too high, unnormalized features, or exploding gradients | Lower `learning_rate`, apply gradient clipping, normalize inputs, check for `NaN` in input data |
| **`QuotaExceeded` on job submit** | Insufficient GPU/TPU/CPU quota in selected region | Request quota increase or submit to a region with available quota |
| **`PermissionDenied` reading GCS/BQ** | Custom Service Account lacks `storage.objectViewer` or `bigquery.dataViewer` | Grant least-privilege IAM roles to the training service account |

---

## Hands-On: Hyperparameter Tuning Config (`hptuning_config.yaml`)

```bash
[labuser@container ~]$ cat > hptuning_config.yaml << 'EOF'
studySpec:
  metrics:
    - metricId: val_accuracy
      goal: MAXIMIZE
  parameters:
    - parameterId: learning_rate
      doubleValueSpec:
        minValue: 0.0001
        maxValue: 0.1
      scaleType: UNIT_LOG_SCALE
    - parameterId: batch_size
      discreteValueSpec:
        values: [16, 32, 64]
trialJobSpec:
  workerPoolSpecs:
    - machineSpec:
        machineType: n1-standard-4
      replicaCount: 1
      containerSpec:
        imageUri: us-docker.pkg.dev/vertex-ai/training/pytorch-cpu.2-1:latest
        args:
          - "--epochs=10"
EOF
```

Submit the tuning job via `gcloud`:

```bash
[labuser@container ~]$ gcloud ai hp-tuning-jobs create \
  --region=us-central1 \
  --display-name=pmle-hptuning-demo \
  --max-trial-count=12 \
  --parallel-trial-count=3 \
  --config=hptuning_config.yaml
```

---

## 🧠 Quick Quiz - Tuning & Troubleshooting

<quiz>
Why should `learning_rate` typically use `UNIT_LOG_SCALE` in hyperparameter tuning?

- [ ] Because learning rate must always be an integer
- [x] Because learning rates span orders of magnitude (e.g., 0.0001 to 0.1)
- [ ] To disable Bayesian optimization
- [ ] To avoid GPU memory allocation

A training container exits with code `137` (`SIGKILL`) mid-epoch without a Python traceback. What is the most likely cause?

- [x] Host or container Out-Of-Memory (OOM) kill — reduce batch size or increase RAM
- [ ] Invalid SQL syntax in BigQuery
- [ ] Missing Cloud Armor policy
- [ ] Incorrect DNS A record

What is the trade-off of setting `parallel_trial_count` equal to `max_trial_count` in Bayesian tuning?

- [ ] Trials fail with quota errors automatically
- [x] Faster wall-clock time, but Bayesian search cannot learn from earlier trials
- [ ] Models cannot be exported to GCS
- [ ] Hyperparameters become read-only
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
