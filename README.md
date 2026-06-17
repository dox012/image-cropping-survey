# Image Cropping Survey · 智能裁剪方向调研

> A focused, **deep-read** survey of automatic image cropping — from traditional saliency methods to vision‑language models — organized as four method routes with per‑paper analyses, comparison tables, and an evolution timeline.
>
> 自动图像裁剪方向的**深度精读**调研：从传统显著性方法到视觉‑语言大模型，按四条技术路线组织，含逐篇精读、横向对比表与演进时间线。

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-blue.svg)](https://dox012.github.io/image-cropping-survey/)
![Status](https://img.shields.io/badge/status-WIP-orange.svg)

📖 **Rendered docs (recommended):** https://dox012.github.io/image-cropping-survey/
*(enable GitHub Pages → Source: `main` / `/docs`)*

---

## Why this repo

Despite a large body of work, **there is no dedicated, standalone survey of image cropping** — it is usually a sub‑section inside image‑aesthetics (IAQA) surveys. Existing "awesome" lists are mostly link collections. This repo aims to be different:

- **Four‑route taxonomy** spanning 2003 → 2026.
- **Per‑paper deep reads** (motivation, method, numbers, limitations) — not just titles and links.
- **Cross‑checked numbers** with honest flags where source full‑text was inaccessible.
- **Comparison tables + timeline** rendered as a browsable site under [`docs/`](docs/).

---

## Taxonomy / 四条技术路线

| Route | 中文 | Idea | Representative papers (this repo) | Survey page |
|---|---|---|---|---|
| **Traditional saliency / attention** | 传统显著性·注意力（手工） | hand‑crafted saliency + composition rules | Suh 2003 · Santella 2006 · Fang 2014 | [trad-survey](docs/trad-survey.html) |
| **Evaluation‑based** | 评估式 | enumerate candidates → score → pick best | VFN 2017 · VEN/VPN 2018 · GAIC 2019 | [eval-survey](docs/eval-survey.html) |
| **Regression / direct‑prediction** | 回归式·直接预测 | one forward pass → output crop directly | Aesthetic‑Reg 2019 · Mars 2020 · CACNet 2021 | [reg-survey](docs/reg-survey.html) |
| **Iterative / sequential** | 迭代式·序列决策 | self‑evaluate → adjust the box → repeat | A2‑RL 2018 · DRLCFA 2022 · Cropper 2025 | [iterative-survey](docs/iterative-survey.html) |

> Cross‑validated with the field's own framings: GAIC's *attention / aesthetic / data‑driven*, Venus's *anchor‑based vs regression‑based*, and Cropper's *free‑form / subject‑aware / aspect‑ratio* task split.

---

## Papers by route

### 1 · Traditional saliency / attention (hand‑crafted)
| Year | Paper | Venue | Deep read |
|---|---|---|---|
| 2003 | Automatic Thumbnail Cropping and its Effectiveness (Suh et al.) | UIST | [trad-suh](docs/trad-suh.html) |
| 2006 | Gaze‑Based Interaction for Semi‑Automatic Photo Cropping (Santella et al.) | CHI | [trad-santella](docs/trad-santella.html) |
| 2014 | Automatic Image Cropping using Visual Composition, Boundary Simplicity and Content Preservation (Fang et al.) | ACM MM | [trad-fang](docs/trad-fang.html) |

### 2 · Evaluation‑based
| Year | Paper | Venue | Deep read |
|---|---|---|---|
| 2017 | Learning to Compose with Professional Photographs on the Web (**VFN**) | ACM MM | [eval-vfn](docs/eval-vfn.html) |
| 2018 | Good View Hunting: Learning Photo Composition from Dense View Pairs (**VEN/VPN**) | CVPR | [eval-ven](docs/eval-ven.html) |
| 2019 | Reliable and Efficient Image Cropping: A Grid Anchor based Approach (**GAIC**) | CVPR / TPAMI | [eval-gaic](docs/eval-gaic.html) |

### 3 · Regression / direct‑prediction
| Year | Paper | Venue | Deep read |
|---|---|---|---|
| 2019 | Aesthetic guided deep regression network for image cropping | SPIC | [reg-deepreg](docs/reg-deepreg.html) |
| 2020 | Learning to Learn Cropping Models for Different Aspect Ratio Requirements (**Mars**) | CVPR | [reg-aspectratio](docs/reg-aspectratio.html) |
| 2021 | Composing Photos Like a Photographer (**CACNet**) | CVPR | [reg-cacnet](docs/reg-cacnet.html) |

### 4 · Iterative / sequential
| Year | Paper | Venue | Deep read |
|---|---|---|---|
| 2018 | A2‑RL: Aesthetics Aware Reinforcement Learning for Image Cropping | CVPR | [a2rl](docs/a2rl.html) |
| 2022 | RL cropping based on comprehensive feature and aesthetics (**DRLCFA**) | IET Image Processing | [rl-comprehensive](docs/rl-comprehensive.html) |
| 2025 | Cropper: Vision‑Language Model for Image Cropping through In‑Context Learning | CVPR | [cropper](docs/cropper.html) |

---

## Benchmark snapshot — GAICD test set

Best‑return accuracy (`Acc₁/₅`, `Acc₁/₁₀`, higher is better) and ranking correlation (`SRCC`). Numbers are as reported on the GAICD benchmark; cross‑paper splits/hardware differ, so treat as trend‑level.

| Method | Route | Acc₁/₅ ↑ | Acc₁/₁₀ ↑ | SRCC ↑ |
|---|---|---|---|---|
| A2‑RL (2018) | iterative | 23.0 | 38.5 | — |
| VFN (2017) | evaluation | 27.0 | 39.0 | 0.450 |
| VPN (2018) | evaluation | 40.0 | 49.5 | — |
| VEN (2018) | evaluation | 40.5 | 54.0 | 0.621 |
| GAIC v1 (2019) | evaluation | 53.5 | 71.5 | 0.735 |
| **GAIC v2 (Mobile)** | evaluation | 62.5 | 78.5 | 0.783 |
| **Cropper (2025)** | iterative/VLM | **88.9** | **98.2** | **0.904** |

> CACNet / Mars report **IoU/BDE** (FCDB/FLMS) rather than GAICD ranking metrics — see their pages. Speed: VEN ≈0.2 FPS, VPN ≈75 FPS, GAIC v1 =125 / v2 =200 FPS, Cropper ≈5.8 s/img.

---

## Datasets

| Dataset | Use | Source |
|---|---|---|
| AVA / AADB | image‑level aesthetics (priors) | — |
| FCDB | cropping eval (single GT) | Chen 2017 |
| ICDB / CUHK‑ICD | cropping eval (expert multi‑GT) | Yan 2013 |
| FLMS | cropping eval (10 GT/img) | Fang 2014 |
| CPC | 1M+ ranking pairs | Wei 2018 |
| GAICD | dense annotations (1236 imgs / 106,860 crops / 7 raters) | Zeng 2019 |
| KU‑PCP | composition classification (9 classes) | Lee 2018 |
| SACD | subject‑aware cropping | Cropper |
| Carousel (2025) | multi‑target, high‑res | — |

---

## Other resources

**Awesome lists**
- [bcmi/Awesome-Aesthetic-Evaluation-and-Cropping](https://github.com/bcmi/Awesome-Aesthetic-Evaluation-and-Cropping) — most on‑topic, actively maintained
- [longpeng2008/awesome-image-cropping](https://github.com/longpeng2008/awesome-image-cropping) — cropping‑focused
- [dieuroi/Awesome-Image-Aesthetic-Assessment](https://github.com/dieuroi/Awesome-Image-Aesthetic-Assessment)
- [chaofengc/Awesome-Image-Quality-Assessment](https://github.com/chaofengc/Awesome-Image-Quality-Assessment)

**Closest existing surveys (cropping is a sub‑section)**
- Image Aesthetic Assessment: An Experimental Survey — [arXiv:1610.00838](https://arxiv.org/abs/1610.00838)
- Deep Learning Based Image Aesthetic Quality Assessment — A Review — [ACM CSUR 2025](https://dl.acm.org/doi/10.1145/3716820)

See [`RESOURCES.md`](RESOURCES.md) for the full index.

---

## Trends & open problems

- **Foundation models**: specialized nets → CLIP/VLM in‑context learning (no retraining).
- **Hybrid paradigms**: fusing evaluation (global) and regression (fast) for diversity + globality.
- **Controllable & explainable**: text‑conditioned, explicit composition modeling.
- **Efficiency vs quality**: regression ≈100+ FPS vs VLM seconds/img.
- **Subjectivity remains the core challenge**: single "optimal crop" assumption is limiting → multi‑output, multi‑metric eval.

---

## Repo structure

```
.
├── README.md            # this file
├── RESOURCES.md         # full link index (surveys, awesome lists, datasets)
├── LICENSE              # CC BY 4.0
├── CONTRIBUTING.md
└── docs/                # browsable site (GitHub Pages)
    ├── index.html       # overall survey overview
    ├── trad-*.html      # traditional route (survey + 3 papers)
    ├── eval-*.html      # evaluation route (survey + 3 papers)
    ├── reg-*.html       # regression route (survey + 3 papers)
    ├── a2rl / rl-comprehensive / cropper / iterative-survey.html
    └── ...
```

## Contributing

PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Please keep the **honesty conventions**: flag any number you could not verify against the paper's own full text.

## Disclaimer

Cross‑paper numbers use different splits/hardware and are trend‑level. Two papers (DRLCFA, Aesthetic‑Reg) had paywalled full text — their result tables are flagged **unverified** in the deep‑read pages, with no fabricated values.

## License

Content licensed under [CC BY 4.0](LICENSE). When reusing, please attribute this repository.

## Citation

```bibtex
@misc{imagecroppingsurvey2026,
  title  = {Image Cropping Survey: A Deep-Read Taxonomy of Automatic Image Cropping},
  author = {dox012},
  year   = {2026},
  howpublished = {\url{https://github.com/dox012/image-cropping-survey}}
}
```
