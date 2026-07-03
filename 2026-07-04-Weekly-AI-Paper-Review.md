# Weekly AI Paper Review - 2026-07-04

> Auto-generated on 2026-07-04 04:01 UTC

---

## 1. Scaling the Horizon, Not the Parameters: Reaching Trillion-Parameter Performance with a 35B Agent

- **arXiv**: [2606.30616](https://arxiv.org/abs/2606.30616)
- **PDF**: [Link](https://arxiv.org/pdf/2606.30616.pdf)
- **HuggingFace Upvotes**: 84

### 한줄 요약
Agents-A1은 모델 크기를 키우기보다 장기 상호작용 궤적과 전문 교사 증류를 확장해 35B 규모로 일부 1조 파라미터급 에이전트 성능에 도달한 모델이다.

### 연구 배경 및 동기
기존 대형 언어 모델 기반 에이전트는 검색, 도구 사용, 검증, 코드 실행처럼 긴 단계가 필요한 실제 업무에서 초반 오류가 누적되고 도메인별 행동 양식이 충돌하는 문제가 있다. 파라미터 확장은 효과적이지만 재현 비용이 높다. 이 논문은 “파라미터 확장” 대신 “작업 지평 확장”을 통해 긴 궤적을 학습 가능한 감독 신호로 만들고자 한다.

### 핵심 방법론
제안 모델 Agents-A1은 Qwen3.5-35B-A3B 기반 35B Mixture-of-Experts 모델이다. 핵심은 세 단계 학습이다. 먼저 검색, 과학 추론, 코딩, 기계학습 엔지니어링, 도구 호출, 지시 따르기 등 약 10만 개 장기 궤적으로 전체 도메인 지도 미세조정(Supervised Fine-Tuning)을 수행한다. 평균 궤적 길이는 45K 토큰이다. 둘째, 검색·과학·지시·도구 호출별 전문 교사 모델을 SFT 또는 GRPO 강화학습으로 훈련한다. 셋째, 도메인 라우팅 기반 온폴리시 증류(On-Policy Distillation)를 적용한다. 특히 Salient Vocabulary Alignment는 교사 모델의 상위 k개 중요 토큰 분포에 학생 모델을 맞춰, 단일 샘플 토큰만 모방할 때 생기는 불안정을 줄인다.

### 주요 결과
Agents-A1은 같은 35B급 기준에서 대부분 벤치마크 최고 성능을 보였다. BrowseComp 75.5, SEAL-0 56.4, GAIA 96.0, SciCode 44.3, MLE-Bench-Lite 43.9, IFBench 80.6을 기록했다. 과학 영역에서는 HiPhO 46.4, FrontierScience-Olympiad 79.0, FrontierScience-Research 40.0으로 Kimi-K2.6, DeepSeek-V4-Pro, GPT-5.5 등 1T급 모델 일부를 앞섰다. 다만 MLE-Bench-Lite에서는 GPT-5.5의 72.7보다 낮아 장시간 엔지니어링 최적화는 여전히 대형 모델이 강했다.

### 한계점 및 향후 연구
전문 교사보다 통합 학생 모델이 항상 우수하지는 않다. 도메인별 추론 패턴이 달라 단일 정책으로 합치는 과정에서 성능 절충이 발생한다. 또한 장시간 기계학습 엔지니어링처럼 목표 유지, 실험 기억, 반복 방지가 중요한 작업에서는 1T급 모델과 격차가 크다. 향후에는 더 안정적인 장기 메모리, 실험 관리, 교사 간 충돌 완화가 필요하다.

### 실무 적용 가능성
복잡한 웹 조사, 과학 문헌 기반 분석, 코드 실행형 데이터 분석, 자동 모델 튜닝, 도구 호출형 업무 자동화에 활용 가능하다. 특히 제한된 모델 크기로 고성능 에이전트를 배포해야 하는 기업 환경에서 비용 대비 효율이 높다.

### 관련 논문
주요 비교·참조 대상은 MLE-Bench, GAIA, BrowseComp, HLE, FrontierScience, SEAL-0이다. 방법론적으로는 GRPO 강화학습, MLEvolve식 실행 기반 해 탐색, Nemotron-RL 지시 따르기 데이터와 관련이 깊다.

---

## 2. BlockPilot: Instance-Adaptive Policy Learning for Diffusion-based Speculative Decoding

- **arXiv**: [2606.31315](https://arxiv.org/abs/2606.31315)
- **PDF**: [Link](https://arxiv.org/pdf/2606.31315.pdf)
- **HuggingFace Upvotes**: 71

### 한줄 요약
BlockPilot은 확산 기반 speculative decoding에서 입력별로 최적 블록 크기를 예측해, 고정 블록 크기보다 더 높은 수용 길이와 추론 속도 향상을 달성하는 경량 정책 학습 방법이다.

### 연구 배경 및 동기
대형 언어 모델은 자동회귀 방식으로 토큰을 하나씩 생성하기 때문에 긴 응답에서 지연이 크다. Speculative decoding은 작은 draft model이 여러 후보 토큰을 만들고 target model이 검증해 무손실 가속을 제공한다. 최근 DFlash 같은 확산 언어 모델 기반 방식은 블록 단위로 여러 토큰을 병렬 생성해 성능을 높였지만, 추론 시 모든 입력에 동일한 블록 크기를 사용한다. 저자들은 입력마다 예측 가능성과 문맥 제약이 달라 최적 블록 크기 역시 달라진다는 점을 문제로 제기한다.

### 핵심 방법론
BlockPilot은 블록 크기 선택을 작은 분류 문제로 바꾼다. 먼저 학습 블록 크기 B 주변의 후보 집합, 예를 들어 {B-k, …, B+k}에서 각 입력의 평균 수용 길이 τ가 가장 큰 블록 크기를 오프라인으로 찾는다. 이후 target LLM의 prefilling 단계가 끝난 뒤 마지막 토큰의 예측 확률 분포를 입력 표현으로 사용한다. 이 분포는 전체 문맥을 반영하므로 이후 생성의 안정성과 불확실성을 담고 있다고 본다. 두 층 다층 퍼셉트론이 이 분포를 받아 입력별 블록 크기를 한 번만 예측하고, 이후 speculative decoding 전체에서 해당 크기를 고정해 사용한다.

### 주요 결과
Qwen3-4B에서 temperature 1 기준 BlockPilot은 평균 수용 길이 5.92, 속도 향상 4.20배를 달성했다. 이는 DFlash(16)의 5.35, 3.80배보다 높다. temperature 0에서도 Qwen3-4B는 4.17배, Qwen3-8B는 4.66배를 기록했다. Qwen3-8B temperature 1에서는 3.94배로 DFlash(16)의 3.55배를 앞섰다. Llama-3.1-8B-Instruct와 Qwen3-Coder-30B-A3B에서도 각각 temperature 1 기준 2.40배, 3.95배를 보여 다양한 모델과 수학, 코드, 대화 벤치마크에서 일관된 개선을 보였다.

### 한계점 및 향후 연구
가장 큰 한계는 지도 데이터 구성 비용이다. 예를 들어 32B 모델에서 블록 크기 하나를 평가하는 데 약 5초가 걸리고, k=2이면 샘플당 5개 후보를 실행해야 하므로 약 25초가 필요하다. 이는 오프라인 비용이지만 대규모 모델에서는 부담이다. 향후에는 휴리스틱 탐색, 후보 가지치기, 조기 종료, proxy metric, coarse-to-fine 탐색 등이 필요하다.

### 실무 적용 가능성
BlockPilot은 target model, draft model, 검증 절차를 바꾸지 않는 plug-and-play 구조라 기존 DFlash류 추론 시스템에 쉽게 붙일 수 있다. 품질 분포를 유지하면서 latency를 줄여 챗봇, 코드 생성, 수학 추론, 대규모 API 서빙에서 GPU 비용과 응답 시간을 낮추는 데 유용하다.

### 관련 논문
Leviathan et al.의 speculative decoding, DFlash: Block Diffusion for Flash Speculative Decoding, EAGLE-3: Scaling up Inference Acceleration이 핵심 비교 대상이다.

---
