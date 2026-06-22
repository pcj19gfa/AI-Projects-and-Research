# AI & Deep Learning Research Prototypes

Welcome! This repository contains my end-to-end deep learning research implementations and controlled ablation studies developed in PyTorch and Google Colab environments.

---

##  Project Showcase

### 1. Hybrid CNN-Transformer for Medical Image Informatics
*   **Objective:** Developed an end-to-end medical imaging pipeline for lung nodule detection/classification using CT scans.
*   **Core Architecture:** Hand-engineered a hybrid architecture merging **CNNs** (for localized spatial feature extraction) with **Transformer Self-Attention mechanisms** (for capturing global contextual dependencies).
*   **Engineering Highlights:** Built custom data pipelines using `pylidc` for XML parsing, Hounsfield Unit (HU) windowing, 2.5D slice stacking, and custom training loops in PyTorch.
*   **Evaluation & Explainability:** Evaluated performance via **AUROC, AUPRC, and F1-Score** to handle class imbalances. Implemented **Grad-CAM** and Attention Maps for qualitative model auditing and clinical interpretability.

### 2. Capsule Networks (CapsNet) vs. Vision Transformers (ViT) Ablation Study
*   **Objective:** Conducted a rigorous benchmark analysis between CapsNet (Dynamic Routing) and ViT on image classification tasks.
*   **Methodology & Causal Rigor:** Identified a major confounding variable—a **64.5x parameter gap** between standard baselines. Designed a **parameter-matched ablation study** by scaling down architectures to isolate the true architectural efficiency of spatial hierarchies vs. self-attention.
*   **Key Insight:** Analyzed model convergence profiles and internal representations using Shannon Entropy on attention weights to audit visual sparsity and routing stability.

---

##  Tech Stack & Tools
*   **Frameworks:** PyTorch, Torchvision
*   **Data Science:** Pandas, NumPy, Matplotlib, SciPy
*   **Environments:** Google Colab (Cloud GPU Acceleration), Jupyter Notebook
