---
title: "Capstone 4: Multi-Version Canary Serving Platform"
description: "Package a custom model container, register versions in Model Registry, deploy a 90/10 canary split, and verify online predictions in Domain 4."
---

# Capstone 4: Multi-Version Canary Serving Platform

← [Back to Domain 4](../index.md)

---

In **Capstone 4**, you combine Model Registry versioning, custom container health/predict contracts, canary traffic splitting, and latency verification.

## Architecture

1. Package `v2` in a container with `/health` and `/predict` (including preprocessing inside the handler to prevent training-serving skew).
2. Register `v2` in Model Registry with alias `challenger`.
3. Deploy `v2` alongside `v1` on the same Endpoint (`90%` `v1`, `10%` `v2`) with `min-replica-count=2` and GPU/CPU autoscaling.
4. Validate `p95` latency and error rate before promoting `v2` to `100%`.

---

## Hands-On: Simulate a 90/10 Canary Traffic Split Check

```bash
[labuser@container ~]$ cat > capstone4_canary_sim.py << 'EOF'
import random
random.seed(42)

v1_hits, v2_hits = 0, 0
for _ in range(1000):
    if random.random() < 0.90:
        v1_hits += 1
    else:
        v2_hits += 1

print(f"Routed 1000 requests -> v1 (champion): {v1_hits} ({v1_hits/10:.1f}%), v2 (canary): {v2_hits} ({v2_hits/10:.1f}%)")
EOF
[labuser@container ~]$ python3 capstone4_canary_sim.py
Routed 1000 requests -> v1 (champion): 908 (90.8%), v2 (canary): 92 (9.2%)
```

---

## 🧠 Quick Quiz - Capstone 4

<quiz>
During a 90/10 canary rollout, `v2` shows 3x higher p99 latency and 4% HTTP 500 errors. What is the fastest recovery action?

- [ ] Delete the Endpoint and retrain from scratch
- [x] Update the Endpoint traffic split back to `100%` `v1` and undeploy `v2`
- [ ] Increase `v2` traffic to 50%
- [ ] Disable `/health` checks

Which two features prevent training-serving skew when deploying a new model version?

- [x] Feature Store and bundling preprocessing inside the serving routine/container
- [ ] Public endpoints and static IPs
- [ ] Disabling Model Registry versioning
- [ ] Manual CSV uploads
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
