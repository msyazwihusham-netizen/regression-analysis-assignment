# IMPLEMENTATION.md — Undiagnosed DM in Kelantan (NHSI 2023–2025): Logistic Regression

**Status: EXECUTED.** `output/nhsi_undiagnosed_dm.qmd` renders without errors to `output/nhsi_undiagnosed_dm.html` (about 5 minutes). Key numbers were cross-checked with an independent plain-R script (prevalence and Wilson CI, Model 1 odds ratios, LR χ² 159.9, AIC, AUC, age 18–29 stratified odds ratios).

### What was found and how the plan changed
- **`filter_$` is a BMI rule.** Selected = BMI 16–50 kg/m² exactly (no Not Selected record lies inside that range). Analysis n = 139,116, 3,838 events, prevalence 2.76% (95% CI 2.67–2.85%). Including the filtered records is a sensitivity analysis.
- **`BMIClass` follows WHO cutoffs** (99.9% agreement with 18.5/25/30 applied to `bmi2`; Asia-Pacific cutoffs agree only 70.6%).
- **All three age interactions are significant** (BMI class p < 0.001, gender p = 0.004, family history p < 0.001), so the final parsimonious model equals Model 2. No separate final-model table or figure is produced, and the age-stratified table is included.
- **A "refit without Cook's D/residual-flagged records" sensitivity analysis was dropped.** The flagged records are all cases in the lowest-risk patterns, so removing them selects on the outcome (it roughly doubled the age odds ratios). Counts and maxima are reported instead.
- **Packages:** `car`, `lmtest`, `broom.helpers` and `patchwork` installed. `ggeffects` did not install and is not needed (predictions use simulation from the coefficient covariance). `car` is not attached (it masks `dplyr::recode`); `car::vif` is called directly.
- **Quarto:** the Positron-bundled copy (v1.11.9) is used: `export PATH=/Applications/Positron.app/Contents/Resources/app/quarto/bin:$PATH && quarto render output/nhsi_undiagnosed_dm.qmd`.
- **References:** only sources verified through Crossref are cited. The NHMS 2023 figures (15.6%, 9.7%, 5.9%, Kelantan 16.3%) come from search-result summaries because the PDF could not be opened; they are flagged in the report and in `reference/reading_notes.md`.

### Still open for the authors
1. Supply the NMRR ID and USM HREC code (placeholders in the Acknowledgements).
2. Check the NHMS 2023 fact-sheet figures against the original PDF.
3. Confirm the prevalence denominator (screened adults without known DM) — the file has no known-DM indicator.
4. Decide whether to repeat the analysis with Asia-Pacific BMI cutoffs (mentioned in the Discussion as a further analysis).

---

## Original plan (as agreed before execution)


**Authors:** Dr Ahmad Munir bin Che Husin (24203203), Dr Muhammad Syazwi bin Mohammad Husham (24203197), Dr Nur Syukriyah binti Abd Rasid (24203202), Dr Nadia Fatihah binti Roslan (24203198)
**Study title:** Prevalence and Factors Associated with Undiagnosed Diabetes Among Adults in Kelantan, Malaysia: A 2023–2025 Cross-Sectional Study
**Outcome (Y):** `undiagnosed_dm` (Yes = 1, No = 0)
**Objectives**
1. Estimate the prevalence (95% CI) of undiagnosed DM among screened adults in Kelantan, 2023–2025.
2. Test whether BMI class, gender and family history of DM are associated with undiagnosed DM, and whether these associations differ by age (effect modification), using binary logistic regression in R.

---

## 1. Inputs and environment

### Data (metadata only was inspected; no analysis run)
`nhsi_kelantan.sav`, 7.5 MB, **141,353 rows × 13 columns**, no missing values in any column, no duplicate `IDNo`, no duplicate rows.

