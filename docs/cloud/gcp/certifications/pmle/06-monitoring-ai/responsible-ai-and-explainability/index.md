---
title: "Responsible AI, Bias Monitoring & Model Explainability"
description: "Configure Vertex Explainable AI attributions (Sampled Shapley, Integrated Gradients, XRAI) and evaluate fairness/bias across groups (PMLE Objective 6.1)."
---

# Responsible AI, Bias Monitoring & Model Explainability

← [Back to Domain 6](../index.md)

---

**Responsible AI** requires checking models for **unfair bias** across demographic/user slices and providing **feature attributions** so predictions can be audited and explained.

---

## 1. Vertex Explainable AI Methods

| Method | Best For | How It Works |
|---|---|---|
| **Sampled Shapley** | Tabular models, AutoML, small feature sets | Game-theoretic approximation of each feature's marginal contribution |
| **Integrated Gradients** | Differentiable DNNs (images, text, TensorFlow/PyTorch) | Integrates gradients along a path from a baseline input to the actual input |
| **XRAI** | Image classification / region heatmaps | Aggregates Integrated Gradients across segmented image regions |

## 2. Fairness & Bias Checks

- Never rely solely on **overall accuracy** — measure **false-positive rate (FPR)**, **false-negative rate (FNR)**, and **selection rate** across protected or business-critical subgroups.
- Removing a protected attribute column (like `gender`) does **not** guarantee fairness if **proxy features** (like `zip_code`) correlate strongly with it.

---

## Hands-On: Check Subgroup Parity (Demographic Parity Gap)

```bash
[labuser@container ~]$ cat > bias_audit.py << 'EOF'
groups = {
    "region_north": {"approved": 78, "total": 100},
    "region_south": {"approved": 52, "total": 100},
}

rates = {g: v["approved"] / v["total"] for g, v in groups.items()}
gap = max(rates.values()) - min(rates.values())
print("Approval rates:", rates)
print(f"Parity gap: {gap:.2f} -> NEEDS_REVIEW={gap > 0.15}")
EOF
[labuser@container ~]$ python3 bias_audit.py
Approval rates: {'region_north': 0.78, 'region_south': 0.52}
Parity gap: 0.26 -> NEEDS_REVIEW=True
```

---

## 🧠 Quick Quiz - Explainability & Bias

<quiz>
Which Vertex Explainable AI method is best suited for a tabular XGBoost or AutoML Tabular model?

- [x] Sampled Shapley
- [ ] XRAI
- [ ] K-Means
- [ ] Tokenization

A team drops the `age_group` column from their loan model and assumes the model is now unbiased. Why might bias still persist?

- [x] Proxy features (such as zip code or browsing patterns) can still correlate with the removed attribute
- [ ] BigQuery restores deleted columns automatically
- [ ] Explainable AI disables bias checks
- [ ] Sampled Shapley adds bias to predictions
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
