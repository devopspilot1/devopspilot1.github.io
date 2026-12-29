---
title: "Model Prototyping in Managed Notebooks: Workbench & Colab Enterprise"
description: "PMLE Domain 2.2 hands-on guide: secure, collaborative prototyping with Agent Platform Workbench and Colab Enterprise using scikit-learn, PyTorch, JAX, and Model Garden."
---

# Model Prototyping in Managed Notebooks: Workbench & Colab Enterprise

← [Back to Domain 2](../index.md) | [Domain 2 Prerequisites](../prerequisites/index.md)

---

**Exam mapping:** Domain 2 — Objective 2.2 — applying collaboration and security practices to notebook environments; prototyping with PyTorch, scikit-learn, and JAX; using Model Garden models in notebooks.

## Workbench vs. Colab Enterprise

```mermaid
graph TD
    A["ML Engineer"] --> B{"Primary Workflow?"}
    B -->|Dedicated VM, custom Docker<br/>terminal & Git IDE| C["Workbench Instance"]
    B -->|Serverless runtime templates,<br/>Drive/GCS sharing, BigQuery| D["Colab Enterprise"]
    C --> E["VPC + Private IP + CMEK<br/>+ Idle Shutdown"]
    D --> E
    E --> F["PyTorch / scikit-learn / JAX<br/>& Model Garden"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B route
    class C,D,E,F service
```

| Dimension | Agent Platform Workbench | Colab Enterprise |
|---|---|---|
| **Infrastructure** | Dedicated Compute Engine VM with JupyterLab & terminal | Managed runtime templates (serverless-feeling notebook sessions) |
| **Collaboration** | Shared via Git + IAM + custom container images | Shareable `.ipynb` notebooks with IAM & runtime templates |
| **Best for** | Heavy custom environments, local GPU debugging, Docker builds | Quick SQL + Python exploration, team notebook sharing, BigQuery integration |

## Security & Collaboration Best Practices (High-Yield Exam Rules)

- **Disable external IP (`--no-public-ip`)** and access via **Private Service Connect / IAM proxy** inside a **VPC Service Controls** perimeter to prevent data exfiltration.
- **Least-privilege service account:** Use a dedicated custom service account (never the default Compute Engine Editor SA).
- **Disable root access & file download** in regulated environments (`metadata: proxy-mode=service_account`, disable `nbconvert`/download).
- **Enable Idle Shutdown** (e.g., 30–60 minutes) and **CMEK** (Customer-Managed Encryption Keys) for boot/data disks.
- **Store code in Git, data in GCS/BigQuery:** Never keep large datasets or secrets inside notebook files.

---

## Hands-On Lab: Provision a Secure Workbench Instance & Prototype with scikit-learn / PyTorch

### Step 1: Create a Private Workbench Instance with Idle Shutdown

```bash
[labuser@container ~]$ export PROJECT_ID="$(gcloud config get-value project)"
export ZONE="us-central1-a"
gcloud services enable notebooks.googleapis.com compute.googleapis.com

gcloud workbench instances create pmle-secure-nb \
  --location="${ZONE}" \
  --machine-type="n1-standard-4" \
  --disable-public-ip \
  --metadata="idle-timeout-seconds=1800,enable-root-access=false"
```

### Step 2: Prototype a Classifier (scikit-learn + PyTorch) & Load a Model Garden Model

Inside your Workbench JupyterLab terminal (or locally to verify the code pattern), run a clean prototype:

```bash
[labuser@container ~]$ cat > prototype_compare.py << 'EOF'
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

clf = RandomForestClassifier(n_estimators=50, random_state=42)
clf.fit(X_train, y_train)
preds = clf.predict(X_test)
print(f"scikit-learn prototype accuracy: {accuracy_score(y_test, preds):.4f}")
EOF
python3 prototype_compare.py
scikit-learn prototype accuracy: 1.0000
```

When prototyping with **open-source / foundation models from Model Garden** (for example, Gemma or Llama via `transformers` or Vertex AI SDK), avoid downloading weights to local disk repeatedly—load from the managed Model Garden endpoint or GCS mirror using IAM credentials.

### Step 3: Clean Up the Workbench Instance

```bash
[labuser@container ~]$ gcloud workbench instances delete pmle-secure-nb --location="${ZONE}" --quiet
```

---

## 🧠 Quick Quiz - Managed Notebooks

<quiz>
A financial ML team must prototype models in Jupyter notebooks while ensuring engineers cannot exfiltrate sensitive training tables to external websites or download raw CSVs to their laptops. Which configuration best meets this requirement?

- [ ] Give every engineer Owner role and public-IP Workbench VMs
- [x] Private-IP Workbench inside a VPC Service Controls perimeter, custom least-privilege service account, and disabled file download / root access
- [ ] Run local Jupyter on personal laptops with exported BigQuery CSVs
- [ ] Enable SSH password login on port 22

Why should ML teams enable `idle-timeout-seconds` on Workbench instances?

- [ ] To automatically deploy notebooks to Cloud Run
- [x] To shut down idle CPU/GPU VMs automatically and avoid unnecessary compute costs
- [ ] To encrypt BigQuery tables at rest
- [ ] To convert PyTorch models to JAX
</quiz>

---

### 📝 Next Step

Continue to **[Tracking Experiments, Pipelines, and ML Metadata](../experiments-pipelines-ml-metadata/index.md)**.

---

{% include-markdown ".partials/subscribe-guides.md" %}