| SPSS name | Becomes (`clean_names`) | Content |
|---|---|---|
| `IDNo` | `id_no` | identifier, excluded from models |
| `Age` | `age` | years, 18–98 (median 39) |
| `Age10years` | `age10years` | 0 = 18–29 (40,356), 1 = 30–39 (32,924), 2 = 40–49 (28,118), 3 = 50–59 (21,264), 4 = >59 (18,691) |
| `Gender` | `gender` | 0 = Female (83,622), 1 = Male (57,731) |
| `F_HxDM` | `f_hx_dm` | family history: 0 = No (122,085), 1 = Yes (19,268) |
| `Heightm`, `Weight` | `heightm`, `weight` | height 1.01–1.95 m; weight 30–180 kg |
| `BG`, `Type_BG` | `bg`, `type_bg` | glucose 2.6–33.2 mmol/L; Fasting 17,156 / Random 124,197 |
| `UndiagnosedDM` | `undiagnosed_dm` | **0 = No (137,466), 1 = Yes (3,887)** → crude prevalence about 2.75% before filtering |
| `BMI2` | `bmi2` | continuous BMI, **10.67–136.11 (max is implausible)** |
| `BMIClass` | `bmi_class` | 0 = Normal (58,245), 1 = Underweight (10,023), 2 = Overweight (43,870), 3 = Obese (29,215) |
| `filter_$` | `filter` | SPSS filter: 1 = Selected (139,116), 0 = Not Selected (2,237) |

### Environment
| Item | Finding |
|---|---|
| R | 4.6.2 |
| Quarto | Not on PATH. A copy is bundled with Positron: `/Applications/Positron.app/Contents/Resources/app/quarto/bin` (exists) |
| Installed | haven, readr, janitor, tidyverse, gtsummary, gt, broom, pROC, ResourceSelection, performance, tinytex |
| Missing | **car**, **lmtest**, **ggeffects** (and `broom.helpers`, needed by gtsummary, to be checked). `car` failed to compile on R 4.6 in the sibling Linear Regression project |

### Decisions made with the authors
1. **Predictor form: categorical only.** Models use `age10years` (ref 18–29), `bmi_class` (ref Normal), `gender` (ref Female) and `f_hx_dm` (ref No). Continuous `age` and `bmi2` are used for descriptives, histograms, boxplots, the correlation matrix and supplementary linearity checks only (see §3, Step 4).
2. **Age is a nominal factor.** Each interaction is tested with a joint likelihood-ratio test (df shown) and a final parsimonious model keeps significant, meaningful terms.
3. **Population: `filter_$ == Selected` (n = 139,116).** The 2,237 excluded rows are shown in a data-flow table. What the filter selected on is unknown; it is cross-tabulated in Explore and documented.
4. **Outcome used as given.** `undiagnosed_dm` is not re-derived. `type_bg` (fasting/random) is reported descriptively and added as a sensitivity covariate. There is no year variable, so prevalence is pooled 2023–2025.
5. **Implausible values: flag, keep, sensitivity analysis** (no silent deletion). Cutoffs are listed for approval before use.
6. **Tooling: try to install, fall back to base R.** Ask before any install. Use the Positron-bundled Quarto.
7. **References:** `reference/` holds a verified `.bib` source list and reading notes. No PDFs are downloaded unless approved per file.
8. **Output:** HTML only (self-contained, TOC, code-fold). Ethics IDs as placeholders.

---

## 2. Project layout

```
Log Regression/
├── AGENT.md                      # working rules (created)
├── IMPLEMENTATION.md             # this plan (created)
├── nhsi_kelantan.sav             # raw data, never modified
├── output/                       # created (empty)
│   ├── nhsi_undiagnosed_dm.qmd   # the deliverable
│   ├── nhsi_undiagnosed_dm.html  # rendered
│   ├── references.bib
│   └── results/                  # created; csv/html tables and png figures
└── reference/                    # created (empty)
    ├── references.bib            # verified sources for the Discussion
    └── reading_notes.md          # per source: DOI/URL, key finding, where it is used
```

---

## 3. Workflow (mirrors the section headers in the .qmd)

