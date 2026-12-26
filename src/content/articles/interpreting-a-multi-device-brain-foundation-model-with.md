---
title: "Interpreting a multi-device brain foundation model with the Jacobian lens"
dek: "arXiv:2612.39959v1 Announce Type: new Abstract: Brain activity can be measured with a range of recording devices, e.g.~electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI..."
domain: research
relevance: 4
author: "arXiv"
readTime: 2
date: 2026-12-26
featured: false
gradient: grad-4
---

arXiv:2612.39959v1 Announce Type: new Abstract: Brain activity can be measured with a range of recording devices, e.g.~electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI), and functional near-infrared spectroscopy (fNIRS). Although these can provide complementary views of the same underlying neural processes, analysis methods have largely been developed for each device in isolation. Recent foundation models trained on recordings from several devices offer a unified alternative, yet it remains unclear whether they learn representations common to these devices or encode each one separately. Here, we examine this question in the Universal Brain Model (UBM), which was pretrained on all five devices, with each training example coming from a single device. We adapt the Jacobian lens, a method developed to interpret language models, so that each layer of the UBM can be read in terms of the recorded brain signal. The lens closely predicts the signal decoded from the model's output at every layer, with a correlation of 0.93--0.99, and identifies a small set of directions on which this signal depends. We find that these directions are partly shared between EEG and both MEG and iEEG, with no evidence of this for fNIRS, and that matched directions tend to represent activity in the same frequency band. This sharing largely disappears when the weights of the model are randomised, but extends to EEG from other datasets, indicating that it is learned during training and does not require the devices to be recorded together. These results show that a foundation model can learn structure common to different devices without being trained to match simultaneous recordings, and demonstrate how the Jacobian lens can be adapted to examine w

---

*Source: [arXiv](https://arxiv.org/abs/2612.39959)*
