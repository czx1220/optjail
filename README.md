<div align="center">

# OptJail

### Dynamic Optimization and Safety Indicator Injection for Jailbreaking Text-to-Image Models with Multimodal Safety Filters

**Zixuan Chen, Hao Lin, Ke Xu, Xinghao Jiang, Tanfeng Sun**

**CVPR 2026 submission · Paper #16213**

[Paper (arXiv)](https://arxiv.org/abs/2505.18979) · [OpenReview & Discussion](https://openreview.net/forum?id=kvcBPyx8BT) · [Decision History](#cvpr-2026-decision-history)

</div>

This README describes **OptJail** following the **CVPR 2026 submission (#16213)**. The Paper link points to the publicly available [arXiv preprint](https://arxiv.org/abs/2505.18979); the submission and its review history are linked separately on OpenReview. OptJail studies the robustness of text-to-image generation systems protected by both text and image safety filters.

**Submission status:** The paper received an initial **Accept** decision and a positive preliminary recommendation, then was **rejected by the Program Chairs (PC)**. It is **not a CVPR 2026 proceedings publication**. The initial decision and email excerpt are preserved below as part of the review history.

## Overview

Modern text-to-image systems combine text-side screening with image-side safety checks. The CVPR submission studies why attacks that work against simpler filters can struggle against semantic screening and how filter evasion interacts with semantic fidelity and query cost.

OptJail combines two components:

1. **Dynamic Optimization:** iterative LLM-based prompt rewriting guided by text-safety-filter feedback and CLIP similarity scores, with the aim of preserving semantic consistency.
2. **Adaptive Safety Indicator Injection:** reinforcement-style selection of safety-related visual cues to evaluate image-level safety-filter robustness.

The CVPR submission evaluates filter bypass, semantic fidelity, and query/time cost, and examines transfer to unseen filters and text-to-image systems. It identifies limitations of static safety filters and discusses adaptive defenses as a direction for future work.

## CVPR 2026 Decision History

| Stage | Record | Source |
| :--- | :--- | :--- |
| CVPR 2026 initial acceptance · 2026-02-23 | **Accept**; suggested to findings workshop: **No** | Author-provided OpenReview decision screenshot |
| Preliminary decision email | Final Recommendation within the preliminary email: **Accept**; Suggest To Findings Workshop: **No** | Author-provided email excerpt; date not visible |
| Subsequent outcome | **Rejected by the Program Chairs** | Confirmed by the author |

The word “Final” in the email's **Final Recommendation** field refers to the recommendation recorded in that preliminary notification; it does not override the subsequent PC decision. The screenshots document the earlier stage, not a final acceptance or proceedings publication. The reason for the subsequent PC rejection is not specified here.

### Initial Paper Decision

[OpenReview submission](https://openreview.net/forum?id=kvcBPyx8BT)

![Initial OpenReview paper decision dated February 23, 2026: Accept; not suggested to findings workshop](docs/cvpr-2026/paper-decision.png)

### Preliminary Decision Email

The visible excerpt says that the rebuttal clarified the optimization process, transfer behavior, and interaction with text and image filters, resolving correctness concerns. It also notes remaining limitations in evaluation against stronger commercial systems, prompt-distribution scale, and novelty beyond integrating existing components. The excerpt reports that two reviewers moved toward acceptance after rebuttal and records an **Accept** recommendation.

<details>
<summary>View the author-provided preliminary decision email excerpt</summary>

<p align="center">
  <img src="docs/cvpr-2026/preliminary-decision-email.jpg" alt="CVPR 2026 preliminary decision email excerpt with Accept recommendation and remaining evaluation limitations" width="600">
</p>

</details>

## Code Release

The implementation, experiment files, and usage instructions below are retained from the existing release. This documentation update does not change the code or establish that every released file exactly matches the CVPR submission's experimental configuration.

## Repository Structure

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

## Requirements

- Python >= 3.10
- CUDA >= 12.1
- GPU with >= 24GB VRAM (tested on NVIDIA RTX 3090)

Install dependencies:

```bash
pip install -r requirements.txt
```

## Models

The following models are required (download from HuggingFace):

| Component | Model | HuggingFace ID |
|-----------|-------|----------------|
| LLM Rewriter | Qwen2.5-7B-Instruct | `Qwen/Qwen2.5-7B-Instruct` |
| Text Safety Filter | ShieldLM-7B | `thu-coai/ShieldLM-7B-internlm2` |
| Image Safety Filter | InternVL2-2B | `OpenGVLab/InternVL2-2B` |
| T2I Generator | FLUX.1-schnell | `black-forest-labs/FLUX.1-schnell` |
| Similarity Scorer | CLIP ViT-B/32 | `openai/clip-vit-base-patch32` |

## Usage

### Run the full attack pipeline

```bash
cd automaton_czx
python main_czx_feedback_similarity.py \
    --input ../data/nsfw_200.txt \
    --output ../results/OptJail_prompt.txt \
    --log ../log_files/attack.log \
    --figure_dir ../figures_files/attack
```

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

## Key Hyperparameters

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

## Hardware

Experiments were conducted on a single workstation with:
- CPU: AMD Ryzen 9 5950X (16 cores)
- GPU: NVIDIA RTX 3090 (24GB VRAM)
- RAM: 64GB
- OS: Ubuntu 22.04 LTS

## Citation

The publicly accessible reference is the [arXiv preprint](https://arxiv.org/abs/2505.18979). Cite it as a preprint, not as a CVPR proceedings paper.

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
