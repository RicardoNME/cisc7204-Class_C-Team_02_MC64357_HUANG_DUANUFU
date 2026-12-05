---
title: Huang Duanfu — Data Science Portfolio
---

# Huang Duanfu — Data Science Portfolio

**Student ID:** `MC643577` · **Email:** `mc64357@um.edu.mo`  
**Course:** CISC7204 — Data Science and Data Visualization · University of Macau (2026/27 Semester 1)  
**Team / Pair:** Class C — Team 02 · Pair 15  

---

## About Me

I am Huang Duanfu (`MC643577`), a graduate student at the University of Macau focusing on data analysis, time-series evaluation, and reproducible data storytelling. My work centers on turning empirical research questions into transparent, verifiable workflows and communicating complex statistical findings clearly without overclaiming causation.

In our CISC7204 semester project (**Class C – Team 02**), I served as **Team Reporter and Phase 3 Lead**, integrating all six members' workstreams into the final report (`34` pages) and presentation deck (`20` slides), enforcing consistent definitions and non-causal wording across all artifacts, and coordinating rehearsals and final package delivery.

---

## Technical Skills

- **Programming & Reproducible Workflows:** Python (`pandas`, `NumPy`, `SciPy`, `statsmodels`, `scikit-learn`), Jupyter Notebook, `requirements.txt` environment management, automated clean-kernel execution
- **Time-Series & Statistical Analysis:** Augmented Dickey–Fuller (ADF) unit-root testing, log-differencing (`100 × Δlog`), cross-correlation functions (CCF), HAC-robust regression, chronological holdout evaluation
- **Data Visualization & Storytelling:** `Matplotlib`, `Seaborn`, `Plotly`, `Dash`, `Folium`, and **Alberto Cairo's** visual-design evaluation (*Truthful, Functional, Beautiful, Insightful*)
- **Documentation & Collaboration:** Git & GitHub, GitHub Pages, data dictionaries (`CODEBOOK.md`), provenance manifests, APA research reporting

---

## Featured Project: Trade Structure and Residential Property Prices in Macao

- **Status:** Completed (December 2026)
- **Project Repository:** [https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU](https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU)
- **Key Deliverables:** [Final Report (PDF)](https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU/blob/main/cisc7204-Class_C-Team_02-FinalReport.pdf) · [Final Team Deck (PPTX)](https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU/blob/main/cisc7204-Class_C-Team_02-FinalPPT.pptx) · [Individual Story Deck (PPTX)](https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU/blob/main/cisc7204-Class_C-Team_02-MC643577-FinalStory.pptx) · [Individual Contribution Video (≤5 min)](https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU/blob/main/cisc7204-Class_C-Team_02-MC643577-IndividualContribution-5min.mp4) · [Executed Notebook (`.ipynb`)](https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU/blob/main/CISC7204_Macao_Trade_Property_Project_English.ipynb)

### Research Question
In Macao's quarterly data (`2011Q1–2026Q2`, `62` quarters), which external-trade indicator — **goods exports** (domestic exports + re-exports) or **services-trade proxies** (gaming service exports and visitor arrivals) — holds a more stable contemporaneous and lead–lag association with **residential property prices**, and does that association survive differencing?

### Key Visualizations

#### Core Figure 01 — Four Series Rebased to a Common Base (`2011Q1 = 100`)
![Core Figure 01: Rebased trends of residential prices, goods exports, gaming service exports, and visitor arrivals](outputs/figures/core_01_trends_and_structure.png)

*Why it works (Alberto Cairo's criteria):* All four series start from the same index base (`2011Q1 = 100`) and the `2020–2022` pandemic shock is shaded rather than omitted (**truthful**); one glance reveals that prices plateaued while gaming and visitor arrivals collapsed and rebounded (**functional & insightful**); clean muted colors and light gridlines avoid chartjunk (**beautiful**).

#### Core Figure 02 — Levels vs. Quarterly Changes (`+0.652 → -0.007`)
![Core Figure 02: Pearson correlations in raw levels, log levels, log changes, and quarter-adjusted changes](outputs/figures/core_02_levels_vs_changes.png)

*Why it works:* All three panels share an identical `-1` to `+1` x-axis with exact values labeled beside every bar, transparently displaying both the level correlation that flatters the initial hypothesis (`+0.652`) and the differenced correlation that contradicts it (`-0.007`).

### Main Findings
1. **Common Trend vs. Short-Run Association:** Goods exports and Macao's residential property price index correlate at **`+0.652`** in log levels, but fall to **`-0.007`** in quarterly log changes (`100 × Δlog`). The strong level correlation reflects shared long-run trends rather than short-run transmission.
2. **Services Proxies Do Not Dominate Goods Trade:** Over positive lags `k = 1..4` quarters, gaming service exports (`-0.064`) and visitor arrivals (`-0.079`) do not exceed goods exports (`0.151`) in maximum absolute change correlation.
3. **Sub-Period Instability:** The raw-level correlation between goods exports and housing prices changes sign from **`+0.688`** (`2015–2019`, `20` quarters) to **`-0.589`** (`2023Q1–2026Q2`, `14` quarters) — descriptive instability across short windows, not proof of a structural regime shift.
4. **Conditional Association & Holdout Check:** Controlling for lagged price changes, goods exports, resident earnings, and seasonality, the lagged gaming-export change coefficient is **`-0.0126`** (HAC 95% CI: `[-0.0218, -0.0034]`). On the `14`-quarter chronological holdout, CV-selected AR(1) achieves lower RMSE than a zero-growth baseline (**`2.336`** vs. **`2.589`**), while test **`R² = -0.559`**; both metrics are reported side by side.

### Limitations
- **Observational Design:** Correlation, CCF, and conditional regression describe associations only and cannot establish causal direction or rule out omitted factors (interest rates, credit conditions, land supply, housing policy).
- **Short Sample & Pandemic Shock:** `62` quarterly observations (`66` in the transaction-price sensitivity sample) with a severe `2020–2022` COVID-19 break limit lag complexity and formal structural-break inference.
- **Transparent Provenance Disclosures:** Unresolved source items (exact archived DSEC indicator ID for total visitor arrivals, historical DSEC revision vintages, and a documented `3.0` MOP million annual-vs.-monthly difference in `2011` transaction value) are retained in `outputs/tables/source_issue_register.csv` rather than silently patched.

---

## Peer Feedback & Committed Improvement

- **Reviewer:** Lu Mengjie (`MC643920`, Pair 15 partner & Quality Reviewer)
- **Feedback Received:** Recommended making the non-causal interpretation of the negative lagged gaming-export coefficient (`-0.0126`) and the `R² = -0.559` vs. RMSE `2.336` contrast explicit right beside the charts on the public portfolio page, and clearly separating verified findings from unresolved DSEC provenance notes.
- **Action Taken:** Added explicit Alberto Cairo visual-design notes under both embedded figures, reported RMSE and `R²` side by side in the Main Findings section, and added a dedicated Limitations & Provenance Disclosure block in this `index.md` commit.

---

*No passwords, API keys, personal contact data, or restricted datasets are exposed in this repository. All underlying series come from public DSEC (Macao Statistics and Census Service) releases and World Bank World Development Indicators (WDI).*
