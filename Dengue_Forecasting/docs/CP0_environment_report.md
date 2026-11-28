# CP0: Environment Report and Compute Budget Request

**Date:** 2026-11-28  
**Phase:** 0 - Orientation and Environment Setup  
**Status:** Awaiting user approval and compute budget specification

---

## 1. System Environment

### Hardware
- **CPU:** 8 cores (AMD64 architecture)
- **RAM:** 11.7 GB total
- **GPU:** NVIDIA GeForce RTX 3050 6GB Laptop GPU (6144 MiB VRAM)
- **OS:** Windows 11

### Software
- **Python:** 3.14.7 (MSC v.1944 64 bit)
- **Shell:** Git Bash (POSIX sh)

### Currently Installed Packages
✓ pandas 3.0.5  
✓ numpy 2.5.2  
✓ pyarrow 26.0.1  
✓ matplotlib 3.11.1  
✓ seaborn 0.13.2  

### Packages to Install
✗ scikit-learn (required for ML models, StandardScaler, PCA per-fold refit)  
✗ statsmodels (required for SARIMA/ARIMA)  
✗ lightgbm (required for gradient boosting; fallback: xgboost or HistGradientBoosting)  
✗ tensorflow (required for LSTM; specified in PP_Group_41.pdf section 13.3.3)  
✗ joblib (required for model serialization)  
✗ psutil (optional, for monitoring)

**Action required:** Install packages via `pip install -r requirements.txt`

---

## 2. Project Structure Created

```
Dengue_Forecasting/
├── configs/
│   └── config.yaml          # Configuration with locked file paths
├── docs/
│   ├── sources_read.md      # Phase 2 code review documentation
│   ├── CP0_environment_report.md  # This file
│   └── (to be created: issues.md, alignment.md, progress.md, etc.)
├── src/                     # Source code modules (to be created in Phase 2)
├── tests/                   # Test suite (to be created in Phase 2)
├── forecasts/               # Model forecast logs
├── results/
│   └── hparams/            # Hyperparameter JSON files
├── models/                  # Final fitted models
├── data/
│   └── processed/          # Locked input files (verified present)
├── reports/figures/        # Visualizations from Phase 1 & 2
├── CHANGELOG.md            # Change tracking
└── requirements.txt        # Pinned dependencies
```

---

## 3. Locked Input Files Verification

All required files located in `data/processed/`:

| File | Size | Status |
|------|------|--------|
| `validated_weekly_cases.csv` | 1.78 MB | ✓ Present |
| `phase2_pca_transformed_dataset.csv` | 7.15 MB | ✓ Present |
| `phase2_pca_loadings.csv` | 4.13 KB | ✓ Present |
| `phase2_covariance_matrix.csv` | 13.78 KB | ✓ Present |
| `phase2_correlation_pairs.csv` | 31.57 KB | ✓ Present |
| `phase2_component_selection.csv` | 342 B | ✓ Present |
| `phase2_scaler.pkl` | 1.85 KB | ✓ Present |
| `phase2_pca.pkl` | 2.78 KB | ✓ Present |

**Shape verification will occur in Phase 1.**

---

## 4. Phase 2 Feature Engineering Code

**File:** `Feature_engineering.ipynb`  
**Status:** ✓ Located and reviewed

### Key Findings:
- **26 raw features** before PCA:
  - 7 autoregressive lags: `cases_lag_{1,2,3,4,8,12,52}`
  - 15 rolling statistics: 3 windows (4w, 8w, 12w) × 5 stats (mean, std, min, max, median)
  - 3 dynamics: `velocity`, `acceleration`, `surge_ratio`
  - 1 spatial: `national_cases_lag_1`

- **6 calendar features** (bypass PCA):
  - Fourier: `fourier_sin1`, `fourier_cos1`, `fourier_sin2`, `fourier_cos2`
  - Monsoons: `monsoon_sw`, `monsoon_ne`

- **PCA configuration:**
  - Selected components: 7 (explaining 95.87% variance)
  - Reconstruction MSE: 0.041349 (threshold: ≤0.05)
  - Fitted on training data only (year < 2026)

- **Data dimensions:**
  - Original: 26,832 rows (26 districts × 1,032 weeks)
  - After warm-up: 25,480 rows (starts at week_seq_id 53)
  - Training subset: 24,414 rows (year < 2026)

- **Alignment convention (preliminary):**
  - All lags use `.shift()` on district groups
  - Rolling windows apply to `.shift(1)` to avoid current-week leakage
  - Cut-off week **c** appears to be the row's `week_seq_id`
  - **Requires Phase 1 verification via alignment audit and perturbation test**

---

## 5. Source Documents Status

