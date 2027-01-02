---
title: "Domain 5 Prerequisites: DAGs, Orchestration & CI/CD/CT"
description: "PMLE Domain 5 prerequisites covering ML pipelines, DAGs, validation gates, preprocessing parity, retraining triggers, CI/CD/CT, and required gcloud APIs."
---

# Domain 5 Prerequisites: DAGs, Orchestration & CI/CD/CT

← [Back to Domain 5](../index.md) | [Common ML Fundamentals](../../prerequisites/index.md)

---

Before building automated pipelines in Domain 5, review **pipeline orchestration**, **Continuous Training (CT)**, and the **Google Cloud APIs** used by Vertex AI Pipelines, Cloud Composer, and Cloud Build.

```mermaid
graph LR
    A["Git Push / Data Trigger"] --> B["Cloud Build (CI)"]
    B --> C["Compile KFP Pipeline"]
    C --> D["Vertex AI Pipelines (CT)<br/>Validate -> Train -> Eval"]
    D --> E{"Beats Champion?"}
    E -- Yes --> F["Model Registry + Endpoint"]
    E -- No --> G["Stop & Alert"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class E route
    class B,C,D,F,G service
```

---

## Part 1: Required `gcloud` Services

```bash
[labuser@container ~]$ gcloud services enable \
  aiplatform.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  cloudscheduler.googleapis.com \
  pubsub.googleapis.com \
  storage.googleapis.com
```

---

## Part 2: Core MLOps & Pipeline Concepts

### 1. DAGs (Directed Acyclic Graphs)

An ML pipeline is a **DAG**: each step (data ingest → validation → preprocessing → training → evaluation → deployment) is a container component, and outputs from upstream steps feed downstream steps with **no cycles**.

### 2. Step Caching & Idempotency

- **Execution Caching:** If a step's code and inputs haven't changed, Vertex AI Pipelines reuses the previous output artifact instead of re-running expensive training.
- **Idempotency:** Re-running a pipeline on the same dataset should produce consistent artifacts without corrupting tables or overwriting production endpoints prematurely.

### 3. CI/CD vs. CT (Continuous Training)

- **CI (Continuous Integration):** On code commit, run unit tests (`pytest`), lint checks, and compile pipeline definitions (`kfp`).
- **CD (Continuous Delivery):** Build/push containers and roll out updated pipeline templates or serving endpoints.
- **CT (Continuous Training):** Automatically retrain and re-evaluate models when **new data arrives**, **a schedule fires**, or **Model Monitoring detects drift**.

---

## Part 3: Quick Local Hands-On (Pipeline Gate Simulation)

```bash
[labuser@container ~]$ cat > domain5_gate_check.py << 'EOF'
def evaluate_gate(champion_auc, challenger_auc, min_gain=0.01):
    delta = challenger_auc - champion_auc
    blessed = delta >= min_gain
    return blessed, round(delta, 4)

for champ, chall in [(0.88, 0.885), (0.88, 0.91)]:
    ok, diff = evaluate_gate(champ, chall)
    print(f"champion={champ}, challenger={chall} -> blessed={ok} (delta={diff:+})")
EOF
[labuser@container ~]$ python3 domain5_gate_check.py
champion=0.88, challenger=0.885 -> blessed=False (delta=+0.005)
champion=0.88, challenger=0.91 -> blessed=True (delta=+0.03)
```

---

## 🧠 Quick Quiz - Domain 5 Prerequisites

<quiz>
What does **CT** stand for in MLOps **CI/CD/CT**?

- [ ] Container Testing
- [x] Continuous Training — automatically retraining and validating models on schedules or drift events
- [ ] Cloud Tunneling
- [ ] Compute Throttling

Why does Vertex AI Pipelines use **execution caching**?

- [ ] To skip evaluation gates
- [x] To reuse unchanged upstream step outputs, saving compute time and cost
- [ ] To disable IAM permissions
- [ ] To run pipelines without Cloud Storage

Which Google Cloud service typically compiles, tests, and triggers pipeline deployments on `git push`?

- [ ] Cloud Armor
- [x] Cloud Build
- [ ] Cloud DLP
- [ ] Cloud DNS
</quiz>

---

### 📝 Want More Practice?

Continue to: **[End-to-End ML Pipelines with KFP & Agent Platform Pipelines](../vertex-ai-pipelines-kfp/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
