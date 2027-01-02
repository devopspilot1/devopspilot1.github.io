---
title: "CPU, GPU, TPU & Distributed Training (Data vs Model Parallelism)"
description: "Choose CPU, GPU, or TPU accelerators and design data-parallel vs model-parallel distributed training architectures for PMLE Objective 3.3."
---

# CPU, GPU, TPU & Distributed Training (Data vs Model Parallelism)

← [Back to Domain 3](../index.md)

---

**Exam Objective 3.3** tests hardware sizing and distributed training design — knowing *when* to add GPUs/TPUs and *which* parallelism strategy fits your bottleneck.

```mermaid
graph TD
    A["Training Workload"] --> B{"Model Fits in<br/>1 Accelerator?"}
    B -- Yes --> C["Data Parallelism<br/>(MirroredStrategy / DDP)"]
    B -- No --> D["Model Parallelism<br/>(Tensor / Pipeline / FSDP)"]

    classDef client   fill:#dbeafe,stroke:#93c5fd,color:#1e3a5f
    classDef route    fill:#fef9c3,stroke:#fbbf24,color:#78350f
    classDef service  fill:#dcfce7,stroke:#86efac,color:#14532d

    class A client
    class B route
    class C,D service
```

---

## 1. Accelerator Selection Guide

| Workload | Recommended Hardware | Why |
|---|---|---|
| scikit-learn, XGBoost, LightGBM (<100 GB) | **CPU (`n1`/`n2`/`c2`)** | Tree algorithms & small tabular jobs don't saturate GPUs |
| Deep learning / Vision / Medium LLMs (PyTorch/TF) | **GPU (L4, A100, H100)** | High CUDA throughput, flexible custom ops |
| Huge Transformer / JAX / Massive batch matrix ops | **TPU (v5e, v5p)** | High-bandwidth 2D/3D torus interconnect across chips |

## 2. Data Parallelism vs. Model Parallelism

- **Data Parallelism (e.g., TensorFlow `MirroredStrategy`, PyTorch `DDP`):**
  - Splits each batch across workers; each worker has the *full* model.
  - Use **reduction server** / NCCL `AllReduce` to keep gradient synchronization fast.
- **Model Parallelism (e.g., PyTorch `FSDP`, Megatron Tensor/Pipeline Parallelism):**
  - Splits layers or tensors across multiple GPUs/TPUs when weights + optimizer states exceed single-chip VRAM.

---

## Hands-On: Memory Budget Estimator for Distributed Training

```bash
[labuser@container ~]$ cat > estimate_vram.py << 'EOF'
def estimate_training_gb(params_billions, precision="fp16"):
    # AdamW + mixed precision: ~16 bytes per parameter (weights + grads + fp32 master + Adam states)
    bytes_per_param = 16 if precision == "fp16" else 20
    total_gb = params_billions * bytes_per_param
    return total_gb

for name, params in [("BERT-Base (0.11B)", 0.11), ("Llama-8B", 8.0), ("Llama-70B", 70.0)]:
    gb = estimate_training_gb(params)
    strategy = "Single GPU / Data Parallel" if gb <= 80 else "Model Parallel (FSDP / Multi-GPU)"
    print(f"{name:18} -> ~{gb:6.1f} GB VRAM -> {strategy}")
EOF
[labuser@container ~]$ python3 estimate_vram.py
BERT-Base (0.11B)  -> ~   1.8 GB VRAM -> Single GPU / Data Parallel
Llama-8B           -> ~ 128.0 GB VRAM -> Model Parallel (FSDP / Multi-GPU)
Llama-70B          -> ~1120.0 GB VRAM -> Model Parallel (FSDP / Multi-GPU)
```

---

## 🧠 Quick Quiz - Hardware & Distributed Training

<quiz>
You are training a 2 GB ResNet image classifier on 40 million images, and 1 GPU takes 3 days. Which distributed strategy speeds up training with minimal code changes?

- [x] Data parallelism across multiple GPUs (`MirroredStrategy` / PyTorch `DDP`)
- [ ] Model parallelism splitting each 3x3 convolution across 8 regions
- [ ] Moving from GPU to 1 vCPU
- [ ] Disabling batching

Why do GPUs sometimes run *slower* than CPUs on small tabular datasets?

- [ ] GPUs cannot run floating-point math
- [x] Data transfer overhead between host RAM and GPU VRAM outweighs compute gains on small batches
- [ ] BigQuery blocks GPU access
- [ ] GPUs only support JSON files

What happens if your training pipeline is CPU-bound on image decoding while your A100 GPUs sit at 15% utilization?

- [ ] Add more GPUs
- [x] Prefetch/parallelize data loading (`tf.data` / `num_workers`) or shard into TFRecords to feed the GPUs faster
- [ ] Increase the learning rate by 10x
- [ ] Switch to Grid Search
</quiz>

---

{% include-markdown ".partials/subscribe-guides.md" %}
