---
title: "CORE-DRAFT: Cost-Reward Modeling for Draft Length Routing in Batched Speculative Decoding"
dek: "arXiv:2612.06332v1 Announce Type: new Abstract: Autoregressive large language model decoding advances one token per target-model step, leaving little parallel work within each request. Speculative decoding improves..."
domain: research
relevance: 4
author: "arXiv"
readTime: 1
date: 2026-12-07
featured: false
gradient: grad-4
---

arXiv:2612.06332v1 Announce Type: new Abstract: Autoregressive large language model decoding advances one token per target-model step, leaving little parallel work within each request. Speculative decoding improves utilization by drafting multiple future tokens and verifying them together. However, the situation changes in large batches. Vanilla decoding already provides substantial parallelism across requests. Longer drafts then add work to the shared verification pass, while their marginal benefit becomes smaller. This makes draft-length selection a batch-level cost-reward tradeoff rather than an independent per-request choice. This work introduces \textbf{\textsc{CoRe-Draft}}, a cost-reward framework for draft length routing in batched speculative decoding. At each verification iteration, \textsc{CoRe-Draft} estimates the latency of each candidate batch action from workload features, and estimates each request's expected token progress from the draft model's token probabilities. It then solves a fractional optimization problem that chooses draft lengths for all active requests, jointly deciding both the size of the verification workload and its allocation across the batch. End-to-end evaluations across multiple target models and diverse datasets show that \textsc{CoRe-Draft} improves over a fixed 16-token draft-length policy on average for all target models at batch size 32, with \(12.2\%\)--\(44.6\%\) throughput gains.

---

*Source: [arXiv](https://arxiv.org/abs/2612.06332)*
