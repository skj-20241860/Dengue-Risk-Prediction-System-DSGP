# Component 1: Model Benchmarking Checklist (Seasonal Naive to LSTM)

**Project:** DSGP, Dengue Weekly Case Prediction System
**Component:** 1, Weekly Case Forecasting Engine
**Stage:** Model benchmarking, simple models first, LSTM last (LSTM is the final target model)
**Written:** 2026-11-29
**Audience:** the coding agent working in this project folder

---

## 0. How to work through this file

1. Work top to bottom. Tick a box only when its **Done when** line is true and there is evidence (a file path or test output).
2. **Locked files** (section 2) must never be modified. If one looks wrong, write the issue to `docs/issues.md` and ask the user. Do not fix it silently.
3. **No assumptions.** If something this file does not state cannot be answered from the project files, stop and ask the user (triggers in section 9).
4. Keep `CHANGELOG.md`. One entry per change: date, what changed, files touched, how to roll back.
5. Commit to git after every phase and tag it (`bench-<phase>`). Never rewrite history. Never overwrite a results file; write a new version (`_v2`).
6. Hard checkpoints (stop and wait for the user): **CP0** (end of Phase 0), **CP1** (end of Phase 1), **CP-FREEZE** (start of Phase 10).
7. **The 2026 test data is not scored until CP-FREEZE is approved.** Phases 3 to 9 run on CV origins only.

## 1. Context and locked decisions

- **Task:** direct weekly forecasts y(t+h) for h = 1, 2, 3, 4, per reporting unit.
- **Units:** 26 reporting units (25 districts + Kalmunai). **District level only.** MOH was removed from the project on 2026-11-27, so do not build MOH-level models even though PP_Group_41.pdf still mentions MOH.
- **Out of scope for Component 1:** weather variables (INV-04), nowcasting, risk or alert labels, any API.
- **Governance:** INV-01, zero future leakage. Every scaler and PCA is fitted on training rows only.
- **Test:** 2026 wk1 to wk41, scored once per model, hyperparameters frozen.
- **Sources to read first:**
  - `PP_Group_41.pdf`: sections 10 to 13 (aim, objectives, evaluation methodology 13.2.3, software 13.3.3).
  - The Phase 2 spec and the Phase 2 feature-engineering code in this folder.
  - `CW_1_without_first_page.pdf` and `Sample_SRS.pdf` are not needed for this stage.

### Ladder at a glance

| Rung | Model | Feature sets | Refit cadence |
|---|---|---|---|
| R0 | Persistence, seasonal naive, smoothed seasonal naive | none | every origin |
| R1 | SARIMA per district (log1p) | none | yearly + `extend()` |
| R2 | Ridge / ElasticNet (one model per horizon) | A and B | every origin |
| R3 | Random Forest | A and B | yearly |
| R4 | Gradient boosting (LightGBM) | A and B | yearly |
| R5 | MLP (optional) | A and B | yearly |
| R6 | LSTM (two variants) | sequences of A-type and B-type inputs | yearly |

- **Feature set A:** 7 PCs + 6 calendar columns, with scaler and PCA refitted per fold.
- **Feature set B:** the raw pre-PCA features exactly as the Phase 2 code produces them + 6 calendar columns.
- **Calendar columns:** `fourier_sin1`, `fourier_cos1`, `fourier_sin2`, `fourier_cos2`, `monsoon_sw`, `monsoon_ne`.

## 2. Locked inputs (never modify)

| File | Expected |
|---|---|
| `validated_weekly_cases.csv` | 26,832 rows, 26 units x 1,032 weeks, columns include `validated_cases`, `is_imputed`; 49 imputed rows |
| `phase2_pca_transformed_dataset.csv` | 25,480 rows (26 x 980), `week_seq_id` 53 to 1032, 21 columns, no NaN |
| `phase2_pca_loadings.csv`, `phase2_covariance_matrix.csv`, `phase2_correlation_pairs.csv`, `phase2_component_selection.csv` | Phase 2 diagnostics, read-only |

**Anchors (week_seq_id):** 2006 wk52 = 1, 2007 wk1 = 2, **2025 wk52 = 991 (last training week)**, 2026 wk1 = 992, 2026 wk41 = 1032.

