---
title: "Monitoring, Testing & Troubleshooting Generative AI"
description: "Monitor latency, token usage, safety refusals, hallucinations, and groundedness for generative AI applications on Google Cloud (PMLE Objective 6.2)."
---

# Monitoring, Testing & Troubleshooting Generative AI

← [Back to Domain 6](../index.md)

---

Traditional drift metrics (like JSD on numeric columns) don't capture **hallucinations**, **groundedness**, or **prompt regressions** in Generative AI applications.

---

## What to Monitor in Production GenAI

| Dimension | Signals to Track |
|---|---|
| **Operational Health** | Time-to-first-token (TTFT), total latency, `429` quota/rate-limit errors, input/output token counts |
| **Safety & Guardrails** | Safety filter block rate, Model Armor intervention rate, PII redaction counts |
| **Quality & Groundedness** | Continuous **GenAI Evaluation Service** sampling (LLM-as-a-judge scores for groundedness, coherence, instruction following) |
| **RAG Retrieval Health** | Empty-retrieval rate, top-k similarity score drop, stale index timestamps |

---

## Hands-On: Automated Prompt Regression & Groundedness Check

```bash
[labuser@container ~]$ cat > genai_eval_check.py << 'EOF'
test_cases = [
    {"id": "rag-1", "groundedness": 5, "safety_blocked": False, "latency_ms": 420},
    {"id": "rag-2", "groundedness": 2, "safety_blocked": False, "latency_ms": 510},
]

avg_ground = sum(t["groundedness"] for t in test_cases) / len(test_cases)
failures = [t["id"] for t in test_cases if t["groundedness"] < 4]
print(f"avg_groundedness={avg_ground:.1f}/5 | failed_cases={failures}")
EOF
[labuser@container ~]$ python3 genai_eval_check.py
avg_groundedness=3.5/5 | failed_cases=['rag-2']
```

---

## 🧠 Quick Quiz - GenAI Monitoring

<quiz>
After a prompt template update, users report that a RAG assistant starts inventing product prices not present in the retrieved catalog. Which evaluation metric catches this?

- [ ] CPU utilization
- [x] Groundedness / faithfulness evaluation (e.g., via GenAI Evaluation Service)
- [ ] L-infinity categorical drift
- [ ] Container startup time

Why is **Time-to-First-Token (TTFT)** tracked alongside total response latency for streaming LLM apps?

- [x] Users perceive responsiveness as soon as streaming tokens begin arriving, even if the full answer takes longer
- [ ] TTFT replaces billing for output tokens
- [ ] TTFT measures GPU VRAM temperature
- [ ] Total latency is always zero for LLMs
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
