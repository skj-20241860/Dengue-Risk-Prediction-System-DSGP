# Sources Read for Phase 0

**Date:** 2026-11-28

## Documents Reviewed

### Phase 2 Feature Engineering Code
- **File:** `Feature_engineering.ipynb`
- **Status:** ✓ Located and read
- **Key findings:**
  - 26 features before PCA: 7 autoregressive lags, 15 rolling statistics (3 windows × 5 stats), velocity, acceleration, surge_ratio, national_cases_lag_1
  - 6 calendar features: fourier_sin1, fourier_cos1, fourier_sin2, fourier_cos2, monsoon_sw, monsoon_ne
  - PCA selects 7 components explaining 95.87% variance, reconstruction MSE 0.041349
  - Warm-up removal: first 52 weeks per district removed (26,832 → 25,480 rows)
  - Feature rows start at week_seq_id 53
  - Scaler and PCA fitted on year < 2026 only (24,414 training rows)

### Project Proposal Document (PP_Group_41.pdf)
- **Status:** ✗ Not found in repository
- **Note:** Plan references sections 10-13 for objectives and evaluation methodology

### Course Documents
- **CW_1_without_first_page.pdf:** ✗ Not found (plan states not needed for this stage)
- **Sample_SRS.pdf:** ✗ Not found (plan states not needed for this stage)

## Locked Input Files Located

All required locked input files are present in `data/processed/`:

1. ✓ `validated_weekly_cases.csv` (1.78 MB)
2. ✓ `phase2_pca_transformed_dataset.csv` (7.15 MB)
3. ✓ `phase2_pca_loadings.csv` (4.13 KB)
4. ✓ `phase2_covariance_matrix.csv` (13.78 KB)
5. ✓ `phase2_correlation_pairs.csv` (31.57 KB)
6. ✓ `phase2_component_selection.csv` (342 B)

## Action Items for Next Phases

1. Verify locked input file shapes and anchors (Phase 1)
2. Extract alignment convention from Phase 2 code (Phase 1)
3. Future-perturbation test to confirm no leakage (Phase 1)
4. Install missing packages: scikit-learn, statsmodels, lightgbm, tensorflow (Phase 0)
