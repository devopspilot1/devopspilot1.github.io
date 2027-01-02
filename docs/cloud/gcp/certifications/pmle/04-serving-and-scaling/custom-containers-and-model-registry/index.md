---
title: "Model Registry, Versioning & Custom Serving Containers"
description: "Organize and version models in Agent Platform Model Registry and package PyTorch or XGBoost models into custom serving containers (PMLE Objective 4.1)."
---

# Model Registry, Versioning & Custom Serving Containers

← [Back to Domain 4](../index.md)

---

**Agent Platform Model Registry** is the central catalog for organizing models, tracking versions (`v1`, `v2`, `default`, `production` aliases), and deploying them to endpoints or batch jobs.

---

## 1. Model Registry Best Practices

- **One Model Resource, Multiple Versions:** Register retraining runs as *new versions* of the same Model ID rather than creating unrelated models.
- **Aliases (`production`, `champion`, `challenger`):** Point applications or pipelines to aliases so promotions don't require changing downstream IDs.
- **Immutability:** Never overwrite deployed weights in GCS in place — always write to a new versioned path (`gs://bucket/models/churn/v2/`).

## 2. Custom Serving Container Contract

When prebuilt containers don't support your dependencies or custom preprocessing, build a Docker image with:

- `AIP_HTTP_PORT` (default `8080`)
- `AIP_HEALTH_ROUTE` (e.g., `GET /health` → HTTP `200`)
- `AIP_PREDICT_ROUTE` (e.g., `POST /predict` expecting `{"instances": [...]}` and returning `{"predictions": [...]}`)

---

## Hands-On: FastAPI Custom Serving Container + Model Upload

```bash
[labuser@container ~]$ cat > serve.py << 'EOF'
from fastapi import FastAPI
from pydantic import BaseModel
from typing import List

app = FastAPI()

class PredictRequest(BaseModel):
    instances: List[List[float]]

@app.get("/health")
def health():
    return {"status": "healthy"}

@app.post("/predict")
def predict(req: PredictRequest):
    # Example linear score: w1*x1 + w2*x2
    preds = [round(0.7 * row[0] + 0.3 * row[1], 4) for row in req.instances]
    return {"predictions": preds}
EOF
```

Upload a custom-container model version to Model Registry via `gcloud`:

```bash
[labuser@container ~]$ gcloud ai models upload \
  --region=us-central1 \
  --display-name=churn-custom-model \
  --container-image-uri=us-central1-docker.pkg.dev/PROJECT_ID/ml-repo/churn-serve:v2 \
  --container-health-route=/health \
  --container-predict-route=/predict \
  --container-ports=8080 \
  --version-aliases=challenger
```

---

## 🧠 Quick Quiz - Model Registry & Custom Containers

<quiz>
Why should retrained models be registered as new versions under an existing Model Registry resource instead of new top-level models?

- [ ] GCP limits accounts to 1 top-level model
- [x] It preserves version history, supports aliases like `champion`/`challenger`, and simplifies rollback
- [ ] Custom containers only work on version 2
- [ ] It disables IAM checks

What JSON top-level key does a Vertex AI / Agent Platform online prediction endpoint expect in `POST /predict` requests?

- [ ] `rows`
- [x] `instances`
- [ ] `inputs_v1`
- [ ] `records`
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