### Step 0 — Setup (needs authors' OK for installs)
- Try `install.packages(c("lmtest", "car", "ggeffects", "broom.helpers"))`. If `car` fails to compile, compute VIF/GVIF, Box-Tidwell and Cook's/DFBETAS manually (`glm`, `influence.measures`, `hatvalues`). `ggeffects` is optional; predictions are built with `predict(..., se.fit = TRUE)`.
- Smoke test: `quarto --version` (bundled path) and `library()` for every package.

### Step 1 — Reason
State the two objectives, the research question, the conceptual model (age as effect modifier), variable definitions and types, and the public-health rationale (undiagnosed DM burden in Kelantan, screening yield). Hypotheses: H0 — no BMI-, gender- or family-history-by-age interaction.

### Step 2 — Read
- `haven::read_sav()` → `janitor::clean_names()` → `as_factor()` → set reference levels (see AGENT.md).
- Verify types, 141,353 × 13, no duplicate `id_no`.
- Verify `bmi_class` against `bmi2` (check whether cutoffs follow WHO 18.5/25/30 or Asian-Pacific values, and state which in the report).
- Apply the filter; produce the data-flow table (141,353 → 139,116).
- Save a cleaned analysis dataset to `output/results/` only if needed (aggregates only in outputs).

### Step 3 — Explore
**Prevalence (Objective 1):** overall n/N, % with 95% CI (Wilson; Clopper–Pearson as check). Also by age band, gender, family history, BMI class and glucose type (descriptive, with CI). Denominator caveat: "screened adults without known DM".

**Data quality**
- Missing-data pattern (expected none; verified, not assumed).
- Biological plausibility: age (18–98), height (1.01 m min), weight, BMI (10.67–136.11), BG (up to 33.2). Recompute BMI from height/weight and compare with `bmi2`. Tukey 1.5×IQR and |z| > 3 flags, tabulated. Duplicates by `id_no` and whole row.
- `filter_$` cross-tabs against age, BMI, BG and outcome.

**Descriptives (`gtsummary::tbl_summary`)**
- Continuous `age` and `bmi2`: normality assessed first (histogram, QQ, skewness; Shapiro–Wilk is not informative at this n); report **median (IQR)** if skewed, mean (SD) if not. Categorical: n (%).
- Overall and stratified by `undiagnosed_dm`, with `add_p()` (Wilcoxon / chi-square) and `add_overall()`.

**Figures (ggplot2)**
- Histograms and density plots of `age` and `bmi2`.
- Boxplots of `age` and `bmi2` by `undiagnosed_dm` and by gender, family history, BMI class and age band.
- Grouped/stacked bar plots of undiagnosed-DM prevalence by gender, family history, age band and BMI class, with CI.
- Correlation matrix of `age` and `bmi2` (Pearson and Spearman) as a gt table and heatmap.

### Step 4 — Assume (stated up front, tested in Assess)
| Assumption | How it is handled |
|---|---|
| Binary outcome | Met by definition. |
| Independence | Single screening visit per person (no duplicate IDs). Screening site/clinic is not in the data, so clustering cannot be modelled: **limitation**. |
| Linearity in the logit | Not required for the categorical main models. As a **supplementary check** on continuous `age` and `bmi2`: Box-Tidwell, smoothed logit plots and a continuous-predictor sensitivity model. Also check whether ORs rise monotonically across age and BMI categories, to justify categorisation. |
| No severe multicollinearity | GVIF and GVIF^(1/(2·df)) for Model 1, with VIF < 5 as the rule. VIF for interaction models is naturally inflated; interpret with that in mind. Correlation of `age` and `bmi2` is shown in Explore. |
| Adequate EPV | 3,887 events (about 2.8% of 139,116, to be confirmed after filtering); Model 2 has about 29 parameters → EPV > 100. Check for sparse cells in the interaction tables (e.g. Underweight × >59 × family history). |

