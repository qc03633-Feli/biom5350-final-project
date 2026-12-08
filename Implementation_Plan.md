# GSE65194 Final Project Implementation Plan

**Status:** Analysis and final cleanup complete. The analysis files and required AI prompt/chat history are packaged locally for the confirmed public GitHub destination. The public repository was empty when checked; GitHub write authentication is not available in the current CoCalc runtime, so the push remains pending a secure user-completed login.

## Research question and scope

Does TNBC exhibit higher CD274 (PD-L1) gene expression than non-TNBC tumors after accounting for cytolytic activity?

Use the single public GEO dataset GSE65194 (GPL570). Compare IHC-defined TNBC against pooled HER2-positive, Luminal A, and Luminal B patient tumors. Exclude healthy breast tissue and cell-line samples. The independent analysis unit is the patient.

## Decision log

| Status | Decision | Rationale | Raised by |
|---|---|---|---|
| Approved | Use GSE65194 as the single dataset. | The TA recommended keeping the project scope manageable. | Human |
| Approved | Compare TNBC with pooled HER2-positive, Luminal A, and Luminal B tumors; exclude healthy tissue and cell lines. | Matches the research question and was confirmed by the researcher. | Human |
| Approved | Use each patient as one observation; average the two processed expression arrays for each patient with technical replicates. | Prevents arrays from the same patient being treated as independent; replicate labels were verified. | Human requested resolution; Agent audited; Human approved |
| Approved | Use CD274 as the outcome, primary probe 223834_at, with 227458_at as an alternate-probe sensitivity. | Fixes one operational outcome while explicitly evaluating the platform's second annotated probe. | Human |
| Unresolved | Biological/technical reason to prefer CD274 223834_at over 227458_at. | Available GPL570 annotation does not include probe sequence or transcript coordinates; the two probes correlate only moderately and yield materially different model estimates. Retain the agreed primary probe and report sensitivity; do not choose by p-value. | Agent identified from annotation and sensitivity evidence; Human has not resolved |
| Approved | Define cytolytic activity as the mean of patient-level z-scores for GZMA 205488_at and PRF1 1553681_a_at. | Equal weighting of the two selected genes gives a simple, interpretable score. This is not Rooney et al.'s original CYT formula. | Human |
| Approved | Fit an unadjusted model and a model adjusted for the cytolytic score; keep the same patient cohort in both. | Directly answers the approved question with and without adjustment. | Human |
| Approved | Use OLS point estimates and HC3 heteroskedasticity-robust standard errors, t-based 95% CIs, and p-values as primary inference. | Preserves the linear-model coefficient while using robust uncertainty estimates in light of residual diagnostics. | Agent proposed; Human approved |
| Approved | Present one forest plot with exactly the two primary TNBC coefficients and HC3 95% intervals. | Directly compares the requested estimates and their uncertainty. | Human |
| Approved | Run probe sensitivity and one-at-a-time omission sensitivity for the four largest adjusted-model Cook's distances; retain all patients in primary models. | Reports dependence on probe choice and influential observations without automatic cohort changes. | Agent proposed; Human approved |
| Approved | Treat results as observational bulk-expression associations, not causal effects or evidence of protein amount, cell type, or functional immune inhibition. | These measurements and study design do not identify those claims. | Agent recommendation; Human's question is associational |
| Approved | Remove the pre-restyling notebook archive, historical baseline RDS, and comparison script after recording the completed comparison evidence. | None is required by the main analysis; the full-precision historical comparison remains in its TSV record. This removes the ability to rerun that historical comparison from its original RDS. | Human |

No additional models, interactions, or exclusions were introduced during final cleanup. The score plot displays both groups across their common observed score range; its fitted lines are parallel because the additive adjusted model assumes one shared cytolytic-score slope.

## Current analysis and outputs

The executable R notebook is [GSE65194_Initial_Audit.ipynb](GSE65194_Initial_Audit.ipynb). It runs from the public GEO inputs in the sibling `../P00_Final_Project_Data/` directory. It does not require the historical baseline RDS. The notebook finishes with `sessionInfo()`.

