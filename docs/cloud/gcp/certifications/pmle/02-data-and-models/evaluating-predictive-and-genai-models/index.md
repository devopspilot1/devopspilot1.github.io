---
title: "Evaluating Predictive & Generative AI Models (Including LLM-as-a-Judge)"
description: "PMLE Domain 2.3 hands-on guide: choose the right metrics for imbalanced classification, regression, and GenAI using ROC-AUC, PR-AUC, ROUGE, and LLM-as-a-Judge."
---

# Evaluating Predictive & Generative AI Models (Including LLM-as-a-Judge)

← [Back to Domain 2](../index.md) | [Domain 2 Prerequisites](../prerequisites/index.md)

---

**Exam mapping:** Domain 2 — Objective 2.3 — evaluating predictive and generative AI solutions using appropriate metrics, including LLM-as-a-judge where appropriate.

## Choosing the Right Metric

### 1. Predictive ML Metrics

| Problem Type | Metric | When to Use It |
|---|---|---|
| **Balanced classification** | Accuracy, F1-score | Classes are roughly 50/50 |
| **Imbalanced classification** (e.g., 1% fraud) | **PR-AUC** (Precision-Recall AUC), Recall, F2 | Accuracy is misleading (99% by predicting all-negative!); PR-AUC focuses on the rare positive class |
| **Ranking / probability quality** | **ROC-AUC**, Log Loss | Measuring separability across thresholds |
| **Regression (penalize big errors)** | **RMSE** | Large outliers are costly (e.g., delivery ETA) |
| **Regression (robust to outliers)** | **MAE** | Typical error matters more than rare spikes |

### 2. Generative AI Metrics & LLM-as-a-Judge

- **Reference-based (ROUGE, BLEU, Exact Match):** Useful for structured extraction or translation, but fails when multiple valid phrasings exist.
- **LLM-as-a-Judge (Vertex AI Gen AI Evaluation Service):** Uses a judge model (e.g., Gemini) with a rubric to score **groundedness** (did it hallucinate outside the retrieved context?), **coherence**, **instruction following**, **safety**, or **pairwise side-by-side** preference between Prompt A and Prompt B.

```mermaid
graph TD
    A["Evaluation Dataset<br/>(Prompts + Context + Responses)"] --> B{"Model Type?"}
    B -->|Predictive ML| C["Precision / Recall / PR-AUC / RMSE"]
    B -->|Generative AI| D["Gen AI Evaluation Service"]
    D --> E["Computation Metrics<br/>(ROUGE / BLEU / Exact Match)"]
    D --> F["Model-Based Metrics<br/>(LLM-as-a-Judge: Groundedness, Fluency)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B route
    class C,D,E,F service
```

---

## Hands-On Lab: Evaluate GenAI Responses with Vertex AI `EvalTask` (LLM-as-a-Judge)

### Step 1: Install SDK & Enable Vertex AI API

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
export REGION="us-central1"
gcloud services enable aiplatform.googleapis.com
pip3 install --quiet "google-cloud-aiplatform[evaluation]" pandas
```

### Step 2: Run Pointwise Groundedness & Coherence Evaluation

```bash
[labuser@container ~]$ cat > eval_genai_judge.py << 'EOF'
import os
import pandas as pd
import vertexai
from vertexai.evaluation import EvalTask, MetricPromptTemplateExamples

vertexai.init(project=os.environ["PROJECT_ID"], location=os.environ["REGION"])

eval_dataset = pd.DataFrame([
    {
        "context": "DevopsPilot Pro grants 50-minute lab sessions and access to all tracks.",
        "prompt": "Summarize the Pro plan session duration.",
        "response": "DevopsPilot Pro gives you 50-minute lab sessions across all tracks.",
    },
    {
        "context": "DevopsPilot Pro grants 50-minute lab sessions and access to all tracks.",
        "prompt": "Summarize the Pro plan session duration.",
        "response": "Pro includes unlimited 24-hour sessions and free hardware.",
    },
])

eval_task = EvalTask(
    dataset=eval_dataset,
    metrics=[
        MetricPromptTemplateExamples.Pointwise.GROUNDEDNESS,
        MetricPromptTemplateExamples.Pointwise.COHERENCE,
    ],
    experiment="pmle-d2-genai-eval",
)

result = eval_task.evaluate()
print(result.summary_metrics)
print(result.metrics_table[["response", "groundedness/score", "coherence/score"]])
EOF
python3 eval_genai_judge.py
```

> **Note:** LLM-as-a-Judge metrics (`GROUNDEDNESS`, `COHERENCE`) require access to the Vertex AI autorater model in your selected region. For deterministic lexical checks without an autorater model (for example in restricted sandbox projects), pass `metrics=["rouge_l", "exact_match"]` with a `"reference"` column:
>
> ```text
> All 4 metric requests are successfully computed.
>                                                               response  rouge_l/score  exact_match/score
> 0  DevopsPilot Pro gives you 50-minute lab sessions across all tracks.       0.857143                0.0
> 1           Pro includes unlimited 24-hour sessions and free hardware.       0.210526                0.0
> ```

Look at what the judge catches: the second response is **coherent** (well-written English) but fails **groundedness** because `"unlimited 24-hour sessions"` contradicts the context!

---

## 🧠 Quick Quiz - Model Evaluation

<quiz>
You are building a fraud detection classifier where only 0.4% of transactions are fraudulent. Why is Accuracy a poor evaluation metric, and what should you use instead?

- [ ] Accuracy requires GPUs; use MSE instead
- [x] A model predicting "not fraud" for every row scores 99.6% accuracy while catching zero fraud; use PR-AUC and Recall/Precision
- [ ] Accuracy only works for text generation
- [ ] Use BLEU score for tabular fraud data

Why is LLM-as-a-Judge preferred over BLEU/ROUGE when evaluating a RAG customer support assistant?

- [ ] BLEU/ROUGE cannot run in Python
- [x] Lexical overlap metrics miss hallucinations and semantic correctness, whereas LLM-as-a-Judge evaluates groundedness against retrieved context
- [ ] LLM-as-a-Judge guarantees zero API cost
- [ ] BLEU only supports image inputs
</quiz>

---

### 📝 Next Step

Put everything together in the **[Domain 2 Real-Time Production Capstone: Fraud Feature Platform & Experimentation](../capstone-fraud-feature-platform-and-experimentation/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