**Important:** the PC columns in `phase2_pca_transformed_dataset.csv` were fitted on all years up to 2025. They are valid only for the final train (up to 2025) vs test (2026) fit. **Do not use them inside CV folds before 2025.** Inside CV, rebuild PCs from the raw features with scaler and PCA refitted per fold (Phase 2 spec requirement).

## 3. Folder layout and config

```
src/        data.py  folds.py  features.py  metrics.py  forecast_log.py  compare.py  models/
tests/
configs/    config.yaml
forecasts/  <model>__<feature_set>__<target_scale>.parquet   (CSV fallback if parquet unavailable)
results/    cv_metrics.csv  cv_by_district.csv  cv_by_slice.csv  test2026_metrics.csv  hparams/  pca_refit_log.csv
models/     (final fits for the test run)
docs/       sources_read.md  issues.md  alignment.md  progress.md  ablation_pca_vs_raw.md  benchmark_report.md
CHANGELOG.md   requirements.txt
```

`configs/config.yaml` keys (fill from the phases below; leave `null` until set):

```yaml
horizons: [1, 2, 3, 4]
cv_step_weeks: 4
first_origin: null            # set at CP1
last_train_seq: 991
test_seq_range: [992, 1032]
refit_every_weeks: {cheap: 1_origin, expensive: 52}
pca_k: 7
target_scale_default: log1p
dev_window: null              # set at CP1
compute_budget_hours: {sarima: null, rf_gbm: null, lstm: null}   # set at CP0
top_burden_districts: null    # set in Phase 1
epidemic_week_rule: null      # set in Phase 1
seeds: null                   # set in Phase 9
```

---

## Phase 0: Orientation and environment (ends at CP0)

- [ ] Read the sources listed in section 1. List what was read in `docs/sources_read.md`.
- [ ] Locate the locked inputs. Record their paths in the config. If there is more than one candidate file for an input, **stop and ask**.
- [ ] Locate the Phase 2 feature-engineering code (notebook or script). It is required for set B and for per-fold PCA. If it is not found, **stop and ask**. Do **not** re-implement the features from the spec text.
- [ ] Check the environment: Python version, GPU availability, CPU count, RAM.
- [ ] Install and verify: pandas, numpy, scikit-learn, statsmodels, lightgbm (fallback: xgboost or HistGradientBoosting), tensorflow/Keras (PP_Group_41 section 13.3.3 lists TensorFlow; use it unless the user approves PyTorch), pyarrow, matplotlib. Pin versions in `requirements.txt`.
- [ ] Initialise git (or confirm it exists), create the layout, create `CHANGELOG.md`.
- [ ] **CP0:** report the environment and ask the user for a compute budget in hours for SARIMA, RF/GBM and LSTM. Write the answers to the config. **Wait.**

**Done when:** environment report written, budgets recorded, user has answered.

## Phase 1: Data audit and alignment (ends at CP1)

- [ ] Load `validated_weekly_cases.csv`. Assert: 26,832 rows; 26 units x 1,032 weeks; `week_seq_id` 1 to 1032; no nulls; 49 imputed rows (validated != raw); maximum 2,631 (Gampaha, 2017 wk28).
- [ ] Assert the anchors listed in section 2. **Use `week_seq_id` for every shift and window.** Never use calendar dates or ISO-week arithmetic.
- [ ] Load the PCA dataset. Assert: 25,480 rows; `week_seq_id` 53 to 1032; 21 columns; no NaN; on `year <= 2025` rows the PCs have mean about 0 and variance about equal to the training eigenvalues (fitted on training only).
- [ ] Compare the locked files with the current Phase 2 spec (feature count, 7-PC explained variance, reconstruction MSE <= 0.05). Log any mismatch in `docs/issues.md`. **Report, do not fix.**
- [ ] **Alignment audit (critical).** From the Phase 2 code, determine what `cases_lag_1`, `velocity`, the rolling windows and `national_cases_lag_1` mean relative to the row's `week_seq_id`. Define the row's **information cut-off week c** = the last `week_seq_id` whose cases enter any feature in that row. Targets are y(c+h) = `validated_cases` at (unit, week_seq_id c+h), looked up from the cases table, **not** shifted features. Write the convention to `docs/alignment.md`.
- [ ] **Future-perturbation test:** for at least 30 random (unit, row) pairs, replace `validated_cases` at weeks after c with random values, rebuild the raw features with the Phase 2 code, and assert that the row's features are unchanged. If this fails, **stop and ask**.
- [ ] Define the origin sets (identical for every model):
  - **CV origins:** every 4 weeks from `first_origin`, up to the last origin with c + 4 <= 991.
  - **Test origins:** every week with c from 991 to 1031. Score a (c, h) pair only if c + h <= 1032.
  - **`first_origin`:** propose a value. It must leave enough history for seasonal naive (52 weeks), SARIMA, and a minimum training set for the ML models. Features exist only from `week_seq_id` 53.
