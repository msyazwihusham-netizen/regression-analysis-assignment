# Reading notes — sources for the Discussion and Methods

Each entry says what was checked and where it is used. "Verified" means the bibliographic record was matched through Crossref or a search result in this session. No PDFs have been downloaded.

## Context and discussion

| Key | Source | Status | Use |
|---|---|---|---|
| `nhms2023` | Institute for Public Health, Ministry of Health Malaysia. NHMS 2023 fact sheet. https://iku.moh.gov.my/images/nhms2023/fact-sheet-nhms-2023.pdf | **URL found by search; PDF could not be opened.** The figures (diabetes in adults 15.6%: known 9.7%, raised glucose without known diabetes 5.9%; Kelantan 16.3%) come from search-result summaries. **Authors to check against the original.** | National and Kelantan comparison for the prevalence |
| `kamarudin2024` | Kamarudin MZ, Rahim NI, Muhd Shueib AS. *Cureus* 2024, doi:10.7759/cureus.71386 | Verified (Crossref record; findings seen in search summary: undiagnosed DM 6.7% in a low-income Langkawi sample, higher odds with overweight/obesity) | Malaysian community-screening comparison for BMI |
| `who2004bmi` | WHO Expert Consultation. *Lancet* 2004;363:157–163, doi:10.1016/S0140-6736(03)15268-3 | Verified (Crossref and PubMed search) | Why BMI risk in Asians appears at lower BMI; caveat on WHO cutoffs used in the dataset |

## Methods

| Key | Source | Status | Use |
|---|---|---|---|
| `wilson1927` | Wilson EB. *JASA* 22:209–212 | Verified (Crossref) | Prevalence CI |
| `boxtidwell1962` | Box GEP, Tidwell PW. *Technometrics* 4:531–550 | Verified (Crossref) | Linearity in the logit (continuous sensitivity model) |
| `cook1977` | Cook RD. *Technometrics* 19:15–18 | Verified (Crossref) | Cook's distance |
| `nattino2020` | Nattino G, Pennell ML, Lemeshow S. *Biometrics* 76:549–560 | Verified (Crossref). Shows HL over-rejects in large samples | Caveat for HL at n ≈ 139,000 |
| `delong1988` | DeLong ER et al. *Biometrics* 44:837–845 | Verified (Crossref) | AUC CI and comparison |
| `robin2011` | Robin X et al. *BMC Bioinformatics* 12:77 | Verified (Crossref) | pROC |
| `nagelkerke1991` | Nagelkerke NJD. *Biometrika* 78:691–692 | Verified (Crossref) | Pseudo-R² |
| `hosmer2013` | Hosmer, Lemeshow, Sturdivant. *Applied Logistic Regression*, 3rd ed., Wiley | Standard textbook; details not checked online | Model building, goodness of fit, diagnostics |
| `belsley1980` | Belsley, Kuh, Welsch. *Regression Diagnostics*, Wiley 1980 | Standard textbook; details not checked online | DFBETAS rule |
| `foxweisberg2019` | Fox J, Weisberg S. *An R Companion to Applied Regression*, 3rd ed., Sage | Standard textbook; details not checked online | `car::vif` |
| `rcore` | R Core Team | Software | |

## Looked for, not cited
- **NHMS 2019 undiagnosed-diabetes figures:** only news coverage and a preprint were found, not the official report. Not cited.
- **NHMS 2015 analyses of undiagnosed diabetes in Malaysia:** a search result listed an article, but no verified bibliographic record was found. Not cited. If you have the PDF, put it in this folder and I will add it.
- **Random vs fasting glucose accuracy:** search results were from other populations and cutoffs. None used; the limitation is stated in the report without a citation.
