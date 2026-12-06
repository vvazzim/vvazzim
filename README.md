<div align="center">

```text
  ██╗   ██╗██╗   ██╗ █████╗ ███████╗███████╗██╗███╗   ███╗
  ██║   ██║██║   ██║██╔══██╗╚══███╔╝╚══███╔╝██║████╗ ████║
  ██║   ██║██║   ██║███████║  ███╔╝   ███╔╝ ██║██╔████╔██║
  ╚██╗ ██╔╝╚██╗ ██╔╝██╔══██║ ███╔╝   ███╔╝  ██║██║╚██╔╝██║
   ╚████╔╝  ╚████╔╝ ██║  ██║███████╗███████╗██║██║ ╚═╝ ██║
    ╚═══╝    ╚═══╝  ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝╚═╝     ╚═╝
```

### **AI & COMPUTER VISION ENGINEER | DEEP LEARNING R&D & APPLIED SYSTEMS**
*Computer Vision Research • Cyber AI & Automation • Distributed MLOps • Applied SaaS*

[![M.Sc. Vision](https://img.shields.io/badge/M.Sc._Research-Université_Paris_Cité-bb9af7?style=flat-square&logo=academia&labelColor=0d1117)](https://u-paris.fr) [![ANSSI 96%](https://img.shields.io/badge/ANSSI_SecNumacadémie-96%25_Verified-9ece6a?style=flat-square&logo=gnu-privacy-guard&labelColor=0d1117)](https://secnumacademie.gouv.fr) [![Azure](https://img.shields.io/badge/Azure-AZ--400_%7C_AZ--900-0078D4?style=flat-square&logo=microsoftazure&labelColor=0d1117)](https://learn.microsoft.com) [![Portfolio](https://img.shields.io/badge/Portfolio-chikhiwassim.netlify.app-00d8ff?style=flat-square&labelColor=0d1117)](https://chikhiwassim.netlify.app)

<p align="center">
  <a href="https://chikhiwassim.netlify.app">Portfolio</a> •
  <a href="https://www.linkedin.com/in/wassim-chikhi-21477619a">LinkedIn</a> •
  <a href="https://orcid.org/0009-0009-8513-6962">ORCID</a>
</p>

---

</div>

## Profile Overview

AI & Computer Vision Engineer holding an **M.Sc. Research in Computer Vision & Machine Intelligence (Université Paris Cité)**.
Experienced in building production security automation pipelines and AI detection tooling, with certified grounding in **Cybersecurity (ANSSI SecNumacadémie, 96%)** and **Cloud/DevOps (Azure AZ-400, AZ-900, Docker, CI/CD)**.

My engineering focus centers on deterministic, verifiable systems: reproducible deep learning, event-driven pipelines, and privacy-preserving local AI.

---

## Core Engineering Pillars

### 1. Computer Vision & Biomedical R&D
- **Computational Histopathology (WSI):** Gigapixel patch extraction at 20x magnification (0.50 µm/pixel), automated tissue segmentation, and Spatial Patch Paths Representation (SPPR / STR-RW) on the Camelyon benchmark achieving **AUC = 0.87**.
- **Colorectal Cancer Classification:** Deep embeddings extraction on **100,000 H&E patches** (`NCT-CRC-HE-100K`) across 9 tissue phenotypes using PyTorch ResNet50 with stratified anti-leakage splitting.
- **Cellular Instance Tracking:** Dense instance segmentation via **Cellpose** coupled with **TrackPy** for sub-pixel centroid trajectory tracking on HeLa cancer cells (`DIC-C2DH-HeLa`).
- **Multimodal Alignment & Distillation:** Contrastive fine-tuning of **CLIP (ViT-B/32)** on medical ROCO datasets (CIFAR-10 **Acc@1 = 89.16%, Acc@5 = 99.08%**) and ResNet50 -> ResNet18 distillation (**93.12%** student accuracy vs **92.97%** teacher).
- **Stack:** PyTorch, OpenSlide, Torchvision, Cellpose, TrackPy, OpenCV, Albumentations, Scikit-learn.

### 2. Cyber AI, Threat Intelligence & Automation
- **Security Automation Scale:** Modular Python phishing analysis engine (3E architecture: Extract / Extend / Enrich across 10 modules), **213 automated pytest tests (88% coverage)**, automating 70% of triage workflows.
- **Local LLM Threat Triage:** Fine-tuned **Qwen2.5-3B via QLoRA 4-bit (NF4)** with post-hoc explainability for zero-egress incident classification.
- **Visual Brand Spoofing & Anti-Quishing:** Dual-stage detection combining **PyZbar** QR decoding with a **DINOv2 Siamese network** and Unicode homoglyph normalization.
- **Enterprise IAM Governance:** Algorithmic Identity Governance (**IGA Role Mining**) discovering candidate Business Roles (PMR/GM) and detecting Segregation of Duties (**SoD**) conflicts.
- **Stack:** Python 3.12, QLoRA, DINOv2, PyZbar, FastAPI, pytest, Streamlit, Docker.

### 3. Distributed Data Engineering & Production MLOps
- **Event Streaming & NLP Verification:** **Apache Kafka**, FastAPI microservices, and fine-tuned **DeBERTa-v3** achieving **F1 = 0.89** on FEVER/NLI benchmarks.
- **Cloud-Native Orchestration:** Kubernetes deployments with dedicated ServiceAccounts, strict **RBAC**, and PostgreSQL 15 / pgvector persistence.
- **Stack:** Apache Kafka, Kubernetes, Docker, PostgreSQL 15, DeBERTa-v3, FastAPI, GitHub Actions.

### 4. Applied Web & Real-Time Systems
- **MAPARIS:** Real-time public safety and hazard-monitoring map for Paris with WebSocket updates (`Socket.io`), `Fastify`, `React`, and smart detour routing.
- **Product SaaS:** `FRMediCall`, `BABELSTORE`, `cozyspace-dz`, `DZPIECE`, `MACDI`.
- **Stack:** TypeScript, React, Fastify, Astro, Leaflet, Socket.io, Tailwind CSS.

---

## Featured Repositories

| System / Repository | Domain | Highlights | Stack |
| :--- | :--- | :--- | :--- |
| **[`iam-role-mining`](https://github.com/vvazzim/iam-role-mining)** | Identity Governance (IGA) & SoD | Automated PMR/GM discovery, pytest suite, CI | Python, Pandas, Streamlit, OpenPyXL |
| **[`MAPARIS`](https://github.com/vvazzim/MAPARIS)** | Real-Time Geo & Safe Routing | Fastify + Socket.io live alerts, CI, tests | TypeScript, React, Fastify, Leaflet |
| **[`fake-news-platform`](https://github.com/vvazzim/fake-news-platform)** | Distributed MLOps & NLP | Microservices, K8s RBAC, DeBERTa-v3 (F1 0.89) | Python, Kafka, K8s, FastAPI, React |
| **[`TER_Histopathology_Classification`](https://github.com/vvazzim/TER_Histopathology_Classification)** | Biomedical Computer Vision | WSI tiling & MIL classification (AUC 0.87) | PyTorch, ViT, OpenSlide |
| **[`Portfolio`](https://github.com/vvazzim/Portfolio)** | Interactive Showcase | Live engineering portfolio & publications | Next.js, Tailwind CSS, Framer Motion |

---

<div align="center">

<sub>Deterministic systems • Automated testing • Reproducible research</sub>

</div>
