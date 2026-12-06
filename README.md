# Real vs. Synthetic Tabular Data Benchmark: Student Dropout & Academic Success

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![SDV](https://img.shields.io/badge/SDV-2.2.0%20GaussianCopula-009E73)](https://docs.sdv.dev/sdv)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.9.1-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboards-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Dataset](https://img.shields.io/badge/UCI%20ML%20Repository-%23697-141B4D)](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)

An end-to-end statistical, visual, and machine learning evaluation of **Gaussian Copula synthetic tabular data** against **4,424 real higher-education student records** ([UCI Dataset #697](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)) across three analytical cohorts: **Real** (`4,424`), **Synthetic** (`4,424`), and **Combined** (`8,848`), paired with a synchronized 4-page **Power BI** chuzz dashboard suite.

---

## Key Findings at a Glance

| Evaluation Dimension | Real (`N = 4,424`) | Synthetic (`N = 4,424`) | Combined (`N = 8,848`) | Takeaway |
| :--- | :---: | :---: | :---: | :--- |
| **Record-Level Privacy** | — | **0.00% copies** (`0 / 4,424`) | — | Zero exact real-row memorization |
| **Categorical Fidelity (19 cols)** | `49.93%` Graduate | `49.43%` Graduate | `49.68%` Graduate | All 19 pass Chi-square ($p > 0.24$; `Scholarship` $p = 0.961$) |
| **Unimodal Entry Score (`Admission`)** | `126.98` (SD `14.48`) | `126.92` (SD `14.24`) | `126.95` (SD `14.36`) | Tight alignment (`KS = 0.0545`, Mann-Whitney $p = 0.153$) |
| **Zero-Inflated `2nd Sem Grade`** | `10.23` (SD `5.21`) | `12.37` (SD `6.83`) | `11.30` (SD `6.17`) | Beta marginals turn bimodal grades U-shaped (`KS = 0.4670`) |
| **9-Variable Correlation MAE** | Baseline | `0.0602` (`max = 0.171`) | `0.0308` | Macro linear couplings preserved (`Admit–Prev` $r = 0.58$) |
| **Unpaid-Tuition Dropout Rate** | **86.6%** | **44.1%** | **66.1%** | Conditional subgroup risk attenuates by `42.5 pp` |
| **Random Forest Holdout Accuracy** | **75.93%** (`TRTR`) | **62.15%** (`TSTR`) | — | `-13.78 pp` drop when training on synthetic data |

---

## Visual Highlights

### 1. Three-Way Density Comparison (`Real` vs. `Synthetic` vs. `Combined`)
Parametric `Beta` marginals reproduce unimodal entry scores (`Admission grade`, `Age at enrollment`) closely, while turning zero-inflated bimodal semester grades (`0` vs. `10–18.9`) into a U-shaped curve that pools into a hybrid multimodal distribution when combined.

![Three-Way Distribution Overlays](github_cohorts/member_1_wasil/visualizations/Comparative/comp_01_threeway_distributions.png)

### 2. Correlation Preservation & Absolute Drift
Pairwise academic couplings remain strongly aligned across the 9 core numerical attributes (upper-triangle **MAE = `0.0602`**), keeping `Admission grade ↔ Previous qualification grade` identical at `r = 0.58`.

![Correlation Structure and Absolute Drift](github_cohorts/member_1_wasil/visualizations/Comparative/q04_correlation_heatmaps_diff.png)

### 3. 2D PCA Manifold Overlap (`46.58%` Explained Variance)
Standardizing all 18 base numerical features shows Real and Synthetic point clouds aligning along **PC1 (`34.13%`)** (`0.000` vs. `+0.051` centroid), with a modest shift along **PC2 (`12.44%`)** (`0.000` vs. `-1.338`) driven by integer rounding on sparse unassessed-unit counts.

![2D PCA Projection](github_cohorts/member_2_ahmad/member_2_ahmad/visualizations/Combined/adv_02_pca_2d_projection.png)

### 4. Downstream ML Utility (`TRTR` vs. `TSTR` Random Forest)
Both Random Forest classifiers rank 1st/2nd-semester approved units and grades as top predictors of `Target` (`Graduate` / `Enrolled` / `Dropout`), yet synthetic training loses **13.78 pp** holdout accuracy on real students (`75.93%` → `62.15%`) largely because `Tuition fees up to date` importance drops from `0.0495` to `0.0096`.

![Random Forest Feature Importance](github_cohorts/member_2_ahmad/member_2_ahmad/visualizations/Combined/adv_03_rf_feature_importance.png)

---

## Pipeline & Methodology

1. **Preprocessing (`01_exploration_preprocessing.ipynb`):**
   - Audited `4,424 × 37` raw records (`0` missing cells, `0` exact duplicates); standardized headers and mapped 18 integer-coded categoricals to domain strings.
   - Retained all `718` (Sem 1) and `870` (Sem 2) zero-grade records (`100%` correspond to `approved == 0`), applied 99th-percentile winsorization (`43` rows each on `Age` capped at `50`, evaluations at `21`/`19`), and engineered `total_approved_units` and `sem_grade_avg`.
2. **Synthetic Generation (`02_synthetic_generation.ipynb`):**
   - Trained `sdv.single_table.GaussianCopulaSynthesizer` (`sdv 2.2.0`, `RANDOM_SEED = 42`, `default_distribution="beta"`) strictly on the 37 cleaned base columns.
   - Applied post-generation domain constraints (`approved <= enrolled` clamped on `1,267`/`1,242` rows; `grade = 0.0` forced when `approved == 0` on `754`/`789` rows) before deterministically recomputing derived features.
3. **Quality, Scenarios & Advanced Analysis (`03`–`06`):**
   - Evaluated **Kolmogorov–Smirnov** & **Chi-square** tests, parity-locked **Scenario 1 (Real)**, **Scenario 2 (Synthetic)**, and **Scenario 3 (Combined)** dashboards, **Mann-Whitney U** effect sizes, **2D PCA**, **OLS grade regression** (`Real` $R^2=0.701$, `Synthetic` $R^2=0.547$, `Combined` $R^2=0.568$), and **Random Forest** feature importance.
4. **Power BI Interactive Suite (`24i-2626_24i-2551_24i-2548_dashboard.pbix`):**
   - 4 synchronized pages (`Real`, `Synthetic`, `Combined`, `Comparison`) with live `Data_Source`, `Target`, and `Scholarship holder` slicers and **6 verified DAX measures** (`STDEV.S` matching `pandas ddof=1`):

| DAX KPI Measure | Real | Synthetic | Combined |
| :--- | :---: | :---: | :---: |
| **Total Records** (`COUNTROWS`) | `4,424` | `4,424` | `8,848` |
| **Avg 1st Sem Grade** (`AVERAGE`) | `10.6408` | `10.5087` | `10.5748` |
| **Avg 2nd Sem Grade** (`AVERAGE`) | `10.2302` | `12.3716` | `11.3009` |
| **SD 2nd Sem Grade** (`STDEV.S`) | `5.2108` | `6.8279` | `6.1667` |
| **Median Age** (`MEDIAN`) | `20.0` | `19.0` | `20.0` |
| **Dropout Rate %** (`DIVIDE + CALCULATE`) | `32.12%` | `33.11%` | `32.62%` |

---

## Repository Structure

```text
├── README.md
└── github_cohorts/
    ├── member_1_wasil/
    │   ├── datasets/                  # raw_original.csv, cleaned_real.csv, synthetic.csv, combined.csv, DATASET_AND_METHODOLOGY.pdf
    │   ├── notebooks/                 # 01_exploration_preprocessing, 02_synthetic_generation, 03_quality_evaluation, 06_comparative_analysis
    │   └── visualizations/            # Real/prep_01 + Comparative/ (q01..04, comp_01..06)
    ├── member_2_ahmad/member_2_ahmad/
    │   ├── notebooks/                 # 04_scenarios_1_to_3, 05_advanced_analysis
    │   └── visualizations/            # Real/ (10), Synthetic/ (10), Combined/ (comb_01..08 + adv_01..03)
    └── member_3_armughan/member_3_armughan/
        ├── powerbi/                   # .pbix workbook & 4-page exported PDF
        ├── report/                    # Final technical report PDF
        └── presentation/              # 12-slide presentation deck (.pptx)
```

---

## Quickstart

```bash
pip install pandas numpy sdv==2.2.0 scipy scikit-learn matplotlib seaborn nbconvert
```

Execute the notebooks in order (`01` → `06`) with `RANDOM_SEED = 42`, or open the `.pbix` file in **Microsoft Power BI Desktop** and point the `combined.csv` source to `github_cohorts/member_1_wasil/datasets/combined.csv`.

---

## Contributors

- **[@wasil-7](https://github.com/wasil-7)** (Wasil Kayani) — Data cleaning, feature engineering, SDV Gaussian Copula synthesis, statistical quality evaluation & comparative synthesis
- **[@ahmadstone](https://github.com/ahmadstone)** (Muhammad Ahmad) — Parity-locked Real/Synthetic/Combined scenario analysis, hypothesis testing, 2D PCA & Random Forest evaluation
- **[@Armubakh](https://github.com/Armubakh)** (Armughan Bakhshi) — Power BI data model, DAX measures, interactive dashboards, technical report & presentation
