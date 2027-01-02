---
title: "Capstone 5: Automated CI/CD/CT Retraining Pipeline"
description: "Combine Cloud Build CI/CD, KFP v2 orchestration, data/model validation gates, and Cloud Scheduler triggers in Domain 5."
---

# Capstone 5: Automated CI/CD/CT Retraining Pipeline

← [Back to Domain 5](../index.md)

---

In **Capstone 5**, you tie together the full automated MLOps loop:

1. **CI (`Cloud Build`):** Tests code, builds the trainer container, compiles `pipeline.yaml`.
2. **Validation Gate:** Rejects corrupt batches (`null_rate > 10%`) before training starts.
3. **Training & Blessing Gate:** Compares challenger ROC-AUC against the production champion (`delta >= 0.01`).
4. **CT Trigger:** Cloud Scheduler / Monitoring drift alert triggers the compiled KFP pipeline automatically.

---

## Hands-On: Simulated End-to-End CI/CD/CT Gate Runner

```bash
[labuser@container ~]$ cat > capstone5_ct_runner.py << 'EOF'
def run_ct_pipeline(null_rate, champ_auc, chall_auc):
    if null_rate > 0.10:
        return "BLOCKED_AT_DATA_GATE"
    if chall_auc - champ_auc < 0.01:
        return "REJECTED_AT_BLESSING_GATE"
    return "BLESSED_AND_DEPLOYED"

print("Run 1 (corrupt data):", run_ct_pipeline(0.25, 0.88, 0.92))
print("Run 2 (tiny gain)   :", run_ct_pipeline(0.02, 0.88, 0.884))
print("Run 3 (valid gain)  :", run_ct_pipeline(0.02, 0.88, 0.915))
EOF
[labuser@container ~]$ python3 capstone5_ct_runner.py
Run 1 (corrupt data): BLOCKED_AT_DATA_GATE
Run 2 (tiny gain)   : REJECTED_AT_BLESSING_GATE
Run 3 (valid gain)  : BLESSED_AND_DEPLOYED
```

---

## 🧠 Quick Quiz - Capstone 5

<quiz>
Why is it safer to run a data validation gate *before* the training component in a KFP pipeline?

- [x] It catches schema or null-rate errors early without wasting expensive GPU/TPU training hours
- [ ] KFP cannot run Python without a validation gate
- [ ] It disables Model Registry
- [ ] It removes the need for Cloud Storage

If a scheduled CT run produces a challenger with lower AUC than the champion, what should the blessing gate do?

- [ ] Force-deploy to 100% traffic anyway
- [x] Keep the current champion in production and log/alert on the rejected run
- [ ] Delete the training dataset
- [ ] Disable Cloud Scheduler
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
