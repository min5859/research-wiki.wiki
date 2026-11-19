# Weekly AI Paper Review - 2026-11-20

> Auto-generated on 2026-11-20 04:01 KST

---

## 1. Jeveration: System One Models Now Generate

- **arXiv**: [2611.24738](https://arxiv.org/abs/2611.24738)
- **PDF**: [Link](https://arxiv.org/pdf/2611.24738.pdf)
- **HuggingFace Upvotes**: 100

### 한줄 요약
고정(frozen)된 비전-언어 모델(VLM)이 공유 랜덤 상태를 기반으로 이미지 전체를 한 번의 순전파(forward pass)로 생성하는 Jeveration을 제안한다. 512px 이미지를 78ms에 생성하며, 이미지-이미지 변환과 밀집 예측(dense prediction)도 하나의 체크포인트로 처리한다.

### 연구 배경 및 동기
기존 이미지 생성은 토큰을 하나씩 만드는 자기회귀(AR) 방식이나 반복적 노이즈 제거를 하는 확산(diffusion) 방식이 주류라서, 이미지 한 장에 여러 번의 순차 연산이 필요하고 지연 시간이 길다. 한편 System One 모델(Jev)은 병렬로 빠르게 "결정"을 내놓는 구조다. 저자들은 이 구조로도 이미지를 생성할 수 있는지 탐구한다. 핵심 난제는 위치별 코드를 독립적으로 병렬 예측하면 서로 맞지 않는 영역이 생겨 전역 일관성이 깨진다는 점이다.

### 핵심 방법론
- **공유 랜덤 상태 ξ**: 모든 코드 위치를 같은 랜덤 상태에 조건화한다. 위치별 샘플링은 독립적이어도 ξ를 공유하므로 위치 간 의존성을 담을 수 있고, ξ가 달라지면 다른 이미지가 나온다.
- **구조**: Qwen3.5-4B와 비전 타워는 고정하고, rank-256 LoRA 어댑터와 작업별 출력 헤드만 학습한다(학습 파라미터 약 1.0B). 이미지는 TA-TiTok 토크나이저의 128개 코드로 표현한다.
- **2단계 학습**: ① 마스크 예측으로 이미지 분포를 먼저 학습한다. ② 이 모델을 기준으로 Di[M]O식 분포 매칭(보조 모델과의 예측 차이 최소화)과 신뢰도 기반 보정 타깃을 써서 단일 패스 결정 모델을 학습한다. 직접 지도 학습만 하면 모델이 ξ를 무시하기 때문이다.
- 밀집 예측은 공간 쿼리 토큰으로 분할(Choice), 깊이와 표면 법선(Score)을 출력한다.

### 주요 결과
- 텍스트-이미지: GenEval 0.74, DPG 78.24, HPSv2.1 28.06. 지연 시간은 77.8ms로, Janus-Pro-7B(GenEval 0.80) 대비 122배 빠르다. Show-o Turbo-512보다 GenEval이 0.11 높고 더 빠르다.
- 이미지-이미지: HED 엣지 F1 0.880, 깊이 δ1 0.802, 스타일 PSNR 15.40. 한 번의 호출에 91.7ms가 걸린다.
- NYUv2 밀집 예측: 분할 67.7 mIoU, 깊이 오차 0.267m, 법선 평균 오차 24.2°. DeepLabV3+(53.5 mIoU, 0.393m)보다 우수하다.
- 어블레이션: 고정 상태를 쓰면 GenEval이 0.73에서 0.70으로 떨어진다. 1단계 모델만 단일 패스로 쓰면 0.32에 그친다. 다중 작업 학습의 T2I 품질 손실은 거의 없다.

### 한계점 및 향후 연구
표면 법선은 작업 간 용량 공유에 민감해 전용 모델보다 성능이 떨어진다(24.2° 대 21.2°). GenEval은 Janus-Pro-7B(0.80)와 Z-Image-Turbo(0.76)보다 낮고, 해상도도 512px로 제한된다. 일부 비교는 다른 논문의 수치를 인용했다. 저자들은 더 많은 시각 작업과 모달리티로의 확장을 기대한다.

### 실무 적용 가능성
실시간 이미지 생성, 구조 조건 기반 편집과 스타일 변환, 하나의 모델로 생성과 인식을 함께 처리하는 온디바이스 및 저지연 서비스에 쓸 수 있다. 같은 VLM을 이미 쓰는 시스템이라면 어댑터만 추가해 기능을 확장할 수 있다. 다만 최고 화질이 필요한 용도에는 아직 부족하다.

### 관련 논문
- Di[M]O (Zhu 외, 2025): 마스크 확산 모델을 단일 단계 생성기로 증류하며, 학습 방식의 기반이 된다.
- Janus-Pro (Chen 외, 2025): 자기회귀 통합 모델로, 주요 비교 대상이다.
- Jev / Jeva (2026): System One 타입 결정 모델 계열로, 이 논문의 패러다임 출발점이다.

---

## 2. AscendGYM: A Cost-Aware Kernel Optimization Benchmark for Real-World Workloads on Ascend NPUs

- **arXiv**: [2611.17621](https://arxiv.org/abs/2611.17621)
- **PDF**: [Link](https://arxiv.org/pdf/2611.17621.pdf)
- **HuggingFace Upvotes**: 92

### 초록 (원문)

Kernel optimization is essential for efficient large language model (LLM) training and inference on Ascend NPUs. Existing Ascend kernel benchmarks primarily focus on kernel generation, with less emphasis on the ability of agents to optimize existing implementations under input configurations drawn from real workloads. To address this requirement, we introduce AscendGYM, a benchmark whose initial suite comprises 48 kernels across three difficulty levels. Each kernel is paired with test cases whose data types and tensor shapes are collected from real-world training and inference tasks. Consequently, performance improvements on AscendGYM map directly to the corresponding workloads. In terms of usability, two evaluation modes are supported in AscendGYM: model evaluation and model-harness evaluation. The kernel optimization capabilities of both trained models and custom agents are allowed to be measured. It provides a complete execution environment that closely reproduces how Ascend kernels are invoked in practical pipelines. For model evaluation, it additionally includes a built-in harness equipped with search orchestration and experience accumulation. Finally, we propose a new metric, the Speedup-Token Score (STS), which quantifies performance gains relative to token cost. By jointly considering speedup and cost, STS enables the assessment of practical kernel optimization capability of a model or harness under an acceptable budget. AscendGYM is available at https://github.com/SLAI-AITP/AscendGYM.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---