- [ ] Compute and save to the config: top-burden units (top 5 by total `validated_cases` over weeks <= 991) and the epidemic-week rule (national weekly total >= 90th percentile of weeks <= 991).
- [ ] Propose a **dev window** for hyperparameter tuning: a block of CV origins containing at least one high-incidence year, with training strictly before it. Give the rationale.
- [ ] **CP1:** present the alignment convention, `first_origin`, origin sets, dev window and slice definitions. **Wait for approval.**

**Done when:** `docs/alignment.md`, `docs/phase2_audit` notes and the config are filled, the perturbation test passes, the user approved at CP1.

## Phase 2: Harness

- [ ] `src/data.py`: loaders, `week_seq_id` shift helpers, target builder (y(c+h) lookups).
- [ ] `src/folds.py`: generate CV origins, test origins and the refit schedule. For each refit at week r, training rows are origins c with c + h <= r for each horizon h (**purge**). Cheap models refit at every origin; expensive models refit every 52 weeks. Predictions are still made at every 4-week origin.
- [ ] `src/features.py`:
  - Set B builder, wrapping the Phase 2 code.
  - Set A builder: fit `StandardScaler` + `PCA(k=7)` on the fold's training rows only, transform all rows, and append to `results/pca_refit_log.csv` (refit week, cumulative variance, reconstruction MSE).
  - District one-hot or ID helper.
- [ ] `src/metrics.py`: MAE, RMSE, sMAPE (0/0 term defined as 0; log how many such terms occur; sMAPE is secondary), skill vs seasonal naive = 1 - MAE_model / MAE_snaive. All metrics on the original case scale, per model, feature set, horizon, and slice.
- [ ] `src/forecast_log.py`: schema (Appendix A) and validator.
- [ ] `src/compare.py`: paired block bootstrap (block = calendar year of origin), 95% CI for the difference in MAE and RMSE between two models.
- [ ] Tests in `tests/`:
  - [ ] Future-perturbation on features, and on one model (predictions at origin c unchanged when data after c is altered).
  - [ ] Purge: no training target beyond the refit week in any fold.
  - [ ] Fold grid completeness (every origin x unit x horizon present).
  - [ ] Scaler and PCA fitted only on rows with `week_seq_id` <= refit week.
  - [ ] Seasonal naive forecast equals y(c+h-52).
  - [ ] Metric unit tests on toy data.
  - [ ] Validator rejects NaN, negative values, duplicate keys and missing grid cells.
- [ ] All tests pass. Commit and tag `bench-harness`.

**Done when:** all tests are green and committed.

## Phase 3: R0, seasonal naive family (CV origins only)

- [ ] Persistence: y_hat(c+h) = y(c).
- [ ] Seasonal naive: y_hat(c+h) = y(c+h-52).
- [ ] Smoothed seasonal naive: mean of y at weeks (c+h-52k+j) for k = 1..3 and j in {-1, 0, 1}. Where fewer than 3 years exist, use what is available and set `fallback=True`.
- [ ] Write forecast logs, validate, compute metrics, commit.

**Done when:** validated logs exist and a seasonal-naive MAE-by-horizon table exists (it is the reference for all skill scores).

## Phase 4: R1, SARIMA per unit (CV origins only)

