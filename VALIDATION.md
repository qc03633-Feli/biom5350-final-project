# Historical validation record

The primary analysis notebook is reproducible from the four public GEO source files in the sibling `../P00_Final_Project_Data/` directory. It rebuilds the patient cohort, models, diagnostics, sensitivity outputs, and figures without historical validation files. During initial setup it creates `results/` before any output writes.

Before the historical support files were removed, the restyled notebook outputs were compared with the saved pre-restyling baseline. The comparison used stable patient, array, model, and diagnostic-row identifiers and `all.equal(..., tolerance = 1e-12, check.attributes = FALSE)`. **All 12 of 12 recorded comparisons passed.** Checks covered patient membership and order, analysis expression values and cytolytic scores, primary conventional and HC3 results, probe and influence sensitivities, diagnostics, group counts, and the 178-array manifest.

The machine-readable record is retained at `results/GSE65194_restylized_baseline_comparison.tsv`. This is completed historical evidence, not a runnable validation workflow. The historical baseline RDS, comparison script, and pre-restyling notebook archive were removed after this comparison was recorded. The comparison cannot be rerun from this project copy; this does not affect running the main analysis from the documented public inputs.
