---
title: "Capstone 6: End-to-End AI Guardrails & Drift Monitoring"
description: "Combine Model Armor prompt defense, Explainable AI bias checks, skew/drift monitoring, and GenAI groundedness evaluation in Domain 6."
---

# Capstone 6: End-to-End AI Guardrails & Drift Monitoring

← [Back to Domain 6](../index.md)

---

In **Capstone 6**, you connect the full AI observability and governance layer:

1. **Ingress Security:** Screen prompts for injection & PII leaks before calling the model.
2. **Continuous Predictive Monitoring:** Track training-serving skew, data drift, and Sampled Shapley attribution shifts.
3. **Responsible AI:** Audit subgroup parity rates before and after deployment.
4. **GenAI Quality:** Run scheduled LLM-as-a-judge groundedness checks and alert on regressions.

---

## Hands-On: Unified Domain 6 Health & Guardrail Audit

```bash
[labuser@container ~]$ cat > capstone6_audit.py << 'EOF'
checks = {
    "model_armor_enabled": True,
    "skew_jsd": 0.12,        # threshold 0.30
    "parity_gap": 0.08,      # threshold 0.15
    "genai_groundedness": 4.6, # min 4.0
}

ok = (
    checks["model_armor_enabled"]
    and checks["skew_jsd"] < 0.30
    and checks["parity_gap"] < 0.15
    and checks["genai_groundedness"] >= 4.0
)
print("Production AI Governance Gate Passed:", ok)
EOF
[labuser@container ~]$ python3 capstone6_audit.py
Production AI Governance Gate Passed: True
```

---

## 🧠 Quick Quiz - Capstone 6

<quiz>
Which combination of controls gives full coverage for both predictive ML endpoints and GenAI RAG endpoints in production?

- [x] Model Armor + Cloud DLP (security), Model Monitoring + Explainable AI (skew/drift/bias), and GenAI Evaluation Service (groundedness)
- [ ] Only CPU usage alerts in Cloud Monitoring
- [ ] Disabling IAM and logging to reduce latency
- [ ] Running manual spot checks once a year

What should happen automatically when Model Monitoring flags severe data drift in production?

- [x] Fire a Cloud Monitoring alert and optionally trigger a Continuous Training (CT) pipeline with a validation gate
- [ ] Immediately delete the Endpoint
- [ ] Turn off Explainable AI
- [ ] Remove Model Registry versions
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
