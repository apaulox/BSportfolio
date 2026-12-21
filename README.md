# Research Portfolio

**Undergraduate Research | Audio, Speech, Computer Vision & Multimodal Learning**

I am an undergraduate student in the Department of Electronic Engineering at Hanyang University, interested in learning representations from audio and visual cues. My current interests include **3D geometry**, **self-supervised representation learning**, and **Trustworthy(security preserved) AI models**

This repository is a **research-oriented portfolio**, not a release of all experimental code. It highlights research questions, methodology, evidence, and limitations I experienced. Some implementation repositories remain private while results and permissions are reviewed.

## Selected Projects

### 1. Binaural Audio Generation via Audio Visual Multi head Aggregation

<p align="center">
  <a href="media/av-spatial/harp-three-crops.png"><img src="media/av-spatial/harp-three-crops.png" width="32%" alt="Harp at three time points"></a>
  <a href="media/av-spatial/instrument-examples.png"><img src="media/av-spatial/instrument-examples.png" width="32%" alt="Harp, guitar and cello heatmaps"></a>
  <a href="media/av-spatial/channel-swap.png"><img src="media/av-spatial/channel-swap.png" width="32%" alt="Channel swaps and horizontal flips"></a>
</p>

**Research focus:** Visually guided mono-to-binaural audio generation with separate complementary semantic/spatial representations.

- Investigated separate semantic (image–mono audio) and spatial (image–binaural cues) correspondence objectives.
- Explored frozen DINOv2/DINOv3 visual backbones, dense contrastive similarities, multi-head architectures, and visually conditioned reconstruction.
- Compared similarity aggregation, backbone choice, decoder conditioning, and seen versus category-unseen evaluations.
- Studied what the learned heads encode using retrieval tasks and visual/audio interventions.

**Selected evidence:** In one recorded seen-category ablation, a multi-head product-then-pool configuration yielded **0.8173 STFT distance** and **0.1284 envelope distance**. These metrics are specific to that evaluation setup; a separate category-unseen test showed a substantial generalization gap.

**BinMHA demo** · [Listen with headphones](https://youtu.be/ElzLqGOiBNk) · [Original MP4](media/av-spatial/binmha-demo.mp4)

[![Performance with synchronized left and right ear spectrograms](media/av-spatial/binmha-demo.gif)](https://youtu.be/ElzLqGOiBNk)

[Project overview and limitations](projects/av-spatial-correspondence.md)

### 2. CupGraph — Four-View Cup Identification and Reach-Aware Handle Grasping

**Research focus** · Identifying a requested cup from multiple RGB-D views and selecting a grasp point for a stable robot lift.

- Associated observations of the same cup across four cameras using calibrated depth and RANSAC circle fitting.
- Combined ConvNeXt-Tiny attribute predictions with conditional CLIP re-ranking when same-color cups competed.
- Generated measured-depth grasp candidates with HandleNet and MobileSAM, then ranked them using the gripper’s estimated reached pose and nearby 3D geometry.

**Level 3 demo · Pick up the black cup with a leaf pattern**

![The single-view baseline lifts the wrong black cup on the left, while CupGraph lifts the leaf-patterned cup on the right.](media/cupgraph/black-leaf.gif)

[View the CupGraph project on GitHub](https://github.com/apaulox/cup-model/tree/final)

[Read the final project report (PDF)](https://github.com/apaulox/3DCupGrasp/blob/final/reports/HyunwooChung-3DCupGrasp.pdf)

### 3. Wafer Defect Classification in scarse data situations
**Research focus:** Visual defect recognition under dataset/domain differences.

- Trained and compared ResNet and EfficientNet image classifiers on five wafer image classes.
- Studied the value of adding source-domain training data while evaluating on a target-domain validation set.
- Explored augmentation and model-capacity tradeoffs.
Please click the under link for description
[Project overview](projects/wafer-defect-classification.md)

### 4. Music Deepfake Detection
**Research focus:** Detecting AI-generated or manipulated music and vocals.

- Investigated speech and music detection components, including pretrained audio representations and source separation.
- Experimented with EAT/XLS-R-based pipelines and HTDemucs-based input processing, fusion, and inference packaging.
- Emphasized reproducible evaluation, controlled comparisons, and deployment constraints.
Please click the under link for description
[Project overview](projects/music-deepfake-detection.md)




### 5. Other projects comprised from Undergraduate courses
- Digital Signal Processing — EMG-Controlled Robot Car: Built a LabVIEW control system that converted muscle signals into commands for a two-motor robot. Amplified and filtered the EMG signals, then used activation thresholds and PWM to control direction and speed. The final track demonstration placed third in class.
- Fundamentals of Mobility Technology and Industry Overview — UWB Localization: Worked in a four-person team to estimate position from UWB channel impulse response, time-of-arrival, and anchor data. Compared neural network approaches, including a few-shot experiment that reported 1.0978 m RMSE.
- Linear Algebra — Face Recognition with Eigenfaces: Applied the eigenfaces method to represent facial images in a lower-dimensional space for face recognition.
- Computer Architecture — Pipelined MIPS and Hazard Detection: Implemented a five-stage MIPS processor in Verilog. Designed hazard logic for load-use stalls and branch/jump flushes, added forwarding paths, and adjusted register-file timing to keep instructions moving correctly through the pipeline.
## Research Interests

- Audio-visual and cross-modal representation learning
- Speech/audio signal processing and spatial audio
- Self-supervised and contrastive learning
  
## Future Interests (fields I would like to study)
- 4D Gaussian Splatting for representing and rendering dynamic 3D scenes over time
- Causal Inference in Machine Learning & Time series cases
- Diffusion generation

## Technical Background

**Languages & tools:** Python, PyTorch, Linux/WSL
**Foundational Coursework** Random process, Information theory, Linear Algebra, Introduction to Artificial intelligence

## Code, Provenance & Reproducibility

- This public portfolio contains summaries rather than private datasets, model weights, or confidential training artifacts.
- Research built on prior work is described as such, and original implementations should be credited to their respective authors.
---
*This portfolio is maintained for academic research introductions and graduate laboratory applications.*
