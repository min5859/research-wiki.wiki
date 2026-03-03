# Weekly AI Paper Review - 2026-03-04

> Auto-generated on 2026-03-04 08:00 UTC

---

## 1. From Scale to Speed: Adaptive Test-Time Scaling for Image Editing

- **arXiv**: [2603.00141](https://arxiv.org/abs/2603.00141)
- **PDF**: [Link](https://arxiv.org/pdf/2603.00141.pdf)
- **HuggingFace Upvotes**: 113

### 초록 (원문)

Image Chain-of-Thought (Image-CoT) is a test-time scaling paradigm that improves image generation by extending inference time. Most Image-CoT methods focus on text-to-image (T2I) generation. Unlike T2I generation, image editing is goal-directed: the solution space is constrained by the source image and instruction. This mismatch causes three challenges when applying Image-CoT to editing: inefficient resource allocation with fixed sampling budgets, unreliable early-stage verification using general MLLM scores, and redundant edited results from large-scale sampling. To address this, we propose ADaptive Edit-CoT (ADE-CoT), an on-demand test-time scaling framework to enhance editing efficiency and performance. It incorporates three key strategies: (1) a difficulty-aware resource allocation that assigns dynamic budgets based on estimated edit difficulty; (2) edit-specific verification in early pruning that uses region localization and caption consistency to select promising candidates; and (3) depth-first opportunistic stopping, guided by an instance-specific verifier, that terminates when intent-aligned results are found. Extensive experiments on three SOTA editing models (Step1X-Edit, BAGEL, FLUX.1 Kontext) across three benchmarks show that ADE-CoT achieves superior performance-efficiency trade-offs. With comparable sampling budgets, ADE-CoT obtains better performance with more than 2x speedup over Best-of-N.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---

## 2. OmniLottie: Generating Vector Animations via Parameterized Lottie Tokens

- **arXiv**: [2603.02138](https://arxiv.org/abs/2603.02138)
- **PDF**: [Link](https://arxiv.org/pdf/2603.02138.pdf)
- **HuggingFace Upvotes**: 107

### 초록 (원문)

OmniLottie is a versatile framework that generates high quality vector animations from multi-modal instructions. For flexible motion and visual content control, we focus on Lottie, a light weight JSON formatting for both shapes and animation behaviors representation. However, the raw Lottie JSON files contain extensive invariant structural metadata and formatting tokens, posing significant challenges for learning vector animation generation. Therefore, we introduce a well designed Lottie tokenizer that transforms JSON files into structured sequences of commands and parameters representing shapes, animation functions and control parameters. Such tokenizer enables us to build OmniLottie upon pretrained vision language models to follow multi-modal interleaved instructions and generate high quality vector animations. To further advance research in vector animation generation, we curate MMLottie-2M, a large scale dataset of professionally designed vector animations paired with textual and visual annotations. With extensive experiments, we validate that OmniLottie can produce vivid and semantically aligned vector animations that adhere closely to multi modal human instructions.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---
