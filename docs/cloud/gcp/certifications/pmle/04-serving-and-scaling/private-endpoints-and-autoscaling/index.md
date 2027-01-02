---
title: "Private Endpoints, Hardware Sizing & Autoscaling"
description: "Configure private endpoints (PSC/VPC), size CPU/GPU/TPU/Edge serving hardware, and tune autoscaling for PMLE Objective 4.2."
---

# Private Endpoints, Hardware Sizing & Autoscaling

← [Back to Domain 4](../index.md)

---

**Exam Objective 4.2** tests **network isolation** (public vs. private endpoints), **accelerator sizing**, and **autoscaling** to meet strict latency and throughput SLAs.

---

## 1. Public vs. Private Endpoints

- **Public Endpoint:** Default HTTPS endpoint protected by IAM.
- **Private Endpoint (VPC Peering or Private Service Connect):**
  - Use **Private Service Connect (PSC)** when avoiding VPC peering IP-overlap limits or connecting from multiple VPCs / on-prem via Cloud Interconnect.
  - Pair with **VPC Service Controls (VPC-SC)** to prevent data exfiltration outside your security perimeter.

## 2. Scaling & Hardware Optimization

- **Autoscaling Metric:** Scale replicas on CPU/GPU utilization (`autoscaling-metric-specs`) or **request-per-second / DCGM GPU duty cycle**.
- **Pre-warmed Capacity (`min-replica-count`):** Set `min_replica_count >= 2` across multiple zones for high availability and to avoid cold-start spikes.
- **Model Optimization for Serving:**
  - **Quantization (`INT8` / `FP8` / `BF16`):** Cuts VRAM and speeds up inference 2–4x with minimal accuracy loss.
  - **Dynamic Batching (e.g., Triton):** Groups concurrent requests on a GPU to maximize throughput.
  - **Edge / Mobile Serving:** Export to **TensorFlow Lite (LiteRT)** or ONNX for offline/sub-10ms on-device inference.

---

## Hands-On: Deploy with GPU Autoscaling

```bash
[labuser@container ~]$ gcloud ai endpoints deploy-model ENDPOINT_ID \
  --region=us-central1 \
  --model=MODEL_ID \
  --display-name=llm-gpu-serving \
  --machine-type=g2-standard-4 \
  --accelerator=type=nvidia-l4,count=1 \
  --min-replica-count=2 \
  --max-replica-count=8 \
  --autoscaling-metric-specs=accelerator-duty-cycle=70
```

---

## 🧠 Quick Quiz - Private Endpoints & Scaling

<quiz>
A hospital network has overlapping RFC 1918 IP ranges across departments and needs private low-latency access to a Vertex AI Endpoint without traversing the public internet. Which networking option should you choose?

- [ ] Public endpoint with Cloud CDN
- [x] Private Service Connect (PSC) endpoint
- [ ] Legacy VPC peering across all overlapping subnets
- [ ] External HTTP Load Balancer

Your GPU-backed endpoint has 90% accuracy but p99 latency spikes during 9:00 AM traffic surges while waiting for new replicas to boot. What should you adjust?

- [x] Increase `min-replica-count` (and lower the autoscaling target threshold, e.g., GPU duty cycle 60–70%)
- [ ] Set `min-replica-count=0`
- [ ] Switch from GPU to batch prediction
- [ ] Remove health checks
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