| Audit or result | Current output |
|---|---|
| Processed expression | 54,673 probe sets × 178 arrays; 0 missing values; min -1.2227, median 3.2371, max 19.9991. GEO processing notes report GC-RMA and batch correction; values are treated as processed log-scale expression without another normalization. |
| Array cohort | 153 tumor arrays: 55 TNBC and 98 non-TNBC; 11 healthy and 14 cell-line arrays excluded. |
| Patient cohort | 130 patients: 41 TNBC and 89 non-TNBC (30 HER2, 29 Luminal A, 30 Luminal B). |
| Replicates | 23 patients have paired arrays (14 TNBC, 9 HER2); expression was averaged per probe before downstream analysis. The remaining 107 patients have one array. |
| Clinical receptor review | GEO sample GSM records linked to patient IDs. ER and HER2 are complete; one PR value is missing (GSM1589121/TUM123, Luminal B). No ambiguous or discrepant receptor values were found; original group labels remain unchanged. |
| Probe coverage | CD274 223834_at and 227458_at, GZMA 205488_at, PRF1 1553681_a_at and 214617_at are present in GPL570 annotation and matrix. At patient level (n=130), CD274 paired-probe Pearson r=0.6292 and PRF1 r=0.7926. |
| Cytolytic score | Mean of patient-level z-scores for GZMA 205488_at and PRF1 1553681_a_at; not the original Rooney CYT formula. The shared observed score range is -1.0709 to 2.7557. |
| Unadjusted primary model | TNBC-minus-non-TNBC estimate 0.3174; HC3 SE 0.1197; 95% CI 0.0806 to 0.5542; p=0.0090; n=130. |
| Score-adjusted primary model | Estimate 0.1464; HC3 SE 0.0976; 95% CI -0.0468 to 0.3396; p=0.1362; n=130. The interval includes zero. |
| Conventional supporting intervals | Unadjusted 95% CI 0.1304 to 0.5043 (p=0.0010); adjusted -0.0165 to 0.3093 (p=0.0777). |
| Probe sensitivity | Alternate CD274 227458_at adjusted estimate 0.9640 (HC3 CI 0.3155 to 1.6124; p=0.0039). Alternate PRF1 214617_at in score: estimate 0.1351 (CI -0.0642 to 0.3343; p=0.1823). Probe sensitivity matters, especially for CD274. |
| Influence sensitivity | Omitting TUM004, TUM057, TUM126, or TUM005 individually gives adjusted estimates 0.1143, 0.1858, 0.1149, and 0.1644 respectively. Full-sample primary fits retain all 130 patients. |
| Diagnostics | Heuristic screens flag large studentized residuals, leverage, and Cook's distances. These are review aids; HC3 does not fix influence or misspecification. Complete per-patient diagnostic rows are exported. |
| Figures | `results/GSE65194_primary_HC3_forest_plot.png` contains the two primary coefficients and HC3 95% CIs. `results/GSE65194_CD274_vs_cytolytic_score.png` shows patient observations and additive fitted lines only over common score support. |
| Full precision and reproducibility | Complete audit/model/diagnostic tables are exported as TSVs in `results/`; only notebook display copies are rounded. The completed historical comparison record reports 12 of 12 checks passing at tolerance 1e-12. |

### Warning interpretation

The sequential notebook run completes without cell errors. `fread` emits two expected warnings because the GEO matrix and GPL annotation include single-line footer markers (`!series_matrix_table_end` and `!platform_table_end`), which are discarded after import. The clinical audit also reports duplicate `Histological type` field names and repairs them with suffixes; both source fields remain available. Warnings are not globally suppressed.

### Human verification

On 12.8, I personally added and ran two verification checks in the analysis notebook:

- **Cytolytic score:** I independently recalculated one patient's GZMA and PRF1 z-scores and their average. The result matched the pipeline score within a numerical tolerance of 1e-12.
- **Unadjusted regression coefficient:** I calculated mean CD274 expression in each group and subtracted the non-TNBC mean from the TNBC mean. The difference matched the unadjusted TNBC coefficient, approximately 0.317361, within a numerical tolerance of 1e-12.

Both comparisons returned TRUE. I then restarted the kernel and reran the entire notebook successfully. The verification code and actual outputs are saved in the notebook.

These checks verify the score calculation and the unadjusted contrast calculation and direction; they do not establish probe validity or confirm all model assumptions.

## Reproduction workflow

1. Download the four documented public GEO inputs to `../P00_Final_Project_Data/` (exact filenames and URLs are in [README.md](README.md)).
2. Open [GSE65194_Initial_Audit.ipynb](GSE65194_Initial_Audit.ipynb) with an R kernel and run all code cells in order, or use the CoCalc command in the README.
3. Review the HTML tables, diagnostic plots, forest plot, score plot, and full-precision TSV outputs in `results/`.
4. Review the historical comparison as recorded evidence in `results/GSE65194_restylized_baseline_comparison.tsv` and [VALIDATION.md](VALIDATION.md). The historical runner and baseline RDS were removed after this comparison was completed; the comparison is not rerunnable from this project copy.

The separate [VALIDATION.md](VALIDATION.md) documents that comparison and its stable identifiers/tolerance.

## Remaining limitations and submission tasks

- The biological justification for choosing CD274 223834_at over 227458_at remains unresolved; sensitivity is reported transparently.
- One PR status is missing. GEO subtype labels were not altered.
- Bulk gene expression is not a direct immune-cell count or functional checkpoint measurement. The models are observational and do not establish causality.
- The adjusted model assumes a common score slope across TNBC and non-TNBC; the score plot makes that assumption visible. No interaction model was added.
- The confirmed destination is [qc03633-Feli/biom5350-final-project](https://github.com/qc03633-Feli/biom5350-final-project). The readable chat export is `AI_Prompt_Chat_History.md`. The repository was public and cloneable but empty at final packaging time; the CoCalc working directory was not a Git checkout, and GitHub authentication was not available in the runtime. The submission was assembled in a clean clone and reviewed locally; a push requires the user to complete GitHub authentication securely.
