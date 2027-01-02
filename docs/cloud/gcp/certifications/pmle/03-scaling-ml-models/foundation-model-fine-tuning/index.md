---
title: "Foundation Model Fine-Tuning (Prompting vs Tuning vs LoRA)"
description: "Decide when prompt engineering, RAG, PEFT/LoRA, or full fine-tuning is justified for foundation models in Model Garden and Gemini (PMLE Objective 3.2)."
---

# Foundation Model Fine-Tuning (Prompting vs Tuning vs LoRA)

← [Back to Domain 3](../index.md)

---

**Exam Objective 3.2** explicitly tests **when fine-tuning is justified** and how to adapt foundation models from **Model Garden** and **Gemini** without unnecessary cost.

```mermaid
graph TD
    A["GenAI Task"] --> B{"Can Prompting / Few-Shot<br/>Solve It?"}
    B -- Yes --> C["Prompt Engineering<br/>(Fastest, $0 Training)"]
    B -- No --> D{"Need Up-to-Date / Private<br/>Factual Knowledge?"}
    D -- Yes --> E["RAG + Grounding<br/>(Vector Search / BigQuery)"]
    D -- No --> F["Supervised Fine-Tuning / LoRA<br/>(Style, Format, Domain Tone)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B,D route
    class C,E,F service
```

---

## 1. Decision Matrix: Prompting vs. RAG vs. Fine-Tuning

| Approach | Best For | NOT Good For |
|---|---|---|
| **Prompting / Few-Shot** | General reasoning, classification, quick iteration | Injecting 10,000 private docs or strict proprietary tone |
| **RAG (Retrieval-Augmented Generation)** | Dynamic, verifiable, up-to-date facts & citations | Changing the model's core output style or syntax |
| **Supervised Fine-Tuning (SFT / LoRA)** | Consistent JSON/domain formatting, specialized tone, distillation to a smaller/cheaper model | Frequently changing facts (use RAG instead!) |
| **RLHF / Preference Tuning** | Aligning tone, helpfulness, and safety preferences | Simple structured extraction |

## 2. Parameter-Efficient Fine-Tuning (PEFT / LoRA)

- **Full Fine-Tuning** updates *all* billions of model weights — very expensive in GPU/TPU memory and risks **catastrophic forgetting**.
- **LoRA (Low-Rank Adaptation)** freezes the base foundation model and trains tiny rank-decomposition adapter matrices (<1% of parameters), cutting VRAM and training cost dramatically while enabling multiple task adapters per base model.

---

## Hands-On: Prepare a JSONL Tuning Dataset & Validate Format

Supervised fine-tuning for Gemini / Model Garden models expects JSONL records in Cloud Storage (`contents` with `user` and `model` roles):

```bash
[labuser@container ~]$ cat > validate_tuning_jsonl.py << 'EOF'
import json

samples = [
    {
        "contents": [
            {"role": "user", "parts": [{"text": "Classify ticket: Pod stuck in CrashLoopBackOff"}]},
            {"role": "model", "parts": [{"text": "{\"category\": \"kubernetes\", \"priority\": \"P1\"}"}]}
        ]
    },
    {
        "contents": [
            {"role": "user", "parts": [{"text": "Classify ticket: Need invoice copy for May"}]},
            {"role": "model", "parts": [{"text": "{\"category\": \"billing\", \"priority\": \"P3\"}"}]}
        ]
    }
]

with open("sft_train.jsonl", "w") as f:
    for row in samples:
        assert len(row["contents"]) >= 2
        f.write(json.dumps(row) + "\n")

print(f"Validated and wrote {len(samples)} SFT JSONL records to sft_train.jsonl")
EOF
[labuser@container ~]$ python3 validate_tuning_jsonl.py
Validated and wrote 2 SFT JSONL records to sft_train.jsonl
```

---

## 🧠 Quick Quiz - Foundation Model Fine-Tuning

<quiz>
A company wants a Gemini assistant to answer questions about HR policies that change every week. Should you fine-tune or use RAG?

- [ ] Full fine-tuning every week
- [x] Use RAG (Retrieval-Augmented Generation) so answers stay grounded in up-to-date documents
- [ ] Switch to ARIMA_PLUS
- [ ] Train a CNN from scratch

Why is LoRA (PEFT) preferred over full fine-tuning for adapting open-weight LLMs in Model Garden?

- [ ] It removes the need for a validation dataset
- [x] It freezes base weights and trains tiny adapter matrices, reducing GPU memory and cost
- [ ] It guarantees zero hallucinations
- [ ] It eliminates inference latency completely

When IS supervised fine-tuning justified over prompt engineering?

- [x] When you need consistent domain formatting/style or want to distill a large model's behavior into a smaller, cheaper model
- [ ] Whenever your prompt is longer than 20 words
- [ ] To store real-time inventory counts inside model weights
- [ ] When BigQuery tables have null values
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
