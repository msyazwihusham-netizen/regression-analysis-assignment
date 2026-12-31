# AGENT.md — Working rules for this folder

Guidance for any AI agent (or collaborator) working on the QOL linear regression assignment.

## Project

- **Course:** DrPH Multivariable Analysis — Linear Regression assignment
- **Students / authors:** Dr Muhammad Syazwi bin Mohammad Husham (24203197), Dr Ahmad Munir bin Che Husin (24203203), Dr Nur Syukriyah binti Abd Rasid (24203202), Dr Nadia Fatihah binti Roslan (24203198)
- **Question:** What is the relationship between quality of life (outcome) and years working, physical activity score and obesity status — and does the effect of physical activity differ by obesity?
- **Plan:** see `IMPLEMENTATION.md` (single source of truth for the analysis steps). Update it when the plan changes.

## Files

| File | Rule |
|---|---|
| `dataset_QOL.xlsx` | AI-generated data; does not describe real people, so never present results as real-world evidence. **Read-only — never edit, overwrite or re-save.** Analysis uses sheet `Data`; sheet `Summary_Codebook` is reference only. |
| `QOL_linear_regression.qmd` | The only analysis source. All cleaning happens in code here, not in Excel. |
| `QOL_linear_regression.html` | Rendered output. Regenerate, never hand-edit. |
| `IMPLEMENTATION.md` | Plan and decisions log. |
| `AGENT.md` | This file. |

## Environment

- R 4.6.2: `C:\Program Files\R\R-4.6.2\bin\Rscript.exe`
- Quarto 1.11.9 (bundled with Positron): `E:\Positron\resources\app\quarto\bin\quarto.exe` (not on PATH)
- Render (PowerShell; QUARTO_R is needed because R is not on PATH):
  `$env:QUARTO_R = "C:\Program Files\R\R-4.6.2\bin"; & "E:\Positron\resources\app\quarto\bin\quarto.exe" render QOL_linear_regression.qmd`
- Installed and allowed: `readxl`, `haven`, `tidyverse`, `janitor`, `gtsummary`, `gt`, `broom`, `broom.helpers` (needed by gtsummary regression tables), `car`, `lmtest`, `knitr`, `rmarkdown`.
- **Do not install new packages without asking the author first.**

## Analysis conventions

- Tidyverse style; pipes `|>`; `ggplot2` for all figures; `gtsummary`/`gt` for all tables; `broom` (`tidy`, `glance`, `augment`) for model output.
- Variable names: `qol`, `years_working`, `phys_activity`, `obesity` (factor, reference = "not obese").
- Models are fixed by the assignment:
  - Model 1: `qol ~ years_working + phys_activity + obesity`
  - Model 2: `qol ~ years_working + phys_activity + obesity + phys_activity:obesity`
- Do **not** delete observations from the main analysis; influential points are handled by sensitivity analysis only, unless the author decides otherwise.
- Significance level α = 0.05; report 95% CIs.

## Quarto conventions

- YAML must contain title, author (the four students above, with student numbers), date and format.
- Section headers follow the assignment parts: Reason → Apply → Assess → Present.
- Every chunk has `#| label:`. Figures: `fig-*` + `#| fig-cap:`. Tables: `tbl-*` + `#| tbl-cap:`.
- Numbers in narrative text come from inline R, never typed by hand.
- Each section ends with a short plain-language interpretation.

## Workflow rules

- Do not run analysis or render until the author approves the plan.
- Data is read with `readxl::read_excel()` (haven cannot read .xlsx). Report format: self-contained HTML, code folded (click "Show code" to expand). Univariable screening: p < 0.25. Physical activity is not centred.
- Render after each major section; fix all errors before moving on.
- Before calling work done: report renders cleanly, every figure/table has a caption, cross-references resolve, narrative matches output.
- Keep a short "Decisions" log in `IMPLEMENTATION.md` when the author answers a question or changes direction.