### Available
✓ `Feature_engineering.ipynb` - Phase 2 feature engineering (reviewed)  
✓ `EDA_Cleaning.ipynb` - Phase 1 data validation and cleaning  
✓ `plan.md` - Complete benchmarking checklist

### Not Found
✗ `PP_Group_41.pdf` - Project proposal (sections 10-13 needed for objectives, evaluation methodology)  
✗ `CW_1_without_first_page.pdf` - Course document (plan states not needed)  
✗ `Sample_SRS.pdf` - SRS template (plan states not needed)

**Note:** Proceeding without PP_Group_41.pdf based on plan.md specifications and Phase 2 code.

---

## 6. Git Repository Status

- **Branch:** component-1
- **Status:** Clean working tree, up to date with origin
- **Remote:** origin/component-1
- **Ready for commits:** Yes

---

## 7. Compute Budget Estimation Context

The plan requires compute budget estimates for three model families. Here's the context for estimation:

### Dataset Scale
- **CV origins:** Every 4 weeks from `first_origin` to last origin where c+4 ≤ 991
  - Approximate: ~230 origins (depends on `first_origin`, to be set in Phase 1)
- **Test origins:** Every week from 991 to 1031 = 41 origins
- **Units:** 26 districts
- **Horizons:** 4 (h=1,2,3,4)
- **Total forecast points (CV):** ~230 origins × 26 districts × 4 horizons = ~23,920

### Model Families Requiring Budgets

#### A. SARIMA (or ARIMA + Fourier)
- **Refit cadence:** Yearly (52 weeks)
- **Fits needed:** ~26 districts × ~5 refits (2007-2025) × 4 CV folds = ~520 fits
- **Per-fit time:** Unknown (needs timing probe in Phase 4)
- **Complexity:** Seasonal period 52, grid search over (p,q,P,Q,d,D)
- **Fallback:** ARIMA with Fourier exogenous if SARIMA too slow

**Question 1:** Maximum hours you're willing to allocate for SARIMA hyperparameter tuning and CV fitting?

#### B. Random Forest + Gradient Boosting (LightGBM)
- **Refit cadence:** Yearly (52 weeks)
- **Models:** 2 algorithms × 2 feature sets (A, B) × 4 horizons = 16 model configurations
- **Fits per config:** ~5 yearly refits in CV
- **Training data per fit:** Growing window, max ~24,000 rows
- **GPU acceleration:** Available for LightGBM (CUDA), not for RandomForest

**Question 2:** Maximum hours you're willing to allocate for RF + GBM hyperparameter tuning and CV fitting?

#### C. LSTM
- **Refit cadence:** Yearly (52 weeks)
- **Variants:** 2 (LSTM-A with PCs, LSTM-B with raw log1p cases)
- **Seeds:** 3-5 per variant (ensemble required)
- **Fits:** 2 variants × 5 seeds × 5 yearly refits = 50 training runs
- **Window lengths:** 2-3 to tune (12, 26, possibly 52 weeks)
- **Epochs:** Max 100 with early stopping
- **GPU:** Available (RTX 3050 6GB) - will significantly accelerate training

**Question 3:** Maximum hours you're willing to allocate for LSTM hyperparameter tuning and CV fitting?

### Budget Reduction Options (if needed)
The plan specifies reduction priority for LSTM:
1. Reduce seeds (5→3)
2. Reduce window lengths (drop 52-week)
3. Reduce hyperparameter grid
4. Warm-start from previous refit weights

---

## 8. CP0 Checkpoint - Approval Required

### Items for User Decision:

**1. Package Installation**
   - Approve installation of requirements.txt packages?
   - Any package version constraints or preferences?

**2. Compute Budget Hours**
   Please specify maximum hours for:
   - **SARIMA family:** _____ hours
   - **RF + GBM:** _____ hours  
   - **LSTM:** _____ hours

**3. Missing Documentation**
   - Proceed without PP_Group_41.pdf, using plan.md specifications?
   - Any additional documentation to review?

**4. GPU Usage**
   - Approve use of RTX 3050 GPU for TensorFlow (LSTM) and LightGBM training?

---

## 9. Next Steps After CP0 Approval

1. Install packages from requirements.txt
2. Verify GPU setup with TensorFlow
3. Record compute budgets in config.yaml
4. Commit Phase 0 initialization (tag: `bench-phase0`)
5. Begin Phase 1: Data audit and alignment verification

---

**Phase 0 Checklist Status:**
- [x] Read sources (Phase 2 code)
- [x] Locate locked inputs
- [x] Locate Phase 2 feature-engineering code
- [x] Check environment (CPU, GPU, RAM, Python)
- [x] Create requirements.txt with pinned versions
- [x] Initialize folder structure
- [x] Create CHANGELOG.md
- [ ] **CP0: User approval and compute budget specification** ⬅️ **WAITING**

