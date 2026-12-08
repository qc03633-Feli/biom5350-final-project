# GSE65194 TNBC and CD274 expression project

**GitHub repository:** <https://github.com/qc03633-Feli/biom5350-final-project>

## Research question

Does TNBC exhibit higher CD274 (PD-L1) gene expression than non-TNBC tumors after accounting for cytolytic activity?

This project analyzes one public GEO dataset, GSE65194 (GPL570), at the patient level. The outcome is CD274 probe 223834_at. The cytolytic activity score is the mean of the patient-level gene-wise z-scores for GZMA probe 205488_at and PRF1 probe 1553681_a_at. This is the project's defined two-gene score; it is not Rooney et al.'s original CYT formula.

The primary analysis compares IHC-defined TNBC with pooled HER2-positive, Luminal A, and Luminal B tumors. Healthy breast and cell-line arrays are excluded. For patients with two technical arrays, processed probe expression is averaged before the patient-level score and models are calculated.

## Project files

- `GSE65194_Initial_Audit.ipynb`: commented, sequential R analysis notebook; creates audit tables, both linear models, HC3 inference, diagnostics, probe and influence sensitivities, and figures.
- `Implementation_Plan.md`: current decisions, rationale, outputs, and limitations.
- `VALIDATION.md`: record of the completed full-precision comparison with the pre-restyling analysis.
- `AGENTS.md`: project-specific coding, analysis, and agent-boundary instructions.
- `AI_Prompt_Chat_History.md`: readable export of the project chat, preserving the research prompts and assistant responses used to develop the analysis.
- `results/`: complete machine-readable audit and analysis exports, validation evidence, and figures.
- `../P00_Final_Project_Data/`: local source-data folder expected by the notebook. Source files are not copied into this project folder.

## Inputs and download instructions

Create the sibling data folder relative to the project directory, then save these four public source files there using the exact filenames shown:

```sh
mkdir -p ../P00_Final_Project_Data
cd ../P00_Final_Project_Data
curl -L 'https://ftp.ncbi.nlm.nih.gov/geo/series/GSE65nnn/GSE65194/matrix/GSE65194_series_matrix.txt.gz' -o GSE65194_series_matrix.txt.gz
curl -L 'https://ftp.ncbi.nlm.nih.gov/geo/series/GSE65nnn/GSE65194/suppl/GSE65194_clinical_data_update.txt.gz' -o GSE65194_clinical_data_update.txt.gz
curl -L 'https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE65194&targ=self&form=text&view=full' -o GSE65194_series_record.txt
curl -L 'https://ftp.ncbi.nlm.nih.gov/geo/platforms/GPLnnn/GPL570/annot/GPL570.annot.gz' -o GPL570.annot.gz
```

These are the GEO processed series matrix, the study's clinical supplement, the GEO series record (including processing notes), and the GPL570 platform annotation. The notebook checks that all four exist before analysis. The matrix is read efficiently in compressed form; GEO footer warnings emitted by `fread` are retained and explained in the notebook.

## Software

Use an R Jupyter kernel. The analysis was run with R 4.5.2 and these attached packages: data.table 1.18.6.1, dplyr 1.2.1, tidyr 1.3.2, tibble 3.3.1, ggplot2 4.0.3, knitr 1.51, and IRdisplay 1.1. Install the notebook packages if needed:

```r
install.packages(c("data.table", "dplyr", "tidyr", "tibble",
                   "ggplot2", "knitr", "IRdisplay"))
```

The notebook also uses base R functions including `lm()`, matrix algebra, and `sessionInfo()`. It does not require Bioconductor packages.

## Reproduce the analysis

From the CoCalc CLI, run every code cell in notebook order:

```sh
"/opt/cocalc/bin/node" "/opt/cocalc/bin2/cocalc-cli.js" project jupyter run \
  --path "$(pwd)/GSE65194_Initial_Audit.ipynb" --all-code
```

Alternatively, open the notebook with the R kernel and choose **Run All**. Run it from the project directory so its relative input path resolves to `../P00_Final_Project_Data`. The final notebook section is `sessionInfo()`.

The main notebook reads only the four documented GEO inputs. It creates `results/` during initial setup before writing any outputs, reconstructs the cohort and results, exports full-precision TSVs, and generates the plots. It does not load historical comparison files. The completed historical consistency check is documented as recorded evidence in [VALIDATION.md](VALIDATION.md); the comparison output is retained in `results/GSE65194_restylized_baseline_comparison.tsv`.

