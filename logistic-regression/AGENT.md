# AGENT.md — Working rules for this project

Instructions for any AI agent working in this folder. The plan, and the record of what was executed, is in `IMPLEMENTATION.md`.

## Project
Binary logistic regression for the study **"Prevalence and Factors Associated with Undiagnosed Diabetes Among Adults in Kelantan, Malaysia: A 2023–2025 Cross-Sectional Study"** (secondary data, National Health Screening Initiative, NHSI).

- **Authors:** Dr Ahmad Munir bin Che Husin (24203203), Dr Muhammad Syazwi bin Mohammad Husham (24203197), Dr Nur Syukriyah binti Abd Rasid (24203202), Dr Nadia Fatihah binti Roslan (24203198)
- **Language:** R. **Deliverable:** Quarto report `output/nhsi_undiagnosed_dm.qmd` rendered to HTML.
- **Data:** `nhsi_kelantan.sav` (SPSS), 141,353 rows × 13 columns.

## Ground rules
1. **Plan first, then execute only on the authors' go-ahead.** Do not run the analysis, install software, or render until told.
2. **Never modify `nhsi_kelantan.sav`.** It is patient-level health-screening data. Derived files go in `output/` only.
3. **Ask before** installing anything (Quarto, R packages), deleting files, downloading files, or removing observations.
4. **No silent data deletion.** Implausible values and outliers are flagged and kept; a sensitivity analysis shows the effect of removing them. The only exclusion in the main analysis is the existing SPSS filter (`filter_$ == Selected`), and it is reported in a data-flow table.
5. **Privacy.** Never print, send or commit individual-level records. Report aggregates only. Do not send data, author names or project details to external services (web searches use generic topic terms only).
6. **Report honestly.** If a test fails, an assumption is violated, or something was not verified, say so with the numbers. With n ≈ 139,000, tests such as Hosmer–Lemeshow flag trivial misfit; say that and lean on calibration plots.
7. **No invented references.** Cite only sources that were verified (DOI or URL checked). Nothing goes into `reference/` or `references.bib` unverified.
8. **Do not alter the specified models** (Model 1, Model 2). Any extra model is labelled as a sensitivity or supplementary analysis.

## Required workflow (do not reorder)
Reason → Read → Explore → Assume → Apply → Assess → Present → Publish

## Folder layout
```
Log Regression/
├── AGENT.md
├── IMPLEMENTATION.md
├── nhsi_kelantan.sav          # raw data, never modified
├── output/
│   ├── nhsi_undiagnosed_dm.qmd   # the deliverable
│   ├── nhsi_undiagnosed_dm.html  # rendered output
│   ├── references.bib
│   └── results/                  # exported tables (csv/html) and figures (png)
└── reference/                    # literature notes + .bib source list for the Discussion
```

## Technical conventions
- Read data with `haven::read_sav()`; clean names with `janitor::clean_names()`; convert labelled columns with `haven::as_factor()`.
- Use **tidyverse** for wrangling and plotting, **gtsummary/gt** for tables, **broom** (`tidy`, `glance`, `augment`) for model output, **pROC**, **ResourceSelection**, and **car/lmtest** if they install (otherwise base-R equivalents).
- Style: snake_case, tidyverse style, native pipe `|>`, one operation per line. Set a seed.
- Variables and reference levels:
  - `undiagnosed_dm`: No (0, reference) / Yes (1).
  - `age10years`: 18–29 (reference), 30–39, 40–49, 50–59, >59.
  - `bmi_class`: Normal (reference), Underweight, Overweight, Obese.
  - `gender`: Female (reference) / Male.
  - `f_hx_dm` (family history): No (reference) / Yes.
  - Continuous `age` and `bmi2` are used for descriptives, plots, correlation and supplementary linearity checks.
- Models are fixed (categorical predictors):
  - Model 1: `undiagnosed_dm ~ age10years + bmi_class + gender + f_hx_dm`
  - Model 2: Model 1 `+ age10years:bmi_class + age10years:gender + age10years:f_hx_dm`
- Interactions are tested by joint likelihood-ratio tests (term-wise and full). Keep significant and epidemiologically meaningful ones in the final parsimonious model. (Result: all three kept, so the final model equals Model 2.)
- Do not attach `car` (it masks `dplyr::recode`); call `car::vif()` and friends with the namespace.
- Render with the Positron-bundled Quarto: `export PATH=/Applications/Positron.app/Contents/Resources/app/quarto/bin:$PATH`.
- Prevalence CI: Wilson (and Clopper–Pearson as a check). Odds ratios with Wald 95% CI (profile CI as a check).
- Diagnostics thresholds: Cook's D > 4/n; leverage > 2(p+1)/n; |DFBETAS| > 2/√n; |standardised residual| > 3. Calibration is judged with a calibration plot, not the HL p-value alone.

## Quarto requirements
- YAML: `title`, `author` (all four names), `date`, `format: html` (toc, number-sections, code-fold, embed-resources), `bibliography`.
- Section headers match the workflow: **Reason, Read, Explore, Assume, Apply, Assess, Present** (+ Discussion, Conclusion, Acknowledgements, References).
- Every chunk has a `label:`; use `echo`, `warning: false`, `message: false` deliberately.
- Every table and figure has a caption (`tbl-cap`, `fig-cap`) and is cross-referenced (`@tbl-…`, `@fig-…`).
- Narrative explains each step and interprets results for Kelantan public health.
- Acknowledge NHSI data permission (Director, Kelantan State Health Department), MREC/NMRR and USM HREC approval. Ethics IDs are placeholders `[NMRR ID]` and `[USM HREC code]` until the authors supply them.
- End with `sessionInfo()`.

## Definition of done
- `quarto render output/nhsi_undiagnosed_dm.qmd` runs with no errors and no unresolved cross-references.
- All items in `IMPLEMENTATION.md` §3 are present, and key numbers are cross-checked against plain `glm()` / `summary()` output.
- Interpretation states limitations: cross-sectional design, random vs fasting glucose, single-visit screening, no year variable, screening-participant selection.
