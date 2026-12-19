---
title: "MDOBench: A Coding Benchmark for Multidisciplinary Design Optimization"
dek: "arXiv:2612.27619v1 Announce Type: new Abstract: Multidisciplinary design optimization (MDO) applies numerical optimization to engineering design problems that involve multiple disciplines. MDO problems with moderate to..."
domain: research
relevance: 4
author: "arXiv"
readTime: 2
date: 2026-12-18
featured: false
gradient: grad-4
---

arXiv:2612.27619v1 Announce Type: new Abstract: Multidisciplinary design optimization (MDO) applies numerical optimization to engineering design problems that involve multiple disciplines. MDO problems with moderate to large numbers of design variables are solved using gradient-based MDO workflows. Implementing these workflows requires coding three components: the primal model mapping design variables to the objective and constraints, the derivative model computing the objective gradient and constraint Jacobian, and the overall MDO solution algorithm. Large language models (LLMs) can help reduce this implementation effort, which is a critical bottleneck in the use of these methods. However, no existing benchmark tests LLMs on their ability to implement and solve a broad suite of moderate- to high-dimensional MDO problems. We introduce MDOBench, a benchmark consisting of 66 MDO problems with an LLM-free harness that evaluates submissions using reference implementations that draw on open-source MDO codebases and the engineering literature. The primal model and derivative model are checked against the reference implementations, and candidate MDO solutions are checked by testing the first-order necessary conditions using reference-implementation gradients, circumventing the need for full lists of local minimizers. The problem suite has a modular design in which 98 human-verified reusable components compose to form 50 models that in turn yield the 66 optimization problems. We propose two scores: a leaderboard score based on task completion and runtime of generated code relative to the reference and an efficiency score comparing runtime relative to the fastest correct generated submission using a Dolan-Mor\'e performance profile. The highest coding-agent leaderboard score on 

---

*Source: [arXiv](https://arxiv.org/abs/2612.27619)*