## Current analysis outputs

The rerun produced 130 patient observations (41 TNBC, 89 pooled non-TNBC). The primary models estimate TNBC minus non-TNBC CD274 expression. The HC3 estimate was 0.3174 (95% CI 0.0806 to 0.5542) unadjusted and 0.1464 (95% CI -0.0468 to 0.3396) adjusted for cytolytic activity. The adjusted interval includes zero. These are observational bulk-expression associations.

The main figures are:

- `results/GSE65194_primary_HC3_forest_plot.png`: exactly the two primary TNBC coefficients with their HC3 95% intervals.
- `results/GSE65194_CD274_vs_cytolytic_score.png`: patient observations by group and the existing additive-model fits over the common observed score range. The shared score support is -1.0709 to 2.7557. Lines are parallel because the approved model assumes one common score slope; no group-by-score interaction model is fitted.

Machine-readable outputs include:

- Cohort and audit: `GSE65194_array_manifest.tsv`, `GSE65194_array_manifest_summary.tsv`, `GSE65194_patient_group_counts.tsv`, `GSE65194_replicate_label_audit.tsv`, `GSE65194_patient_alignment_audit.tsv`, `GSE65194_clinical_receptor_audit.tsv`, `GSE65194_clinical_receptor_review_rows.tsv`, `GSE65194_receptor_status_summary.tsv`, `GSE65194_receptor_data_quality_rows.tsv`.
- Analysis data: `GSE65194_patient_analysis_data.tsv`, `GSE65194_patient_target_expression.tsv`, `GSE65194_clinical_metadata.tsv`, `GSE65194_sample_metadata.tsv`.
- Models and sensitivities: `GSE65194_primary_HC3_results.tsv`, `GSE65194_primary_conventional_results.tsv`, `GSE65194_probe_sensitivity_HC3.tsv`, `GSE65194_probe_sensitivity_conventional.tsv`, `GSE65194_influence_sensitivity_HC3.tsv`.
- Diagnostics and probe checks: `GSE65194_diagnostic_summary.tsv`, `GSE65194_patient_model_diagnostics.tsv`, `GSE65194_patient_probe_correlations.tsv`, `GSE65194_array_probe_correlations.tsv`.
- Historical comparison evidence: `GSE65194_restylized_baseline_comparison.tsv`; this records the completed pre-cleanup comparison and is not regenerated by the main notebook.

## Human verification

I personally added and ran two checks in the notebook:

- Recalculated one patient's GZMA/PRF1 composite score from the expression values, cohort means, and sample standard deviations.

- Calculated the TNBC-minus-non-TNBC mean CD274 expression difference and compared it with the unadjusted regression coefficient (approximately 0.317361).

Both comparisons returned `TRUE`  using `all.equal()`  with a tolerance of `1e-12` . I then restarted the kernel and successfully reran the entire notebook. The verification code and actual outputs are preserved in the notebook.

These checks confirm the score calculation and unadjusted contrast calculation and direction; they do not establish probe validity or verify all model assumptions.

## Interpretation and limitations

The adjusted primary CD274 estimate is positive but uncertain, and its HC3 interval includes zero. The alternate CD274 probe (227458_at) produces a materially different adjusted estimate, so conclusions are probe-sensitive. GPL570 annotation confirms probe labels and gene IDs but does not provide probe sequences or transcript coordinates; the biological rationale for choosing 223834_at as primary therefore remains unresolved. The primary probe was not chosen by p-value.

The cytolytic score is a simple two-gene expression summary, not a direct measure of cytotoxic cell abundance or function. The dataset is observational and bulk-tissue based; associations do not establish causality, protein abundance, cellular source, or immune inhibition. Clinical receptor metadata have one missing PR value (TUM123); no ambiguous or discrepant receptor labels were found, and GEO subtype labels were not silently changed. Diagnostics flag influential observations; the approved sensitivity analysis reports their impact while retaining every patient in the primary models.

## Submission record

The submission package contains the final analysis notebook, project instructions, decision log, historical validation record, current result tables and figures, and readable AI prompt/chat history. The confirmed destination is <https://github.com/qc03633-Feli/biom5350-final-project>. The repository was verified as public and cloneable but was empty during packaging; the CoCalc project is not a Git checkout and GitHub write authentication is not available in this runtime, so publication is pending a secure user-completed GitHub login. The source GEO downloads remain outside the repository and are publicly available from the links above. No credentials or downloaded raw/source data are included.
