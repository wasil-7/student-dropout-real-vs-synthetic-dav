# Dataset Documentation & Synthetic Generation Methodology

**Project:** Real vs. Synthetic Data: Comparative Analysis and Visualization (DAV Lab Final Project — Fall 2026)  
**Group 5:** Wasil Kayani (`24i-2551`), Muhammad Ahmad (`24i-2548`), Armughan Bakhshi (`24i-2626`) | **Section:** BS-DS (DS-5B)  
**Submitted To:** Ma'am Sidra Fayyaz | **Date:** 06 December 2026  

---

## Part A: Dataset Documentation Page (Manual Section 1)

| Field | Verified Specification |
| :--- | :--- |
| **Title & Domain** | *Predict Students' Dropout and Academic Success* — Higher Education Academic Retention |
| **Source & Link** | UCI Machine Learning Repository (ID #697): https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success (Realinho et al., 2022) |
| **Purpose** | Model and compare student academic outcomes (`Dropout`, `Enrolled`, `Graduate`) across demographic, socioeconomic, financial, and semester curricular records. |
| **Record & Attribute Counts** | **4,424** raw records × **37** original attributes (`raw_original.csv` — immutable); **4,424 × 39** after cleaning & 2 derived features (`cleaned_real.csv` and `synthetic.csv`); **8,848 × 40** when pooled (`combined.csv`, adds `Data_Source`). |
| **Feature Breakdown** | **18** base numerical attributes (+ **2** derived = **20** numerical) and **19** categorical attributes (`18` coded domain features + `Target`), **0** missing values, **0** exact duplicate rows. |
| **Reason for Choosing Dataset** | Exceeds all manual minimums ($\ge 3,000$ rows, $\ge 10$ columns, $\ge 6$ numerical, $\ge 4$ categorical), mixes continuous grades, integer unit counts, macroeconomic rates, and sensitive socioeconomic flags—an ideal privacy-motivated benchmark for testing synthetic tabular data fidelity. |

### Complete Attribute Dictionary (37 Original + 2 Engineered + Provenance Tag)

| # | Attribute Name | Role / Type | Description & Valid Domain |
|---:|:---|:---|:---|
| 1 | `Marital status` | Categorical (6) | Student marital status (`Single`, `Married`, `Widower`, `Divorced`, `Facto Union`, `Legally Separated`). |
| 2 | `Application mode` | Categorical (18) | Administrative admission pathway code (`Code_1`..`Code_57`). |
| 3 | `Application order` | Categorical (8) | Preference order of chosen course (`Order_0`..`Order_9`). |
| 4 | `Course` | Categorical (17) | Undergraduate program (`Nursing`, `Management`, `Informatics Engineering`, etc.). |
| 5 | `Daytime/evening attendance` | Categorical (2) | Schedule type (`Daytime`, `Evening`; raw trailing `\t` cleaned). |
| 6 | `Previous qualification` | Categorical (17) | Prior educational level category (`Code_1`..`Code_43`). |
| 7 | `Previous qualification (grade)` | Numerical (float) | Grade of previous qualification on 0–200 scale (`[95.0, 190.0]`). |
| 8 | `Nationality` | Categorical (21) | Student nationality code (`Code_1`..`Code_109`; renamed from raw `Nacionality`). |
| 9–12 | `Mother's/Father's qual. & occ.` | Categorical (29–46) | Parental educational qualifications and occupation codes (`Code_*`). |
| 13 | `Admission grade` | Numerical (float) | University entry score on 0–200 scale (`[95.0, 190.0]`). |
| 14 | `Displaced` | Categorical (2) | Student lives away from home (`Yes`, `No`). |
| 15 | `Educational special needs` | Categorical (2) | Special educational needs indicator (`Yes`, `No`). |
| 16 | `Debtor` | Categorical (2) | Outstanding tuition/institutional debt flag (`Yes`, `No`). |
| 17 | `Tuition fees up to date` | Categorical (2) | Tuition fee payment compliance (`Yes`, `No`). |
| 18 | `Gender` | Categorical (2) | Student gender (`Female`, `Male`). |
| 19 | `Scholarship holder` | Categorical (2) | Recipient of institutional scholarship (`Yes`, `No`). |
| 20 | `Age at enrollment` | Numerical (int) | Age at enrollment in years (`[17, 70]` raw; capped at P99 `50` in cleaned). |
| 21 | `International` | Categorical (2) | International student indicator (`Yes`, `No`). |
| 22–27 | `Curricular units 1st sem (...)` | Numerical (5 int, 1 float) | 1st-semester counts (`credited`, `enrolled`, `evaluations` P99-capped `21`, `approved`, `without evaluations`) and mean `grade` (`[0, 20]`). |
| 28–33 | `Curricular units 2nd sem (...)` | Numerical (5 int, 1 float) | 2nd-semester counts (`credited`, `enrolled`, `evaluations` P99-capped `19`, `approved`, `without evaluations`) and mean `grade` (`[0, 20]`). |
| 34–36 | `Unemployment rate`, `Inflation rate`, `GDP` | Numerical (float) | Macroeconomic indicators at cohort enrollment (`%` rates and GDP index). |
| 37 | `Target` | Categorical (3) | Academic outcome (`Graduate`, `Enrolled`, `Dropout`). |
| 38 | `total_approved_units` *(Derived)* | Numerical (int) | `1st sem (approved) + 2nd sem (approved)` (`[0, 43]`). |
| 39 | `sem_grade_avg` *(Derived)* | Numerical (float) | `(1st sem (grade) + 2nd sem (grade)) / 2` (`[0, 18.284]`). |
| 40 | `Data_Source` *(Combined only)* | Categorical (2) | Provenance slicer label (`Real`, `Synthetic`) in `combined.csv`. |

### Analytical Questions Investigated
1. How strongly do semester grades and approved units separate `Dropout`, `Enrolled`, and `Graduate` students?
2. How strongly does tuition fee arrears (`Tuition fees up to date == No`) drive student dropout risk?
3. How does academic performance progress from Semester 1 to Semester 2 across outcome groups?
4. How faithfully does SDV `GaussianCopulaSynthesizer` preserve univariate distributions, categorical shares, and correlations?
5. When pooling `Real` and `Synthetic` records (`combined.csv`), which statistical properties remain stable and which subgroup or outlier signals dilute?

---

## Part B: Synthetic Data Generation Methodology Write-Up (Manual Section 3)

### 1. Method Chosen and Reason for Choosing It
We selected **`GaussianCopulaSynthesizer`** from the Synthetic Data Vault (`sdv 2.2.0`), an intermediate statistical-copula generative model.
- **Why it suits this dataset:** UCI #697 is a medium-sized (`4,424` rows), heterogeneous mixed-type educational table combining continuous skewed grades (`0–20`, `95–190`), discrete academic counts, macroeconomic indicators, and 19 nominal categories (`Gender`, `Course`, `Target`, etc.). Gaussian Copula decouples per-column marginal estimation from cross-column dependency modeling, making it fast, transparent, reproducible on CPU, and easy to audit mathematically without adversarial training instability.
- **Exclusion of baseline methods:** Bootstrap resampling was excluded as our generator because it duplicates actual student records verbatim (`>0%` privacy leakage), while independent column sampling was excluded because it destroys academic correlations (such as `1st sem grade` vs. `2nd sem grade`).

### 2. How Numerical and Categorical Columns Were Generated
The synthesizer was fit exclusively on the **37 cleaned base columns** (`18` `numerical` + `19` `categorical`) of `cleaned_real.csv`, intentionally holding out the 2 derived attributes (`total_approved_units`, `sem_grade_avg`) to prevent redundant collinearity during fitting:
- **Numerical Columns (18 attributes):** Each numerical column $X_j$ is fit to a parametric **Beta marginal distribution** (`default_distribution="beta"`), rescaled onto observed `[min, max]` domain support. During generation, sampled standard-normal quantiles are transformed through $F_j^{-1}(\Phi(Z_j))$ back into the column's original numerical scale.
- **Categorical Columns (19 attributes):** Nominal labels (`Target`, `Course`, `Tuition fees up to date`, `Code_*`, etc.) are transformed via SDV's `FrequencyEncoder` into cumulative probability intervals `[0, 1]` ordered by empirical category frequencies, mapped into latent Gaussian space during fitting, and inversely decoded back into exact valid category strings during sampling.

### 3. How Relationships Between Columns Were Preserved
- **Latent Multivariate Gaussian Correlation Matrix ($\Sigma$):** During fitting, SDV maps all 37 transformed variables onto standard normal scores $\mathbf{Z} = (\Phi^{-1}(F_1(X_1)), \dots, \Phi^{-1}(F_{37}(X_{37})))$ and estimates the $37 \times 37$ Pearson correlation matrix $\Sigma$. During sampling (`num_rows = 4,424`), joint correlated vectors $\mathbf{Z} \sim \mathcal{N}(\mathbf{0}, \Sigma)$ are drawn simultaneously, preserving monotonic cross-column couplings (e.g., `Admission grade` $\leftrightarrow$ `Previous qualification grade` $r = 0.58$; `1st sem` $\leftrightarrow$ `2nd sem` grades $r = 0.74$).
- **Exact Structural Identities for Derived Columns:** After domain constraint enforcement, `total_approved_units` and `sem_grade_avg` are deterministically recomputed from the synthetic base semester columns so 100% arithmetic consistency holds.

### 4. How Invalid Records Were Prevented
A four-stage validation pipeline guarantees zero impossible student records in `synthetic.csv`:
1. **Boundary Enforcement (`enforce_min_max_values=True`):** Explicit min/max clipping prevents negative ages, negative unit counts, entry scores outside `[95.0, 190.0]`, or semester grades outside `[0.0, 20.0]`.
2. **Integer Rounding & Type Casting (`enforce_rounding=True`):** All 11 base integer count/age attributes (`Age at enrollment`, credited, enrolled, evaluations, approved, without evaluations) are rounded to integers and cast strictly to `int`.
3. **Domain Logic Constraints:**
   - **Rule 1 (`approved <= enrolled`):** Clamped synthetic rows where copula noise produced more passed units than enrolled units (**1,267** Sem 1 rows and **1,242** Sem 2 rows adjusted).
   - **Rule 2 (`grade = 0.0` when `approved == 0`):** Zeroed semester grade averages whenever zero units were approved (**754** Sem 1 rows and **789** Sem 2 rows adjusted), matching the 100% verified domain invariant of the real cohort.
4. **Schema, Completeness & Privacy Assertions:** Automated `assert` checks verify identical column ordering (`39` columns), `4,424` rows, `0` NaN values, `0` unseen category labels across all 19 categoricals, and `0 / 4,424 (0.00%)` exact duplicates of real student rows.

### 5. Random Seed and Exact Parameters for Reproducibility
Running `02_synthetic_generation.ipynb` inside `24i-2626_24i-2551_24i-2548_DAV_Project/notebooks/` reproduces `synthetic.csv` deterministically (`SHA256 = 6d535cf068ff32a2155f3e54c62aacab01f9d1a892df85ad7035a018de643e80`) using these exact parameters:
- **Software Environment:** `Python 3.12.10`, `sdv == 2.2.0`, `numpy == 2.2.6`, `pandas == 2.3.3`
- **Random Seeds:** `RANDOM_SEED = 42` (`random.seed(42)`, `np.random.seed(42)` immediately before fitting and sampling)
- **Synthesizer Call:**
  ```python
  GaussianCopulaSynthesizer(
      metadata,                      # 18 'numerical' + 19 'categorical' base columns
      enforce_min_max_values=True,
      enforce_rounding=True,
      default_distribution="beta"
  )
  synthesizer.fit({"students": real_base})
  synth_raw = synthesizer.sample(num_rows=4424)["students"]
  ```
