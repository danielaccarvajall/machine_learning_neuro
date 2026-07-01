# Data

## Data availability statement

The gene-expression (RNA-seq and microarray) and clinical outcome data used in this project are
access-restricted and are **not** redistributed in this repository. The analysis covers a
neuroblastoma cohort of 498 patients with four clinical endpoints (death, high-risk status,
progression, and INSS stage). Anyone with access to equivalent expression + clinical data can
reproduce the workflow using the notebook in `../analysis/`.

## Expected inputs

Place your input files in this folder (kept untracked by git). The notebook expects, per
platform, a log2 gene-expression matrix and a clinical/patient factor table:

| File (example)             | Description                                                        |
|----------------------------|-------------------------------------------------------------------|
| RNA-seq expression matrix  | Log2 expression, genes x samples (transposed in-notebook)         |
| Microarray expression matrix | Log2 expression, probes x samples; probes collapsed to gene level |
| Clinical / patient factors | Sample IDs plus outcome columns (death, risk, progression, INSS stage), age, sex |

Sample identifiers are aligned to the clinical table by their first five characters, as done in
the notebook. Update the file names and paths in the first "load data" cells to match your local
copies.

## Note

The input data is access-restricted and is not included in this repository
