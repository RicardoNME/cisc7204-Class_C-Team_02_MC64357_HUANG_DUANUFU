# Trade Structure and Residential Property Prices in Macao — Data Science Portfolio

**Author & Maintainer:** Huang Duanfu (`MC643577`, `mc64357@um.edu.mo`) — **Team Reporter & Phase 3 Lead**  
**Course:** CISC7204 — Data Science and Data Visualization · University of Macau (2026/27 Semester 1)  
**Team:** Class C · Team 02 (Ao Liyuan, Wang Liyuan, Xu Xiaoyan, Huang Duanfu, Zhu Qinyi, Lu Mengjie)  
**Project Status:** Completed (December 2026) · Observational Association Study (62 quarters, 2011Q1–2026Q2)

---

## About Me & Technical Skills
I am Huang Duanfu (`MC643577`), a graduate student at the University of Macau focusing on data analysis, time-series storytelling, and reproducible research communication. In Team 02, I served as **Team Reporter and Phase 3 Lead**, responsible for integrating all analytical workstreams into the final report (`34` pages) and presentation deck (`20` slides), enforcing consistent terminology and non-causal statistical language, and delivering the final submission package.

- **Programming & Analysis:** Python (`pandas`, `NumPy`, `SciPy`, `statsmodels`, `scikit-learn`), Jupyter Notebook reproducible workflows
- **Time-Series & Statistical Methods:** ADF unit-root testing, log-differencing, cross-correlation functions (CCF), HAC-robust regression, chronological holdout evaluation
- **Data Visualization & Storytelling:** `Matplotlib`, `Seaborn`, `Plotly`, `Dash`, `Folium`, and Alberto Cairo's visual-design evaluation (*Truthful, Functional, Beautiful, Insightful*)
- **Documentation & Version Control:** Git / GitHub, data dictionaries, provenance manifests, APA research reporting

---

## Key Empirical Findings & Visualizations

1. **Common Trends vs. Short-Run Co-Movement:** Goods exports and Macao's residential property price index correlate at **`+0.652`** in log levels, but the correlation drops to **`-0.007`** in quarterly log changes (`100 × Δlog`). The headline level correlation is a shared upward trend rather than short-run transmission.
2. **Services Proxies vs. Goods Trade:** Over positive lags `k = 1..4` quarters, gaming service exports (`-0.064`) and visitor arrivals (`-0.079`) do not exceed goods exports (`0.151`) in maximum absolute change correlation.
3. **Sub-Period Instability:** The raw-level correlation between goods exports and housing prices flips from **`+0.688`** (`2015–2019`, `20` quarters) to **`-0.589`** (`2023Q1–2026Q2`, `14` quarters) — descriptive instability in short windows, not proof of a structural regime shift.
4. **Conditional Association & Holdout Check:** Controlling for lagged price changes, goods exports, resident earnings, and seasonality, lagged gaming-export growth has a conditional coefficient of **`-0.0126`** (HAC 95% CI: `[-0.0218, -0.0034]`). On the `14`-quarter chronological holdout, CV-selected AR(1) achieves lower RMSE than a zero-growth baseline (**`2.336`** vs. **`2.589`**), while test **`R² = -0.559`** (reported side by side for transparency).

### Core Figure 01 — Four Series Rebased (`2011Q1 = 100`)
![Core Figure 01: Trends and Structure](outputs/figures/core_01_trends_and_structure.png)

### Core Figure 02 — Levels vs. Quarterly Changes (`+0.652 → -0.007`)
![Core Figure 02: Levels vs Changes](outputs/figures/core_02_levels_vs_changes.png)

## Key Limitations
- **Observational design:** Correlations, CCFs, and conditional regressions describe associations and cannot identify causal direction or rule out omitted factors (interest rates, credit conditions, land supply, housing policy).
- **Sample length & pandemic shock:** Only `62` quarterly observations (`66` in the transaction-price sensitivity sample) with a severe 2020–2022 COVID-19 disruption; short sub-periods (`20` and `14` quarters) cannot establish formal structural breaks.
- **Disclosed provenance gaps:** The exact archived DSEC indicator ID for total visitor arrivals, historical DSEC revision vintages, and a documented `3.0` MOP million annual-vs.-monthly difference in 2011 transaction value remain explicitly logged in `outputs/tables/source_issue_register.csv` rather than silently patched.

