---
title: "CI/CD/CT Workflows with Cloud Build"
description: "Automate testing, container builds, KFP pipeline compilation, and model deployment using Cloud Build for PMLE Objective 5.2."
---

# CI/CD/CT Workflows with Cloud Build

← [Back to Domain 5](../index.md)

---

**CI/CD/CT** separates **code changes** (building/testing trainer containers and KFP YAML via Cloud Build) from **continuous training runs** (executing the compiled pipeline on Vertex AI Pipelines).

---

## Typical `cloudbuild.yaml` Flow

1. Run unit tests (`pytest`) on preprocessing and model code.
2. Build & push trainer/serving containers to **Artifact Registry**.
3. Compile the KFP pipeline (`pipeline.yaml`) and upload it to **Cloud Storage / Artifact Registry KFP repo**.
4. Trigger a staging pipeline run and deploy blessed models to staging/prod endpoints.

---

## Hands-On: `cloudbuild.yaml` for ML Pipeline CI/CD

```bash
[labuser@container ~]$ cat > cloudbuild.yaml << 'EOF'
steps:
  - name: "python:3.11"
    entrypoint: "bash"
    args:
      - "-c"
      - "pip install -q pytest && pytest tests/"

  - name: "gcr.io/cloud-builders/docker"
    args: ["build", "-t", "us-central1-docker.pkg.dev/$PROJECT_ID/ml-repo/trainer:$SHORT_SHA", "."]

  - name: "gcr.io/cloud-builders/docker"
    args: ["push", "us-central1-docker.pkg.dev/$PROJECT_ID/ml-repo/trainer:$SHORT_SHA"]

images:
  - "us-central1-docker.pkg.dev/$PROJECT_ID/ml-repo/trainer:$SHORT_SHA"
EOF
```

Trigger a build manually or via GitHub push trigger:

```bash
[labuser@container ~]$ gcloud builds submit --config=cloudbuild.yaml .
```

---

## 🧠 Quick Quiz - CI/CD/CT with Cloud Build

<quiz>
In an MLOps CI/CD/CT architecture, what happens on a `git push` to the trainer repository?

- [ ] Production endpoint traffic is immediately deleted
- [x] Cloud Build runs tests, builds/pushes updated containers, and compiles/submits the updated pipeline
- [ ] Cloud Monitoring stops collecting metrics
- [ ] BigQuery deletes historical tables

Where should newly built trainer and serving Docker images be pushed in Google Cloud?

- [ ] Cloud DNS
- [x] Artifact Registry
- [ ] Cloud Scheduler
- [ ] Secret Manager
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
