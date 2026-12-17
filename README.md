# Cryo-Fathom

# CryoFathom

**A Dual-Stream Diffusion Mixture-of-Transformers (Y-MoT) with Prediction-Error & Semantic-Entropy Verification for Low-SNR Cryo-EM**

> **Status:** Early research release (initial CPU synthetic toy prototype verified; preparing full-scale JAX/TPU experiments).

---

## Overview

Cryogenic electron microscopy (cryo-EM) poses a uniquely difficult set of conflicting demands for deep learning models:
- **Ultra-low signal-to-noise ratio (SNR)** where subtle physical signal is easily overwhelmed by noise.
- **High reasoning load & native multimodality** spanning raw noisy micrographs, 3D electron density, and symbolic molecular structure.
- **Strict hallucination intolerance**, where visually plausible artifacts can lead to false structural conclusions.
- **Deep domain priors** spanning structural biology, biophysics, quantum chemistry, and physical chemistry.

**CryoFathom** addresses these competing requirements by decoupling continuous 3D visual perception from discrete symbolic reasoning inside a **Y-shaped Mixture-of-Transformers (MoT) dual-diffusion architecture**.

---

## Core Technical Innovations

### 1. Partial Normalization Removal for Ultra-Low SNR
Standard normalization layers can distort weak physical amplitude statistics or amplify background noise under extreme low-SNR conditions. CryoFathom selectively removes normalization layers in key pathways to preserve raw physical signal fidelity.

### 2. Dual-Stream Diffusion Y-MoT Architecture
Rather than forcing a single backbone to handle conflicting objectives, CryoFathom splits the model into **two coupled diffusion models** that exchange information in early and intermediate layers before diverging into separated late heads:
- **Continuous Diffusion Stream:** Responsible for extracting raw image information and building 3D structural intuition (local density changes and continuous geometry).
- **Discrete Diffusion Stream:** Responsible for high-level symbolic reasoning and structural modeling within the author's custom modeling environment.

### 3. Hallucination Mitigation: Prediction-Error Joint Training & Semantic-Entropy Spot-Checking
At low SNR, naive ensembles can agree simply because they share the same misleading input. CryoFathom tackles hallucination through two complementary mechanisms:
- **Prediction-Error Joint Training:** After the Y-branch split, the continuous and discrete heads operate without access to each other's late predictions. A fixed measurement operator maps continuous predictions into the discrete space, and cross-stream discrepancy is jointly trained and calibrated against held-out residuals as a warning signal for unsupported detail.
- **Semantic-Entropy Spot-Checking:** Periodic semantic-entropy sampling over discrete-stream outputs detects high-uncertainty, semantically inconsistent generations before they manifest as structural artifacts.

### 4. SIM-Engram & Biomolecular RAG
- **SIM-Engram (Continuous-Flow Memory):** We adapt the Engram memory architecture into **SIM-Engram**, making it compatible with continuous-flow / continuous diffusion models to retain fine-grained structural representations.
- **Biomolecular RAG (Discrete Stream):** To supply vast biological, physical, and chemical prior knowledge without inflating model parameters or inducing memorization hallucinations, we attach a Retrieval-Augmented Generation (RAG) knowledge base directly to the discrete stream.

---

## Experimental Roadmap

1. **Toy Prototype (Completed):** Small-scale synthetic CPU feasibility verification of the end-to-end formulation and pipeline.
2. **Primary Task — Single-Particle Analysis (SPA):** Matched comparisons against a conventional reconstruction baseline, a single-stream predictor, and a fully communicating control on analytic phantoms and public reference data (**EMPIAR-10146**). Metrics include unseen-observation error and false feature calls on controlled nulls at matched coverage.
3. **Zero-Shot / Frozen Transfer — Cryo-ET:** Evaluating the frozen model on held-out tilt views from **CryoET Data Portal (DS-10440)**, reported separately without treating missing-wedge directions as measured evidence.

---

## Companion Modeling Software & Intellectual Property Notice

The discrete stream interfaces with a custom molecular/structural modeling software independently developed by the author:
- **Independent Development:** This modeling software was developed entirely by the author on a personal computer, **without any funding or compute support from Google TRC or Xi'an Jiaotong University**.
- **Open-Source Free Edition:** The free edition of the software is released open-source and is **fully sufficient to reproduce all CryoFathom experiments and results**.
- **Commercial / Paid Edition:** For inquiries regarding the paid/commercial edition with extended features, please contact the author directly via Gmail at **`[myi790275@gmail.com]`**.

---

## Affiliation & Acknowledgments

- **Author:** Yiming Zhou (`myi790275@gmail.com`)
- **Affiliation:** Dr. Ruochen Ouyang's Group, Prof. Lei Zhang's Cryo-EM Research Lab, School of Physics, Xi'an Jiaotong University ([Lab Homepage](https://gr.xjtu.edu.cn/zhangleio/))
- **Compute Support:** Cloud TPU resources are being requested through Google's TPU Research Cloud (TRC) program; full acknowledgments will be updated upon allocation.

---

## License

- Research code, training/evaluation scripts, and open-source free edition tools are released for open academic reproduction (see `LICENSE`).
```[span_1](start_span)[span_1](end_span)