## Individual Deliverables Included in This Repository
- [`cisc7204-Class_C-Team_02-FinalReport.pdf`](cisc7204-Class_C-Team_02-FinalReport.pdf) — Complete 34-page Team Final Report
- [`cisc7204-Class_C-Team_02-FinalPPT.pptx`](cisc7204-Class_C-Team_02-FinalPPT.pptx) — Team Final Presentation Deck (20 slides)
- [`cisc7204-Class_C-Team_02-MC643577-FinalStory.pptx`](cisc7204-Class_C-Team_02-MC643577-FinalStory.pptx) — Individual Storytelling Deck (Part A Team Project + Part B Individual Contributions)
- [`cisc7204-Class_C-Team_02-MC643577-IndividualContribution-5min.mp4`](cisc7204-Class_C-Team_02-MC643577-IndividualContribution-5min.mp4) — Standalone Individual Contribution Video (≤ 5 min)
- [`cisc7204-Class_C-Team_02-FinalProjectArchive.zip`](cisc7204-Class_C-Team_02-FinalProjectArchive.zip) — Complete Zipped Archive

---


**CISC7204 — Data Science and Data Visualization · Class C · Team 02**
**CISC7204 · 2026/27 Semester 1 · Final project archive**

**Team 02:** Ao Liyuan, Wang Liyuan, Xu Xiaoyan, Huang Duanfu, Zhu Qinyi, Lu Mengjie

**Research question.** Which indicators — goods trade, gaming service exports, or visitor
arrivals — show more stable contemporaneous and lead–lag associations with residential
property prices in Macao? Do the correlations observed in levels persist after differencing?

This is an observational association study on one row per calendar quarter of Macao
(2011Q1–2026Q2, 62 quarters), not a panel of regions, and it does not identify causal effects.

## What this submission contains

| # | Deliverable (archive brief) | Location | Note |
|---|---|---|---|
| 1 | README | `README.md` | This file: contents, data description, installation and test-run instructions |
| 2 | Data sets | `data/` | Full raw and reference data; short descriptions below |
| 3 | Jupyter notebook | `CISC7204_Macao_Trade_Property_Project_English.ipynb` | Executed, 60 cells (25 code); `.html` reading copy and `.py` export included |
| 4 | Codebook | `CODEBOOK.md`, `outputs/tables/data_dictionary.csv` | Field definitions, sources, transformation rules and a section-to-code map |
| 5 | Visuals | `outputs/figures/` | Six core figures and five supplementary figures; each core figure is followed in the notebook by a markdown review against Alberto Cairo's five qualities |
| 6 | Zipped archive | `cisc7204-Class_C-Team_02-FinalProjectArchive.zip` | This whole folder, zipped |
| 7 | GitHub repository | https://github.com/RicardoNME/cisc7204-Class_C-Team_02_MC64357_HUANG_DUANUFU | Public copy of this archive |

