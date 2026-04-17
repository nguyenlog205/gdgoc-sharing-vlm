# Vision Language Models (VLMs) – Slide Deck

This repository contains a complete slide presentation about **Vision Language Models** with a deep dive into **CLIP (Contrastive Language–Image Pre-training)**. The slides cover the evolution from traditional ML to VLMs, the modular architecture of VLMs, and a rigorous mathematical explanation of CLIP’s contrastive learning objective.

## Content overview

- **Revision**: From traditional ML to deep learning, limitations of NLP and CV.
- **What is a VLM?** Definition, applications, and why they matter.
- **VLM architecture**: Vision encoder, projector (linear/MLP/Q‑Former), LLM. Training strategies (frozen experts vs. trainable projector).
- **CLIP in detail**:
  - Problem with fixed-label classification.
  - CLIP’s solution: 400M image–text pairs, dual encoders.
  - Contrastive learning: similarity matrix, temperature scaling, symmetric cross‑entropy loss.
  - Mathematical derivation: from joint log‑likelihood to the final loss.
  - Optimal condition: diagonal dominance \( s_{i,i} \gg s_{i,j} \).
  - Ideal embedding space: matched pairs coincide, mismatched are orthogonal.
- **Zero‑shot classification** with CLIP, prompt engineering, and limitations.

## Credits
- CLIP paper: https://arxiv.org/abs/2103.00020
- Slide content and diagrams: original work for educational purposes.
