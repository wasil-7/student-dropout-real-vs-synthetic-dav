# Student Dropout Analytics: Real vs. Synthetic Tabular Data Benchmark

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![SDV](https://img.shields.io/badge/SDV-2.2.0_GaussianCopula-EA580C)
![Power BI](https://img.shields.io/badge/Power_BI-DAX_Verified-F2C811?logo=powerbi&logoColor=black)
![Dataset](https://img.shields.io/badge/Dataset-UCI_%23697_(4%2C424_Rows)-2563EB)
![Reproducibility](https://img.shields.io/badge/Seed-42-009E73)

An end-to-end statistical and machine learning benchmark evaluating how faithfully **Gaussian Copula synthetic tabular data** preserves distributions, correlation structure, subgroup risk signals, and downstream predictive utility on higher-education student retention records (*Predict Students' Dropout and Academic Success*, [UCI #697](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)).

---

## Key Benchmark Findings

| Metric | Real (`N = 4,424`) | Synthetic (`N = 4,424`) | Combined (`N = 8,848`) | Takeaway |
| :--- | ---: | ---: | ---: | :--- |
| **Avg 1st Sem Grade** | `10.6408` | `10.5087` | `10.5748` | Close mean parity |
| **Avg 2nd Sem Grade** | `10.2302` | `12.3716` | `11.3009` | Beta marginal shifts upward (`KS = 0.4670`) |
| **SD 2nd Sem Grade** | `5.2108` | `6.8279` | `6.1667` | Wider synthetic & pooled dispersion |
| **Dropout Rate %** | `32.12%` | `33.11%` | `32.62%` | Marginal class balance preserved (`p = 0.5798`) |
| **Exact Real-Row Copies** | — | `0 / 4,424 (0.00%)` | — | Complete record-level privacy novelty |
| **RF Holdout Accuracy** | `75.93%` (TRTR) | `62.15%` (TSTR) | — | `-13.78 pp` utility drop on unseen real test data |

- **Strong Categorical & Entry-Score Fidelity:** All `19` categorical features pass Chi-square independence (`p > 0.24`, `Scholarship holder p = 0.9607`) and unimodal `Admission grade` aligns tightly (`KS = 0.0545`, Mann-Whitney `p = 0.153`).
- **Bimodal Grade & Risk Attenuation:** Single parametric Beta marginals turn zero-inflated semester grades (`0` vs. `10–18.9`) into a U-shaped density and halve tuition-arrears dropout risk (`86.6%` Real vs. `44.1%` Synthetic).
- **Pooling Guidance:** Combining Real and Synthetic data (`Data_Source`) halves marginal offsets (`MAE = 0.0308`) but masks `1st sem grade` IQR outliers (`16.41% → 0.00%`), requiring stratified slicing in BI and modeling.

---

## Visual Highlights

### 1. Three-Way Distribution Overlays (KDE)
Unimodal entry metrics (`Admission grade`, `Age at enrollment`) align across all three cohorts, while zero-inflated semester grades exhibit U-shaped Beta smoothing in the synthetic cohort.

![Three-Way Distribution Overlays](github_cohorts/member_1_wasil/visualizations/Comparative/comp_01_threeway_distributions.png)

### 2. Correlation Structure & Absolute Drift (`MAE = 0.0602`)
Pairwise academic couplings remain intact (`Admission–Previous grade r = 0.58` identical; `1st–2nd sem approved r = 0.90` vs. `0.83`), with `max |diff| = 0.1707`.

![Pearson Correlation Heatmaps and Drift](github_cohorts/member_1_wasil/visualizations/Comparative/q04_correlation_heatmaps_diff.png)

### 3. Manifold Geometry (2D PCA) & Predictive Utility (Random Forest)
Standardized 2D PCA (`46.58%` cumulative variance) aligns along PC1 (`0.000` vs. `+0.051` centroid), while out-of-sample Random Forest accuracy drops from **`75.93%` (TRTR)** to **`62.15%` (TSTR)** as `Tuition fees up to date` importance falls (`0.0495 → 0.0096`).

| 2D PCA Projection (`Real` vs. `Synthetic`) | Top-10 Random Forest Predictors (`TRTR` vs. `TSTR`) |
| :---: | :---: |
| ![2D PCA Projection](github_cohorts/member_2_ahmad/member_2_ahmad/visualizations/Combined/adv_02_pca_2d_projection.png) | ![Random Forest Feature Importance](github_cohorts/member_2_ahmad/member_2_ahmad/visualizations/Combined/adv_03_rf_feature_importance.png) |

### 4. Interactive Power BI Comparison Dashboard
All Python metrics are cross-verified identically (`0` discrepancy) across a 4-page Power BI Desktop workbook (`Real`, `Synthetic`, `Combined`, `Comparison`) with 6 DAX KPIs and live `Data_Source`, `Target`, and `Scholarship` slicers.

![Power BI Comparison Dashboard](docs/powerbi_comparison_dashboard.png)

---

## Pipeline Architecture

1. **Exploration & Preprocessing (`01_exploration_preprocessing.ipynb`):** Null/duplicate audit (`0` nulls, `0` duplicates), coded categorical standardization, P99 tail capping (`Age` `50`, evaluations `21`/`19`; `0` rows deleted), and engineering of `total_approved_units` and `sem_grade_avg`.
2. **Synthetic Data Generation (`02_synthetic_generation.ipynb`):** `sdv 2.2.0` `GaussianCopulaSynthesizer` (`RANDOM_SEED = 42`, `default_distribution="beta"`) fit strictly on the 37 base columns, followed by `[min, max]` clipping, integer rounding, `approved <= enrolled` clamping, zero-grade consistency, and deterministic recomputation of derived attributes.
3. **Quality Evaluation (`03_quality_evaluation.ipynb`):** Full numerical descriptive statistics, KDE/violin/heatmap overlays, KS & Chi-square tests, and exact-row privacy audit (`0.00%` copies).
4. **Three-Scenario Parity & Comparative Synthesis (`04_scenarios_1_to_3.ipynb`, `06_comparative_analysis.ipynb`):** Locked-axis univariate, bivariate, multivariate, OLS grade regression, and pooled dilution analysis.
5. **Advanced Statistical & ML Analysis (`05_advanced_analysis.ipynb`):** Mann-Whitney U + Rank-Biserial effect sizes, 2D PCA projection, and Random Forest `TRTR` vs. `TSTR` utility benchmarking.
6. **Interactive BI Layer (`powerbi/`):** 4-page Power BI `.pbix` workbook with `STDEV.S`-verified DAX KPIs and PDF export.

---

## Repository Structure

```text
├── docs/
│   └── powerbi_comparison_dashboard.png
├── github_cohorts/
│   ├── member_1_wasil/      # Preprocessing, SDV synthesis, quality eval & 3-way synthesis (NBs 01–03, 06 + datasets)
│   ├── member_2_ahmad/      # Scenarios 1–3 parity & advanced stats/ML (NBs 04–05 + 31 scenario/ML plots)
│   └── member_3_armughan/   # 4-page Power BI .pbix, DAX PDF export, technical report & presentation deck
└── README.md
```

---

## Quick Start

```powershell
# 1. Install core dependencies (Python 3.12+)
python -m pip install pandas numpy sdv scipy scikit-learn matplotlib seaborn jupyter

# 2. Run notebooks sequentially from github_cohorts/member_1_wasil/notebooks/ (01–03, 06)
#    and github_cohorts/member_2_ahmad/member_2_ahmad/notebooks/ (04–05)
python -m nbconvert --to notebook --execute --inplace 01_exploration_preprocessing.ipynb
```

To inspect the interactive dashboards, open `github_cohorts/member_3_armughan/member_3_armughan/powerbi/24i-2626_24i-2551_24i-2548_dashboard.pbix` in **Microsoft Power BI Desktop**.

---

## Contributors

- **Wasil Kayani** ([@wasil-7](https://github.com/wasil-7)) — Data preprocessing, SDV Gaussian Copula synthesis, quality evaluation, and comparative synthesis
- **Muhammad Ahmad** ([@ahmadstone](https://github.com/ahmadstone)) — Three-scenario parity analysis, hypothesis testing, 2D PCA, and Random Forest benchmarking
- **Armughan Bakhshi** ([@Armubakh](https://github.com/Armubakh)) — Power BI dashboards, DAX verification layer, technical report, and presentation