This copy preserves the project files from the [Team 02 release](https://github.com/ZHU-QINYI/CISC7204-Class_C-Team_02-FinalProject).

## Data sets

| File | Size | Description |
|---|---|---|
| `data/raw/dsec.xlsx` | DSEC workbook snapshot | Quarterly and monthly series supplied for the project: residential price indices, median employment earnings, service exports, goods trade, visitor arrivals, gaming gross revenue and housing transactions |
| `data/raw/dsec_extended.xlsx` | DSEC workbook snapshot (extended) | Additional sheets used for the sensitivity dataset and the 2011 reconciliation check |
| `data/reference/analysis_hpi.csv` | 62 rows × 28 fields | Frozen quarterly analysis dataset (2011Q1–2026Q2) used by the notebook; kept as a reference copy |
| `data/reference/analysis_price.csv` | 66 rows × 28 fields | Frozen quarterly dataset on the transaction-price definition (2010Q1–2026Q2), used for the sensitivity check |
| `data/background/*.json` | 4 files | World Bank WDI annual background series (GDP, goods exports, goods imports, service exports), current US dollars |
| `data/provenance/*.json`, `*.xml` | ~30 files | DSEC indicator metadata, search evidence, field registry and the evidence manifest |
| `data/data_dictionary.csv`, `data/source_manifest.json` | reference | Field dictionary and SHA-256 hashes of the raw inputs |
| `outputs/tables/analysis_hpi.csv` | 62 × 28 | The analysis dataset as regenerated by the notebook |

All series come from public DSEC (Macao Statistics and Census Service) releases and the
World Bank World Development Indicators; no restricted or personal data are included.

## Codebook

`CODEBOOK.md` explains the unit of analysis, every variable group with its unit and source,
the transformation rules (quarterly alignment, log changes, quarter adjustment, shares,
completeness flags), the missing-data rules, and a map from each notebook section to the
values it produces. The full 28-field registry with source agency, dataset, URL, indicator
ID and aggregation rule is `outputs/tables/data_dictionary.csv`.

## Install and test-run

From this folder, in the Python environment you intend to use:

```text
python -m pip install -r requirements.txt
python run_notebook.py
```

`run_notebook.py` starts a fresh Jupyter kernel with the same interpreter, executes the
notebook end to end, and regenerates the `.ipynb`, `.html` and `.py` exports. Generated
tables and figures are written to `outputs/`; the versions actually used are recorded in
`outputs/execution_summary.json`. Run the pipeline in a writable copy of the folder when
testing changes.

To view the interactive material without re-running anything:

- `outputs/interactive_explorer.html` — Plotly explorer, self-contained, opens offline;
- `outputs/macao_location_map.html` — Folium map, needs an internet connection for its tiles;
- `python outputs/dashboard_dash.py` — Dash dashboard on `http://127.0.0.1:8050`.

## Visual-design reviews

The archive brief asks for an explanation, in markdown cells inside the notebook, of how
each storytelling visual follows effective design guidelines and whether it is truthful,
functional, beautiful and insightful. Each of the six core figures and the service-export
waffle is therefore followed by a `Visual design review — Alberto Cairo's five qualities`
cell that answers the five questions against the rendered figure. No code cell, data file
or numerical result was changed to add them.

---

## Added frequency and provenance documentation

- Section 2.1: all 28 fields now have source frequency, analysis frequency, source agency/file/URL, aggregation, ID provenance, historical extraction/vintage status, dependencies and local snapshot hashes.
- Section 2.2: source catalogue, correctly scoped workbook download note, the unresolved-source register and the retained 2011 reconciliation difference.
- Section 3.1a: eight annual background fields, actual World Bank WDI request codes and timestamps, and a final-report statement explaining the change from proposed WITS to implemented WDI.
- Definitions for 17 official DSEC indicator IDs were checked and saved as metadata evidence. Domestic exports 50131, re-exports 50136 and all-origins imports 2116 are newly documented hierarchy matches, not recovered original extraction logs. The exact archived total-arrivals ID and historical DSEC revision vintages remain explicitly unresolved.

**Use the complete updated folder.** The notebook now reads the additional `data/provenance/` files. Replacing only the notebook inside an older package without those files will not reproduce the supplement. Normal notebook runs use saved evidence offline and make no new official-data requests.

The English notebook reconstructs two quarterly analysis datasets from the supplied DSEC workbooks. It compares correlations in levels and changes, estimates conditional associations, and evaluates models on a chronological holdout. The WDI annual series provide background context.

| Open | Contents |
|---|---|
| `CISC7204_Macao_Trade_Property_Project_English.ipynb` | Executed notebook, source notes, methods and findings |
| `CISC7204_Macao_Trade_Property_Project_English.html` | Reading copy with links to local interactive outputs |
| `outputs/research_conclusions.md` | Results generated by the notebook |
| `outputs/tables/analysis_hpi.csv` | 62-quarter primary dataset |
| `outputs/tables/analysis_price.csv` | 66-quarter transaction-price sensitivity dataset |
| `outputs/tables/data_dictionary.csv` | Enhanced 28-field frequency, source and vintage registry |
| `outputs/tables/background_data_dictionary.csv` | Eight annual WDI/background fields |
| `outputs/tables/source_catalogue.csv` | Source URLs, file hashes, retrieval timestamps and API update records |
| `outputs/tables/source_issue_register.csv` | Remaining source gaps, evidence and next actions |
| `outputs/data_cleaning_verification.json` | Current metadata completeness and unresolved-status checks |
| `outputs/qa_verification.json` | Current full-run and numerical-preservation verification |
| `outputs/figures/` | Six report figures and five supplementary figures |

Keep the project directory together. From the project directory, install the dependencies in the Python environment you intend to use, then run:

```text
python -m pip install -r requirements.txt
python run_notebook.py
```

The runner starts a fresh Jupyter kernel with the same Python interpreter as the command above. After a successful run it updates the saved notebook and regenerates HTML and Python exports. Generated tables and figures go to `outputs/`. See `outputs/execution_summary.json` for the actual versions used in the review. Run the workbook-to-analysis pipeline in a writable copy of the project when testing changes.

`outputs/interactive_explorer.html` contains the Plotly runtime and opens offline. `outputs/macao_location_map.html` requires an internet connection for its map assets. Run `python outputs/dashboard_dash.py` to serve the dashboard on `http://127.0.0.1:8050`. Press Ctrl+C in the terminal to stop it.

Source hashes and the WDI API snapshot metadata are recorded in `data/source_manifest.json`. The W13 verification record is in `outputs/qa_verification.json`. Use the handover with the source qualifications in the notebook, including the unresolved DSEC provenance and reconciliation items.

New DSEC metadata evidence has a separate `data/provenance/evidence_manifest.json`; the nine original inputs and their manifest have not been edited. The earlier QA records are under `previous_review/` and describe earlier runs, not this supplement. After rebuilding, current cell counts and provenance checks appear in `outputs/execution_summary.json`. All 23 original non-dictionary tables reproduced within numerical tolerance; the known constant-term VIF version difference is recorded separately, while predictor VIFs match.