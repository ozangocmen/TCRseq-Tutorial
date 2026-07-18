
# 🧬 Multi-Modal scRNA-seq & TCR Integration Tutorial

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![scverse](https://img.shields.io/badge/scverse-ecosystem-orange.svg)](https://scverse.org/)
[![TRUST4](https://img.shields.io/badge/TRUST4-de%20novo%20assembly-green.svg)](https://github.com/liulab-dfci/TRUST4)

*A comprehensive bioinformatics workshop tutorial on rescuing "lost" TCR/BCR clonotypes from standard scRNA-seq data and integrating them with gene expression profiles.*

---

## 📖 About This Tutorial

Standard single-cell RNA sequencing (scRNA-seq) pipelines (like 10x Cell Ranger) provide rich gene expression (GEX) data but often discard somatically recombined V(D)J reads because they fail to map to the reference genome. 

This tutorial demonstrates how to use **TRUST4** to *de novo* assemble these discarded reads directly from standard scRNA-seq FASTQ files—requiring no extra experimental cost or dedicated V(D)J libraries. We then use **Scirpy** and **MuData** to seamlessly integrate these rescued TCR clonotypes back into the GEX data, creating a powerful multi-modal dataset.

### 🎯 Learning Objectives
* Download and convert public sequencing data using **SRA Toolkit**.
* Perform *de novo* assembly of immune repertoires using **TRUST4**.
* Harmonize barcode indexing between 10x Genomics and TRUST4 outputs.
* Build a multi-modal (`MuData`) object linking GEX and AIRR data.
* Analyze clonal expansion and visualize the immune repertoire.
* Identify transcriptionally distinct, antigen-reactive T cell clones (e.g., FOXP3+ Tregs).

---

## 🧫 Dataset (GSE164146)

We utilize public data from a study on Non-Small Cell Lung Cancer (NSCLC):
> **Integrative single-cell RNA and T-cell receptor analyses reveal transcriptional features of antigen-reactive tumor-infiltrating regulatory T cells in patients with lung cancer** *(Kim et al.)*

* **Patient Sample:** SRR13342054 (Tumor tissue)
* **Target Cells:** Tumor-infiltrating lymphocytes (TILs), specifically investigating expanded Regulatory T cells (Tregs).

---

## ⚙️ Pipeline Overview

1. **Data Retrieval:** `prefetch` and `fasterq-dump` (SRA Toolkit).
2. **Repertoire Assembly:** Run `TRUST4` on the raw FASTQ files.
3. **GEX Processing:** Load 10x `filtered_feature_bc_matrix` into `AnnData` via `Scanpy`.
4. **TCR Processing:** Load TRUST4 `barcode_report.tsv` into `AnnData` via `Scirpy`.
5. **Data Harmonization:** Fix the barcode suffix mismatch (the `-1` challenge).
6. **Integration:** Combine modalities using `MuData`.
7. **Downstream Analysis:** Chain QC, clonal expansion calculation, and multi-modal querying.

---

## 🚀 Getting Started

### Prerequisites
You can run this tutorial entirely in Google Colab (recommended) or locally. If running locally, you will need a Linux/macOS environment with:
* Python 3.8+
* SRA Toolkit
* Git & Make (for compiling TRUST4)

### Installation
Clone this repository to get started:
```bash
git clone https://github.com/ozangocmen/TCRseq-Tutorial.git
cd TCRseq-Tutorial
```

Install the required Python packages:
```bash
pip install scanpy scirpy mudata anndata matplotlib pandas numpy
```

### Running the Notebook
Simply open `NSCLC_scRNAseq_TCR_assembly_final.ipynb` in Jupyter Notebook or Google Colab and follow the step-by-step instructions.

---

## 💡 Key Highlights

### ⚠️ The Data Harmonization Challenge
A critical step in this tutorial is solving the **"0 Shared Cells"** bug. You will learn why multi-modal integration fails when 10x GEX barcodes (which end in `-1`) do not match TRUST4 nucleotide barcodes, and how to programmatically harmonize them to reveal the "golden dataset" of shared cells.

### 📊 Expected Outputs
By the end of the notebook, you will generate publication-ready visualizations, including:
* **Donut Charts** showing the proportion of clonally expanded vs. singleton T cells.
* **Bar Plots** illustrating TRBV gene usage in tumor-reactive clones.
* **Multi-Modal Queries** linking the expression of immunosuppressive markers (like `FOXP3` and `SYNGR2`) directly to highly expanded clonotypes.

---

## 👥 Authors & Acknowledgements

* **Prepared by:** BMGLab Bioinformatics Workshop Members (02.07.2026 - İzmir)
* **TRUST4:** Developed by the [Shirley Liu Lab](https://github.com/liulab-dfci/TRUST4).
* **Scirpy:** Developed by the [scverse community](https://scirpy.scverse.org/).

---

*For questions, issues, or feedback, please open an issue in this repository.*
