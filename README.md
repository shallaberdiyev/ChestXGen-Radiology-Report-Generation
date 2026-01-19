# ChestXGen-Radiology-Report-Generation

# ChestXGen: Dynamic Memory-Augmented Vision-Language Transformer for Radiology Report Generation

**ChestXGen: Dynamic Memory-Augmented Vision-Language Transformer with Context-Aware Gating for Radiology Report Generation**  
Sharofiddin Allaberdiev et al., JAISCR 2026

---

## 🔬 Overview

ChestXGen is a fully Transformer-based multimodal framework for automated chest X-ray report generation.
It integrates:

- Memory Augmented Transformer (MAT)
- Context-Aware BiGate (CABG)
- ResNet-101-V2 visual backbone
- Dynamic cross-modal memory fusion

The model is evaluated on the MIMIC-CXR dataset and achieves state-of-the-art performance on BLEU, METEOR, and ROUGE-L.

---

## 🧠 Architecture

- Visual Encoder: ResNet-101-V2
- Memory Module: Multi-slot dynamic memory
- Decoder: Transformer + MAT + CABG
- Objective: Cross-entropy sequence modeling

---

## 📊 Dataset

We used the MIMIC-CXR dataset:
https://physionet.org/content/mimic-cxr/

---

## 🚀 Training

```bash
python train.py --config configs/config.yaml
