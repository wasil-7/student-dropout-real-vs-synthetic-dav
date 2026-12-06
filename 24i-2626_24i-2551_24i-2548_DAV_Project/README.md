# Real vs. Synthetic Data: Comparative Analysis and Visualization

**Course:** Data Analysis & Visualization Lab (Fall 2026) — National University of Computer and Emerging Sciences (FAST-NUCES)  
**Group:** Group 5 | **Program:** BS-DS | **Section:** DS-5B (Section B)  
**Submitted To:** Ma'am Sidra Fayyaz | **Date of Submission:** 06 December 2026  

---

## 1. Project Overview & Dataset Source
This repository evaluates how faithfully synthetic tabular student data generated via SDV **`GaussianCopulaSynthesizer`** (`RANDOM_SEED = 42`) reproduces distributions, bivariate correlations, subgroup dropout contrasts, and machine learning utility on the public UCI dataset:

- **Dataset:** *Predict Students' Dropout and Academic Success* (Realinho et al., 2022)
- **UCI ID & URL:** Dataset #697 — [https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success)
- **Dimensions:** `4,424` rows × `37` original attributes (`0` missing cells, `0` exact duplicate rows)
- **Cohorts Analyzed:**
  - **Scenario 1 (`Real`):** `datasets/cleaned_real.csv` (`4,424 × 39` after P99 outlier winsorization on 43 rows and 2 derived features: `total_approved_units`, `sem_grade_avg`)
  - **Scenario 2 (`Synthetic`):** `datasets/synthetic.csv` (`4,424 × 39`, `0.00%` exact real-row duplicates)
  - **Scenario 3 (`Combined`):** `datasets/combined.csv` (`8,848 × 40`, stacked with `Data_Source` slicer column)

---

## 2. Explicit 3-Member Work Division

| Member | Roll No. | GitHub Cohort Folder | Primary Responsibilities |
| :--- | :--- | :--- | :--- |
| **Wasil Kayani** | `24i-2551` | `github_cohorts/member_1_wasil/` | Exploration, preprocessing, 2 derived features, SDV synthesis, KS/Chi-square quality evaluation, comparative synthesis (`Notebooks 01, 02, 03, 06`), `datasets/`, `Real/prep_01`, `Comparative/` |
| **Muhammad Ahmad** | `24i-2548` | `github_cohorts/member_2_ahmad/` | Scenarios 1–3 parity analysis & 3 advanced tasks — Mann-Whitney U/Chi-square, 2D PCA, Random Forest (`Notebooks 04, 05`), `Real/` (`real_01..10`), `Synthetic/`, `Combined/` |
| **Armughan Bakhshi** | `24i-2626` | `github_cohorts/member_3_armughan/` | Power BI Desktop 4-page workbook (`24i-2626_24i-2551_24i-2548_dashboard.pbix`), 6 DAX KPIs, dashboard PDF export, final report PDF, and 12-slide `.pptx` presentation |

---

## 3. Submission Directory Structure (`24i-2626_24i-2551_24i-2548_DAV_Project/`)

```text
24i-2626_24i-2551_24i-2548_DAV_Project/
├── datasets/
│   ├── raw_original.csv                # Untouched UCI #697 raw CSV (SHA256 verified)
│   ├── cleaned_real.csv                # 4,424 x 39 cleaned real data (+ 2 derived cols)
│   ├── synthetic.csv                   # 4,424 x 39 SDV GaussianCopula synthetic data
│   ├── combined.csv                    # 8,848 x 40 Real + Synthetic with Data_Source
│   └── DATASET_AND_METHODOLOGY.md      # Manual Sec 1 Dataset Doc + Sec 3 5-Point Methodology
├── notebooks/
│   ├── 01_exploration_preprocessing.ipynb
│   ├── 02_synthetic_generation.ipynb
│   ├── 03_quality_evaluation.ipynb
│   ├── 04_scenarios_1_to_3.ipynb
│   ├── 05_advanced_analysis.ipynb
│   └── 06_comparative_analysis.ipynb
├── powerbi/
│   ├── 24i-2626_24i-2551_24i-2548_dashboard.pbix
│   └── 24i-2626_24i-2551_24i-2548_dashboard.pdf
├── visualizations/
│   ├── Real/                           # prep_01 + real_01..10 (11 PNGs)
│   ├── Synthetic/                      # synthetic_01..10 (10 PNGs)
│   ├── Combined/                       # comb_01..08 + adv_01..03 (11 PNGs)
│   └── Comparative/                    # q01..04 + comp_01..06 (10 PNGs)
├── report/
│   └── 24i-2626_24i-2551_24i-2548_Report.pdf
├── presentation/
│   └── 24i-2626_24i-2551_24i-2548_Presentation.pptx
└── README.md
```

---

## 4. Software Versions & Reproducibility Steps

- **Python:** `3.12.10`
- **Core Libraries:** `pandas==2.3.3`, `numpy==2.2.6`, `sdv==2.2.0`, `scipy==1.18.1`, `scikit-learn==1.9.1`, `matplotlib==3.11.2`, `seaborn==0.13.2`
- **BI Tool:** Microsoft Power BI Desktop (`2026.11`)

### How to Re-Run Python Notebooks (Exact Order `01` → `06`)
Run from inside `24i-2626_24i-2551_24i-2548_DAV_Project/notebooks/`:
```powershell
foreach ($nb in @(
  "01_exploration_preprocessing.ipynb",
  "02_synthetic_generation.ipynb",
  "03_quality_evaluation.ipynb",
  "04_scenarios_1_to_3.ipynb",
  "05_advanced_analysis.ipynb",
  "06_comparative_analysis.ipynb"
)) {
  python -m nbconvert --to notebook --execute --inplace $nb
}
```

### How to Open & Verify the Power BI Workbook
1. Open `powerbi/24i-2626_24i-2551_24i-2548_dashboard.pbix` in **Microsoft Power BI Desktop**.
2. If prompted for data source path after moving folders across machines, open **Transform Data → Data source settings** and point `combined.csv` to `datasets/combined.csv`, then click **Refresh**.
3. Verify the 4 pages (`Real`, `Synthetic`, `Combined`, `Comparison`) match Python benchmarks (`Real` 2nd-sem grade mean `10.2302` / Dropout `32.12%`; `Synthetic` `12.3716` / `33.11%`; `Combined` `11.3009` / `32.62%`).
