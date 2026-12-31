# IMPLEMENTATION.md — Linear Regression of Quality of Life (QOL)

**Status:** EXECUTED 2026-12-06 — `QOL_linear_regression.qmd` rendered to `QOL_linear_regression.html` (see §10 Results).
**Students / authors:** Dr Muhammad Syazwi bin Mohammad Husham (24203197), Dr Ahmad Munir bin Che Husin (24203203), Dr Nur Syukriyah binti Abd Rasid (24203202), Dr Nadia Fatihah binti Roslan (24203198)
**Plan drafted:** 2026-12-06

---

## 0. Objective

Find the relationship between **quality of life (outcome, continuous)** and three independent variables —
**years working**, **physical activity score**, and **obesity status** — using R, and test whether the effect of physical
activity on QOL differs between obese and non-obese people (interaction). Deliver everything in a reproducible Quarto report.

## 1. What is already known about the data (inspected, not analysed)

File: `dataset_QOL.xlsx`, two sheets.

| Sheet | Contents |
|---|---|
| `Data` | 400 rows × 4 columns — the analysis data |
| `Summary_Codebook` | Codebook, descriptive stats, an "interaction preview" table and obesity counts (reference only; will **not** be analysed) |

| Column in file | Name in codebook | Type in file | Codebook range / levels | Observed range |
|---|---|---|---|---|
| `quality_of_life` | `qol` | numeric | 0 – 100 | 24.6 – 100.0 |
| `years_working` | `years_working` | numeric | 0 – 40 | 0.1 – 40.0 |
| `phys_activity` | `phys_activity` | numeric | 0 – 10 | 0.0 – 10.0 |
| `obesity` | `obesity` | **character** | "not obese", "obese" | not obese = 223, obese = 177 |

- No missing values found at first look (all columns 0 NA).
- The outcome name in the file (`quality_of_life`) does not match the codebook (`qol`) → this is the "fix variable name" step.
- `obesity` is stored as text → must become a factor with a chosen reference level.
- The codebook preview hints at an interaction: the QOL gap between obese and non-obese is ~16 points at low activity but only ~1.4 points at high activity.

## 2. Tools and environment

- R 4.6.2 (`C:\Program Files\R\R-4.6.2`), Quarto 1.11.9 (bundled with Positron). First executed with R 4.4.1 and Quarto 1.10.18.
- Packages (all already installed): `readxl`, `haven`, `tidyverse`, `janitor`, `gtsummary`, `gt`, `broom`, `broom.helpers`, `car`, `lmtest`, `knitr`, `rmarkdown`.
- No extra packages need installing. Correlation heatmap and diagnostic plots will be drawn with `ggplot2` so `corrplot`/`GGally`/`performance` are not required.

**haven note:** `haven` reads SPSS/Stata/SAS files (`.sav`, `.dta`, `.sas7bdat`), **not** Excel `.xlsx`. The plan is to read the file with `readxl::read_excel()` (tidyverse family) and, if wanted, use `haven::labelled()` to attach labels. **Decided (Q1): readxl only; haven is not used.**

## 3. Deliverables

| File | Purpose |
|---|---|
| `QOL_linear_regression.qmd` | Quarto source — all code + narrative |
| `QOL_linear_regression.html` | Rendered self-contained HTML report |
| `AGENT.md` | Working rules for any AI agent / collaborator on this folder |
| `IMPLEMENTATION.md` | This plan |
| `dataset_QOL.xlsx` | Raw data — **read-only, never modified** |

## 4. Quarto document structure

### YAML header
```yaml
title: "Factors Associated with Quality of Life: A Multiple Linear Regression Analysis"
author:
  - "Dr Muhammad Syazwi bin Mohammad Husham (24203197)"
  - "Dr Ahmad Munir bin Che Husin (24203203)"
  - "Dr Nur Syukriyah binti Abd Rasid (24203202)"
  - "Dr Nadia Fatihah binti Roslan (24203198)"
language:
  title-block-author-single: "Student"
  title-block-author-plural: "Students"
date: today
date-format: "D MMMM YYYY"
format:
  html:
    toc: true
    toc-depth: 3
    number-sections: true
    code-fold: true          # code folded, click to expand (author decision Q7, revised)
    code-tools: true
    embed-resources: true    # single self-contained file
    theme: cosmo
execute:
  echo: true
  warning: false
  message: false
```

