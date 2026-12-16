---
title: "H2MTP: Hierarchical Hyperbolic Learning with Predictive Route Contrast for Trajectory Prediction"
dek: "arXiv:2612.23073v1 Announce Type: new Abstract: Predicting future trajectories from GPS traces underpins intelligent routing, fleet dispatch, and traffic control. Real-world urban mobility observations, however, are..."
domain: research
relevance: 5
author: "arXiv"
readTime: 2
date: 2026-12-16
featured: false
gradient: grad-4
---

arXiv:2612.23073v1 Announce Type: new Abstract: Predicting future trajectories from GPS traces underpins intelligent routing, fleet dispatch, and traffic control. Real-world urban mobility observations, however, are highly unevenly distributed in space: major arterials are densely sampled, whereas residential streets and infrequent turns have few observations. Single-resolution encoders face a granularity tradeoff: fine grids capture street-level detail but yield unreliable estimates under sparsity, while coarse grids stabilize estimation at the cost of obscuring local route distinctions. Existing multi-scale methods process resolutions in parallel or merge them via flat concatenation, overlooking strict parent-child containment among regional, neighborhood, and local grids and struggling to separate trajectories that share a corridor before diverging. We propose Hierarchical Hyperbolic Learning for Multi-Scale Trajectory Prediction (H2MTP), a dual-geometry framework aligning each modality with its native manifold. Continuous kinematics and road topology stay in Euclidean space, while nested three-scale grids are embedded in a Poincare ball ($\kappa=-1$) whose exponential volume growth accommodates hierarchical branching. Hierarchical Scale Transmission (HST) cascades dense parent states downward via learned gates to reinforce sparse local cells without erasing local dynamics, while training-only Hyperbolic Multi-Scale Predictive Contrast (HMPC) aligns observed states with recorded continuations and repels feasible Dijkstra route alternatives across all three scales with zero inference overhead. Across six real-world datasets, H2MTP ranks first on 23 of 24 prediction metrics (reducing MAE by up to 21.9%) and all 12 masked recovery metrics, with the largest gains under s

---

*Source: [arXiv](https://arxiv.org/abs/2612.23073)*
