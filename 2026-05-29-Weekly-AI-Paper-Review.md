# Weekly AI Paper Review - 2026-05-29

> Auto-generated on 2026-05-29 04:01 UTC

---

## 1. Gamma-World: Generative Multi-Agent World Modeling Beyond Two Players

- **arXiv**: [2605.28816](https://arxiv.org/abs/2605.28816)
- **PDF**: [Link](https://arxiv.org/pdf/2605.28816.pdf)
- **HuggingFace Upvotes**: 154

### 한줄 요약
Gamma-World는 여러 에이전트가 동시에 행동하는 공유 환경에서, 순서에 의존하지 않는 에이전트 표현과 효율적 상호작용 구조로 2명 이상까지 확장 가능한 실시간 생성형 월드 모델이다.

### 연구 배경 및 동기
기존 비디오 월드 모델은 대부분 단일 에이전트의 행동에 따른 미래 관측을 생성하는 데 집중했다. 그러나 게임, 로봇 협업, 체화 인공지능 환경에서는 여러 플레이어 또는 로봇이 같은 세계 안에서 동시에 행동하므로, 시간적 일관성뿐 아니라 에이전트 관점 간 일관성도 필요하다. Solaris 같은 기존 멀티플레이어 모델은 두 명 환경에서는 효과적이지만, 에이전트 간 dense attention 비용이 에이전트 수의 제곱으로 증가하고, 학습된 슬롯 ID가 에이전트 순서에 의존한다는 한계가 있다.

### 핵심 방법론
Gamma-World의 핵심은 두 가지다. 첫째, Simplex Rotary Agent Encoding은 3D Rotary Position Embedding(RoPE)에 에이전트 축을 추가하고, 에이전트를 정규 단체(simplex)의 꼭짓점으로 배치한다. 이렇게 하면 각 에이전트는 구분 가능한 위상을 가지면서도 모든 에이전트 쌍의 거리가 같아 순열 대칭성이 유지된다. 둘째, Sparse Hub Attention은 에이전트 간 직접 all-to-all attention을 제거하고, 학습 가능한 hub token을 통해 agent → hub → agent 방식으로 정보를 교환한다. 이로써 cross-agent attention 비용을 에이전트 수에 대해 제곱이 아닌 선형으로 줄인다. 또한 양방향 diffusion teacher를 block-causal student로 증류하고 KV cache를 사용해 24 FPS 실시간 롤아웃을 지원한다.

### 주요 결과
Minecraft 기반 멀티에이전트 평가에서 Gamma-World는 Solaris보다 전반적으로 우수했다. Memory Grounding에서 FVD 184.1, FID 24.8을 기록해 Solaris의 FVD 333.8, FID 51.7보다 크게 개선했다. Movement에서는 FVD 191.5, FID 21.2로 Solaris의 311.1, 36.3을 앞섰고, Consistency에서도 FVD 280.0, FID 46.9로 Solaris의 443.1, 94.8보다 좋았다. 아키텍처 ablation에서 full model은 평균 FVD 223.4, LPIPS 0.269, PSNR 27.7, SSIM 0.836을 달성했다. hub token 수 실험에서는 K=8에서 FVD 223.4, K=128에서 FVD 220.5로 hub 용량 증가가 품질을 소폭 개선했다. 2명으로 학습한 모델이 추가 학습 없이 4명 롤아웃으로 확장되는 점도 핵심 결과다.

### 한계점 및 향후 연구
평가는 주로 Minecraft 게임 환경과 일부 양팔 로봇 예시에 집중되어 있어, 더 복잡하고 이질적인 장기 상호작용 환경에서 검증이 필요하다. simplex pool은 고정된 rotary agent band 안에서만 확장되므로 매우 많은 에이전트에는 더 큰 band나 계층적 그룹화가 필요할 수 있다. 또한 명시적 3D 기하나 물리 제약을 강제하지 않아 긴 롤아웃에서는 누적 불일치가 발생할 수 있다.

### 실무 적용 가능성
이 연구는 멀티플레이어 게임 시뮬레이터, 로봇 협업 데이터 생성, 다중 에이전트 훈련 환경, 실시간 인터랙티브 콘텐츠 생성에 활용 가능하다. 특히 dense attention보다 확장성이 좋아 여러 사용자나 로봇이 동시에 개입하는 시뮬레이션 시스템에 적합하다.

### 관련 논문
주요 비교 대상은 멀티플레이어 Minecraft 월드 모델인 Solaris이다. 방법론적으로는 Diffusion Forcing과 Self-Forcing의 causal video diffusion 및 rollout distillation 아이디어를 계승한다. 기반 모델 측면에서는 DiT(Scalable Diffusion Models with Transformers)와 RoFormer의 RoPE가 핵심 배경이다.

---

## 2. LocateAnything: Fast and High-Quality Vision-Language Grounding with Parallel Box Decoding

- **arXiv**: [2605.27365](https://arxiv.org/abs/2605.27365)
- **PDF**: [Link](https://arxiv.org/pdf/2605.27365.pdf)
- **HuggingFace Upvotes**: 113

### 한줄 요약
LocateAnything은 바운딩 박스를 토큰 단위가 아니라 하나의 기하학적 원자 단위로 병렬 디코딩해, 비전-언어 모델의 시각적 위치 지정 속도와 정확도를 동시에 개선한 프레임워크이다.

### 연구 배경 및 동기
기존 비전-언어 모델(Vision-Language Model, VLM)은 객체 탐지와 시각적 그라운딩을 좌표 토큰 생성 문제로 다루며, `x1, y1, x2, y2`를 순차적으로 예측한다. 이 방식은 박스 내부 좌표들이 강하게 결합되어 있다는 기하 구조를 무시하고, 추론 시 토큰별 자동회귀 생성 때문에 지연이 커진다. 특히 로봇, 그래픽 사용자 인터페이스(GUI) 조작, 실시간 에이전트처럼 빠르고 정밀한 위치 지정이 필요한 환경에서 병목이 된다.

### 핵심 방법론
핵심은 Parallel Box Decoding(PBD)이다. 좌표를 1차원 토큰열로 직렬화하지 않고, 하나의 박스 또는 포인트를 고정 길이 블록으로 구성해 한 번에 예측한다. 모델은 Moon-ViT 시각 인코더와 Qwen2.5 언어 디코더 기반이며, 출력은 Semantic, Box, Negative, End 블록으로 구조화된다. 학습 시에는 일반 Next-Token Prediction(NTP) 손실과 블록 단위 Multi-Token Prediction(MTP) 손실을 함께 사용한다. 블록 간에는 인과적 attention을 유지하고, 블록 내부 좌표들은 양방향 attention으로 함께 보게 하여 박스 내부 일관성을 높인다. 추론은 Fast, Slow, Hybrid 세 모드를 제공하며, Hybrid는 병렬 예측이 형식 오류나 공간 모호성을 보이면 해당 블록만 NTP로 재디코딩한다.

### 주요 결과
LocateAnything-Data는 1,200만 이미지, 1억 3,800만 질의, 7억 8,500만 바운딩 박스를 포함한다. 기본 Hybrid 모드에서 COCO/LVIS 기준 처리량은 12.7 BPS로, Qwen3-VL의 1.1 BPS보다 10배 이상, Rex-Omni의 5.0 BPS보다 2.5배 빠르다. LVIS 평균 F1은 Rex-Omni 대비 +3.8%, COCO는 +1.8% 향상된다. VisDrone 평균 F1은 39.9, Dense200은 58.7을 기록했다. GUI 그라운딩 ScreenSpot-Pro 평균은 60.3, 문서 레이아웃에서는 DocLayNet 76.8, M6Doc 70.1, OCR TotalText 43.3 평균 F1을 달성했다. 절제 실험에서도 PBD Fast는 16.9 BPS와 49.6 F1로 SDLM-B6의 5.5 BPS, 46.1 F1을 크게 앞선다.

### 한계점 및 향후 연구
저자들은 현재 모델이 주로 지도 미세조정(Supervised Fine-Tuning)에 의존한다고 밝힌다. 강화학습을 통해 블록 디코딩 정책을 최적화하고, Hybrid 모드의 fallback 빈도를 줄이며, 조밀하거나 long-tail 객체 환경에서 최악 지연을 낮추는 것이 향후 과제다. 또한 대규모 합성·검증 데이터 품질에 대한 의존성도 실무 적용 시 검토가 필요하다.

### 실무 적용 가능성
실시간 객체 탐지, 문서 분석, OCR 위치 검출, GUI 자동화, 로봇 조작, embodied agent에 직접 활용 가능하다. 특히 많은 객체를 한 번에 찾아야 하는 재고 관리, 드론 영상 분석, UI 에이전트 클릭 위치 결정처럼 속도와 좌표 정밀도가 모두 중요한 작업에 적합하다.

### 관련 논문
Rex-Omni는 VLM 기반 통합 탐지·그라운딩의 주요 비교 대상이다. Grounding DINO는 open-set 탐지 기준선으로 사용된다. Block Diffusion과 SDLM은 구조 비인지적 블록 병렬 디코딩 방식으로 비교되어, PBD의 박스 정렬 설계 효과를 부각한다.

---
