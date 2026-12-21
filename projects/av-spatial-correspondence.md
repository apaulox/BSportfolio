# Audio-Visual Spatial Correspondence Learning
**Binaural Audio Generation via Multi-Head Aggregation** · Undergraduate graduation research project

> 영상과 모노 음원에서 **무엇이 소리를 내는지**와 **어디에서 소리가 나는지**를 구분해 학습하면 바이노럴 오디오를 더 정확하게 복원할 수 있을까?

## Method at a glance

![Framework from the final graduation presentation: feature extraction, semantic and spatial contrastive learning, and binaural reconstruction](../media/av-spatial/framework-from-ppt.png)

가중치를 고정한 DINOv3 ViT-B/16으로 영상 패치의 특징을 추출하고, 두 헤드에서 각각 다른 오디오 특징과 대조 학습했습니다.

- **Semantic head**는 영상 패치와 모노 음원을 연결해 소리를 내는 악기의 특징을 학습합니다.
- **Spatial head**는 영상 패치와 좌우 채널별 크기 및 채널 간 위상 차이를 연결해 소리의 방향 단서를 학습합니다.

## Actual framework and training flow

U-Net은 공간 헤드의 영상 특징과 모노 음원으로 좌우 채널의 차이(L−R)를 예측합니다. 이 차이와 모노 신호를 결합해 왼쪽과 오른쪽 채널을 복원합니다.

학습 시에는 차이 스펙트로그램의 복원 오차(MSE)와 두 헤드의 대조 손실(InfoNCE)을 함께 최소화했습니다. **정답 바이노럴 음원은 학습에만 사용하며, 생성 디코더에는 입력하지 않습니다.**

## Spatial correspondence and its limits

영상 306개 구간에서 화면을 14×7 격자로 나누고, 각 헤드가 예측한 위치를 AI가 추정한 연주자의 상체 중심과 비교했습니다.

| 위치 일치 기준 | Semantic | Spatial |
| --- | ---: | ---: |
| 같은 칸 | 18.6% | **30.1%** |
| 같은 칸 또는 인접한 8칸 | 59.2% | **81.7%** |

공간 헤드가 연주자 위치를 더 자주 맞혔지만, 주변 칸까지 허용하면 정확도가 크게 올라갑니다. 실제 음원 위치를 정밀하게 추정하는 능력은 별도 검증이 필요합니다.

## Patch localization comparison

![Patch localization comparison for Mono2Binaural, our model, and CCStereo on four example video frames](../media/av-spatial/heatmap-localization-comparison.png)

빨간색은 해당 영역을 가렸을 때 복원 오차(STFT)가 가장 크게 증가한 패치입니다. 위 사례에서 제안 모델은 연주자나 악기 주변을 가렸을 때 가장 큰 영향을 받았습니다.

## Reconstruction ablation

학습에 포함된 악기 종류의 테스트 영상 104개를 동일한 시드와 정규화 조건에서 평가했습니다. 두 지표 모두 낮을수록 좋습니다.

| Configuration | STFT ↓ | Envelope ↓ |
| --- | ---: | ---: |
| **Multi-head · product → pool** | **0.817257** | **0.128432** |
| Multi-head · pool → product | 0.830878 | 0.129352 |
| Mono-only single-head · pool → product | 0.831159 | 0.129419 |
| Mono-only single-head · product → pool | 0.832363 | 0.130012 |

특징을 먼저 곱한 뒤 풀링한 멀티헤드 구성이 가장 낮은 오차를 기록했습니다. 다만 보조 학습 신호와 디코더 입력도 함께 달라져 헤드 수만의 효과를 분리하기는 어렵습니다.

실험 기록의 `unseen1`은 이름과 달리 학습에 등장한 악기 종류로 구성된 평가 세트입니다.

## What did the two heads learn?

![Presentation slide comparing semantic and spatial head responses to mono and binaural audio](../media/av-spatial/project-presentation.png)

여러 악기가 등장하는 장면에서 모노 음원을 바꾸면 의미 헤드가 반응하는 악기도 달라졌습니다. 공간 헤드는 바이노럴 음원을 입력했을 때 연주자 주변에 강하게 반응했습니다.

![Other-clip instrument-category retrieval heatmaps for the semantic and spatial heads](../media/av-spatial/heatmap-category-retrieval.png)

영상 104개에서 각각 세 구간을 추출해 검색 성능을 비교했습니다. **의미 헤드는 다른 영상에서 같은 종류의 악기를 찾는 데** 강했고, **공간 헤드는 같은 종류의 악기 중 음원과 짝이 되는 영상을 찾는 데** 앞섰습니다.

| 검색 과제 | Semantic | Spatial |
| --- | ---: | ---: |
| 다른 영상에서 같은 악기 종류 찾기 | **90.0%** | 15.0% |
| 같은 악기 종류에서 원본 영상 찾기 | 43.9% | **56.1%** |

## Video demo

[![BinMHA demo preview showing the performance and left- and right-ear spectrograms](../media/av-spatial/binmha-demo-preview.jpg)](../media/av-spatial/binmha-demo.mp4)

[BinMHA 데모 영상](../media/av-spatial/binmha-demo.mp4) · [YouTube에서 보기](https://youtu.be/ElzLqGOiBNk) · 헤드폰으로 좌우 소리의 차이를 확인해 보세요.

## Limitations and Future work

두 헤드의 역할이 완전히 분리되지는 않았고, 좌우 오디오 채널을 바꾸거나 영상을 반전했을 때 예상과 다른 반응도 나타났습니다. 후속 실험에서는 실제 음원 위치를 기준으로 평가하고, 보조 학습 신호와 디코더 입력을 하나씩 바꿔 복원 성능에 미치는 영향을 확인하고자 합니다.

## Research provenance

- 한양대학교 졸업연구 · 정현우, 이중원 · 2026년 10월 30일 최종 발표 자료 기반
- 관련 연구 · [2.5D Visual Sound / FAIR-Play](https://github.com/facebookresearch/2.5D-Visual-Sound) · [DenseAV](https://github.com/mhamilton723/DenseAV) · [DINOv3](https://github.com/facebookresearch/dinov3) · [CCStereo](https://github.com/SonyResearch/CCStereo)
