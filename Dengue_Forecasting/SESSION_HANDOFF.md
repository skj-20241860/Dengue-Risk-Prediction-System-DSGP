# SESSION HANDOFF: WSL2 Migration In Progress

**Last Updated:** 2026-11-28 22:05 UTC  
**Current Phase:** Phase 0 - WSL2 Migration (User Task)  
**Next Phase:** Phase 1 - Data Audit (Claude Task)  
**Branch:** component-1  
**Last Commit:** a390542 - Add WSL2 migration quick-start checklist

---

## 🔴 CRITICAL: READ THIS FIRST IN NEW SESSION

This project is at **CP0 (Checkpoint 0)** - the first mandatory stop point.

**Status:** User is completing WSL2 migration to enable TensorFlow GPU support. Claude is PAUSED until user reports GPU test results.

**What happened:** TensorFlow cannot see GPU on native Windows. User approved WSL2 migration for long-term sustainability.

---

## 📍 WHERE WE ARE

### Phase 0 Completed by Claude:
- ✅ Project structure created (`docs/`, `src/`, `tests/`, `configs/`, etc.)
- ✅ Phase 2 feature engineering code reviewed (`Feature_engineering.ipynb`)
- ✅ All 8 locked input files verified in `data/processed/`
- ✅ Compute budgets recorded in `configs/config.yaml`:
  - SARIMA: 6 hours
  - RF + GBM: 4 hours
  - LSTM: 10 hours
- ✅ WSL2 migration guide created
- ✅ All documentation committed to git

### Phase 0 In Progress by User:
- ⏳ Installing WSL2
- ⏳ Installing NVIDIA driver for WSL2
- ⏳ Setting up Python 3.11 environment in WSL2
- ⏳ Installing packages from requirements.txt
- ⏳ Running TensorFlow GPU detection test

### Waiting For:
User will return and say either:
1. **"WSL2 migration complete. GPU test passed."** + paste GPU test output
2. **"WSL2 migration issue: [problem description]"**

---

## 🎯 WHAT TO DO WHEN USER RETURNS

### If User Reports GPU Test SUCCESS:

```
User will say: "WSL2 migration complete. GPU test passed: [output]"
```

**Your immediate response:**

1. **Celebrate the success** (brief acknowledgment)
2. **Update CHANGELOG.md** - add migration completion entry
3. **Commit and tag:**
   ```bash
   git add CHANGELOG.md
   git commit -m "Phase 0 complete: WSL2 migration successful, GPU verified

   TensorFlow GPU test passed: 1 GPU detected (RTX 3050 6GB)
   Environment: WSL2 Ubuntu with Python 3.11
   Ready to proceed to Phase 1: Data audit and alignment

   Co-Authored-By: Claude Code <noreply@anthropic.com>"
   git tag bench-phase0
   ```
4. **Begin Phase 1 immediately** (see next section)

### If User Reports Problems:

Help debug using `docs/WSL2_migration_guide.md` troubleshooting section. Common issues:
- nvidia-smi not working → NVIDIA driver for WSL2 not installed
- Python version issues → Use deadsnakes PPA
- Package install failures → Install system dependencies (libhdf5-dev, etc.)

---

## 📋 PHASE 1: YOUR IMMEDIATE NEXT TASKS

**Phase 1 Goal:** Data audit and alignment verification → Reach CP1 for user approval

### Task Checklist (from plan.md):

#### 1. Load and Validate Locked Files
```bash
# In WSL2 with venv activated
cd /mnt/e/uni/3\ -\ Undergraduate\ \(1\)/Year\ 2/DSGP/component\ 1/Dengue-Risk-Prediction-System-DSGP/Dengue_Forecasting
source venv/bin/activate
```

Create `src/data.py` with loader functions, then validate:

**validated_weekly_cases.csv:**
- [ ] 26,832 rows (26 districts × 1,032 weeks)
- [ ] week_seq_id: 1 to 1032 (no gaps)
- [ ] No nulls
- [ ] 49 imputed rows (validated_cases != raw_cases)
- [ ] Maximum: 2,631 (Gampaha, 2017 wk28)

**Anchors to verify:**
- [ ] 2006 wk52 = week_seq_id 1
- [ ] 2007 wk1 = week_seq_id 2
- [ ] 2025 wk52 = week_seq_id 991 (last training week)
- [ ] 2026 wk1 = week_seq_id 992 (first test week)
- [ ] 2026 wk41 = week_seq_id 1032 (last test week)

