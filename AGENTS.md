\#Project Goal

Investigate whether triple-negative breast cancer (TNBC) exhibits higher CD274 (PD-L1) gene expression than non-TNBC tumors after accounting for cytolytic immune activity.

\# Data and Analysis

\- Use the publicly available GEO dataset GSE65194 (GPL570).

\- Include patient breast tumor samples only, comparing TNBC with pooled non-TNBC.

\- Use individual patients as the unit of analysis.

\- Use CD274 as the primary outcome and GZMA and PRF1 to estimate cytolytic activity.

\- Compare unadjusted and adjusted linear regression models.

\- Generate a single forest plot showing the estimated TNBC coefficients and their 95% confidence intervals.

\# Coding Conventions

\- Use R and tidyverse where appropriate.

\- Write clear, readable, and reproducible code.

\- Include meaningful comments explaining the purpose of each analytical step.

\- Use relative file paths.

\- Ensure the notebook can be executed sequentially from start to finish.

\- Include sessionInfo() at the end of the analysis notebook.

\# Project Layout

\- data/raw: Original downloaded data

\- data/processed: Processed analysis data

\- notebooks: Analysis notebooks

\- results: Figures and statistical outputs

\- Implementation_Plan.md: Analysis plan and decision log

\- README.md: Project description and reproduction instructions

\# Agent Boundaries

\- Follow the human-approved implementation plan.

\- Never modify original raw data files.

\- Do not select probes based on statistical significance.

\- Do not exclude samples or introduce new analytical methods without human approval.

\- Document important analytical decisions and their rationale.

\- Present actual outputs after each major analytical stage for human verification.

\- Explain statistical methods and biological interpretations clearly.

\- Do not commit or push changes without human approval.

\- Keep the analysis focused on the primary research question and avoid unnecessary complexity.

