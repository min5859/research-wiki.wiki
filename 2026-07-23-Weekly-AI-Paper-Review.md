# Weekly AI Paper Review - 2026-07-23

> Auto-generated on 2026-07-23 00:34 UTC

---

## 1. Harness Handbook: Making Evolving Agent Harnesses Readable,Navigable, and Editable

- **arXiv**: [2607.13285](https://arxiv.org/abs/2607.13285)
- **PDF**: [Link](https://arxiv.org/pdf/2607.13285.pdf)
- **HuggingFace Upvotes**: 209

### 한줄 요약
Harness Handbook는 에이전트 하네스의 “행동”과 실제 구현 위치를 연결하는 계층적 문서 표현으로, 코딩 에이전트가 수정해야 할 코드 위치를 더 정확하고 적은 토큰으로 찾게 한다.

### 연구 배경 및 동기
현대 인공지능 에이전트의 성능은 기초 모델뿐 아니라 프롬프트 구성, 상태 관리, 도구 호출, 실행 흐름을 담당하는 하네스에 크게 의존한다. 그러나 실제 하네스는 여러 파일, 함수, 실행 단계, 공유 상태에 걸쳐 행동이 분산되어 있어 “무엇을 바꾸고 싶은지”라는 자연어 요청을 “어디를 수정해야 하는지”로 매핑하기 어렵다. 저자들은 이를 행동 지역화, 즉 특정 행동을 구현하는 모든 코드 위치를 찾는 문제로 정의하고, 하네스 진화의 핵심 병목으로 본다.

### 핵심 방법론
제안 방법은 Harness Handbook와 Behavior-Guided Progressive Disclosure, 즉 행동 유도 점진 공개로 구성된다. Handbook는 L1 시스템 개요, L2 컴포넌트 개요, L3 구현 단위 상세의 3단계 문서 트리와, 단계 간 공유 상태를 추적하는 상태 레지스터 뷰로 이루어진다. 구축 과정은 정적 프로그램 분석으로 함수, 파일, 호출 그래프, 외부 경계, 소스 위치를 추출한 뒤, 대규모 언어 모델을 이용해 이를 실행 단계 중심으로 조직한다. 이후 BGPD는 요청과 관련된 실행 단계부터 찾고, 공유 상태와 호출 관계를 따라 후보 구현 위치를 확장한 뒤, 현재 저장소에서 실제 소스 위치를 재검증한다.

### 주요 결과
실험은 두 오픈소스 하네스인 Terminus-2와 Codex에서 각각 30개 수정 요청으로 수행됐다. Handbook-Assisted 방식은 전체 계획 승률을 Codex에서 28.3%에서 38.3%로, Terminus-2에서 26.7%에서 45.6%로 높였다. 동시에 평균 플래너 토큰 사용량은 Codex에서 0.102M에서 0.089M으로 12.7%, Terminus-2에서 0.058M에서 0.053M으로 8.6% 감소했다. 참조 계획 대비 위치 예측에서도 모든 24개 Recall, Precision, F1 비교가 개선됐으며, F1 향상 폭은 5.0~18.8점이었다. 완전 실패율을 뜻하는 Wrong도 최대 25.9점 감소했다.

### 한계점 및 향후 연구
평가는 계획 품질과 위치 찾기에 초점을 두며, 실제 코드 수정 후 장기 유지보수 효과나 대규모 프로덕션 환경의 운영 비용은 충분히 검증되지 않았다. 또한 Handbook 생성과 갱신 과정 일부가 대규모 언어 모델 판단에 의존하므로, 잘못된 행동 분류나 오래된 문서가 성능을 떨어뜨릴 수 있다. 저자들은 향후 Handbook을 행동 메모리로 활용해 지역화, 계획, 실행, 재동기화를 자동 순환하는 자기 진화 하네스로 확장하려 한다.

### 실무 적용 가능성
복잡한 코딩 에이전트, 사내 자동화 에이전트, 도구 호출 기반 업무 에이전트의 유지보수에 유용하다. 특히 신규 기능 추가, 숨은 실행 경로 수정, 여러 모듈에 걸친 정책 변경, 회귀 영향 분석, 온보딩 문서화에 적용 가능하다.

### 관련 논문
주요 관련 연구로는 하네스를 실행 가능한 상태 기반 소프트웨어 계층으로 본 **Code as Agent Harness**, 에이전트 소프트웨어 개발 플랫폼 **OpenHands**, 저장소 탐색 능력을 평가한 **SWE-Explore**가 있다.

---

## 2. LongStraw: Long-Context RL Beyond 2M Tokens under a Fixed GPU Budget

- **arXiv**: [2607.14952](https://arxiv.org/abs/2607.14952)
- **PDF**: [Link](https://arxiv.org/pdf/2607.14952.pdf)
- **HuggingFace Upvotes**: 188

### 한줄 요약
LongStraw는 긴 프롬프트를 미분 그래프로 보존하지 않고 “resident state”로만 남긴 뒤 응답 구간만 재실행해, 고정 GPU 예산에서 200만 토큰 이상 문맥의 강화학습 후처리를 가능하게 한 시스템이다.

### 연구 배경 및 동기
최근 추론 시스템은 백만 토큰급 문맥을 지원하지만, 강화학습 후처리(Reinforcement Learning post-training)는 보통 256K 이하 문맥에 머문다. 특히 에이전트는 관찰, 도구 출력, 문서, 이전 결정이 누적되어 긴 이력이 필요하다. 그러나 GRPO(Group Relative Policy Optimization)는 하나의 긴 프롬프트에 대해 여러 응답을 채점하고 역전파해야 하므로, 전체 프롬프트 활성값을 보존하면 GPU 메모리가 병목이 된다.

### 핵심 방법론
LongStraw의 핵심은 프롬프트를 `no_grad`로 한 번 처리하고, 이후 응답 토큰 계산에 필요한 모델 고유 상태만 저장하는 것이다. 이를 resident state라 부르며, Qwen에서는 GDN(Gated DeltaNet) recurrent state와 context-parallel KV page를, GLM에서는 CPU resident MLA(Multi-head Latent Attention)/DSA(Dynamic Sparse Attention) page와 IndexShare 메타데이터를 저장한다. 학습 시에는 old/reference policy 채점은 그래프 없이 수행하고, current policy 응답 하나만 autograd로 재구성해 역전파한다. 그룹 내 응답은 직렬 replay하므로 메모리는 그룹 크기 G가 아니라 “가장 큰 응답 그래프 하나”에 주로 좌우된다.

### 주요 결과
Qwen3.6-27B는 8개 H20 GPU에서 정확 attention 기반 response-only GRPO를 2,097,152 positions에서 G=2와 G=8 모두 완료했다. G=2는 5,198.780초, peak 97.503GB였고, G=8은 6,785.225초, peak 97.711GB로 그룹을 4배 늘려도 peak 메모리는 0.208GB만 증가했다. 또한 4,456,448 positions에서 하나의 resident prefix로 G=8 optimizer cycle 8회를 수행해 총 64회 replay를 83.894GB/rank에서 완료했다. GLM-5.2는 32개 H20 GPU에서 2M 실행을 78개 layer 전체와 두 번의 backward pass까지 완료했다.

### 한계점 및 향후 연구
논문은 명확히 “response-only execution”을 주장하며, 전체 시퀀스 gradient equivalence를 증명하지 않는다. Qwen CP8에서는 dQ는 all-reduce되지만 K/V adapter gradient의 replica equivalence가 완전히 검증되지 않았다. GLM의 과거 2M 실행은 CP-local sparse selection을 사용했고, 최신 global DSA 구현은 아직 2M에서 재실행되지 않았다. 또한 합성 토큰과 통제된 reward를 사용했으므로 실제 장기 에이전트 성능 향상 검증이 필요하다.

### 실무 적용 가능성
장문 문서 기반 에이전트, 코드베이스 탐색 에이전트, 장기 대화형 업무 자동화처럼 이력이 수백만 토큰까지 커지는 RL fine-tuning에 유용하다. 특히 GPU 수를 늘리지 않고 긴 문맥 후처리를 시도할 수 있어, 비용 제약이 큰 산업 환경에서 prefix reuse와 refresh 정책을 결합한 학습 파이프라인으로 활용 가능하다.

### 관련 논문
주요 비교 축은 GRPO의 기반인 DeepSeekMath/Shao et al. 2024, 장문 추론 KV 관리를 제시한 vLLM/Kwon et al. 2023, 메모리 효율 attention의 기반인 FlashAttention/Dao et al. 2022이다. 또한 Ring Attention, DeepSpeed-Ulysses, OOMB와도 긴 문맥 학습 시스템 관점에서 연결된다.

---
