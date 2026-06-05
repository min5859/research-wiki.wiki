# Weekly AI Paper Review - 2026-06-06

> Auto-generated on 2026-06-06 04:01 UTC

---

## 1. Cosmos 3: Omnimodal World Models for Physical AI

- **arXiv**: [2606.02800](https://arxiv.org/abs/2606.02800)
- **PDF**: [Link](https://arxiv.org/pdf/2606.02800.pdf)
- **HuggingFace Upvotes**: 83

### 한줄 요약
Cosmos 3는 언어, 이미지, 비디오, 오디오, 행동을 하나의 Mixture-of-Transformers 구조에서 이해·생성하는 Physical AI용 옴니모달 월드 모델이다.

### 연구 배경 및 동기
Physical AI 에이전트는 현실에서 지각, 추론, 행동을 해야 하지만 실제 환경 학습은 느리고 비싸며 위험하다. 기존 방식은 Vision-Language Model, 비디오 생성기, 동역학 모델, Vision-Language-Action 모델을 따로 연결해 사용해 계산 낭비와 표현 불일치가 컸다. 이 논문은 이해와 생성, 행동 예측을 단일 백본으로 통합해 로봇, 자율주행, 스마트 인프라의 학습 데이터와 시뮬레이션 병목을 줄이려 한다.

### 핵심 방법론
Cosmos 3는 언어, 이미지, 비디오, 오디오, 행동을 각각 전용 인코더로 토큰화한 뒤 통합 시퀀스로 처리한다. 핵심은 Mixture-of-Transformers 구조다. 자기회귀 부분은 언어와 ViT 기반 시각 토큰을 처리해 추론을 담당하고, 확산 부분은 VAE 기반 이미지·비디오, 오디오, 행동 토큰을 반복 디노이징으로 생성한다. 두 경로는 별도 파라미터를 쓰지만 joint attention으로 연결된다. 행동은 로봇 관절, 차량 조향, 카메라 움직임 등을 상대 위치와 6D 회전 표현으로 정규화해 공통 행동 공간에 매핑한다. 또한 3D Multimodal RoPE에 절대 시간 보정을 넣어 서로 다른 FPS의 비디오, 오디오, 행동을 같은 물리 시간축에 정렬한다.

### 주요 결과
모델은 Nano 16B, Super 64B 규모로 공개되며, Reasoner 학습에는 약 2,420만 샘플, Generator 사전학습에는 7.67억 이미지와 3.477억 비디오 클립이 사용됐다. Cosmos3-Super는 추론 벤치마크에서 일반 73.7, 로보틱스 57.8, 스마트 인프라 62.6, 주행 79.3을 기록했다. 생성에서는 Text-to-Image 91.36, Text-to-Video 80.0, Image-to-Video 82.8로 공개 특화 모델을 상회한다고 보고한다. 로봇 영역에서는 forward dynamics 26.0, Nano-Policy-DROID가 policy 39.7을 기록해 Ctrl-World 23.0, π0.5 28.1보다 높다.

### 한계점 및 향후 연구
대규모 데이터와 64B급 모델에 의존하므로 학습·추론 비용이 크다. 표준 벤치마크 외 실제 로봇 배치에서의 안정성, 장기 계획, 실패 복구 성능은 추가 검증이 필요하다. 또한 합성 데이터와 AI-judge 필터링이 편향을 줄이지만, 물리 법칙 위반이나 희귀 상황 일반화 문제는 남아 있다.

### 실무 적용 가능성
로봇 조작 정책 학습, 자율주행 시나리오 생성, 물류창고·감시 카메라용 공간 추론, 비디오 기반 시뮬레이션 데이터 생성에 바로 활용 가능하다. 특히 동일 구조를 post-training만으로 Text-to-Image, Image-to-Video, 로봇 policy 모델로 특화할 수 있다는 점이 산업 적용에 유리하다.

### 관련 논문
Qwen3-VL은 Cosmos 3의 비전-언어 초기화와 3D MRoPE 설계의 기반이다. Wan2.2-TI2V-5B는 비디오 VAE 생성 인코더로 활용된다. DROID는 로봇 policy post-training 데이터로 사용되어 실제 조작 행동 학습을 평가하는 핵심 비교 축이다.

---

## 2. Trust-Region Behavior Blending for On-Policy Distillation

- **arXiv**: [2605.31159](https://arxiv.org/abs/2605.31159)
- **PDF**: [Link](https://arxiv.org/pdf/2605.31159.pdf)
- **HuggingFace Upvotes**: 64

### 한줄 요약
TRB는 초기 on-policy distillation에서 학생 모델의 나쁜 rollout을 교사에 가깝게 유도하되, 학생 정책 주변의 KL trust region 안에서만 움직이게 해 수학 추론 증류 성능을 높이는 warmup 방법이다.

### 연구 배경 및 동기
기존 지식 증류는 고정된 teacher-forced prefix나 교사 생성 데이터에서 학습해, 실제 추론 시 학생 모델이 만드는 prefix 분포와 불일치하는 문제가 있다. On-policy distillation(OPD)은 학생이 직접 생성한 prefix에서 교사 분포를 맞추므로 이 문제를 줄이지만, 학습 초반의 약한 학생은 품질 낮은 prefix를 만들기 쉽다. 그러면 교사의 supervision이 유용하지 않은 상태에 걸리고, 학습이 불안정해진다. 이 논문은 “초기에는 교사의 도움을 받되, 완전히 off-policy로 벗어나지 않는” rollout 제어가 필요하다고 본다.

### 핵심 방법론
제안 방법 Trust-Region Behavior Blending(TRB)은 prefix마다 행동 정책 μ를 새로 정의한다. 목표는 μ가 교사 정책 πT에 최대한 가깝도록 하되, 학생 정책 πS와의 KL divergence가 ε 이하가 되도록 제한하는 것이다. 해는 πS와 πT의 기하 평균 형태인 μβ(a|h) ∝ πS(a|h)^(1-β) πT(a|h)^β 로 주어진다. β는 KL(μβ∥πS) ≤ ε를 만족하는 최대값이며, 단조성이 증명되어 이진 탐색으로 찾는다. 중요한 점은 distillation loss 자체는 기존 reverse KL OPD, 즉 KL(학생∥교사)을 그대로 유지하고, rollout을 생성하는 행동 정책만 warmup 동안 바꾼다는 것이다. ε는 초기 ε0에서 0까지 선형 감소해 warmup 이후에는 순수 학생 rollout으로 돌아간다.

### 주요 결과
Qwen3-1.7B-Base ← Qwen3-8B 설정에서 TRB는 평균 pass@1 33.2로 Vanilla OPD 32.3, Veto 32.6, SKD 32.7, Temperature warmup 32.8, SFT warmup 32.2, Fixed-ε blending 32.6보다 높았다. 세부적으로 MATH500 69.7, Olympiad 34.3, AMC 44.8, AIME24 10.2, AIME25 6.9를 기록했다. Qwen3-0.6B-Base ← Qwen3-4B 설정에서도 평균 44.4로 Vanilla OPD 44.0, SKD 44.2, Fixed-ε 43.8을 앞섰고, GSM8K 70.1, MATH500 53.6, Olympiad 22.3, AMC 31.6을 달성했다. 분석 결과 TRB prefix는 초기 단계에서 teacher entropy가 낮고, 동일 continuation 조건에서도 성공률이 더 높았다.

### 한계점 및 향후 연구
실험은 Qwen3-Base 계열의 두 수학 추론 증류 설정에 한정되어 있어 일반 도메인, 대화, 코딩, 장문 생성으로 바로 일반화된다고 보기 어렵다. 또한 warmup 중 교사 모델을 online decoding에 함께 사용해야 하므로 teacher weight와 KV cache가 추가되어 메모리와 wall-clock 비용이 증가한다. 향후 연구는 다른 도메인, 더 큰 teacher-student gap, adaptive ε schedule, 비용 절감형 teacher querying으로 확장될 수 있다.

### 실무 적용 가능성
TRB는 작은 LLM을 큰 수학 추론 모델에서 증류할 때 유용하다. 특히 초반 rollout 품질이 낮아 OPD가 불안정한 상황에서, 전체 학습을 off-policy로 만들지 않고 초기 데이터 분포만 개선할 수 있다. 다만 교사와 학생을 동시에 올릴 수 있는 GPU 메모리가 필요하므로, 산업 적용 시 warmup 구간 제한과 batching 최적화가 중요하다.

### 관련 논문
Agarwal et al. 2024의 On-policy distillation은 학생 생성 trajectory에서 교사 supervision을 주는 기본 틀을 제공한다. Gu et al. 2023의 MiniLLM은 LLM 증류에서 reverse KL의 유용성을 강조했다. Xu et al. 2025의 Speculative Knowledge Distillation은 교사 token injection으로 teacher-student gap을 줄이려는 비교 대상이다.

---
