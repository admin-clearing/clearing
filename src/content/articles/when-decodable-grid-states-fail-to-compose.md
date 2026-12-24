---
title: "When Decodable Grid States Fail to Compose"
dek: "arXiv:2612.37803v1 Announce Type: new Abstract: Can a model compute the right intermediate result and still fail to use it? Models often struggle to combine operations they have learned individually. We investigate..."
domain: research
relevance: 4
author: "arXiv"
readTime: 1
date: 2026-12-24
featured: false
gradient: grad-4
---

arXiv:2612.37803v1 Announce Type: new Abstract: Can a model compute the right intermediate result and still fail to use it? Models often struggle to combine operations they have learned individually. We investigate where these failures arise in Transformers that execute sequences of operations on synthetic grids. On previously unseen pairs of familiar operations, the model's own output head recovers the correct intermediate grid in 98.2% of trials, yet final accuracy is only 43.5%. We freeze the model and feed its intermediate prediction back through the original input encoder. This simple intervention raises final accuracy to 81.9%, close to what the model achieves when given the correct intermediate grid. In separate training experiments, we find that learning to transform continuous hidden states also improves composition without requiring explicit intermediate predictions. Our findings reveal a gap between the information a model can decode from its intermediate states and its ability to use that information in subsequent computation.

---

*Source: [arXiv](https://arxiv.org/abs/2612.37803)*
