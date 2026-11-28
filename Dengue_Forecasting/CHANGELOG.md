# Changelog

All notable changes to the Dengue Forecasting Component 1 benchmarking project.

## [2026-11-28] - Phase 0: Initialization

### Added
- Project directory structure: `docs/`, `src/`, `tests/`, `configs/`, `forecasts/`, `results/hparams/`, `models/`
- `docs/sources_read.md`: documentation of Phase 2 feature engineering code review
- `docs/CP0_environment_report.md`: comprehensive environment report
- `docs/issues.md`: issue tracking (TensorFlow GPU on Windows)
- `CHANGELOG.md`: this file
- `configs/config.yaml`: configuration with locked file paths and compute budgets
- `requirements.txt`: pinned package versions

### Environment Setup (Native Windows - Aborted)
- Created Python 3.14.7 virtual environment (venv)
- Installed: pandas 3.1.1, numpy 2.5.5, scikit-learn 1.9.1, statsmodels 0.15.0, lightgbm 4.7.0, tensorflow 2.22.0-rc1
- **ISSUE FOUND:** TensorFlow 2.22 cannot detect GPU on native Windows (requires WSL2 or DirectML)

### Decision at CP0 (2026-11-28 21:52 UTC)
- **Compute budgets approved:** SARIMA: 6h, RF+GBM: 4h, LSTM: 10h
- **Resolution:** Migrate to WSL2 for TensorFlow CUDA GPU support
- **Action:** Phase 0 extended to include WSL2 migration before proceeding to Phase 1

### Notes
- Phase 2 feature engineering code located: `Feature_engineering.ipynb`
- All locked input files verified present in `data/processed/`
- PDF source documents (PP_Group_41.pdf) not found in repository
- Native Windows venv can be deleted after WSL2 migration

### Rollback
- If WSL2 migration fails: delete `venv/` folder, revert to CPU-only LSTM training
