---
title: "Traffic Splitting, Canary Rollouts & Pre/Postprocessing"
description: "Implement zero-downtime canary and A/B traffic splitting on Agent Platform Endpoints and embed preprocessing/postprocessing for PMLE Objective 4.1."
---

# Traffic Splitting, Canary Rollouts & Pre/Postprocessing

← [Back to Domain 4](../index.md)

---

Deploying a new model version directly to 100% of production traffic is risky. **Agent Platform Endpoints** let multiple deployed model versions share one endpoint with **percentage-based traffic splitting**.

```mermaid
graph LR
    A["Client Request"] --> B["Agent Platform Endpoint"]
    B -- "90% Traffic" --> C["Deployed Model v1 (Champion)"]
    B -- "10% Traffic" --> D["Deployed Model v2 (Canary)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef gateway  fill:#ede9fe,stroke:#a78bfa,color:#3b1f6e
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B gateway
    class C,D service
```

---

## 1. Rollout Strategies

| Strategy | How It Works | When to Use |
|---|---|---|
| **Canary Deployment** | Send 5%–10% of traffic to `v2`, monitor latency/errors/predictions, then ramp to 100% | Safely validating a new version in production |
| **A/B Testing** | Split traffic (e.g., 50/50) and compare business KPIs (click-through, conversion) | Measuring real-world business lift between two models |
| **Shadow Deployment** | Mirror live requests to `v2` asynchronously without returning `v2` responses to users | Stress-testing latency & predictions with zero user impact |

## 2. Inference Preprocessing & Postprocessing

- **Custom Prediction Routines (CPR):** Subclass `Predictor` in Python to run `preprocess()`, `predict()`, and `postprocess()` inside a prebuilt container without writing FastAPI boilerplate.
- **Why bundle preprocessing inside the model/container:** Eliminates **training-serving skew** so clients can pass raw values (e.g., raw timestamp or category string) instead of duplicating scaling math in client apps.

---

## Hands-On: Deploy Canary Model with 90/10 Traffic Split

```bash
[labuser@container ~]$ gcloud ai endpoints deploy-model ENDPOINT_ID \
  --region=us-central1 \
  --model=MODEL_ID \
  --display-name=churn-v2-canary \
  --machine-type=n1-standard-4 \
  --min-replica-count=1 \
  --max-replica-count=5 \
  --traffic-split=DEPLOYED_V1_ID=90,0=10
```

Once `v2` passes health and latency checks, shift 100% traffic to `v2` and undeploy `v1`:

```bash
[labuser@container ~]$ gcloud ai endpoints update ENDPOINT_ID \
  --region=us-central1 \
  --traffic-split=DEPLOYED_V2_ID=100
```

---

## 🧠 Quick Quiz - Canary Rollouts & Pre/Postprocessing

<quiz>
You want to verify that a newly trained `v2` model handles production latency and payloads without risking any user-facing errors. Which rollout pattern is safest?

- [ ] Immediate 100% cutover
- [x] Shadow deployment (or small 5% canary with instant rollback)
- [ ] Deleting `v1` before deploying `v2`
- [ ] Running inference in a local notebook

What is the main advantage of Custom Prediction Routines (CPR) over calling a separate preprocessing microservice before the endpoint?

- [ ] CPR skips authentication
- [x] Preprocessing stays versioned with the model artifact, preventing training-serving skew and reducing network hops
- [ ] CPR requires GKE Autopilot
- [ ] CPR disables autoscaling
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
