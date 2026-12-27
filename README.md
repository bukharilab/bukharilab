<div align="center">

# BUKHARI LAB
## Computational Foundations of Trustworthy AI
### From semantic representation to correctable learning

**We develop computational methods that preserve meaning, make reasoning inspectable, turn expert corrections into reusable knowledge, and support reliable AI under change. Biomedical science and healthcare are our primary proving grounds.**

St. John's University · New York · Directed by Dr. Syed Ahmad Chan Bukhari

[![Website](https://img.shields.io/badge/Explore-Lab_Website-154154?style=for-the-badge)](https://bukharilab.org/) [![Papers](https://img.shields.io/badge/Scholar-Publications-287D80?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?hl=en&user=JhWJ5PEAAAAJ) [![Research atlas](https://img.shields.io/badge/Interactive-Research_Atlas-C39038?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/BukhariLab/ResearchAtlas)

</div>

---

## Flagship research programs
Three funded programs united by a central question: how can we turn trustworthy biomedical evidence into reliable computational decisions?

<table>
<tr><td width="48%"><a href="https://github.com/bukharilab/gosemantically"><img src="https://github.com/bukharilab/gosemantically/raw/refs/heads/main/image/logo.png" alt="goSemantically logo" width="220"></a></td><td><h3><a href="https://github.com/bukharilab/gosemantically">goSemantically</a></h3><b>NSF-supported semantic biomedical content authoring</b><p>Ontology-linked annotation, personalized expert recommendations and structured publishing. Make scientific content machine-actionable without removing human expertise.</p><a href="https://doi.org/10.1016/j.ins.2024.120441">Journal paper</a> · <a href="https://doi.org/10.1007/978-3-031-25380-5_6">Decentralized authoring paper</a> · <a href="https://github.com/bukharilab/KG4BioMedCntnAuthoring">KG4Bio</a></td></tr>
<tr><td><a href="https://github.com/bukharilab/ClinicalCodingAI"><img src="https://github.com/bukharilab/ClinicalCodingAI/raw/refs/heads/main/banner.svg" alt="ClinicalCodingAI" width="380"></a></td><td><h3><a href="https://github.com/bukharilab/ClinicalCodingAI">ClinicalCodingAI</a></h3><b>NSF PFI-TT · Trustworthy medical coding</b><p>From clinical language to hierarchy-aware structured prediction, evidence and human review.</p><a href="https://arxiv.org/abs/2607.11954">Graph-Constrained Policy Learning</a> · <a href="https://github.com/bukharilab/FHIRTrustBench">FHIRTrustBench</a></td></tr>
<tr><td><a href="https://github.com/bukharilab/RESPOND-Research"><img src="https://github.com/bukharilab/RESPOND-Research/raw/refs/heads/main/banner.svg" alt="RESPOND" width="380"></a></td><td><h3><a href="https://github.com/bukharilab/RESPOND-Research">RESPOND</a></h3><b>NIH / NHLBI · Neuro-symbolic drug repurposing</b><p>Integrating biomedical knowledge graphs, learned candidate rankings and experimental validation for pulmonary diseases.</p><a href="https://github.com/bukharilab/pulmobench">PulmoBench subproject</a> · <a href="https://huggingface.co/datasets/BukhariLab/PulmoBench">Benchmark card</a></td></tr>
</table>

## The science of trustworthy AI by design
Our research asks **what evidence means, how expertise enters computation, what an AI system should be permitted to conclude, and when evidence justifies changing its behavior.**

```mermaid
flowchart TB
 subgraph P[Four connected methodological pillars]
 direction LR
 A[Semantic and trustworthy representation] --> B[Human-machine collective intelligence]
 B --> C[Structured and neuro-symbolic reasoning]
 C --> D[Reliable and correctable AI]
 end
 E[Cross-cutting evaluation and assurance: evidence, calibration, robustness, reproducibility]
 A --- E
 B --- E
 C --- E
 D --- E
 D -. justified correction .-> A
 classDef t fill:#e0f1f1,stroke:#167d80,color:#143747;
 class A,B,C,D t;
 classDef a fill:#fff0ce,stroke:#b88e3d,color:#4b380d;
 class E a;
```

| Pillar | Core scientific question |
|---|---|
| **Representation** | How can concepts, relationships, and uncertainty remain computationally explicit? |
| **Collective intelligence** | When should an automated system seek expertise, and how can a correction become reusable knowledge? |
| **Neuro-symbolic reasoning** | How should explicit structure and uncertainty constrain the conclusions a model can draw? |
| **Correctable AI** | Under what conditions does newly observed evidence justify retaining, adapting, deferring or abstaining? |
| **Evaluation and assurance** | What trustworthiness claims are supported, under what assumptions, and with what reproducible evidence? |

### 1. Semantic and trustworthy representation — AI-ready data
<a href="https://github.com/bukharilab/AI-Ready-Data"><img src="https://github.com/bukharilab/AI-Ready-Data/raw/refs/heads/main/banner.svg" alt="AI Ready Data" width="720"></a>

| Project | Research contribution |
|---|---|
| [MiAIRR / AIRR standards](https://github.com/airr-community/airr-standards) | Community standards for immune-repertoire data; [implementation guide](https://docs.airr-community.org/en/stable/miairr/miairr_ncbi_overview.html) |
| [CAIRR](https://github.com/bukharilab/CAIRR) | Standards-compliant ontology-linked data submission; [paper](https://doi.org/10.3389/fimmu.2018.01877) |
| [CEDAR OnDemand](https://github.com/bukharilab/CEDAROnDemand) | Browser-based scientific metadata authoring; [paper](https://doi.org/10.1186/s12859-018-2247-6) |
| [LinkedImm](https://github.com/bukharilab/linkedimm) | Graph-based immunological data integration; [paper](https://doi.org/10.1186/s12859-021-04031-9) |
| [SynTrustBench](https://github.com/bukharilab/SynTrustBench) | Evidence-gated assessment of synthetic clinical data; [preprint](https://doi.org/10.64898/2026.08.05.26359803) · [card](https://huggingface.co/datasets/BukhariLab/SynTrustBench) |

### 2. Human-machine collective intelligence
[goSemantically](https://github.com/bukharilab/gosemantically) studies automated semantic processing, personalized expert recommendation and structured correction. [KG4Bio](https://github.com/bukharilab/KG4BioMedCntnAuthoring) investigates knowledge representation for biomedical content authoring. The medical coding program extends these principles to structured clinical decisions.

### 3. Structured and neuro-symbolic reasoning
<table><tr><td width="50%"><a href="https://github.com/bukharilab/MediLoom"><img src="https://github.com/bukharilab/MediLoom/raw/refs/heads/main/logo.svg" width="260" alt="MediLoom"></a><h3>MediLoom</h3>Automated biomedical knowledge graph construction and enrichment.<p><a href="https://github.com/bukharilab/MediLoom">Repository</a> · <a href="https://arxiv.org/abs/2405.02321">Paper</a> · <a href="https://huggingface.co/spaces/BukhariLab/MediLoom">Demo</a></p></td><td width="50%"><a href="https://github.com/bukharilab/pulmobench"><img src="https://github.com/bukharilab/pulmobench/raw/refs/heads/main/logo.svg" width="260" alt="PulmoBench"></a><h3>PulmoBench</h3>RESPOND subproject evaluating knowledge graph readiness for explainable drug repurposing.<p><a href="https://github.com/bukharilab/pulmobench">Code</a> · <a href="https://huggingface.co/datasets/BukhariLab/PulmoBench">Card</a></p></td></tr><tr><td><h3>TRACE</h3>Biomedical QA evidence selection, citation and abstention.<p><a href="https://github.com/bukharilab/TRACE">Repository</a> · <a href="https://bukharilab.github.io/TRACE/">Project</a> · <a href="https://huggingface.co/datasets/BukhariLab/TRACE">Card</a></p></td><td><h3>Graph-constrained clinical coding</h3>Hierarchy-aware sequential prediction and knowledge-constrained reasoning.<p><a href="https://arxiv.org/abs/2607.11954">Preprint</a> · <a href="https://github.com/bukharilab/ClinicalCodingAI">Flagship program</a></p></td></tr></table>

### 4. Reliable and correctable AI — with cross-cutting evaluation
<table><tr><td width="50%"><a href="https://github.com/bukharilab/FHIRTrustBench"><img src="https://github.com/bukharilab/FHIRTrustBench/raw/refs/heads/main/logo.svg" width="250" alt="FHIRTrustBench"></a><h3>FHIRTrustBench</h3>Interoperability-driven clinical AI readiness and trustworthiness.<p><a href="https://github.com/bukharilab/FHIRTrustBench">Project</a> · <a href="https://doi.org/10.64898/2026.07.08.26357574">Preprint</a> · <a href="https://huggingface.co/datasets/BukhariLab/FHIRTrustBench">Card</a></p></td><td width="50%"><a href="https://github.com/bukharilab/BurnoutSurveillanceAI"><img src="https://github.com/bukharilab/BurnoutSurveillanceAI/raw/refs/heads/main/logo.svg" width="250" alt="BurnoutSignal"></a><h3>BurnoutSignal</h3>Computable clinician burnout surveillance from clinical narratives.<p><a href="https://github.com/bukharilab/BurnoutSurveillanceAI">Code</a> · <a href="https://arxiv.org/abs/2509.04497">Preprint</a> · <a href="https://huggingface.co/spaces/BukhariLab/BurnoutSignal">Project</a></p></td></tr><tr><td><a href="https://github.com/bukharilab/PIcsC"><img src="https://github.com/bukharilab/PIcsC/raw/refs/heads/main/logo.svg" width="250" alt="PIcsC"></a><h3>PIcsC</h3>Fisher-information-based correction for partition-induced covariate shift.<p><a href="https://github.com/bukharilab/PIcsC">Repository</a> · <a href="https://arxiv.org/abs/2607.25441">Preprint</a> · <a href="https://huggingface.co/spaces/BukhariLab/PIcsC">Demo</a></p></td><td><h3>CalTwin</h3>Calibrated, shift-robust medical world models via Fisher-information regularisation.<p><a href="https://arxiv.org/abs/2607.26752">Preprint</a> · <a href="https://github.com/bukharilab/World-Models">Related world-model research</a></p></td></tr></table>

## Explore the evidence
- [Interactive research atlas](https://huggingface.co/spaces/BukhariLab/ResearchAtlas) · [Hugging Face](https://huggingface.co/BukhariLab) · [All repositories](https://github.com/bukharilab?tab=repositories)
- [Publications](https://bukharilab.org/papers/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=JhWJ5PEAAAAJ) · [Research software](https://bukharilab.org/software/)

**Research with accountability.** Our work spans community standards, peer-reviewed research, published preprints and ongoing research prototypes. Prospective clinical validation, cross-site robustness and monitoring remain open challenges. Restricted clinical data are obtained from original authorized providers, not redistributed. This portfolio does not imply clinical approval or deployment.

## Collaborate
**Dr. Syed Ahmad Chan Bukhari** · St. John's University. We welcome collaboration across computer science, biomedical informatics, clinical research and data science. [Meet the team](https://bukharilab.org/team/) · [Contact](https://bukharilab.org/contact/)

---
<div align="center">

**HUMAN + AI &gt; HUMAN**

Intelligent systems that strengthen human understanding, discovery and decision-making.

</div>