**phase2_pca_transformed_dataset.csv:**
- [ ] 25,480 rows (26 districts × 980 weeks)
- [ ] week_seq_id: 53 to 1032 (warm-up removed)
- [ ] 21 columns (8 metadata + 6 calendar + 7 PCs)
- [ ] No NaN
- [ ] PCs on year <= 2025: mean ≈ 0, variance ≈ eigenvalues

#### 2. Alignment Audit (CRITICAL)

**Read `Feature_engineering.ipynb` carefully** and document in `docs/alignment.md`:

From the Phase 2 code we already reviewed:
- `cases_lag_1` = `.shift(1)` → uses week_seq_id - 1
- `cases_lag_52` = `.shift(52)` → uses week_seq_id - 52
- `velocity` = `shift(1) - shift(2)` → uses weeks (c-1) and (c-2)
- `roll_mean_4w` on `.shift(1).rolling(4)` → uses weeks (c-1) to (c-4)
- `national_cases_lag_1` = national total shifted 1 week

**Define cut-off week c:**
- For a row at week_seq_id w, what is the last week whose cases were used?
- Likely: c = w (the row represents forecasting FROM week w)
- Targets: y(c+h) for h=1,2,3,4 are validated_cases at week_seq_id = c+h

**Write this precisely in `docs/alignment.md`**

#### 3. Future-Perturbation Test

**Purpose:** Prove no information leakage from future into features

**Method:**
1. Pick 30 random (district, week_seq_id) pairs
2. For each pair with cut-off week c:
   - Save original features for that row
   - Replace validated_cases at weeks > c with random values
   - Re-run Phase 2 feature engineering code
   - Assert: features for that row are UNCHANGED
3. If ANY test fails → STOP and report to user

Create `tests/test_alignment.py` with this test.

#### 4. Define Origin Sets

**CV origins:**
- Every 4 weeks starting from `first_origin`
- Last origin: c where c + 4 <= 991
- Example: if first_origin = 105, then 105, 109, 113, ..., 987

**Test origins:**
- Every week from 991 to 1031
- 41 test origins total

**Propose first_origin:**
- Must leave ≥52 weeks for seasonal naive
- Must have features (week_seq_id ≥ 53)
- Recommend: week_seq_id 105 (1 year of features available)
- Rationale: 105 - 52 = 53 (exactly when features start)

Document in `docs/alignment.md`

#### 5. Compute Burden and Epidemic Stats

**Top 5 burden districts:**
- Sum validated_cases for each district where week_seq_id <= 991
- Take top 5
- Save to `configs/config.yaml` as `top_burden_districts`

**Epidemic week rule:**
- National weekly total (sum across districts) >= 90th percentile
- Compute on weeks <= 991 only
- Save threshold to `configs/config.yaml` as `epidemic_week_rule`

#### 6. Propose Dev Window

**Purpose:** Hyperparameter tuning subset