### Step 5 — Apply
1. **Univariable logistic regression** for `age10years`, `bmi_class`, `gender`, `f_hx_dm`: β, SE, cOR, 95% CI, p (Wald, with LR p for multi-level factors).
2. **Model 1 (main effects):** `undiagnosed_dm ~ age10years + bmi_class + gender + f_hx_dm`
3. **Model 2 (interaction):** Model 1 `+ age10years:bmi_class + age10years:gender + age10years:f_hx_dm`
4. **Term-wise LR tests** of each interaction (Model 1 + one term vs Model 1) and the global test of Model 2 vs Model 1.
5. **Compare:** `anova(m1, m2, test = "Chisq")` / `lmtest::lrtest`, AIC, BIC.
6. **Final parsimonious model:** Model 1 plus only the interactions that are significant (α = 0.05; with a note on multiplicity: 3 tests) and epidemiologically meaningful. If none is significant, Model 1 is the final model and that is stated plainly.
7. **Sensitivity models** (labelled as such): (a) excluding implausible BMI/age values; (b) adding `type_bg`; (c) continuous `age` and `bmi2` in place of categories.

### Step 6 — Assess (on Model 1, Model 2 and the final model)
| Item | Method |
|---|---|
| Goodness of fit | Hosmer–Lemeshow (`ResourceSelection::hoslem.test`, g = 10; **very sensitive at n ≈ 139,000**, so also a calibration plot), deviance and Pearson χ² (with the caveat that these are not valid for sparse covariate patterns), McFadden and Nagelkerke pseudo-R² |
| Influence and outliers | Cook's distance (> 4/n), hat values (> 2(p+1)/n), DFBETAS (> 2/√n), standardised and deviance residuals (\|r\| > 3). `broom::augment()`. Tabulate counts and show whether dropping them changes the ORs |
| Discrimination | ROC curve, AUC with DeLong 95% CI (`pROC`), compare Model 1 vs final model (DeLong test) |
| Classification | Confusion matrix, sensitivity, specificity, PPV, NPV at **two thresholds**: Youden-optimal and the sample prevalence (0.5 would give near-zero sensitivity at about 2.8% prevalence). Say this explicitly |
| Multicollinearity | GVIF as above |
| Linearity | Box-Tidwell and logit smooths on the continuous sensitivity model |

Optimism: in-sample AUC is reported with a bootstrap-corrected AUC (e.g. 200 reps) or a 70/30 split check. Choice to be made at execution and stated.

### Step 7 — Present
- **Univariable table** (`tbl_uvregression`): β, SE, cOR, 95% CI, p.
- **Multivariable tables** for Model 1, Model 2 (long) and the final model (`tbl_regression`): β, SE, aOR, 95% CI, p; a merged side-by-side table; footer with n, events, AIC, BIC, McFadden/Nagelkerke R², HL p, AUC (95% CI).
- **Model comparison table:** LR χ², df, p, AIC, BIC for Model 1 vs Model 2 vs final.
- **Interaction plots:** predicted probability (95% CI ribbons) across age bands (points + ribbon, since age is categorical) in separate lines or facets by gender, by family history, and by BMI class, other covariates at reference/marginal values (marginal standardisation noted). The y-axis is shown in %.
- **Supplementary age-stratified table (if any significant interaction):** aORs for `bmi_class`, `gender`, `f_hx_dm` within each of the five age bands (separate models per stratum), with a note on sparse strata.
- Interpretation of every coefficient (as aOR), the interaction pattern and the clinical meaning for Kelantan screening.

### Step 8 — Discuss and conclude (in the .qmd)
Discussion: prevalence compared with national and regional figures (NHMS, local screening studies), plausible reasons for the BMI/age/family-history pattern, effect modification interpreted cautiously, targeted screening implications for Kelantan (rural/urban, health-promotion programmes). Limitations: cross-sectional design; **random glucose in 88% of tests** (outcome misclassification, lower specificity versus fasting or OGTT); self-reported family history; selection of screening attendees (not a population sample); no site/clustering or year variable; no weights; no further covariates (e.g. hypertension, ethnicity, waist circumference); multiple testing for interactions. Strengths: large sample.

