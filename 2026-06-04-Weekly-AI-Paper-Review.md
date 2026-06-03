# Weekly AI Paper Review - 2026-06-04

> Auto-generated on 2026-06-04 04:01 UTC

---

## 1. On the Scaling of PEFT: Towards Million Personal Models of Trillion Parameters

- **arXiv**: [2606.02437](https://arxiv.org/abs/2606.02437)
- **PDF**: [Link](https://arxiv.org/pdf/2606.02437.pdf)
- **HuggingFace Upvotes**: 135

### 한줄 요약
이 논문은 PEFT, 특히 LoRA를 단순한 저비용 미세조정 기법이 아니라, 초대형 공유 기반 모델 위에 수백만 개의 지속적 개인 모델을 만들기 위한 작고 관리 가능한 적응 상태로 재해석한다.

### 연구 배경 및 동기
기존 대형 언어 모델은 코딩, 도구 사용, 장문 추론을 수행할 수 있지만, 한 사용자의 선호·습관·반복 경험을 장기적으로 반영하는 “개인 모델”은 아직 충분히 구현되지 못했다. 긴 문맥, 검색 증강 생성, 사용자 프로필은 도움을 주지만, 행동을 지속적으로 바꾸는 학습된 상태를 제공하지는 않는다. 저자들은 PEFT가 전체 기억을 대체하지는 않지만, 선호, 기술, 도구 사용 습관 같은 개인화된 행동 상태의 일부를 저장하는 실용적 단위가 될 수 있다고 주장한다.

### 핵심 방법론
논문은 PEFT 확장을 세 축으로 정리한다. Scale Up은 더 강한 공유 기반 모델이 작은 LoRA 업데이트의 효과를 키운다는 주장이다. 특히 1.04조 파라미터 Mixture-of-Experts 모델에서 GRPO 방식의 강화학습 LoRA를 적용하고, 학습·추론 불일치와 라우팅 문제를 분석한다. Scale Down은 LoRA rank를 줄이면서도 안정적으로 학습 가능한 영역을 찾는다. Qwen3-8B PPO 실험에서 rank 16~32가 실용적 기본값이고, rank 1~4는 가능성은 있지만 seed 안정성이 낮은 연구 영역으로 나타난다. 이를 보완하기 위해 작은 singular vector 방향을 쓰는 OLoRA-tail 초기화를 제안한다. Scale Out은 많은 개인 adapter가 공존할 때 다수결, 사용자 시뮬레이션, adapter 메모리 용량이 집단 성능으로 이어질 수 있음을 보인다.

### 주요 결과
대형 prior와 작은 LoRA 업데이트의 효과가 두드러진다. DS-Distill-Qwen-1.5B 전체 RL은 AIME24 8.33%, MATH500 25.00%였고, DS-Distill-Qwen-32B LoRA rank 8은 각각 20.61%, 33.02%를 달성했다. 1.04T MoE 모델에서는 LoRA RL이 전체 파라미터 RL 대비 약 10% compute·communication 비용으로 안정적 보상 및 성공률 개선을 보였다. Rank sweep에서는 rank 16~32가 평균 성능과 안정성의 균형이 가장 좋았고, 고rank는 비용 대비 추가 이득이 작았다. OLoRA-tail은 수학 벤치마크 평균 정확도 58.3%로 표준 LoRA 56.3%를 앞섰으며, rank 1 Qwen3-30B-A3B에서 35.5%±1.6%로 LoRA 24.0%보다 11.5%p 높았다. 다양한 LoRA 모델 다수결은 AIME24 정확도를 k=1의 0.3644에서 k=198의 0.4867로 높였다.

### 한계점 및 향후 연구
PEFT adapter는 “사용자 전체”나 원시 기억 저장소가 아니다. 사실, 문서, 에피소드는 여전히 외부 메모리와 검색 시스템이 담당해야 한다. 또한 초대형 MoE에서는 라우팅, sparse attention, checkpoint 변환, serving runtime이 adapter 의미를 바꿀 수 있어 인프라 일관성이 핵심 한계다. Rank 1~4 adapter도 최고 성능은 가능하지만 평균 안정성은 아직 부족해 초기화, KL 제어, hyperparameter 전이 법칙이 더 필요하다.

### 실무 적용 가능성
이 접근은 개인 비서, 도메인별 에이전트, 장기 사용자 시뮬레이터, 기업별 도구 사용 정책 학습에 적합하다. 하나의 강력한 기반 모델을 공유하고 사용자별 LoRA adapter만 저장·교체·롤백하면, 비용을 억제하면서 지속적 개인화를 제공할 수 있다. 다수 adapter의 다양성을 활용한 voting이나 routing은 추론 성능 향상에도 활용 가능하다.

### 관련 논문
LoRA(Hu et al., 2021)는 저rank adapter 기반 PEFT의 출발점이다. DeepSeek-R1-Zero(DeepSeek-AI, 2025)는 강화학습이 잠재 reasoning 능력을 끌어낼 수 있음을 보였다. Biderman et al.(2024)은 LoRA가 전체 미세조정보다 망각이 적다는 점을 분석해 개인 모델 관점의 근거를 제공한다.

---

## 2. Domino: Decoupling Causal Modeling from Autoregressive Drafting in Speculative Decoding

- **arXiv**: [2605.29707](https://arxiv.org/abs/2605.29707)
- **PDF**: [Link](https://arxiv.org/pdf/2605.29707.pdf)
- **HuggingFace Upvotes**: 132

### 한줄 요약
Domino는 병렬 초안 생성의 낮은 비용을 유지하면서 가벼운 인과 보정 헤드로 초안 토큰 간 의존성을 복원해 LLM 추론을 크게 가속하는 speculative decoding 기법이다.

### 연구 배경 및 동기
Speculative decoding은 작은 초안 모델이 여러 토큰을 먼저 제안하고 목표 모델이 한 번에 검증해 대형 언어 모델 추론을 빠르게 한다. 그러나 기존 방식은 품질과 비용의 균형이 어렵다. EAGLE 계열처럼 자기회귀적 초안 생성은 앞선 초안 토큰을 조건으로 하므로 acceptance length가 길지만, 토큰 수만큼 순차 forward와 LM head 계산이 필요하다. 반대로 DFlash 같은 병렬 초안 생성은 한 번에 블록을 만들지만 블록 내부 인과 의존성이 약해 초안 품질이 떨어진다. Domino는 이 둘을 분리해 “인과 모델링은 하되, 비싼 자기회귀 실행은 피하자”는 문제의식에서 출발한다.

### 핵심 방법론
Domino는 DFlash 기반 병렬 draft backbone이 16토큰 블록의 기본 logits를 한 번에 만든 뒤, Domino head가 이를 보정한다. Domino head는 Gated Recurrent Unit, 즉 GRU 기반 causal encoder로 이전 초안 토큰 임베딩을 요약하고, hidden dimension 1024의 인과 상태를 만든다. 이후 base hidden state와 causal state를 결합해 저랭크 보정 head가 vocabulary logits에 residual correction을 더한다. 저랭크 차원은 256이며, hidden space가 아니라 logit space에서 보정해 full LM head 재계산을 피한다. 학습에서는 teacher forcing으로 정답 prefix를 causal encoder에 넣고, base-anchored curriculum을 사용해 초반에는 base logits를 강하게 학습시키고 점차 최종 logits 중심으로 전환한다.

### 주요 결과
Qwen3-8B, Transformers backend, greedy decoding에서 Domino는 평균 speedup 5.49배와 평균 acceptance length 7.17을 달성해 DFlash의 4.66배, 6.06보다 높다. Qwen3-4B에서도 평균 5.47배, acceptance length 7.08을 기록했다. GSM8K에서는 Qwen3-8B 기준 7.92배, MATH-500에서는 7.38배, HumanEval에서는 5.89배 속도 향상을 보였다. sampling decoding에서도 Qwen3-8B 평균 speedup이 DFlash 3.96배에서 Domino 4.46배로 증가했다. SGLang serving에서는 최대 5.8배 수준의 throughput speedup을 보고했다. Ablation에서 Domino head 제거 시 평균 acceptance length는 3.49, speedup은 2.84배였지만, 적용 시 4.19와 3.31배로 개선됐다.

### 한계점 및 향후 연구
저자들은 이 연구가 학습 비용 절감이 아니라 추론 가속에 집중한다고 밝힌다. 구현은 주로 SGLang에 맞춰져 있어 vLLM 등 다른 serving framework와의 호환성은 추가 검증이 필요하다. 또한 실제 속도 향상은 GPU 메모리 대역폭, 커널 효율, 하드웨어 병렬성에 따라 달라질 수 있어 플랫폼별 최적화가 필요하다.

### 실무 적용 가능성
Domino는 챗봇, 코드 생성, 수학 추론처럼 긴 출력을 생성하는 LLM 서비스에서 latency와 throughput을 동시에 개선하는 데 유용하다. 특히 목표 모델의 출력 분포를 유지하는 speculative decoding 구조이므로, 품질 저하 없이 대형 모델 serving 비용을 줄이는 배포 전략으로 활용 가능하다.

### 관련 논문
Leviathan et al.의 speculative decoding 원 논문, Li et al.의 EAGLE-3, Chen et al.의 DFlash가 핵심 비교 대상이다. Medusa와 FR-Spec도 병렬 head 및 vocabulary-efficient decoding 관점에서 관련성이 높다.

---
