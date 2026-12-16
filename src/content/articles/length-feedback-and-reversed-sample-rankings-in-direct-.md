---
title: "Length Feedback and Reversed Sample Rankings in Direct Preference Optimization"
dek: "arXiv:2612.23080v1 Announce Type: new Abstract: Even when its inputs distinguish flipped from intact preference pairs, a meta-learner may assign more weight to the flips. We observe this reversal in direct preference..."
domain: research
relevance: 5
author: "arXiv"
readTime: 2
date: 2026-12-16
featured: false
gradient: grad-4
---

arXiv:2612.23080v1 Announce Type: new Abstract: Even when its inputs distinguish flipped from intact preference pairs, a meta-learner may assign more weight to the flips. We observe this reversal in direct preference optimization (DPO) for summarization under injected label noise. Among pairs whose observed labels favor the shorter summary, the implicit reward margin supplied to a two-network model ranks intact pairs above flips with an AUC of 0.739, whereas the learned weights yield only 0.261. A supervised outer loss can reward this reversal: when it favors shorter responses, a flipped label that conflicts with the policy can exert a particularly strong push toward brevity. In Dr.DPO, by contrast, a length component can reverse the input-margin ranking. We derive a negative-feedback law along the length coordinate and quantify how adaptive weights attenuate it. In Llama 2 7B experiments with 30% label noise, removing the fitted length component from the weighting score (SDR) raises weight AUC from 0.266 to 0.687 among pairs originally labeled in favor of brevity. Aligning the outer length equilibrium with recent training (SH1-Align) yields 0.742 among observed preferences for brevity, compared with 0.458 for a shared-network baseline. Against a common reference, SDR and SH1-Align improve win rates over their respective baselines by 8.66 and 8.85 percentage points.

---

*Source: [arXiv](https://arxiv.org/abs/2612.23080)*
