# Weekly AI Paper Review - 2026-10-26

> Auto-generated on 2026-10-26 04:00 KST

---

## 1. EgoXperience: Learning World-Grounded Egocentric Representations from Human Experience

- **arXiv**: [2610.26625](https://arxiv.org/abs/2610.26625)
- **PDF**: [Link](https://arxiv.org/pdf/2610.26625.pdf)
- **HuggingFace Upvotes**: 189

### 한줄 요약
EgoXperience는 자동 주석 엔진(EgoX-Engine)으로 만든 50시간 데이터셋(EgoX-Data-6M)을 바탕으로, 단안(monocular) 1인칭 영상에서 카메라·깊이·손·물체를 하나의 미터 단위 월드 좌표계에 한 번의 순전파로 복원하는 EgoX 모델을 제안한다.

### 연구 배경 및 동기
기존 방법은 카메라, 장면, 손, 물체 중 일부만 복원한다. 그래서 여러 방법의 출력을 합치려면 스케일과 좌표계가 맞지 않는 문제가 생긴다. 통합 학습에는 네 요소가 정렬된 대규모 주석이 필요하다. 하지만 기존 데이터셋은 모션캡처나 다중 카메라 장비에 의존해 다양한 환경으로 확장하기 어렵다.

### 핵심 방법론
- **EgoX-Engine**: 스테레오 깊이로 미터 스케일 기하를 얻고, SLAM(동시적 위치추정·지도작성)으로 카메라 궤적을 구한다. 사전 스캔한 물체 메시에 FoundationPose 추적을 적용하고, 관측 깊이와의 일치 여부로 검증한다. 검증을 통과한 결과를 SLAM 포즈로 세션 좌표계에 정렬한다. 손은 삼각측량한 키포인트로 MANO 모델을 피팅한다.
- **EgoX 모델**: DINOv3 특징 위에 카메라·손·물체 토큰을 두고 24블록 트랜스포머로 처리한다. 첫 프레임 카메라 좌표계를 월드 좌표계로 쓰고, ScaleHead가 시퀀스 단위의 양의 스케일 값 하나를 예측해 미터 단위로 맞춘다.
- **결합 지도(coupled supervision)**: 손과 물체의 예측을 예측된 카메라로 월드 좌표에 옮긴 뒤 정답과 비교한다. 이 손실이 카메라 변환을 통해 역전파되므로 카메라·손·물체 추정이 서로 일관되게 학습된다.
- 일부 주석만 있는 공개 데이터도 있는 라벨만 사용해 함께 학습한다.

### 주요 결과
HOT3D, EgoX-Bench, H2O, HOI4D 네 벤치마크에서 평가했다.
- **손**: 모든 벤치마크에서 PA-, WA-, W-MPJPE가 최저다. HOT3D의 W-MPJPE는 38.89mm(HaWoR 56.30mm)다. EgoX-Bench에서는 113.24mm로, 차선인 WiLoR+SLAM(328.81mm)보다 크게 낮다.
- **물체 6DoF**: AUC-S50이 HOT3D 73.71, EgoX-Bench 76.59다. 최강 베이스라인인 GigaPose+MegaPose(59.80)는 CAD 모델과 프레임별 마스크를 추가로 받는다.
- **깊이**: EgoX-Bench의 AbsRel은 0.0460(VGGT-Ω 0.0806), δ1.25는 97.37이다.
- **카메라**: HOI4D에서 nATE 0.0066으로 1위다. HOT3D와 EgoX-Bench에서는 VGGT-Ω가 더 낫고, H2O에서는 DA3 Nested가 더 낫다.
- **속도**: 150프레임 추론에 14.6초(약 10 FPS)가 걸린다.
- **절제 실험**: DepthHead를 제거하면 W-MPJPE가 67.53mm로 악화되고, ScaleHead를 제거하면 정답 스케일을 주고도 성능이 떨어진다.

### 한계점 및 향후 연구
- 강체 물체만 다루며 물체 메시는 예측하지 못한다.
- 첫 프레임 물체 마스크가 필요하다.
- 카메라 정확도는 일부 벤치마크에서 VGGT-Ω에 뒤진다.
- 데이터 수집이 특정 장비(HOMIE Gen2)에 의존한다.
- 향후에는 물체 메시 예측과 다중 시점 입력을 탐구할 계획이다.

### 실무 적용 가능성
로봇 모방학습용 인간 시연 데이터 구축, AR/VR 손·물체 추적, 동작 분석 등에 쓸 수 있다. 주석 엔진을 재사용하면 대규모 학습 데이터도 만들 수 있다. 단일 모델로 약 10 FPS를 내므로 여러 모듈을 이어 붙이는 파이프라인보다 배포가 간단하다.

### 관련 논문
- VGGT-Ω: 카메라·기하 복원의 비교 기준
- HaWoR: 월드 좌표계 손 동작 복원 기준
- FoundationPose: 물체 6DoF 추적 기준이며, 데이터 주석에도 사용

---

## 2. Right Screen, Wrong Transition: World Models as Verifiers for GUI Agents

- **arXiv**: [2610.11942](https://arxiv.org/abs/2610.11942)
- **PDF**: [Link](https://arxiv.org/pdf/2610.11942.pdf)
- **HuggingFace Upvotes**: 186

### 초록 (원문)

A login screen that appears after a tap on Sign in is expected; the same screen after a tap on View order is an attack. For GUI agents, safety is therefore a property of the transition rather than of the screen, and a monitor that inspects only screens can be defeated by reusing a legitimate one. Judging a transition requires an expectation of what should have followed the action. Existing GUI world models provide one, but they output it as text, code, or images, so checking it against the observed screen requires a second model to judge the two. We argue that a world model meant for verification should instead predict in the space in which observations are encoded, and present LGWM, a decoder-free, action-conditioned world model that predicts the representation of the next screen directly, trained without semantic annotation on 1.85M real GUI transitions. Verification reduces to a vector comparison, and the same signal reveals whether a mismatch is harmful. We evaluate on RSWT-BENCH, a diagnostic where each credential screen appears under both a legitimate and a hijacked transition, so detectors that see only the screen are at chance by construction. The training-free score reaches 0.987 AUC at 17 ms per decision, on par with the strongest closed-source VLMs and about ten AUC points above generative GUI world models at over three orders of magnitude lower latency. The residual direction reaches 0.953 AUC at separating harmful from benign violations, where prompted VLMs are near chance. Further analyses show that the prediction is a usable future state rather than an anomaly score. World models have mostly served as simulators or planners; our results point to a third role, verification, for which predicting in representation space is the natural design.

> *분석 생성에 실패하여 원문 초록을 표시합니다.*

---
