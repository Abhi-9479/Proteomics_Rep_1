Here’s a complete, GitHub-ready **README.md** you can paste as-is (edit the repo name + paths if needed).

```md
# Proteomics Replication (Perseus-style downstream): Liver + Plasma (ob/ob vs WT)

This repository reproduces the **downstream Perseus-style analysis** for a published mouse obesity proteomics study using the paper’s supplementary Excel (`mmc8.xlsx`).  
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
   
   ✅ Note: DE and FDR here use the **paper-reported t-test/q-value columns** in S3/S5 (i.e., this is an “exact downstream replication” of reported stats).  
   If raw per-sample intensities are available elsewhere, DE could be re-run independently.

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

---

## Repository structure

```

.
├── report/
│   └── replication_report.Rmd
├── results/
│   ├── figures/
│   └── tables/
├── mmc8.xlsx                      # input (not recommended to commit if large/restricted)
├── README.md

````

Outputs are written to:

- `results/figures/`
- `results/tables/`

---

## Requirements

### R packages
- `readxl`, `dplyr`, `tidyr`, `stringr`, `ggplot2`, `readr`
- `fgsea`, `msigdbr`, `ggrepel`

Optional (for reproducibility):
- `renv`

Install core packages:

```r
install.packages(c(
  "readxl","dplyr","tidyr","stringr","ggplot2","readr",
  "fgsea","msigdbr","ggrepel"
))
````

---

## Input data

This workflow expects the paper supplement Excel:

* `mmc8.xlsx`

  * `Table_S3` (liver)
  * `Table_S5` (plasma)

It also expects sample columns to exist (for PCA/filtering):

* Liver: `TPA_WT1..4`, `TPA_ob1..4`
* Plasma: `WT1..7`, `Ob1..7`

If your sheet uses different names, update them in the RMD params or code block.

---

## How to run

### Option A: Knit the RMarkdown report (recommended)

From RStudio: open `report/replication_report.Rmd` and **Knit** to HTML.

Or via command line:

```r
rmarkdown::render(
  "report/replication_report.Rmd",
  params = list(
    xlsx = "path/to/mmc8.xlsx",
    out_dir = "."
  )
)
```

### Option B: Run interactively

You can run code chunks in the RMD one-by-one to inspect intermediate objects, debug paths, etc.

---

## Key outputs

### Figures (`results/figures/`)

* `PCA_liver.png`, `PCA_plasma.png`
* `Volcano_liver_*`, `Volcano_plasma_*` (thresholds + labeled top 6)
* `Enrichment_dotplot_Liver_KEGG_*.png`
* `Enrichment_dotplot_Liver_GOCC.png`
* `Enrichment_dotplot_Plasma_KEGG_*.png`
* `Scatter_Liver_vs_Plasma_log2FC_concordant_labeled.png`
* `Top_candidates_plasma_log2FC.png`

### Tables (`results/tables/`)

* `Liver_S3_DE_full.csv`, `Liver_S3_DE_FDR0.05.csv`
* `Plasma_S5_DE_full.csv`, `Plasma_S5_DE_FDR0.05.csv`
* `Enrichment_*_fgsea.csv`
* `Liver_Plasma_overlap_genelevel.csv`
* `Concordant_genes_FDR0.05_both.csv`

---

## Interpretation notes (high level)

* **Liver:** enrichment supports obesity-driven shifts in **peroxisome/microbody** and **lipid-handling/metabolic** programs, alongside ECM remodeling signals.
* **Plasma:** enrichment highlights **immune/complement/coagulation** type pathways consistent with systemic inflammatory changes.
* **Integration:** only a **small subset** of shared genes are concordant (same direction + significant in both), but these are valuable candidates for “liver-to-blood” crosstalk/marker hypotheses.

---

## Common issues / fixes

### 1) “Cannot open file for writing” (restricted filesystem)

This usually means you don’t have write permission to the path (or the directory doesn’t exist).

Fix: set `out_dir` to a writable folder, e.g.:

```r
params$out_dir <- getwd()
```

### 2) `separate_rows()` not found

Load `tidyr`:

```r
library(tidyr)
```

### 3) msigdbr subcollection error

Newer msigdbr uses:

* `CP:KEGG_LEGACY`
* `CP:KEGG_MEDICUS`

If `CP:KEGG` fails, switch to the legacy/medicus subcollections.

---

## Reproducibility

For a fully pinned environment:

```r
install.packages("renv")
renv::init()
renv::snapshot()
```

Then collaborators can restore with:

```r
renv::restore()
```

---

## Citation / credit

This repo is a **methods replication** of the paper’s downstream analysis using the published supplementary tables.
If you use this workflow, please cite the original study and acknowledge the authors’ dataset and statistical outputs.

---

## Contact

**Abhyuday Singh Parihar**
(Feel free to add email/LinkedIn here)

```

If you tell me your **repo name** and whether you’re publishing `mmc8.xlsx` (often you shouldn’t), I can tailor the README to include a “Data availability” section + cleaner run commands.
::contentReference[oaicite:0]{index=0}
```
