[![Awesome Logo](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![PR's Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)

<a id="overview"></a>

# 🔍 Overview

This repository collects representative research on artificial intelligence
for structured CAD modeling and accompanies the survey **Artificial
Intelligence for CAD Models: Generation, Reconstruction, and Editing**. It will
be continuously updated as the field develops.

Unlike general 3D content generation, AI for CAD must reason about geometry,
topology, parameters, constraints, construction histories, and executable
modeling programs. This repository organizes representative methods, datasets,
and evaluation protocols around three core tasks: **generation**,
**reconstruction**, and **editing**.

If you have suggestions for new resources or corrections for broken links,
please open an issue or submit a pull request. Contributions are welcome.

![CAD task overview](assets/task-overview.png)

<a id="table-of-contents"></a>

### 📚 Table of Contents

- [🔍 Overview](#overview)
  - [📚 Table of Contents](#table-of-contents)
- [📄 Survey](#survey)
- [🧱 CAD Representations](#cad-representations)
- [🛠️ Methods: A Hierarchical Taxonomy](#methods-a-hierarchical-taxonomy)
  - [🎨 CAD Generation](#cad-generation)
    - [Learning-based Generation](#learning-based-generation)
    - [LLM-driven Generation](#llm-driven-generation)
    - [Agent-based Generation](#agent-based-generation)
  - [🧩 CAD Reconstruction](#cad-reconstruction)
    - [CSG-based Reconstruction](#csg-based-reconstruction)
    - [Direct Geometry and B-rep Reconstruction](#direct-geometry-and-b-rep-reconstruction)
    - [Parametric Design-history Reconstruction](#parametric-design-history-reconstruction)
  - [✏️ CAD Editing](#cad-editing)
    - [Dedicated Condition-Guided Editing](#dedicated-condition-guided-editing)
    - [Verification-Guided Repair and Refinement](#verification-guided-repair-and-refinement)
    - [Unified Generation-and-Editing](#unified-generation-and-editing)
- [🗂️ Datasets and Benchmarks](#datasets-and-benchmarks)
  - [🎲 Unconditional Generation](#unconditional-generation)
  - [💬 Language-conditioned Generation](#language-conditioned-generation)
  - [🖼️ Image- and Sketch-conditioned CAD Modeling](#image--and-sketch-conditioned-cad-modeling)
  - [📐 Geometry-conditioned Reconstruction](#geometry-conditioned-reconstruction)
  - [✏️ CAD Editing and Refinement](#cad-editing-and-refinement)
  - [🔗 Multi-task Learning](#multi-task-learning)
- [📊 Evaluation](#evaluation)
- [🤝 Contributing](#contributing)
- [📢 Citation](#citation)

<a id="survey"></a>

# 📄 Survey

- Title: *Artificial Intelligence for CAD Models: Generation, Reconstruction,
  and Editing*
- Scope: representations, methods, datasets, evaluation, applications, and open
  challenges in structured CAD intelligence

<a id="cad-representations"></a>

# 🧱 CAD Representations

| Family             | Typical form                           | Main strength                                | Main limitation                                                |
| ------------------ | -------------------------------------- | -------------------------------------------- | -------------------------------------------------------------- |
| CSG                | Primitive tree with Boolean operations | Compact and interpretable construction logic | Limited for complex free-form geometry                         |
| B-rep              | Faces, edges, vertices, and topology   | Precise boundary geometry                    | Does not uniquely recover design history                       |
| Command sequence   | Ordered operation and parameter tokens | Explicit procedural dependencies             | Limited by vocabulary and sequence errors                      |
| Code-based program | API-based CAD code or CAD-specific DSL | Executable, compositional, and editable      | Requires reliable code generation and a compatible CAD runtime |

<a id="methods-a-hierarchical-taxonomy"></a>

# 🛠️ Methods: A Hierarchical Taxonomy

<a id="cad-generation"></a>

## 🎨 CAD Generation

### Learning-based Generation

#### Autoregressive Encoder-Decoder Methods

| Year | Venue            | Acronym     | Paper                                                                                                                                      | Condition                             | Representation                   | Project                                                            |
| ---- | ---------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------- | -------------------------------- | ------------------------------------------------------------------ |
| 2023 | TMLR'23          | SolidGen    | [SolidGen: An Autoregressive Model for Direct B-rep Synthesis](https://arxiv.org/abs/2203.13944)                                            | Unconditional / class / image / voxel | B-rep                            | ❌                                                                 |
| 2025 | SIGGRAPH Asia'25 | AutoBrep    | [AutoBrep: Autoregressive B-Rep Generation with Unified Topology and Geometry](https://doi.org/10.1145/3757377.3763814)                     | Unconditional                         | B-rep                            | [Code](https://github.com/AutodeskAILab/AutoBrep)                   |
| 2025 | TOG'25           | BrepGPT     | [BrepGPT: Autoregressive B-rep Generation with Voronoi Half-Patch](https://doi.org/10.1145/3763323)                                         | Unconditional                         | B-rep                            | [Code](https://github.com/BunnySoCrazy/BrepGPT)                     |
| 2021 | ICCV'21          | DeepCAD     | [DeepCAD: A Deep Generative Network for Computer-Aided Design Models](https://arxiv.org/abs/2105.09492)                                     | Unconditional                         | Sketch-extrude sequence          | [Code](https://github.com/ChrisWu1997/DeepCAD)                      |
| 2022 | ICML'22          | SkexGen     | [SkexGen: Autoregressive Generation of CAD Construction Sequences with Disentangled Codebooks](https://arxiv.org/abs/2207.04632)            | Latent codes                          | Command sequence                 | [Code](https://github.com/samxuxiang/SkexGen)                       |
| 2023 | ICML'23          | HNC-CAD     | [Hierarchical Neural Coding for Controllable CAD Model Generation](https://arxiv.org/abs/2307.00149)                                        | User controls                         | Command sequence                 | [Code](https://github.com/samxuxiang/HNC-CAD)                       |
| 2025 | AAAI'25          | Mamba-CAD   | [Mamba-CAD: State Space Model for 3D Computer-Aided Design Generative Modeling](https://doi.org/10.1609/aaai.v39i5.32531)                   | Unconditional                         | Command sequence                 | [Code](https://github.com/Sunny-Hack/Code-for-Mamba-CAD-AAAI-2025-) |
| 2026 | CVPR'26          | Pointer-CAD | Pointer-CAD: Unifying B-Rep and Command Sequences via Pointer-based Edges & Faces Selection                                                | Text + current B-rep                  | Pointer command sequence + B-rep | ❌                                                                 |
| 2024 | C&G'24           | OpenECAD    | [OpenECAD: An Efficient Visual Language Model for Editable 3D-CAD Design](https://doi.org/10.1016/j.cag.2024.104048)                        | Image                                 | CAD command program              | [Code](https://github.com/YuanZhe-99/OpenECAD_Project)              |
| 2024 | NeurIPS'24       | Text2CAD    | [Text2CAD: Generating Sequential CAD Designs from Beginner-to-Expert Level Text Prompts](https://arxiv.org/abs/2409.17106)                  | Text                                  | Command sequence                 | [Code](https://github.com/SadilKhan/Text2CAD)                       |
| 2025 | TII'25           | Img2CAD     | [Img2CAD: Conditioned 3-D CAD Model Generation from Single Image with Structured Visual Geometry](https://doi.org/10.1109/TII.2025.3584476) | Image                                 | Command sequence                 | [Code](https://github.com/qq456cvb/Img2CAD)                         |

#### Diffusion-based Methods

| Year | Venue       | Acronym        | Paper                                                                                                                                                                | Condition                            | Representation   | Project                                       |
| ---- | ----------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | ---------------- | --------------------------------------------- |
| 2024 | TOG'24      | BrepGen        | [BrepGen: A B-rep Generative Diffusion Model with Structured Latent Geometry](https://arxiv.org/abs/2401.15563)                                                       | Unconditional / class                | B-rep            | [Code](https://github.com/samxuxiang/BrepGen)  |
| 2025 | CVPR'25     | DTGBrepGen     | [DTGBrepGen: A Novel B-rep Generative Model through Decoupling Topology and Geometry](https://doi.org/10.1109/CVPR52734.2025.01997)                                   | Unconditional                        | B-rep            | [Code](https://github.com/jinli99/DTGBrepGen)  |
| 2025 | SIGGRAPH'25 | BrepDiff       | [BrepDiff: Single-Stage B-rep Diffusion Model](https://doi.org/10.1145/3721238.3730698)                                                                               | Unconditional                        | B-rep            | [Code](https://github.com/brepdiff/brepdiff)   |
| 2026 | JCDE'26     | GraphBRep      | [GraphBRep: Explicit Graph Diffusion of B-Rep Topology for Efficient CAD Generation](https://doi.org/10.1093/jcde/qwaf136)                                            | Unconditional                        | B-rep            | ❌                                            |
| 2025 | TOG'25      | HoLa           | [HoLa: B-Rep Generation Using a Holistic Latent Representation](https://doi.org/10.1145/3730842)                                                                      | Unconditional                        | B-rep            | ❌                                            |
| 2025 | SIGGRAPH'25 | Stitch-A-Shape | [Stitch-A-Shape: Bottom-Up Learning for B-Rep Generation](https://doi.org/10.1145/3721238.3730661)                                                                    | Unconditional                        | B-rep            | ❌                                            |
| 2025 | TMLR'25     | GenCAD         | [GenCAD: Image-Conditioned Computer-Aided Design Generation with Transformer-Based Contrastive Representation and Diffusion Priors](https://arxiv.org/abs/2409.16294) | Image                                | Command sequence | [Code](https://github.com/ferdous-alam/GenCAD) |
| 2025 | TVCG'25     | Diffusion-CAD  | [Diffusion-CAD: Controllable Diffusion Model for Generating Computer-Aided Design Models](https://doi.org/10.1109/TVCG.2025.3535797)                                  | Control signals                      | Command sequence | ❌                                            |
| 2026 | arXiv'26    | CDDM           | [Computer-Aided Design Generation by Cascaded Discrete Diffusion Model](https://arxiv.org/abs/2605.05031)                                                             | Unconditional / length / point cloud | Command sequence | ❌                                            |

### LLM-driven Generation

#### SFT-based Methods

| Year | Venue      | Acronym          | Paper                                                                                                                                       | Condition                              | Representation      | Project                                                     |
| ---- | ---------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | ------------------- | ----------------------------------------------------------- |
| 2025 | AAAI'25    | CAD-GPT          | CAD-GPT: Synthesising CAD Construction Sequence with Spatial Reasoning-Enhanced Multimodal LLMs                                             | Image / text                           | Command sequence    | [Code](https://github.com/SiyuWang0906/CAD-GPT)              |
| 2024 | arXiv'24   | CAD-MLLM         | [CAD-MLLM: Unifying Multimodality-Conditioned CAD Generation with MLLM](https://arxiv.org/abs/2411.04954)                                    | Multi-view images / text / point cloud | Command sequence    | [Code](https://github.com/CAD-MLLM/CAD-MLLM)                 |
| 2026 | JMD'26     | CAD-Coder (VLM)  | CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation                                                   | Image + text                           | CadQuery code       | ❌                                                          |
| 2025 | JMD'25     | LLM4CAD          | [Large Language Models for Computer-Aided Design Fine Tuned: Dataset and Experiments](https://doi.org/10.1115/1.4067713)                     | Text                                   | CadQuery code       | [Code](https://github.com/YuewanSun/LLM4CAD-DSL)             |
| 2025 | ICLR'25    | FlexCAD          | FlexCAD: Unified and Versatile Controllable CAD Generation with Fine-Tuned Large Language Models                                            | Structured text                        | Command sequence    | [Code](https://github.com/microsoft/FlexCAD)                 |
| 2024 | arXiv'24   | BlenderLLM       | [BlenderLLM: Training Large Language Models for Computer-Aided Design with Self-improvement](https://arxiv.org/abs/2412.14203)               | Text                                   | Blender Python code | ❌                                                          |
| 2025 | CVPR'25    | CAD-Llama        | CAD-Llama: Leveraging Large Language Models for Computer-Aided Design Parametric 3D Model Generation                                        | Text                                   | Command sequence    | ❌                                                          |
| 2025 | arXiv'25   | Text-to-CadQuery | [Text-to-CadQuery: A New Paradigm for CAD Generation with Scalable Large Model Capabilities](https://arxiv.org/abs/2505.06507)               | Text                                   | CadQuery code       | [Code](https://github.com/Text-to-CadQuery/Text-to-CadQuery) |
| 2025 | MM'25      | FreeCAD          | [FreeCAD: A Multimodal Framework for 3D CAD Model Generation from Free-Form Prompts](https://doi.org/10.1145/3746027.3755550)                | Free-form prompts                      | Command sequence    | ❌                                                          |
| 2025 | NeurIPS'25 | GeoCAD           | [GeoCAD: Local Geometry-Controllable CAD Generation with Large Language Models](https://doi.org/10.52202/085713-4363)                        | Local geometry                         | Command sequence    | [Code](https://github.com/Zhanwei-Z/GeoCAD)                  |
| 2025 | CGF'25     | Solver-Aided CAD | [A Solver-Aided Hierarchical Language for LLM-Driven CAD Design](https://doi.org/10.1111/cgf.70138)                                          | Text                                   | AIDL code           | ❌                                                          |
| 2025 | ICML'25    | CADFusion        | [Text-to-CAD Generation through Infusing Visual Feedback in Large Language Models](https://proceedings.mlr.press/v267/wang25eg.html)         | Text + rendering                       | Command sequence    | [Code](https://github.com/microsoft/CADFusion)               |
| 2026 | CAD'26     | Mind-CAD         | [Mind-CAD: An Interpretable Multimodal Framework for Image-Guided CAD DSL Generation and Editing](https://doi.org/10.1016/j.cad.2026.104126) | Image                                  | CAD DSL             | ❌                                                          |
| 2026 | arXiv'26   | UniCAD-MLLM      | [UniCAD: A Unified Benchmark and Universal Model for Multi-Modal Multi-Task CAD](https://arxiv.org/abs/2606.05058)                           | Multimodal                             | CadQuery code       | ❌                                                          |

#### SFT+RL-based Methods

| Year | Venue      | Acronym    | Paper                                                                                                                               | Condition             | Representation | Project                                        |
| ---- | ---------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------- | --------------------- | -------------- | ---------------------------------------------- |
| 2025 | NeurIPS'25 | CAD-Coder  | [CAD-Coder: Text-to-CAD Generation with Chain-of-Thought and Geometric Reward](https://doi.org/10.52202/085713-1999)                 | Text                  | CadQuery code  | [Code](https://github.com/anniedoris/CAD-Coder) |
| 2025 | arXiv'25   | CME-CAD    | [CME-CAD: Heterogeneous Collaborative Multi-Expert Reinforcement Learning for CAD Code Generation](https://arxiv.org/abs/2512.23333) | Orthographic drawings | CadQuery code  | ❌                                             |
| 2026 | AAAI'26    | Intent2CAD | From Intent to Execution: Multimodal Chain-of-Thought Reinforcement Learning for Precise CAD Code Generation                        | Multimodal            | CadQuery code  | ❌                                             |

### Agent-based Generation

#### Tool-augmented Methods

| Year | Venue   | Acronym       | Paper                                                                                              | Agent capability                    | Representation | Project |
| ---- | ------- | ------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------- | -------------- | ------- |
| 2025 | ICCV'25 | CAD-Assistant | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://arxiv.org/abs/2412.04708) | CAD tool use and execution feedback | FreeCAD Python | ❌      |

#### Self-refinement Methods

| Year | Venue         | Acronym                 | Paper                                                                                                                                    | Agent capability                                     | Representation        | Project                                           |
| ---- | ------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | --------------------- | ------------------------------------------------- |
| 2025 | ICLR'25       | CADCodeVerify           | [Generating CAD Code with Vision-Language Models for 3D Designs](https://openreview.net/forum?id=BLWaTeucYX)                              | Visual verification and iterative correction         | CadQuery code         | ❌                                                |
| 2024 | arXiv'24      | 3D-PreMise              | [3D-PreMise: Can Large Language Models Generate 3D Shapes with Sharp Features and Parametric Control?](https://arxiv.org/abs/2401.06437)  | Visual self-correction                               | Blender Python / mesh | ❌                                                |
| 2024 | arXiv'24      | Query2CAD               | [Query2CAD: Generating CAD Models Using Natural Language Queries](https://arxiv.org/abs/2406.00144)                                       | Execution-error and visual-feedback refinement       | FreeCAD Python macro  | [Code](https://github.com/akshay140601/Query2CAD)  |
| 2025 | MODELSWARD'25 | IDDAG                   | [Iterative Diagnosis-Driven Augmented Generation (IDDAG) for Programmatic 3D CAD](https://doi.org/10.5220/0013443500003896)               | Iterative diagnosis-driven generation                | Python CAD code       | ❌                                                |
| 2026 | CAD'26        | CADDesigner             | [CADDesigner: Conceptual CAD Model Generation with a General-Purpose Agent](https://doi.org/10.1016/j.cad.2026.104087)                    | Conceptual CAD generation and refinement             | ECIP code             | ❌                                                |
| 2026 | ICLR'26       | Seek-CAD                | [Seek-CAD: A Self-Refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek](https://arxiv.org/abs/2505.17702) | Local inference and self-refinement                  | Command sequence      | [Code](https://github.com/Sunny-Hack/Seek-CAD)     |
| 2026 | ICML'26       | Clarify Before You Draw | Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation                                                              | Proactive intent clarification                       | CadQuery code         | [Code](https://github.com/BoYuanVisionary/Pro-CAD) |
| 2026 | arXiv'26      | MA-RL CAD Agent         | [Memory-Augmented Reinforcement Learning Agent for CAD Generation](https://arxiv.org/abs/2605.19748)                                      | Memory-augmented reinforcement learning              | Command sequence      | ❌                                                |
| 2026 | arXiv'26      | IterCAD                 | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://arxiv.org/abs/2606.13368)               | Iterative planning, execution, and visual correction | CadQuery code         | ❌                                                |
| 2026 | arXiv'26      | RA-CAD                  | [RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation](https://arxiv.org/abs/2608.05714)                       | Learned post-execution critique and rewriting        | Command sequence      | ❌                                                |

#### Multi-agent Methods

| Year | Venue    | Acronym   | Paper                                                                                                                    | Agent capability                                  | Representation   | Project |
| ---- | -------- | --------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- | ---------------- | ------- |
| 2025 | arXiv'25 | IdeaToCAD | [From Idea to CAD: A Language Model-Driven Multi-Agent System for Collaborative Design](https://arxiv.org/abs/2503.04417) | Multi-agent requirements, modeling, and visual QA | CadQuery code    | ❌      |
| 2025 | DAC'25   | MEDA      | [MEDA: A Multi-Agent System for Parametric CAD Model Creation](https://doi.org/10.1115/detc2025-163946)                   | Multi-agent parametric model creation             | Parametric model | ❌      |

<a id="cad-reconstruction"></a>

## 🧩 CAD Reconstruction

### CSG-based Reconstruction

#### Search and Optimization-based Methods

| Year | Venue    | Acronym          | Paper                                                                                                | Input         | Output   | Project                                     |
| ---- | -------- | ---------------- | ---------------------------------------------------------------------------------------------------- | ------------- | -------- | ------------------------------------------- |
| 2018 | TOG'18   | InverseCSG       | [InverseCSG: Automatic Conversion of 3D Models to CSG Trees](https://doi.org/10.1145/3272127.3275006) | Mesh          | CSG tree | ❌                                          |
| 2018 | CVPR'18  | CSGNet           | [CSGNet: Neural Shape Parser for Constructive Solid Geometry](https://arxiv.org/abs/1712.08290)       | Image / voxel | CSG tree | [Code](https://github.com/Hippogriff/CSGNet) |
| 2019 | GECCO'19 | Evolutionary CSG | [Optimizing Evolutionary CSG Tree Extraction](https://doi.org/10.1145/3321707.3321771)                | Point cloud   | CSG tree | ❌                                          |

#### Differentiable CSG Modeling

| Year | Venue      | Acronym   | Paper                                                                                                                   | Input               | Output                 | Project                                     |
| ---- | ---------- | --------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------- | ---------------------- | ------------------------------------------- |
| 2020 | NeurIPS'20 | UCSG-Net  | [UCSG-Net: Unsupervised Discovering of Constructive Solid Geometry Tree](https://arxiv.org/abs/2006.09102)               | Voxel / point cloud | CSG tree               | [Code](https://github.com/kacperkan/ucsgnet) |
| 2022 | CVPR'22    | CAPRI-Net | [CAPRI-Net: Learning Compact CAD Shapes with Adaptive Primitive Assembly](https://arxiv.org/abs/2104.05652)              | Point cloud / voxel | CSG primitive assembly | ❌                                          |
| 2023 | NeurIPS'23 | D2CSG     | [D2CSG: Unsupervised Learning of Compact CSG Trees with Dual Complements and Dropouts](https://arxiv.org/abs/2309.00710) | Occupancy samples   | Compact CSG tree       | ❌                                          |

### Direct Geometry and B-rep Reconstruction

#### Segmentation and Primitive Fitting

| Year | Venue      | Acronym       | Paper                                                                                                                                       | Input        | Output                     | Project                                                |
| ---- | ---------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | -------------------------- | ------------------------------------------------------ |
| 2019 | CVPR'19    | SPFN          | [Supervised Fitting of Geometric Primitives to 3D Point Clouds](https://arxiv.org/abs/1811.08988)                                            | Point cloud  | Analytic primitives        | [Code](https://github.com/lingxiaoli94/SPFN)            |
| 2020 | ECCV'20    | ParSeNet      | [ParSeNet: A Parametric Surface Fitting Network for 3D Point Clouds](https://arxiv.org/abs/2003.12181)                                       | Point cloud  | Parametric surface patches | [Code](https://github.com/Hippogriff/parsenet-codebase) |
| 2020 | NeurIPS'20 | PIE-Net       | PIE-Net: Parametric Inference of Point Cloud Edges                                                                                          | Point cloud  | Parametric feature curves  | [Code](https://github.com/wangxiaogang866/PIE-NET)      |
| 2024 | CVPR'24    | Point2CAD     | [Point2CAD: Reverse Engineering CAD Models from 3D Point Clouds](https://arxiv.org/abs/2312.04962)                                           | Point cloud  | B-rep                      | [Code](https://github.com/prs-eth/point2cad)            |
| 2024 | TOG'24     | Split-and-Fit | [Split-and-Fit: Learning B-Reps via Structure-Aware Voronoi Partitioning](https://doi.org/10.1145/3658155)                                   | Point cloud  | B-rep                      | ❌                                                     |
| 2025 | TVCG'25    | Mesh2Brep     | [Mesh2Brep: B-Rep Reconstruction via Robust Primitive Fitting and Intersection-Aware Constraints](https://doi.org/10.1109/TVCG.2025.3525844) | Mesh         | B-rep                      | ❌                                                     |
| 2025 | CVPR'25    | CADDreamer    | [CADDreamer: CAD Object Generation from Single-view Images](https://arxiv.org/abs/2502.20732)                                                | Single image | Watertight B-rep           | [Code](https://github.com/lidan233/CADDreamer)          |

#### Implicit Neural Reconstruction

| Year | Venue   | Acronym      | Paper                                                                                                                                       | Input       | Output                       | Project                                           |
| ---- | ------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ---------------------------- | ------------------------------------------------- |
| 2023 | CVPR'23 | NerVE        | [NerVE: Neural Volumetric Edges for Parametric Curve Extraction from Point Cloud](https://arxiv.org/abs/2303.16465)                          | Point cloud | Parametric curve network     | ❌                                                |
| 2024 | TOG'24  | NeurCADRecon | [NeurCADRecon: Neural Representation for Reconstructing CAD Surfaces by Enforcing Zero Gaussian Curvature](https://arxiv.org/abs/2404.13420) | Point cloud | Neural signed distance field | [Code](https://github.com/QiujieDong/NeurCADRecon) |

#### Graph-based Geometry and Topology Modeling

| Year | Venue  | Acronym    | Paper                                                                                               | Input       | Output              | Project                                          |
| ---- | ------ | ---------- | --------------------------------------------------------------------------------------------------- | ----------- | ------------------- | ------------------------------------------------ |
| 2022 | TOG'22 | ComplexGen | [ComplexGen: CAD Reconstruction by B-Rep Chain Complex Generation](https://arxiv.org/abs/2205.14573) | Point cloud | B-rep chain complex | [Code](https://github.com/guohaoxiang/ComplexGen) |

### Parametric Design-history Reconstruction

#### Geometry-guided Search and Optimization

| Year | Venue   | Acronym    | Paper                                                                                                                                       | Input              | Output                            | Project                                          |
| ---- | ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | --------------------------------- | ------------------------------------------------ |
| 2021 | CVPR'21 | ZoneGraph  | [Inferring CAD Modeling Sequences Using Zone Graphs](https://arxiv.org/abs/2103.03900)                                                       | B-rep              | Sketch-extrude Boolean program    | ❌                                               |
| 2022 | ECCV'22 | ExtrudeNet | [ExtrudeNet: Unsupervised Inverse Sketch-and-Extrude for Shape Parsing](https://doi.org/10.1007/978-3-031-20086-1_28)                        | 3D shape           | Sketch-extrude Boolean assembly   | ❌                                               |
| 2022 | CVPR'22 | Point2Cyl  | [Point2Cyl: Reverse Engineering 3D Objects from Point Clouds to Extrusion Cylinders](https://arxiv.org/abs/2112.09329)                       | Point cloud        | Extrusion cylinders               | [Code](https://github.com/mikacuy/point2cyl)      |
| 2023 | CVPR'23 | SECAD-Net  | [SECAD-Net: Self-Supervised CAD Reconstruction by Learning Sketch-Extrude Operations](https://arxiv.org/abs/2303.15796)                      | Point cloud        | Sketch-extrude primitives         | [Code](https://github.com/BunnySoCrazy/SECAD-Net) |
| 2024 | CVPR'24 | SfmCAD     | [SfmCAD: Unsupervised CAD Reconstruction by Learning Sketch-Based Feature Modeling Operations](https://doi.org/10.1109/CVPR52733.2024.00447) | Point cloud        | Parameterized sketch-path program | ❌                                               |
| 2026 | ICML'26 | CADFit     | CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization                                                                     | Mesh / point cloud | CadQuery code                     | [Code](https://github.com/ghadinehme/CADFit)      |

#### Neural Sequence Modeling

| Year | Venue    | Acronym           | Paper                                                                                                                                                                          | Input                     | Output                    | Project                                      |
| ---- | -------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------- | ------------------------- | -------------------------------------------- |
| 2022 | TOG'22   | Free2CAD          | [Free2CAD: Parsing Freehand Drawings into CAD Commands](https://arxiv.org/abs/2203.14917)                                                                                       | Freehand strokes          | Command sequence          | [Code](https://github.com/Enigma-li/Free2CAD) |
| 2023 | IJCAI'23 | CADParser         | CADParser: A Learning Approach of Sequence Modeling for B-Rep CAD                                                                                                              | B-rep                     | Command sequence          | ❌                                           |
| 2024 | CVPR'24  | Draw Step by Step | [Draw Step by Step: Reconstructing CAD Construction Sequences from Point Clouds via Multimodal Diffusion](https://doi.org/10.1109/CVPR52733.2024.02564)                         | Point cloud               | CAD construction sequence | ❌                                           |
| 2024 | ECCV'24  | TransCAD          | [TransCAD: A Hierarchical Transformer for CAD Sequence Inference from Point Clouds](https://arxiv.org/abs/2407.12702)                                                           | Point cloud               | Command sequence          | ❌                                           |
| 2024 | CVPR'24  | CAD-SIGNet        | [CAD-SIGNet: CAD Language Inference from Point Clouds Using Layer-Wise Sketch Instance Guided Attention](https://arxiv.org/abs/2402.17678)                                      | Point cloud               | Command sequence          | ❌                                           |
| 2025 | MM'25    | Drawing2CAD       | [Drawing2CAD: Sequence-to-Sequence Learning for CAD Generation from Vector Drawings](https://doi.org/10.1145/3746027.3755782)                                                   | Vector drawings           | Command sequence          | [Code](https://github.com/lllssc/Drawing2CAD) |
| 2025 | CAD'25   | eCAD-Net          | [eCAD-Net: Editable Parametric CAD Models Reconstruction from Dumb B-Rep Models Using Deep Neural Networks](https://doi.org/10.1016/j.cad.2024.103806)                          | B-rep                     | Command sequence          | ❌                                           |
| 2025 | CVPR'25  | CADCrafter        | [CADCrafter: Generating Computer-Aided Design Models from Unconstrained Images](https://doi.org/10.1109/CVPR52734.2025.01034)                                                   | Single-/multi-view images | Command sequence          | ❌                                           |
| 2025 | TOG'25   | PS-CAD            | [PS-CAD: Local Geometry Guidance via Prompting and Selection for CAD Reconstruction](https://doi.org/10.1145/3733595)                                                           | Point cloud               | Command sequence          | ❌                                           |
| 2026 | JMD'26   | GenCAD-3D         | [GenCAD-Three-Dimensional: Computer-Aided Design Program Generation Using Multimodal Latent Space Alignment and Synthetic Dataset Balancing](https://doi.org/10.1115/1.4069276) | Point cloud / mesh        | Command sequence          | ❌                                           |

#### Foundation Model-based Program Synthesis

| Year | Venue            | Acronym          | Paper                                                                                                                 | Input                                   | Output                 | Project                                         |
| ---- | ---------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | ---------------------- | ----------------------------------------------- |
| 2025 | ICCV'25          | CAD-Recode       | [CAD-Recode: Reverse Engineering CAD Code from Point Clouds](https://arxiv.org/abs/2412.14042)                         | Point cloud                             | CadQuery code          | [Code](https://github.com/filaPro/cad-recode)    |
| 2025 | AAAI'25          | 2D-to-3D CAD VLA | [From 2D CAD Drawings to 3D Parametric Models: A Vision-Language Approach](https://doi.org/10.1609/aaai.v39i8.32858)   | Orthographic drawings                   | Parametric CAD program | ❌                                              |
| 2025 | arXiv'25         | Cadrille         | [Cadrille: Multi-Modal CAD Reconstruction with Reinforcement Learning](https://arxiv.org/abs/2505.22914)               | Image + point cloud                     | CadQuery code          | ❌                                              |
| 2025 | SIGGRAPH Asia'25 | Img2CAD          | Img2CAD: Reverse Engineering 3D CAD Models from Images through VLM-Assisted Conditional Factorization                 | Single image                            | Command sequence       | ❌                                              |
| 2026 | arXiv'26         | CADENA           | [CADENA: Stepwise CAD Reverse Engineering](https://arxiv.org/abs/2608.00799)                                           | Mesh                                    | CadQuery code          | [Code](https://github.com/zhemdi/cadena)         |
| 2026 | arXiv'26         | MIRAGE-CAD       | [MIRAGE-CAD: Construction-Mediated Multimodal Generation of Executable CAD Programs](https://arxiv.org/abs/2608.28669) | Text / image / point cloud / STEP/B-rep | Flluma Python code     | [Code](https://github.com/Cad-Kernel/MIRAGE-CAD) |

<a id="cad-editing"></a>

## ✏️ CAD Editing

### Dedicated Condition-Guided Editing

#### Geometry-/Sketch-Guided Editing

| Year | Venue  | Acronym    | Paper                                                                                                 | Edit condition         | Target representation  | Project                                        |
| ---- | ------ | ---------- | ----------------------------------------------------------------------------------------------------- | ---------------------- | ---------------------- | ---------------------------------------------- |
| 2020 | TOG'20 | Sketch2CAD | [Sketch2CAD: Sequential CAD Modeling by Sketching in Context](https://doi.org/10.1145/3414685.3417807) | Freehand sketch        | CAD operation sequence | [Code](https://github.com/Enigma-li/Sketch2CAD) |
| 2022 | CGF'22 | DiffCAD    | [Differentiable 3D CAD Programs for Bidirectional Editing](https://doi.org/10.1111/cgf.14476)          | Geometric manipulation | Differentiable CAD DSL | ❌                                             |

#### Language-/Multimodal-Guided Program Editing

| Year | Venue             | Acronym    | Paper                                                                                                                                           | Edit condition   | Target representation | Project                                        |
| ---- | ----------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | --------------------- | ---------------------------------------------- |
| 2025 | EMNLP Findings'25 | mrCAD      | [mrCAD: Multimodal Communication to Refine Computer-Aided Designs](https://doi.org/10.18653/v1/2025.findings-emnlp.1248)                         | Text + sketch    | CAD action sequence   | [Code](https://github.com/AutodeskAILab/mrCAD)  |
| 2025 | ICML'25           | CAD-Editor | [CAD-Editor: A Locate-then-Infill Framework with Automated Training Data Synthesis for Text-Based CAD Editing](https://arxiv.org/abs/2502.03997) | Text instruction | Command sequence      | [Code](https://github.com/microsoft/CAD-Editor) |

### Verification-Guided Repair and Refinement

| Year | Venue      | Acronym   | Paper                                                                               | Edit condition  | Target representation | Project                                       |
| ---- | ---------- | --------- | ----------------------------------------------------------------------------------- | --------------- | --------------------- | --------------------------------------------- |
| 2025 | ACL'25     | CADReview | CADReview: Automatically Reviewing CAD Programs with Error Detection and Correction | Reference image | OpenSCAD code         | [Code](https://github.com/Gary-code/CADReview) |
| 2025 | NeurIPS'25 | CADMorph  | CADMorph: Geometry-Driven Parametric CAD Editing via a Plan-Generate-Verify Loop    | Target geometry | Command sequence      | ❌                                            |

### Unified Generation-and-Editing

| Year | Venue    | Acronym       | Paper                                                                                                                                                     | Edit condition   | Target representation | Project                                                |
| ---- | -------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | --------------------- | ------------------------------------------------------ |
| 2025 | ICCV'25  | CAD-Assistant | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://arxiv.org/abs/2412.04708)                                                        | Image + text     | FreeCAD Python code   | [Code](https://github.com/dimitrismallis/CAD-Assistant) |
| 2026 | CAD'26   | Mind-CAD      | [Mind-CAD: An Interpretable Multimodal Framework for Image-Guided CAD DSL Generation and Editing](https://doi.org/10.1016/j.cad.2026.104126)               | Text instruction | CAD DSL               | ❌                                                     |
| 2026 | arXiv'26 | PR-CAD        | [PR-CAD: Progressive Refinement for Unified Controllable and Faithful Text-to-CAD Generation with Large Language Models](https://arxiv.org/abs/2604.19773) | Text instruction | LogoUp 3D DSL         | ❌                                                     |
| 2026 | arXiv'26 | IterCAD       | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://arxiv.org/abs/2606.13368)                                | Text instruction | CadQuery code         | ❌                                                     |

<a id="datasets-and-benchmarks"></a>

# 🗂️ Datasets and Benchmarks

![CAD dataset provenance](assets/dataset-lineage.png)

<a id="unconditional-generation"></a>

## 🎲 Unconditional Generation

| Year | Dataset   | Size    | Representation   | Input modality  | Task                        | Characterization                                     | Project                                                                                                                                |
| ---- | --------- | ------- | ---------------- | --------------- | --------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 2019 | ABC       | ~1.0M   | B-rep            | None / 3D shape | Generation / reconstruction | Large-scale exact B-rep solids                       | [![link](https://img.shields.io/badge/Website-9cf)](https://deep-geometry.github.io/abc-dataset/)                                       |
| 2021 | DeepCAD   | 178,238 | Command sequence | None / 3D shape | Generation / reconstruction | Onshape construction histories parsed from ABC links | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=ChrisWu1997/DeepCAD)](https://github.com/ChrisWu1997/DeepCAD) |
| 2025 | Mamba-CAD | 77,078  | Command sequence | None            | Generation                  | DeepCAD- and ABC-derived long-sequence corpus        | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://doi.org/10.1609/aaai.v39i5.32531)                                          |

<a id="language-conditioned-generation"></a>

## 💬 Language-conditioned Generation

| Year | Dataset       | Size  | Representation   | Input modality | Task       | Characterization                                       | Project                                                                                                                                                            |
| ---- | ------------- | ----- | ---------------- | -------------- | ---------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2024 | Query2CAD     | 57    | FreeCAD macro    | Text           | Generation | Manually curated natural-language evaluation benchmark | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://arxiv.org/abs/2406.00144)                                                                              |
| 2024 | Text2CAD      | ~170K | Command sequence | Text           | Generation | ~660K multi-level text annotations                     | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=SadilKhan/Text2CAD)](https://github.com/SadilKhan/Text2CAD)                               |
| 2025 | LLM4CAD       | 3,325 | CadQuery code    | Text           | Generation | Five component classes; 3,325 text annotations         | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://doi.org/10.1115/1.4067713)                                                                             |
| 2025 | Text2CADQuery | ~170K | CadQuery code    | Text           | Generation | Text2CAD-derived text-CadQuery pairs                   | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=Text-to-CadQuery/Text-to-CadQuery)](https://github.com/Text-to-CadQuery/Text-to-CadQuery) |

<a id="image--and-sketch-conditioned-cad-modeling"></a>

## 🖼️ Image- and Sketch-conditioned CAD Modeling

| Year | Dataset     | Size       | Representation   | Input modality | Task       | Characterization                                    | Project                                                                                                                                  |
| ---- | ----------- | ---------- | ---------------- | -------------- | ---------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 2022 | Free2CAD    | ~210K      | Command sequence | Sketch         | Generation | Augmented freehand-stroke and CAD-command pairs     | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=Enigma-li/Free2CAD)](https://github.com/Enigma-li/Free2CAD)     |
| 2025 | ABC-mono    | 208,853    | Command sequence | Image / sketch | Generation | ABC-derived single-image and sketch conditions      | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://doi.org/10.1109/TII.2025.3584476)                                            |
| 2024 | OpenECAD    | Up to 200K | Command sequence | Image          | Generation | DeepCAD-derived image-operation-code pairs          | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://doi.org/10.1016/j.cag.2024.104048)                                           |
| 2025 | GenCAD      | 168,674    | Command sequence | Image / sketch | Generation | DeepCAD-derived image/sketch-command sequence pairs | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=ferdous-alam/GenCAD)](https://github.com/ferdous-alam/GenCAD)   |
| 2026 | GenCAD-Code | 163,671    | CadQuery code    | Image          | Generation | CadQuery scripts with five rendered views each      | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=anniedoris/CAD-Coder)](https://github.com/anniedoris/CAD-Coder) |

<a id="geometry-conditioned-reconstruction"></a>

## 📐 Geometry-conditioned Reconstruction

| Year | Dataset    | Size  | Representation            | Input modality | Task                        | Characterization                                           | Project                                                                                                                                                                                                                                                  |
| ---- | ---------- | ----- | ------------------------- | -------------- | --------------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2021 | Fusion 360 | 8,625 | Command sequence          | 3D shape       | Reconstruction / generation | Human-designed sketch-extrude programs and geometry        | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=AutodeskAILab/Fusion360GalleryDataset)](https://github.com/AutodeskAILab/Fusion360GalleryDataset)                                                                               |
| 2022 | CC3D-Ops   | >37K  | Operation types and steps | 3D shape       | Reconstruction              | B-rep entities labeled by construction operation           | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://doi.org/10.1109/3DV57658.2022.00024)                                                                                                                                                         |
| 2023 | CADParser  | >40K  | Command sequence          | 3D shape       | Reconstruction              | Paired final B-reps and feature histories                  | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=zhoushengdi/CADParser-A-Learning-Approach-of-Sequence-Modeling-for-B-Rep-CAD)](https://github.com/zhoushengdi/CADParser-A-Learning-Approach-of-Sequence-Modeling-for-B-Rep-CAD) |
| 2025 | CAD-Recode | ~1.0M | CadQuery code             | 3D shape       | Reconstruction              | Procedural code-shape pairs with sampled point clouds      | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=filaPro/cad-recode)](https://github.com/filaPro/cad-recode)                                                                                                                     |
| 2025 | Img2CAD    | 4,574 | Command sequence          | Image          | Reconstruction              | ShapeNet-derived single-view reverse-engineering benchmark | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://arxiv.org/abs/2408.01437)                                                                                                                                                                    |

<a id="cad-editing-and-refinement"></a>

## ✏️ CAD Editing and Refinement

| Year | Dataset                | Size        | Representation         | Input modality             | Task                 | Characterization                                   | Project                                                                                                                                  |
| ---- | ---------------------- | ----------- | ---------------------- | -------------------------- | -------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 2025 | mrCAD                  | 15,163      | 2D CAD action sequence | Text / sketch              | Generation / editing | Human 2D CAD generation-refinement rounds          | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=AutodeskAILab/mrCAD)](https://github.com/AutodeskAILab/mrCAD)   |
| 2025 | CAD-Editor             | 122K        | Command sequence       | Text                       | Editing              | 120K synthetic and 2K verified edit triplets       | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=microsoft/CAD-Editor)](https://github.com/microsoft/CAD-Editor) |
| 2025 | CADReview              | 20.9K       | OpenSCAD code          | Image                      | Editing              | Program-image pairs with errors and feedback       | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=Gary-code/CADReview)](https://github.com/Gary-code/CADReview)   |
| 2026 | Mind-CAD EditBench     | 18.7K       | DSL                    | Image / text               | Generation / editing | Complexity-stratified generation and editing       | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://doi.org/10.1016/j.cad.2026.104126)                                           |
| 2026 | PR-CAD interaction set | 1K          | DSL                    | Text                       | Generation / editing | DeepCAD-derived full-lifecycle interactions        | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://arxiv.org/abs/2604.19773)                                                    |
| 2026 | IterCAD-Bench          | 1,200 / 200 | CadQuery code          | Engineering drawing / text | Generation / editing | 1K engineering-drawing and 200 local-editing tasks | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://arxiv.org/abs/2606.13368)                                                    |

<a id="multi-task-learning"></a>

## 🔗 Multi-task Learning

| Year | Dataset  | Size      | Representation   | Input modality                   | Task                        | Characterization                                         | Project                                                                                                                            |
| ---- | -------- | --------- | ---------------- | -------------------------------- | --------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 2024 | Omni-CAD | 453,220   | Command sequence | 3D shape / text / image          | Reconstruction / generation | Command sequences aligned with text, views, and points   | [![GitHub](https://api.infinitescript.com/badgen/github?color=ff8800&repo=CAD-MLLM/CAD-MLLM)](https://github.com/CAD-MLLM/CAD-MLLM) |
| 2026 | UniCAD   | 1,448,150 | CadQuery code    | 3D shape / text / image / sketch | Reconstruction / generation | Unified generation, reconstruction, and CAD-QA benchmark | [![link](https://img.shields.io/badge/Paper-b31b1b)](https://arxiv.org/abs/2606.05058)                                              |

Dataset counts follow the reporting units used by their source papers and may
refer to models, augmented pairs, annotations, or interaction rounds. The 3D
shape modality includes B-reps, meshes, point clouds, and related geometric
observations. For editing datasets, the listed representation is also the
existing CAD state supplied to the model.

<a id="evaluation"></a>

# 📊 Evaluation

Evaluation should match the task and native representation. Common dimensions
include:

- **Geometry:** Chamfer Distance, IoU, Coverage, MMD, and JSD.
- **Structure:** command accuracy, parameter accuracy, topology validity, and
  constraint consistency.
- **Execution:** invalid ratio, parsing rate, and valid solid ratio.
- **Condition alignment:** text-image similarity, instruction satisfaction, and
  semantic consistency.
- **Editing:** edit correctness, locality, preservation, and interaction cost.
- **Joint validity and fidelity:** CD tolerance-recall and AUC-TR account for
  failed executions rather than evaluating geometry only on valid outputs.

Results are comparable only when the dataset split, preprocessing, sampling,
command vocabulary, CAD kernel, and metric implementation are aligned.

<a id="contributing"></a>

# 🤝 Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md). When adding a paper, include a
stable publication link, an official project or code link when available, and
the method's input condition and native CAD representation.

<a id="citation"></a>

# 📢 Citation

If this survey or repository is useful in your research, please cite:

```bibtex
@article{wang2026aicad,
  title   = {Artificial Intelligence for CAD Models: Generation,
             Reconstruction, and Editing},
  author  = {Wang, Yaxian},
  year    = {2026},
  note    = {Manuscript}
}
```
