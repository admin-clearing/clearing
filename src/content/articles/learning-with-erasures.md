---
title: "Learning with Erasures"
dek: "arXiv:2612.39885v1 Announce Type: new Abstract: We study learning with erasures, where each training sample reveals its label and a random subset of its input coordinates. Each coordinate is retained independently with..."
domain: research
relevance: 4
author: "arXiv"
readTime: 1
date: 2026-12-26
featured: false
gradient: grad-4
---

arXiv:2612.39885v1 Announce Type: new Abstract: We study learning with erasures, where each training sample reveals its label and a random subset of its input coordinates. Each coordinate is retained independently with probability $q$, and the goal is to predict on fully observed inputs. Which concept classes can be learned from polynomially many such samples, and which admit polynomial-time algorithms? We answer these questions for halfspaces with margin $\gamma$ on the unit ball in $\mathbb{R}^d$. For fixed $q\in(0,1)$ and constant accuracy and confidence, we show that the distribution-free sample complexity is $\exp(\Theta_q(\min\{d,1/\sqrt{\gamma}\}))$. We give a proper learner with running time polynomial in the dimension and sample size, and prove a matching statistical lower bound against computationally unrestricted, possibly improper learners. The algorithm uses a low-degree convex polynomial loss with unbiased gradient estimates from erased samples. The lower bound combines moment matching with contraction of Hermite components under coordinate erasure. In contrast, we show that access to independent, fully observed unlabeled samples from the same input distribution removes this exponential cost. Our algorithm uses $O_q(1/\gamma^2)$ erased labeled samples and the same number of clean unlabeled samples.

---

*Source: [arXiv](https://arxiv.org/abs/2612.39885)*