- [ ] Timing probe: fit one SARIMAX (log1p target, seasonal period 52) on the highest-burden unit. Project total runtime = units x refits x fit time. If it exceeds the SARIMA budget, switch to **ARIMA + Fourier exogenous terms** (use the four Fourier columns) and log the decision.
- [ ] Order selection once on pre-dev data: small grid (p, q in 0..2; d in {0, 1}; P, Q in {0, 1}; D in {0, 1}), selected on a few representative units (top-burden and low-burden) by AIC. A shared order is acceptable if documented. Save to `results/hparams/sarima.json`.
- [ ] Refit yearly. Between refits, update with `results.extend()` (no re-estimation). Recursive forecasts for h = 1..4, back-transform with expm1, clip at 0.
- [ ] Failure handling: constant or all-zero training series, or non-convergence, fall back to seasonal naive for that unit-fold and set `fallback=True`. If more than 5% of fits fall back, **stop and ask**.
- [ ] Write logs, validate, compute metrics, commit.

**Done when:** validated log, fallback count reported, runtime recorded.

## Phase 5: R2, Ridge / ElasticNet (CV origins only)

- [ ] One model per horizon, pooled across units. Inputs: set A and set B, each + district one-hot. Standardise inside the fold.
- [ ] Run both target scales: `log1p` and `none` (raw). Keep both logs. Back-transform log1p with expm1 and clip at 0.
- [ ] Tune alpha and l1_ratio on the dev window with time-ordered inner splits (training strictly before validation). Save to `results/hparams/ridge.json`.
- [ ] Refit at every origin. Validate, compute metrics, commit.
- [ ] Write a short A vs B and log1p vs raw read-out to `docs/progress.md`.

**Done when:** four validated logs (A/B x log1p/raw) exist.

## Phase 6: R3, Random Forest (CV origins only)

- [ ] Sets A and B, with district one-hot, one model per horizon (or multi-output; document the choice). Use the better target scale from R2.
- [ ] Tune n_estimators, max_depth / min_samples_leaf, max_features on the dev window. Save to `results/hparams/rf.json`.
- [ ] Refit yearly. Validate, compute metrics, commit.

**Done when:** validated logs for set A and set B.

## Phase 7: R4, Gradient boosting (CV origins only)

- [ ] LightGBM (fallback: XGBoost or HistGradientBoosting). District as a categorical feature. Sets A and B.
- [ ] Compare objectives: (a) L2 on log1p target, (b) Poisson on raw counts. Tweedie is optional.
- [ ] Early stopping on the last 52 weeks of training origins (time-ordered, never random).
- [ ] Tune num_leaves, learning_rate, min_data_in_leaf, feature_fraction and L2 on the dev window. Save to `results/hparams/gbm.json`.
- [ ] Refit yearly. Validate, compute metrics, commit.
- [ ] Write the PCA vs raw ablation read-out for R2, R3 and R4 to `docs/ablation_pca_vs_raw.md` (the Phase 2 spec requires this ablation).

**Done when:** validated logs for both feature sets and both objectives; ablation read-out written.

## Phase 8: R5, MLP (optional)

- [ ] Run only if budget allows and the user has not asked to skip it. Small MLP on sets A and B, same protocol as R3. If skipped, record the reason in `CHANGELOG.md`.

## Phase 9: R6, LSTM (CV origins only)

- [ ] Budget check: projected runtime = refits x variants x window lengths x seeds x epochs x time per epoch. If it exceeds the LSTM budget, reduce in this order: seeds, window lengths, hyperparameter grid, then warm-start from the previous refit's weights. Log what was reduced.
- [ ] Sequence builder: per unit, windows of length L ending at cut-off week c. Windows must not cross warm-up or missing rows.
  - **LSTM-A:** each step = 7 PCs (per-refit PCA) + 6 calendar columns.
  - **LSTM-B:** each step = standardised log1p(`validated_cases`) (train statistics only) + 6 calendar columns.
  - Target: the 4-vector log1p y(c+1..c+4).
- [ ] Model: one global model. District embedding (default dim 8) concatenated with the last hidden state. Default: LSTM(64) -> Dropout(0.2) -> Dense(32, relu) -> Dense(4). Adam, MSE on log1p (Huber optional), batch 256, max 100 epochs, early stopping (patience 10) on the last 52 weeks of training origins.
- [ ] Tune on the dev window: L in {12, 26} (52 optional), units in {32, 64}, dropout. Save to `results/hparams/lstm.json`.
- [ ] At least 3 seeds (5 if budget allows). The ensemble prediction is the mean of seed predictions after back-transform and clipping. Save per-seed logs under `forecasts/lstm_<variant>/seed_<k>/`.
- [ ] Refit yearly. Save training curves, epochs used and runtime. Validate, compute metrics, commit.

