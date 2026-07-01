# Neuroblastoma ML — Transcriptomic Platform Comparison for Clinical Outcome Prediction

A machine-learning comparison of **RNA-seq** and **microarray** gene-expression data for
predicting clinical outcomes in **neuroblastoma**, a heterogeneous pediatric cancer. Across a
cohort of **498 patients**, the project benchmarks three classifiers on four clinical endpoints
and asks a practical question: *does the choice of transcriptomic platform, or the choice of
clinical endpoint, matter more for prediction?*

> **Data availability:** The gene-expression and clinical data are access-restricted and are
> **not** included in this repository. See [`data/README.md`](data/README.md) for the files the
> pipeline expects and how to reproduce the analysis with equivalent data.

---

## Contents

- [Background](#background)
- [Objective](#objective)
- [Repository structure](#repository-structure)
- [Methods](#methods)
- [Key results](#key-results)
- [Reproducing the analysis](#reproducing-the-analysis)
- [Dependencies](#dependencies)
- [References](#references)
- [License](#license)

---

## Background

Neuroblastoma shows wide biological and clinical variability, so better tools for **risk
stratification** are clinically valuable. Both microarrays and RNA-seq measure gene expression
genome-wide, and supervised machine learning can turn those measurements into predictions of
patient outcome while surfacing candidate biomarker genes. This project treats the two
platforms as competing inputs and compares how well models trained on each predict the same
outcomes.

## Objective

Compare RNA-seq and microarray gene-expression data for predicting four clinical endpoints in
neuroblastoma — **death**, **high-risk status**, **progression** (binary), and **INSS stage**
(multi-class) — using a common machine-learning pipeline, and identify the genes that drive
each prediction.

---

## Repository structure

```
neuroblastoma-ml/
├── README.md
├── LICENSE                                  # MIT license
├── CITATION.cff                             # How to cite this work
├── requirements.txt                         # Python dependencies
├── .gitignore                               # Keeps data and generated artifacts out of git
├── analysis/
│   └── neuroblastoma_ml_analysis.ipynb      # Full pipeline: preprocessing -> models -> interpretability
├── data/
│   └── README.md                            # Expected data layout (no raw data committed)
└── results/
    └── model_comparison.png                 # RNA-seq vs microarray summary figure
```

---

## Methods

The full, runnable pipeline lives in
[`analysis/neuroblastoma_ml_analysis.ipynb`](analysis/neuroblastoma_ml_analysis.ipynb).

**1. Preprocessing.** Log2 expression matrices for each platform are transposed to a
samples-by-genes layout and aligned to the clinical table by sample ID. Microarray probes
without gene symbols are dropped, and multiple probes mapping to the same gene are collapsed by
averaging (22,708 probes → 7,649 gene-level features).

**2. Train/test split.** The labeled cohort is split 80/20 (train/test) for model development
and held-out evaluation.

**3. Quality control.** Missing-value checks and PCA are used to screen for batch effects and
outliers. One outlier (sample NB405) is removed from both platforms for a consistent
comparison. Low-variance genes are then filtered out (RNA-seq: 23,146 → 17,251 features;
microarray unchanged), and features are standardized.

**4. Feature selection.** LASSO (L1-regularized logistic regression) ranks genes by absolute
coefficient magnitude; the top predictors are retained per endpoint. Age and sex are added as
covariates (sex encoded 0 = female, 1 = male), giving **52 features** for modeling.

**5. Modeling.** Three classifiers are trained and compared: **LASSO logistic regression**,
**Random Forest**, and **SVM**. Performance is evaluated on the held-out test set using
**Macro-F1** as the primary metric to account for class imbalance, with stratified
cross-validation, ROC-AUC, and learning curves as supporting diagnostics.

**6. Interpretability.** **Permutation importance** and **SHAP** identify and rank the genes
driving each model, and protein–protein interaction (PPI) context is drawn from STRING.

---

## Key results

RNA-seq generally matched or outperformed microarray, but the **clinical endpoint mattered more
than the platform** — high-risk status was highly predictable, while raw INSS stage was the
hardest task (and improved substantially after regrouping five stages into three).

![RNA-seq vs microarray Macro-F1 by endpoint](results/model_comparison.png)

Best-performing model per endpoint (held-out test set):

| Endpoint          | Best model | Platform   | Macro-F1 | ROC-AUC |
|-------------------|------------|------------|----------|---------|
| High Risk         | LASSO      | RNA-seq    | 0.91     | 0.96    |
| Death             | LASSO      | RNA-seq    | 0.77     | 0.89    |
| Progression       | LASSO      | Microarray | 0.74     | 0.77    |
| Stage (3 classes) | SVM        | RNA-seq    | 0.70     | 0.87–0.94 |
| Stage (5 classes) | Random Forest | RNA-seq | 0.49     | —       |

Highlights:

- **High-risk prediction was the strongest result** (Macro-F1 0.91, AUC 0.96), suggesting the
  high-risk phenotype is largely linearly separable in expression space.
- **LASSO logistic regression was the most consistent** across binary endpoints; **SVM** did
  best on the harder multi-class stage task, while **Random Forest** was more prone to
  overfitting on the small pediatric cohort.
- **Candidate genes** recurring as top predictors included *ETV4* (death), *MYCL* / *MYCNOS*
  and *TTLL5* (high-risk), and *CILP2* / *RIPK1* (progression) — several with prior links to
  tumor progression and MYCN-driven neuroblastoma biology.
- Stable, converging learning curves indicate the models captured real signal rather than
  memorizing the training set.

---

## Reproducing the analysis

You will need your own neuroblastoma expression + clinical data laid out as described in
[`data/README.md`](data/README.md). Then:

1. Create an environment and install dependencies: `pip install -r requirements.txt`
2. Place the input files where the notebook expects them (see `data/README.md`).
3. Open `analysis/neuroblastoma_ml_analysis.ipynb` and run **Restart & Run All**.

> The notebook is committed **without cell outputs** to keep it lightweight and render cleanly
> on GitHub. Running it end-to-end regenerates all figures and tables.

## Dependencies

Python 3.10+ with the packages in [`requirements.txt`](requirements.txt): numpy, pandas,
scikit-learn, matplotlib, seaborn, scipy, umap-learn, shap, and gseapy.

---

## References

Key references behind the analysis choices:

- Zhang, W. et al. (2015). *Comparison of RNA-seq and microarray-based models for clinical
  endpoint prediction.* Genome Biology, 16, 133. https://doi.org/10.1186/s13059-015-0694-1
- Kim, W.J. et al. (2024). *Comparison of RNA-Seq and microarray in the prediction of protein
  expression and survival prediction.* Frontiers in Genetics, 15, 1342021.
- Statnikov, A., Wang, L. & Aliferis, C.F. (2008). *A comprehensive comparison of random forests
  and support vector machines for microarray-based cancer classification.* BMC Bioinformatics, 9.
- Jahangiri, L. (2024). *Predicting Neuroblastoma Patient Risk Groups, Outcomes, and Treatment
  Response Using Machine Learning Methods: A Review.* Medical Sciences, 12, 5.
- Szklarczyk, D. et al. (2023). *The STRING database in 2023.* Nucleic Acids Research, 51, D638.

---

## License

Released under the [MIT License](LICENSE). See the license file for details. Note that the
license covers the code in this repository only — not any third-party databases, external
tools, or restricted patient data, which are governed by their own terms.
