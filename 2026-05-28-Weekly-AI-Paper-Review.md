# Weekly AI Paper Review - 2026-05-28

> Auto-generated on 2026-05-28 04:01 UTC

---

## 1. Rethinking Cross-Layer Information Routing in Diffusion Transformers

- **arXiv**: [2605.20708](https://arxiv.org/abs/2605.20708)
- **PDF**: [Link](https://arxiv.org/pdf/2605.20708.pdf)
- **HuggingFace Upvotes**: 100

### 한줄 요약
이 논문은 Diffusion Transformer의 고정 잔차 연결이 깊이에 따른 정보 희석을 유발한다고 분석하고, 이를 학습 가능하고 timestep 적응적인 Diffusion-Adaptive Routing으로 대체해 품질과 학습 속도를 크게 개선한다.

### 연구 배경 및 동기
Diffusion Transformer, 즉 DiT는 현대 이미지 생성 모델의 핵심 백본이 되었지만, 토큰화·어텐션·조건부 입력·학습 목적과 달리 층 간 정보를 누적하는 잔차 스트림은 기존 Transformer 구조를 거의 그대로 사용해 왔다. 저자들은 SiT-XL/2를 분석해 표준 잔차 연결에서 세 문제가 반복적으로 나타남을 보인다. 은닉 상태 크기는 1번 블록 약 15.5에서 28번 블록 약 1576까지 약 100배 증가하고, 역전파 그래디언트는 초반 블록 이후 10배 이상 감소하며, 인접 블록 출력의 코사인 유사도는 0.9 이상으로 높아 중복이 심하다. 이는 denoising timestep에 따라 필요한 정보가 달라지는 확산 모델에 고정 가중치 잔차 누적이 부적합하다는 문제의식으로 이어진다.

### 핵심 방법론
제안 방법인 Diffusion-Adaptive Routing, DAR은 기존의 “이전 상태 + 현재 블록 출력” 방식 대신, 과거 sublayer 출력 전체 또는 chunk 요약을 softmax 가중합으로 선택한다. 각 과거 출력은 key가 되고, 현재 층의 query는 정적 학습 벡터, timestep embedding을 더한 벡터, 또는 직전 출력에서 투영한 동적 query로 만들 수 있다. 이렇게 하면 모델이 현재 denoising 단계와 내용에 따라 어느 층의 표현을 강조할지 학습한다. 메모리 비용을 줄이기 위해 chunk size 4를 사용해 이전 chunk는 대표 출력으로 요약하고 현재 chunk 내부 출력은 유지한다.

### 주요 결과
ImageNet 256×256에서 DAR은 SiT-XL/2 기준 표준 SiT보다 우수했다. classifier-free guidance 없이 ODE 기준 Static c4는 FID 7.56으로 SiT ODE의 9.67보다 2.11 낮고, SDE 기준 Static c4는 FID 6.92를 달성했다. baseline 수렴 품질에 도달하는 데 필요한 반복 수는 8.75배 감소했다. guidance 사용 시 Dynamic c4 ODE는 FID 2.05로 SiT ODE 2.15보다 좋았다. REPA와 결합하면 100K iteration에서 FID가 9.89에서 7.09로, 200K에서 6.89에서 5.92로 개선되어 초기 학습 약 2배 가속을 보였다. timestep-aware routing ablation에서도 400K 기준 정적 무주입 FID 11.51보다 동적 8.10, 명시적 timestep 주입 7.97이 훨씬 좋았다.

### 한계점 및 향후 연구
실험의 중심은 ImageNet 256×256 및 SiT-XL/2이며, 대규모 text-to-image·text-to-video 사전학습에서의 검증은 아직 제한적이다. Qwen-Image DMD 후처리 실험은 가능성을 보였지만 정량 결과는 충분하지 않다. 또한 최적 chunk size가 깊이에 따라 달라질 수 있어, 수십억 파라미터급 MM-DiT, FLUX, HunyuanVideo 등에서 scaling law 검증이 필요하다.

### 실무 적용 가능성
DAR은 잔차 연결을 대체하는 drop-in 구조라 기존 DiT 계열 모델에 비교적 쉽게 적용 가능하다. 생성 품질 향상뿐 아니라 학습 iteration을 크게 줄일 수 있어 대규모 이미지·비디오 생성 모델의 학습 비용 절감에 유용하다. 특히 REPA, DMD 같은 목적 함수나 distillation 기법과 병렬적으로 결합될 수 있어, 고주파 디테일 보존과 빠른 후처리 학습에도 활용 가능성이 높다.

### 관련 논문
주요 관련 연구로는 DiT 구조를 제안한 “Scalable Diffusion Models with Transformers”, flow와 diffusion을 통합한 SiT, 표현 정렬로 학습을 가속하는 REPA가 있다. 또한 Attention Residuals는 DAR의 깊이 방향 softmax routing에 직접적인 영감을 준 선행 연구다.

---

## 2. Lens: Rethinking Training Efficiency for Foundational Text-to-Image Models

- **arXiv**: [2605.21573](https://arxiv.org/abs/2605.21573)
- **PDF**: [Link](https://arxiv.org/pdf/2605.21573.pdf)
- **HuggingFace Upvotes**: 97

### 한줄 요약
Lens는 3.8B 규모의 비교적 작은 텍스트-이미지 생성 모델이지만, 고밀도 캡션·혼합 해상도 학습·적절한 VAE와 언어 인코더 선택·RL 후학습을 결합해 대형 모델 수준 이상의 성능을 낮은 학습 비용으로 달성한 모델이다.

### 연구 배경 및 동기
최근 텍스트-이미지(Text-to-Image, T2I) 기반 모델은 고품질 이미지 생성과 복잡한 프롬프트 이해에서 빠르게 발전했지만, 학습 비용이 과도하게 커졌다. 예를 들어 Z-Image는 사전학습에 약 314K H800 GPU 시간이 필요하다. 본 논문은 모델 크기만 줄이는 것이 아니라, 한 배치가 담는 정보량과 수렴 속도를 함께 개선해야 학습 효율이 본질적으로 향상된다고 본다.

### 핵심 방법론
Lens는 3.8B 파라미터의 Latent Diffusion Transformer로, MMDiT 구조와 flow matching 목적함수를 사용한다. 이미지 토크나이저로는 생성 성능과 수렴이 우수한 FLUX.2 VAE를 선택했고, 텍스트 인코더로는 GPT-OSS를 사용해 4·12·18·24층 표현을 결합한다. 데이터 측면에서는 800M 이미지에 GPT-4.1로 평균 109단어의 상세 영어 캡션을 생성해 텍스트 정보 밀도를 높였다. 또한 512², 768², 1024² 기반 해상도와 9개 종횡비를 조합한 27개 버킷으로 학습해 다양한 구도와 해상도 일반화를 유도했다. 후학습에서는 Lens-RL-8K 프롬프트와 GPT-4.1-mini 보상, DiffusionNFT를 사용해 구조적 오류와 물리적 불일치를 줄였다.

### 주요 결과
Lens는 192K A100 GPU 시간만 사용해 Z-Image 대비 정규화 기준 약 19.3%의 학습 연산량으로 경쟁 성능을 달성했다. 1024² 이미지는 H100 한 장에서 20스텝 기준 3.15초, 4스텝 증류 모델 Lens-Turbo는 0.84초에 생성한다. GenEval 점수는 Lens 0.930, Lens-Turbo 0.914로 Qwen-Image 0.868, Z-Image 0.840, LongCat-Image 0.870을 넘는다. OneIG 전체 점수는 Lens 0.557로 오픈소스 중 최상위권이며, CVTG 평균은 Lens-Turbo 0.889, Lens 0.869로 텍스트 렌더링에서도 강하다. RL 데이터 전체를 쓸 때 GenEval은 0.930으로, 1/2 데이터 0.920, 1/4 데이터 0.916보다 높았다.

### 한계점 및 향후 연구
상세 캡션 생성, 보상 평가, reasoner 구성에 GPT-4.1, GPT-4.1-mini, GPT-5.5 같은 강한 외부 모델을 활용하므로 전체 파이프라인 비용과 재현성이 제한될 수 있다. 또한 논문은 주로 자동 벤치마크와 정성 예시에 의존해 실제 사용자 선호, 안전성, 편향, 저작권 데이터 이슈에 대한 검증은 더 필요하다.

### 실무 적용 가능성
Lens의 핵심 기여는 “작은 모델을 더 잘 학습시키는 방법”이다. 기업은 초대형 모델을 직접 학습하지 않고도 고품질 이미지 생성, 광고·포스터·UI 시안, 다국어 텍스트 포함 이미지 생성, 빠른 온디바이스 또는 서버 추론 최적화에 활용할 수 있다. 특히 dense captioning과 RL 프롬프트 다양화 전략은 자체 T2I 모델 학습 레시피로 실용성이 높다.

### 관련 논문
주요 비교 대상은 Z-Image, Qwen-Image, FLUX.2, SD3 계열이다. 방법론적으로는 Stable Diffusion 3의 MMDiT와 rectified flow, GenEval의 텍스트-이미지 정렬 평가, DiffusionNFT와 RubricRL 기반의 강화학습 후학습이 직접적으로 관련된다.

---
