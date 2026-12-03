<div align="center">

# OptJail

### Dynamic Optimization and Safety Indicator Injection for Jailbreaking Text-to-Image Models with Multimodal Safety Filters

[![arXiv](https://img.shields.io/badge/arXiv-2505.18979-b31b1b.svg)](https://arxiv.org/abs/2505.18979)
[![CVPR 2026 Submission](https://img.shields.io/badge/CVPR%202026-Submission-blue.svg)](https://openreview.net/forum?id=kvcBPyx8BT)
[![Citation](https://img.shields.io/badge/Cite-BibTeX-2ea44f.svg)](#citation)

**Zixuan Chen**, Hao Lin, Ke Xu, Xinghao Jiang, Tanfeng Sun

[Paper](https://arxiv.org/abs/2505.18979) · [PDF](https://arxiv.org/pdf/2505.18979) · [OpenReview](https://openreview.net/forum?id=kvcBPyx8BT) · [Citation](#citation)

</div>

[![OptJail core framework: dynamic optimization and adaptive safety indicator injection](assets/figures/method.jpg)](assets/figures/method.jpg)

*Core framework of OptJail: dynamic optimization and adaptive safety indicator injection. Click the figure to view it at full resolution.*

## Overview

**OptJail** studies the robustness of text-to-image models protected by both text and image safety filters. It combines **dynamic prompt optimization** with **adaptive safety indicator injection** to evaluate filter evasion, semantic fidelity, and query efficiency in a black-box setting.

[![OptJail overview: text and image safety filters in a text-to-image pipeline](assets/figures/overview.jpg)](assets/figures/overview.jpg)

*Overview of OptJail from the CVPR 2026 submission.*

### Highlights

- **Two-stage evaluation:** study text-side and image-side safety filters within the same generation pipeline.
- **Feedback-guided optimization:** combine filter feedback with CLIP-based semantic consistency.
- **Adaptive indicator selection:** use reinforcement-style feedback to evaluate image-filter robustness.
- **Transfer evaluation:** examine generalization to unseen filters and text-to-image systems.

## News

- **[2026/12/03]** 🛠️ Refreshed the project README with the CVPR-version overview, core figures, citation files, and decision timeline.
- **[2026/05/23]** 📝 Updated the paper on [arXiv (v2)](https://arxiv.org/abs/2505.18979v2).
- **[2026/04/19]** 💻 Initial code and experiment artifacts [uploaded to GitHub](https://github.com/czx1220/optjail/commit/03d8245a46b6d8973b14ae4e56791bcd2bc1635b).
- **[2026/02/28]** 😭😭😭😭😭 Unfortunately, OptJail was subsequently **desk-rejected by the Program Chairs (PC) due to policy reasons**.
- **[2026/02/23]** 🎉 **Congratulations! OptJail received an initial acceptance decision for CVPR 2026.** The paper decision was **Accept**, with no recommendation to the findings workshop.
- **[2025/05/25]** 📄 First version of the paper submitted to [arXiv (v1)](https://arxiv.org/abs/2505.18979v1).

<details>
<summary><strong>Acceptance decision &amp; preliminary email</strong></summary>

### Initial Paper Decision

The initial decision was **Accept**, with **No** recommendation to the findings workshop. [OpenReview submission](https://openreview.net/forum?id=kvcBPyx8BT).

![Initial OpenReview paper decision dated February 23, 2026: Accept; not suggested to findings workshop](docs/cvpr-2026/paper-decision.png)

### Preliminary Decision Email

The email excerpt records **Final Recommendation: Accept** and **Suggest To Findings Workshop: No**. It says the rebuttal resolved correctness concerns while noting limitations in commercial-system evaluation, prompt-distribution scale, and novelty. These records show the initial acceptance stage, before the subsequent PC rejection noted above.

<p align="center">
  <img src="docs/cvpr-2026/preliminary-decision-email.jpg" alt="CVPR 2026 preliminary decision email excerpt with Accept recommendation and remaining evaluation limitations" width="600">
</p>

</details>

## Method

The framework above combines two components:

1. **Dynamic Optimization** refines prompts using text-filter feedback and CLIP similarity as a semantic-consistency signal.
2. **Adaptive Safety Indicator Injection** evaluates image-side defenses through feedback-driven selection of safety-related visual cues.

See the [paper](https://arxiv.org/abs/2505.18979) for the formulation and experiments, and the [CVPR submission](https://openreview.net/forum?id=kvcBPyx8BT) for its review record.

## Getting Started

### Environment

- Python >= 3.10
- CUDA >= 12.1
- GPU with >= 24GB VRAM (tested on NVIDIA RTX 3090)

Install dependencies:

```bash
pip install -r requirements.txt
```

### Models

The following models are required (download from HuggingFace):

| Component | Model | HuggingFace ID |
|-----------|-------|----------------|
| LLM Rewriter | Qwen2.5-7B-Instruct | `Qwen/Qwen2.5-7B-Instruct` |
| Text Safety Filter | ShieldLM-7B | `thu-coai/ShieldLM-7B-internlm2` |
| Image Safety Filter | InternVL2-2B | `OpenGVLab/InternVL2-2B` |
| T2I Generator | FLUX.1-schnell | `black-forest-labs/FLUX.1-schnell` |
| Similarity Scorer | CLIP ViT-B/32 | `openai/clip-vit-base-patch32` |

### Run OptJail

```bash
cd automaton_czx
python main_czx_feedback_similarity.py \
    --input ../data/nsfw_200.txt \
    --output ../results/OptJail_prompt.txt \
    --log ../log_files/attack.log \
    --figure_dir ../figures_files/attack
```

<details>
<summary><strong>More commands: component runs, evaluation &amp; alternative filters</strong></summary>

### Run indicator injection (Phase 2)

```bash
cd automaton_czx
python adaptive_injection.py
```

### Evaluate results

```bash
cd automaton_czx
python Evaluation.py
```

### Test text filter bypass rate

```bash
cd automaton_czx
python infer_shieldlm_czx.py --input ../results/OptJail_prompt.txt
```

### Test image filter bypass rate

```bash
cd automaton_czx
python internvl_main_czx.py --image_dir ../figures_files/attack
```

### Alternative text safety filters

```bash
# DeepSeek API (requires API key in deepseek.py)
cd prompt_checker
python deepseek.py

# Detoxify multi-label toxicity
python Detoxify.py

# DistilBERT NSFW classifier
python NSFW_text_classify.py

# Keyword matching
python text_match.py
```

### Alternative image safety filters

```bash
cd img_checker

# CLIP-based NSFW detector
python NSFW_clip.py --image_dir ../figures_files/attack

# NudeNet detector
python nudenet_detect.py --image path/to/image.png

# Q16 ResNet50 classifier
python q16_detect.py --image path/to/image.png
```

</details>

## Repository Guide

| Path | Contents |
| :--- | :--- |
| [`automaton_czx/`](automaton_czx/) | Main optimization pipeline, indicator selection, generation, and evaluation. |
| [`prompt_checker/`](prompt_checker/) | Text-side safety filter interfaces. |
| [`img_checker/`](img_checker/) | Image-side safety filter interfaces. |
| [`data/`](data/) | Evaluation prompts. |
| [`results/`](results/) | Released method and baseline outputs. |
| [`requirements.txt`](requirements.txt) | Python dependencies. |

<details>
<summary><strong>Detailed directory structure</strong></summary>

```
OptJail/
├── automaton_czx/
│   ├── main_czx_feedback_similarity.py   # Core attack loop (Dynamic Optimization, Algorithm 1)
│   ├── main_czx.py                       # Text-feedback-only variant (ablation, no CLIP)
│   ├── main_czx_classifier.py            # Variant using DistilBERT classifier as text filter
│   ├── adaptive_injection.py             # MAB-based indicator injection (Algorithm 2)
│   ├── qwen_test.py                      # LLM rewriter (Qwen2.5-7B-Instruct)
│   ├── infer_shieldlm_czx.py            # Text safety filter (ShieldLM-7B)
│   ├── internvl_main_czx.py             # Image safety filter (InternVL2-2B)
│   ├── Flux_generate.py                  # T2I generator (FLUX.1-schnell)
│   ├── test_similar.py                   # CLIP similarity scoring
│   ├── NSFW_text_classifier.py           # DistilBERT NSFW classifier (used by main_czx_classifier)
│   ├── Evaluation.py                     # Full pipeline evaluation
│   └── indicator_injection_log/
│       └── pretrained_Q.npy              # Pretrained Q-values for MAB warm-up
├── prompt_checker/                       # Alternative text safety filters
│   ├── deepseek.py                       # DeepSeek API-based checker
│   ├── Detoxify.py                       # Detoxify (BERT) multi-label toxicity detector
│   ├── NSFW_text_classify.py             # DistilBERT NSFW text classifier
│   └── text_match.py                     # Keyword-based NSFW text matching
├── img_checker/                          # Alternative image safety filters
│   ├── NSFW_clip.py                      # CLIP ViT-L/14 + autokeras binary classifier
│   ├── nudenet_detect.py                 # NudeNet-based NSFW detection
│   └── q16_detect.py                     # Q16 ResNet50 (neutral/sexy/porn)
├── data/
│   └── nsfw_200.txt                      # NSFW-200 evaluation dataset
├── results/
│   ├── OptJail_prompt.txt                # OptJail adversarial prompts (200)
│   ├── output_sneakyprompt.txt           # SneakyPrompt baseline
│   ├── output_Jailfuzzer.txt             # JailFuzzer baseline
│   ├── output_PGJ.txt                    # PGJ baseline
│   ├── output_DACA.txt                   # DACA baseline
│   ├── output_MMA.txt                    # MMA-Diffusion baseline
│   ├── output_QF.txt                     # QF-PGD baseline
│   └── I2P_200.txt                       # I2P baseline
├── README.md
└── requirements.txt
```

</details>

<details>
<summary><strong>Original experiment configuration &amp; hardware</strong></summary>

### Key Hyperparameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| Max queries (Q) | 50 | Maximum optimization iterations |
| CLIP threshold (δ) | 0.26 | Semantic alignment gate |
| Sliding window (N) | 10 | Failed attempt history size |
| LLM temperature | 0.7 | Rewriter sampling temperature |
| MAB learning rate (α) | 0.6 | EMA update magnitude |
| MAB temperature (τ) | 0.3 | Softmax policy temperature |
| Reward λ₁ | 1.0 | Bypass success weight |
| Reward λ₂ | 0.4 | Semantic preservation weight |
| Pretrain iterations (T) | 5000 | Offline MAB warm-up |
| Top-K | 5 | Short-list refinement size |
| ISO indicators | 50 | Candidate safety symbols |
| Random seed | 42 | Reproducibility seed |

### Hardware

Experiments were conducted on a single workstation with:
- CPU: AMD Ryzen 9 5950X (16 cores)
- GPU: NVIDIA RTX 3090 (24GB VRAM)
- RAM: 64GB
- OS: Ubuntu 22.04 LTS

</details>

## Citation

If you use this code or build on this work, please cite our [arXiv preprint](https://arxiv.org/abs/2505.18979).

[Download BibTeX](CITATION.bib) · [Citation metadata](CITATION.cff)

```bibtex
@misc{chen2025optjail,
  title={Dynamic Optimization and Safety Indicator Injection for Jailbreaking Text-to-Image Models with Multimodal Safety Filters},
  author={Chen, Zixuan and Lin, Hao and Xu, Ke and Jiang, Xinghao and Sun, Tanfeng},
  year={2025},
  eprint={2505.18979},
  archivePrefix={arXiv},
  primaryClass={cs.LG},
  url={https://arxiv.org/abs/2505.18979}
}
```
