# Weekly AI Paper Review - 2026-03-06

> Auto-generated on 2026-03-06 08:02 UTC

---

## 1. Helios: Real Real-Time Long Video Generation Model

- **arXiv**: [2603.04379](https://arxiv.org/abs/2603.04379)
- **PDF**: [Link](https://arxiv.org/pdf/2603.04379.pdf)
- **HuggingFace Upvotes**: 104

### 한줄 요약
14B 규모의 비디오 생성 모델 Helios가 단일 H100 GPU에서 19.5 FPS의 실시간 속도로 분 단위 길이의 고품질 장기 비디오를 생성하며, 기존 1.3B 모델보다 빠르면서도 품질은 우수한 성과를 달성했다.

### 연구 배경 및 동기
현재 주류 비디오 생성 모델은 5~10초 짧은 클립 생성에도 수십 분이 소요되며, 실시간 무한 비디오 생성은 미해결 과제로 남아있다. 기존 실시간 장기 비디오 생성 방법들은 대부분 1.3B 소규모 모델에 의존하여 복잡한 모션 표현과 고주파 디테일 보존에 한계가 있다. Krea-RealTime-14B가 모델 규모를 키웠지만 H100에서 6.7 FPS에 그치며, Self-Forcing 등 기존 안티-드리프팅 기법은 학습 비용이 크고 학습 시 롤아웃 길이에 강하게 의존하는 문제가 있다.

### 핵심 방법론
Helios는 세 가지 핵심 모듈로 구성된다.

**(1) Unified History Injection (무한 생성):** Representation Control로 히스토리 컨텍스트의 표현 방식에 따라 T2V(Text-to-Video), I2V(Image-to-Video), V2V(Video-to-Video)를 단일 아키텍처에서 자동 전환한다. Guidance Attention은 히스토리 컨텍스트가 노이즈 컨텍스트의 디노이징을 안내하되, 역방향 간섭은 차단하는 헤드별 증폭 토큰을 도입했다.

**(2) Easy Anti-Drifting (고품질 생성):** 드리프팅의 세 가지 유형—위치 이동, 색상 이동, 복원 이동—을 정의하고 각각에 대해 Relative RoPE(상대적 위치 인코딩), First-Frame Anchor(첫 프레임 고정), Frame-Aware Corrupt(프레임별 손상 시뮬레이션)로 대응한다. Self-Forcing이나 Error-Bank 없이도 분 단위 비디오의 드리프팅을 억제한다.

**(3) Deep Compression Flow (실시간 생성):** Multi-Term Memory Patchification으로 히스토리 토큰을 약 8배 압축하고, Pyramid Unified Predictor Corrector로 노이즈 토큰을 약 2.29배 줄인다. 저해상도→고해상도 다단계 플로우 매칭으로 연산량을 이미지 확산 모델 수준까지 낮추며, Adversarial Hierarchical Distillation(적대적 계층적 증류)으로 샘플링 스텝을 50에서 3으로 감소시킨다.

### 주요 결과
- **속도:** 단일 H100에서 384×640 해상도 기준 **19.5 FPS** 달성, 동일 규모 Wan 2.1 14B 대비 **약 52배** 빠름
- **81프레임 단기 비디오:** 종합 점수 6.00으로 모든 증류 모델을 능가하고, 대부분의 기본 모델과 동등한 성능
- **장기 비디오(1440프레임):** 종합 점수 6.94(처리량 점수 포함 시), Reward Forcing(6.88) 등 기존 최고 방법을 상회
- **드리프팅 내성:** Aesthetic, Semantic, Naturalness 드리프팅 지표에서 일관되게 낮은 드리프팅 관측
- **사용자 평가:** 장·단기 비디오 모두에서 기존 방법 대비 선호도 우위 확인 (200명 응답)
- **학습 효율:** 14B 모델을 병렬화나 샤딩 없이 단일 GPU에서 학습 가능

### 한계점 및 향후 연구
- 해상도가 384×640으로 제한되어 고해상도(1080p 이상) 생성에는 추가 연구 필요
- 학습 데이터가 10초 미만 클립 0.8M개로, 더 다양하고 긴 데이터로의 확장 여지 존재
- HeliosBench 벤치마크의 자동 평가 지표가 인간 선호도와 약한 상관관계를 보이는 한계 인정
- GAN 기반 적대적 후훈련의 학습 안정성 문제(하이퍼파라미터 민감도)가 잠재적 한계
- 오디오 동기화, 3D 일관성 등 멀티모달 확장은 다루지 않음

### 실무 적용 가능성
- **게임 엔진:** 실시간 FPS로 동적 컷신이나 배경 비디오 생성 가능
- **인터랙티브 콘텐츠:** Interactive Interpolation 기능으로 프롬프트를 실시간 변경하며 영상 편집 가능
- **영상 제작:** T2V/I2V/V2V 통합 아키텍처로 스토리보드 기반 장면 생성 워크플로우에 즉시 적용 가능
- **단일 GPU 운용:** H100 1장으로 실시간 추론이 가능해 인프라 비용을 대폭 절감하며, 중소 규모 스튜디오도 도입 가능

### 관련 논문
1. **Wan 2.1 (Wang et al.)** - Helios의 기반 모델로 사용된 14B 양방향 비디오 생성 모델
2. **Self-Forcing (Chen et al.)** - 인과적 어텐션과 train-as-infer 롤아웃 기반의 장기 비디오 안티-드리프팅 접근법으로, Helios가 이를 대체하는 방법을 제안
3. **CausVid (Yin et al.)** - 인과적 마스킹과 DMD(Distribution Matching Distillation) 기반 실시간 비디오 생성의 선행 연구

─────────────────────────────────────────────────
📊 bkit Feature Usage
─────────────────────────────────────────────────
✅ Used: None (직접 논문 분석 및 한국어 리포트 작성 수행)
⏭️ Not Used: PDCA Skill (논문 분석 리포트 작성 요청으로 PDCA 사이클 불필요), Agents (코드 품질 분석 대상 아님)
💡 Recommended: /pdca status (현재 research-wiki 프로젝트 진행 상황 확인)
─────────────────────────────────────────────────

---

## 2. MobilityBench: A Benchmark for Evaluating Route-Planning Agents in Real-World Mobility Scenarios

- **arXiv**: [2602.22638](https://arxiv.org/abs/2602.22638)
- **PDF**: [Link](https://arxiv.org/pdf/2602.22638.pdf)
- **HuggingFace Upvotes**: 104

### 한줄 요약
LLM 기반 경로 계획 에이전트를 실제 모빌리티 시나리오에서 체계적으로 평가하기 위한 대규모 벤치마크 MobilityBench를 제안하며, 현재 모델들이 기본 경로 계획은 잘 수행하나 선호도 제약 조건이 있는 계획에서는 크게 부족함을 밝혔다.

### 연구 배경 및 동기
LLM 기반 도구 활용 에이전트가 경로 계획 분야에서 주목받고 있으나, 기존 벤치마크(TravelPlanner, TravelBench 등)는 고수준 여행 일정 생성에 초점을 맞추어 실제 일상 모빌리티의 복잡성을 반영하지 못한다. 특히 라이브 지도 API의 비결정성으로 인한 재현성 문제, 다양한 난이도의 시나리오 커버리지 부족, 그리고 종합적이고 신뢰할 수 있는 평가 프로토콜의 부재가 핵심 과제였다.

### 핵심 방법론
MobilityBench는 Amap(고덕지도)의 대규모 익명화 실사용자 쿼리로 구축되었으며, 세 가지 핵심 설계를 포함한다. **(1) 결정론적 API 리플레이 샌드박스**: 실시간 API 응답을 사전 캐싱하여 동일 입력에 항상 동일 출력을 보장, 재현성 확보. **(2) 11개 태스크 시나리오 분류체계**: POI 검색, 날씨 조회 등 기본 정보 검색부터 선호도 제약 경로 계획까지 4개 상위 카테고리로 구성. **(3) 다차원 평가 프로토콜**: 지시 이해(Intent Detection, Information Extraction), 계획(Task Decomposition), 도구 사용(Tool Selection, Schema Compliance), 의사결정(Delivery Rate, Final Pass Rate), 효율성(토큰 사용량) 등 5개 차원으로 세분화 평가.

### 주요 결과
10만 에피소드 중 7,098개를 샘플링하여 12개 LLM을 ReAct와 Plan-and-Execute 두 프레임워크로 평가했다. **최고 FPR(Final Pass Rate)은 ReAct 프레임워크에서 Gemini-3-Pro-Preview의 69.09%**, Plan-and-Execute에서는 Claude-Opus-4.5의 65.77%였다. 오픈소스 모델 중 Qwen3-235B-A22B가 DR 85.95%, FPR 66.69%로 경쟁력을 보였다. ReAct는 Plan-and-Execute 대비 FPR이 높으나 입력 토큰이 평균 35.38% 더 많이 소모되었다. Thinking 모드 활성화 시 Qwen3-30B-A3B에서 FPR이 5.98%p 향상되었으나 추론 비용이 크게 증가했다. **선호도 제약 경로 계획은 모든 모델에서 가장 낮은 성능**을 기록했다.

### 한계점 및 향후 연구
단일 턴 쿼리만 지원하며 사용자 대화형 명확화(clarification)가 불가하다. API 리플레이 샌드박스는 재현성을 보장하나 실시간 동적 환경 변화 대응 능력은 평가하지 못한다. 또한 ReAct, Plan-and-Execute 두 프레임워크만 평가했으며, LATS나 Tree-of-Thought 등 고급 프레임워크는 미포함이다.

### 실무 적용 가능성
지도 서비스 기업이 LLM 에이전트의 경로 계획 품질을 표준화된 방식으로 측정하고 개선하는 데 직접 활용 가능하다. 결정론적 샌드박스 설계는 CI/CD 파이프라인에 통합하여 에이전트 회귀 테스트에 적용할 수 있으며, 다차원 평가 지표는 병목 지점 진단에 유용하다.

### 관련 논문
- **TravelPlanner** (Xie et al., 2024): 다일 여행 일정 구성 벤치마크로, 환경·상식·하드 제약 평가
- **TravelBench** (Cheng et al., 2025): 다중 턴 대화 기반 여행 계획 벤치마크
- **ToolBench** (Qin et al., 2023): 16,000개 이상 실제 API를 활용한 대규모 도구 사용 벤치마크

─────────────────────────────────────────────────
📊 bkit Feature Usage
─────────────────────────────────────────────────
✅ Used: None (직접 논문 분석 리포트 작성 태스크)
⏭️ Not Used: PDCA skills (논문 분석은 PDCA 워크플로우 외 단발성 태스크), Agents (분석 에이전트 불필요)
💡 Recommended: 파이프라인 관련 작업 시 /pdca status로 현재 상태 확인
─────────────────────────────────────────────────

---