### Chunk conventions
- Every chunk has `#| label:`; figures use `fig-` prefix with `#| fig-cap:`, tables use `tbl-` prefix with `#| tbl-cap:` so they can be cross-referenced (`@fig-hist`, `@tbl-model`).
- Numbers quoted in narrative are written with inline R (`` `r ...` ``) so text never disagrees with output.
- `set.seed(2026)` at top (only matters for jitter in plots).

### Section headers (match assignment parts)

1. Introduction
2. **Reason** — Data preparation and exploratory analysis
3. **Apply** — Univariable and multivariable linear regression
4. **Assess** — Model assumptions and influential observations
5. **Present** — Regression tables and interaction plot
6. Discussion and conclusion
7. Appendix — session info

## 5. Analysis steps in detail

### 5.1 Reason — data preparation

1. **Load packages** (`setup` chunk).
2. **Import:** `read_excel("dataset_QOL.xlsx", sheet = "Data")`.
3. **Fix variable names:** `janitor::clean_names()` then rename `quality_of_life` → `qol` to match the codebook.
4. **Recode:** `obesity` → factor, levels `c("not obese", "obese")` so **not obese is the reference group**.
5. **Variable labels** for nicer tables (e.g. "Quality of life score", "Years working", "Physical activity score", "Obesity status").
6. **Data checks (possible errors)** — a table of rule checks with counts of violations:
   - QOL outside 0–100, years working outside 0–40, physical activity outside 0–10
   - any negative values
   - obesity values other than the two expected levels (spelling/case/whitespace)
   - duplicated rows
   - values at exact limits (QOL = 100, activity = 0 or 10) → note possible ceiling/floor effects
7. **Missing data:** count and % missing per variable (`gtsummary` / `summarise(across(..., ~sum(is.na(.))))`). If any appear, state handling (complete-case analysis).
8. **Outlier exploration (univariate):**
   - Box-plot rule: values beyond Q1 − 1.5·IQR or Q3 + 1.5·IQR
   - z-score rule: |z| > 3
   - List flagged rows in a table. Outliers are **flagged, not deleted** at this stage (they are judged later by influence diagnostics).

### 5.2 Reason — descriptive statistics (gtsummary)

- `tbl_summary()` overall, `type = all_continuous() ~ "continuous2"` with
  `statistic = all_continuous() ~ c("{mean} ({sd})", "{median} ({p25}, {p75})", "{min}, {max}")` and
  categorical `"{n} ({p}%)"`.
- Second table stratified by obesity (`by = obesity`) — descriptive only.

### 5.3 Reason — visualisation (ggplot2)

| Figure | Content |
|---|---|
| Histograms | QOL, years working, physical activity — with normal density overlay (faceted) |
| Box plots | Each continuous variable by obesity status |
| Scatter plots | QOL vs years working; QOL vs physical activity; years working vs physical activity — with linear fit line. A version of QOL vs activity coloured by obesity (first visual hint of interaction) |
| Bar plot | Obesity status with n and % labels |

### 5.4 Reason — correlation matrix

- Pearson correlation of QOL, years working, physical activity (`cor()`), with p-values from `cor.test()`.
- Presented as a `gt` table **and** a `ggplot2` heatmap (`geom_tile` with coefficient labels).
- Point-biserial check: correlation of obesity (0/1) with continuous variables, mentioned in text.

### 5.5 Apply — univariable (simple) linear regression

- `tbl_uvregression(method = lm, y = qol)` for each of the three IVs.
- Report β, 95% CI, p-value, plus R² per model.
- **Variable screening rule:** p < 0.25 (Hosmer–Lemeshow purposeful selection) plus subject-matter relevance. With only three candidates, all are expected to enter the multivariable model as specified by the assignment.

### 5.6 Apply — multivariable linear regression

