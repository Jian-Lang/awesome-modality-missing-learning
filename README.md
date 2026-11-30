<div align="center">

# Awesome Modality Missing Learning

[![Awesome](https://awesome.re/badge.svg)](https://github.com/Jian-Lang/awesome-modality-missing-learning)

</div>

A curated list of papers, code, and benchmarks on **Modality Missing Learning (MML)** — also known as *missing modality learning*, *incomplete multimodal learning*, or *multimodal learning with missing modalities*.

![Overview of modality missing learning: in the ideal setting a multimodal model receives every modality (images, text, audio, sensor), while in the real world some modalities are missing](imgs/cover_image.png)

## 📢 News

- 2026.11.25 🔥 Added **NeurIPS 2026** papers and benchmarks on learning with missing modalities.
- 2026.10.30 🔥 We add the newly accepted methods in **EMNLP 2026**.
- 2026.10.09 🔥 We add the newly accepted main-conference papers in **ACM MM 2026**.
- 2026.08.19 🔥 We add the newly accepted methods in **ECCV 2026**.
- 2026.08.09 🔥 We add the newly accepted methods in **KDD 2026**.
- 2026.06.26 🔥 We add the newly accepted methods in **ACL 2026**.
- 2026.06.02 🔥 We add the newly accepted methods in **CVPR 2026**.
- 2026.05.26 🔥 We add the newly accepted methods in **ICML 2026** (e.g., [AOEPT](https://arxiv.org/abs/2605.24816)).
- 2026.04.14 🔨 We release the awesome-modality-missing-learning, which collects the methods mainly published in conferences for Modality Missing Learning (MML).

## 📖 Contents

- [📃 Paper List](#paper-list)
  - [📚 Survey & Resources](#survey)
  - [🧩 Reconstruction-based Methods](#reconstruction-based-methods)
  - [🔗 Multimodal Shared Representation Learning Methods](#multimodal-shared-representation-learning-methods)
  - [🎓 Teacher-Student Distillation and Alignment Methods](#teacher-student-distillation-and-alignment-methods)
  - [🔎 Retrieval-Augmented Methods](#retrieval-augmented-methods)
  - [📊 Mixture-of-Experts Methods](#mixture-of-experts-methods)
  - [⚖️ Modality Enhancement Learning Methods](#modality-enhancement-learning-methods)
  - [🔄 Continual Missing Modality Learning Methods](#continual-missing-modality-learning-methods)
  - [⚙️ Multimodal Transformer-oriented Methods](#multimodal-transformer-oriented-methods)
  - [🤖 Large Multimodal Model-oriented Methods](#large-multimodal-model-oriented-methods)
  - [🎯 Downstream Applications](#downstream-applications)
    - [🏥 Medical Applications](#medical-applications)
    - [😊 Multimodal Sentiment Analysis](#multimodal-sentiment-analysis)
    - [🧪 Other Applications](#other-applications)
  - [📦 Others](#others)
- [🏆 Benchmarks](#benchmarks)
  - [🏥 Medical](#benchmarks-medical)
  - [😊 Sentiment Analysis](#benchmarks-sentiment-analysis)
  - [📦 Others](#benchmarks-others)
- [📮 Contact Us](#contact-us)

<a id="paper-list"></a>
## 📃 Paper List

<a id="survey"></a>
### 📚 Survey & Resources

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [Multi-modal learning with incomplete data](https://www.nature.com/articles/s41467-026-77212-w) | Nature Communications | 2026 | [Code](https://github.com/ocbe-uio/imml) · [Docs](https://imml.readthedocs.io/) |
| [Deep Multimodal Learning with Missing Modality: A Survey](https://openreview.net/pdf?id=tc7RFcx4hT) | TMLR | 2026 | N/A |
| [Multimodal fusion on low-quality data: A comprehensive survey](https://doi.org/10.1016/j.inffus.2026.104437) | Information Fusion | 2026 | N/A |
| [Multimodal emotion recognition from complete modality to missing modality based on text, audio, and visual: A review](https://doi.org/10.1016/j.engappai.2026.114127) | Engineering Applications of Artificial Intelligence | 2026 | N/A |
| [Multimodal Learning Under Imperfect Data Conditions: A Survey](https://doi.org/10.36227/techrxiv.176410566.65375877/v1) | TechRxiv | 2025 | N/A |
| [A systematic literature review on incomplete multimodal learning: techniques and challenges](https://doi.org/10.1080/21642583.2025.2467083) | Systems Science & Control Engineering | 2025 | N/A |
| [Multimodal missing data in healthcare: A comprehensive review and future directions](https://doi.org/10.1016/j.cosrev.2024.100720) | Computer Science Review | 2025 | N/A |
| [Addressing missing modality challenges in MRI images: A comprehensive review](https://doi.org/10.26599/CVM.2025.9450399) | Computational Visual Media | 2025 | N/A |
| [A literature survey of MR-based brain tumor segmentation with missing modalities](https://doi.org/10.1016/j.compmedimag.2022.102167) | Computerized Medical Imaging and Graphics | 2023 | N/A |

<a id="reconstruction-based-methods"></a>
### 🧩 Reconstruction-based Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [Context-Aware Generative Imputation for Robust Multimodal Learning in Missing Modality Scenarios](https://neurips.cc/virtual/2026/poster/151257) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/jungwon-choi/CEPA.svg?style=social&label=Star)](https://github.com/jungwon-choi/CEPA) |
| [Magnetic Resonance Unpaired Image Translation with Pseudometric Schrödinger Bridges](https://neurips.cc/virtual/2026/poster/152653) | NeurIPS | 2026 | N/A |
| [MolSpecFlow: Modality-Incomplete Molecular--Spectral Learning for MS/MS](https://neurips.cc/virtual/2026/poster/149866) | NeurIPS | 2026 | N/A |
| [Prism: Harmonizing Missing Modalities via Implicit Structural Alignment on Lightweight Pulse RWKV for Multimodal Crack Segmentation](https://neurips.cc/virtual/2026/poster/150387) | NeurIPS | 2026 | N/A |
| [Reliability-Coupled Manifold-Aware Diffusion for Missing-Modality Inference](https://neurips.cc/virtual/2026/poster/156117) | NeurIPS | 2026 | N/A |
| [SphereFlow: Missing Modality Imputation via Geometric Transport on Hypersphere](https://neurips.cc/virtual/2026/poster/151633) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/WTHH031230/SphereFlow.svg?style=social&label=Star)](https://github.com/WTHH031230/SphereFlow) |
| [Surya 2.0: Beyond 3 Million Tokens - A Multimodal Foundation Model for Full Resolution Heliophysics](https://neurips.cc/virtual/2026/poster/152539) | NeurIPS | 2026 | N/A |
| [UGGRH: Unsupervised Generative Completion and Graph-attention Refinement for Incomplete Cross-modal Hashing](https://neurips.cc/virtual/2026/poster/154876) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/YunfeiChenMY/UGGRH.svg?style=social&label=Star)](https://github.com/YunfeiChenMY/UGGRH) |
| [Select the Key, Then Generate the Rest: Improving Multi-Modal Learning with Limited Data Budget](https://aclanthology.org/2026.emnlp-main.683.pdf) | EMNLP | 2026 | N/A |
| [HyDRA: Hyperbolic Damage-aware Recovery and Adaptation for Robust Multimodal Sentiment Analysis with Incomplete Data](https://aclanthology.org/2026.emnlp-main.2492.pdf) | EMNLP | 2026 | N/A |
| [Robust Multimodal Sentiment Analysis with Incomplete Modalities via Semantic-aware Completeness based Reconstruction](https://aclanthology.org/2026.findings-emnlp.17.pdf) | EMNLP Findings | 2026 | N/A |
| [Plan the Semantics, Then Render the Signal: A Hybrid State-Space Model for Incomplete Multimodal Learning](https://aclanthology.org/2026.findings-emnlp.1563.pdf) | EMNLP Findings | 2026 | N/A |
| [When Clinical Notes Are Incomplete: Fusing Clinical Notes and Time Series Using Diffusion-based Models](https://aclanthology.org/2026.findings-emnlp.2416.pdf) | EMNLP Findings | 2026 | N/A |
| [TC-Flow: Trajectory-Coupled Multimodal Flow Matching for Incomplete Modality Learning](https://2026.acmmm.org/site/technical-programme.html) | MM | 2026 | N/A |
| [MissLDM: A Missing-aware Latent Diffusion Model for Accelerated Multi-Contrast MRI with Incomplete Modalities](https://2026.acmmm.org/site/technical-programme.html) | MM | 2026 | N/A |
| [Posterior Samplings are Missing Modalities Generators for Medical Image Translation](https://arxiv.org/abs/2607.18763) | ECCV | 2026 | N/A |
| [HiTF: A Hippocampal-Thalamic Function-Inspired Framework for Robust Multimodal Sentiment Analysis with Incomplete Data](https://doi.org/10.1145/3770855.3818011) | KDD | 2026 | N/A |
| [DEAR: Distributional Error-Aware Reliability for Robust Multimodal Sentiment Analysis with Missing Modalities](https://aclanthology.org/2026.findings-acl.1517.pdf) | ACL Findings | 2026 | N/A |
| [Uncertainty-Calibrated Elastic Alignment for Multimodal Sentiment Analysis with Missing Modalities](https://aclanthology.org/2026.findings-acl.260.pdf) | ACL Findings | 2026 | N/A |
| [Beyond Missing Modalities: Hypergraph Conditioned Diffusion for Uncertainty-Aware Multimodal Emotion Recognition](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Beyond_Missing_Modalities_Hypergraph_Conditioned_Diffusion_for_Uncertainty-Aware_Multimodal_Emotion_CVPR_2026_paper.pdf) | CVPR | 2026 | N/A |
| [Characterizing the Predictive Impact of Modalities with Supervised Latent-Variable Modeling](https://arxiv.org/pdf/2602.16979) | ICML | 2026 | N/A |
| [LIMSSR: LLM-Driven Sequence-to-Score Reasoning under Training-Time Incomplete Multimodal Observations](https://icml.cc/virtual/2026/poster/66773) | ICML | 2026 | N/A |
| [Calibrated Multimodal Representation Learning with Missing Modalities](https://icml.cc/virtual/2026/poster/66039) | ICML | 2026 | N/A |
| [API: Adaptive Prototype Imputation for Incomplete Multimodal Sentiment Analysis](https://icml.cc/virtual/2026/poster/64448) | ICML | 2026 | N/A |
| [RAG4DMC: Retrieval-Augmented Generation for Data-Level Modality Completion](https://openreview.net/pdf?id=6LA7KDjNsy) | ICLR | 2026 | N/A |
| [Inference-Time Dynamic Modality Selection for Incomplete Multimodal Classification](https://openreview.net/pdf?id=PWhDUWRVhM) | ICLR | 2026 | [![Stars](https://img.shields.io/github/stars/siyi-wind/DyMo.svg?style=social&label=Star)](https://github.com/siyi-wind/DyMo) |
| [Sample-specific Modality Diagnosis and Cross-modal Enhancement for Incomplete Multimodal Representations](https://ojs.aaai.org/index.php/AAAI/article/view/39102) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/js257/SMCIR.svg?style=social&label=Star)](https://github.com/js257/SMCIR) |
| [TMDC: A Two-Stage Modality Denoising and Complementation Framework for Multimodal Sentiment Analysis with Missing and Noisy Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/37212) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/YetZzzzzz/TMDC.svg?style=social&label=Star)](https://github.com/YetZzzzzz/TMDC) |
| [Recovering Coherent Affective Patterns: Addressing Modality Missing in Multimodal Sentiment Analysis](https://ojs.aaai.org/index.php/AAAI/article/view/39349) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/Taylor-HHT/RECAP-MSA.svg?style=social&label=Star)](https://github.com/Taylor-HHT/RECAP-MSA) |
| [Tackling Dual-stage Missing Modalities in Brain Tumor Segmentation via Robust Modality Reconstruction and Prompt-guided Modality Adaptation](https://ojs.aaai.org/index.php/AAAI/article/view/38334) | AAAI | 2026 | N/A |
| [MCMoE: Completing Missing Modalities with Mixture of Experts for Incomplete Multimodal Action Quality Assessment](https://ojs.aaai.org/index.php/AAAI/article/view/38104) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/XuHuangbiao/MCMoE.svg?style=social&label=Star)](https://github.com/XuHuangbiao/MCMoE) |
| [OMG-Agent: Toward Robust Missing Modality Generation with Decoupled Coarse-to-Fine Agentic Workflows](https://arxiv.org/pdf/2602.04144) | AAAI | 2026 | N/A |
| [Every Measurement, Every Direction, All at Once: Multimodal Flow Matching for Molecules and Spectra](https://nips.cc/virtual/2026/poster/153741) | NeurIPS | 2026 | N/A |
| [Any2Any: Unified Arbitrary Modality Translation for Remote Sensing](https://icml.cc/virtual/2026/poster/66068) | ICML | 2026 | N/A |
| [FlowBind: Efficient Any-to-Any Generation with Bidirectional Flows](https://iclr.cc/virtual/2026/poster/10011318) | ICLR | 2026 | N/A |
| [OmniField: Conditioned Neural Fields for Robust Multimodal Spatiotemporal Learning](https://iclr.cc/virtual/2026/poster/10009104) | ICLR | 2026 | N/A |
| [Missing No More: Dictionary-Guided Cross-Modal Image Fusion under Missing Infrared](https://cvpr.thecvf.com/virtual/2026/poster/37251) | CVPR | 2026 | N/A |
| [ProM3E: Probabilistic Masked MultiModal Embedding Model for Ecology](https://cvpr.thecvf.com/virtual/2026/poster/36372) | CVPR | 2026 | N/A |
| [Efficient Modality Translation via Arbitrary Conditioning and Wasserstein Regularization](https://ojs.aaai.org/index.php/AAAI/article/view/39795) | AAAI | 2026 | N/A |
| [Generating-Filtering-Ranking: A Three-Stage MultiModal Data Augmentation Framework Under Partial Modality Missing](https://ojs.aaai.org/index.php/AAAI/article/view/37496) | AAAI | 2026 | N/A |
| [Multimodal Gaussian Mixture Variational Autoencoder with Consistency Regularizations](https://ojs.aaai.org/index.php/AAAI/article/view/37302) | AAAI | 2026 | N/A |
| [Unbiased Missing-modality Multimodal Learning](https://openaccess.thecvf.com/content/ICCV2025/papers/Dai_Unbiased_Missing-modality_Multimodal_Learning_ICCV_2025_paper.pdf) | ICCV | 2025 | N/A |
| [Knowledge Bridger: Towards Training-Free Missing Modality Completion](https://openaccess.thecvf.com/content/CVPR2025/papers/Ke_Knowledge_Bridger_Towards_Training-Free_Missing_Modality_Completion_CVPR_2025_paper.pdf) | CVPR | 2025 | [![Stars](https://img.shields.io/github/stars/Guanzhou-Ke/Knowledge-Bridger.svg?style=social&label=Star)](https://github.com/Guanzhou-Ke/Knowledge-Bridger) |
| [CyIN: Cyclic Informative Latent Space for Bridging Complete and Incomplete Multimodal Learning](https://openreview.net/pdf?id=feuFyonHks) | NeurIPS | 2025 | [![Stars](https://img.shields.io/github/stars/RH-Lin/CyIN.svg?style=social&label=Star)](https://github.com/RH-Lin/CyIN) |
| [IMOL: Incomplete-Modality-Tolerant Learning for Multi-Domain Fake News Video Detection](https://aclanthology.org/2025.acl-long.1494.pdf) | ACL | 2025 | [![Stars](https://img.shields.io/github/stars/zzeng1998/IMOL_misinformation.svg?style=social&label=Star)](https://github.com/zzeng1998/IMOL_misinformation) |
| [Generating with Fairness: A Modality-Diffused Counterfactual Framework for Incomplete Multimodal Recommendations](https://dl.acm.org/doi/abs/10.1145/3696410.3714606) | WWW | 2025 | [![Stars](https://img.shields.io/github/stars/JinLi-i/MoDiCF.svg?style=social&label=Star)](https://github.com/JinLi-i/MoDiCF) |
| [FedMobile: Enabling Knowledge Contribution-aware Multi-modal Federated Learning with Incomplete Modalities](https://dl.acm.org/doi/abs/10.1145/3696410.3714623) | WWW | 2025 | N/A |
| [Cross-Modal Alignment via Variational Copula Modelling](https://icml.cc/virtual/2025/poster/46358) | ICML | 2025 | N/A |
| [The Power of Context: How Multimodality Improves Image Super-Resolution](https://cvpr.thecvf.com/virtual/2025/poster/32617) | CVPR | 2025 | N/A |
| [Multimodal Variational Autoencoder: A Barycentric View](https://ojs.aaai.org/index.php/AAAI/article/view/34209) | AAAI | 2025 | N/A |
| [Modality-missing RGBT Tracking: Invertible Prompt Learning and High-quality Benchmarks](https://link.springer.com/article/10.1007/s11263-024-02311-4) | IJCV | 2025 | [![Stars](https://img.shields.io/github/stars/Alexadlu/Modality-missing-RGBT-Tracking.svg?style=social&label=Star)](https://github.com/Alexadlu/Modality-missing-RGBT-Tracking) |
| [Feature Hallucination for Self-supervised Action Recognition](https://link.springer.com/article/10.1007/s11263-025-02513-4) | IJCV | 2025 | N/A |
| [Learning to Generalize Heterogeneous Representation for Cross-Modality Image Synthesis via Multiple Domain Interventions](https://link.springer.com/article/10.1007/s11263-025-02381-y) | IJCV | 2025 | N/A |
| [Learning Trimodal Relation for Audio-Visual Question Answering with Missing Modality](https://arxiv.org/pdf/2407.16171) | ECCV | 2024 | [![Stars](https://img.shields.io/github/stars/VisualAIKHU/Missing-AVQA.svg?style=social&label=Star)](https://github.com/VisualAIKHU/Missing-AVQA) |
| [A Flexible Generative Model for Heterogeneous Tabular EHR with Missing Modality](https://openreview.net/pdf?id=W2tCmRrj7H) | ICLR | 2024 | N/A |
| [LDS2AE: Local Diffusion Shared-Specific Autoencoder for Multimodal Remote Sensing Image Classification with Arbitrary Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/29391) | AAAI | 2024 | [![Stars](https://img.shields.io/github/stars/Jiahuiqu/LDS2AE.svg?style=social&label=Star)](https://github.com/Jiahuiqu/LDS2AE) |
| [Toward Robust Incomplete Multimodal Sentiment Analysis via Hierarchical Representation Learning](https://arxiv.org/pdf/2411.02793) | NeurIPS | 2024 | N/A |
| [Towards Robust Multimodal Sentiment Analysis with Incomplete Data](https://arxiv.org/pdf/2409.20012) | NeurIPS | 2024 | [![Stars](https://img.shields.io/github/stars/Haoyu-ha/LNLN.svg?style=social&label=Star)](https://github.com/Haoyu-ha/LNLN) |
| [Diffusion Model for Robust Multi-Sensor Fusion in 3D Object Detection and BEV Segmentation](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/8562_ECCV_2024_paper.php) | ECCV | 2024 | N/A |
| [Visual Hallucination Elevates Speech Recognition](https://ojs.aaai.org/index.php/AAAI/article/view/29926) | AAAI | 2024 | N/A |
| [Distribution-Consistent Modal Recovering for Incomplete Multimodal Learning](https://openaccess.thecvf.com/content/ICCV2023/papers/Wang_Distribution-Consistent_Modal_Recovering_for_Incomplete_Multimodal_Learning_ICCV_2023_paper.pdf) | ICCV | 2023 | [![Stars](https://img.shields.io/github/stars/mdswyz/DiCMoR.svg?style=social&label=Star)](https://github.com/mdswyz/DiCMoR) |
| [Contrastive Intra- and Inter-Modality Generation for Enhancing Incomplete Multimedia Recommendation](https://dl.acm.org/doi/10.1145/3581783.3612362) | MM | 2023 | N/A |
| [Towards Good Practices for Missing Modality Robust Action Recognition](https://ojs.aaai.org/index.php/AAAI/article/view/25378) | AAAI | 2023 | [![Stars](https://img.shields.io/github/stars/sangminwoo/ActionMAE.svg?style=social&label=Star)](https://github.com/sangminwoo/ActionMAE) |
| [Incomplete Multimodality-Diffused Emotion Recognition](https://proceedings.neurips.cc/paper_files/paper/2023/file/372cb7805eaccb2b7eed641271a30eec-Paper-Conference.pdf) | NeurIPS | 2023 | [![Stars](https://img.shields.io/github/stars/mdswyz/IMDer.svg?style=social&label=Star)](https://github.com/mdswyz/IMDer) |
| [GCNet: Graph Completion Network for Incomplete Multimodal Learning in Conversation](https://ieeexplore.ieee.org/abstract/document/10008078/) | TPAMI | 2023 | [![Stars](https://img.shields.io/github/stars/zeroQiaoba/GCNet.svg?style=social&label=Star)](https://github.com/zeroQiaoba/GCNet) |
| [Client-Adaptive Cross-Model Reconstruction Network for Modality-Incomplete Multimodal Federated Learning](https://dl.acm.org/doi/10.1145/3581783.3611757) | MM | 2023 | N/A |
| [AutoEncoder-Driven Multimodal Collaborative Learning for Medical Image Synthesis](https://link.springer.com/article/10.1007/s11263-023-01791-0) | IJCV | 2023 | [![Stars](https://img.shields.io/github/stars/bcaosudo/AE-GAN.svg?style=social&label=Star)](https://github.com/bcaosudo/AE-GAN) |
| [M3Care: Learning with Missing Modalities in Multimodal Healthcare Data](https://dl.acm.org/doi/10.1145/3534678.3539388) | KDD | 2022 | [![Stars](https://img.shields.io/github/stars/choczhang/M3Care.svg?style=social&label=Star)](https://github.com/choczhang/M3Care) |
| [Missing Modality Imagination Network for Emotion Recognition with Uncertain Missing Modalities](https://aclanthology.org/2021.acl-long.203.pdf) | ACL | 2021 | [![Stars](https://img.shields.io/github/stars/AIM3-RUC/MMIN.svg?style=social&label=Star)](https://github.com/AIM3-RUC/MMIN) |
| [SMIL: Multimodal Learning with Severely Missing Modality](https://ojs.aaai.org/index.php/AAAI/article/view/16330) | AAAI | 2021 | [![Stars](https://img.shields.io/github/stars/mengmenm/SMIL.svg?style=social&label=Star)](https://github.com/mengmenm/SMIL) |
| [Deep Adversarial Learning for Multi-Modality Missing Data Completion](https://dl.acm.org/doi/pdf/10.1145/3219819.3219963) | KDD | 2018 | [![Stars](https://img.shields.io/github/stars/divelab/completion.svg?style=social&label=Star)](https://github.com/divelab/completion) |
| [Semi-supervised Deep Generative Modelling of Incomplete Multi-Modality Emotional Data](https://dl.acm.org/doi/10.1145/3240508.3240528) | MM | 2018 | N/A |
| [Missing Modalities Imputation via Cascaded Residual Autoencoder](https://openaccess.thecvf.com/content_cvpr_2017/papers/Tran_Missing_Modalities_Imputation_CVPR_2017_paper.pdf) | CVPR | 2017 | [![Stars](https://img.shields.io/github/stars/tranluan/CRA.svg?style=social&label=Star)](https://github.com/tranluan/CRA) |

<a id="multimodal-shared-representation-learning-methods"></a>
### 🔗 Multimodal Shared Representation Learning Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale](https://neurips.cc/virtual/2026/poster/153008) | NeurIPS | 2026 | N/A |
| [Single-Pass Evidence Measurement for Interpretable and Uncertainty-Aware Multimodal Face Anti-Spoofing](https://neurips.cc/virtual/2026/poster/148148) | NeurIPS | 2026 | N/A |
| [FedTaste: Topology-Aware Structural Transfer for Multimodal Federated Learning with Missing Modalities](https://arxiv.org/abs/2607.23245) | MM | 2026 | N/A |
| [Cross-Modal Semantic Hub Induced Pre-training for Incomplete Multimodal Graphs](https://2026.acmmm.org/site/technical-programme.html) | MM | 2026 | N/A |
| [Progressive Representation Learning for Multimodal Sentiment Analysis with Incomplete Modalities](https://arxiv.org/abs/2603.09111) | ECCV | 2026 | N/A |
| [LAUA: Handling Missing Modalities and Unpaired Data in Multimodal Federated Learning](https://doi.org/10.1145/3770855.3817772) | KDD | 2026 | N/A |
| [Uni-Encoder Meets Multi-Encoders: Representation Before Fusion for Brain Tumor Segmentation with Missing Modalities](https://openaccess.thecvf.com/content/CVPR2026/papers/Song_Uni-Encoder_Meets_Multi-Encoders_Representation_Before_Fusion_for_Brain_Tumor_Segmentation_CVPR_2026_paper.pdf) | CVPR | 2026 | [![Stars](https://img.shields.io/github/stars/Hooorace-S/UniME.svg?style=social&label=Star)](https://github.com/Hooorace-S/UniME) |
| [SiMO: Single-Modality-Operable Multimodal Collaborative Perception](https://openreview.net/pdf?id=h0iRgjTmVs) | ICLR | 2026 | [![Stars](https://img.shields.io/github/stars/dempsey-wen/SiMO.svg?style=social&label=Star)](https://github.com/dempsey-wen/SiMO) |
| [TMDC: A Two-Stage Modality Denoising and Complementation Framework for Multimodal Sentiment Analysis with Missing and Noisy Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/37212) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/YetZzzzzz/TMDC.svg?style=social&label=Star)](https://github.com/YetZzzzzz/TMDC) |
| [Binding Multiple Modalities via Multimodal Wasserstein Barycenter](https://nips.cc/virtual/2026/poster/149098) | NeurIPS | 2026 | N/A |
| [Semantic Freedom Bottleneck for Domain-Generalized Multimodal Face Anti-Spoofing](https://nips.cc/virtual/2026/poster/148641) | NeurIPS | 2026 | N/A |
| [GeoEvo: Identity-Aware Potential Game with Geometric Evolution for Personalized Multimodal Federated Learning](https://icml.cc/virtual/2026/poster/63496) | ICML | 2026 | N/A |
| [UrbanFusion: Stochastic Multimodal Fusion for Contrastive Learning of Robust Spatial Representations](https://icml.cc/virtual/2026/poster/65596) | ICML | 2026 | N/A |
| [Multi-Modal Image Fusion via Intervention-Stable Feature Learning](https://cvpr.thecvf.com/virtual/2026/poster/38159) | CVPR | 2026 | N/A |
| [OmniVGGT: Omni-Modality Driven Visual Geometry Grounded Transformer](https://cvpr.thecvf.com/virtual/2026/poster/39518) | CVPR | 2026 | N/A |
| [Multimodal Graph Representation Learning over Arbitrary Sets of Modalities](https://openaccess.thecvf.com/content/WACV2026/html/Patapati_Multimodal_Graph_Representation_Learning_over_Arbitrary_Sets_of_Modalities_WACV_2026_paper.html) | WACV | 2026 | N/A |
| [CL-DMDF: Dynamic Multimodal Data Fusion Model Based on Contrastive Learning](https://ojs.aaai.org/index.php/AAAI/article/view/38530) | AAAI | 2026 | N/A |
| [Sample Weighted Incomplete Multimodal Clustering Based on Graph Coarsening Label Extraction](https://ojs.aaai.org/index.php/AAAI/article/view/39575) | AAAI | 2026 | N/A |
| [Proxy-Driven Robust Multimodal Sentiment Analysis with Incomplete Data](https://aclanthology.org/2025.acl-long.1075.pdf) | ACL | 2025 | N/A |
| [T2DR: A Two-Tier Deficiency-Resistant Framework for Incomplete Multimodal Learning](https://aclanthology.org/2025.findings-acl.452.pdf) | ACL Findings | 2025 | [![Stars](https://img.shields.io/github/stars/LH019/T2DR.svg?style=social&label=Star)](https://github.com/LH019/T2DR) |
| [Learning Reconfigurable Representations for Multimodal Federated Learning with Missing Data](https://nips.cc/virtual/2025/poster/115784) | NeurIPS | 2025 | N/A |
| [A Closer Look at Multimodal Representation Collapse](https://icml.cc/virtual/2025/poster/45060) | ICML | 2025 | N/A |
| [DrFuse: Learning Disentangled Representation for Clinical Multi-Modal Fusion with Missing Modality and Modal Inconsistency](https://ojs.aaai.org/index.php/AAAI/article/view/29578) | AAAI | 2024 | [![Stars](https://img.shields.io/github/stars/dorothy-yao/drfuse.svg?style=social&label=Star)](https://github.com/dorothy-yao/drfuse) |
| [Contrasting with Symile: Simple Model-Agnostic Representation Learning for Unlimited Modalities](https://nips.cc/virtual/2024/poster/96372) | NeurIPS | 2024 | N/A |
| [Multimodal Representation Learning by Alternating Unimodal Adaptation](https://cvpr.thecvf.com/virtual/2024/poster/31623) | CVPR | 2024 | N/A |
| [Centering the Value of Every Modality: Towards Efficient and Resilient Modality-agnostic Semantic Segmentation](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/8704_ECCV_2024_paper.php) | ECCV | 2024 | N/A |
| [Decoupling Common and Unique Representations for Multimodal Self-supervised Learning](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/4236_ECCV_2024_paper.php) | ECCV | 2024 | N/A |
| [Learning Modality-agnostic Representation for Semantic Segmentation from Any Modalities](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/4978_ECCV_2024_paper.php) | ECCV | 2024 | N/A |
| [Robust Multimodal Learning via Representation Decoupling](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/5817_ECCV_2024_paper.php) | ECCV | 2024 | N/A |
| [Integrated Heterogeneous Graph Attention Network for Incomplete Multi-modal Clustering](https://link.springer.com/article/10.1007/s11263-024-02066-y) | IJCV | 2024 | [![Stars](https://img.shields.io/github/stars/yxjdarren/IHGAT.svg?style=social&label=Star)](https://github.com/yxjdarren/IHGAT) |
| [Multi-Modal Learning with Missing Modality via Shared-Specific Feature Modelling](https://openaccess.thecvf.com/content/CVPR2023/papers/Wang_Multi-Modal_Learning_With_Missing_Modality_via_Shared-Specific_Feature_Modelling_CVPR_2023_paper.pdf) | CVPR | 2023 | [![Stars](https://img.shields.io/github/stars/billhhh/ShaSpec.svg?style=social&label=Star)](https://github.com/billhhh/ShaSpec) |
| [Rethinking Missing Modality Learning: From a Decoding View](https://dl.acm.org/doi/10.1145/3581783.3612291) | MM | 2023 | N/A |
| [SimMMDG: A Simple and Effective Framework for Multi-modal Domain Generalization](https://nips.cc/virtual/2023/poster/71648) | NeurIPS | 2023 | N/A |
| [Delivering Arbitrary-Modal Semantic Segmentation](https://cvpr.thecvf.com/virtual/2023/poster/22543) | CVPR | 2023 | N/A |
| [Found in Translation: Learning Robust Joint Representations by Cyclic Translations between Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/4666) | AAAI | 2019 | [![Stars](https://img.shields.io/github/stars/hainow/MCTN.svg?style=social&label=Star)](https://github.com/hainow/MCTN) |

<a id="teacher-student-distillation-and-alignment-methods"></a>
### 🎓 Teacher-Student Distillation and Alignment Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [FreDRec: Frequency-Decoupled Knowledge Distillation for Multimodal Recommendation in Missing Modalities Scenarios](https://neurips.cc/virtual/2026/poster/154805) | NeurIPS | 2026 | N/A |
| [FuseAdapt: Parameter-Efficient Multimodal Fusion for Semantic Segmentation with Missing Modalities](https://neurips.cc/virtual/2026/poster/152520) | NeurIPS | 2026 | N/A |
| [No Free Alignment: Observability-Aware Alignment for Multimodal Heterogeneous Learning](https://neurips.cc/virtual/2026/poster/153751) | NeurIPS | 2026 | N/A |
| [Modality Disentangled Learning for Incomplete Multimodal Emotion Recognition: A Primitive Memory Distillation Perspective](https://aclanthology.org/2026.findings-emnlp.2220.pdf) | EMNLP Findings | 2026 | N/A |
| [Compass: Degradation-Simulated Reciprocal Learning with Lightweight Needle RWKV for Multimodal Crack Segmentation under Missing Modalities](https://arxiv.org/abs/2608.03559) | MM | 2026 | [![Stars](https://img.shields.io/github/stars/Karl1109/Compass.svg?style=social&label=Star)](https://github.com/Karl1109/Compass) |
| [Alignment-Free Multi-Modality Large-Small Model Bidirectional Collaboration with Missing Modality](https://doi.org/10.1145/3770855.3817904) | KDD | 2026 | N/A |
| [Towards Unified Vision-Language Models with Incomplete Multi-Modal Inputs](https://ojs.aaai.org/index.php/AAAI/article/view/37387) | AAAI | 2026 | N/A |
| [Towards Robust Multi-Modal Semantic Segmentation with Teacher-Student Framework and Hybrid Prototype Distillation](https://cvpr.thecvf.com/virtual/2026/poster/39865) | CVPR | 2026 | N/A |
| [CMAD: Correlation-Aware and Modalities-Aware Distillation for Multimodal Sentiment Analysis with Missing Modalities](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhuang_CMAD_Correlation-Aware_and_Modalities-Aware_Distillation_for_Multimodal_Sentiment_Analysis_with_ICCV_2025_paper.pdf) | ICCV | 2025 | [![Stars](https://img.shields.io/github/stars/YetZzzzzz/CMAD.svg?style=social&label=Star)](https://github.com/YetZzzzzz/CMAD) |
| [OGP-Net: Optical Guidance Meets Pixel-Level Contrastive Distillation for Robust Multi-Modal and Missing Modality Segmentation](https://ojs.aaai.org/index.php/AAAI/article/view/32743) | AAAI | 2025 | N/A |
| [CAML: Collaborative Auxiliary Modality Learning for Multi-Agent Systems](https://nips.cc/virtual/2025/poster/118277) | NeurIPS | 2025 | N/A |
| [XTrack: Multimodal Training Boosts RGB-X Video Object Trackers](https://openaccess.thecvf.com/content/ICCV2025/html/Tan_XTrack_Multimodal_Training_Boosts_RGB-X_Video_Object_Trackers_ICCV_2025_paper.html) | ICCV | 2025 | N/A |
| [Multimodal Patient Representation Learning with Missing Modalities and Labels](https://openreview.net/pdf?id=Je5SHCKpPa) | ICLR | 2024 | [![Stars](https://img.shields.io/github/stars/zzachw/MUSE.svg?style=social&label=Star)](https://github.com/zzachw/MUSE) |
| [Correlation-Decoupled Knowledge Distillation for Multimodal Sentiment Analysis with Incomplete Modalities](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_Correlation-Decoupled_Knowledge_Distillation_for_Multimodal_Sentiment_Analysis_with_Incomplete_Modalities_CVPR_2024_paper.pdf) | CVPR | 2024 | N/A |
| [MaskMentor: Unlocking the Potential of Masked Self-Teaching for Missing Modality RGB-D Semantic Segmentation](https://openreview.net/pdf?id=j520wKxnf6) | MM | 2024 | N/A |
| [A Unified Self-Distillation Framework for Multimodal Sentiment Analysis with Uncertain Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/28871) | AAAI | 2024 | N/A |
| [Probabilistic Conformal Distillation for Enhancing Missing Modality Robustness](https://openreview.net/pdf?id=AVrGtVrx10) | NeurIPS | 2024 | [![Stars](https://img.shields.io/github/stars/mxchen-mc/PCD.svg?style=social&label=Star)](https://github.com/mxchen-mc/PCD) |
| [A Study of Dropout-Induced Modality Bias on Robustness to Missing Video Frames for Audio-Visual Speech Recognition](https://cvpr.thecvf.com/virtual/2024/poster/31473) | CVPR | 2024 | N/A |
| [MMANet: Margin-aware Distillation and Modality-aware Regularization for Incomplete Multimodal Learning](https://openaccess.thecvf.com/content/CVPR2023/papers/Wei_MMANet_Margin-Aware_Distillation_and_Modality-Aware_Regularization_for_Incomplete_Multimodal_Learning_CVPR_2023_paper.pdf) | CVPR | 2023 | [![Stars](https://img.shields.io/github/stars/shicaiwei123/MMANet.svg?style=social&label=Star)](https://github.com/shicaiwei123/MMANet) |
| [MissModal: Increasing Robustness to Missing Modality in Multimodal Sentiment Analysis](https://aclanthology.org/2023.tacl-1.94.pdf) | TACL | 2023 | [![Stars](https://img.shields.io/github/stars/RH-Lin/MissModal.svg?style=social&label=Star)](https://github.com/RH-Lin/MissModal) |
| [Leveraging Contrastive Learning and Knowledge Distillation for Incomplete Modality Rumor Detection](https://aclanthology.org/2023.findings-emnlp.900/) | EMNLP | 2023 | N/A |
| [Multimodal Learning with Incomplete Modalities by Knowledge Distillation](https://dl.acm.org/doi/10.1145/3394486.3403234) | KDD | 2020 | [![Stars](https://img.shields.io/github/stars/illidanlab/incomplete-multimodal-kd.svg?style=social&label=Star)](https://github.com/illidanlab/incomplete-multimodal-kd) |

<a id="retrieval-augmented-methods"></a>
### 🔎 Retrieval-Augmented Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [Retrieving to Recover: Towards Incomplete Audio-Visual Question Answering via Semantic-consistent Purification](https://aclanthology.org/2026.acl-long.961.pdf) | ACL | 2026 | N/A |
| [RAG4DMC: Retrieval-Augmented Generation for Data-Level Modality Completion](https://openreview.net/pdf?id=6LA7KDjNsy) | ICLR | 2026 | N/A |
| [Adaptive Graph Attention Based Discrete Hashing for Incomplete Cross-modal Retrieval](https://ojs.aaai.org/index.php/AAAI/article/view/40067) | AAAI | 2026 | N/A |
| [Causality-Aligned Semantic Recovery for Incomplete Cross-Modal Retrieval](https://ojs.aaai.org/index.php/AAAI/article/view/39090) | AAAI | 2026 | N/A |
| [MiMIC: Mitigating Visual Modality Collapse in Universal Multimodal Retrieval While Avoiding Semantic Misalignment](https://aclanthology.org/2026.findings-acl.158/) | ACL Findings | 2026 | N/A |
| [Retrieval-Augmented Dynamic Prompt Tuning for Incomplete Multimodal Learning](https://ojs.aaai.org/index.php/AAAI/article/view/33984) | AAAI | 2025 | [![Stars](https://img.shields.io/github/stars/Jian-Lang/RAGPT.svg?style=social&label=Star)](https://github.com/Jian-Lang/RAGPT) |
| [REDEEMing Modality Information Loss: Retrieval-Guided Conditional Generation for Severely Modality Missing Learning](https://dl.acm.org/doi/10.1145/3711896.3737101) | KDD | 2025 | [![Stars](https://img.shields.io/github/stars/Jian-Lang/REDEEM.svg?style=social&label=Star)](https://github.com/Jian-Lang/REDEEM) |
| [MissRAG: Addressing the Missing Modality Challenge in Multimodal Large Language Models](https://openaccess.thecvf.com/content/ICCV2025/papers/Pipoli_MissRAG_Addressing_the_Missing_Modality_Challenge_in_Multimodal_Large_Language_ICCV_2025_paper.pdf) | ICCV | 2025 | [![Stars](https://img.shields.io/github/stars/aimagelab/MissRAG.svg?style=social&label=Star)](https://github.com/aimagelab/MissRAG) |
| [IMOL: Incomplete-Modality-Tolerant Learning for Multi-Domain Fake News Video Detection](https://aclanthology.org/2025.acl-long.1494.pdf) | ACL | 2025 | [![Stars](https://img.shields.io/github/stars/zzeng1998/IMOL_misinformation.svg?style=social&label=Star)](https://github.com/zzeng1998/IMOL_misinformation) |

<a id="mixture-of-experts-methods"></a>
### 📊 Mixture-of-Experts Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [VCR: Learning Valid Contextual Representation for Incomplete Wearable Signals](https://neurips.cc/virtual/2026/poster/155491) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/yuxuanweng/VCR.svg?style=social&label=Star)](https://github.com/yuxuanweng/VCR) |
| [LEO-Fuse: A Modality- and Task-Agnostic Universal Framework for Multimodal Human Sensing](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7588.pdf) | ECCV | 2026 | N/A |
| [Adaptive Hierarchical Representation Alliance for Multimodal Learning](https://aclanthology.org/2026.findings-emnlp.1014.pdf) | EMNLP Findings | 2026 | N/A |
| [Residual-Guided Expert Specialization for Incomplete Multimodal Learning](https://arxiv.org/abs/2606.30355) | ECCV | 2026 | [![Stars](https://img.shields.io/github/stars/seunghub/MARS.svg?style=social&label=Star)](https://github.com/seunghub/MARS) |
| [CaM-HG: Causal-Enhanced MoE and Hypergraphs Network for Incomplete Multimodal Emotion Recognition in Conversations](https://aclanthology.org/2026.findings-acl.813.pdf) | ACL Findings | 2026 | N/A |
| [QA-MoE: Towards a Continuous Reliability Spectrum with Quality-Aware Mixture of Experts for Robust Multimodal Sentiment Analysis](https://aclanthology.org/2026.acl-long.1461.pdf) | ACL | 2026 | N/A |
| [CP-IMoE: Collaborative Prompt-Guided Interactive Mixture-of-Experts for Incomplete Multimodal Learning](https://openaccess.thecvf.com/content/CVPR2026F/papers/Li_CP-IMoE_Collaborative_Prompt-Guided_Interactive_Mixture-of-Experts_for_Incomplete_Multimodal_Learning_CVPRF_2026_paper.pdf) | CVPR Findings | 2026 | [![Stars](https://img.shields.io/github/stars/lijing-coder/CP-IMoE.svg?style=social&label=Star)](https://github.com/lijing-coder/CP-IMoE) |
| [Taming Cascaded Mixture-of-Experts for Modality-missing Multi-modal Salient Object Detection](https://ojs.aaai.org/index.php/AAAI/article/view/37959) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/Angknpng/CMoE.svg?style=social&label=Star)](https://github.com/Angknpng/CMoE) |
| [MCMoE: Completing Missing Modalities with Mixture of Experts for Incomplete Multimodal Action Quality Assessment](https://ojs.aaai.org/index.php/AAAI/article/view/38104) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/XuHuangbiao/MCMoE.svg?style=social&label=Star)](https://github.com/XuHuangbiao/MCMoE) |
| [MM-Spectrum: Multimodal Multi-spectral Molecular Structural Elucidation with a Stable MoE Framework](https://icml.cc/virtual/2026/poster/63307) | ICML | 2026 | N/A |
| [Rethinking Gating Mechanism in Sparse MoE: Handling Arbitrary Modality Inputs with Confidence-Guided Gate](https://icml.cc/virtual/2026/poster/63360) | ICML | 2026 | N/A |
| [Unified Multimodal Visual Tracking with Dual Mixture-of-Experts](https://icml.cc/virtual/2026/poster/65333) | ICML | 2026 | N/A |
| [Capturing Dynamic User Interests Under Modality Imbalance for Multimodal Sequential Recommendation](https://ojs.aaai.org/index.php/AAAI/article/view/38544) | AAAI | 2026 | N/A |
| [SimMLM: A Simple Framework for Multi-modal Learning with Missing Modality](https://openaccess.thecvf.com/content/ICCV2025/papers/Li_SimMLM_A_Simple_Framework_for_Multi-modal_Learning_with_Missing_Modality_ICCV_2025_paper.pdf) | ICCV | 2025 | [![Stars](https://img.shields.io/github/stars/LezJ/SimMLM.svg?style=social&label=Star)](https://github.com/LezJ/SimMLM) |
| [Multimodal Emotion Recognition with Missing Modality via a Unified Multi-task Pre-training Framework](https://dl.acm.org/doi/10.1145/3746027.3755459) | MM | 2025 | [![Stars](https://img.shields.io/github/stars/iiieeeve/UMAP.svg?style=social&label=Star)](https://github.com/iiieeeve/UMAP) |
| [Resilient Sensor Fusion Under Adverse Sensor Failures via Multi-Modal Expert Fusion](https://cvpr.thecvf.com/virtual/2025/poster/34097) | CVPR | 2025 | N/A |
| [FuseMoE: Mixture-of-Experts Transformers for Fleximodal Fusion](https://proceedings.neurips.cc/paper_files/paper/2024/file/7d62a85ebfed2f680eb5544beae93191-Paper-Conference.pdf) | NeurIPS | 2024 | [![Stars](https://img.shields.io/github/stars/aaronhan223/FuseMoE.svg?style=social&label=Star)](https://github.com/aaronhan223/FuseMoE) |
| [Flex-MoE: Modeling Arbitrary Modality Combination via the Flexible Mixture-of-Experts](https://proceedings.neurips.cc/paper_files/paper/2024/file/b2f2af5403042b1344f4e93b35fb67d9-Paper-Conference.pdf) | NeurIPS | 2024 | [![Stars](https://img.shields.io/github/stars/UNITES-Lab/flex-moe.svg?style=social&label=Star)](https://github.com/UNITES-Lab/flex-moe) |
| [Leveraging Knowledge of Modality Experts for Incomplete Multimodal Learning](https://openreview.net/pdf?id=Gt3a8A1wLg) | MM | 2024 | [![Stars](https://img.shields.io/github/stars/wxxv/MoMKE.svg?style=social&label=Star)](https://github.com/wxxv/MoMKE) |
| [Mixtures of Experts for Audio-Visual Learning](https://nips.cc/virtual/2024/poster/95106) | NeurIPS | 2024 | N/A |

<a id="modality-enhancement-learning-methods"></a>
### ⚖️ Modality Enhancement Learning Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [Alignment is Not Enough: Subset-Conditioned Boundary Compensation under Missing Modalities](https://neurips.cc/virtual/2026/poster/151551) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/Js183/SCBC.svg?style=social&label=Star)](https://github.com/Js183/SCBC) |
| [BRACE: Bipolar Reference-Aware Calibration and Estimation for Incomplete Multimodal Learning](https://neurips.cc/virtual/2026/poster/150021) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/Js183/BRACE.svg?style=social&label=Star)](https://github.com/Js183/BRACE) |
| [Do More Modalities Always Help? A Geometric Perspective on Missing-Modality Robustness](https://neurips.cc/virtual/2026/poster/153401) | NeurIPS | 2026 | N/A |
| [General Incomplete Multimodal Learning via Dynamic Quality Perception](https://arxiv.org/abs/2607.06943) | ECCV | 2026 | [![Stars](https://img.shields.io/github/stars/Yu-Five/GIML.svg?style=social&label=Star)](https://github.com/Yu-Five/GIML) |
| [Not All Modalities at Once: Dynamic Dropout and Bidirectional Fusion for Robust Multi-modal Knowledge Graph Completion](https://aclanthology.org/2026.findings-acl.890.pdf) | ACL Findings | 2026 | [![Stars](https://img.shields.io/github/stars/ferryman-ship/MDBGF.svg?style=social&label=Star)](https://github.com/ferryman-ship/MDBGF) |
| [Anchor-Guided Gradient Alignment for Incomplete Multimodal Learning](https://openaccess.thecvf.com/content/CVPR2026/papers/Guan_Anchor-Guided_Gradient_Alignment_for_Incomplete_Multimodal_Learning_CVPR_2026_paper.pdf) | CVPR | 2026 | N/A |
| [Enhance-then-Balance Modality Collaboration for Robust Multimodal Sentiment Analysis](https://openaccess.thecvf.com/content/CVPR2026/papers/He_Enhance-then-Balance_Modality_Collaboration_for_Robust_Multimodal_Sentiment_Analysis_CVPR_2026_paper.pdf) | CVPR | 2026 | N/A |
| [BALM: A Model-Agnostic Framework for Balanced Multimodal Learning under Imbalanced Missing Rates](https://arxiv.org/pdf/2603.19718) | CVPR | 2026 | [![Stars](https://img.shields.io/github/stars/np4s/BALM_CVPR2026.svg?style=social&label=Star)](https://github.com/np4s/BALM_CVPR2026) |
| [Plug, Play, and Fortify: A Low-Cost Module for Robust Multimodal Image Understanding Models](https://openreview.net/pdf?id=7KluEfmiXG) | ICLR | 2026 | [![Stars](https://img.shields.io/github/stars/a6103121/MWAM.svg?style=social&label=Star)](https://github.com/a6103121/MWAM) |
| [Cross-modal Prompting for Balanced Incomplete Multi-modal Emotion Recognition](https://ojs.aaai.org/index.php/AAAI/article/view/38800) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/WenjueHE/2026-AAAI-ComP.svg?style=social&label=Star)](https://github.com/WenjueHE/2026-AAAI-ComP) |
| [Towards Multimodal Domain Generalization with Few Labels](https://cvpr.thecvf.com/virtual/2026/poster/37960) | CVPR | 2026 | N/A |
| [PROMISE: Prompt-Attentive Hierarchical Contrastive Learning for Robust Cross-Modal Representation with Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/39093) | AAAI | 2026 | N/A |
| [Hyper-Modality Enhancement for Multimodal Sentiment Analysis with Missing Modalities](https://openreview.net/pdf?id=mPOQZMBKaN) | NeurIPS | 2025 | [![Stars](https://img.shields.io/github/stars/YetZzzzzz/HME.svg?style=social&label=Star)](https://github.com/YetZzzzzz/HME) |
| [AlignMamba: Enhancing Multimodal Mamba with Local and Global Cross-modal Alignment](https://cvpr.thecvf.com/virtual/2025/poster/33680) | CVPR | 2025 | N/A |
| [Reducing Unimodal Bias in Multi-Modal Semantic Segmentation with Multi-Scale Functional Entropy Regularization](https://openaccess.thecvf.com/content/ICCV2025/html/Zheng_Reducing_Unimodal_Bias_in_Multi-Modal_Semantic_Segmentation_with_Multi-Scale_Functional_ICCV_2025_paper.html) | ICCV | 2025 | N/A |
| [Mitigating Pervasive Modality Absence Through Multimodal Generalization and Refinement](https://ojs.aaai.org/index.php/AAAI/article/view/34883) | AAAI | 2025 | N/A |
| [RedCore: Relative Advantage Aware Cross-Modal Representation Learning for Missing Modalities with Imbalanced Missing Rates](https://ojs.aaai.org/index.php/AAAI/article/view/29440) | AAAI | 2024 | [![Stars](https://img.shields.io/github/stars/sunjunaimer/RedCore.svg?style=social&label=Star)](https://github.com/sunjunaimer/RedCore) |
| [PASSION: Towards Effective Incomplete Multi-Modal Medical Image Segmentation with Imbalanced Missing Rates](https://dl.acm.org/doi/abs/10.1145/3664647.3681543) | MM | 2024 | [![Stars](https://img.shields.io/github/stars/Jun-Jie-Shi/PASSION.svg?style=social&label=Star)](https://github.com/Jun-Jie-Shi/PASSION) |
| [Gradient-Guided Modality Decoupling for Missing-Modality Robustness](https://ojs.aaai.org/index.php/AAAI/article/view/29474) | AAAI | 2024 | [![Stars](https://img.shields.io/github/stars/HaoWang420/Gradient-guided-Modality-Decoupling.svg?style=social&label=Star)](https://github.com/HaoWang420/Gradient-guided-Modality-Decoupling) |

<a id="continual-missing-modality-learning-methods"></a>
### 🔄 Continual Missing Modality Learning Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [DeLo: Dual Decomposed Low-Rank Experts Collaboration for Continual Missing Modality Learning](https://ojs.aaai.org/index.php/AAAI/article/view/39561) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/Xiwei-web/DeLo.svg?style=social&label=Star)](https://github.com/Xiwei-web/DeLo) |
| [BriMA: Bridged Modality Adaptation for Multi-Modal Continual Action Quality Assessment](https://cvpr.thecvf.com/virtual/2026/poster/39971) | CVPR | 2026 | N/A |
| [Efficient Prompting for Continual Adaptation to Missing Modalities](https://aclanthology.org/2025.naacl-long.219.pdf) | NAACL | 2025 | N/A |
| [Smoothing the Shift: Towards Stable Test-Time Adaptation under Complex Multimodal Noises](https://iclr.cc/virtual/2025/poster/28200) | ICLR | 2025 | N/A |
| [Test-Time Adaptation for Combating Missing Modalities in Egocentric Videos](https://iclr.cc/virtual/2025/poster/31208) | ICLR | 2025 | N/A |
| [Reconstruct before Query: Continual Missing Modality Learning with Decomposed Prompt Collaboration](https://arxiv.org/abs/2403.11373) | arXiv | 2024 | [![Stars](https://img.shields.io/github/stars/Tree-Shu-Zhao/RebQ.pytorch.svg?style=social&label=Star)](https://github.com/Tree-Shu-Zhao/RebQ.pytorch) |

<a id="multimodal-transformer-oriented-methods"></a>
### ⚙️ Multimodal Transformer-oriented Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [AnyMo: Scaling Any-Modality Conditional Motion Generation with Masked Modeling](https://neurips.cc/virtual/2026/poster/153279) | NeurIPS | 2026 | N/A |
| [Hypnos: Learning Generalisable Representations of Sleep Physiology via Next-Token Prediction](https://neurips.cc/virtual/2026/poster/149519) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/joncarter1/hypnos.svg?style=social&label=Star)](https://github.com/joncarter1/hypnos) |
| [AOEPT: Breaking the Implicit Modality-Reduction Bottleneck in Modality Missing Prompt Tuning](https://arxiv.org/abs/2605.24816) | ICML | 2026 | [![Stars](https://img.shields.io/github/stars/Jian-Lang/AOEPT.svg?style=social&label=Star)](https://github.com/Jian-Lang/AOEPT) |
| [SPR: A Structured Prompt Refinement Network for Modality Missing](https://icml.cc/virtual/2026/poster/64804) | ICML | 2026 | N/A |
| [MoRA: Missing Modality Low-Rank Adaptation for Visual Recognition](https://openreview.net/pdf?id=ZgQnIPG4uV) | ICLR | 2026 | [![Stars](https://img.shields.io/github/stars/Tree-Shu-Zhao/MoRA.svg?style=social&label=Star)](https://github.com/Tree-Shu-Zhao/MoRA) |
| [DPL: Decoupled Prototype Learning for Enhancing Robustness of Vision–Language Transformers to Missing Modalities](https://cvpr.thecvf.com/virtual/2026/poster/38915) | CVPR | 2026 | N/A |
| [BIP: Bi-level Information Transfer and Completion Prompting for Visual Recognition with Missing Modalities](https://eccv.ecva.net/virtual/2026/poster/4101) | ECCV | 2026 | N/A |
| [Dual-Edged Homogeneous-Modality Similarity: Towards Visible-Infrared Modality-Incomplete Person Re-Identification with Modality Adaptive Matching](https://link.springer.com/article/10.1007/s11263-026-03016-6) | IJCV | 2026 | N/A |
| [Retrieval-Augmented Dynamic Prompt Tuning for Incomplete Multimodal Learning](https://ojs.aaai.org/index.php/AAAI/article/view/33984) | AAAI | 2025 | [![Stars](https://img.shields.io/github/stars/Jian-Lang/RAGPT.svg?style=social&label=Star)](https://github.com/Jian-Lang/RAGPT) |
| [REDEEMing Modality Information Loss: Retrieval-Guided Conditional Generation for Severely Modality Missing Learning](https://dl.acm.org/doi/10.1145/3711896.3737101) | KDD | 2025 | [![Stars](https://img.shields.io/github/stars/Jian-Lang/REDEEM.svg?style=social&label=Star)](https://github.com/Jian-Lang/REDEEM) |
| [Synergistic Prompting for Robust Visual Recognition with Missing Modalities](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhang_Synergistic_Prompting_for_Robust_Visual_Recognition_with_Missing_Modalities_ICCV_2025_paper.pdf) | ICCV | 2025 | N/A |
| [Enhancing Multimodal Model Robustness Under Missing Modalities via Memory-Driven Prompt Learning](https://www.ijcai.org/proceedings/2025/0274.pdf) | IJCAI | 2025 | [![Stars](https://img.shields.io/github/stars/zhao-yh20/MemPrompt.svg?style=social&label=Star)](https://github.com/zhao-yh20/MemPrompt) |
| [Federated Prompt-Tuning with Heterogeneous and Incomplete Multimodal Client Data](https://openaccess.thecvf.com/content/ICCV2025/html/Phung_Federated_Prompt-Tuning_with_Heterogeneous_and_Incomplete_Multimodal_Client_Data_ICCV_2025_paper.html) | ICCV | 2025 | N/A |
| [Semantically Conditioned Prompts for Visual Recognition under Missing Modality Scenarios](https://openaccess.thecvf.com/content/WACV2025/html/Pipoli_Semantically_Conditioned_Prompts_for_Visual_Recognition_under_Missing_Modality_Scenarios_WACV_2025_paper.html) | WACV | 2025 | N/A |
| [TriSPrompt: A Hierarchical Soft Prompt Model for Multimodal Rumor Detection with Incomplete Modalities](https://aclanthology.org/2025.findings-emnlp.1183/) | EMNLP | 2025 | N/A |
| [Deep Correlated Prompting for Visual Recognition with Missing Modalities](https://openreview.net/pdf?id=zO55ovdLJw) | NeurIPS | 2024 | [![Stars](https://img.shields.io/github/stars/hulianyuyy/Deep_Correlated_Prompting.svg?style=social&label=Star)](https://github.com/hulianyuyy/Deep_Correlated_Prompting) |
| [Multimodal Prompt Learning with Missing Modalities for Sentiment Analysis and Emotion Recognition](https://aclanthology.org/2024.acl-long.94.pdf) | ACL | 2024 | [![Stars](https://img.shields.io/github/stars/zrguo/MPLMM.svg?style=social&label=Star)](https://github.com/zrguo/MPLMM) |
| [Missing Modality Prediction for Unpaired Multimodal Learning via Joint Embedding of Unimodal Models](https://arxiv.org/abs/2407.12616) | ECCV | 2024 | N/A |
| [CLAP: Collaborative Adaptation for Patchwork Learning](https://iclr.cc/virtual/2024/poster/19335) | ICLR | 2024 | N/A |
| [Rethinking Vision Transformer and Masked Autoencoder in Multimodal Face Anti-Spoofing](https://link.springer.com/article/10.1007/s11263-024-02055-1) | IJCV | 2024 | N/A |
| [Multimodal Prompting with Missing Modalities for Visual Recognition](https://openaccess.thecvf.com/content/CVPR2023/papers/Lee_Multimodal_Prompting_With_Missing_Modalities_for_Visual_Recognition_CVPR_2023_paper.pdf) | CVPR | 2023 | [![Stars](https://img.shields.io/github/stars/YiLunLee/missing_aware_prompts.svg?style=social&label=Star)](https://github.com/YiLunLee/missing_aware_prompts) |
| [Are Multimodal Transformers Robust to Missing Modality?](https://openaccess.thecvf.com/content/CVPR2022/papers/Ma_Are_Multimodal_Transformers_Robust_to_Missing_Modality_CVPR_2022_paper.pdf) | CVPR | 2022 | N/A |

<a id="large-multimodal-model-oriented-methods"></a>
### 🤖 Large Multimodal Model-oriented Methods

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [Mixture of Probes: Learning with Privileged Modalities in Multimodal LLMs Through Probing](https://neurips.cc/virtual/2026/poster/152647) | NeurIPS | 2026 | N/A |
| [SemMSA: Latent Semantic-Aided Robust Multimodal Sentiment Analysis with Incomplete Data](https://neurips.cc/virtual/2026/poster/149928) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/peacelwh/SemMSA.svg?style=social&label=Star)](https://github.com/peacelwh/SemMSA) |
| [Plan the Semantics, Then Render the Signal: A Hybrid State-Space Model for Incomplete Multimodal Learning](https://aclanthology.org/2026.findings-emnlp.1563.pdf) | EMNLP Findings | 2026 | N/A |
| [EmoMM: Benchmarking and Steering MLLM for Multimodal Emotion Recognition under Conflict and Missingness](https://aclanthology.org/2026.findings-acl.1018.pdf) | ACL Findings | 2026 | N/A |
| [Learning Flexible Large Multimodal Models with Arbitrary Modality Combinations](https://aclanthology.org/2026.findings-acl.517.pdf) | ACL Findings | 2026 | N/A |
| [ConSensus: Multi-Agent Collaboration for Multimodal Sensing](https://aclanthology.org/2026.findings-acl.1649/) | ACL Findings | 2026 | N/A |
| [MissRAG: Addressing the Missing Modality Challenge in Multimodal Large Language Models](https://openaccess.thecvf.com/content/ICCV2025/papers/Pipoli_MissRAG_Addressing_the_Missing_Modality_Challenge_in_Multimodal_Large_Language_ICCV_2025_paper.pdf) | ICCV | 2025 | [![Stars](https://img.shields.io/github/stars/aimagelab/MissRAG.svg?style=social&label=Star)](https://github.com/aimagelab/MissRAG) |
| [Multifaceted Evaluation of Audio-Visual Capability for MLLMs: Effectiveness, Efficiency, Generalizability and Robustness](https://aclanthology.org/2025.findings-emnlp.54/) | EMNLP | 2025 | N/A |
| [Text-centric Alignment for Bridging Test-time Unseen Modality](https://aclanthology.org/2025.findings-emnlp.206/) | EMNLP | 2025 | N/A |
| [Training Transitive and Commutative Multimodal Transformers with LoReTTa](https://nips.cc/virtual/2023/poster/70522) | NeurIPS | 2023 | N/A |

<a id="downstream-applications"></a>
### 🎯 Downstream Applications

<a id="medical-applications"></a>
#### 🏥 Medical Applications

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [Hypnos: Learning Generalisable Representations of Sleep Physiology via Next-Token Prediction](https://neurips.cc/virtual/2026/poster/149519) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/joncarter1/hypnos.svg?style=social&label=Star)](https://github.com/joncarter1/hypnos) |
| [Magnetic Resonance Unpaired Image Translation with Pseudometric Schrödinger Bridges](https://neurips.cc/virtual/2026/poster/152653) | NeurIPS | 2026 | N/A |
| [PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale](https://neurips.cc/virtual/2026/poster/153008) | NeurIPS | 2026 | N/A |
| [VCR: Learning Valid Contextual Representation for Incomplete Wearable Signals](https://neurips.cc/virtual/2026/poster/155491) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/yuxuanweng/VCR.svg?style=social&label=Star)](https://github.com/yuxuanweng/VCR) |
| [Select the Key, Then Generate the Rest: Improving Multi-Modal Learning with Limited Data Budget](https://aclanthology.org/2026.emnlp-main.683.pdf) | EMNLP | 2026 | N/A |
| [When Clinical Notes Are Incomplete: Fusing Clinical Notes and Time Series Using Diffusion-based Models](https://aclanthology.org/2026.findings-emnlp.2416.pdf) | EMNLP Findings | 2026 | N/A |
| [MissLDM: A Missing-aware Latent Diffusion Model for Accelerated Multi-Contrast MRI with Incomplete Modalities](https://2026.acmmm.org/site/technical-programme.html) | MM | 2026 | N/A |
| [Posterior Samplings are Missing Modalities Generators for Medical Image Translation](https://arxiv.org/abs/2607.18763) | ECCV | 2026 | N/A |
| [Learning Dynamic Representations and Policies from Multimodal Clinical Time-Series with Informative Missingness](https://aclanthology.org/2026.findings-acl.1313.pdf) | ACL Findings | 2026 | [![Stars](https://img.shields.io/github/stars/CausalMLResearch/OPL-MT-MNAR.svg?style=social&label=Star)](https://github.com/CausalMLResearch/OPL-MT-MNAR) |
| [Uni-Encoder Meets Multi-Encoders: Representation Before Fusion for Brain Tumor Segmentation with Missing Modalities](https://openaccess.thecvf.com/content/CVPR2026/papers/Song_Uni-Encoder_Meets_Multi-Encoders_Representation_Before_Fusion_for_Brain_Tumor_Segmentation_CVPR_2026_paper.pdf) | CVPR | 2026 | [![Stars](https://img.shields.io/github/stars/Hooorace-S/UniME.svg?style=social&label=Star)](https://github.com/Hooorace-S/UniME) |
| [Virtual Nodes Guided Dynamic Graph Neural Network for Brain Tumor Segmentation with Missing Modalities](https://openaccess.thecvf.com/content/CVPR2026/papers/Tao_Virtual_Nodes_Guided_Dynamic_Graph_Neural_Network_for_Brain_Tumor_CVPR_2026_paper.pdf) | CVPR | 2026 | N/A |
| [CP-IMoE: Collaborative Prompt-Guided Interactive Mixture-of-Experts for Incomplete Multimodal Learning](https://openaccess.thecvf.com/content/CVPR2026F/papers/Li_CP-IMoE_Collaborative_Prompt-Guided_Interactive_Mixture-of-Experts_for_Incomplete_Multimodal_Learning_CVPRF_2026_paper.pdf) | CVPR Findings | 2026 | [![Stars](https://img.shields.io/github/stars/lijing-coder/CP-IMoE.svg?style=social&label=Star)](https://github.com/lijing-coder/CP-IMoE) |
| [Tackling Dual-stage Missing Modalities in Brain Tumor Segmentation via Robust Modality Reconstruction and Prompt-guided Modality Adaptation](https://ojs.aaai.org/index.php/AAAI/article/view/38334) | AAAI | 2026 | N/A |
| [MUST: Modality-Specific Representation-Aware Transformer for Diffusion-Enhanced Survival Prediction with Missing Modality](https://arxiv.org/pdf/2603.26071v1) | CVPR | 2026 | [![Stars](https://img.shields.io/github/stars/KyleKWKim/MUST.svg?style=social&label=Star)](https://github.com/KyleKWKim/MUST) |
| [Pan-FM: A Pan-Organ Foundation Model with Saliency-Guided Masking for Missing Robustness](https://nips.cc/virtual/2026/poster/154817) | NeurIPS | 2026 | N/A |
| [Bimodal masked language modeling for bulk RNA-seq and DNA methylation representation learning](https://icml.cc/virtual/2026/poster/62539) | ICML | 2026 | N/A |
| [ECG-R1: Protocol-Guided and Modality-Agnostic MLLM for Reliable ECG Interpretation](https://icml.cc/virtual/2026/poster/62761) | ICML | 2026 | N/A |
| [No Data? No Problem: Robust Vision-Tabular Learning with Missing Values](https://icml.cc/virtual/2026/poster/62406) | ICML | 2026 | N/A |
| [Scalable Medical Multimodal Fusion via Symmetric Consistency Modeling](https://icml.cc/virtual/2026/poster/65096) | ICML | 2026 | N/A |
| [Histopathology-Genomics Multi-modal Structural Representation Learning for Data-Efficient Precision Oncology](https://iclr.cc/virtual/2026/poster/10011779) | ICLR | 2026 | N/A |
| [Sequential Information Bottleneck Fusion: Towards Robust and Generalizable Multi-Modal Brain Tumor Segmentation](https://iclr.cc/virtual/2026/poster/10006952) | ICLR | 2026 | N/A |
| [sleep2vec: Unified Cross-Modal Alignment for Heterogeneous Nocturnal Biosignals](https://iclr.cc/virtual/2026/poster/10010799) | ICLR | 2026 | N/A |
| [Structural Prognostic Event Modeling for Multimodal Cancer Survival Analysis](https://iclr.cc/virtual/2026/poster/10009019) | ICLR | 2026 | N/A |
| [Factorized Context Aggregation for Robust Cancer Risk Estimation via Soft Re-Ranked Retrieval and Hierarchical Anchors](https://cvpr.thecvf.com/virtual/2026/poster/37778) | CVPR | 2026 | N/A |
| [Rethinking Medical High-Modality Learning Under Missingness — A Long-Tailed Distribution Perspective](https://cvpr.thecvf.com/virtual/2026/poster/41058) | CVPR Findings | 2026 | N/A |
| [Virtual Full-stack Scanning of Brain MRI via Imputing Any Quantised Code](https://cvpr.thecvf.com/virtual/2026/poster/38473) | CVPR | 2026 | N/A |
| [PaRaChute: Pathology-Radiology Cross-Modal Fusion for Missing-Modality-Robust Survival Prediction](https://openaccess.thecvf.com/content/WACV2026/html/Caforio_PaRaChute_Pathology-Radiology_Cross-Modal_Fusion_for_Missing-Modality-Robust_Survival_Prediction_WACV_2026_paper.html) | WACV | 2026 | N/A |
| [Cancer Survival Prediction by Cyclic Generation and Multi-grained Alignment](https://ojs.aaai.org/index.php/AAAI/article/view/39060) | AAAI | 2026 | N/A |
| [DiA-gnostic VLVAE: Disentangled Alignment-Constrained Vision Language Variational AutoEncoder for Robust Radiology Reporting with Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/37835) | AAAI | 2026 | N/A |
| [Disentangling for Transfer: Boosting Limited Modalities via Information-Theoretic Regularization and Cross-Modal Reconstruction](https://ojs.aaai.org/index.php/AAAI/article/view/38305) | AAAI | 2026 | N/A |
| [Neuro-Symbolic Federated Learning over Heterogeneous Data-Views: A Structured Approach to Distributive EHR Modelling](https://ojs.aaai.org/index.php/AAAI/article/view/39624) | AAAI | 2026 | N/A |
| [Semantic-guided Masked Mutual Learning for Multi-modal Brain Tumor Segmentation with Arbitrary Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/32545) | AAAI | 2025 | N/A |
| [Distilled Prompt Learning for Incomplete Multimodal Survival Prediction](https://openaccess.thecvf.com/content/CVPR2025/papers/Xu_Distilled_Prompt_Learning_for_Incomplete_Multimodal_Survival_Prediction_CVPR_2025_paper.pdf) | CVPR | 2025 | [![Stars](https://img.shields.io/github/stars/Innse/DisPro.svg?style=social&label=Star)](https://github.com/Innse/DisPro) |
| [Incomplete Multi-modal Brain Tumor Segmentation via Learnable Sorting State Space Model](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhang_Incomplete_Multi-modal_Brain_Tumor_Segmentation_via_Learnable_Sorting_State_Space_CVPR_2025_paper.pdf) | CVPR | 2025 | N/A |
| [KMD: Koopman Multi-modality Decomposition for Generalized Brain Tumor Segmentation under Incomplete Modalities](https://openaccess.thecvf.com/content/CVPR2025/papers/Liu_KMD_Koopman_Multi-modality_Decomposition_for_Generalized_Brain_Tumor_Segmentation_under_CVPR_2025_paper.pdf) | CVPR | 2025 | N/A |
| [Hierarchical Information Aggregation for Incomplete Multimodal Alzheimer's Disease Diagnosis](https://nips.cc/virtual/2025/poster/118245) | NeurIPS | 2025 | N/A |
| [UniMRSeg: Unified Modality-Relax Segmentation via Hierarchical Self-Supervised Compensation](https://nips.cc/virtual/2025/poster/119265) | NeurIPS | 2025 | N/A |
| [Robust Multimodal Survival Prediction with Conditional Latent Differentiation Variational AutoEncoder](https://cvpr.thecvf.com/virtual/2025/poster/34326) | CVPR | 2025 | N/A |
| [Feasibility of Federated Learning from Client Databases with Different Brain Diseases and MRI Modalities](https://openaccess.thecvf.com/content/WACV2025/html/Wagner_Feasibility_of_Federated_Learning_from_Client_Databases_with_Different_Brain_WACV_2025_paper.html) | WACV | 2025 | N/A |
| [Incomplete Modality Disentangled Representation for Ophthalmic Disease Grading and Diagnosis](https://ojs.aaai.org/index.php/AAAI/article/view/32570) | AAAI | 2025 | N/A |
| [Causal Representation Learning from Multimodal Clinical Records under Non-Random Modality Missingness](https://aclanthology.org/2025.emnlp-main.1465/) | EMNLP | 2025 | N/A |
| [Learning to Generalize Heterogeneous Representation for Cross-Modality Image Synthesis via Multiple Domain Interventions](https://link.springer.com/article/10.1007/s11263-025-02381-y) | IJCV | 2025 | N/A |
| [DrFuse: Learning Disentangled Representation for Clinical Multi-Modal Fusion with Missing Modality and Modal Inconsistency](https://ojs.aaai.org/index.php/AAAI/article/view/29578) | AAAI | 2024 | [![Stars](https://img.shields.io/github/stars/dorothy-yao/drfuse.svg?style=social&label=Star)](https://github.com/dorothy-yao/drfuse) |
| [A Flexible Generative Model for Heterogeneous Tabular EHR with Missing Modality](https://openreview.net/pdf?id=W2tCmRrj7H) | ICLR | 2024 | N/A |
| [Multimodal Patient Representation Learning with Missing Modalities and Labels](https://openreview.net/pdf?id=Je5SHCKpPa) | ICLR | 2024 | [![Stars](https://img.shields.io/github/stars/zzachw/MUSE.svg?style=social&label=Star)](https://github.com/zzachw/MUSE) |
| [PASSION: Towards Effective Incomplete Multi-Modal Medical Image Segmentation with Imbalanced Missing Rates](https://dl.acm.org/doi/abs/10.1145/3664647.3681543) | MM | 2024 | [![Stars](https://img.shields.io/github/stars/Jun-Jie-Shi/PASSION.svg?style=social&label=Star)](https://github.com/Jun-Jie-Shi/PASSION) |
| [HEALNet: Multimodal Fusion for Heterogeneous Biomedical Data](https://nips.cc/virtual/2024/poster/95829) | NeurIPS | 2024 | N/A |
| [Federated Modality-Specific Encoders and Multimodal Anchors for Personalized Brain Tumor Segmentation](https://ojs.aaai.org/index.php/AAAI/article/view/27909) | AAAI | 2024 | N/A |
| [TMFormer: Token Merging Transformer for Brain Tumor Segmentation with Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/28572) | AAAI | 2024 | N/A |
| [Modal-aware Visual Prompting for Incomplete Multi-modal Brain Tumor Segmentation](https://dl.acm.org/doi/10.1145/3581783.3611712) | MM | 2023 | N/A |
| [Enhancing Modality-Agnostic Representations via Meta-Learning for Brain Tumor Segmentation](https://openaccess.thecvf.com/content/ICCV2023/html/Konwer_Enhancing_Modality-Agnostic_Representations_via_Meta-Learning_for_Brain_Tumor_Segmentation_ICCV_2023_paper.html) | ICCV | 2023 | N/A |
| [Scratch Each Other's Back: Incomplete Multi-Modal Brain Tumor Segmentation via Category Aware Group Self-Support Learning](https://openaccess.thecvf.com/content/ICCV2023/html/Qiu_Scratch_Each_Others_Back_Incomplete_Multi-Modal_Brain_Tumor_Segmentation_via_ICCV_2023_paper.html) | ICCV | 2023 | N/A |
| [M3AE: Multimodal Representation Learning for Brain Tumor Segmentation with Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/25253) | AAAI | 2023 | N/A |
| [AutoEncoder-Driven Multimodal Collaborative Learning for Medical Image Synthesis](https://link.springer.com/article/10.1007/s11263-023-01791-0) | IJCV | 2023 | [![Stars](https://img.shields.io/github/stars/bcaosudo/AE-GAN.svg?style=social&label=Star)](https://github.com/bcaosudo/AE-GAN) |
| [M3Care: Learning with Missing Modalities in Multimodal Healthcare Data](https://dl.acm.org/doi/10.1145/3534678.3539388) | KDD | 2022 | [![Stars](https://img.shields.io/github/stars/choczhang/M3Care.svg?style=social&label=Star)](https://github.com/choczhang/M3Care) |
| [RFNet: Region-Aware Fusion Network for Incomplete Multi-Modal Brain Tumor Segmentation](https://openaccess.thecvf.com/content/ICCV2021/html/Ding_RFNet_Region-Aware_Fusion_Network_for_Incomplete_Multi-Modal_Brain_Tumor_Segmentation_ICCV_2021_paper.html) | ICCV | 2021 | N/A |

<a id="multimodal-sentiment-analysis"></a>
#### 😊 Multimodal Sentiment Analysis

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [SemMSA: Latent Semantic-Aided Robust Multimodal Sentiment Analysis with Incomplete Data](https://neurips.cc/virtual/2026/poster/149928) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/peacelwh/SemMSA.svg?style=social&label=Star)](https://github.com/peacelwh/SemMSA) |
| [Select the Key, Then Generate the Rest: Improving Multi-Modal Learning with Limited Data Budget](https://aclanthology.org/2026.emnlp-main.683.pdf) | EMNLP | 2026 | N/A |
| [HyDRA: Hyperbolic Damage-aware Recovery and Adaptation for Robust Multimodal Sentiment Analysis with Incomplete Data](https://aclanthology.org/2026.emnlp-main.2492.pdf) | EMNLP | 2026 | N/A |
| [Robust Multimodal Sentiment Analysis with Incomplete Modalities via Semantic-aware Completeness based Reconstruction](https://aclanthology.org/2026.findings-emnlp.17.pdf) | EMNLP Findings | 2026 | N/A |
| [MissMAC-Bench: Building Solid Benchmark for Missing Modality Issue in Robust Multimodal Affective Computing](https://aclanthology.org/2026.findings-emnlp.978.pdf) | EMNLP Findings | 2026 | [Code](https://github.com/RH-Lin/MissMAC-Bench) |
| [Adaptive Hierarchical Representation Alliance for Multimodal Learning](https://aclanthology.org/2026.findings-emnlp.1014.pdf) | EMNLP Findings | 2026 | N/A |
| [Modality Disentangled Learning for Incomplete Multimodal Emotion Recognition: A Primitive Memory Distillation Perspective](https://aclanthology.org/2026.findings-emnlp.2220.pdf) | EMNLP Findings | 2026 | N/A |
| [Face Is Not All You Need: MIME Benchmark for Incomplete Multimodal Emotion Recognition](https://yuxinokk.github.io/MIME/) | MM | 2026 | [![Stars](https://img.shields.io/github/stars/oiiizhou/MIME.svg?style=social&label=Star)](https://github.com/oiiizhou/MIME) |
| [TC-Flow: Trajectory-Coupled Multimodal Flow Matching for Incomplete Modality Learning](https://2026.acmmm.org/site/technical-programme.html) | MM | 2026 | N/A |
| [Progressive Representation Learning for Multimodal Sentiment Analysis with Incomplete Modalities](https://arxiv.org/abs/2603.09111) | ECCV | 2026 | N/A |
| [HiTF: A Hippocampal-Thalamic Function-Inspired Framework for Robust Multimodal Sentiment Analysis with Incomplete Data](https://doi.org/10.1145/3770855.3818011) | KDD | 2026 | N/A |
| [DEAR: Distributional Error-Aware Reliability for Robust Multimodal Sentiment Analysis with Missing Modalities](https://aclanthology.org/2026.findings-acl.1517.pdf) | ACL Findings | 2026 | N/A |
| [Uncertainty-Calibrated Elastic Alignment for Multimodal Sentiment Analysis with Missing Modalities](https://aclanthology.org/2026.findings-acl.260.pdf) | ACL Findings | 2026 | N/A |
| [CaM-HG: Causal-Enhanced MoE and Hypergraphs Network for Incomplete Multimodal Emotion Recognition in Conversations](https://aclanthology.org/2026.findings-acl.813.pdf) | ACL Findings | 2026 | N/A |
| [QA-MoE: Towards a Continuous Reliability Spectrum with Quality-Aware Mixture of Experts for Robust Multimodal Sentiment Analysis](https://aclanthology.org/2026.acl-long.1461.pdf) | ACL | 2026 | N/A |
| [EmoMM: Benchmarking and Steering MLLM for Multimodal Emotion Recognition under Conflict and Missingness](https://aclanthology.org/2026.findings-acl.1018.pdf) | ACL Findings | 2026 | N/A |
| [Beyond Missing Modalities: Hypergraph Conditioned Diffusion for Uncertainty-Aware Multimodal Emotion Recognition](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Beyond_Missing_Modalities_Hypergraph_Conditioned_Diffusion_for_Uncertainty-Aware_Multimodal_Emotion_CVPR_2026_paper.pdf) | CVPR | 2026 | N/A |
| [CICA: Coupling Confidence-Aware Pretraining with Confidence-Informed Attention for Robust Multimodal Sentiment Analysis](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_CICA_Coupling_Confidence-Aware_Pretraining_with_Confidence-Informed_Attention_for_Robust_Multimodal_CVPR_2026_paper.pdf) | CVPR | 2026 | N/A |
| [Enhance-then-Balance Modality Collaboration for Robust Multimodal Sentiment Analysis](https://openaccess.thecvf.com/content/CVPR2026/papers/He_Enhance-then-Balance_Modality_Collaboration_for_Robust_Multimodal_Sentiment_Analysis_CVPR_2026_paper.pdf) | CVPR | 2026 | N/A |
| [Cross-modal Prompting for Balanced Incomplete Multi-modal Emotion Recognition](https://ojs.aaai.org/index.php/AAAI/article/view/38800) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/WenjueHE/2026-AAAI-ComP.svg?style=social&label=Star)](https://github.com/WenjueHE/2026-AAAI-ComP) |
| [Recovering Coherent Affective Patterns: Addressing Modality Missing in Multimodal Sentiment Analysis](https://ojs.aaai.org/index.php/AAAI/article/view/39349) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/Taylor-HHT/RECAP-MSA.svg?style=social&label=Star)](https://github.com/Taylor-HHT/RECAP-MSA) |
| [TMDC: A Two-Stage Modality Denoising and Complementation Framework for Multimodal Sentiment Analysis with Missing and Noisy Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/37212) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/YetZzzzzz/TMDC.svg?style=social&label=Star)](https://github.com/YetZzzzzz/TMDC) |
| [Robust Multimodal Emotion Recognition from Incomplete Modalities via Query-Based Unimodal and Cross-Modal Learning](https://openaccess.thecvf.com/content/WACV2026/html/Miyoshi_Robust_Multimodal_Emotion_Recognition_from_Incomplete_Modalities_via_Query-Based_Unimodal_WACV_2026_paper.html) | WACV | 2026 | N/A |
| [Proxy-Driven Robust Multimodal Sentiment Analysis with Incomplete Data](https://aclanthology.org/2025.acl-long.1075.pdf) | ACL | 2025 | N/A |
| [CMAD: Correlation-Aware and Modalities-Aware Distillation for Multimodal Sentiment Analysis with Missing Modalities](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhuang_CMAD_Correlation-Aware_and_Modalities-Aware_Distillation_for_Multimodal_Sentiment_Analysis_with_ICCV_2025_paper.pdf) | ICCV | 2025 | [![Stars](https://img.shields.io/github/stars/YetZzzzzz/CMAD.svg?style=social&label=Star)](https://github.com/YetZzzzzz/CMAD) |
| [Multimodal Emotion Recognition with Missing Modality via a Unified Multi-task Pre-training Framework](https://dl.acm.org/doi/10.1145/3746027.3755459) | MM | 2025 | [![Stars](https://img.shields.io/github/stars/iiieeeve/UMAP.svg?style=social&label=Star)](https://github.com/iiieeeve/UMAP) |
| [Hyper-Modality Enhancement for Multimodal Sentiment Analysis with Missing Modalities](https://openreview.net/pdf?id=mPOQZMBKaN) | NeurIPS | 2025 | [![Stars](https://img.shields.io/github/stars/YetZzzzzz/HME.svg?style=social&label=Star)](https://github.com/YetZzzzzz/HME) |
| [A Multimodal BiMamba Network with Test-Time Adaptation for Emotion Recognition Based on Physiological Signals](https://nips.cc/virtual/2025/poster/119989) | NeurIPS | 2025 | N/A |
| [Federated Dialogue-Semantic Diffusion for Emotion Recognition under Incomplete Modalities](https://nips.cc/virtual/2025/poster/116219) | NeurIPS | 2025 | N/A |
| [Uncertain Multimodal Intention and Emotion Understanding in the Wild](https://cvpr.thecvf.com/virtual/2025/poster/32718) | CVPR | 2025 | N/A |
| [A Multi-Focus-Driven Multi-Branch Network for Robust Multimodal Sentiment Analysis](https://ojs.aaai.org/index.php/AAAI/article/view/32146) | AAAI | 2025 | N/A |
| [TF-Mamba: Text-enhanced Fusion Mamba with Missing Modalities for Robust Multimodal Sentiment Analysis](https://aclanthology.org/2025.findings-emnlp.602/) | EMNLP | 2025 | N/A |
| [Two Challenges, One Solution: Robust Multimodal Learning through Dynamic Modality Recognition and Enhancement](https://aclanthology.org/2025.findings-emnlp.689/) | EMNLP | 2025 | N/A |
| [A Unified Self-Distillation Framework for Multimodal Sentiment Analysis with Uncertain Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/28871) | AAAI | 2024 | N/A |
| [Multimodal Prompt Learning with Missing Modalities for Sentiment Analysis and Emotion Recognition](https://aclanthology.org/2024.acl-long.94.pdf) | ACL | 2024 | [![Stars](https://img.shields.io/github/stars/zrguo/MPLMM.svg?style=social&label=Star)](https://github.com/zrguo/MPLMM) |
| [Correlation-Decoupled Knowledge Distillation for Multimodal Sentiment Analysis with Incomplete Modalities](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_Correlation-Decoupled_Knowledge_Distillation_for_Multimodal_Sentiment_Analysis_with_Incomplete_Modalities_CVPR_2024_paper.pdf) | CVPR | 2024 | N/A |
| [Toward Robust Incomplete Multimodal Sentiment Analysis via Hierarchical Representation Learning](https://arxiv.org/pdf/2411.02793) | NeurIPS | 2024 | N/A |
| [Towards Robust Multimodal Sentiment Analysis with Incomplete Data](https://arxiv.org/pdf/2409.20012) | NeurIPS | 2024 | [![Stars](https://img.shields.io/github/stars/Haoyu-ha/LNLN.svg?style=social&label=Star)](https://github.com/Haoyu-ha/LNLN) |
| [Robust Sleep Staging over Incomplete Multimodal Physiological Signals via Contrastive Imagination](https://nips.cc/virtual/2024/poster/94475) | NeurIPS | 2024 | N/A |
| [Incomplete Multimodality-Diffused Emotion Recognition](https://proceedings.neurips.cc/paper_files/paper/2023/file/372cb7805eaccb2b7eed641271a30eec-Paper-Conference.pdf) | NeurIPS | 2023 | [![Stars](https://img.shields.io/github/stars/mdswyz/IMDer.svg?style=social&label=Star)](https://github.com/mdswyz/IMDer) |
| [MissModal: Increasing Robustness to Missing Modality in Multimodal Sentiment Analysis](https://aclanthology.org/2023.tacl-1.94.pdf) | TACL | 2023 | [![Stars](https://img.shields.io/github/stars/RH-Lin/MissModal.svg?style=social&label=Star)](https://github.com/RH-Lin/MissModal) |
| [Missing Modality Imagination Network for Emotion Recognition with Uncertain Missing Modalities](https://aclanthology.org/2021.acl-long.203.pdf) | ACL | 2021 | [![Stars](https://img.shields.io/github/stars/AIM3-RUC/MMIN.svg?style=social&label=Star)](https://github.com/AIM3-RUC/MMIN) |
| [Semi-supervised Deep Generative Modelling of Incomplete Multi-Modality Emotional Data](https://dl.acm.org/doi/10.1145/3240508.3240528) | MM | 2018 | N/A |

<a id="other-applications"></a>
#### 🧪 Other Applications

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [AnyMo: Scaling Any-Modality Conditional Motion Generation with Masked Modeling](https://neurips.cc/virtual/2026/poster/153279) | NeurIPS | 2026 | N/A |
| [FreDRec: Frequency-Decoupled Knowledge Distillation for Multimodal Recommendation in Missing Modalities Scenarios](https://neurips.cc/virtual/2026/poster/154805) | NeurIPS | 2026 | N/A |
| [FuseAdapt: Parameter-Efficient Multimodal Fusion for Semantic Segmentation with Missing Modalities](https://neurips.cc/virtual/2026/poster/152520) | NeurIPS | 2026 | N/A |
| [MolSpecFlow: Modality-Incomplete Molecular--Spectral Learning for MS/MS](https://neurips.cc/virtual/2026/poster/149866) | NeurIPS | 2026 | N/A |
| [Prism: Harmonizing Missing Modalities via Implicit Structural Alignment on Lightweight Pulse RWKV for Multimodal Crack Segmentation](https://neurips.cc/virtual/2026/poster/150387) | NeurIPS | 2026 | N/A |
| [Single-Pass Evidence Measurement for Interpretable and Uncertainty-Aware Multimodal Face Anti-Spoofing](https://neurips.cc/virtual/2026/poster/148148) | NeurIPS | 2026 | N/A |
| [Surya 2.0: Beyond 3 Million Tokens - A Multimodal Foundation Model for Full Resolution Heliophysics](https://neurips.cc/virtual/2026/poster/152539) | NeurIPS | 2026 | N/A |
| [LEO-Fuse: A Modality- and Task-Agnostic Universal Framework for Multimodal Human Sensing](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7588.pdf) | ECCV | 2026 | N/A |
| [Towards Real-World Wearable Motion Reconstruction](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/8232.pdf) | ECCV | 2026 | N/A |
| [Two-Sided State-Space Models for Sequential Recommendation with Non-Random Multimodal Review Feedback](https://aclanthology.org/2026.findings-emnlp.11.pdf) | EMNLP Findings | 2026 | N/A |
| [Compass: Degradation-Simulated Reciprocal Learning with Lightweight Needle RWKV for Multimodal Crack Segmentation under Missing Modalities](https://arxiv.org/abs/2608.03559) | MM | 2026 | [![Stars](https://img.shields.io/github/stars/Karl1109/Compass.svg?style=social&label=Star)](https://github.com/Karl1109/Compass) |
| [Retrieving to Recover: Towards Incomplete Audio-Visual Question Answering via Semantic-consistent Purification](https://aclanthology.org/2026.acl-long.961.pdf) | ACL | 2026 | N/A |
| [Not All Modalities at Once: Dynamic Dropout and Bidirectional Fusion for Robust Multi-modal Knowledge Graph Completion](https://aclanthology.org/2026.findings-acl.890.pdf) | ACL Findings | 2026 | [![Stars](https://img.shields.io/github/stars/ferryman-ship/MDBGF.svg?style=social&label=Star)](https://github.com/ferryman-ship/MDBGF) |
| [MCMoE: Completing Missing Modalities with Mixture of Experts for Incomplete Multimodal Action Quality Assessment](https://ojs.aaai.org/index.php/AAAI/article/view/38104) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/XuHuangbiao/MCMoE.svg?style=social&label=Star)](https://github.com/XuHuangbiao/MCMoE) |
| [Taming Cascaded Mixture-of-Experts for Modality-missing Multi-modal Salient Object Detection](https://ojs.aaai.org/index.php/AAAI/article/view/37959) | AAAI | 2026 | [![Stars](https://img.shields.io/github/stars/Angknpng/CMoE.svg?style=social&label=Star)](https://github.com/Angknpng/CMoE) |
| [SiMO: Single-Modality-Operable Multimodal Collaborative Perception](https://openreview.net/pdf?id=h0iRgjTmVs) | ICLR | 2026 | [![Stars](https://img.shields.io/github/stars/dempsey-wen/SiMO.svg?style=social&label=Star)](https://github.com/dempsey-wen/SiMO) |
| [ReSMap: Recasting Satellite Priors for Robust and Accurate Online HD Map Construction](https://nips.cc/virtual/2026/poster/149564) | NeurIPS | 2026 | N/A |
| [AnyMod-LLVE: Low-Light Video Enhancement with Modality-Agnostic Inference](https://icml.cc/virtual/2026/poster/60910) | ICML | 2026 | N/A |
| [MIAM: Modality Imbalance-Aware Masking for Multimodal Ecological Applications](https://iclr.cc/virtual/2026/poster/10007377) | ICLR | 2026 | N/A |
| [Spatio-Temporal Conditional Denoising Transformer for Modality-Missing RGBT Tracking](https://cvpr.thecvf.com/virtual/2026/poster/38117) | CVPR | 2026 | N/A |
| [Purify then Guide: Rethinking Domain Generalization for Multimodal Face Anti-Spoofing](https://eccv.ecva.net/virtual/2026/poster/4621) | ECCV | 2026 | N/A |
| [Sen-Cap: Sensor-Flexible and Noise-Resilient Human Motion Capture via LiDAR-Camera Integration](https://eccv.ecva.net/virtual/2026/poster/4655) | ECCV | 2026 | N/A |
| [CHARM: Collaborative Harmonization Across Arbitrary Modalities for Modality-Agnostic Semantic Segmentation](https://ojs.aaai.org/index.php/AAAI/article/view/38033) | AAAI | 2026 | N/A |
| [NTSFormer: A Self-Teaching Graph Transformer for Multimodal Isolated Cold-Start Node Classification](https://ojs.aaai.org/index.php/AAAI/article/view/38506) | AAAI | 2026 | N/A |
| [rMMEA: Robust Multi-Modal Entity Alignment with Missing and Noise Visual Modality](https://ojs.aaai.org/index.php/AAAI/article/view/39293) | AAAI | 2026 | N/A |
| [Robust Pedestrian Detection with Uncertain Modality](https://ojs.aaai.org/index.php/AAAI/article/view/37232) | AAAI | 2026 | N/A |
| [T-APT: Text-Guided Modality-Aware Prompt Tuning for Arbitrary Multimodal Remote Sensing Data Joint Classification](https://ojs.aaai.org/index.php/AAAI/article/view/42411) | AAAI | 2026 | N/A |
| [Dual-Edged Homogeneous-Modality Similarity: Towards Visible-Infrared Modality-Incomplete Person Re-Identification with Modality Adaptive Matching](https://link.springer.com/article/10.1007/s11263-026-03016-6) | IJCV | 2026 | N/A |
| [OGP-Net: Optical Guidance Meets Pixel-Level Contrastive Distillation for Robust Multi-Modal and Missing Modality Segmentation](https://ojs.aaai.org/index.php/AAAI/article/view/32743) | AAAI | 2025 | N/A |
| [IMOL: Incomplete-Modality-Tolerant Learning for Multi-Domain Fake News Video Detection](https://aclanthology.org/2025.acl-long.1494.pdf) | ACL | 2025 | [![Stars](https://img.shields.io/github/stars/zzeng1998/IMOL_misinformation.svg?style=social&label=Star)](https://github.com/zzeng1998/IMOL_misinformation) |
| [I3-MRec: Invariant Learning with Information Bottleneck for Incomplete Modality Recommendation](https://dl.acm.org/doi/10.1145/3746027.3755410) | MM | 2025 | [![Stars](https://img.shields.io/github/stars/HuilinChenJN/I3-MRec.svg?style=social&label=Star)](https://github.com/HuilinChenJN/I3-MRec) |
| [Generating with Fairness: A Modality-Diffused Counterfactual Framework for Incomplete Multimodal Recommendations](https://dl.acm.org/doi/abs/10.1145/3696410.3714606) | WWW | 2025 | [![Stars](https://img.shields.io/github/stars/JinLi-i/MoDiCF.svg?style=social&label=Star)](https://github.com/JinLi-i/MoDiCF) |
| [From Faults to Features: Pretraining to Learn Robust Representations against Sensor Failures](https://nips.cc/virtual/2025/poster/119529) | NeurIPS | 2025 | N/A |
| [Miss-ReID: Delivering Robust Multi-Modality Object Re-Identification Despite Missing Modalities](https://nips.cc/virtual/2025/poster/119663) | NeurIPS | 2025 | N/A |
| [ReID5o: Achieving Omni Multi-modal Person Re-identification in a Single Model](https://nips.cc/virtual/2025/poster/118107) | NeurIPS | 2025 | N/A |
| [X-Fi: A Modality-Invariant Foundation Model for Multimodal Human Sensing](https://iclr.cc/virtual/2025/poster/29125) | ICLR | 2025 | N/A |
| [Multi-modal Contrastive Learning with Negative Sampling Calibration for Phenotypic Drug Discovery](https://cvpr.thecvf.com/virtual/2025/poster/34917) | CVPR | 2025 | N/A |
| [What You Have is What You Track: Adaptive and Robust Multimodal Tracking](https://openaccess.thecvf.com/content/ICCV2025/html/Tan_What_You_Have_is_What_You_Track_Adaptive_and_Robust_ICCV_2025_paper.html) | ICCV | 2025 | N/A |
| [A Conflict-Guided Evidential Multimodal Fusion for Semantic Segmentation](https://openaccess.thecvf.com/content/WACV2025/html/Deregnaucourt_A_Conflict-Guided_Evidential_Multimodal_Fusion_for_Semantic_Segmentation_WACV_2025_paper.html) | WACV | 2025 | N/A |
| [LiGAR: LiDAR-Guided Hierarchical Transformer for Multi-Modal Group Activity Recognition](https://openaccess.thecvf.com/content/WACV2025/html/Chappa_LiGAR_LiDAR-Guided_Hierarchical_Transformer_for_Multi-Modal_Group_Activity_Recognition_WACV_2025_paper.html) | WACV | 2025 | N/A |
| [Mixed Patch Visible-Infrared Modality Agnostic Object Detection](https://openaccess.thecvf.com/content/WACV2025/html/Medeiros_Mixed_Patch_Visible-Infrared_Modality_Agnostic_Object_Detection_WACV_2025_paper.html) | WACV | 2025 | N/A |
| [Supervised Attention Mechanism for Low-quality Multimodal Data](https://aclanthology.org/2025.emnlp-main.1084/) | EMNLP | 2025 | N/A |
| [Modality-missing RGBT Tracking: Invertible Prompt Learning and High-quality Benchmarks](https://link.springer.com/article/10.1007/s11263-024-02311-4) | IJCV | 2025 | [![Stars](https://img.shields.io/github/stars/Alexadlu/Modality-missing-RGBT-Tracking.svg?style=social&label=Star)](https://github.com/Alexadlu/Modality-missing-RGBT-Tracking) |
| [Feature Hallucination for Self-supervised Action Recognition](https://link.springer.com/article/10.1007/s11263-025-02513-4) | IJCV | 2025 | N/A |
| [LDS2AE: Local Diffusion Shared-Specific Autoencoder for Multimodal Remote Sensing Image Classification with Arbitrary Missing Modalities](https://ojs.aaai.org/index.php/AAAI/article/view/29391) | AAAI | 2024 | [![Stars](https://img.shields.io/github/stars/Jiahuiqu/LDS2AE.svg?style=social&label=Star)](https://github.com/Jiahuiqu/LDS2AE) |
| [Learning Trimodal Relation for Audio-Visual Question Answering with Missing Modality](https://arxiv.org/pdf/2407.16171) | ECCV | 2024 | [![Stars](https://img.shields.io/github/stars/VisualAIKHU/Missing-AVQA.svg?style=social&label=Star)](https://github.com/VisualAIKHU/Missing-AVQA) |
| [MaskMentor: Unlocking the Potential of Masked Self-Teaching for Missing Modality RGB-D Semantic Segmentation](https://openreview.net/pdf?id=j520wKxnf6) | MM | 2024 | N/A |
| [Single-Model and Any-Modality for Video Object Tracking](https://cvpr.thecvf.com/virtual/2024/poster/31696) | CVPR | 2024 | N/A |
| [CoLA: Conditional Dropout and Language-driven Robust Dual-modal Salient Object Detection](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/2371_ECCV_2024_paper.php) | ECCV | 2024 | N/A |
| [Towards Unified Representation of Invariant-Specific Features in Missing Modality Face Anti-Spoofing](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/3248_ECCV_2024_paper.php) | ECCV | 2024 | N/A |
| [Missing Modality Robustness in Semi-Supervised Multi-Modal Semantic Segmentation](https://openaccess.thecvf.com/content/WACV2024/html/Maheshwari_Missing_Modality_Robustness_in_Semi-Supervised_Multi-Modal_Semantic_Segmentation_WACV_2024_paper.html) | WACV | 2024 | N/A |
| [Chain of Generation: Multi-Modal Gesture Synthesis via Cascaded Conditional Control](https://ojs.aaai.org/index.php/AAAI/article/view/28458) | AAAI | 2024 | N/A |
| [PSC-CPI: Multi-Scale Protein Sequence-Structure Contrasting for Efficient and Generalizable Compound-Protein Interaction Prediction](https://ojs.aaai.org/index.php/AAAI/article/view/27784) | AAAI | 2024 | N/A |
| [Rethinking Vision Transformer and Masked Autoencoder in Multimodal Face Anti-Spoofing](https://link.springer.com/article/10.1007/s11263-024-02055-1) | IJCV | 2024 | N/A |
| [Towards Good Practices for Missing Modality Robust Action Recognition](https://ojs.aaai.org/index.php/AAAI/article/view/25378) | AAAI | 2023 | [![Stars](https://img.shields.io/github/stars/sangminwoo/ActionMAE.svg?style=social&label=Star)](https://github.com/sangminwoo/ActionMAE) |
| [Contrastive Intra- and Inter-Modality Generation for Enhancing Incomplete Multimedia Recommendation](https://dl.acm.org/doi/10.1145/3581783.3612362) | MM | 2023 | N/A |
| [MMG-Ego4D: Multimodal Generalization in Egocentric Action Recognition](https://cvpr.thecvf.com/virtual/2023/poster/21130) | CVPR | 2023 | N/A |
| [Cross Modal Transformer: Towards Fast and Robust 3D Object Detection](https://openaccess.thecvf.com/content/ICCV2023/html/Yan_Cross_Modal_Transformer_Towards_Fast_and_Robust_3D_Object_Detection_ICCV_2023_paper.html) | ICCV | 2023 | N/A |
| [MetaBEV: Solving Sensor Failures for 3D Detection and Map Segmentation](https://openaccess.thecvf.com/content/ICCV2023/html/Ge_MetaBEV_Solving_Sensor_Failures_for_3D_Detection_and_Map_Segmentation_ICCV_2023_paper.html) | ICCV | 2023 | N/A |
| [CramNet: Camera-Radar Fusion with Ray-Constrained Cross-Attention for Robust 3D Object Detection](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/1114_ECCV_2022_paper.php) | ECCV | 2022 | N/A |

<a id="others"></a>
### 📦 Others

| Title | Venue | Year | Code |
|-------|-------|------|------|
| [LARGO: Low-Rank Hypernetwork for Handling Missing Modalities](https://neurips.cc/virtual/2026/poster/149154) | NeurIPS | 2026 | [![Stars](https://img.shields.io/github/stars/nielsvyncke/LARGO.svg?style=social&label=Star)](https://github.com/nielsvyncke/LARGO) |
| [Causality-Based Conformal Imputation Correction with Non-Random Missing Labels](https://doi.org/10.1145/3770855.3818158) | KDD | 2026 | N/A |
| [Coverage ≠ Exposure: Auditable Control of Same-Support Tail Failures under Multimodal Missingness](https://icml.cc/virtual/2026/poster/65812) | ICML | 2026 | N/A |
| [ICYM2I: The illusion of multimodal informativeness under missingness](https://openreview.net/pdf?id=jC7FK8Rf4s) | ICLR | 2026 | [![Stars](https://img.shields.io/github/stars/reAIM-Lab/ICYM2I.svg?style=social&label=Star)](https://github.com/reAIM-Lab/ICYM2I) |

<a id="benchmarks"></a>
## 🏆 Benchmarks

<a id="benchmarks-medical"></a>
### 🏥 Medical

| Benchmark | Modality | Description | Paper |
|-------|-------|-------|-------|
| BraTS2018 | Flair + T1 + T1c + T2 MRI | A standard benchmark for brain tumor subregion segmentation under incomplete MRI modalities. It is widely used to evaluate robustness when one or more MR sequences are missing at training or test time. | [Paper](https://pubmed.ncbi.nlm.nih.gov/25494501/) |
| BraTS2020 | Flair + T1 + T1ce + T2 MRI | A later BraTS benchmark with the same core multimodal MRI setting but a newer challenge split. It is often used to test whether missing-modality segmentation methods generalize beyond BraTS2018. | [Paper](https://www.med.upenn.edu/cbica/brats2020/data.html) |
| BraTS2023 | T1w + T1ce + T2w + FLAIR MRI | The 2023 brain tumor challenge includes adult glioma segmentation and a missing-MRI synthesis track. Its four structural MRI sequences support evaluation of modality completion and segmentation with incomplete inputs. | [Challenge](https://www.synapse.org/Synapse:syn51156910/wiki/) · [Adult glioma](https://www.synapse.org/Synapse:syn51156910/wiki/622351) |
| MyoPS2020 | bSSFP cine CMR + LGE CMR + T2 CMR | A cardiac image segmentation benchmark built from complementary CMR sequences. It is useful for studying incomplete-modality learning because different sequences capture function, edema, and scar information. | [Paper](https://www.sciencedirect.com/science/article/pii/S1361841523000695) |
| OpenI | Chest X-ray image + clinical report text | A radiology image-text benchmark pairing chest X-rays with reports. It is suitable for clinical multimodal classification or retrieval when either the image or the report is partially unavailable. | [Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC5009925/) |
| MIMIC-III | Structured EHR + clinical time series + notes | A de-identified ICU database used to construct clinical prediction benchmarks that combine charted measurements and clinical text. Studies use it to evaluate outcomes such as mortality when one or more input types are unavailable. | [Data](https://physionet.org/content/mimiciii/1.4/) |
| MIMIC-IV | Clinical EHR tables + vitals + labs + diagnoses + treatments | A large ICU electronic health record benchmark with heterogeneous tabular and temporal clinical data. It is commonly used for outcome prediction and patient modeling under partially observed modalities. | [Paper](https://physionet.org/content/mimiciv/) |
| MIMIC-CXR-JPG | Chest X-ray images + structured labels / reports | A large-scale chest radiography benchmark aligned with reports and labels. It is a core medical vision-language resource for incomplete image-report fusion settings. | [Paper](https://physionet.org/content/mimic-cxr-jpg/) |
| eICU-CRD | ICU EHR time series + diagnoses + treatments | A multi-center critical care benchmark covering diverse ICU stays and structured clinical signals. It is often used to evaluate robustness when visits, measurements, or clinical views are missing. | [Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC6132188/) |
| ADNI | MRI / PET + clinical + genetics + biomarkers | A canonical multimodal Alzheimer's benchmark combining imaging, cognitive, genomic, and biomarker information. It is widely used for diagnosis and prognosis under partial modality availability. | [Paper](https://adni.loni.usc.edu/) |
| ODIR | Fundus images + age + diagnostic keywords | An ophthalmology benchmark combining retinal fundus images with metadata and diagnostic tags. It supports multimodal ocular disease prediction when image or clinical attributes are incomplete. | [Paper](https://link.springer.com/chapter/10.1007/978-3-030-71058-3_11) |
| TCGA Pan-Cancer | Pathology / genomics / clinical | A multimodal oncology benchmark spanning pathology, molecular profiles, and clinical records across many cancer types. Different papers usually construct task-specific subsets for survival prediction or risk modeling under missing modalities. | [Paper](https://gdc.cancer.gov/about-data/publications/PanCan-Clinical-2018) |

<a id="benchmarks-sentiment-analysis"></a>
### 😊 Sentiment Analysis

| Benchmark | Modality | Description | Paper |
|-------|-------|-------|-------|
| MissMAC-Bench | Audio + video + text | A missing-modality evaluation suite for multimodal affective computing, with fixed and random missing patterns at dataset and instance levels, no training-time missing prior, and one model for complete and incomplete inputs. | [Paper](https://aclanthology.org/2026.findings-emnlp.978.pdf) · [Code](https://github.com/RH-Lin/MissMAC-Bench) |
| CMU-MOSI | Audio + video + text | A classic multimodal sentiment benchmark built from opinion videos. It is widely used to study sentiment prediction when acoustic, visual, or textual cues are missing. | [Paper](https://ieeexplore.ieee.org/document/7742221) |
| CMU-MOSEI | Audio + video + text | A larger and more diverse successor to CMU-MOSI covering many speakers and topics. It is a standard benchmark for robust multimodal sentiment learning under missing modalities. | [Paper](https://aclanthology.org/P18-1208/) |
| IEMOCAP | Audio + video + motion capture + text | A multimodal emotion recognition benchmark recorded from dyadic acted conversations. It is commonly used to test robustness when one or more expressive modalities are absent. | [Paper](https://link.springer.com/article/10.1007/s10579-008-9076-6) |
| CH-SIMS | Audio + video + text | A Chinese multimodal sentiment benchmark with fine-grained modality annotations. It is useful for evaluating missing-modality methods beyond English-centric datasets. | [Paper](https://aclanthology.org/2020.acl-main.343/) |
| CREMA-D | Audio + video | An acted emotion dataset with 7,442 clips spanning six emotions. It supports emotion recognition experiments with missing speech or facial video. | [Paper](https://doi.org/10.1109/TAFFC.2014.2336244) · [Data](https://github.com/CheyneyComputerScience/CREMA-D) |

<a id="benchmarks-others"></a>
### 📦 Others

| Benchmark | Modality | Description | Paper |
|-------|-------|-------|-------|
| MMDG-Bench | Video, audio, optical flow, vibration, and text (task-dependent) | A multimodal domain generalization suite with a dedicated missing-modality protocol across action recognition, fault diagnosis, and sentiment analysis. | [Paper](https://neurips.cc/virtual/2026/poster/139747) · [Code](https://github.com/lihongzhao99/MMDG_Benchmark) |
| COSMIO | Simulated LSST optical and Euclid and Roman optical or near-infrared observations | An astronomical benchmark for imputing absent survey observations across instruments and wavelength bands, including rare gravitational lenses. | [Paper](https://neurips.cc/virtual/2026/poster/139351) · [Code](https://github.com/fw-ic/COSMIO) |
| GEMS-3D | Gravity + magnetotelluric + magnetic + seismic | A synthetic geophysics benchmark for subsurface interpretation with missing-modality completion and robustness protocols. | [Paper](https://neurips.cc/virtual/2026/poster/139492) · [Code](https://github.com/Bilybill/GEMS-3D) |
| PULSE | Optical motion capture + surface EMG + eye tracking + wearable IMU + fingertip pressure | A synchronized daily-activity dataset with missing-modality recognition and cross-modal signal reconstruction tasks. | [Paper](https://neurips.cc/virtual/2026/poster/139681) · [Data](https://huggingface.co/datasets/velvet-pine-22/PULSE) |
| MM-IMDb | Image + text | A movie genre classification benchmark pairing posters with plot summaries. It is one of the most common image-text testbeds for incomplete multimodal classification. | [Paper](https://arxiv.org/abs/1702.01992) |
| HateMemes | Image + text | A meme understanding benchmark where hateful intent often depends on combining image and text. It is challenging because either modality alone can be insufficient for correct prediction. | [Paper](https://proceedings.nips.cc/paper/2020/hash/1b84c4cee2b8b3d823b30e2d604b1878-Abstract.html) |
| Food101 | Image + text | A food understanding benchmark used with paired visual and textual recipe information. It is useful for studying incomplete image-text recognition and retrieval. | [Paper](https://doi.org/10.1109/ICMEW.2015.7169757) |
| Audiovision-MNIST (avMNIST) | Image + audio | A bimodal digit classification benchmark composed of MNIST images and spoken-digit audio represented by MFCCs. It is a simple but widely used testbed for missing-modality classification with independent visual and acoustic inputs. | [Paper](https://openaccess.thecvf.com/content_eccv_2018_workshops/w35/html/Vielzeuf_CentralNet_a_Multilayer_Approach_for_Multimodal_Fusion_ECCVW_2018_paper.html) |
| PolyMNIST | Five image modalities | A synthetic multimodal benchmark where the same digit is rendered in five modality-specific visual styles with different backgrounds. It is widely used to test scalability and arbitrary missing-modality combinations beyond two-modal settings. | [Paper](https://openreview.net/forum?id=5Y21V0RDBV) |
| MCubeS | RGB + near-infrared + angle and degree of linear polarization | A pixel-level material segmentation dataset with aligned images from different sensors. It supports evaluation across subsets of color, infrared, and polarization inputs. | [Paper and data](https://vision.ist.i.kyoto-u.ac.jp/research/mcubes/) |
| NYU Depth V2 | RGB + depth | An indoor scene dataset with 1,449 densely labeled RGB-D image pairs. It is used to compare semantic segmentation with RGB alone, depth alone, and both inputs. | [Paper and data](https://cs.nyu.edu/~fergus/datasets/nyu_depth_v2.html) |
| CASIA-SURF | RGB + depth + infrared | A face presentation attack detection benchmark with synchronized RGB, depth, and infrared streams. It supports evaluation with different combinations of available sensors. | [Paper](https://arxiv.org/abs/1812.00408) |
| DeLiVER | RGB + depth + LiDAR + events | A synthetic driving dataset for arbitrary-modality semantic segmentation with multiple viewpoints, adverse weather, and sensor failure cases. | [Paper and data](https://jamycheung.github.io/DELIVER.html) |
| MS COCO | Image + caption text | A benchmark pairing images with human-written captions. Its paired data supports cross-modal retrieval and generation experiments with incomplete image-text pairs. | [Captions paper](https://arxiv.org/abs/1504.00325) · [Data](https://cocodataset.org/) |
| LasHeR | RGB video + thermal infrared video | A large-scale tracking benchmark with 1,224 aligned video pairs. LasHeR-Miss uses its test sequences to evaluate tracking under sensor outages. | [Paper](https://arxiv.org/abs/2104.13202) · [Missing-modality protocol](https://arxiv.org/abs/2607.24701) |
| MUSIC-AVQA | Audio + video + question text | A question-answering benchmark built from musical performances. It supports evaluation of how models answer questions when the audio or visual stream is withheld. | [Paper](https://arxiv.org/abs/2203.14072) |
| nuScenes | Camera + LiDAR + radar | A driving dataset with 3D annotations for perception tasks. Missing-modality studies use it to evaluate detection and segmentation when camera views or sensor streams are unavailable. | [Paper](https://arxiv.org/abs/1903.11027) · [Data](https://www.nuscenes.org/data-format) |
| RGBT234 | RGB video + thermal infrared video | A tracking benchmark with 234 paired video sequences. RGBT234-Miss evaluates tracking when parts of either stream are missing. | [Paper](https://www.sciencedirect.com/science/article/pii/S0031320319302808) · [Missing-modality protocol](https://arxiv.org/abs/2607.24701) |
| UR-FUNNY | Text + audio + video | A multimodal humor detection benchmark that combines language, prosody, and gestures from TED talks. It supports evaluating humor detection with subsets of these cues. | [Paper](https://aclanthology.org/D19-1211/) |
| VGGSound | Audio + video | A large-scale dataset of short clips with corresponding sound and video. It is used to evaluate audio-visual recognition and robustness when one stream is unavailable or degraded. | [Paper](https://arxiv.org/abs/2004.14368) · [Project](https://robots.ox.ac.uk/~vgg/data/vggsound/) |

<a id="contact-us"></a>
## 📮 Contact Us

If you find any missing work related to MML, please report it by opening an [issue](https://github.com/Jian-Lang/awesome-modality-missing-learning/issues/new) so that we can keep improving this list together with the community.

If you have other questions, please contact jian_lang@std.uestc.edu.cn.
