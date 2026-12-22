---
title: "From Passive Observation to Natural Conversation with a Multimodal fMRI Foundation Model"
dek: "arXiv:2612.29697v1 Announce Type: new Abstract: In live conversation, people alternate between listening and speaking, and what they say influences what they hear next. Whole-brain fMRI foundation models, however, are..."
domain: research
relevance: 4
author: "arXiv"
readTime: 2
date: 2026-12-21
featured: false
gradient: grad-4
---

arXiv:2612.29697v1 Announce Type: new Abstract: In live conversation, people alternate between listening and speaking, and what they say influences what they hear next. Whole-brain fMRI foundation models, however, are pretrained and evaluated almost exclusively on passive perception. We test whether such a model transfers to live dialogue by adapting TRIBE v2 to a dataset of unscripted participant-confederate conversations, with separate audio streams for the two speakers. Given the same text, audio, and video features, the adapted model predicts held-out BOLD 17% better than a participant-specific ridge encoder (r=0.187 vs. 0.160), a gain that depends on both pretrained initialization and fine-tuning the shared trunk. The adapted model transfers zero-shot to an independent conversational corpus (r=0.100 vs. 0.018 for raw TRIBE v2) and is a better initialization for fine-tuning there, on measured and motion-denoised targets alike. To separate stimulus content from temporal turn structure, we compare against the same architecture given only the sequence of speaking, listening, overlap, and silence states. Turn structure alone already outperforms every linear encoder, including ridge given the same 100s context. Beyond turn structure, stimulus features still improve our model on both corpora, and on NeuroEngage the margin grows after motion denoising. These results show that pretraining on passive perception transfers to live dialogue, and that conversational brain encoders should be benchmarked against turn-structure baselines.

---

*Source: [arXiv](https://arxiv.org/abs/2612.29697)*
