---
title: "Myla: Maximizing Yield on Lean Hardware for Resource-Constrained MoE Inference"
dek: "arXiv:2612.13878v1 Announce Type: new Abstract: Older GPUs remain in workstations and compute clusters, yet modern inference software increasingly targets newer hardware, leaving these devices with limited support or..."
domain: research
relevance: 5
author: "arXiv"
readTime: 1
date: 2026-12-10
featured: false
gradient: grad-4
---

arXiv:2612.13878v1 Announce Type: new Abstract: Older GPUs remain in workstations and compute clusters, yet modern inference software increasingly targets newer hardware, leaving these devices with limited support or poor performance on emerging workloads. We present Myla, a runtime that repurposes resource-constrained CPU-GPU systems for local Mixture-of-Experts (MoE) inference. Rather than treating the CPU as a passive offload device, Myla makes it a first-class compute engine, adapting to each platform's GPU memory, CPU throughput, arithmetic support, and PCIe bandwidth. Hardware measurements guide expert-granular GPU residency and phase-specific execution. Reuse-aware prefill decides when to execute experts on the CPU or stream their weights to the GPU, while decode keeps weights stationary to avoid repeated expert-weight transfers. Fused CPU kernels, generation-compatible GPU kernels, and lightweight layer-granular coordination overlap CPU and GPU work. An analytical model predicts unseen-model decode throughput with 4.8% mean error to guide deployment decisions. Across seven lean systems, Myla achieves a 1.35x geometric-mean speedup over tuned llama.cpp. With Myla on both platforms, lean GPUs deliver up to 3.2x the generated tokens/s per GPU acquisition dollar of a consumer-grade RTX3090.

---

*Source: [arXiv](https://arxiv.org/abs/2612.13878)*
