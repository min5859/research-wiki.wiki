# Weekly AI Paper Review - 2026-11-22

> Auto-generated on 2026-11-22 04:01 KST

---

## 1. Tideway: Phase-Aware Tiered Memory Management for MoE Inference on Consumer Devices

- **arXiv**: [2611.14848](https://arxiv.org/abs/2611.14848)
- **PDF**: [Link](https://arxiv.org/pdf/2611.14848.pdf)
- **HuggingFace Upvotes**: 67

### 한줄 요약
Tideway는 GPU VRAM과 호스트 RAM을 하나의 통합 메모리 풀로 관리하고, prefill/decode 단계별로 메모리 배치를 바꾸며 CUDA Graph 실행을 유지해 소비자 PC에서 대형 MoE(Mixture-of-Experts) 추론을 가속하는 시스템입니다.

### 연구 배경 및 동기
로컬 LLM 에이전트 수요가 늘고 있지만 일반 PC는 RAM이 16~64GiB 수준이라 155GiB급 MoE 모델(DeepSeek-V4-Flash)이 VRAM, RAM, SSD로 나뉘어 저장됩니다. 기존 시스템(FreeToken, llama.cpp, FlashMoE, SSD-LLaMA)은 각 계층을 독립 캐시로 취급합니다. 그 결과 prefill의 순환 스캔 중 재사용 가능한 expert가 밀려나 SSD 트래픽이 prefill expert 트래픽의 86~99%에 이릅니다. 또 expert 미스 처리 때문에 CUDA Graph를 포기하고 eager 실행으로 돌아가 CPU 오버헤드가 커집니다.

### 핵심 방법론
1. **통합 메모리 풀**: Residency Table로 VRAM과 RAM의 expert 위치를 통합 관리하고, 계층 간 중복 복사본을 제거해 유효 용량을 늘립니다.
2. **단계 인지 레이아웃**: prefill에서는 VRAM에 더블 버퍼를 두고, RAM의 재사용 expert를 앵커로 고정하며 작은 스트리밍 윈도우만 순환시킵니다. decode에서는 앵커를 해제하고 VRAM을 고정 주소 expert 슬롯으로 되돌립니다.
3. **복제본 인지 교체**: RAM의 중복 복사본은 나중에 회수하고, VRAM에서 쫓겨나는 expert는 PCIe를 통해 RAM으로 되돌려 SSD 재로딩을 피합니다.
4. **실행 엔진**: prefill에서는 레이어별 가중치 전송과 연산을 겹칩니다. decode에서는 레이어를 3개의 piecewise CUDA Graph로 분할하고, 그 사이에서 호스트가 페이징을 처리합니다.

### 주요 결과
RTX 5090(32GB)과 RAM 16~128GiB 환경에서 모델 3종을 평가했고, 가장 빠른 baseline 대비 결과는 다음과 같습니다.
- 고정 형태 270개 설정에서 end-to-end 평균 1.97배(최대 3.18배) 향상
- TTFT 평균 2.40배(최대 9.04배) 향상
- TPOT(디코드 처리량) 평균 1.61배 향상
- 에이전트 trace(TraceLab) 최대 3.14배 향상

Ablation 결과(end-to-end 누적): 메모리 관리자 1.23배, 비동기 전달 1.68배, decode graph 2.28배.

### 한계점 및 향후 연구
- KV 캐시가 expert 슬롯과 메모리를 두고 경쟁합니다. 컨텍스트가 길어지면 expert를 둘 공간이 줄어듭니다.
- 동시 요청과 다중 세션 처리는 다루지 않았습니다.
- SSD-LLaMA와 FlashMoE는 오픈소스가 아니어서 직접 재구현해 비교했습니다. 이 비교의 공정성은 한계로 남습니다.
- 향후에는 KV 블록 통합 관리, speculative decoding 결합, GPU 공유 시스템과의 통합이 과제입니다.

### 실무 적용 가능성
고가의 대용량 RAM 없이도 프런티어급 MoE 모델로 코딩 에이전트를 로컬에서 돌릴 수 있습니다. 이 방식은 프라이버시와 API 비용 측면에서 유리합니다. SSD를 읽기 전용으로만 쓰기 때문에 SSD 수명 부담도 적습니다. 코드는 GitHub에 공개되어 있어 바로 시험해 볼 수 있습니다.

### 관련 논문
- FreeToken (Yang et al., 2026): RAM에 전체 expert가 있다고 가정하는 엣지용 MoE 서빙
- FlashMoE (Kim et al., 2026): ML 기반 캐시 교체로 SSD I/O를 줄이는 방식
- SSD-LLaMA (Liang et al., 2026): 압축과 비동기 전송으로 SSD 기반 추론을 하는 방식

---

## 2. Weight-Space Programming Doesn't Need Transformers

- **arXiv**: [2611.22055](https://arxiv.org/abs/2611.22055)
- **PDF**: [Link](https://arxiv.org/pdf/2611.22055.pdf)
- **HuggingFace Upvotes**: 59

### 한줄 요약
LLM이 경사하강법 없이 가중치를 직접 작성하는 가중치 공간 프로그래밍(WSP, Weight-Space Programming)에서는 Transformer가 필요하지 않습니다. 희소 사실 테이블 기반 연상 기억 모델이 더 작고, 더 정확하고, 더 빠릅니다.

### 연구 배경 및 동기
Transformer는 경사하강법으로 잘 학습되고 GPU에서 빠르게 돌아가서 표준이 되었습니다. WSP에서는 LLM이 가중치를 손으로 직접 쓰기 때문에 이 두 이유가 모두 사라집니다. 그래서 저자들은 WSP에서도 Transformer를 유지해야 하는지 묻습니다. 실험은 ARC(AI2 Reasoning Challenge) 객관식 과학 문제 3,530개를 사용했고, 작성자 LLM에게는 라벨이 있는 예시 10개와 샌드박스만 주었습니다.

### 핵심 방법론
- 구조를 자유롭게 설계하게 하자 세 LLM(Claude Opus 5.5, GPT-6.1 Sol, GPT-6 Astra) 모두 같은 설계에 수렴했습니다. 평문 사실 문장을 희소 테이블의 행으로 컴파일하고, 고정된 절차로 질문·선택지와 행을 매칭해 최고 점수 선택지를 고릅니다. 어텐션, MLP, 밀집 임베딩은 쓰지 않았습니다.
- 이 구조가 선택된 이유로 두 가지 성질을 듭니다.
  - 추적 가능성: 모든 예측이 특정 행으로 거슬러 올라갑니다.
  - 국소 편집: 한 행을 바꿔도 그 행에 의존하는 답만 바뀝니다.
- 이 구조는 연상 기억 관점으로 설명됩니다. Transformer는 밀집 키와 소프트 어텐션을 쓰기 때문에 간섭이 생깁니다. 반면 희소 테이블은 키가 거의 겹치지 않고 hard top-k 선택을 합니다.
- 속도 개선을 위해 연상 기억 기반 모델을 제안합니다. 질문의 상위 16개 개념에서 만든 120개 쌍을 해시 주소 \(h=(ap+b) \bmod H\)로 바로 읽습니다. 따라서 사실 수와 무관하게 질문당 비용이 일정합니다.

### 주요 결과
- 같은 작성자가 쓴 Transformer와 비교한 ARC 테스트 정확도입니다.

  | 모델 | 정확도 |
  |---|---|
  | 작성한 2층 Transformer | 36.1% |
  | LLM 설계 모델(5세대) | 54.4% |
  | 제안 모델(5세대) | 52.4% |

- 가장 정확했던 공개 아키텍처(Qwen3-1.7B, 48.7%)보다 LLM 설계 모델이 파라미터 약 1,800배, 제안 모델이 약 680배 적습니다.
- 무작위 초기화에서 경사하강법으로 학습하면 거의 무작위 수준(최대 약 33%)에 머뭅니다.
- 속도는 RTX 3090에서 3,530문항을 18ms에 처리합니다. 같은 크기의 Transformer보다 최대 17배 빠릅니다. 반면 기존 LLM 설계 모델은 대부분 더 느렸고, 중앙값 기준 9.4배 느렸습니다.
- 행 하나를 제거하면 평균 0.5~1.8개 답만 바뀝니다. 작성된 Transformer는 4.8개에서 1,350개까지 바뀝니다.
- 작성된 Transformer는 자기 텍스트에 대한 BM25 검색보다 평균 8.0%p 낮았습니다.
- 사전학습 모델은 여전히 훨씬 정확합니다. 파인튜닝한 Qwen3.5-0.8B는 82.1%입니다.

### 한계점 및 향후 연구
- 사실 회상만 가능하고 다단계 추론이나 긴 답 생성은 하지 못합니다. ARC-Challenge는 약 38%에 머뭅니다.
- MMLU는 무작위 수준(약 25%)이고, CIFAR-10 원시 픽셀은 21~28%에 그칩니다.
- 개념 수가 약 15,000~32,000개(희소 행 목록 사용 시 약 10만 개)를 넘으면 속도 이점이 사라집니다.
- 속도는 GPU 한 종류에서만 측정했습니다. 또한 LLM이 검색 방식에 익숙해서 이 구조를 골랐을 가능성을 완전히 배제하지 못했습니다.
- 향후에는 계산 능력을 가중치에 쓰는 방법, 작성된 모델로 경사하강법을 초기화하는 방법, 룩업에 맞는 하드웨어, 단어 순서를 추가해 텍스트를 생성하는 방법을 제시합니다.

### 실무 적용 가능성
- 라벨이 부족한 도메인에서 쓸 수 있습니다. 작성된 네트워크로 초기화한 뒤 라벨 100개로 학습하면 AG News 정확도가 84.7%로, 무작위 초기화의 63.6%보다 높습니다.
- 지식을 한 줄씩 수정하고 추적할 수 있어 감사나 편집이 필요한 소형 지식 모델에 적합합니다.
- 룩업 중심 하드웨어(CAM, FPGA)와 결합할 가능성이 있습니다.
- 다만 범용 성능은 사전학습 LLM에 크게 못 미칩니다.

### 관련 논문
- Takehi 외(2026), "Sparks of weight-space programming": LLM이 가중치를 직접 읽고 쓰는 WSP 개념의 기반입니다.
- Zhong 외(2025), "Understanding transformer from the perspective of associative memory": Transformer를 연상 기억으로 해석한 연구입니다.
- Cheng 외(2026), Engram "Conditional memory via scalable lookup": 사전학습된 임베딩 테이블을 해시 룩업하는 방식으로, 본 논문과 대비됩니다.

---