**Requirements:**
- Block of CV origins
- Contains at least one high-incidence year
- Training data strictly before it
- Example: origins 835-891 (year 2023, if it's high incidence)

**Provide rationale in `docs/alignment.md`**

#### 7. CP1 Checkpoint

**Create `docs/CP1_proposal.md` with:**
- Alignment convention summary
- first_origin proposal (e.g., 105) with rationale
- Dev window proposal with rationale
- Origin set sizes (CV origins count, test origins = 41)
- Top 5 burden districts
- Epidemic week threshold
- Perturbation test results (must PASS)

**Present to user and WAIT for approval**

---

## 📂 KEY FILES TO READ

### Already Created (Read These):
1. **`plan.md`** - Complete benchmarking checklist (YOUR BIBLE)
2. **`docs/sources_read.md`** - Phase 2 code review notes
3. **`configs/config.yaml`** - Configuration with compute budgets
4. **`Feature_engineering.ipynb`** - Phase 2 code (extract alignment)
5. **`docs/issues.md`** - TensorFlow GPU issue tracking

### You Will Create in Phase 1:
1. **`docs/alignment.md`** - Alignment convention, origin sets, proposals
2. **`src/data.py`** - Data loaders and week_seq_id helpers
3. **`tests/test_alignment.py`** - Future-perturbation test
4. **`docs/CP1_proposal.md`** - Phase 1 deliverables for user approval

---

## 🚫 CRITICAL RULES (from plan.md)

### Locked Files - NEVER MODIFY:
- `data/processed/validated_weekly_cases.csv`
- `data/processed/phase2_pca_transformed_dataset.csv`
- All other `phase2_*.csv` and `.pkl` files

**If locked file looks wrong:** Write to `docs/issues.md` and ask user. DO NOT FIX.

### No Assumptions:
If something is unclear, STOP and ask user. Do not guess.

### Git Workflow:
- Commit after every phase
- Tag each phase: `bench-phase1`, `bench-harness`, etc.
- Never rewrite history
- Never overwrite results files (create `_v2` instead)

### Checkpoints (MUST STOP):
- **CP0:** ✅ Complete (waiting for user GPU test)
- **CP1:** End of Phase 1 → Present alignment.md and proposals → WAIT
- **CP-FREEZE:** Before 2026 test → Present frozen hyperparameters → WAIT

---

## 🎯 IMMEDIATE NEXT STEPS IN NEW SESSION

1. **User will say:** "WSL2 migration complete. GPU test passed: [output]"
2. **You respond:** 
   - Acknowledge success
   - Update CHANGELOG.md
   - Commit and tag `bench-phase0`
   - Say: "Phase 0 complete! Beginning Phase 1: Data audit and alignment verification."
3. **Start Phase 1 immediately:**
   - Create `src/data.py`
   - Load and validate locked files
   - Extract alignment convention
   - Run perturbation test
   - Define origin sets and proposals
   - Create `docs/alignment.md` and `docs/CP1_proposal.md`
   - Present to user at CP1

---

## 📊 PROJECT STATE SNAPSHOT

**Git:**
- Branch: component-1
- Last commit: a390542
- Commits: 2 (Phase 0 work + next steps guide)
- Ready for: bench-phase0 tag after GPU test passes

**Files Created:**
```
Dengue_Forecasting/
├── CHANGELOG.md
├── requirements.txt
├── plan.md
├── configs/
│   └── config.yaml (budgets recorded)
├── docs/
│   ├── CP0_STATUS.md
│   ├── CP0_environment_report.md
│   ├── WSL2_migration_guide.md
│   ├── NEXT_STEPS.md
│   ├── issues.md
│   └── sources_read.md
├── data/processed/ (8 locked files verified)
├── Feature_engineering.ipynb (Phase 2 code)
└── venv/ (Windows - will be replaced by WSL2 venv)
```

**Packages Needed in WSL2:**
See `requirements.txt` - user installing now

**Compute Budgets Approved:**
- SARIMA: 6 hours
- RF + GBM: 4 hours
- LSTM: 10 hours

---

## 🔄 CONTEXT CONTINUITY CHECKLIST

**When new session starts, verify you have:**
- [ ] Read this file first (SESSION_HANDOFF.md)
- [ ] Understand we're at CP0, waiting for GPU test
- [ ] Know Phase 1 tasks from plan.md
- [ ] Can access all locked files in data/processed/
- [ ] Will work in WSL2 environment (paths like `/mnt/e/...`)
- [ ] Will not hallucinate - all instructions are written in plan.md
- [ ] Will update CHANGELOG.md after every change
- [ ] Will commit after every phase
- [ ] Will STOP at checkpoints (CP1 next)

---

## 💬 EXPECTED USER MESSAGE IN NEW SESSION

Look for one of these:

**Success case:**
> "WSL2 migration complete. GPU test passed."
> 
> ```
> TensorFlow version: 2.X.X
> GPU devices: [PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]
> Number of GPUs detected: 1
> ```

**Problem case:**
> "WSL2 migration issue: [description]"

**Or user might just say:**
> "Done. GPU test passed. Continue with Phase 1."

---

## 🎓 QUICK ORIENTATION FOR NEW SESSION

1. **This is a dengue forecasting benchmarking project**
2. **Goal:** Compare 7 model rungs (Seasonal Naive → LSTM)
3. **We're at:** CP0 (Phase 0 checkpoint)
4. **User task:** WSL2 migration for TensorFlow GPU
5. **Your next task:** Phase 1 - Data audit and alignment → CP1
6. **Follow:** plan.md (the master checklist)
7. **Never modify:** Locked files in data/processed/
8. **Always:** Update CHANGELOG.md, commit after phases, stop at checkpoints

---

**🚀 YOU'RE READY FOR THE NEW SESSION! 🚀**

**When user reports GPU success → Update CHANGELOG → Tag bench-phase0 → Start Phase 1**
