---
title: "PRISM-DS: Closing the Task-Profile-to-Skill Loop for Data-Science Agents"
dek: "arXiv:2612.27692v1 Announce Type: new Abstract: Large language models (LLMs) have enabled automating end-to-end data-science pipelines, yet robust solutions still require aligning modeling choices with the data, the..."
domain: research
relevance: 5
author: "arXiv"
readTime: 2
date: 2026-12-18
featured: false
gradient: grad-4
---

arXiv:2612.27692v1 Announce Type: new Abstract: Large language models (LLMs) have enabled automating end-to-end data-science pipelines, yet robust solutions still require aligning modeling choices with the data, the evaluation metrics, and task-specific challenges. Existing agents often lack explicit diagnostic mechanisms; instead, they rely on parametric memory or external resources that are weakly tied to the problem. This often results in generic or misaligned designs. To bridge this gap, we propose PRISM-DS, a framework that closes the loop between profiling and skill retrieval. PRISM-DS employs a profiler to extract structured task characteristics, which serve as queries for an LLM retrieval agent. PRISM-DS then searches a taxonomy-aligned knowledge base of 4,421 curated skills distilled from 1,504 medal-winning notebooks, with optional web tools. These retrieved skills guide initial solution generation. During block refinement, the retrieval is performed again by combining the task characteristics with the stage specific pipeline to obtain stage-targeted skills. To ensure reliable candidate selection, we further integrate fixed-split validation and submission verifier. On DSBench with GPT-5, the core loop alone achieves 62.48% RPG, while the full system reaches 64.01%, compared with 54.99% for the strongest baseline under matched CPU-only solution budgets. The full system also reaches 48.38 on DareBench modeling tasks and secures medals on 52.94% of MLE-Bench-Lite tasks, versus 35.29% for the strongest baseline in our matched-budget comparison.

---

*Source: [arXiv](https://arxiv.org/abs/2612.27692)*
