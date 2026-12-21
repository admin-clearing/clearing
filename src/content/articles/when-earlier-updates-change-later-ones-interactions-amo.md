---
title: "When Earlier Updates Change Later Ones: Interactions Among Stored Targets in Test-Time Training"
dek: "arXiv:2612.29462v1 Announce Type: new Abstract: Test-Time Training (TTT) fits fast parameters to token targets. We ask when the fast state is additive in the targets and when earlier targets alter later writes. With..."
domain: research
relevance: 4
author: "arXiv"
readTime: 2
date: 2026-12-21
featured: false
gradient: grad-4
---

arXiv:2612.29462v1 Announce Type: new Abstract: Test-Time Training (TTT) fits fast parameters to token targets. We ask when the fast state is additive in the targets and when earlier targets alter later writes. With keys, step sizes, and query held fixed, the state is additive at every step size when the fast model's output is linear in its parameters. Otherwise an earlier update can move the parameters to where the later write differs: the leading effect contracts the later output's parameter Hessian with the earlier write and the gradient of the queried output, so a nonzero Hessian permits an interaction without guaranteeing one. A nonlinear readout mixes targets even when every update is computed independently; mixed-target coefficients of the fast state exclude this readout mixing at every step size, and the forward-minus-reversed difference of the two-write mixed-target output coefficient cancels the readout term at leading order. An interaction among $r$ targets cannot appear before order $\eta^r$, although its leading coefficient may vanish; we give that coefficient for every ordering of $r$ near-identity writes. A two-factor fast model is solved exactly: interactions generically reach its function at every order, and their strength and visibility follow closed-form laws. Even-order coefficients depend on the initial factors only through the initial predictor; odd-order coefficients depend on them only through the initial tangent kernel, which the initial predictor does not determine. In the official pretrained 125M and 350M TTT-MLP checkpoints, controlled layer-level probes find mixed-target fast-state coefficients with small-step slopes close to the earliest orders the theory permits, absent under independent updates, and order sensitivity that reaches the laye

---

*Source: [arXiv](https://arxiv.org/abs/2612.29462)*
