# Known Issues and Resolutions

## Issue 1: TensorFlow GPU Support on Native Windows

**Date Identified:** 2026-11-28 21:42 UTC  
**Phase:** Phase 0 (CP0)  
**Severity:** Critical - Blocks LSTM training with GPU acceleration

### Problem
TensorFlow >= 2.11 dropped native CUDA GPU support on Windows. Even with NVIDIA GPU (RTX 3050 6GB) and CUDA/cuDNN installed, TensorFlow 2.22 cannot detect GPU on native Windows.

**Test Result:**
```python
tf.config.list_physical_devices('GPU')  # Returns: []
```

**TensorFlow Warning:**
```
TensorFlow GPU support is not available on native Windows for TensorFlow >= 2.11.
Please use WSL2 or the TensorFlow-DirectML plugin.
```

### Decision (2026-11-28 21:52 UTC)
**Resolution:** Migrate entire project to WSL2 for full CUDA GPU support.

**Rationale:**
- Long-term sustainability (TensorFlow will not restore native Windows CUDA support)
- Full CUDA compatibility for LSTM training
- Better Linux tooling for ML workflows
- Consistent with standard ML development environments

### Impact on Plan
- **Phase 0 extended:** WSL2 setup and environment migration now required before CP0 completion
- **No methodology changes:** All model specifications, evaluation protocols, and locked files unchanged
- **Compute budget unchanged:** 10 hours LSTM budget now feasible with GPU acceleration
- **Git workflow:** Repository accessible from WSL2 via `/mnt/e/...` path

### Migration Checklist
- [ ] WSL2 installed and Ubuntu/Debian distribution set up
- [ ] NVIDIA CUDA drivers for WSL2 installed
- [ ] Project repository accessible from WSL2
- [ ] Python 3.10+ and venv created in WSL2
- [ ] All packages from requirements.txt installed in WSL2 venv
- [ ] TensorFlow GPU detection verified in WSL2: `tf.config.list_physical_devices('GPU')` returns GPU
- [ ] Git configured in WSL2 (user.name, user.email)
- [ ] All locked input files verified accessible
- [ ] Phase 2 feature engineering code executable in WSL2
- [ ] Update CHANGELOG.md with migration completion
- [ ] Resume CP0 checkpoint after migration

### Rollback Plan
If WSL2 migration fails:
- Native Windows environment preserved (venv folder can be deleted)
- Fall back to Option 3: CPU-only LSTM training
- Adjust 10-hour budget or reduce LSTM scope per plan reduction priorities

---

## Future Issues
(This section will track any issues discovered in Phase 1 onwards)
