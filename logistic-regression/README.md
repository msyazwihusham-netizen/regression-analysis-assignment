# Prevalence and Factors Associated with Undiagnosed Diabetes Among Adults in Kelantan, Malaysia: A 2023–2025 Cross-Sectional Study

**DrPH Multivariable Analysis: Logistic Regression**

This folder contains a binary logistic regression analysis of undiagnosed diabetes mellitus (DM) in 139,116 adults screened through the National Health Screening Initiative (NHSI) in Kelantan. It estimates prevalence and tests whether the associations of BMI class, gender and family history with undiagnosed DM differ by age.

**Main finding:** 2.76% of screened adults (95% CI 2.67–2.85%) had undiagnosed DM. The odds ratios for obesity and family history were largest in young adults, while higher odds in men appeared only from age 30.

[Back to the main README](../README.md)

## Why this project is useful

- **For screening programmes:** it shows which screened adults were most likely to have undiagnosed DM, and how this changes with age.
- **For students and analysts:** it is a worked example of logistic regression on a large dataset, including interactions, calibration, discrimination and sensitivity analysis.

## Contents

- [Authors and maintainers](#authors-and-maintainers)
- [Folder structure](#folder-structure)
- [Data and privacy](#data-and-privacy)
- [How to run the analysis](#how-to-run-the-analysis)
- [Methods](#methods)
- [Results](#results)
- [Model checking](#model-checking)
- [Interpretation](#interpretation)
- [Limitations and suggested improvements](#limitations-and-suggested-improvements)
- [Where to find each component](#where-to-find-each-component)
- [Getting help](#getting-help)

## Authors and maintainers

| Name | Student number |
|---|---|
| Dr Ahmad Munir bin Che Husin | 24203203 |
| Dr Muhammad Syazwi bin Mohammad Husham | 24203197 |
| Dr Nur Syukriyah binti Abd Rasid | 24203202 |
| Dr Nadia Fatihah binti Roslan | 24203198 |

## Folder structure

| File or folder | Description |
|---|---|
| [`output/nhsi_undiagnosed_dm.qmd`](output/nhsi_undiagnosed_dm.qmd) | Quarto source: all code and narrative |
| [`output/nhsi_undiagnosed_dm.html`](output/nhsi_undiagnosed_dm.html) | Rendered, self-contained report |
| [`output/results/`](output/results/) | Summary results as CSV files |
| [`output/references.bib`](output/references.bib) | Bibliography used by the report |
| [`reference/`](reference/) | Reading notes and source list |
| [`nhsi_kelantan.sav`](nhsi_kelantan.sav) | Source dataset in SPSS format (never modified; all cleaning is done in code) |
| [`IMPLEMENTATION.md`](IMPLEMENTATION.md) | Analysis plan, decisions and changes to the plan |
| [`AGENT.md`](AGENT.md) | Working conventions for collaborators and AI agents |

**To read the report,** download `nhsi_undiagnosed_dm.html` and open it in a browser, because GitHub shows HTML files as source code.

## Data and privacy

The dataset, `nhsi_kelantan.sav`, is included in this **private** repository. It contains one record per screened adult and has no names, identity card numbers, contact details, dates or locations. The data were used with permission from the Director of the Kelantan State Health Department. Do not share the file outside this repository, and remove it from the repository and its history before making the repository public.

The source file has 141,353 records and 13 columns, with no missing values or duplicates. An existing filter in the file excludes 2,237 records with BMI below 16 or above 50 kg/m², leaving 139,116 for analysis.

| Variable | Role | Levels |
|---|---|---|
| `undiagnosed_dm` | Outcome | No (reference), Yes |
| `age10years` | Predictor and effect modifier | 18–29 (reference), 30–39, 40–49, 50–59, >59 years |
| `bmi_class` | Predictor | Normal (reference), Underweight, Overweight, Obese (WHO classes) |
| `gender` | Predictor | Female (reference), Male |
| `f_hx_dm` | Predictor | Family history of DM: No (reference), Yes |

## How to run the analysis

The report was produced with **R 4.6.2** and **Quarto 1.11.9**, and takes about five minutes to render.

1. Download or clone this repository, keeping `nhsi_kelantan.sav` in this folder.
2. Install the required packages in R:

   ```r
   install.packages(c(
     "tidyverse", "haven", "janitor", "gtsummary", "gt", "broom",
     "broom.helpers", "pROC", "ResourceSelection", "lmtest", "car",
     "patchwork", "scales", "knitr", "rmarkdown"
   ))
   ```

3. Render the report from a terminal in this folder:

   ```sh
   quarto render output/nhsi_undiagnosed_dm.qmd
   ```

## Methods

1. **Explore:** prevalence with Wilson confidence intervals, data quality checks, descriptive statistics and plots.
2. **Apply:** univariable models, then two nested multivariable models compared with likelihood-ratio tests, AIC and BIC.
3. **Assess:** linearity, multicollinearity, goodness of fit, influence, discrimination and classification.
4. **Present:** adjusted odds ratios, interaction plots, age-stratified results and sensitivity analyses.

```r
# Model 1: main effects
undiagnosed_dm ~ age10years + bmi_class + gender + f_hx_dm

# Model 2: adds effect modification by age
undiagnosed_dm ~ age10years + bmi_class + gender + f_hx_dm +
  age10years:bmi_class + age10years:gender + age10years:f_hx_dm
```

## Results

### Prevalence by age

| Age group (years) | Screened (n) | Undiagnosed DM (n) | Prevalence, % (95% CI) |
|---|---:|---:|---:|
| 18–29 | 39,294 | 209 | 0.53 (0.46–0.61) |
| 30–39 | 32,479 | 573 | 1.76 (1.63–1.91) |
| 40–49 | 27,848 | 927 | 3.33 (3.12–3.55) |
| 50–59 | 21,076 | 1,108 | 5.26 (4.96–5.57) |
| >59 | 18,419 | 1,021 | 5.54 (5.22–5.88) |
| **All** | **139,116** | **3,838** | **2.76 (2.67–2.85)** |

### Model comparison

| Statistic | Model 1 | Model 2 (final) |
|---|---:|---:|
| Parameters | 10 | 30 |
| AIC | 32,470.0 | 32,350.1 |
| BIC | 32,568.4 | 32,645.4 |
| Nagelkerke R² | 0.0855 | 0.0905 |
| Hosmer–Lemeshow p-value | < 0.001 | 0.982 |
| AUC (95% CI) | 0.734 (0.727–0.740) | 0.737 (0.730–0.744) |

Model 2 fitted significantly better (likelihood-ratio χ² = 159.9, df = 20, p < 0.001), and each of the three age interactions was significant. BIC favoured the simpler Model 1, but Model 1 was poorly calibrated, so **Model 2 is the final model**.

### Adjusted odds ratios within each age group

| Predictor | 18–29 | 30–39 | 40–49 | 50–59 | >59 |
|---|---:|---:|---:|---:|---:|
| Underweight vs normal | 1.00 (0.49–1.85) | 0.73 (0.36–1.32) | 1.49 (0.94–2.26) | 0.87 (0.56–1.28) | 0.90 (0.63–1.24) |
| Overweight vs normal | 2.03 (1.37–3.01) | 1.85 (1.47–2.33) | 1.59 (1.34–1.90) | 1.11 (0.96–1.29) | 1.33 (1.15–1.53) |
| Obese vs normal | 5.43 (3.88–7.69) | 3.45 (2.78–4.30) | 2.59 (2.17–3.09) | 1.47 (1.25–1.72) | 1.29 (1.07–1.55) |
| Male vs female | 0.83 (0.62–1.10) | 1.34 (1.13–1.59) | 1.51 (1.32–1.73) | 1.28 (1.13–1.44) | 1.30 (1.14–1.48) |
| Family history, yes vs no | 3.76 (2.82–4.99) | 1.97 (1.65–2.36) | 1.97 (1.70–2.28) | 1.71 (1.45–2.01) | 2.03 (1.64–2.49) |

Values are adjusted odds ratios (95% CI). Predictors are adjusted for each other.

## Model checking

| Check | Evidence | Conclusion |
|---|---|---|
| Calibration | Model 2: Hosmer–Lemeshow χ² = 2.0, p = 0.982; calibration plot close to the diagonal | Good fit |
| Discrimination | AUC 0.737; 0.734 with 10-fold cross-validation | Acceptable but modest |
| Linearity in the logit | Age was clearly non-linear | Supports using age groups |
| Multicollinearity | Model 1 VIF equivalent at most 1.04; larger values in Model 2 come from its interaction terms | No concern |
| Influence | Largest Cook's distance 0.0037 | No influential observations |
| Sensitivity analyses | Conclusions unchanged after excluding extreme values, restoring filtered records or adjusting for glucose test type | Robust |

At the Youden-optimal cut-off (0.025), sensitivity was 79.2% and specificity 57.4%, but only 5.0% of adults classified as high-risk had undiagnosed DM. The model can help set screening priorities, but it cannot replace a glucose test.

## Interpretation

- **Age** was the strongest factor. Adults over 59 had about 11 times the odds of those aged 18–29 (Model 1 adjusted OR 11.11, 95% CI 9.58–12.95).
- **Obesity** had its largest odds ratio in the youngest adults, and the association weakened with age.
- **Family history** was associated with higher odds in every age group, most strongly at 18–29.
- **Men** had higher odds than women from age 30 onwards.

A large odds ratio in young adults does not mean a high absolute risk, because undiagnosed DM was uncommon in that group.

**Practical implication:** when screening capacity is limited, the findings support prioritising adults aged 40 and over, men from age 30, and younger adults with obesity or a family history of DM.

## Limitations and suggested improvements

| Limitation | Suggested improvement |
|---|---|
| Cross-sectional design, so associations are not causal | Use longitudinal data |
| Outcome based on one capillary glucose test, 88% of them random | Confirm with a repeat test or oral glucose tolerance test |
| Participants chose to attend screening | Use a population-based sample |
| No site, district or year variable | Record these and account for clustering and time trends |
| No data on factors such as ethnicity, hypertension or waist circumference | Collect and adjust for these variables |
| WHO BMI classes only | Repeat the analysis with Asia-Pacific cut-offs |

## Where to find each component

| Component | Location |
|---|---|
| Data preparation and documentation | Report section 2; [Data and privacy](#data-and-privacy) |
| Exploratory data analysis | Report section 3 |
| Regression analysis | Report section 5; tables in section 7 |
| Model checking | Report sections 4 and 6; sensitivity analyses in 7.4 |
| Results interpretation | Report sections 7.5, 7.6 and 8 |
| Code and decisions | [`nhsi_undiagnosed_dm.qmd`](output/nhsi_undiagnosed_dm.qmd); [`IMPLEMENTATION.md`](IMPLEMENTATION.md) |

## Getting help

If you have a question or find a problem, please open an issue in the **Issues** tab of this GitHub repository. Do not post any patient-level data in an issue.