```r
m1 <- lm(qol ~ years_working + phys_activity + obesity, data = df)
m2 <- lm(qol ~ years_working + phys_activity + obesity + phys_activity:obesity, data = df)
```

- **Model comparison:** `anova(m1, m2)` (partial F-test for the interaction), adjusted R², AIC/BIC via `broom::glance()`.
- **Interaction interpretation:** slope of physical activity among non-obese = β(phys_activity); among obese = β(phys_activity) + β(interaction). Report both slopes with 95% CI (obese slope via `car::linearHypothesis()` or by refitting with obese as reference).
- Physical activity will be used **uncentred** so coefficients stay in the original units; a note will explain that the obesity main effect in m2 is then the difference at activity = 0.
- **Multicollinearity:** `car::vif()` (for m2 use `type = "predictor"` because of the interaction term).
- **Final model** = m2 if the interaction is significant (p < 0.05), otherwise m1. Final model equation written out.

### 5.7 Assess — assumption checks (on both models, emphasis on final model)

All residual quantities from `broom::augment()`.

| Assumption | Graphical | Formal test |
|---|---|---|
| Linearity | Residuals vs fitted; residuals vs each continuous IV; `car::crPlots()` (m1) | — |
| Normality of residuals | Histogram of residuals; normal Q-Q plot | Shapiro–Wilk (with note that it is over-sensitive at n = 400) |
| Homoscedasticity | Scale-location plot (√|std. resid| vs fitted) | Breusch–Pagan `lmtest::bptest()` |
| Independence | Residuals vs observation order | Durbin–Watson `lmtest::dwtest()` (note: cross-sectional data, independence is mainly a design issue) |
| Multicollinearity | — | VIF |

### 5.8 Assess — influential analysis

Cut-offs (n = 400, p = number of parameters incl. intercept):

| Measure | Source | Cut-off |
|---|---|---|
| Leverage (hat) | `.hat` from `augment()` | > 2p/n |
| Standardised residual | `.std.resid` | \|value\| > 3 (also show > 2) |
| Cook's distance | `.cooksd` | > 4/n (= 0.01); also > 1 as "serious" |
| DFBETAS | `dfbetas(model)` | \|value\| > 2/√n (= 0.10) |

- Plots: Cook's distance index plot, leverage vs standardised residual (bubble = Cook's D), DFBETAS index plot faceted by coefficient — cut-off lines drawn, flagged IDs labelled.
- Table of observations exceeding cut-offs.
- **Sensitivity analysis:** refit the final model without the influential observations and compare coefficients side-by-side. Main results remain based on full data unless a data error is found.

### 5.9 Present — regression tables

- `tbl_regression()` for m1 and m2 → `tbl_merge()` side-by-side, columns: **β, SE, 95% CI, p-value** (SE unhidden with `modify_column_unhide(std.error)`).
- `add_glance_source_note()` / `add_glance_table()` with **R², adjusted R², F-statistic (df), model p-value, n, AIC**.
- Parallel `broom::tidy(conf.int = TRUE)` + `broom::glance()` output formatted with `gt` (shows the broom workflow explicitly).
- Table for the univariable results and the partial F-test.

### 5.10 Present — interaction plot

- Prediction grid: physical activity 0 → 10 (by 0.1) × both obesity levels, years working held at its mean.
- `broom::augment(m2, newdata = grid, interval = "confidence")` → predicted QOL with 95% CI.
- `ggplot`: predicted QOL vs physical activity, **separate line + ribbon for obese and non-obese**, raw data points faintly in background.
- Caption explains converging lines = obesity gap narrows as activity increases (if that is what the model shows).

### 5.11 Narrative

Each section ends with a short plain-English interpretation:
- what the descriptives / plots show,
- interpretation of each coefficient (per unit increase, holding others constant),
- whether assumptions are met and what that means for the conclusions,
- final model equation and a conclusion paragraph with limitations (cross-sectional, possible ceiling at QOL = 100, unmeasured confounders).

## 6. Rendering

```powershell
$env:QUARTO_R = "C:\Program Files\R\R-4.6.2\bin"
& "E:\Positron\resources\app\quarto\bin\quarto.exe" render "QOL_linear_regression.qmd"
```
(or the Preview button in Positron). After rendering, check: no errors/warnings in log, all figures and tables have captions and numbers, cross-references resolve, inline numbers match the tables.

