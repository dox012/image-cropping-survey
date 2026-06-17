# 智能裁剪（Image Cropping）— Survey 与 Awesome 资源索引

> 整理日期：2026-06。用于支撑「智能裁剪方向调研」与潜在的综述/awesome 仓库。
> 配套本地文档：`docs/index.html`（总览）+ 四条路线综述与 12 篇单篇精读。

---

## 一、Awesome / 资源清单类项目

| 项目 | 侧重 | 备注 |
|---|---|---|
| [bcmi/Awesome-Aesthetic-Evaluation-and-Cropping](https://github.com/bcmi/Awesome-Aesthetic-Evaluation-and-Cropping) | 美学评估 + 裁剪 + 构图 + 色彩 | **最对口、最活跃**（BCMI 实验室维护），论文更新到 2023+（ICCV/ACM MM 2023），含数据集与配套博客 |
| [longpeng2008/awesome-image-cropping](https://github.com/longpeng2008/awesome-image-cropping) | 纯自动裁剪 / 构图 | **专做裁剪**；覆盖 Attention/Saliency-based、SAM、A2RL 等 + 数据集（MSRA10K、flickr-cropping-dataset、CPCDataset） |
| [dieuroi/Awesome-Image-Aesthetic-Assessment](https://github.com/dieuroi/Awesome-Image-Aesthetic-Assessment) | 图像美学评估（IAA） | 含裁剪论文（ASM-Net AAAI'20、TMM'20 关系建模等） |
| [chaofengc/Awesome-Image-Quality-Assessment](https://github.com/chaofengc/Awesome-Image-Quality-Assessment) | 图像质量评估（IQA，更宽） | 旁涉美学/裁剪 |

配套博客：[Aesthetic Evaluation and Cropping (ustcnewly)](https://ustcnewly.github.io/2022/06/16/deep_learning/Aesthetic%20Evaluation%20and%20Cropping/)

---

## 二、Survey / Review 论文

> 关键结论：**目前没有一篇「专门只讲 image cropping」的独立综述**；裁剪多作为「图像美学评估（IAQA）」综述的一个应用章节出现。这正是潜在的空白点。

| 论文 | 出处 | 与裁剪的关系 |
|---|---|---|
| [Image Aesthetic Assessment: An Experimental Survey](https://arxiv.org/pdf/1610.00838) | Deng et al., IEEE Signal Processing Magazine 2017 | 经典 IAQA 综述，裁剪作为美学分类的延伸应用 |
| [Deep Learning Based Image Aesthetic Quality Assessment — A Review](https://dl.acm.org/doi/10.1145/3716820) | ACM Computing Surveys, 2025 | 较新的深度 IAQA 综述，含裁剪应用 |
| [A Comprehensive Survey of Deep Learning Approaches in Image Processing](https://www.mdpi.com/1424-8220/25/2/531) | MDPI Sensors, 2025 | 范围很宽的图像处理综述 |

### 带 taxonomy 的「准综述」（来自 benchmark / 方法论文本身）

- [GAIC / Grid Anchor (TPAMI)](https://arxiv.org/pdf/1909.08989) — 三分法：**attention-driven → aesthetic-driven → data-driven**（按驱动方式）。
- [Cropper (CVPR'25)](https://arxiv.org/html/2408.07790v1) — 按**约束**分类：free-form / subject-aware / aspect-ratio-aware。
- [Venus: Benchmarking MLLMs for Aesthetic Guidance and Cropping](https://arxiv.org/pdf/2602.23980) — **anchor-based vs regression-based** 二分（最新基准，arXiv 2602 = 2026）。

---

## 三、关键数据集（散见于上述论文）

| 数据集 | 用途 | 出处 |
|---|---|---|
| AVA / AADB | 图像级美学评分（训练美学先验） | — |
| FCDB（Flickr Cropping DB） | 裁剪评测（每图单标注） | Chen et al. 2017 |
| ICDB / CUHK-ICD | 裁剪评测（专家多套标注） | Yan et al. 2013 |
| FLMS | 裁剪评测（每图 10 标注） | Fang et al. 2014 |
| CPC（Comparative Photo Composition） | 百万级排序对 | Wei et al. 2018 (VEN/VPN) |
| GAICD | 密集标注基准（1236 图 / 106860 裁剪 / 7 人评分） | Zeng et al. 2019 (GAIC) |
| KU-PCP | 构图类别分类（9 类） | Lee et al. 2018 |
| SACD | 主体感知裁剪 | Cropper 使用 |
| Carousel (2025) | 多目标、高分辨率裁剪 | — |

---

## 四、方法路线 taxonomy（本调研采用，与学界一致）

1. **传统显著性 / 注意力（手工，~2003–2014）**：Suh 2003 → Santella 2006 → Fang 2014
2. **评估式（Evaluation / anchor-based）**：VFN 2017 → VEN/VPN 2018 → GAIC 2019
3. **回归式 / 直接预测式（Regression）**：美学引导回归 2019 → Mars 2020 → CACNet 2021
4. **迭代式 / 序列决策（Iterative）**：A2-RL 2018 → DRLCFA 2022 → Cropper 2025

> 交叉印证：GAIC 的 attention/aesthetic/data-driven、Venus 的 anchor vs regression、Cropper 的任务约束三分，分别对应以上演进线与任务形态。

---

## 五、补充：尚未精读、值得纳入的代表方法

- **LVRN**（Listwise View Ranking, 2019）— 评估式，列表式排序改进 VFN
- **SAM / Saliency Attentive Model**（LSTM-based saliency）— 显著性
- **CGS**（Composing Good Shots / contrastive, CVPR'20）— 评估式
- **TransView**（2021）— Transformer 评估式
- **ClipCrop**（2022）— VLM 条件化裁剪
- **HCIC**（Human-Centric Image Cropping, ECCV'22）
- **Spatial-Semantic Collaborative Cropping**（UGC, 2024）
- **AesCrop**（VMamba, ICCV'25 W）
- **Subject-Aware Cropping by Outpainting**（2023）
