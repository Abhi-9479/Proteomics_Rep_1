# Proteomics Replication (Perseus-style downstream): Liver + Plasma (ob/ob vs WT)

This repository reproduces the **downstream Perseus-style analysis** for a published mouse obesity proteomics study using the paper's supplementary Excel (`mmc8.xlsx`).  
It focuses on **liver (Table S3)** and **plasma (Table S5)** comparisons (**ob/ob vs WT**) and adds an integrative step connecting **liver-to-blood concordant candidates**.

## What this repo does

Given the supplementary tables, the workflow:

1. **Loads** Supplementary Tables  
   - Liver: `Table_S3`  
   - Plasma: `Table_S5`

2. **Coverage filtering (paper rules)**  
   - Liver: keep proteins with **≥3/4** values in at least one group  
   - Plasma: keep proteins with **≥4/7** values in at least one group  

3. **Perseus-style imputation (optional / if NAs exist)**  
   Left-shifted Gaussian imputation per sample column:  
   - `width = 0.3`  
   - `downshift = 1.8`  
   If there are **no missing values**, this step is effectively a no-op.

4. **QC visualization**
   - PCA for liver + plasma (after imputation/no-op)

5. **Differential expression (DE) outputs**
   - Volcano plots + threshold lines (|log2FC| ≥ 1 and p ≤ 0.05 lines)
   - Volcano plots with **top 6 labeled genes**
   - DE tables exported (full + FDR < 0.05)

6. **Pathway enrichment (fgsea)**
   - **KEGG (Legacy + Medicus)** via `msigdbr`  
   - **GO:CC** via `msigdbr`  
   - Ranked by gene-level median log2FC  
   - Dotplots for enriched pathways

7. **Liver ↔ Plasma integration**
   - Intersects shared genes/proteins across liver + plasma
   - Identifies **concordantly regulated** candidates (FDR < 0.05 in both + same sign)
   - Scatter plot with concordant labels
   - Bar plot of top concordant candidates (bar = plasma log2FC) + extracellular flag

## Repository structure

```
.
├── perseus_inputs/
├── results/
│   ├── figures/
│   └── tables/
├── Prot_Rep.Rmd
├── Prot_Rep.html
└── README.md
```

Outputs are written to:

- `results/figures/`
- `results/tables/`

## Requirements

### R packages
- `readxl`, `dplyr`, `tidyr`, `stringr`, `ggplot2`, `readr`
- `fgsea`, `msigdbr`, `ggrepel`

Install core packages:

```r
install.packages(c(
  "readxl","dplyr","tidyr","stringr","ggplot2","readr",
  "fgsea","msigdbr","ggrepel"
))
```

## How to run

Open `Prot_Rep.Rmd` in RStudio and **Knit** to HTML, or run chunks interactively.

## Citation / credit

This repo is a **methods replication** of the paper's downstream analysis using the published supplementary tables.