**Done when:** validated CV logs for LSTM-A and LSTM-B, seeds and runtime recorded.

## Phase 10: Freeze, 2026 test, consolidation

- [ ] **CP-FREEZE:** list every frozen hyperparameter file in `results/hparams/`, confirm no 2026 data was used in tuning, early stopping or scaling, and ask the user to approve the test run. **Wait.**
- [ ] After approval, run each frozen model **once** on the test origins (final fit on rows with targets <= 991; SARIMA extended through 2026 without re-estimation). Write logs and validate.
- [ ] Build `results/cv_metrics.csv` and `results/test2026_metrics.csv` (model x feature set x target scale x horizon: MAE, RMSE, sMAPE, skill; all CV origins and non-dev CV origins).
- [ ] Build `results/cv_by_district.csv` and `results/cv_by_slice.csv`: top-burden vs rest; epidemic vs non-epidemic weeks; imputed targets included vs excluded.
- [ ] Comparisons: each rung vs the best simpler rung with the block-bootstrap CI. Build the "earns its complexity" table: a rung earns it if it beats the best simpler rung on MAE and RMSE at 3 or more of the 4 horizons in CV.
- [ ] Plots (PNG): MAE by horizon per rung (CV and test); skill vs seasonal naive; actual vs forecast at h = 1 and h = 4 for Colombo and Gampaha across 2026; error by unit; PCA vs raw ablation.
- [ ] Write `docs/benchmark_report.md`: summary table; an honest statement on whether the LSTM beats gradient boosting; limitations (one epidemic season in the test set, under-reported final weeks, no nowcasting, imputed targets); reproducibility (commit hash, seeds, library versions, refit cadence and how it differs from per-fold refit in the Phase 2 spec).
- [ ] Export the best model's and the LSTM's test-origin forecasts to `forecasts/component1_final/` in the forecast-log schema, as the interface for Components 2 and 3. Do not build an API.
- [ ] Update `CHANGELOG.md`, commit, tag `bench-final`, and tell the user the run is complete.

**Done when:** all tables, plots and the report exist, committed and tagged.

---

## 9. Stop and ask the user when

- A locked file is missing, ambiguous, or its shape differs from section 2.
- The Phase 2 code cannot be found, or the alignment is unclear.
- Any leakage test fails. Do not patch around it.
- Projected runtime exceeds the budget even after the reductions in Phase 9.
- More than 5% of SARIMA fits fall back.
- A choice not covered here would change the methodology (targets, origin sets, feature sets, metrics, scope).
- A locked file would need to change.

## Appendix A: forecast log schema (one row per forecast)

| Column | Type | Notes |
|---|---|---|
| `model` | str | e.g. `seasonal_naive`, `sarima`, `ridge`, `rf`, `lgbm`, `lstm_A` |
| `feature_set` | str | `A`, `B`, or `none` |
| `target_scale` | str | `log1p` or `none` |
| `split` | str | `cv` or `test` |
| `refit_seq` | int | `week_seq_id` of the fit the forecast came from |
| `origin_seq` | int | information cut-off week c |
| `district` | str | reporting unit |
| `horizon` | int | 1 to 4 |
| `y_true` | float | looked up from `validated_cases` at c + h |
| `y_pred` | float | clipped at 0 |
| `is_imputed_target` | bool | from `is_imputed` at c + h |
| `fallback` | bool | true if a fallback model produced the value |

**Unique key:** (`model`, `feature_set`, `target_scale`, `split`, `origin_seq`, `district`, `horizon`).

## Appendix B: metric definitions

- **MAE** = mean(|y - y_hat|), **RMSE** = sqrt(mean((y - y_hat)^2)), both on the original scale.
- **sMAPE** = mean(2|y - y_hat| / (|y| + |y_hat|)), with the 0/0 term set to 0 and the count of such terms reported. Secondary metric because 13.5% of values are zero.
- **Skill vs seasonal naive** = 1 - MAE_model / MAE_seasonal_naive, per horizon.
- **Slices:** top-burden units (config), epidemic weeks (config rule), imputed targets included vs excluded.
