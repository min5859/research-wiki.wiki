# Weekly AI Paper Review - 2026-06-28

> Auto-generated on 2026-06-28 04:01 UTC

---

## 1. Wan-Streamer v0.1: End-to-end Real-time Interactive Foundation Models

- **arXiv**: [2606.25041](https://arxiv.org/abs/2606.25041)
- **PDF**: [Link](https://arxiv.org/pdf/2606.25041.pdf)
- **HuggingFace Upvotes**: 87

### 한줄 요약
Wan-Streamer v0.1은 언어·음성·영상을 하나의 Transformer 안에서 양방향 스트리밍으로 처리해 약 550ms 총 지연으로 실시간 시청각 상호작용을 구현한 엔드투엔드 기반 모델이다.

### 연구 배경 및 동기
기존 실시간 대화형 에이전트는 음성 활동 감지, 자동 음성 인식, 대형 언어 모델, 음성 합성, 아바타 렌더링을 단계적으로 연결하는 경우가 많다. 이 구조는 모듈 경계마다 대기 시간이 생기고, 인식 오류와 음성-영상 동기화 오류가 누적된다. 또한 사용자가 말하는 중에도 에이전트가 듣는 표정이나 시선 반응을 보여야 하고, 에이전트가 말하는 중에도 사용자의 끼어들기를 감지해야 하는 완전 양방향 상호작용에는 한계가 있다.

### 핵심 방법론
Wan-Streamer는 텍스트, 오디오, 비디오를 입력과 출력 모두에서 토큰 또는 잠재 표현으로 바꾸고, 이를 하나의 인과적 시퀀스로 엮어 단일 Transformer가 처리한다. 핵심은 block-causal attention으로, 과거와 현재 사용 가능한 스트림 단위만 보면서 점진적으로 응답을 생성한다. 오디오와 비디오는 인과적 변분 오토인코더로 잠재공간에 압축되고, 출력 잠재값은 조건부 flow matching으로 생성된다. 학습은 독립 과제 사전학습, 엔드투엔드 상호작용 학습, 저지연 증류의 3단계로 진행된다. 추론 시에는 thinker-performer 구조를 사용해 thinker가 인코딩·상태 갱신·디코딩을 맡고, performer가 다음 오디오-비디오 잠재값 생성을 병렬 수행한다.

### 주요 결과
모델은 25 FPS에서 160ms 단위 스트리밍을 지원하며, 모델 내부 신호-응답 지연은 약 200ms다. 350ms 양방향 네트워크 지연을 포함하면 총 상호작용 지연은 약 550ms로 보고된다. 비교 대상인 Doubao Realtime Voice는 전체 약 1초, Hume EVI 3은 웹 벤치마크 0.9~1.4초, Gemini Live API는 1.2~3.6초 수준으로 제시된다. Moshi는 실용 모델 지연 약 200ms를 보이지만 음성 중심이며, Wan-Streamer는 동기화된 시각 에이전트 출력까지 포함한다는 점이 다르다.

### 한계점 및 향후 연구
현재 v0.1 결과는 192p 출력 해상도에서 검증된 개념증명에 가깝다. 고해상도 영상, 장시간 상호작용 안정성, 대규모 사용자 환경에서의 비용과 처리량은 추가 검증이 필요하다. 또한 자연스러움 평가는 정성적 설명이 많고, 사용자 연구나 표준화된 지각 품질 지표가 부족하다.

### 실무 적용 가능성
실시간 디지털 휴먼, 고객 상담 아바타, 라이브 방송 보조자, 원격 교육 튜터, 인터랙티브 엔터테인먼트, 로봇 인터페이스에 활용 가능하다. 특히 별도 ASR·TTS·렌더링 파이프라인을 줄여 지연과 동기화 문제를 완화할 수 있다는 점이 산업적으로 중요하다.

### 관련 논문
Moshi는 완전 양방향 음성 대화 모델의 대표 사례다. VASA-1은 실시간 오디오 기반 talking face 생성과 관련된다. Body of Her는 엔드투엔드 휴머노이드 에이전트 방향의 선행 연구로, Wan-Streamer와 가장 가까운 통합형 시청각 상호작용 연구다.

---

## 2. Grouped Query Experts: Mixture-of-Experts on GQA Self-Attention

- **arXiv**: [2606.20945](https://arxiv.org/abs/2606.20945)
- **PDF**: [Link](https://arxiv.org/pdf/2606.20945.pdf)
- **HuggingFace Upvotes**: 75

### 한줄 요약
Grouped Query Experts(GQE)는 Grouped-Query Attention(GQA)의 키-값 캐시는 그대로 유지하면서, 토큰별로 일부 쿼리 헤드 전문가만 선택해 긴 문맥에서 품질 손실 없이 attention 계산을 줄이는 방법이다.

### 연구 배경 및 동기
Transformer의 self-attention은 토큰 간 상호작용이 시퀀스 길이에 대해 제곱으로 증가해 긴 문맥에서 큰 병목이 된다. 기존 GQA는 키-값(KV) 헤드를 공유해 캐시 메모리와 대역폭을 줄이지만, 모든 쿼리 헤드는 여전히 매 토큰마다 활성화된다. 저자들은 모든 토큰이 동일한 attention 헤드를 필요로 하지 않는다는 점에 착안해, Mixture-of-Experts(MoE)의 조건부 계산을 MLP가 아닌 attention 쿼리 헤드에 적용한다.

### 핵심 방법론
GQE는 각 GQA 그룹 안에 여러 쿼리 헤드 전문가를 두고, 라우터가 토큰마다 그룹별 상위 k개 전문가를 선택한다. 키와 값 헤드는 기존 GQA처럼 dense하게 유지되므로 KV-cache 구조는 바뀌지 않는다. 주요 설정은 16개 쿼리 헤드와 8개 KV 헤드에서 k=1을 사용해, 각 그룹에서 1개씩 총 8개 쿼리 전문가를 선택한다. 여기에 항상 켜지는 shared head 1개를 더해 실제 쿼리 attention 계산은 16개 중 9개, 즉 약 56%만 수행한다. 또한 선택된 전문가 출력의 재정규화 가중합 슬롯을 추가해 라우터가 언어모델 손실로부터 학습 신호를 받도록 한다.

### 주요 결과
250M 파라미터 규모 모델을 FineWeb-Edu 30B 토큰으로 학습했다. GQA baseline은 HellaSwag 41.31, ARC-Easy 61.36, PIQA 64.90, 평균 55.86을 기록했다. 최종 GQE는 HellaSwag 41.01, ARC-Easy 62.41, PIQA 64.69, 평균 56.04로 baseline과 사실상 동등하거나 약간 높은 성능을 보였다. 반면 재정규화 슬롯이 없는 weighted concat은 평균 55.18, hard concat only는 55.43으로 낮았다. 속도 측면에서는 prefill 기준 2k 문맥에서 1.15배, 4k 이상 긴 문맥에서 약 1.67-1.80배 속도 향상을 보였다.

### 한계점 및 향후 연구
실험은 250M 규모와 단일 30B 토큰 예산에 한정되어 있어, 더 큰 모델과 여러 랜덤 시드에서 재현성이 필요하다. 또한 성능 향상이라기보다 baseline과 동등한 품질을 유지한 계산 절감으로 해석해야 한다. GQE의 출력 projection 입력 슬롯 수가 baseline보다 작아 완전한 파라미터 매칭 비교는 아니다. 향후에는 Mamba 같은 장문맥 대안 구조와 비교하고, 더 큰 전문가 풀에서 전문화 효과를 검증할 필요가 있다.

### 실무 적용 가능성
GQE는 긴 문서 요약, 코드 분석, 검색 증강 생성, 장문 대화처럼 prefill 비용이 큰 서비스에서 유용하다. 특히 기존 GQA의 KV-cache 이점을 유지하므로 추론 시스템에 비교적 자연스럽게 통합될 수 있다. 다만 라우팅과 dispatch 오버헤드가 있어 짧은 문맥보다 긴 문맥에서 효과가 크다.

### 관련 논문
주요 관련 연구는 Transformer의 기반인 “Attention Is All You Need”, KV-cache 효율화를 다룬 “GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints”, 조건부 계산의 대표 사례인 “Switch Transformers”이다.

---
