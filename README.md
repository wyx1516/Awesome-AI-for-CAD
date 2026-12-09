[![Awesome Logo](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![PR's Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)

<a id="overview"></a>

## 🔍 A Survey of AI-Driven 3D CAD Modeling: Generation, Reconstruction, and Editing

We present a systematic survey of AI-driven 3D CAD modeling, focusing on three core tasks: generation, reconstruction, and editing. This companion repository brings together representative methods, datasets, and evaluation protocols and is updated as the field evolves.

If you have suggestions for new resources or corrections for broken links,
please open an issue or submit a pull request. Contributions are welcome.

<p align="center">
  <img src="assets/survey_overview.png" alt="Survey structure and taxonomy" width="85%">
</p>

<a id="table-of-contents"></a>

### 📚 Table of Contents

- [🔍 Overview](#overview)
  - [📚 Table of Contents](#table-of-contents)
- [📄 Survey](#survey)
- [🧱 CAD Representations](#cad-representations)
- [🛠️ Methods for CAD Generation, Reconstruction, and Editing](#methods-for-cad-generation-reconstruction-and-editing)
  - [🎨 CAD Generation](#cad-generation)
    - [Learning-Based CAD Generation](#learning-based-cad-generation)
      - [Latent GAN-Based Generation](#latent-gan-based-generation)
      - [Autoregressive Structured Generation](#autoregressive-structured-generation)
      - [Diffusion-Based Generation](#diffusion-based-generation)
    - [LLM-Driven CAD Generation](#llm-driven-cad-generation)
      - [SFT-Based Methods](#sft-based-methods)
      - [Preference- and Reward-Guided Optimization](#preference--and-reward-guided-optimization)
    - [Agent-Based CAD Generation](#agent-based-cad-generation)
      - [Tool-augmented Methods](#tool-augmented-methods)
      - [Self-refinement Methods](#self-refinement-methods)
      - [Multi-agent Methods](#multi-agent-methods)
  - [🧩 CAD Reconstruction](#cad-reconstruction)
    - [CSG-Based Reconstruction](#csg-based-reconstruction)
      - [Search- and Optimization-Based Methods](#search--and-optimization-based-methods)
      - [Differentiable CSG Modeling](#differentiable-csg-modeling)
    - [Direct Geometry and B-rep Reconstruction](#direct-geometry-and-b-rep-reconstruction)
      - [Segmentation and Primitive Fitting](#segmentation-and-primitive-fitting)
      - [Implicit Neural Reconstruction](#implicit-neural-reconstruction)
      - [Graph-Based Geometry and Topology Modeling](#graph-based-geometry-and-topology-modeling)
    - [Parametric Construction Reconstruction](#parametric-construction-reconstruction)
      - [Geometry-Guided Feature Reconstruction](#geometry-guided-feature-reconstruction)
      - [Neural Sequence Modeling](#neural-sequence-modeling)
      - [Foundation Model-Based Program Synthesis](#foundation-model-based-program-synthesis)
  - [✏️ CAD Editing](#cad-editing)
    - [Direct Condition-Guided CAD Editing](#direct-condition-guided-cad-editing)
      - [Geometry- and Sketch-Guided Methods](#geometry--and-sketch-guided-methods)
      - [Language- and Multimodal-Guided Methods](#language--and-multimodal-guided-methods)
    - [Verification-Guided CAD Repair and Refinement](#verification-guided-cad-repair-and-refinement)
    - [Interaction-Guided Iterative Editing](#interaction-guided-iterative-editing)
- [🗂️ Datasets](#datasets-and-benchmarks)
  - [🎲 Unconditional Generation Datasets](#unconditional-generation)
  - [💬 Language-Conditioned Generation Datasets](#language-conditioned-generation)
  - [🖼️ Image- and Sketch-Conditioned CAD Generation Datasets](#image--and-sketch-conditioned-cad-generation)
  - [📐 Geometry-, Image-, and Sketch-Conditioned CAD Reconstruction Datasets](#geometry-conditioned-reconstruction)
  - [✏️ CAD Editing and Refinement Datasets](#cad-editing-and-refinement)
  - [🔗 Multimodal and Multi-Task Datasets](#multi-task-learning)
- [📊 Evaluation](#evaluation)
  - [Generation Evaluation](#generation-evaluation)
  - [Reconstruction Evaluation](#reconstruction-evaluation)
  - [Editing Evaluation](#editing-evaluation)
  - [Cross-Task Evaluation](#cross-task-evaluation)

<a id="survey"></a>

## 📄 Survey

- Title: *A Survey of AI-Driven 3D CAD Modeling: Generation, Reconstruction,
  and Editing*
- Scope: representations, methods, datasets, evaluation, applications, open
  challenges and future directions in structured CAD intelligence

<a id="cad-representations"></a>

## 🧱 CAD Representations

The survey distinguishes CSG, B-rep, and procedural CAD representations. The
procedural family is shown below as command sequences and code-based programs.

| Representation     | Typical form                           | Main strength                                | Main limitation                                                |
| ------------------ | -------------------------------------- | -------------------------------------------- | -------------------------------------------------------------- |
| CSG                | Primitive tree with Boolean operations | Compact and interpretable construction logic | Limited for complex free-form geometry                         |
| B-rep              | Faces, edges, vertices, and topology   | Precise boundary geometry                    | Does not uniquely recover design history                       |
| Command sequence   | Ordered operation and parameter tokens | Explicit procedural dependencies             | Limited by vocabulary and sequence errors                      |
| Code-based program | API-based CAD code or CAD-specific DSL | Executable, compositional, and editable      | Requires reliable code generation and a compatible CAD runtime |

<a id="methods-a-hierarchical-taxonomy"></a>
<a id="methods-for-cad-generation-reconstruction-and-editing"></a>

## 🛠️ Methods for CAD Generation, Reconstruction, and Editing

The taxonomy and method assignments follow Tables 1-3 of the survey. Methods
are organized by task; systems with capabilities in multiple tasks may appear
in more than one section.

Code links follow the survey tables. ❌ indicates that no code link is
provided in the corresponding table.

<a id="cad-generation"></a>

### 🎨 CAD Generation

#### Learning-Based CAD Generation

##### Latent GAN-Based Generation
<!--
These methods sample design codes with a latent GAN and use feed-forward
decoders to generate CAD command sequences. -->

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ICCV'21 | DeepCAD | [DeepCAD: A Deep Generative Network for Computer-Aided Design Models](https://openaccess.thecvf.com/content/ICCV2021/html/Wu_DeepCAD_A_Deep_Generative_Network_for_Computer-Aided_Design_Models_ICCV_2021_paper.html) | DeepCAD | [Code](https://github.com/ChrisWu1997/DeepCAD) |
| AAAI'25 | Mamba-CAD | [Mamba-CAD: State Space Model for 3D Computer-Aided Design Generative Modeling](https://doi.org/10.1609/aaai.v39i5.32531) | Mamba-CAD | [Code](https://github.com/Sunny-Hack/Code-for-Mamba-CAD-AAAI-2025-) |

##### Autoregressive Structured Generation

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ICML'22 | SkexGen | [SkexGen: Autoregressive Generation of CAD Construction Sequences with Disentangled Codebooks](https://proceedings.mlr.press/v162/xu22k.html) | DeepCAD | [Code](https://github.com/samxuxiang/SkexGen) |
| TMLR'23 | SolidGen | [SolidGen: An Autoregressive Model for Direct B-rep Synthesis](https://openreview.net/forum?id=ZR2CDgADRo) | DeepCAD; PVar | ❌ |
| SIGGRAPH'25 | Stitch-A-Shape | [Stitch-A-Shape: Bottom-Up Learning for B-Rep Generation](https://doi.org/10.1145/3721238.3730661) | DeepCAD; ABC; Furniture B-rep | ❌ |
| ICML'23 | HNC-CAD | [Hierarchical Neural Coding for Controllable CAD Model Generation](https://proceedings.mlr.press/v202/xu23f.html) | DeepCAD | [Code](https://github.com/samxuxiang/HNC-CAD) |
| NeurIPS'24 | Text2CAD | [Text2CAD: Generating Sequential CAD Designs from Beginner-to-Expert Level Text Prompts](https://proceedings.neurips.cc/paper_files/paper/2024/hash/0e5b96f97c1813bb75f6c28532c2ecc7-Abstract-Conference.html) | Text2CAD | [Code](https://github.com/SadilKhan/Text2CAD) |
| SIGGRAPH Asia'25 | AutoBrep | [AutoBrep: Autoregressive B-Rep Generation with Unified Topology and Geometry](https://doi.org/10.1145/3757377.3763814) | ABC-1M; ABC-Constraint | [Code](https://github.com/AutodeskAILab/AutoBrep) |
| TOG'25 | BrepGPT | [BrepGPT: Autoregressive B-rep Generation with Voronoi Half-Patch](https://doi.org/10.1145/3763323) | DeepCAD | [Code](https://github.com/BunnySoCrazy/BrepGPT) |
| TII'25 | Img2CAD (Chen et al.) | [Img2CAD: Conditioned 3-D CAD Model Generation from Single Image with Structured Visual Geometry](https://doi.org/10.1109/TII.2025.3584476) | ABC-mono | ❌ |
| MM'25 | FreeCAD (Lin et al.) | [FreeCAD: A Multimodal Framework for 3D CAD Model Generation from Free-Form Prompts](https://doi.org/10.1145/3746027.3755550) | RealCAD | ❌ |

##### Diffusion-Based Generation

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| TOG'24 | BrepGen | [BrepGen: A B-rep Generative Diffusion Model with Structured Latent Geometry](https://doi.org/10.1145/3658129) | DeepCAD; ABC; Furniture B-rep | [Code](https://github.com/samxuxiang/BrepGen) |
| CVPR'25 | DTGBrepGen | [DTGBrepGen: A Novel B-rep Generative Model through Decoupling Topology and Geometry](https://doi.org/10.1109/CVPR52734.2025.01997) | DeepCAD; ABC; Furniture B-rep | [Code](https://github.com/jinli99/DTGBrepGen) |
| SIGGRAPH'25 | BrepDiff | [BrepDiff: Single-Stage B-rep Diffusion Model](https://doi.org/10.1145/3721238.3730698) | DeepCAD; ABC | [Code](https://github.com/brepdiff/brepdiff) |
| TOG'25 | HoLa | [HoLa: B-Rep Generation Using a Holistic Latent Representation](https://doi.org/10.1145/3730842) | DeepCAD; ABC; Text2CAD | ❌ |
| TMLR'25 | GenCAD | [GenCAD: Image-Conditioned Computer-Aided Design Generation with Transformer-Based Contrastive Representation and Diffusion Priors](https://openreview.net/forum?id=e817c1wEZ6) | DeepCAD-derived image/sketch pairs | [Code](https://github.com/ferdous-alam/GenCAD) |
| TVCG'25 | Diffusion-CAD | [Diffusion-CAD: Controllable Diffusion Model for Generating Computer-Aided Design Models](https://doi.org/10.1109/TVCG.2025.3535797) | DeepCAD | ❌ |
| JCDE'26 | GraphBRep | [GraphBRep: Explicit Graph Diffusion of B-Rep Topology for Efficient CAD Generation](https://doi.org/10.1093/jcde/qwaf136) | DeepCAD; ABC; Furniture B-rep | ❌ |
| arXiv'26 | CDDM | [Computer-Aided Design Generation by Cascaded Discrete Diffusion Model](https://arxiv.org/abs/2605.05031) | DeepCAD | ❌ |

#### LLM-Driven CAD Generation

##### SFT-Based Methods

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| C&G'24 | OpenECAD | [OpenECAD: An Efficient Visual Language Model for Editable 3D-CAD Design](https://doi.org/10.1016/j.cag.2024.104048) | OpenECAD (DeepCAD-derived) | [Code](https://github.com/YuanZhe-99/OpenECAD_Project) |
| arXiv'24 | CAD-MLLM | [CAD-MLLM: Unifying Multimodality-Conditioned CAD Generation with MLLM](https://arxiv.org/abs/2411.04954) | Omni-CAD | [Code](https://github.com/CAD-MLLM/CAD-MLLM) |
| arXiv'24 | BlenderLLM | [BlenderLLM: Training Large Language Models for Computer-Aided Design with Self-improvement](https://arxiv.org/abs/2412.14203) | BlendNet; CADBench | ❌ |
| T-ASE'26 | Text-to-CadQuery | [Text-to-CadQuery: Automating CAD Model Generation from Text with Scalable Large Language Models](https://doi.org/10.1109/TASE.2026.3756050) | Text-to-CadQuery dataset | [Code](https://github.com/Text-to-CadQuery/Text-to-CadQuery) |
| AAAI'25 | CAD-GPT | [CAD-GPT: Synthesising CAD Construction Sequence with Spatial Reasoning-Enhanced Multimodal LLMs](https://ojs.aaai.org/index.php/AAAI/article/view/32849) | DeepCAD-derived image/text pairs | [Code](https://github.com/SiyuWang0906/CAD-GPT) |
| JMD'25 | Sun et al. | [Large Language Models for Computer-Aided Design Fine Tuned: Dataset and Experiments](https://doi.org/10.1115/1.4067713) | Mechanical components (300 pairs per training set) | ❌ |
| ICLR'25 | FlexCAD | [FlexCAD: Unified and Versatile Controllable CAD Generation with Fine-Tuned Large Language Models](https://openreview.net/forum?id=Z0eiiV3Yyh) | DeepCAD | [Code](https://github.com/microsoft/FlexCAD) |
| CVPR'25 | CAD-Llama | [CAD-Llama: Leveraging Large Language Models for Computer-Aided Design Parametric 3D Model Generation](https://doi.org/10.1109/CVPR52734.2025.01730) | DeepCAD (SPCC annotations) | ❌ |
| NeurIPS'25 | GeoCAD | [GeoCAD: Local Geometry-Controllable CAD Generation with Large Language Models](https://doi.org/10.52202/085713-4363) | DeepCAD | [Code](https://github.com/Zhanwei-Z/GeoCAD) |
| CVPR'26 | Pointer-CAD | [Pointer-CAD: Unifying B-Rep and Command Sequences via Pointer-based Edges & Faces Selection](https://openaccess.thecvf.com/content/CVPR2026/html/Qi_Pointer-CAD_Unifying_B-Rep_and_Command_Sequences_via_Pointer-based_Edges__CVPR_2026_paper.html) | Recap-DeepCAD; Recap-OmniCAD<sup>+</sup> | ❌ |
| ECCV'26 | Pointer-CAD v2 | [Pointer-CAD v2: Plan-Then-Construct CAD Generation with Dimension-Aware Parametric Precision](https://doi.org/10.1007/978-3-032-37135-5_16) | OmniCAD-Plan; OmniCAD-Plan<sup>+</sup> | [Code](https://github.com/Snitro/Pointer-CAD-v2) |
| JMD'26 | CAD-Coder (Doris et al.) | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://doi.org/10.1115/1.4071305) | GenCAD-Code | [Code](https://github.com/anniedoris/CAD-Coder) |
| CAD'26 | Mind-CAD | [Mind-CAD: An Interpretable Multimodal Framework for Image-Guided CAD DSL Generation and Editing](https://doi.org/10.1016/j.cad.2026.104126) | Mind-CAD EditBench | ❌ |
| arXiv'26 | UniCAD-MLLM | [UniCAD: A Unified Benchmark and Universal Model for Multi-Modal Multi-Task CAD](https://arxiv.org/abs/2606.05058) | UniCAD; Fusion 360 Gallery | ❌ |

##### Preference- and Reward-Guided Optimization

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ICML'25 | CADFusion | [Text-to-CAD Generation through Infusing Visual Feedback in Large Language Models](https://proceedings.mlr.press/v267/wang25eg.html) | DeepCAD-derived text pairs | [Code](https://github.com/microsoft/CADFusion) |
| NeurIPS'25 | CAD-Coder (Guan et al.) | [CAD-Coder: Text-to-CAD Generation with Chain-of-Thought and Geometric Reward](https://doi.org/10.52202/085713-1999) | Text2CAD | ❌ |
| CVPR'26 | CME-CAD | [CME-CAD: Heterogeneous Collaborative Multi-Expert Reinforcement Learning for CAD Code Generation](https://openaccess.thecvf.com/content/CVPR2026/html/Niu_CME-CAD_Heterogeneous_Collaborative_Multi-Expert_Reinforcement_Learning_for_CAD_Code_Generation_CVPR_2026_paper.html) | CADExpert | ❌ |
| AAAI'26 | CAD-RL | [From Intent to Execution: Multimodal Chain-of-Thought Reinforcement Learning for Precise CAD Code Generation](https://doi.org/10.1609/aaai.v40i10.37763) | ExeCAD | ❌ |

#### Agent-Based CAD Generation

##### Tool-augmented Methods

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ICCV'25 | CAD-Assistant | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://openaccess.thecvf.com/content/ICCV2025/html/Mallis_CAD-Assistant_Tool-Augmented_VLLMs_as_Generic_CAD_Task_Solvers_ICCV_2025_paper.html) | SGPBench; SketchGraphs | [Code](https://github.com/dimitrismallis/CAD-Assistant) |
| Findings ACL'26 | TOOLCAD | [TOOLCAD: Exploring Tool-Using Large Language Models in Text-to-CAD Generation with Reinforcement Learning](https://aclanthology.org/2026.findings-acl.1160/) | DeepCAD; Text2CAD; custom trajectories | ❌ |

##### Self-refinement Methods

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| arXiv'24 | 3D-PreMise | [3D-PreMise: Can Large Language Models Generate 3D Shapes with Sharp Features and Parametric Control?](https://arxiv.org/abs/2401.06437) | 3D-PreMise | ❌ |
| arXiv'24 | Query2CAD | [Query2CAD: Generating CAD Models Using Natural Language Queries](https://arxiv.org/abs/2406.00144) | Query2CAD (57 queries) | [Code](https://github.com/akshay140601/Query2CAD) |
| ICLR'25 | CADCodeVerify | [Generating CAD Code with Vision-Language Models for 3D Designs](https://openreview.net/forum?id=BLWaTeucYX) | CADPrompt | ❌ |
| MODELSWARD'25 | IDDAG | [Iterative Diagnosis-Driven Augmented Generation (IDDAG) for Programmatic 3D CAD](https://doi.org/10.5220/0013443500003896) | Two case studies | ❌ |
| CAD'26 | CADDesigner | [CADDesigner: Conceptual CAD Model Generation with a General-Purpose Agent](https://doi.org/10.1016/j.cad.2026.104087) | DeepCAD | ❌ |
| ICLR'26 | Seek-CAD | [Seek-CAD: A Self-Refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek](https://openreview.net/forum?id=PzIc2TxhwN) | Seek-CAD SSR; DeepCAD | [Code](https://github.com/Sunny-Hack/Seek-CAD) |
| ICML'26 | ProCAD | [Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation](https://proceedings.mlr.press/v306/yuan26p.html) | ProCAD; Text2CAD | [Code](https://github.com/BoYuanVisionary/Pro-CAD) |
| EMNLP'26 | IterCAD (Hu et al.) | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://aclanthology.org/2026.emnlp-main.1466/) | IterCAD-Draw; Text2CAD; CADPrompt | [Code](https://github.com/KnowledgeXLab/IterCAD) |
| arXiv'26 | RA-CAD | [RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation](https://arxiv.org/abs/2608.05714) | CADFusion; Text2CAD | ❌ |

##### Multi-agent Methods

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| arXiv'25 | VLM-based MAS | [From Idea to CAD: A Language Model-Driven Multi-Agent System for Collaborative Design](https://arxiv.org/abs/2503.04417) | Custom design tasks | ❌ |
| IDETC-CIE'25 | MEDA | [MEDA: A Multi-Agent System for Parametric CAD Model Creation](https://doi.org/10.1115/detc2025-163946) | Custom CAD tasks | [Code](https://github.com/AnK-Accelerated-Komputing/MEDA) |
| arXiv'26 | CADSmith | [CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation](https://arxiv.org/abs/2603.26512) | Custom benchmark (100 prompts) | ❌ |

<a id="cad-reconstruction"></a>

### 🧩 CAD Reconstruction

#### CSG-Based Reconstruction

<a id="search-and-optimization-based-methods"></a>

##### Search- and Optimization-Based Methods

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| TOG'18 | InverseCSG | [InverseCSG: Automatic Conversion of 3D Models to CSG Trees](https://doi.org/10.1145/3272127.3275006) | InverseCSG-50 | ❌ |
| CVPR'18 | CSGNet | [CSGNet: Neural Shape Parser for Constructive Solid Geometry](https://openaccess.thecvf.com/content_cvpr_2018/html/Sharma_CSGNet_Neural_Shape_CVPR_2018_paper.html) | Synthetic 2D/3D; Trimble 3D Warehouse-derived 2D CAD shapes; Logos | [Code](https://github.com/Hippogriff/CSGNet) |
| GECCO'19 | Evolutionary CSG | [Optimizing Evolutionary CSG Tree Extraction](https://doi.org/10.1145/3321707.3321771) | Paper-specific CSG targets | ❌ |

##### Differentiable CSG Modeling

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| NeurIPS'20 | UCSG-Net | [UCSG-Net: Unsupervised Discovering of Constructive Solid Geometry Tree](https://proceedings.neurips.cc/paper_files/paper/2020/hash/63d5fb54a858dd033fe90e6e4a74b0f0-Abstract.html) | Trimble 3D Warehouse-derived 2D CAD shapes; ShapeNet-13 | [Code](https://github.com/kacperkan/ucsgnet) |
| CVPR'22 | CAPRI-Net | [CAPRI-Net: Learning Compact CAD Shapes with Adaptive Primitive Assembly](https://openaccess.thecvf.com/content/CVPR2022/html/Yu_CAPRI-Net_Learning_Compact_CAD_Shapes_With_Adaptive_Primitive_Assembly_CVPR_2022_paper.html) | ABC; ShapeNet | [Code](https://github.com/FENGGENYU/CAPRI-Net) |
| NeurIPS'23 | D²CSG | [D2CSG: Unsupervised Learning of Compact CSG Trees with Dual Complements and Dropouts](https://proceedings.neurips.cc/paper_files/paper/2023/hash/4732d425125832887f6c5a9675d49ead-Abstract-Conference.html) | ABC; ShapeNet-13 | [Code](https://github.com/FENGGENYU/D2CSG) |

#### Direct Geometry and B-rep Reconstruction

##### Segmentation and Primitive Fitting

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| CVPR'19 | SPFN | [Supervised Fitting of Geometric Primitives to 3D Point Clouds](https://openaccess.thecvf.com/content_CVPR_2019/html/Li_Supervised_Fitting_of_Geometric_Primitives_to_3D_Point_Clouds_CVPR_2019_paper.html) | ANSI Mechanical Components | [Code](https://github.com/lingxiaoli94/SPFN) |
| ECCV'20 | ParSeNet | [ParSeNet: A Parametric Surface Fitting Network for 3D Point Clouds](https://doi.org/10.1007/978-3-030-58571-6_16) | ABCPartsDataset; SplineDataset; TraceParts | [Code](https://github.com/Hippogriff/parsenet-codebase) |
| NeurIPS'20 | PIE-Net | [PIE-Net: Parametric Inference of Point Cloud Edges](https://proceedings.neurips.cc/paper_files/paper/2020/hash/e94550c93cd70fe748e6982b3439ad3b-Abstract.html) | ABC | [Code](https://github.com/wangxiaogang866/PIE-NET) |
| CVPR'24 | Point2CAD | [Point2CAD: Reverse Engineering CAD Models from 3D Point Clouds](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_Point2CAD_Reverse_Engineering_CAD_Models_from_3D_Point_Clouds_CVPR_2024_paper.html) | ABC | [Code](https://github.com/prs-eth/point2cad) |
| TOG'24 | Split-and-Fit | [Split-and-Fit: Learning B-Reps via Structure-Aware Voronoi Partitioning](https://doi.org/10.1145/3658155) | ABC; DEF real scans | ❌ |
| TVCG'25 | Mesh2Brep | [Mesh2Brep: B-Rep Reconstruction via Robust Primitive Fitting and Intersection-Aware Constraints](https://doi.org/10.1109/TVCG.2025.3525844) | ABC | ❌ |
| CVPR'25 | CADDreamer | [CADDreamer: CAD Object Generation from Single-view Images](https://openaccess.thecvf.com/content/CVPR2025/html/Li_CADDreamer_CAD_Object_Generation_from_Single-view_Images_CVPR_2025_paper.html) | ABC; DeepCAD; real captures | [Code](https://github.com/lidan233/CADDreamer) |

##### Implicit Neural Reconstruction

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| CVPR'23 | NerVE | [NerVE: Neural Volumetric Edges for Parametric Curve Extraction from Point Cloud](https://openaccess.thecvf.com/content/CVPR2023/html/Zhu_NerVE_Neural_Volumetric_Edges_for_Parametric_Curve_Extraction_From_Point_CVPR_2023_paper.html) | ABC | ❌ |
| TOG'24 | NeurCADRecon | [NeurCADRecon: Neural Representation for Reconstructing CAD Surfaces by Enforcing Zero Gaussian Curvature](https://doi.org/10.1145/3658171) | ABC; Fusion 360 Gallery; DeepCAD; CAPRI-Net | [Code](https://github.com/QiujieDong/NeurCADRecon) |

##### Graph-Based Geometry and Topology Modeling

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| TOG'22 | ComplexGen | [ComplexGen: CAD Reconstruction by B-Rep Chain Complex Generation](https://doi.org/10.1145/3528223.3530078) | ABC; ShapeNet; AIM@SHAPE-VISIONAIR | [Code](https://github.com/guohaoxiang/ComplexGen) |

#### Parametric Construction Reconstruction

##### Geometry-Guided Feature Reconstruction

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| CVPR'21 | ZoneGraph | [Inferring CAD Modeling Sequences Using Zone Graphs](https://openaccess.thecvf.com/content/CVPR2021/html/Xu_Inferring_CAD_Modeling_Sequences_Using_Zone_Graphs_CVPR_2021_paper.html) | Fusion 360 Gallery | ❌ |
| ECCV'22 | ExtrudeNet | [ExtrudeNet: Unsupervised Inverse Sketch-and-Extrude for Shape Parsing](https://doi.org/10.1007/978-3-031-20086-1_28) | ShapeNet | ❌ |
| CVPR'22 | Point2Cyl | [Point2Cyl: Reverse Engineering 3D Objects from Point Clouds to Extrusion Cylinders](https://openaccess.thecvf.com/content/CVPR2022/html/Uy_Point2Cyl_Reverse_Engineering_3D_Objects_From_Point_Clouds_to_Extrusion_CVPR_2022_paper.html) | Fusion 360 Gallery; DeepCAD | [Code](https://github.com/mikacuy/point2cyl) |
| CVPR'23 | SECAD-Net | [SECAD-Net: Self-Supervised CAD Reconstruction by Learning Sketch-Extrude Operations](https://openaccess.thecvf.com/content/CVPR2023/html/Li_SECAD-Net_Self-Supervised_CAD_Reconstruction_by_Learning_Sketch-Extrude_Operations_CVPR_2023_paper.html) | ABC; Fusion 360 Gallery | [Code](https://github.com/BunnySoCrazy/SECAD-Net) |
| CVPR'24 | SfmCAD | [SfmCAD: Unsupervised CAD Reconstruction by Learning Sketch-Based Feature Modeling Operations](https://doi.org/10.1109/CVPR52733.2024.00447) | ABC; ShapeNet; PartNet; synthetic trees | ❌ |
| ICML'26 | CADFit | [CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization](https://proceedings.mlr.press/v306/nehme26a.html) | DeepCAD; Fusion 360 Gallery; ABC | [Code](https://github.com/ghadinehme/CADFit) |

##### Neural Sequence Modeling

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| TOG'22 | Free2CAD | [Free2CAD: Parsing Freehand Drawings into CAD Commands](https://doi.org/10.1145/3528223.3530133) | Free2CAD | [Code](https://github.com/Enigma-li/Free2CAD) |
| IJCAI'23 | CADParser | [CADParser: A Learning Approach of Sequence Modeling for B-Rep CAD](https://doi.org/10.24963/ijcai.2023/200) | CADParser | ❌ |
| CVPR'24 | CAD-Diffuser | [Draw Step by Step: Reconstructing CAD Construction Sequences from Point Clouds via Multimodal Diffusion](https://doi.org/10.1109/CVPR52733.2024.02564) | DeepCAD; Fusion 360 Gallery | ❌ |
| ECCV'24 | TransCAD | [TransCAD: A Hierarchical Transformer for CAD Sequence Inference from Point Clouds](https://doi.org/10.1007/978-3-031-73030-6_2) | DeepCAD; Fusion 360 Gallery | ❌ |
| CVPR'24 | CAD-SIGNet | [CAD-SIGNet: CAD Language Inference from Point Clouds Using Layer-Wise Sketch Instance Guided Attention](https://doi.org/10.1109/CVPR52733.2024.00451) | DeepCAD; Fusion 360 Gallery; CC3D | ❌ |
| MM'25 | Drawing2CAD | [Drawing2CAD: Sequence-to-Sequence Learning for CAD Generation from Vector Drawings](https://doi.org/10.1145/3746027.3755782) | CAD-VGDrawing | [Code](https://github.com/lllssc/Drawing2CAD) |
| CAD'25 | eCAD-Net | [eCAD-Net: Editable Parametric CAD Models Reconstruction from Dumb B-Rep Models Using Deep Neural Networks](https://doi.org/10.1016/j.cad.2024.103806) | CC3D-Ops; Fusion 360 Gallery | ❌ |
| CVPR'25 | CADCrafter | [CADCrafter: Generating Computer-Aided Design Models from Unconstrained Images](https://doi.org/10.1109/CVPR52734.2025.01034) | DeepCAD; RealCAD (150 3D-printed models) | ❌ |
| TOG'25 | PS-CAD | [PS-CAD: Local Geometry Guidance via Prompting and Selection for CAD Reconstruction](https://doi.org/10.1145/3733595) | DeepCAD; Fusion 360 Gallery | ❌ |
| JMD'26 | GenCAD-3D | [GenCAD-Three-Dimensional: Computer-Aided Design Program Generation Using Multimodal Latent Space Alignment and Synthetic Dataset Balancing](https://doi.org/10.1115/1.4069276) | DeepCAD; SynthBal; 51 real scans | ❌ |

##### Foundation Model-Based Program Synthesis

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ICCV'25 | CAD-Recode | [CAD-Recode: Reverse Engineering CAD Code from Point Clouds](https://openaccess.thecvf.com/content/ICCV2025/html/Rukhovich_CAD-Recode_Reverse_Engineering_CAD_Code_from_Point_Clouds_ICCV_2025_paper.html) | CAD-Recode; DeepCAD; Fusion 360 Gallery; CC3D | [Code](https://github.com/filaPro/cad-recode) |
| AAAI'25 | CAD2Program | [From 2D CAD Drawings to 3D Parametric Models: A Vision-Language Approach](https://doi.org/10.1609/aaai.v39i8.32858) | Cabinet-368K | ❌ |
| MM'26 | IterCAD (Wu et al.) | [IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views](https://doi.org/10.1145/3767308.3836503) | CADExpert | ❌ |
| arXiv'25 | Cadrille | [Cadrille: Multi-Modal CAD Reconstruction with Reinforcement Learning](https://arxiv.org/abs/2505.22914) | CAD-Recode; DeepCAD; Fusion 360 Gallery; CC3D; Omni-CAD | [Code](https://github.com/col14m/cadrille) |
| SIGGRAPH Asia'25 | Img2CAD (You et al.) | [Img2CAD: Reverse Engineering 3D CAD Models from Images through VLM-Assisted Conditional Factorization](https://doi.org/10.1145/3757377.3763891) | CAD-ified ShapeNet; Pix3D | [Code](https://github.com/qq456cvb/Img2CAD) |
| arXiv'26 | CADENA | [CADENA: Stepwise CAD Reverse Engineering](https://arxiv.org/abs/2608.00799) | DeepCAD; Fusion 360 Gallery; MCB; CADENA-Bench; BenchCAD | [Code](https://github.com/zhemdi/cadena) |
| arXiv'26 | MIRAGE-CAD | [MIRAGE-CAD: Construction-Mediated Multimodal Generation of Executable CAD Programs](https://arxiv.org/abs/2608.28669) | FllumaOne-100K; Fusion 360 Gallery | [Code](https://github.com/Cad-Kernel/MIRAGE-CAD) |

<a id="cad-editing"></a>

### ✏️ CAD Editing

#### Direct Condition-Guided CAD Editing

##### Geometry- and Sketch-Guided Methods

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| TOG'20 | Sketch2CAD | [Sketch2CAD: Sequential CAD Modeling by Sketching in Context](https://doi.org/10.1145/3414685.3417807) | Synthetic Sketch2CAD sequences | [Code](https://github.com/Enigma-li/Sketch2CAD) |
| CGF'22 | DiffCAD | [Differentiable 3D CAD Programs for Bidirectional Editing](https://doi.org/10.1111/cgf.14476) | Custom Blender CAD programs | ❌ |

##### Language- and Multimodal-Guided Methods

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ICML'25 | CAD-Editor | [CAD-Editor: A Locate-then-Infill Framework with Automated Training Data Synthesis for Text-Based CAD Editing](https://proceedings.mlr.press/v267/yuan25g.html) | CAD-Editor (DeepCAD-derived); Fusion 360 Gallery | [Code](https://github.com/microsoft/CAD-Editor) |
| CAD'26 | Mind-CAD | [Mind-CAD: An Interpretable Multimodal Framework for Image-Guided CAD DSL Generation and Editing](https://doi.org/10.1016/j.cad.2026.104126) | Mind-CAD EditBench (DeepCAD-derived) | ❌ |

#### Verification-Guided CAD Repair and Refinement

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ACL'25 | ReCAD | [CADReview: Automatically Reviewing CAD Programs with Error Detection and Correction](https://aclanthology.org/2025.acl-long.489/) | CADReview (20K+ OpenSCAD program–image pairs) | [Code](https://github.com/Gary-code/CADReview) |
| NeurIPS'25 | CADMorph | [CADMorph: Geometry-Driven Parametric CAD Editing via a Plan-Generate-Verify Loop](https://doi.org/10.52202/085713-3352) | DeepCAD; CAD-Editor test set | ❌ |

#### Interaction-Guided Iterative Editing

| Venue | Method | Paper | Datasets | Code |
| --- | --- | --- | --- | --- |
| ICCV'25 | CAD-Assistant | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://openaccess.thecvf.com/content/ICCV2025/html/Mallis_CAD-Assistant_Tool-Augmented_VLLMs_as_Generic_CAD_Task_Solvers_ICCV_2025_paper.html) | SketchGraphs | [Code](https://github.com/dimitrismallis/CAD-Assistant) |
| ICLR'26 | Seek-CAD | [Seek-CAD: A Self-Refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek](https://openreview.net/forum?id=PzIc2TxhwN) | Qualitative editing examples | [Code](https://github.com/Sunny-Hack/Seek-CAD) |
| arXiv'26 | PR-CAD | [PR-CAD: Progressive Refinement for Unified Controllable and Faithful Text-to-CAD Generation with Large Language Models](https://arxiv.org/abs/2604.19773) | PR-CAD interaction set (DeepCAD-derived) | ❌ |
| EMNLP'26 | IterCAD (Hu et al.) | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://aclanthology.org/2026.emnlp-main.1466/) | IterCAD-Edit | [Code](https://github.com/KnowledgeXLab/IterCAD) |

<a id="datasets-and-benchmarks"></a>

## 🗂️ Datasets

The main dataset entries follow Table 4 and the dataset discussion in the
survey.

<p align="center">
  <img src="assets/dataset_lineage.png" alt="CAD dataset provenance" width="85%">
</p>

Gray arrows denote derivation or augmentation, and violet arrows denote
the integration of multiple source datasets. G, R, and E denote
generation, reconstruction, and editing.

<a id="unconditional-generation"></a>

### 🎲 Unconditional Generation Datasets

| Dataset | Size | Input modality | CAD Representation | Task | URL |
| --- | --- | --- | --- | --- | --- |
| ABC | ~1.0M | None / 3D shape | B-rep | Generation / Reconstruction | [Resource](https://deep-geometry.github.io/abc-dataset/) |
| DeepCAD | 178,238 | None / 3D shape | Command sequence | Generation / Reconstruction | [Resource](https://github.com/ChrisWu1997/DeepCAD) |
| Mamba-CAD | 77,078 | None | Command sequence | Generation | [Resource](https://doi.org/10.1609/aaai.v39i5.32531) |

<a id="language-conditioned-generation"></a>

### 💬 Language-Conditioned Generation Datasets

| Dataset | Size | Input modality | CAD Representation | Task | URL |
| --- | --- | --- | --- | --- | --- |
| Query2CAD | 57 | Text | FreeCAD macro | Generation | [Resource](https://github.com/akshay140601/Query2CAD) |
| Text2CAD | ~170K | Text | Command sequence | Generation | [Resource](https://github.com/SadilKhan/Text2CAD) |
| Mechanical Components | 3,325 | Text | STL meshes + dimensions | Generation | [Resource](https://doi.org/10.18738/T8/KV7HON) |
| Text-to-CadQuery dataset | ~170K | Text | CadQuery code | Generation | [Resource](https://github.com/Text-to-CadQuery/Text-to-CadQuery) |

<a id="image--and-sketch-conditioned-cad-generation"></a>

### 🖼️ Image- and Sketch-Conditioned CAD Generation Datasets

| Dataset | Size | Input modality | CAD Representation | Task | URL |
| --- | --- | --- | --- | --- | --- |
| ABC-mono | 208,853 | Image / Sketch | Command sequence | Generation | [Resource](https://doi.org/10.1109/TII.2025.3584476) |
| OpenECAD | up to 200K | Image | DSL | Generation | [Resource](https://doi.org/10.1016/j.cag.2024.104048) |
| GenCAD | 168,674 | Image / Sketch | Command sequence | Generation | [Resource](https://github.com/ferdous-alam/GenCAD) |
| GenCAD-Code | 163,671 | Image | CadQuery code | Generation | [Resource](https://github.com/anniedoris/CAD-Coder) |

<a id="geometry-conditioned-reconstruction"></a>

### 📐 Geometry-, Image-, and Sketch-Conditioned CAD Reconstruction Datasets

| Dataset | Size | Input modality | CAD Representation | Task | URL |
| --- | --- | --- | --- | --- | --- |
| Fusion 360 Gallery | 8,625 | 3D shape | Command sequence | Reconstruction / Generation | [Resource](https://github.com/AutodeskAILab/Fusion360GalleryDataset) |
| Free2CAD | ~210K | Sketch | Command sequence | Reconstruction | [Resource](https://github.com/Enigma-li/Free2CAD) |
| CC3D-Ops | >37K | 3D shape | Op types and steps | Reconstruction | [Resource](https://doi.org/10.1109/3DV57658.2022.00024) |
| CADParser | >40K | 3D shape | Command sequence | Reconstruction | [Resource](https://github.com/zhoushengdi/CADParser-A-Learning-Approach-of-Sequence-Modeling-for-B-Rep-CAD) |
| CAD-Recode | ~1.0M | 3D shape | CadQuery code | Reconstruction | [Resource](https://github.com/filaPro/cad-recode) |
| Img2CAD (You et al.) | 4,574 | Image | Command sequence | Reconstruction | [Resource](https://arxiv.org/abs/2408.01437) |

<a id="cad-editing-and-refinement"></a>

### ✏️ CAD Editing and Refinement Datasets

| Dataset | Size | Input modality | CAD Representation | Task | URL |
| --- | --- | --- | --- | --- | --- |
| CAD-Editor | 122K | Text | Command sequence | Editing | [Resource](https://github.com/microsoft/CAD-Editor) |
| CADReview | 20.9K | Image | OpenSCAD code | Editing | [Resource](https://github.com/Gary-code/CADReview) |
| Mind-CAD EditBench | ~18.7K | Image / Text | DSL | Generation / Editing | [Resource](https://doi.org/10.1016/j.cad.2026.104126) |
| PR-CAD interaction set | 1K | Text | DSL | Generation / Editing | [Resource](https://arxiv.org/abs/2604.19773) |
| IterCAD-Bench | 1,000/200 | Engineering drawing / Text | CadQuery code | Reconstruction / Editing | [Resource](https://arxiv.org/abs/2606.13368) |

<a id="multi-task-learning"></a>

### 🔗 Multimodal and Multi-Task Datasets

| Dataset | Size | Input modality | CAD Representation | Task | URL |
| --- | --- | --- | --- | --- | --- |
| Omni-CAD | 453,220 | 3D shape / Text / Image | Command sequence | Reconstruction / Generation | [Resource](https://github.com/CAD-MLLM/CAD-MLLM) |
| UniCAD | 1,448,150 | 3D shape / Text / Image / Sketch | CadQuery code | Reconstruction / Generation | [Resource](https://arxiv.org/abs/2606.05058) |

Dataset counts follow the reporting units used by their source papers and may
refer to models, augmented pairs, annotations, or interaction rounds. The 3D
shape modality includes B-reps, meshes, point clouds, and related geometric
observations.


<a id="evaluation"></a>

## 📊 Evaluation

### Generation Evaluation

- Unconditional generation uses MMD, COV, and JSD for distribution quality,
  plus uniqueness and novelty.
- Conditional generation uses CD and IoU for geometric fidelity and VLM-Eval
  and Human-Eval for instruction alignment. Command and parameter accuracy
  assess sequence agreement, while IR and VR measure output validity.

### Reconstruction Evaluation

- CD, HD, IoU, F-score, and NC measure geometric fidelity. IR and VR measure
  output validity.
- Representation metrics cover CSG compactness, surface and topology recovery,
  and construction-history recovery. CADParser also reports recall and
  parsing time.

### Editing Evaluation

- D-CLIP, VLM-Eval, and Human-Eval assess instruction alignment. CD, IoU,
  JSD, and IR assess edited outputs. Edit distance measures changes to the
  original sequence.
- CAD repair uses ROUGE-L, BERTScore, and diagnostic accuracy for feedback,
  and CD, MMD, JSD, and IR for corrected outputs.
- IterCAD-Edit uses CD-TR and AUC-TR to assess executability and fidelity.
  PR-CAD reports task success, interaction turns and time per turn, and SUS.

### Cross-Task Evaluation

Compare results under aligned test splits, preprocessing, and evaluation
settings. Report failure rates over the full test set and state when geometry
scores use only valid outputs.

