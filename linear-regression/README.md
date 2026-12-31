# Factors Associated with Quality of Life: A Multiple Linear Regression Analysis

**DrPH Multivariable Analysis: Linear Regression Assignment**

This folder contains a reproducible Quarto analysis of how years working, physical activity and obesity relate to quality of life (QOL) in an AI-generated dataset of 400 simulated participants. It also tests whether the association between physical activity and QOL differs by obesity status.

**Main finding:** in this simulated dataset, higher physical activity was associated with higher QOL in everyone, but the association was about 2.4 times as strong in obese participants (3.76 vs 1.54 QOL points per activity point; interaction p < 0.001).

[Back to the main README](../README.md)

## Why this project is useful

> **Note:** the dataset is AI-generated for teaching purposes. It does not describe real people, so the results should not be used as evidence about quality of life or to guide health decisions.

- **For students:** it is a worked example of multiple linear regression in R, from data checks to model diagnostics and sensitivity analysis.
- **For learning about interactions:** it shows how the association between physical activity and quality of life can differ by obesity status, and how a main-effects model would miss this.
- **For reuse:** the data, code and report are all provided, so every result can be reproduced and the workflow adapted to real data.

## Contents

- [Authors and maintainers](#authors-and-maintainers)
- [Folder structure](#folder-structure)
- [How to reproduce the analysis](#how-to-reproduce-the-analysis)
- [Data](#data)
- [Methods](#methods)
- [Results](#results)
- [Model checking](#model-checking)
- [Interpretation](#interpretation)
- [Limitations and suggested improvements](#limitations-and-suggested-improvements)
- [Where to find each assessed component](#where-to-find-each-assessed-component)
- [Getting help](#getting-help)

## Authors and maintainers

This project was written and is maintained by:

| Name | Student number |
|---|---|
| Dr Muhammad Syazwi bin Mohammad Husham | 24203197 |
| Dr Ahmad Munir bin Che Husin | 24203203 |
| Dr Nur Syukriyah binti Abd Rasid | 24203202 |
| Dr Nadia Fatihah binti Roslan | 24203198 |

## Folder structure

| File | Description |
|---|---|
| [`QOL_linear_regression.qmd`](QOL_linear_regression.qmd) | Quarto source: all code and narrative |
| [`QOL_linear_regression.html`](QOL_linear_regression.html) | Rendered, self-contained report |
| [`dataset_QOL.xlsx`](dataset_QOL.xlsx) | AI-generated dataset and codebook (never modified; all cleaning is done in code) |
| [`IMPLEMENTATION.md`](IMPLEMENTATION.md) | Analysis plan, decisions log and implementation notes |
| [`AGENT.md`](AGENT.md) | Working conventions for collaborators and AI agents |
| `README.md` | This overview |

**To read the report,** download `QOL_linear_regression.html` and open it in a browser, because GitHub shows HTML files as source code. Code is folded by default; select **Show code** to expand it.

## How to reproduce the analysis

The current report was rendered with **R 4.6.2** and **Quarto 1.11.9**.

1. Download or clone the repository, keeping `dataset_QOL.xlsx` in the same folder as the `.qmd` file.
2. Install the required packages in R:

   ```r
   install.packages(c(
     "readxl", "tidyverse", "janitor", "gtsummary", "gt", "broom",
     "broom.helpers", "car", "lmtest", "knitr", "rmarkdown"
   ))
   ```

3. Render the report from a terminal in the `linear-regression` folder:

   ```sh
   quarto render QOL_linear_regression.qmd
   ```

If Quarto cannot find R, set the `QUARTO_R` environment variable to the `bin` folder of your R installation. Package versions are listed under session information in the report appendix.

## Data

**The data are AI-generated and do not describe real people.**

The analysis uses the `Data` sheet of `dataset_QOL.xlsx` (400 rows, 4 columns). The `Summary_Codebook` sheet is used only for variable definitions. The workbook is the starting point of the analysis; the tool, prompt and parameters used to generate it are not documented here.

| Variable | Role | Type and range | Description |
|---|---|---|---|
| `qol` | Outcome | Continuous, 0–100 | Quality of life score (higher = better); named `quality_of_life` in the raw file |
| `years_working` | Predictor | Continuous, 0–40 | Total years of employment |
| `phys_activity` | Predictor | Continuous, 0–10 | Physical activity score (higher = more active) |
| `obesity` | Predictor | Binary | `not obese` (reference) or `obese` |

**Data quality:** there were no missing values, duplicates, out-of-range values or unexpected categories. Thirteen QOL values were box-plot outliers. All were plausible and were kept.

**Participants:**

| Characteristic | Overall (N = 400) | Not obese (n = 223) | Obese (n = 177) |
|---|---:|---:|---:|
| QOL, mean (SD) | 67.16 (11.15) | 69.94 (9.05) | 63.65 (12.51) |
| Years working, mean (SD) | 20.24 (11.67) | 20.80 (11.76) | 19.53 (11.54) |
| Physical activity, mean (SD) | 5.21 (2.39) | 5.15 (2.37) | 5.29 (2.42) |

## Methods

The report follows the four parts of the assignment.

1. **Reason:** data cleaning and quality checks, descriptive statistics, plots and a correlation matrix.
2. **Apply:** univariable regression (screening at p < 0.25), then two nested multivariable models compared with a partial F-test, adjusted R², AIC and BIC.
3. **Assess:** assumption checks, influence diagnostics and a sensitivity analysis.
4. **Present:** regression tables and an interaction plot.

```r
# Model 1: main effects
lm(qol ~ years_working + phys_activity + obesity, data = df)

# Model 2: adds the interaction
lm(qol ~ years_working + phys_activity + obesity + phys_activity:obesity, data = df)
```

**Key choices**

| Decision | Reason |
|---|---|
| Not obese as the reference group | Coefficients read directly as obese compared with non-obese |
| Physical activity not centred | Keeps original units; the obesity coefficient in Model 2 is therefore the difference at an activity score of 0 |
| Outliers and influential points kept | No data errors were found; their impact was tested in a sensitivity analysis |
| Numbers in the narrative generated by inline R | Results quoted in the text cannot drift from the output |

## Results

### Model comparison

| Statistic | Model 1 | Model 2 (final) |
|---|---:|---:|
| R² | 0.442 | 0.499 |
| Adjusted R² | 0.438 | 0.494 |
| Residual standard error | 8.36 | 7.94 |
| AIC | 2,839.9 | 2,799.3 |
| BIC | 2,859.8 | 2,823.2 |

Adding the interaction significantly improved fit (partial F(1, 395) = 44.40, p < 0.001), so **Model 2 is the final model**.

### Final model

| Term | β | 95% CI | p-value |
|---|---:|---:|---:|
| Intercept | 56.65 | 53.73, 59.57 | < 0.001 |
| Years working | 0.258 | 0.191, 0.326 | < 0.001 |
| Physical activity | 1.54 | 1.09, 1.98 | < 0.001 |
| Obese (vs not obese) | −17.93 | −21.71, −14.16 | < 0.001 |
| Physical activity × obese | 2.22 | 1.57, 2.88 | < 0.001 |

```text
Predicted QOL = 56.65 + 0.258 (years working) + 1.54 (physical activity)
                − 17.93 (obese) + 2.22 (physical activity × obese)
```

### Understanding the interaction

The QOL gap between obese and non-obese participants depends on physical activity:

| Physical activity score | Difference in QOL (obese − not obese) | 95% CI | p-value |
|---:|---:|---:|---:|
| 0 | −17.93 | −21.71, −14.16 | < 0.001 |
| 2.5 | −12.37 | −14.76, −9.99 | < 0.001 |
| 5 | −6.81 | −8.39, −5.23 | < 0.001 |
| 7.5 | −1.25 | −3.41, 0.92 | 0.258 |
| 10 | 4.31 | 0.81, 7.82 | 0.016 |

The predicted lines cross at a score of about 8.1. The reversal at the top of the scale should be read with caution: only 24 participants scored 9 or more, and the model fits straight lines.

## Model checking

Results are for the final model.

| Assumption | Evidence | Conclusion |
|---|---|---|
| Linearity | Residual plots show no systematic pattern | Reasonably met |
| Normality of residuals | Q–Q plot; Shapiro–Wilk W = 0.995, p = 0.207 | Met |
| Constant variance | Scale–location plot; Breusch–Pagan = 3.06, p = 0.547 | Met |
| Independence | Durbin–Watson = 1.96, p = 0.331; one record per participant | No evidence of violation |
| No multicollinearity | Generalised VIF ≈ 1.01 for every predictor | Met |

**Influential observations:** 24 observations exceeded the Cook's distance cut-off of 4/n, but the largest value was 0.046, far below 1. After removing them (n = 376), every coefficient kept its sign and statistical significance. The largest change in a slope was −13.5% (years working), and R² rose from 0.499 to 0.538. The full-data model was therefore retained.

**Remedial measures:** none were needed. Had the assumptions failed, suitable options would include heteroscedasticity-consistent standard errors, transformation or splines for non-linearity, and robust regression for influential points. Report section 4.7 gives the full list.

## Interpretation

- **Physical activity** was positively associated with QOL in both groups, and more strongly in obese participants.
- **Obesity** was associated with lower QOL mainly at low to moderate activity. At a score of 7.5 the difference was no longer statistically significant.
- **Years working** had a small positive association with QOL, about 2.6 points per decade after adjustment.

**Illustrative only:** if a similar pattern were found in real data, it would suggest studying physical activity programmes for people with obesity. This simulated dataset provides no evidence for or against that.

## Limitations and suggested improvements

| Limitation | Suggested improvement |
|---|---|
| The data are AI-generated, so the results cannot be generalised to real people or used to infer causes | Repeat the analysis with real data collected under ethical approval |
| The process used to generate the data is not documented, so the estimates cannot be compared with known true values | Record the tool, prompt or code and the parameters used |
| Only three predictors; a real study would need to consider confounders such as age, sex, income and comorbidities | Include these variables in a real study |
| Obesity is binary, which loses information | Use BMI or waist circumference as continuous measures |
| Few participants at very high activity levels | Include more highly active participants and test for non-linear effects |
| Final model evaluated on the same data used to fit it | Validate with cross-validation, bootstrapping or a separate sample |

## Where to find each assessed component

| Component | Location |
|---|---|
| Data preparation and documentation | Report sections 2.1–2.5; [Data](#data) |
| Exploratory data analysis | Report sections 2.6–2.9 |
| Regression analysis | Report section 3; tables in section 5 |
| Model checking | Report section 4, including influence and sensitivity analysis in 4.6 and remedial measures in 4.7 |
| Results interpretation | Report sections 5 and 6; [Interpretation](#interpretation) |
| Code quality and documentation | [`QOL_linear_regression.qmd`](QOL_linear_regression.qmd); decisions log in [`IMPLEMENTATION.md`](IMPLEMENTATION.md) |
| Quarto document | [Source](QOL_linear_regression.qmd) and [rendered report](QOL_linear_regression.html) |
| Repository | [Folder structure](#folder-structure) and [reproduction steps](#how-to-reproduce-the-analysis) |

## Getting help

If you have a question or find a problem, please open an issue in the **Issues** tab of this GitHub repository. For rendering problems, include the error message and your R and Quarto versions.
