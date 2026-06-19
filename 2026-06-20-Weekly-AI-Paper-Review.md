# Weekly AI Paper Review - 2026-06-20

> Auto-generated on 2026-06-20 04:00 UTC

---

## 1. Looped World Models

- **arXiv**: [2606.18208](https://arxiv.org/abs/2606.18208)
- **PDF**: [Link](https://arxiv.org/pdf/2606.18208.pdf)
- **HuggingFace Upvotes**: 137

### 초록 (원문)

Current world models face a fundamental tension: faithful long-horizon simulation demands deep computation, but deeper models are expensive to deploy and prone to compounding errors. We resolve this by introducing Looped World Models (LoopWM), which are the first looped architectures for world modelling. Our method iteratively refines latent environment states through a parameter-shared transformer block. This yield up to 100x parameter efficiency over conventional approaches with adaptive computation that automatically scales depth to match the complexity of each prediction step. Orthogonal to scaling model size and training data, LoopWM establishes iterative latent depth as a new scaling axis for world simulation, which might significantly push the community forward.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---

## 2. VibeThinker-3B: Exploring the Frontier of Verifiable Reasoning in Small Language Models

- **arXiv**: [2606.16140](https://arxiv.org/abs/2606.16140)
- **PDF**: [Link](https://arxiv.org/pdf/2606.16140.pdf)
- **HuggingFace Upvotes**: 97

### 초록 (원문)

This technical report introduces VibeThinker-3B, a compact dense model with 3B parameters developed to investigate how far verifiable reasoning can be pushed within a strictly small-model regime. Building upon the Spectrum-to-Signal post-training paradigm, we systematically enhance the model through an optimized pipeline that includes curriculum-based supervised fine-tuning, multi-domain reinforcement learning, and offline self-distillation. Experimental evaluations demonstrate that VibeThinker-3B achieves frontier-level performance on highly demanding verifiable tasks. Specifically, it attains a score of 94.3 on AIME26 (improving to 97.1 with claim-level test-time scaling), an 80.2 Pass@1 on LiveCodeBench v6, and exhibits strong out-of-distribution generalization with a 96.1\% acceptance rate on recent unseen LeetCode contests. This effectively places it in the performance band of first-tier reasoning systems, matching or exceeding flagship models that are orders of magnitude larger, such as DeepSeek V3.2, GLM-5, and Gemini 3 Pro. Furthermore, a score of 93.4 on IFEval confirms that this extreme reasoning enhancement does not compromise strict instruction controllability. Extending our previous 1.5B work, these findings motivate the Parametric Compression-Coverage Hypothesis, which views verifiable reasoning as compressible into compact reasoning cores, while open-domain knowledge and general-purpose competence require broad parameter coverage over facts, concepts, and long-tail scenarios. This perspective suggests that compact models are not merely deployment-efficient substitutes, but a complementary path toward frontier-level performance in parameter-dense capability regimes.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---