### Step 9 — Publish `output/nhsi_undiagnosed_dm.qmd`
- YAML: `title`, `author` (Dr Ahmad Munir bin Che Husin (24203203), Dr Muhammad Syazwi bin Mohammad Husham (24203197), Dr Nur Syukriyah binti Abd Rasid (24203202), Dr Nadia Fatihah binti Roslan (24203198)), `date`, `format: html` (toc, number-sections, code-fold, embed-resources), `bibliography`.
- Sections: **Reason, Read, Explore, Assume, Apply, Assess, Present, Discussion, Conclusion, Acknowledgements, References**, matching the workflow.
- Every chunk labelled with deliberate `echo`/`warning: false`/`message: false`; every table/figure has `tbl-cap`/`fig-cap` with cross-references; set a seed; end with `sessionInfo()`.
- Acknowledgements: NHSI data use permitted by the Director of the Kelantan State Health Department; ethical approval from MREC/NMRR (`[NMRR ID]`) and USM HREC (`[USM HREC code]`). IDs are filled in by the authors.
- Exports of key tables and figures go to `output/results/`.

### Step 10 — References (`reference/`)
- Find sources with generic topic searches only (no project data sent). Candidates: NHMS 2019 / NHMS 2023 diabetes prevalence and undiagnosed proportion; Malaysian CPG on type 2 DM; studies of BMI/age/family history and undiagnosed DM in Asia; WHO BMI and glucose criteria; methods texts (Hosmer–Lemeshow, Cook, Belsley–Kuh–Welsch, Box–Tidwell, Nagelkerke, Wilson interval).
- Each source verified by DOI/URL before it goes into `references.bib`. `reading_notes.md` records the finding and where it is cited. No PDFs unless approved per file (name, source, size).

### Step 11 — Verify
- Render with the bundled Quarto: `export PATH=/Applications/Positron.app/Contents/Resources/app/quarto/bin:$PATH && quarto render output/nhsi_undiagnosed_dm.qmd`.
- Zero errors and no unresolved cross-references; check every table and figure visually.
- Cross-check key numbers (counts, prevalence, ORs, AUC) against plain `glm()`/`summary()` and `pROC`.
- Check that the final report contains no individual-level data.

---

## 4. Packages
`haven`, `tidyverse` (dplyr, ggplot2, tidyr, readr, forcats), `janitor`, `gtsummary`, `gt`, `broom`, `broom.helpers`, `pROC`, `ResourceSelection`, `performance`, `patchwork`, `knitr`, `rmarkdown`; to install if possible: `car`, `lmtest`, `ggeffects`.

## 5. Risks and notes
- **Large n:** HL, Shapiro–Wilk, Pearson/deviance tests and LR tests will flag trivial effects. Judgement rests on effect sizes (ORs), calibration plots and AUC.
- **Outcome definition:** 88% of tests are random glucose; fasting and random glucose have different cutoffs, so misclassification is possible. Not fixable without the cutoffs and OGTT confirmation.
- **Interaction sparsity:** 20 interaction terms in Model 2 may produce sparse cells and unstable ORs; check cell counts and consider collapsing categories (e.g. merging Underweight) only as a labelled sensitivity analysis.
- **Request vs design mismatch:** the brief lists continuous-predictor checks (Box-Tidwell, age–BMI correlation) while the models are categorical. They are done on continuous `age`/`bmi2` as supplementary checks, not on the main models.
- **Filter unknown:** the `filter_$` rule is undocumented. If it turns out to remove valid participants, the prevalence changes slightly; both versions are reported.
- **Prevalence denominator:** assumed to be screened adults without known DM. This is confirmed with the authors; the dataset has no variable for known DM.
- **`car` may not install** on R 4.6; manual fallbacks are planned.
- Installing packages or Quarto touches the system, so it needs explicit approval.

## 6. Open items for the authors (none block starting, all can be settled later)
1. Confirm the `filter_$` rule and the denominator for prevalence (screened adults without known DM).
2. Confirm the BMI cutoffs behind `BMIClass` (WHO vs Asian-Pacific); I will also check this against `bmi2` in Read.
3. Provide NMRR ID and USM HREC code for the Acknowledgements (placeholders otherwise).
4. Approve plausibility cutoffs for the sensitivity analysis (proposed after seeing the data in Explore).
5. Say **"go"** to begin at Step 0.
