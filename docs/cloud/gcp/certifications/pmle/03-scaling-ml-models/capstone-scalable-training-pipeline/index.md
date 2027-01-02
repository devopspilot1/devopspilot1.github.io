---
title: "Capstone 3: Scalable Custom Training & Tuning Pipeline"
description: "Combine GCS data prep, containerized custom training, Vizier hyperparameter tuning, and accelerator sizing in an end-to-end Domain 3 capstone."
---

# Capstone 3: Scalable Custom Training & Tuning Pipeline

← [Back to Domain 3](../index.md)

---

In **Capstone 3**, you bring together all of Domain 3: choosing a model family, packaging reproducible training code, running a bounded hyperparameter search, and sizing CPU/GPU compute.

## Scenario

Your team built a notebook prototype predicting delivery delays for 20 million shipments stored as Parquet in Cloud Storage. Now you must:

1. Package the trainer (`task.py`) with CLI hyperparameters (`--learning-rate`, `--max-depth`).
2. Write `AIP_MODEL_DIR` artifacts and report validation AUC for Vizier tuning.
3. Choose **CPU (`n2-standard-8`)** for XGBoost rather than expensive GPUs, and diagnose an initial `NaN` / OOM failure before scaling.

---

## Hands-On: End-to-End Local Trainer + Tuning Summary

```bash
[labuser@container ~]$ cat > capstone3_train.py << 'EOF'
import argparse, json, os

def run_trial(lr, max_depth):
    if lr > 0.5:
        raise ValueError("Diverged: learning_rate too high (NaN loss)")
    score = round(0.82 + min(max_depth, 6) * 0.015 - abs(lr - 0.05) * 0.2, 4)
    return score

def main():
    p = argparse.ArgumentParser()
    p.add_argument("--learning-rate", type=float, default=0.05)
    p.add_argument("--max-depth", type=int, default=6)
    args = p.parse_args()

    auc = run_trial(args.learning_rate, args.max_depth)
    out_dir = os.environ.get("AIP_MODEL_DIR", "./capstone3_model")
    os.makedirs(out_dir, exist_ok=True)
    with open(os.path.join(out_dir, "model_meta.json"), "w") as f:
        json.dump({"lr": args.learning_rate, "max_depth": args.max_depth, "val_auc": auc}, f)
    print(f"Trial finished: lr={args.learning_rate}, max_depth={args.max_depth}, val_auc={auc}")

if __name__ == "__main__":
    main()
EOF
[labuser@container ~]$ python3 capstone3_train.py --learning-rate 0.05 --max-depth 6
Trial finished: lr=0.05, max_depth=6, val_auc=0.91
```

---

## 🧠 Quick Quiz - Capstone 3

<quiz>
Why is `n2-standard-8` (CPU) often a better choice than an A100 GPU for a 20-million-row tabular XGBoost job?

- [ ] XGBoost cannot run on Linux
- [x] Tabular tree training is memory-bandwidth and CPU-efficient at far lower cost per hour
- [ ] GPUs do not support Cloud Storage
- [ ] Vizier only works on CPUs

Which environment variable ensures your final winning model from a custom training job is saved to your configured GCS output path?

- [x] `AIP_MODEL_DIR`
- [ ] `TF_CPP_MIN_LOG_LEVEL`
- [ ] `GCP_ZONE`
- [ ] `KFP_RUN_ID`
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
