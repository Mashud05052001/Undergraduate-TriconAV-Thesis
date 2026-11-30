# TRICON-AV — Tri-Level Consistency Modelling for Audio-Visual Deepfake Detection

**B.Sc. Engineering Thesis · Department of Computer Science and Engineering**
**Sylhet Engineering College (Shahjalal University of Science and Technology), Sylhet, Bangladesh · August 2026**

[![Thesis PDF](https://img.shields.io/badge/Thesis-PDF-red?logo=adobeacrobatreader)](./BSc%20undergraduate%20thesis%20Mashudur%20Rahman%20Mahi.pdf)
![Course](https://img.shields.io/badge/Course-CSE%20700%20%2B%20CSE%20800-blue)
![Pages](https://img.shields.io/badge/Pages-69-lightgrey)
![Status](https://img.shields.io/badge/Status-Defended%20%26%20Accepted-brightgreen)

📄 **[Read the full thesis (PDF)](./BSc%20undergraduate%20thesis%20Mashudur%20Rahman%20Mahi.pdf)**

---

## Authors and Supervision

| Role | Name | Affiliation |
|---|---|---|
| Author | **Md. Shadikur Rahman Shadik** (ID: 2020331503) | Dept. of CSE, Sylhet Engineering College |
| Author | **Mashudur Rahman Mahi** (ID: 2020331513) | Dept. of CSE, Sylhet Engineering College |
| Supervisor | Nayan Kumar Nath, Lecturer | Dept. of CSE, Sylhet Engineering College |
| Co-Supervisor | Dr. Hira Lal Gope, Associate Professor | Dept. of CSE, Sylhet Agricultural University |

The thesis is joint work, with both authors contributing equally to the literature study, design, implementation, experiments, evaluation and writing. It was defended before a five-member Board of Examiners and accepted in August 2026 in partial fulfilment of the requirements for the degree of **Bachelor of Science in Computer Science and Engineering**.

---

## Abstract

Generative AI now produces highly realistic synthetic media, and manipulation can affect the video stream, the audio stream, or both. Detectors that rely on a single modality miss manipulations in the other one. This thesis proposes **TRICON-AV**, a staged multimodal framework that detects audio-visual deepfakes by jointly exploiting video, audio and cross-modal evidence. Beyond a real/fake decision, it identifies **which** modality was manipulated through four-class classification: real-video/real-audio (RVRA), real-video/fake-audio (RVFA), fake-video/real-audio (FVRA) and fake-video/fake-audio (FVFA).

On FakeAVCeleb v1.2 with an **identity-disjoint** evaluation protocol, the complete audio-visual model reaches **99.62% accuracy, 99.13% balanced accuracy and 99.95% ROC-AUC** on the binary task, and **99.50% accuracy** on the four-class task, with recall above 97% for every category.

**Keywords:** Deepfake Detection · Audio-Visual Deepfake Detection · Multimodal Learning · Deep Learning · Multimodal Fusion · Synthetic Media

---

## Method Overview

```
Raw audio-visual clip
   └─► Stage 0  Extraction & caching (16 face crops, CLIP tokens, Whisper log-mel)
         ├─► Stage 1  Video tower: frozen CLIP ViT-L/14 + fixed SRM forensic filters
         │            + Spatial-Temporal Adapter + Inter-Frame Inconsistency Encoding (IIE)
         └─► Stage 2  Audio tower: frozen Whisper-Small + DoRA adapters + ACAM
                      + multi-scale pooling + inter-segment IIE
                 └─► Stage 3  Cross-modal fusion: LR-SDE + cross-modal Transformer
                              └─► Factorized Joint Head ─► 4-class state + binary decision
```

**Main contributions**

- **Inter-Frame Inconsistency Encoding (IIE):** a compact descriptor of temporal change between neighbouring frames (video) and segments (audio).
- **Lag-Relative Synchrony and Discrepancy Encoding (LR-SDE):** audio-visual similarity and discrepancy measured across five relative temporal offsets.
- **Factorized Joint Head (FJH):** keeps the video and audio evidence separate and learns only a bounded cross-modal coupling, so the four-class and binary outputs always agree.
- **Difficulty-Adaptive Curriculum (DAC):** gradually reduces degradation severity and modality dropout during training to improve robustness.

---

## Results (held-out identity-disjoint test set, 3,174 clips)

| Configuration | Accuracy | Balanced Acc. | 4-Class Acc. | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Video-only | 99.46% | 98.73% | – | 99.72% | 99.94% |
| Audio-only | 99.84% | 99.83% | – | 99.85% | 99.96% |
| **Video + Audio (TRICON-AV)** | **99.62%** | **99.13%** | **99.50%** | **99.81%** | **99.95%** |

Each unimodal configuration is scored on the question its own evidence can answer (video or audio manipulation), so the rows describe representation quality rather than a ranking. Ablation studies on LR-SDE and FJH, a comparison with published methods, and a Flask-based web deployment are included in the thesis.

---

## Thesis Contents

1. Introduction
2. Literature Review
3. Methodology
4. Experimental Setup
5. Results and Discussion
6. Deployment and Interface
7. Conclusion and Future Work

---

## Related Publication

**TRICON-AV: Tri-Level Consistency Modeling for Audio-Visual Deepfake Detection**
Md. Shadikur Rahman Shadik, Mashudur Rahman Mahi, Nayan Kumar Nath, Hira Lal Gope.
*29th International Conference on Computer and Information Technology (ICCIT 2026)*. Accepted, to appear in IEEE Xplore.

---

## Citation

```bibtex
@thesis{shadik2026tricon,
  title  = {{TRICON-AV} --- Tri-Level Consistency Modelling for Audio-Visual Deepfake Detection},
  author = {Shadik, Md. Shadikur Rahman and Mahi, Mashudur Rahman},
  type   = {B.Sc. Engineering Thesis},
  school = {Department of Computer Science and Engineering, Sylhet Engineering College (Shahjalal University of Science and Technology)},
  address = {Sylhet, Bangladesh},
  year   = {2026},
  month  = {aug}
}
```

---

## License

© 2026 Md. Shadikur Rahman Shadik and Mashudur Rahman Mahi. All rights reserved.
This document is shared for academic reference. Please cite the thesis if you use or refer to this work.
