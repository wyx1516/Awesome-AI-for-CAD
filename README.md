[![Awesome Logo](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![PR's Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)

<a id="overview"></a>

## 🔍  A Survey of AI-Driven 3D CAD Modeling: Generation, Reconstruction, and Editing

We present a systematic survey of AI-driven 3D CAD modeling, focusing on
three core tasks: **generation**, **reconstruction**, and **editing**.
This companion repository brings together representative methods, datasets,
and evaluation protocols and is updated as the field evolves.  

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
- [🛠️ Methods: A Hierarchical Taxonomy](#methods-a-hierarchical-taxonomy)
  - [🎨 CAD Generation](#cad-generation)
    - [Learning-Based CAD Generation](#learning-based-cad-generation)
      - [Latent GAN-based Generation](#latent-gan-based-generation)
      - [Autoregressive Structured Generation](#autoregressive-structured-generation)
      - [Diffusion-based Generation](#diffusion-based-generation)
    - [LLM-driven CAD Generation](#llm-driven-cad-generation)
      - [SFT-based Methods](#sft-based-methods)
      - [Preference- and Reward-Guided Optimization](#preference--and-reward-guided-optimization)
    - [Agent-based CAD Generation](#agent-based-cad-generation)
      - [Tool-augmented Methods](#tool-augmented-methods)
      - [Self-refinement Methods](#self-refinement-methods)
      - [Multi-agent Methods](#multi-agent-methods)
  - [🧩 CAD Reconstruction](#cad-reconstruction)
    - [CSG-based Reconstruction](#csg-based-reconstruction)
      - [Search and Optimization-based Methods](#search-and-optimization-based-methods)
      - [Differentiable CSG Modeling](#differentiable-csg-modeling)
    - [Direct Geometry and B-rep Reconstruction](#direct-geometry-and-b-rep-reconstruction)
      - [Segmentation and Primitive Fitting](#segmentation-and-primitive-fitting)
      - [Implicit Neural Reconstruction](#implicit-neural-reconstruction)
      - [Graph-based Geometry and Topology Modeling](#graph-based-geometry-and-topology-modeling)
    - [Parametric Construction Reconstruction](#parametric-construction-reconstruction)
      - [Geometry-guided Feature Reconstruction](#geometry-guided-feature-reconstruction)
      - [Neural Sequence Modeling](#neural-sequence-modeling)
      - [Foundation Model-based Program Synthesis](#foundation-model-based-program-synthesis)
  - [✏️ CAD Editing](#cad-editing)
    - [Direct Condition-Guided CAD Editing](#direct-condition-guided-cad-editing)
      - [Geometry- and Sketch-Guided Methods](#geometry--and-sketch-guided-methods)
      - [Language- and Multimodal-Guided Methods](#language--and-multimodal-guided-methods)
    - [Verification-Guided CAD Repair and Refinement](#verification-guided-cad-repair-and-refinement)
    - [Interaction-Guided Iterative Editing](#interaction-guided-iterative-editing)
- [🗂️ Datasets and Benchmarks](#datasets-and-benchmarks)
  - [🎲 Unconditional Generation](#unconditional-generation)
  - [💬 Language-conditioned Generation](#language-conditioned-generation)
  - [🖼️ Image- and Sketch-conditioned CAD Generation](#image--and-sketch-conditioned-cad-generation)
  - [📐 Geometry-, Image-, and Sketch-Conditioned CAD Reconstruction](#geometry-conditioned-reconstruction)
  - [✏️ CAD Editing and Refinement](#cad-editing-and-refinement)
  - [🔗 Multimodal and Multi-Task](#multi-task-learning)
  - [Additional 2D Resource](#additional-2d-resource)
- [📊 Evaluation](#evaluation)

<a id="survey"></a>

## 📄 Survey

- Title: *A Survey of AI-driven 3D CAD Modeling: Generation, Reconstruction,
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

## 🛠️ Methods: A Hierarchical Taxonomy

The taxonomy and method assignments follow Tables 1-3 of the survey. Methods
are organized by task; systems with capabilities in multiple tasks may appear
in more than one section.

Code links follow the survey tables. ❌ indicates that no code link is
provided in the corresponding table.

<a id="cad-generation"></a>

### 🎨 CAD Generation

Control scope uses **N** for unconditional generation, **G** for whole-model
conditioning, and **L** for explicit local or partial-CAD conditioning.

#### Learning-Based CAD Generation

##### Latent GAN-based Generation
<!--
These methods sample design codes with a latent GAN and use feed-forward
decoders to generate CAD command sequences. -->

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021 | ICCV'21 | DeepCAD | [DeepCAD: A Deep Generative Network for Computer-Aided Design Models](https://arxiv.org/abs/2105.09492) | Unconditioned | Command sequence | N | Transformer autoencoder, latent GAN, and feed-forward decoding | DeepCAD | [Code](https://github.com/ChrisWu1997/DeepCAD) |
| 2025 | AAAI'25 | Mamba-CAD | [Mamba-CAD: State Space Model for 3D Computer-Aided Design Generative Modeling](https://doi.org/10.1609/aaai.v39i5.32531) | Unconditioned | Command sequence | N | Mamba-based autoencoder, 1-D latent GAN, and non-autoregressive decoding | Mamba-CAD | [Code](https://github.com/Sunny-Hack/Code-for-Mamba-CAD-AAAI-2025-) |

##### Autoregressive Structured Generation

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | ICML'22 | SkexGen | [SkexGen: Autoregressive Generation of CAD Construction Sequences with Disentangled Codebooks](https://arxiv.org/abs/2207.04632) | Unconditioned / latent codes | Command sequence | N / G | Disentangled autoregressive codebooks | DeepCAD | [Code](https://github.com/samxuxiang/SkexGen) |
| 2023 | TMLR'23 | SolidGen | [SolidGen: An Autoregressive Model for Direct B-rep Synthesis](https://arxiv.org/abs/2203.13944) | Unconditioned / class / image / voxel | B-rep | N / G | Hierarchical vertex–edge–face autoregression | DeepCAD; PVar | ❌ |
| 2025 | SIGGRAPH'25 | Stitch-A-Shape | [Stitch-A-Shape: Bottom-Up Learning for B-Rep Generation](https://doi.org/10.1145/3721238.3730661) | Unconditioned / class / partial CAD | B-rep | N / G / L | Autoregressive vertex generation with feed-forward topology and geometry prediction | DeepCAD; ABC; Furniture B-rep | ❌ |
| 2023 | ICML'23 | HNC-CAD | [Hierarchical Neural Coding for Controllable CAD Model Generation](https://arxiv.org/abs/2307.00149) | Unconditioned / hierarchical codes / partial CAD | Command sequence | N / G / L | Hierarchical neural coding | DeepCAD | [Code](https://github.com/samxuxiang/HNC-CAD) |
| 2024 | NeurIPS'24 | Text2CAD | [Text2CAD: Generating Sequential CAD Designs from Beginner-to-Expert Level Text Prompts](https://arxiv.org/abs/2409.17106) | Text | Command sequence | G | Text-conditioned autoregressive Transformer | Text2CAD | [Code](https://github.com/SadilKhan/Text2CAD) |
| 2025 | SIGGRAPH Asia'25 | AutoBrep | [AutoBrep: Autoregressive B-Rep Generation with Unified Topology and Geometry](https://doi.org/10.1145/3757377.3763814) | Unconditioned / complexity / partial B-rep | B-rep | N / G / L | Unified topology–geometry autoregression | ABC-1M; ABC-Constraint | [Code](https://github.com/AutodeskAILab/AutoBrep) |
| 2025 | TOG'25 | BrepGPT | [BrepGPT: Autoregressive B-rep Generation with Voronoi Half-Patch](https://doi.org/10.1145/3763323) | Unconditioned | B-rep | N | Voronoi half-patch autoregression | DeepCAD | [Code](https://github.com/BunnySoCrazy/BrepGPT) |
| 2025 | TII'25 | Img2CAD (Chen et al.) | [Img2CAD: Conditioned 3-D CAD Model Generation from Single Image with Structured Visual Geometry](https://doi.org/10.1109/TII.2025.3584476) | Image | Command sequence | G | Structured visual geometry conditioning | ABC-mono | ❌ |
| 2025 | MM'25 | FreeCAD (Lin et al.) | [FreeCAD: A Multimodal Framework for 3D CAD Model Generation from Free-Form Prompts](https://doi.org/10.1145/3746027.3755550) | Text and/or images | Command sequence | G | Autoregressive generation with dynamic masking and prompt-based text normalization | RealCAD | ❌ |

##### Diffusion-based Generation

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2024 | TOG'24 | BrepGen | [BrepGen: A B-rep Generative Diffusion Model with Structured Latent Geometry](https://arxiv.org/abs/2401.15563) | Unconditioned / class | B-rep | N / G | Structured-latent geometry diffusion | DeepCAD; ABC; Furniture B-rep | [Code](https://github.com/samxuxiang/BrepGen) |
| 2025 | CVPR'25 | DTGBrepGen | [DTGBrepGen: A Novel B-rep Generative Model through Decoupling Topology and Geometry](https://doi.org/10.1109/CVPR52734.2025.01997) | Unconditioned / class | B-rep | N / G | Decoupled topology and geometry generation | DeepCAD; ABC; Furniture B-rep | [Code](https://github.com/jinli99/DTGBrepGen) |
| 2025 | SIGGRAPH'25 | BrepDiff | [BrepDiff: Single-Stage B-rep Diffusion Model](https://doi.org/10.1145/3721238.3730698) | Unconditioned | B-rep | N | Single-stage joint geometry–topology diffusion | DeepCAD; ABC | [Code](https://github.com/brepdiff/brepdiff) |
| 2025 | TOG'25 | HoLa | [HoLa: B-Rep Generation Using a Holistic Latent Representation](https://doi.org/10.1145/3730842) | Unconditioned / text / image / sketch | B-rep | N / G | Holistic latent B-rep generation | DeepCAD; ABC; Text2CAD | ❌ |
| 2025 | TMLR'25 | GenCAD | [GenCAD: Image-Conditioned Computer-Aided Design Generation with Transformer-Based Contrastive Representation and Diffusion Priors](https://arxiv.org/abs/2409.16294) | Unconditioned / image / sketch | Command sequence | N / G | Contrastive representation with diffusion priors | DeepCAD-derived image/sketch pairs | [Code](https://github.com/ferdous-alam/GenCAD) |
| 2025 | TVCG'25 | Diffusion-CAD | [Diffusion-CAD: Controllable Diffusion Model for Generating Computer-Aided Design Models](https://doi.org/10.1109/TVCG.2025.3535797) | Unconditioned / control signals | Command sequence | N / G / L | Controllable sequence diffusion | DeepCAD | ❌ |
| 2026 | JCDE'26 | GraphBRep | [GraphBRep: Explicit Graph Diffusion of B-Rep Topology for Efficient CAD Generation](https://doi.org/10.1093/jcde/qwaf136) | Unconditioned / class | B-rep | N / G | Explicit graph diffusion of topology | DeepCAD; ABC; Furniture B-rep | ❌ |
| 2026 | arXiv'26 | CDDM | [Computer-Aided Design Generation by Cascaded Discrete Diffusion Model](https://arxiv.org/abs/2605.05031) | Unconditioned / length | Command sequence | N / G | Cascaded discrete command–parameter diffusion | DeepCAD | ❌ |

#### LLM-driven CAD Generation

##### SFT-based Methods

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2024 | C&G'24 | OpenECAD | [OpenECAD: An Efficient Visual Language Model for Editable 3D-CAD Design](https://doi.org/10.1016/j.cag.2024.104048) | Image | Python-like CAD DSL | G | LoRA instruction tuning of vision-language models | OpenECAD (DeepCAD-derived) | [Code](https://github.com/YuanZhe-99/OpenECAD_Project) |
| 2024 | arXiv'24 | CAD-MLLM | [CAD-MLLM: Unifying Multimodality-Conditioned CAD Generation with MLLM](https://arxiv.org/abs/2411.04954) | Images / text | Command sequence | G | Unified multimodal large language model | Omni-CAD | [Code](https://github.com/CAD-MLLM/CAD-MLLM) |
| 2024 | arXiv'24 | BlenderLLM | [BlenderLLM: Training Large Language Models for Computer-Aided Design with Self-improvement](https://arxiv.org/abs/2412.14203) | Text | Blender Python code | G | SFT followed by self-improvement | BlendNet; CADBench | ❌ |
| 2026 | T-ASE'26 | Text-to-CadQuery | [Text-to-CadQuery: Automating CAD Model Generation from Text with Scalable Large Language Models](https://doi.org/10.1109/TASE.2026.3756050) | Text | CadQuery code | G | Scalable code-language-model generation | Text-to-CadQuery dataset | [Code](https://github.com/Text-to-CadQuery/Text-to-CadQuery) |
| 2025 | AAAI'25 | CAD-GPT | [CAD-GPT: Synthesising CAD Construction Sequence with Spatial Reasoning-Enhanced Multimodal LLMs](https://ojs.aaai.org/index.php/AAAI/article/view/32849) | Image / text | Command sequence | G | Spatial-reasoning-enhanced multimodal LLM | DeepCAD-derived image/text pairs | [Code](https://github.com/SiyuWang0906/CAD-GPT) |
| 2025 | JMD'25 | Sun et al. | [Large Language Models for Computer-Aided Design Fine Tuned: Dataset and Experiments](https://doi.org/10.1115/1.4067713) | Text | CadQuery code | G | GPT-3.5 fine-tuning on template-derived text–code pairs | Mechanical components (300 pairs per training set) | ❌ |
| 2025 | ICLR'25 | FlexCAD | [FlexCAD: Unified and Versatile Controllable CAD Generation with Fine-Tuned Large Language Models](https://arxiv.org/abs/2411.05823) | Partial CAD text | Command sequence | L | Fine-tuned LLM for unified controllable generation | DeepCAD | [Code](https://github.com/microsoft/FlexCAD) |
| 2025 | CVPR'25 | CAD-Llama | [CAD-Llama: Leveraging Large Language Models for Computer-Aided Design Parametric 3D Model Generation](https://doi.org/10.1109/CVPR52734.2025.01730) | Text | Command sequence | G | Fine-tuned large language model | DeepCAD (SPCC annotations) | ❌ |
| 2025 | NeurIPS'25 | GeoCAD | [GeoCAD: Local Geometry-Controllable CAD Generation with Large Language Models](https://doi.org/10.52202/085713-4363) | Local geometry | Command sequence | L | Geometry-aware LLM generation with local control | DeepCAD | [Code](https://github.com/Zhanwei-Z/GeoCAD) |
| 2026 | CVPR'26 | Pointer-CAD | [Pointer-CAD: Unifying B-Rep and Command Sequences via Pointer-based Edges & Faces Selection](https://openaccess.thecvf.com/content/CVPR2026/html/Qi_Pointer-CAD_Unifying_B-Rep_and_Command_Sequences_via_Pointer-based_Edges__CVPR_2026_paper.html) | Text + current B-rep | Command sequence | G | Qwen2.5 LoRA SFT with B-rep encoding and entity pointers | Recap-DeepCAD; Recap-OmniCAD<sup>+</sup> | ❌ |
| 2026 | ECCV'26 | Pointer-CAD v2 | [Pointer-CAD v2: Plan-Then-Construct CAD Generation with Dimension-Aware Parametric Precision](https://arxiv.org/abs/2606.29301) | Text + current B-rep | Command sequence | G | Plan-Then-Construct SFT with dimension-aware plans and parameter pointers | OmniCAD-Plan; OmniCAD-Plan<sup>+</sup> | [Code](https://github.com/Snitro/Pointer-CAD-v2) |
| 2026 | JMD'26 | CAD-Coder (Doris et al.) | [CAD-Coder: An Open-Source Vision-Language Model for Computer-Aided Design Code Generation](https://doi.org/10.1115/1.4071305) | Image + text | CadQuery code | G | SFT of a vision-language model for CAD code generation | GenCAD-Code | [Code](https://github.com/anniedoris/CAD-Coder) |
| 2026 | CAD'26 | Mind-CAD | [Mind-CAD: An Interpretable Multimodal Framework for Image-Guided CAD DSL Generation and Editing](https://doi.org/10.1016/j.cad.2026.104126) | Image | DSL | G | Interpretable multimodal generation and editing | Mind-CAD EditBench | ❌ |
| 2026 | arXiv'26 | UniCAD-MLLM | [UniCAD: A Unified Benchmark and Universal Model for Multi-Modal Multi-Task CAD](https://arxiv.org/abs/2606.05058) | Multimodal | CadQuery code | G | Universal multimodal, multi-task generation | UniCAD; Fusion 360 Gallery | ❌ |

##### Preference- and Reward-Guided Optimization

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | ICML'25 | CADFusion | [Text-to-CAD Generation through Infusing Visual Feedback in Large Language Models](https://proceedings.mlr.press/v267/wang25eg.html) | Text | Command sequence | G | Alternating supervised learning and visual-preference DPO | DeepCAD-derived text pairs | [Code](https://github.com/microsoft/CADFusion) |
| 2025 | NeurIPS'25 | CAD-Coder (Guan et al.) | [CAD-Coder: Text-to-CAD Generation with Chain-of-Thought and Geometric Reward](https://doi.org/10.52202/085713-1999) | Text | CadQuery code | G | SFT followed by CoT-guided GRPO with geometric reward | Text2CAD | ❌ |
| 2026 | CVPR'26 | CME-CAD | [CME-CAD: Heterogeneous Collaborative Multi-Expert Reinforcement Learning for CAD Code Generation](https://arxiv.org/abs/2512.23333) | Orthographic drawings | CadQuery code | G | Multi-expert fine-tuning followed by collaborative RL | CADExpert | ❌ |
| 2026 | AAAI'26 | CAD-RL | [From Intent to Execution: Multimodal Chain-of-Thought Reinforcement Learning for Precise CAD Code Generation](https://arxiv.org/abs/2508.10118) | Multimodal | CadQuery code | G | CoT cold-start SFT followed by multimodal RL post-training | ExeCAD | ❌ |

#### Agent-based CAD Generation

##### Tool-augmented Methods

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | ICCV'25 | CAD-Assistant | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://arxiv.org/abs/2412.04708) | Image + text | FreeCAD code | G | Training-free tool-augmented VLM with iterative CAD execution | SGPBench; SketchGraphs | [Code](https://github.com/dimitrismallis/CAD-Assistant) |
| 2026 | Findings ACL'26 | TOOLCAD | [TOOLCAD: Exploring Tool-Using Large Language Models in Text-to-CAD Generation with Reinforcement Learning](https://aclanthology.org/2026.findings-acl.1160/) | Text | Tool-call sequence | G | Stepwise tool use with SFT and curriculum-based online GRPO | DeepCAD; Text2CAD; custom trajectories | ❌ |

##### Self-refinement Methods

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2024 | arXiv'24 | 3D-PreMise | [3D-PreMise: Can Large Language Models Generate 3D Shapes with Sharp Features and Parametric Control?](https://arxiv.org/abs/2401.06437) | Text + parameters | Blender Python code / mesh | G | Prompt-based program synthesis with visual self-correction | 3D-PreMise | ❌ |
| 2024 | arXiv'24 | Query2CAD | [Query2CAD: Generating CAD Models Using Natural Language Queries](https://arxiv.org/abs/2406.00144) | Text | FreeCAD Python macro | G | Execution-error and visual-feedback refinement | Query2CAD (57 queries) | [Code](https://github.com/akshay140601/Query2CAD) |
| 2025 | ICLR'25 | CADCodeVerify | [Generating CAD Code with Vision-Language Models for 3D Designs](https://openreview.net/forum?id=BLWaTeucYX) | Text | CadQuery code | G | VLM-based verification and iterative code correction | CADPrompt | ❌ |
| 2025 | MODELSWARD'25 | IDDAG | [Iterative Diagnosis-Driven Augmented Generation (IDDAG) for Programmatic 3D CAD](https://doi.org/10.5220/0013443500003896) | Structured prompts | Python CAD code | G | Iterative diagnosis-driven augmented generation | Two case studies | ❌ |
| 2026 | CAD'26 | CADDesigner | [CADDesigner: Conceptual CAD Model Generation with a General-Purpose Agent](https://doi.org/10.1016/j.cad.2026.104087) | Concept / text | ECIP-based CAD code | G | General-purpose agent for conceptual CAD generation | DeepCAD | ❌ |
| 2026 | ICLR'26 | Seek-CAD | [Seek-CAD: A Self-Refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek](https://arxiv.org/abs/2505.17702) | Text | SSR-based CAD code | G | Local inference with iterative self-refinement | Seek-CAD SSR; DeepCAD | [Code](https://github.com/Sunny-Hack/Seek-CAD) |
| 2026 | ICML'26 | ProCAD | [Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation](https://arxiv.org/abs/2602.03045) | Ambiguous text | CadQuery code | G | Proactive intent clarification before execution | ProCAD; Text2CAD | [Code](https://github.com/BoYuanVisionary/Pro-CAD) |
| 2026 | EMNLP'26 | IterCAD (Hu et al.) | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://arxiv.org/abs/2606.13368) | Drawing / text | CadQuery code | G | Iterative planning, execution, and visual correction | IterCAD-Draw; Text2CAD; CADPrompt | [Code](https://github.com/KnowledgeXLab/IterCAD) |
| 2026 | arXiv'26 | RA-CAD | [RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation](https://arxiv.org/abs/2608.05714) | Text | Command sequence | G | Learned post-execution critique with trajectory-level RL | CADFusion; Text2CAD | ❌ |

##### Multi-agent Methods

| Year | Venue | Method | Paper | Condition | Generated Rep. | Control Scope | Generation Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | arXiv'25 | VLM-based MAS | [From Idea to CAD: A Language Model-Driven Multi-Agent System for Collaborative Design](https://arxiv.org/abs/2503.04417) | Image + text | CadQuery code | G | Multi-agent requirements, modeling, and visual QA | Custom design tasks | ❌ |
| 2025 | IDETC-CIE'25 | MEDA | [MEDA: A Multi-Agent System for Parametric CAD Model Creation](https://doi.org/10.1115/detc2025-163946) | Text prompts | Parametric model | G | Multi-agent parametric CAD model creation | Custom CAD tasks | [Code](https://github.com/AnK-Accelerated-Komputing/MEDA) |
| 2026 | arXiv'26 | CADSmith | [CADSmith: Multi-Agent CAD Generation with Programmatic Geometric Validation](https://arxiv.org/abs/2603.26512) | Text | CadQuery code | G | Multi-agent generation with nested execution repair and geometric verification | Custom benchmark (100 prompts) | ❌ |

<a id="cad-reconstruction"></a>

### 🧩 CAD Reconstruction

**Editability** indicates whether the output provides a modifiable construction
representation, such as a CSG tree, a CAD program, or a parametric feature sequence.

#### CSG-based Reconstruction

##### Search and Optimization-based Methods

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2018 | TOG'18 | InverseCSG | [InverseCSG: Automatic Conversion of 3D Models to CSG Trees](https://doi.org/10.1145/3272127.3275006) | Mesh | CSG tree | Yes | Geometric processing with program synthesis | InverseCSG-50 | ❌ |
| 2018 | CVPR'18 | CSGNet | [CSGNet: Neural Shape Parser for Constructive Solid Geometry](https://arxiv.org/abs/1712.08290) | Image / voxel | CSG tree | Yes | Neural program synthesis with iterative search | Synthetic 2D/3D; Trimble 3D Warehouse-derived 2D CAD shapes; Logos | [Code](https://github.com/Hippogriff/CSGNet) |
| 2019 | GECCO'19 | Evolutionary CSG | [Optimizing Evolutionary CSG Tree Extraction](https://doi.org/10.1145/3321707.3321771) | Point cloud | CSG tree | Yes | Genetic search with filtering and local refinement | Paper-specific CSG targets | ❌ |

##### Differentiable CSG Modeling

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2020 | NeurIPS'20 | UCSG-Net | [UCSG-Net: Unsupervised Discovering of Constructive Solid Geometry Tree](https://arxiv.org/abs/2006.09102) | Voxel | CSG tree | Yes | Unsupervised differentiable CSG decomposition | Trimble 3D Warehouse-derived 2D CAD shapes; ShapeNet-13 | [Code](https://github.com/kacperkan/ucsgnet) |
| 2022 | CVPR'22 | CAPRI-Net | [CAPRI-Net: Learning Compact CAD Shapes with Adaptive Primitive Assembly](https://arxiv.org/abs/2104.05652) | Point cloud / voxel | CSG primitive assembly | Yes | Differentiable primitive fitting and Boolean assembly | ABC; ShapeNet | [Code](https://github.com/FENGGENYU/CAPRI-Net) |
| 2023 | NeurIPS'23 | D²CSG | [D2CSG: Unsupervised Learning of Compact CSG Trees with Dual Complements and Dropouts](https://arxiv.org/abs/2309.00710) | Occupancy samples | Compact CSG tree | Yes | Unsupervised dual-branch neural CSG fitting | ABC; ShapeNet-13 | [Code](https://github.com/FENGGENYU/D2CSG) |

#### Direct Geometry and B-rep Reconstruction

##### Segmentation and Primitive Fitting

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2019 | CVPR'19 | SPFN | [Supervised Fitting of Geometric Primitives to 3D Point Clouds](https://arxiv.org/abs/1811.08988) | Point cloud | Analytic surface primitives | No | Supervised segmentation and primitive fitting | ANSI Mechanical Components | [Code](https://github.com/lingxiaoli94/SPFN) |
| 2020 | ECCV'20 | ParSeNet | [ParSeNet: A Parametric Surface Fitting Network for 3D Point Clouds](https://arxiv.org/abs/2003.12181) | Point cloud | Parametric surface patches | No | Segmentation with differentiable surface fitting | ABCPartsDataset; SplineDataset; TraceParts | [Code](https://github.com/Hippogriff/parsenet-codebase) |
| 2020 | NeurIPS'20 | PIE-Net | [PIE-Net: Parametric Inference of Point Cloud Edges](https://arxiv.org/abs/2007.04883) | Point cloud | Parametric feature curves | No | Edge detection and curve fitting | ABC | [Code](https://github.com/wangxiaogang866/PIE-NET) |
| 2024 | CVPR'24 | Point2CAD | [Point2CAD: Reverse Engineering CAD Models from 3D Point Clouds](https://arxiv.org/abs/2312.04962) | Point cloud | B-rep | No | Segmentation, primitive fitting, and topology assembly | ABC | [Code](https://github.com/prs-eth/point2cad) |
| 2024 | TOG'24 | Split-and-Fit | [Split-and-Fit: Learning B-Reps via Structure-Aware Voronoi Partitioning](https://doi.org/10.1145/3658155) | Point cloud | B-rep | No | Structure-aware Voronoi partitioning and analytic fitting | ABC; DEF real scans | ❌ |
| 2025 | TVCG'25 | Mesh2Brep | [Mesh2Brep: B-Rep Reconstruction via Robust Primitive Fitting and Intersection-Aware Constraints](https://doi.org/10.1109/TVCG.2025.3525844) | Mesh | B-rep | No | Robust primitive fitting with intersection constraints | ABC | ❌ |
| 2025 | CVPR'25 | CADDreamer | [CADDreamer: CAD Object Generation from Single-view Images](https://arxiv.org/abs/2502.20732) | Single image | Watertight B-rep | No | Multi-view diffusion, primitive fitting, and topology-preserving extraction | ABC; DeepCAD; real captures | [Code](https://github.com/lidan233/CADDreamer) |

##### Implicit Neural Reconstruction

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2023 | CVPR'23 | NerVE | [NerVE: Neural Volumetric Edges for Parametric Curve Extraction from Point Cloud](https://arxiv.org/abs/2303.16465) | Point cloud | Parametric curve network | No | Neural volumetric field and graph tracing | ABC | ❌ |
| 2024 | TOG'24 | NeurCADRecon | [NeurCADRecon: Neural Representation for Reconstructing CAD Surfaces by Enforcing Zero Gaussian Curvature](https://arxiv.org/abs/2404.13420) | Point cloud | Neural signed distance field | No | Curvature-regularized neural implicit reconstruction | ABC; Fusion 360 Gallery; DeepCAD; CAPRI-Net | [Code](https://github.com/QiujieDong/NeurCADRecon) |

##### Graph-based Geometry and Topology Modeling

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | TOG'22 | ComplexGen | [ComplexGen: CAD Reconstruction by B-Rep Chain Complex Generation](https://arxiv.org/abs/2205.14573) | Point cloud | B-rep chain complex | No | Joint bottom-up geometry and topology generation | ABC; ShapeNet; AIM@SHAPE-VISIONAIR | [Code](https://github.com/guohaoxiang/ComplexGen) |

#### Parametric Construction Reconstruction

##### Geometry-guided Feature Reconstruction

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2021 | CVPR'21 | ZoneGraph | [Inferring CAD Modeling Sequences Using Zone Graphs](https://arxiv.org/abs/2103.03900) | B-rep | sketch-extrude-Boolean program | Yes | Zone decomposition and graph search | Fusion 360 Gallery | ❌ |
| 2022 | ECCV'22 | ExtrudeNet | [ExtrudeNet: Unsupervised Inverse Sketch-and-Extrude for Shape Parsing](https://doi.org/10.1007/978-3-031-20086-1_28) | 3D shape | Sketch–extrude Boolean assembly | Yes | Unsupervised differentiable inverse graphics | ShapeNet | ❌ |
| 2022 | CVPR'22 | Point2Cyl | [Point2Cyl: Reverse Engineering 3D Objects from Point Clouds to Extrusion Cylinders](https://arxiv.org/abs/2112.09329) | Point cloud | Set of extrusion cylinders | Yes | Bottom-up extrusion decomposition and fitting | Fusion 360 Gallery; DeepCAD | [Code](https://github.com/mikacuy/point2cyl) |
| 2023 | CVPR'23 | SECAD-Net | [SECAD-Net: Self-Supervised CAD Reconstruction by Learning Sketch-Extrude Operations](https://arxiv.org/abs/2303.15796) | Voxel | Union of sketch–extrude primitives | Yes | Self-supervised differentiable reconstruction | ABC; Fusion 360 Gallery | [Code](https://github.com/BunnySoCrazy/SECAD-Net) |
| 2024 | CVPR'24 | SfmCAD | [SfmCAD: Unsupervised CAD Reconstruction by Learning Sketch-Based Feature Modeling Operations](https://doi.org/10.1109/CVPR52733.2024.00447) | Voxel | Parameterized sketch–path program | Yes | Unsupervised feature-operation learning | ABC; ShapeNet; PartNet; synthetic trees | ❌ |
| 2026 | ICML'26 | CADFit | [CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization](https://arxiv.org/abs/2605.01171) | Mesh | CadQuery code | Yes | Hybrid learned initialization and numerical optimization | DeepCAD; Fusion 360 Gallery; ABC | [Code](https://github.com/ghadinehme/CADFit) |

##### Neural Sequence Modeling

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | TOG'22 | Free2CAD | [Free2CAD: Parsing Freehand Drawings into CAD Commands](https://arxiv.org/abs/2203.14917) | Freehand strokes | Command sequence | Yes | Stroke parsing and command-sequence prediction | Free2CAD | [Code](https://github.com/Enigma-li/Free2CAD) |
| 2023 | IJCAI'23 | CADParser | [CADParser: A Learning Approach of Sequence Modeling for B-Rep CAD](https://doi.org/10.24963/ijcai.2023/200) | B-rep | Command sequence | Yes | Autoregressive sequence prediction | CADParser | ❌ |
| 2024 | CVPR'24 | CAD-Diffuser | [Draw Step by Step: Reconstructing CAD Construction Sequences from Point Clouds via Multimodal Diffusion](https://doi.org/10.1109/CVPR52733.2024.02564) | Point cloud | CAD construction sequence | Yes | Multimodal diffusion | DeepCAD; Fusion 360 Gallery | ❌ |
| 2024 | ECCV'24 | TransCAD | [TransCAD: A Hierarchical Transformer for CAD Sequence Inference from Point Clouds](https://arxiv.org/abs/2407.12702) | Point cloud | Command sequence | Yes | Hierarchical Transformer | DeepCAD; Fusion 360 Gallery | ❌ |
| 2024 | CVPR'24 | CAD-SIGNet | [CAD-SIGNet: CAD Language Inference from Point Clouds Using Layer-Wise Sketch Instance Guided Attention](https://arxiv.org/abs/2402.17678) | Point cloud | Command sequence | Yes | Sketch-instance-guided Transformer | DeepCAD; Fusion 360 Gallery; CC3D | ❌ |
| 2025 | MM'25 | Drawing2CAD | [Drawing2CAD: Sequence-to-Sequence Learning for CAD Generation from Vector Drawings](https://doi.org/10.1145/3746027.3755782) | Vector drawing(s) | Command sequence | Yes | Dual-decoder Transformer with command-guided parameter prediction | CAD-VGDrawing | [Code](https://github.com/lllssc/Drawing2CAD) |
| 2025 | CAD'25 | eCAD-Net | [eCAD-Net: Editable Parametric CAD Models Reconstruction from Dumb B-Rep Models Using Deep Neural Networks](https://doi.org/10.1016/j.cad.2024.103806) | B-rep | Command sequence | Yes | Operation recognition and sequence recovery | CC3D-Ops; Fusion 360 Gallery | ❌ |
| 2025 | CVPR'25 | CADCrafter | [CADCrafter: Generating Computer-Aided Design Models from Unconstrained Images](https://doi.org/10.1109/CVPR52734.2025.01034) | Single-/multi-view images | Command sequence | Yes | Geometry-conditioned latent diffusion with compiler-guided DPO | DeepCAD; RealCAD (150 3D-printed models) | ❌ |
| 2025 | TOG'25 | PS-CAD | [PS-CAD: Local Geometry Guidance via Prompting and Selection for CAD Reconstruction](https://doi.org/10.1145/3733595) | Point cloud | Command sequence | Yes | Residual-geometry prompting and step-wise candidate selection | DeepCAD; Fusion 360 Gallery | ❌ |
| 2026 | JMD'26 | GenCAD-3D | [GenCAD-Three-Dimensional: Computer-Aided Design Program Generation Using Multimodal Latent Space Alignment and Synthetic Dataset Balancing](https://doi.org/10.1115/1.4069276) | Point cloud / mesh | Command sequence | Yes | Contrastive alignment with conditional latent diffusion | DeepCAD; SynthBal; 51 real scans | ❌ |

##### Foundation Model-based Program Synthesis

| Year | Venue | Method | Paper | Condition | Recovered Rep. | Editability | Inference Strategy | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | ICCV'25 | CAD-Recode | [CAD-Recode: Reverse Engineering CAD Code from Point Clouds](https://arxiv.org/abs/2412.14042) | Point cloud | CadQuery code | Yes | Pre-trained language-model program generation | CAD-Recode; DeepCAD; Fusion 360 Gallery; CC3D | [Code](https://github.com/filaPro/cad-recode) |
| 2025 | AAAI'25 | CAD2Program | [From 2D CAD Drawings to 3D Parametric Models: A Vision-Language Approach](https://doi.org/10.1609/aaai.v39i8.32858) | Orthographic drawings | parametric CAD program | Yes | Vision–language geometric reasoning and program generation | Cabinet-368K | ❌ |
| 2026 | MM'26 | IterCAD (Wu et al.) | [IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views](https://doi.org/10.1145/3767308.3836503) | Dimensioned orthographic views | CadQuery code | Yes | Iterative program repair with learned revise-or-stop decisions | CADExpert | ❌ |
| 2026 | ICLR'26 | Cadrille | [Cadrille: Multi-Modal CAD Reconstruction with Reinforcement Learning](https://arxiv.org/abs/2505.22914) | Image / point cloud | CadQuery code | Yes | Multimodal VLM with online reinforcement learning | CAD-Recode; DeepCAD; Fusion 360 Gallery; CC3D; Omni-CAD | [Code](https://github.com/col14m/cadrille) |
| 2025 | SIGGRAPH Asia'25 | Img2CAD (You et al.) | [Img2CAD: Reverse Engineering 3D CAD Models from Images through VLM-Assisted Conditional Factorization](https://arxiv.org/abs/2408.01437) | Single image | Command sequence | Yes | VLM-assisted conditional factorization | CAD-ified ShapeNet; Pix3D | [Code](https://github.com/qq456cvb/Img2CAD) |
| 2026 | arXiv'26 | CADENA | [CADENA: Stepwise CAD Reverse Engineering](https://arxiv.org/abs/2608.00799) | Mesh | CadQuery code | Yes | Stepwise VLM generation with executed-geometry feedback | DeepCAD; Fusion 360 Gallery; MCB; CADENA-Bench; BenchCAD | [Code](https://github.com/zhemdi/cadena) |
| 2026 | arXiv'26 | MIRAGE-CAD | [MIRAGE-CAD: Construction-Mediated Multimodal Generation of Executable CAD Programs](https://arxiv.org/abs/2608.28669) | Text / image / point cloud / STEP/B-rep | Flluma Python code | Yes | Shared construction planning and code synthesis | FllumaOne-100K; Fusion 360 Gallery | [Code](https://github.com/Cad-Kernel/MIRAGE-CAD) |

<a id="cad-editing"></a>

### ✏️ CAD Editing

#### Direct Condition-Guided CAD Editing

##### Geometry- and Sketch-Guided Methods

| Year | Venue | Method | Paper | Edit Condition | Core Mechanism | Target Rep. | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2020 | TOG'20 | Sketch2CAD | [Sketch2CAD: Sequential CAD Modeling by Sketching in Context](https://doi.org/10.1145/3414685.3417807) | Freehand sketch | Operation recognition and localized update | CAD operation sequence | Synthetic Sketch2CAD sequences | [Code](https://github.com/Enigma-li/Sketch2CAD) |
| 2022 | CGF'22 | DiffCAD | [Differentiable 3D CAD Programs for Bidirectional Editing](https://doi.org/10.1111/cgf.14476) | Geometric manipulation | Differentiable parameter optimization | Differentiable CAD DSL | Custom Blender CAD programs | ❌ |

##### Language- and Multimodal-Guided Methods

| Year | Venue | Method | Paper | Edit Condition | Core Mechanism | Target Rep. | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | ICML'25 | CAD-Editor | [CAD-Editor: A Locate-then-Infill Framework with Automated Training Data Synthesis for Text-Based CAD Editing](https://arxiv.org/abs/2502.03997) | Text instruction | Locate-then-infill | CAD command sequence | CAD-Editor (DeepCAD-derived); Fusion 360 Gallery | [Code](https://github.com/microsoft/CAD-Editor) |
| 2026 | CAD'26 | Mind-CAD | [Mind-CAD: An Interpretable Multimodal Framework for Image-Guided CAD DSL Generation and Editing](https://doi.org/10.1016/j.cad.2026.104126) | Text instruction | Plan–execute localized update | CAD DSL | Mind-CAD EditBench (DeepCAD-derived) | ❌ |

#### Verification-Guided CAD Repair and Refinement

| Year | Venue | Method | Paper | Edit Condition | Core Mechanism | Target Rep. | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | ACL'25 | ReCAD | [CADReview: Automatically Reviewing CAD Programs with Error Detection and Correction](https://aclanthology.org/2025.acl-long.489/) | Reference image | Error diagnosis and code repair | OpenSCAD code | CADReview (20K+ OpenSCAD program–image pairs) | [Code](https://github.com/Gary-code/CADReview) |
| 2025 | NeurIPS'25 | CADMorph | [CADMorph: Geometry-Driven Parametric CAD Editing via a Plan-Generate-Verify Loop](https://doi.org/10.52202/085713-3352) | Target geometry | Plan–generate–verify | CAD command sequence | DeepCAD; CAD-Editor test set | ❌ |

#### Interaction-Guided Iterative Editing

| Year | Venue | Method | Paper | Edit Condition | Core Mechanism | Target Rep. | Datasets | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | ICCV'25 | CAD-Assistant | [CAD-Assistant: Tool-Augmented VLLMs as Generic CAD Task Solvers](https://arxiv.org/abs/2412.04708) | Image + text | Tool use and execution feedback | FreeCAD Python code | SketchGraphs | [Code](https://github.com/dimitrismallis/CAD-Assistant) |
| 2026 | ICLR'26 | Seek-CAD | [Seek-CAD: A Self-Refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek](https://arxiv.org/abs/2505.17702) | Text instruction | Local inference and self-refinement | SSR-based CAD code | Qualitative editing examples | [Code](https://github.com/Sunny-Hack/Seek-CAD) |
| 2026 | arXiv'26 | PR-CAD | [PR-CAD: Progressive Refinement for Unified Controllable and Faithful Text-to-CAD Generation with Large Language Models](https://arxiv.org/abs/2604.19773) | Text instruction | Progressive refinement with RL | LogoUp 3D DSL | PR-CAD interaction set (DeepCAD-derived) | ❌ |
| 2026 | EMNLP'26 | IterCAD (Hu et al.) | [IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing](https://arxiv.org/abs/2606.13368) | Text instruction | Iterative planning and sandbox feedback | CadQuery code | IterCAD-Edit | [Code](https://github.com/KnowledgeXLab/IterCAD) |

<a id="datasets-and-benchmarks"></a>

## 🗂️ Datasets and Benchmarks

The main dataset entries follow Table 4 and the dataset discussion in the
survey. The additional 2D resource mrCAD is identified separately below.

<p align="center">
  <img src="assets/dataset_lineage.png" alt="CAD dataset provenance" width="85%">
</p>

The figure shows an earlier version of the dataset lineage. Its
**Text2CADQuery** label refers to the **Text-to-CadQuery dataset** below.
Gray arrows denote derivation or augmentation, and violet arrows denote
the integration of multiple source datasets. G, R, and E denote
generation, reconstruction, and editing.

<a id="unconditional-generation"></a>

### 🎲 Unconditional Generation

| Year | Dataset | Size | Representation | Input modality | Task | Characterization | URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2019 | ABC | ~1.0M | B-rep | None / 3D shape | Generation / Reconstruction | Large-scale exact B-rep solids | [Resource](https://deep-geometry.github.io/abc-dataset/) |
| 2021 | DeepCAD | 178,238 | Command sequence | None / 3D shape | Generation / Reconstruction | Onshape construction histories parsed from ABC links | [Resource](https://github.com/ChrisWu1997/DeepCAD) |
| 2025 | Mamba-CAD | 77,078 | Command sequence | None | Generation | DeepCAD- and ABC-derived long-sequence corpus | [Resource](https://doi.org/10.1609/aaai.v39i5.32531) |

<a id="language-conditioned-generation"></a>

### 💬 Language-conditioned Generation

| Year | Dataset | Size | Representation | Input modality | Task | Characterization | URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2024 | Query2CAD | 57 | FreeCAD macro | Text | Generation | Manually curated natural-language evaluation benchmark | [Resource](https://github.com/akshay140601/Query2CAD) |
| 2024 | Text2CAD | ~170K | Command sequence | Text | Generation | ~660K multi-level text annotations | [Resource](https://github.com/SadilKhan/Text2CAD) |
| 2024 | Mechanical components | 3,325 | STL meshes + dimensions | Text | Generation | Text-paired subset of 5,000 parts across five classes | [Resource](https://doi.org/10.18738/T8/KV7HON) |
| 2025 | Text-to-CadQuery dataset | ~170K | CadQuery code | Text | Generation | Text2CAD-derived text–CadQuery pairs | [Resource](https://github.com/Text-to-CadQuery/Text-to-CadQuery) |

<a id="image--and-sketch-conditioned-cad-generation"></a>

### 🖼️ Image- and Sketch-conditioned CAD Generation

| Year | Dataset | Size | Representation | Input modality | Task | Characterization | URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | ABC-mono | 208,853 | Command sequence | Image / Sketch | Generation | ABC-derived single-image and sketch conditions | [Resource](https://doi.org/10.1109/TII.2025.3584476) |
| 2024 | OpenECAD | up to 200K | DSL | Image | Generation | DeepCAD-derived image–operation-code pairs | [Resource](https://doi.org/10.1016/j.cag.2024.104048) |
| 2025 | GenCAD | 168,674 | Command sequence | Image / Sketch | Generation | DeepCAD-derived image/sketch–command sequence pairs | [Resource](https://github.com/ferdous-alam/GenCAD) |
| 2026 | GenCAD-Code | 163,671 | CadQuery code | Image | Generation | CadQuery scripts with five rendered views each | [Resource](https://github.com/anniedoris/CAD-Coder) |

<a id="geometry-conditioned-reconstruction"></a>

### 📐 Geometry-, Image-, and Sketch-Conditioned CAD Reconstruction

| Year | Dataset | Size | Representation | Input modality | Task | Characterization | URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2021 | Fusion 360 Gallery | 8,625 | Command sequence | 3D shape | Reconstruction / Generation | Human-designed sketch–extrude programs and geometry | [Resource](https://github.com/AutodeskAILab/Fusion360GalleryDataset) |
| 2022 | Free2CAD | ~210K | Command sequence | Sketch | Reconstruction | Augmented freehand-stroke and CAD-command pairs | [Resource](https://github.com/Enigma-li/Free2CAD) |
| 2022 | CC3D-Ops | >37K | Op types and steps | 3D shape | Reconstruction | B-rep entities labeled by construction operation | [Resource](https://doi.org/10.1109/3DV57658.2022.00024) |
| 2023 | CADParser | >40K | Command sequence | 3D shape | Reconstruction | Paired final B-reps and feature histories | [Resource](https://github.com/zhoushengdi/CADParser-A-Learning-Approach-of-Sequence-Modeling-for-B-Rep-CAD) |
| 2025 | CAD-Recode | ~1.0M | CadQuery code | 3D shape | Reconstruction | Procedural code–shape pairs with sampled point clouds | [Resource](https://github.com/filaPro/cad-recode) |
| 2025 | Img2CAD (You et al.) | 4,574 | Command sequence | Image | Reconstruction | ShapeNet-derived single-view reverse-engineering benchmark | [Resource](https://arxiv.org/abs/2408.01437) |

<a id="cad-editing-and-refinement"></a>

### ✏️ CAD Editing and Refinement

| Year | Dataset | Size | Representation | Input modality | Task | Characterization | URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2025 | CAD-Editor | 122K | Command sequence | Text | Editing | 120K synthetic and 2K verified edit triplets | [Resource](https://github.com/microsoft/CAD-Editor) |
| 2025 | CADReview | 20.9K | OpenSCAD code | Image | Editing | Correct and erroneous programs with review feedback | [Resource](https://github.com/Gary-code/CADReview) |
| 2026 | Mind-CAD EditBench | ~18.7K | DSL | Image / Text | Generation / Editing | Complexity-stratified generation and editing | [Resource](https://doi.org/10.1016/j.cad.2026.104126) |
| 2026 | PR-CAD interaction set | 1K | DSL | Text | Generation / Editing | DeepCAD-derived full-lifecycle interactions | [Resource](https://arxiv.org/abs/2604.19773) |
| 2026 | IterCAD-Bench | 1,000/200 | CadQuery code | Engineering drawing / Text | Reconstruction / Editing | 1,000 IterCAD-Draw tasks and 200 IterCAD-Edit tasks | [Resource](https://arxiv.org/abs/2606.13368) |

<a id="multi-task-learning"></a>

### 🔗 Multimodal and Multi-Task

| Year | Dataset | Size | Representation | Input modality | Task | Characterization | URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2024 | Omni-CAD | 453,220 | Command sequence | 3D shape / Text / Image | Reconstruction / Generation | Command sequences aligned with text, views, and points | [Resource](https://github.com/CAD-MLLM/CAD-MLLM) |
| 2026 | UniCAD | 1,448,150 | CadQuery code | 3D shape / Text / Image / Sketch | Reconstruction / Generation | Unified generation, reconstruction, and CAD-QA benchmark | [Resource](https://arxiv.org/abs/2606.05058) |

Dataset counts follow the reporting units used by their source papers and may
refer to models, augmented pairs, annotations, or interaction rounds. The 3D
shape modality includes B-reps, meshes, point clouds, and related geometric
observations. For editing datasets, the listed representation is also the
existing CAD state supplied to the model.

### Additional 2D Resource

| Year | Dataset | Size | Representation | Input modality | Task | URL |
|------|---------|------|----------------|----------------|------|-----|
| 2025 | mrCAD | 15,163 instruction-execution rounds | 2D CAD action sequence | Text / sketch | Generation / editing | [Dataset](https://github.com/AutodeskAILab/mrCAD) |

<a id="evaluation"></a>

## 📊 Evaluation

Evaluation should match the task, native representation, and available reference
data. The survey discusses the following dimensions:

- **Geometric fidelity:** Chamfer Distance (CD), Hausdorff Distance (HD), IoU,
  F-score, and normal consistency (NC).
- **Distribution quality, diversity, and novelty:** MMD, coverage (COV), JSD,
  uniqueness, and novelty.
- **Representation recovery:** primitive and convex counts, surface-fitting
  accuracy, geometric-element F-scores, topology errors, command accuracy, and
  parameter accuracy, depending on the representation.
- **Output validity:** invalidity ratio (IR) and valid ratio (VR).
- **Conditional and edit alignment:** D-CLIP, VLM-Eval, and Human-Eval.
- **Editing:** instruction satisfaction, edit locality, structural preservation,
  and edit distance. Lower edit distance is meaningful only when the requested
  modification is achieved.
- **Repair feedback quality:** ROUGE-L, BERTScore, and strict diagnostic
  accuracy; corrected outputs also require geometric and validity evaluation.
- **Interaction performance and usability:** success rate, average interaction
  turns, average time per turn, and System Usability Scale (SUS).
- **Joint validity and fidelity:** CD tolerance-recall and AUC-TR account for
  failed executions rather than evaluating geometry only on valid outputs.

Results are comparable only when the dataset split, preprocessing, sampling,
command vocabulary, CAD kernel, and metric implementation are aligned.
<!--
<a id="contributing"></a>

## 🤝 Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md). When adding a paper, include a
stable publication link, an official project or code link when available, and
the method's input condition and native CAD representation.

<a id="citation"></a>

## 📢 Citation

If this survey or repository is useful in your research, please cite:

```bibtex
@article{wang2026aicad,
  title   = {A Survey of AI-driven 3D CAD Modeling: Generation,
             Reconstruction, and Editing},
  author  = {Wang, Yaxian and Shi, Jiangbo and Ding, Henghui and An, Yisheng
             and Liu, Jun and Wei, Bifan and Jiang, Xudong},
  year    = {2026},
  note    = {Manuscript}
}
``` -->
