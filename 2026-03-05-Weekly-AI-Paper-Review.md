# Weekly AI Paper Review - 2026-03-05

> Auto-generated on 2026-03-05 08:00 UTC

---

## 1. Utonia: Toward One Encoder for All Point Clouds

- **arXiv**: [2603.03283](https://arxiv.org/abs/2603.03283)
- **PDF**: [Link](https://arxiv.org/pdf/2603.03283.pdf)
- **HuggingFace Upvotes**: 113

### 초록 (원문)

We dream of a future where point clouds from all domains can come together to shape a single model that benefits them all. Toward this goal, we present Utonia, a first step toward training a single self-supervised point transformer encoder across diverse domains, spanning remote sensing, outdoor LiDAR, indoor RGB-D sequences, object-centric CAD models, and point clouds lifted from RGB-only videos. Despite their distinct sensing geometries, densities, and priors, Utonia learns a consistent representation space that transfers across domains. This unification improves perception capability while revealing intriguing emergent behaviors that arise only when domains are trained jointly. Beyond perception, we observe that Utonia representations can also benefit embodied and multimodal reasoning: conditioning vision-language-action policies on Utonia features improves robotic manipulation, and integrating them into vision-language models yields gains on spatial reasoning. We hope Utonia can serve as a step toward foundation models for sparse 3D data, and support downstream applications in AR/VR, robotics, and autonomous driving.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---

## 2. dLLM: Simple Diffusion Language Modeling

- **arXiv**: [2602.22661](https://arxiv.org/abs/2602.22661)
- **PDF**: [Link](https://arxiv.org/pdf/2602.22661.pdf)
- **HuggingFace Upvotes**: 108

### 초록 (원문)

Although diffusion language models (DLMs) are evolving quickly, many recent models converge on a set of shared components. These components, however, are distributed across ad-hoc research codebases or lack transparent implementations, making them difficult to reproduce or extend. As the field accelerates, there is a clear need for a unified framework that standardizes these common components while remaining flexible enough to support new methods and architectures.
  To address this gap, we introduce dLLM, an open-source framework that unifies the core components of diffusion language modeling -- training, inference, and evaluation -- and makes them easy to customize for new designs. With dLLM, users can reproduce, finetune, deploy, and evaluate open-source large DLMs such as LLaDA and Dream through a standardized pipeline. The framework also provides minimal, reproducible recipes for building small DLMs from scratch with accessible compute, including converting any BERT-style encoder or autoregressive LM into a DLM. We also release the checkpoints of these small DLMs to make DLMs more accessible and accelerate future research.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---
