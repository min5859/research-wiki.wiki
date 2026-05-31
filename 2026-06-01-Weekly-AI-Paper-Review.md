# Weekly AI Paper Review - 2026-06-01

> Auto-generated on 2026-06-01 04:01 UTC

---

## 1. ProRL: Effective Reinforcement Learning for Proactive Recommendation via Rectified Policy Gradient Estimation

- **arXiv**: [2605.28293](https://arxiv.org/abs/2605.28293)
- **PDF**: [Link](https://arxiv.org/pdf/2605.28293.pdf)
- **HuggingFace Upvotes**: 81

### 한줄 요약
ProRL은 능동 추천 경로 학습에서 표준 정책 그래디언트가 긴 경로만 선호하는 문제를 보정해, 사용자가 수용 가능한 중간 추천을 거쳐 목표 아이템 선호를 효과적으로 높이는 강화학습 프레임워크다.

### 연구 배경 및 동기
Proactive Recommendation System, 즉 능동 추천 시스템은 사용자의 기존 취향을 단순히 반영하는 것을 넘어 플랫폼이 원하는 목표 아이템으로 선호를 점진적으로 이동시키려 한다. 문제는 낯선 아이템을 바로 노출하면 수용 확률이 낮아진다는 점이다. 따라서 중간 아이템들로 구성된 경로를 통해 사용자의 관심을 유지하면서 목표 아이템으로 유도해야 한다. 기존 휴리스틱 방법은 국소 최적에 빠지기 쉽고, 대규모 언어 모델 기반 방법은 비용이 크며, 지도학습 방식은 과거 경로 모방에 갇힌다. 저자들은 이를 순차 의사결정 문제로 보고 강화학습을 적용하되, 표준 정책 그래디언트의 결함을 해결하려 한다.

### 핵심 방법론
ProRL의 핵심은 보정된 정책 그래디언트 추정이다. 첫째, Stepwise Reward Centering은 경로 보상이 단계별 보상의 합으로 분해되고 각 단계 보상의 평균이 양수라서 긴 경로가 자동으로 유리해지는 “길이 지름길”을 제거한다. 각 단계 보상에서 기대 보상을 빼 경로를 단순히 연장해도 기대 이득이 0이 되게 한다. 둘째, Position-Specific Advantage Estimation은 전체 경로 보상을 모든 단계에 동일하게 곱하지 않고, 각 위치 이후의 보상 합과 같은 위치의 평균 기준선을 사용한다. 이를 통해 현재 행동과 무관한 과거 보상의 잡음을 줄이고, 별도 critic 없이 분산을 낮춘다.

### 주요 결과
MovieLens-1M, Steam, Amazon-Book에서 SASRec 평가기를 사용해 실험했다. ProRL은 MovieLens-1M에서 CTR 0.8543, IoI 2.8504, IoR 728.18을 달성했고, Steam에서는 CTR 0.5625, IoI 1.1188, IoR 340.18, Amazon-Book에서는 CTR 0.8568, IoI 2.9812, IoR 1383.41로 모든 주요 지표에서 최고 성능을 보였다. Coherence도 보상에 직접 포함되지 않았지만 각각 0.8422, 0.8707, 0.6775로 가장 높았다. 절제 실험에서 SRC 제거 시 CTR은 높아질 수 있지만 IoI와 IoR이 크게 하락했고, PSAE 제거 시에도 성능이 감소했다. 그래디언트 분산은 ProRL이 REINFORCE 대비 약 5~6% 수준으로 가장 낮았다.

### 한계점 및 향후 연구
평가는 주로 학습된 사용자 시뮬레이터에 의존하므로 실제 온라인 사용자 반응과 차이가 있을 수 있다. 또한 목표 아이템으로 사용자를 유도하는 능동 추천은 플랫폼 목적과 사용자 효용이 충돌할 가능성이 있어 윤리적 정렬이 중요하다. 향후에는 실제 A/B 테스트, 장기 만족도, 조작적 추천 방지, 사용자 동의 기반 제어가 필요하다.

### 실무 적용 가능성
콘텐츠 플랫폼, 전자상거래, 게임, 음악·영상 서비스에서 신규 카탈로그나 전략 상품을 자연스럽게 노출하는 데 활용 가능하다. LLM 기반 계획보다 경량 Transformer와 강화학습을 사용하므로 대규모 서비스 배포에도 더 현실적이다.

### 관련 논문
IRN: Influential Recommender System은 지도학습 기반 능동 추천의 대표 방법이다. IPG는 반복적 선호 유도 휴리스틱을 제안했다. SASRec은 본 논문에서 사용자 수용 확률과 순위 변화를 평가하는 주요 순차 추천 모델로 사용된다.

---

## 2. Agent Explorative Policy Optimization for Multimodal Agentic Reasoning

- **arXiv**: [2605.28774](https://arxiv.org/abs/2605.28774)
- **PDF**: [Link](https://arxiv.org/pdf/2605.28774.pdf)
- **HuggingFace Upvotes**: 79

### 한줄 요약
AXPO는 멀티모달 에이전트 추론에서 “생각”은 잘하지만 “도구 사용”은 불안정한 문제를, 실패한 도구 호출 지점만 집중 재샘플링해 강화학습 신호를 복원하는 방법이다.

### 연구 배경 및 동기
최근 Vision-Language Model(VLM)은 긴 추론으로 수학·과학 문제를 잘 풀지만, 최신 정보 검색, 정밀 시각 인식, 복잡한 계산처럼 외부 도구가 필요한 문제에서는 내부 추론만으로 한계가 있다. 저자들은 모델의 기본 행동인 Thinking과 고분산 보조 행동인 Acting, 즉 도구 사용 사이의 불균형을 Thinking-Acting Gap으로 정의한다. 기존 Group Relative Policy Optimization(GRPO)에서는 도구 사용이 전체 롤아웃의 약 20~35%에 그치고, 도구를 쓴 하위 그룹은 약 40%가 전부 오답이 되어 도구 호출 토큰에 양의 학습 신호가 거의 전달되지 않는다.

### 핵심 방법론
Agent eXplorative Policy Optimization(AXPO)의 핵심은 tool-call resampling이다. 표준 GRPO 롤아웃 중 도구를 사용했지만 전부 틀린 하위 그룹을 찾고, 그중 정책 확률이 낮아 불확실성이 큰 thinking prefix를 선택한다. 이후 `<tool_call>` 직전까지의 생각 부분은 고정하고, 도구 호출과 이후 답변만 K=4개 재샘플링한다. 성공한 재샘플이 하나라도 나오면 원래 prefix에는 회복 보상을 주고, 재샘플된 continuation에는 prefix별 GRPO advantage를 적용한다. 직관적으로 전체 경로를 다시 뽑지 않고 실패 가능성이 큰 도구 호출 지점에 탐색 예산을 집중한다.

### 주요 결과
Qwen3-VL-Thinking 2B, 4B, 8B 모델을 대상으로 9개 멀티모달 벤치마크에서 평가했다. SFT + AXPO는 SFT + GRPO 대비 평균 Pass@1에서 각각 +1.1, +1.4, +1.8%p, Pass@4에서 +2.8, +2.3, +1.8%p 향상됐다. 8B AXPO는 Pass@4 75.8로 32B Base의 75.1을 넘어 4배 작은 모델로 더 높은 성능을 달성했다. 8B 기준 Perception 영역은 +2.9%p, Search는 +1.3%p, Reasoning은 +0.6%p 개선되어 도구 의존 과제에서 효과가 컸다. 학습 중 도구 사용률은 GRPO가 약 30%에 머문 반면 AXPO는 +28%p 상승했고, all-wrong rate는 GRPO보다 약 17%p 낮았다.

### 한계점 및 향후 연구
이 방법은 정답 검증이 가능한 outcome reward가 필요하므로, 주관적 답변이나 장기 상호작용 과제에는 바로 적용하기 어렵다. 또한 실험은 최대 8B 학습 모델에 한정되어 더 큰 모델이나 다양한 도구 환경에서의 확장성은 추가 검증이 필요하다. 도구 호출 실패 원인이 잘못된 prefix인지 잘못된 action인지 구분하는 더 정교한 credit assignment도 향후 과제다.

### 실무 적용 가능성
AXPO는 웹 검색, 코드 실행, 이미지 확대 같은 도구를 쓰는 멀티모달 에이전트 학습에 직접 활용 가능하다. 특히 의료 영상 보조 분석, 문서·도표 질의응답, 시각 검색, 데이터 분석 에이전트처럼 “언제 어떤 도구를 어떻게 호출할지”가 성능을 좌우하는 시스템에서 작은 모델의 효율을 높일 수 있다.

### 관련 논문
주요 관련 연구로는 GRPO를 제안한 DeepSeekMath, 멀티모달 도구 사용 강화학습인 PyVision-RL, 에이전트형 정책 최적화인 Agentic Reinforced Policy Optimization(ARPO)이 있다.

---
