# Weekly AI Paper Review - 2026-02-23

> Auto-generated on 2026-02-23 23:13 UTC

---

## 1. VESPO: Variational Sequence-Level Soft Policy Optimization for Stable Off-Policy LLM Training

- **arXiv**: [2602.10693](https://arxiv.org/abs/2602.10693)
- **PDF**: [Link](https://arxiv.org/pdf/2602.10693.pdf)
- **HuggingFace Upvotes**: 153

### Abstract

Training stability remains a central challenge in reinforcement learning (RL) for large language models (LLMs). Policy staleness, asynchronous training, and mismatches between training and inference engines all cause the behavior policy to diverge from the current policy, risking training collapse. Importance sampling provides a principled correction for this distribution shift but suffers from high variance; existing remedies such as token-level clipping and sequence-level normalization lack a unified theoretical foundation. We propose Variational sEquence-level Soft Policy Optimization (VESPO). By incorporating variance reduction into a variational formulation over proposal distributions, VESPO derives a closed-form reshaping kernel that operates directly on sequence-level importance weights without length normalization. Experiments on mathematical reasoning benchmarks show that VESPO maintains stable training under staleness ratios up to 64x and fully asynchronous execution, and delivers consistent gains across both dense and Mixture-of-Experts models. Code is available at https://github.com/FloyedShen/VESPO

---

## 2. GLM-5: from Vibe Coding to Agentic Engineering

- **arXiv**: [2602.15763](https://arxiv.org/abs/2602.15763)
- **PDF**: [Link](https://arxiv.org/pdf/2602.15763.pdf)
- **HuggingFace Upvotes**: 81

### Abstract

We present GLM-5, a next-generation foundation model designed to transition the paradigm of vibe coding to agentic engineering. Building upon the agentic, reasoning, and coding (ARC) capabilities of its predecessor, GLM-5 adopts DSA to significantly reduce training and inference costs while maintaining long-context fidelity. To advance model alignment and autonomy, we implement a new asynchronous reinforcement learning infrastructure that drastically improves post-training efficiency by decoupling generation from training. Furthermore, we propose novel asynchronous agent RL algorithms that further improve RL quality, enabling the model to learn from complex, long-horizon interactions more effectively. Through these innovations, GLM-5 achieves state-of-the-art performance on major open benchmarks. Most critically, GLM-5 demonstrates unprecedented capability in real-world coding tasks, surpassing previous baselines in handling end-to-end software engineering challenges. Code, models, and more information are available at https://github.com/zai-org/GLM-5.

---
