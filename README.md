# Research Portfolio

**Undergraduate Research | Audio, Speech, Computer Vision & Multimodal Learning**

I’m an undergraduate in the Department of Electronic Engineering at Hanyang University, where I study how models learn to connect sounds with what they see in a video. My current interests include **3D geometry**, **self-supervised representation learning**, and **secure and trustworthy AI**.

This portfolio presents the questions I explored in my undergraduate research and coursework, the methods I used, and the results and limitations of each project. Some code remains private while I review the results and confirm permission to share it.

## Selected Projects

### 1. Binaural Audio Generation via Audio Visual Multi head Aggregation

[![세 시점에서 비교한 하프 연주의 의미·공간 히트맵](media/av-spatial/harp-three-crops.png)](media/av-spatial/harp-three-crops.png)

[![하프·기타·첼로 연주의 의미·공간 히트맵](media/av-spatial/instrument-examples.png)](media/av-spatial/instrument-examples.png)

[![오디오 좌우 채널 교환과 영상 좌우 반전에 따른 반응 변화](media/av-spatial/channel-swap.png)](media/av-spatial/channel-swap.png)

**연구 목표** · 영상에서 무엇이 소리를 내는지와 어디에서 소리가 나는지를 구분해 학습하고, 영상과 모노 음원으로 양쪽 귀에 들리는 소리를 복원했습니다.

- 의미 헤드는 영상 패치와 모노 음원을, 공간 헤드는 영상 패치와 바이노럴 음원의 방향 단서를 연결하도록 대조 학습했습니다.
- 가중치를 고정한 DINOv2와 DINOv3를 사용해 영상 특징을 추출하고, 패치별 유사도를 결합하는 방식과 디코더에 영상 특징을 전달하는 방식을 비교했습니다.
- 악기와 영상 검색 실험, 오디오 좌우 채널 교환, 영상 좌우 반전을 통해 각 헤드가 어떤 정보에 반응하는지 분석했습니다.

**주요 결과** · 학습에 등장한 악기 종류로 평가했을 때, 특징을 먼저 곱한 뒤 풀링한 멀티헤드 구성이 **STFT 거리 0.8173**, **포락선 거리 0.1284**를 기록했습니다. 학습에서 보지 못한 악기 종류로 평가했을 때는 복원 성능이 크게 떨어졌습니다.

**BinMHA 데모** · [헤드폰으로 듣기](https://youtu.be/ElzLqGOiBNk) · [원본 영상(MP4)](media/av-spatial/binmha-demo.mp4)

[![연주 영상과 좌우 귀의 소리를 각각 보여 주는 스펙트로그램](media/av-spatial/binmha-demo.gif)](https://youtu.be/ElzLqGOiBNk)

[연구 방법과 결과 및 한계](projects/av-spatial-correspondence.md)

### 2. CupGraph — Four-View Cup Identification and Reach-Aware Handle Grasping

**연구 목표** · 네 대의 RGB-D 카메라로 사용자가 지정한 컵을 찾고, 로봇이 안정적으로 들어 올릴 수 있는 손잡이 지점을 선택했습니다.

- 카메라별로 보정한 깊이 정보와 RANSAC 원 피팅을 이용해 서로 다른 시점에 보이는 동일한 컵을 연결했습니다.
- ConvNeXt-Tiny로 컵의 속성을 예측하고, 색이 같은 후보가 여러 개일 때는 CLIP으로 후보 순위를 다시 매겼습니다.
- HandleNet과 MobileSAM으로 손잡이를 찾고 실측 깊이로 파지 후보점을 구했습니다. 그리퍼가 실제로 도달할 것으로 예상되는 자세와 주변 3차원 구조를 고려해 후보점의 순위를 정했습니다.

**레벨 3 데모 · 나뭇잎 무늬가 있는 검은색 컵 집기**

![왼쪽의 단일 시점 모델은 다른 검은색 컵을, 오른쪽의 CupGraph는 나뭇잎 무늬가 있는 컵을 들어 올립니다.](media/cupgraph/black-leaf.gif)

[GitHub에서 CupGraph 코드 보기](https://github.com/apaulox/cup-model/tree/final)

[Full Paper report PDF)](https://github.com/apaulox/3DCupGrasp/blob/final/reports/HyunwooChung-3DCupGrasp.pdf)

### 3. Wafer Defect Classification in scarse data situations

**연구 목표** · 학습 데이터가 부족할 때 다른 환경에서 수집한 웨이퍼 이미지가 결함 분류에 얼마나 도움이 되는지 조사했습니다.

- 웨이퍼 이미지를 다섯 범주로 분류하도록 ResNet과 EfficientNet을 학습하고 성능을 비교했습니다.
- 다른 환경의 데이터를 학습에 추가한 뒤 목표 환경의 검증 데이터로 성능 변화를 측정했습니다.
- 데이터 증강 방식과 모델 크기가 분류 성능에 미치는 영향을 분석했습니다.

[프로젝트 소개](projects/wafer-defect-classification.md)

### 4. Music Deepfake Detection

**연구 목표** · AI로 생성하거나 변조한 음악과 보컬을 탐지하는 방법을 연구했습니다.

- HTDemucs로 음원을 분리하고, 사전 학습된 EAT와 XLS-R을 활용해 음악과 음성의 특징을 추출했습니다.
- 입력 전처리 방식과 모델 출력을 결합하는 방법을 비교했습니다.
- 같은 조건에서 실험을 재현할 수 있도록 평가 절차를 정리하고, 실행 환경의 제약을 고려해 추론 코드를 구성했습니다.

[프로젝트 소개](projects/music-deepfake-detection.md)

### 5. Other projects comprised from Undergraduate courses

- **Digital Signal Processing · EMG-Controlled Robot Car** — Amplified and filtered electromyography (EMG) signals, then used activation thresholds and pulse-width modulation (PWM) in LabVIEW to control the direction and speed of two motors. The car placed third in the final track demonstration.
- **Introduction to Mobility Technology and Industry · UWB Localization** — Worked in a team of four to estimate position from channel impulse responses, time-of-arrival measurements, and anchor data. Compared several neural network models and achieved an RMSE of 1.0978 m in a few-shot experiment.
- **Linear Algebra · Face Recognition with Eigenfaces** — Used principal component analysis (PCA) to project facial images into a lower-dimensional space for face recognition.
- **Computer Architecture · Pipelined MIPS Processor and Hazard Detection** — Implemented a five-stage MIPS processor in Verilog. Designed stall, flush, and forwarding logic to handle data dependencies, branches, and jumps, and adjusted register file read and write timing.

## Research Interests

- Audio-visual correspondence and cross-modal representation learning
- Signal processing for speech and audio, including spatial audio
- Self-supervised and contrastive learning

## Future Interests (fields I would like to study)

- Representing and rendering dynamic 3D scenes with 4D Gaussian Splatting
- Causal inference in machine learning and time series analysis
- Generative modeling with diffusion models

## Technical Background

- **Languages and tools** · Python, PyTorch, Linux/WSL
- **Foundational coursework** · Random Processes, Information Theory, Linear Algebra, Introduction to Artificial Intelligence

## Code, Provenance & Reproducibility

This portfolio summarizes experiments and findings that I can share publicly. It excludes private datasets, model weights, and internal training materials. Where a project builds on prior work, I cite the relevant research and credit the original implementations.

