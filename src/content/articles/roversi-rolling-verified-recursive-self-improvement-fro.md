---
title: "RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams"
dek: "arXiv:2612.25282v1 Announce Type: new Abstract: Recursive self-improvement (RSI) enables AI agents to revise their own configurations using feedback on their behavior, offering a path to automated improvement with less..."
domain: research
relevance: 4
author: "arXiv"
readTime: 2
date: 2026-12-17
featured: false
gradient: grad-4
---

arXiv:2612.25282v1 Announce Type: new Abstract: Recursive self-improvement (RSI) enables AI agents to revise their own configurations using feedback on their behavior, offering a path to automated improvement with less manual engineering. In industrial systems, this improvement must continue as user needs and operating conditions change. Providing high-quality feedback for such ongoing evolution can require costly human review or specialized evaluation infrastructure. A more natural choice is to leverage feedback that is generated through everyday user and system interactions and can reflect the evolving needs and conditions of the deployment environment. Yet these readily available signals are often noisy, e.g., incomplete, inconsistent, or incorrect. Although many RSI methods have demonstrated gains by repeatedly optimizing agents against reliable feedback on fixed task sets, applying the same process to noisy feedback can reward a modification for reproducing an error in the feedback that motivated it, even when it does not help on subsequent tasks. To tackle the challenge of continual improvement from noisy feedback, we introduce RoVeRSI in this work, a ROlling-VErified workflow for Recursive Self-Improvement. RoVeRSI proposes changes from incoming feedback and evaluates their effects on subsequent tasks that did not inform their generation or selection. Evidence accumulated across these tasks guides merging, while continued verification of merged changes supports their retention, revision, or removal. Both learning and verification use the same noisy feedback stream, without requiring a separate source of clean supervision. Experiments on an internal industrial dataset and a public continual-learning benchmark show that \roversi can evolve incrementally as new batc

---

*Source: [arXiv](https://arxiv.org/abs/2612.25282)*
