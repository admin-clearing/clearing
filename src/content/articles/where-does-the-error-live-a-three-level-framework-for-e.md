---
title: "Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production"
dek: "arXiv:2612.38007v1 Announce Type: new Abstract: Agents that recommend under uncertainty, in medical triage, incident response, security operations, produce outputs whose correctness is revealed only when a human..."
domain: research
relevance: 4
author: "arXiv"
readTime: 2
date: 2026-12-25
featured: false
gradient: grad-4
---

arXiv:2612.38007v1 Announce Type: new Abstract: Agents that recommend under uncertainty, in medical triage, incident response, security operations, produce outputs whose correctness is revealed only when a human resolves the case. We present a three-level evaluation framework that exploits this structure: resolution records, generated as a byproduct of normal operations, serve as free ground truth requiring no labeling effort. Deployed on a large infrastructure diagnostic workflow, which comprises more than 90 steps and 70 individual agents, processing hundreds of incidents weekly, the framework operates at three granularities. Level1 scores recommendations against resolutions and, firing on every case closure, turns quality into a time series that distinguishes interventions extending system reach from those sharpening specificity. Level2 localizes failures within the agent graph via causal-graph alignment: an LLM-driven, anti-anchored procedure reconstructs the resolution's causal chain independently and traces misalignment to an originating agent, classifying errors into Knowledge, Reach, Attention, and Plumbing. Attention failures form the majority of classified cases, suggesting that remediation should prioritize synthesis logic over knowledge or tooling-though we show this estimate carries only moderate inter-verifier agreement. Level3 verifies reasoning trajectories against safety rules before the system acts; our central result there is a measurement, that LLM extraction non-determinism ($\pm$0.10 F1 across draws) is the dominant source of verifier instability, together with an architecture---a deterministic classifier ($\pm$0.005 variance) that sidesteps it. Across all three levels, agreement degrades as the question becomes more localized ($\kappa$=0.631 on co

---

*Source: [arXiv](https://arxiv.org/abs/2612.38007)*
