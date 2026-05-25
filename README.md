# Doodle-to-Real Image Translation using Pix2Pix

<div align="center">

![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?style=flat-square&logo=pytorch)
![Pix2Pix](https://img.shields.io/badge/Pix2Pix-Conditional%20GAN-orange?style=flat-square)
![UNet](https://img.shields.io/badge/U--Net-Generator-blue?style=flat-square)
![PatchGAN](https://img.shields.io/badge/PatchGAN-Discriminator-green?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Kaggle%20T4%20x2-20BEFF?style=flat-square&logo=kaggle)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

**Paired image-to-image translation: Sketch → Realistic photo and Grayscale → Colorized image**

[📝 Medium Blog](#) · [💼 LinkedIn Post](#) · [🤗 Live Demo](#)

</div>

---

## 📌 Overview

This project implements **Pix2Pix** — a conditional GAN for **paired image-to-image translation**. Given a sketch or edge image, the model generates a photorealistic output while preserving the structural layout of the input.

```
Sketch / Edge Image  →  U-Net Generator  →  Realistic Photo
Grayscale Image      →  U-Net Generator  →  Colorized Image
                                ↓
               PatchGAN Discriminator (real / fake per patch)
```

Unlike standard GANs, Pix2Pix uses **paired training data** — every input image has a matching ground truth target the model is supervised against.

---

## ✨ Features

- ✅ U-Net Generator with skip connections (preserves spatial details)
- ✅ PatchGAN Discriminator (classifies 16×16 patches, not full image)
- ✅ Combined Adversarial Loss + L1 Reconstruction Loss
- ✅ Generator and Discriminator loss curves
- ✅ SSIM and PSNR quantitative evaluation
- ✅ Visual comparison: Input sketch / Generated output / Ground truth
- ✅ Streamlit / Gradio app — upload sketch, get realistic output

---

## 🗂️ Repository Structure

```
📦 pix2pix-image-translation/
├── 📁 models/
│   ├── generator.py               # U-Net Generator (encoder-decoder + skip connections)
│   └── discriminator.py           # PatchGAN Discriminator (16×16 patch classification)
├── 📁 data/
│   └── dataset.py                 # Paired image dataset loader
├── 📁 training/
│   └── train.py                   # Adversarial + L1 training loop
├── 📁 evaluation/
│   └── metrics.py                 # SSIM, PSNR
├── 📁 visualization/
│   └── visualize.py               # Input / Output / Ground Truth side-by-side
├── 📁 app/
│   └── app.py                     # Streamlit / Gradio — sketch to photo
├── 📓 pix2pix.ipynb               # Full pipeline notebook
├── 📄 requirements.txt
└── 📄 README.md
```

---

## 🧠 Model Architecture

### Generator — U-Net
- **Encoder-Decoder** structure with **skip connections** between mirrored layers
- Skip connections pass fine spatial details directly from encoder to decoder — critical for preserving edges and structure in translation
- Input: 256×256 Sketch / Edge / Grayscale image
- Output: 256×256 Realistic / Colored image

### Discriminator — PatchGAN
- Classifies **16×16 image patches** as real or fake — not the whole image
- Output: Matrix of probabilities (one per patch)
- Focuses on local texture realism, not global coherence

### Loss Function

```
Total Loss = Adversarial Loss + λ × L1 Loss
```

- **Adversarial Loss** — Generator fools the discriminator into classifying fakes as real
- **L1 Loss** — Pixel-level reconstruction against ground truth (keeps outputs sharp)
- λ = 100 (standard Pix2Pix setting)

---

## 📊 Datasets

- [CUHK Face Sketch — Kaggle](https://www.kaggle.com/datasets/arbazkhan971/cuhk-face-sketch-database-cufs)
- [Anime Sketch Colorization Pair — Kaggle](https://www.kaggle.com/datasets/ktaebum/anime-sketch-colorization-pair)

---

## ⚙️ Training Configuration

| Setting | Value |
|---|---|
| Optimizer | Adam, lr=0.0002, betas=(0.5, 0.999) |
| Batch Size | 16–32 (based on GPU memory) |
| Image Size | 256×256 (reduce to 128×128 if needed) |
| Strategy | Train Generator and Discriminator alternately |
| Precision | Mixed (torch.cuda.amp) |
| Checkpointing | Every 5–10 epochs |

---

## 📈 Evaluation

| Metric | Description |
|---|---|
| SSIM | Structural Similarity Index — perceptual quality |
| PSNR | Peak Signal-to-Noise Ratio — reconstruction accuracy |
| Visual Comparison | Input sketch / Generated output / Ground Truth (5–10 samples) |

---

## 🖥️ Demo App

Upload any sketch or grayscale image → the fine-tuned Pix2Pix model generates a realistic or colorized version in real time.

---

## 🚀 Quick Start

```bash
git clone https://github.com/yourusername/pix2pix-image-translation.git
cd pix2pix-image-translation
pip install -r requirements.txt
python training/train.py
streamlit run app/app.py
```

---

## ✅ Tasks Completed

- [x] U-Net Generator with skip connections
- [x] PatchGAN Discriminator (16×16 patch classification)
- [x] Adversarial + L1 combined loss
- [x] Generator and Discriminator loss curves
- [x] SSIM and PSNR evaluation
- [x] Visual comparison (input / output / ground truth)
- [x] Streamlit / Gradio app

---

## 🔗 Links

| Resource | Link |
|---|---|
| Medium Blog | [Read on Medium](#) |
| LinkedIn Post | [View on LinkedIn](#) |
| Live Demo | [Streamlit / Gradio](#) |
| CUHK Face Sketch | [Kaggle](https://www.kaggle.com/datasets/arbazkhan971/cuhk-face-sketch-database-cufs) |
| Anime Sketch Colorization | [Kaggle](https://www.kaggle.com/datasets/ktaebum/anime-sketch-colorization-pair) |

---

*FAST-NUCES | Generative AI | Spring 2026 | Roll No. 22F-8816*