## 7. Execution order (once approved)

1. Write `QOL_linear_regression.qmd` section by section.
2. Render after each major section to catch errors early.
3. Review output, adjust narrative to actual results.
4. Final render, update this file's status to "Executed".

## 8. Risks / things to watch

- `haven` cannot open `.xlsx` (see Q1).
- QOL has a maximum of exactly 100 — possible ceiling effect; will report how many observations sit at 100.
- Shapiro–Wilk often rejects normality at n = 400 even for trivial departures — interpretation will lean on the Q-Q plot.
- Durbin–Watson depends on row order, which has no meaning in cross-sectional data.

## 9. Decisions log (answered 2026-12-06)

| # | Question | Decision |
|---|---|---|
| Q1 | How to read the file given `haven` cannot read `.xlsx`? | `readxl::read_excel()` only; `haven` not used |
| Q2 | Output format? | Self-contained HTML |
| Q3 | Final variable names? | `qol`, `years_working`, `phys_activity`, `obesity` (codebook names) |
| Q4 | Outliers / influential points? | Keep all in main models; flag; sensitivity refit without them |
| Q5 | Univariable screening threshold? | p < 0.25 |
| Q6 | Centre physical activity in the interaction model? | Not centred |
| Q7 | Show R code in report? | Folded (click "Show code" to expand); revised from "fully shown" on 2026-12-06 |
| Q8 | Report title | "Factors Associated with Quality of Life: A Multiple Linear Regression Analysis" |

## 10. Results and implementation notes (executed 2026-12-06)

**Key results**
- No data errors and no missing values. QOL has 13 box-plot outliers (8 low, 5 high), all plausible and kept.
- Model 1 (main effects): R² = 0.442, adjusted R² = 0.438.
- Model 2 (with interaction): R² = 0.499, adjusted R² = 0.494; partial F = 44.4, p < 0.001 → **Model 2 is the final model**.
- Final model: QOL = 56.65 + 0.258·years + 1.54·activity − 17.93·obese + 2.22·(activity × obese).
- Physical activity slope: 1.54 (not obese) vs 3.76 (obese). The obesity gap is −17.9 at activity 0, −6.8 at 5,
  not significant at 7.5, and the lines cross at about 8.1.
- All assumption tests passed (Shapiro–Wilk p = 0.21, Breusch–Pagan p = 0.55, Durbin–Watson = 1.96); VIF ≈ 1.
- Influence: 24 observations have Cook's D > 4/n (maximum 0.046) and the largest |DFBETAS| is 0.41. The sensitivity
  refit keeps every coefficient's sign and significance.

**Implementation notes**
- Merging gtsummary regression tables that use `add_glance_table()` puts the fit rows above Model 2's interaction
  row. The fix sorts rows with `modify_table_body(~ arrange(.x, row_type == "glance_statistic"))`.
- `bold_p()` does not work on merged tables, so p-values are bolded with `modify_table_styling()` on
  `p.value_1`/`p.value_2`.
- Quarto needs `QUARTO_R` set to `C:\Program Files\R\R-4.6.2\bin` because R is not on PATH.
- Re-rendered 2026-12-31 with the four students as authors, under R 4.6.2; text and table results unchanged.
- Revised 2026-12-31 against the marking rubric: added section 4.7 (remedial measures) and, in the discussion,
  suggestions for improvement and practical implications; replaced causal wording ("benefit") with "association".
  Models and results unchanged. `README.md` added.
- 2026-12-31: added a GitHub link, software citations and a reference list (`references.bib`, from R's `citation()`) for
  the Quarto document checklist. Models and results unchanged.
- 2026-12-31: the authors confirmed that the dataset is AI-generated. The report and READMEs now say so, and the
  limitations, suggestions and practical implications were rewritten to match. This replaces the description of the data
  as cross-sectional in section 5. Models and results unchanged.
- Numbers in the narrative use `gtsummary::style_number()` so they round the same way as the tables.
