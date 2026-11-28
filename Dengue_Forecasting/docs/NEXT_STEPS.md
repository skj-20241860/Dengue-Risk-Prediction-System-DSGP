# 🚀 NEXT STEPS: WSL2 Migration Checklist

**Current Time:** 2026-11-28 21:56:22 UTC  
**Git Commit:** 192ba4f - Phase 0 work saved  
**Status:** Ready for WSL2 migration

---

## ✅ What's Complete

- [x] Project structure created
- [x] Phase 2 code reviewed
- [x] All locked files verified
- [x] Compute budgets recorded (SARIMA: 6h, RF+GBM: 4h, LSTM: 10h)
- [x] Requirements.txt prepared for Linux
- [x] Migration guide created
- [x] Git commit completed
- [x] Documentation complete

---

## 🎯 Your Task: Complete WSL2 Migration

### Step 1: Install WSL2 (if needed)

Open PowerShell **as Administrator**:

```powershell
wsl --install
```

Restart computer if prompted.

### Step 2: Install NVIDIA Driver for WSL2

1. Download from: **https://developer.nvidia.com/cuda/wsl**
2. Install the Windows driver (enables GPU passthrough to WSL2)
3. Restart if prompted

### Step 3: Launch WSL2 and Set Up Environment

```bash
# From PowerShell
wsl

# In WSL2 - Update system
sudo apt update && sudo apt upgrade -y

# Install Python 3.11
sudo apt install -y python3.11 python3.11-venv python3-pip build-essential git

# Configure git
git config --global user.name "betzyy"
git config --global user.email "your-email@example.com"

# Navigate to project
cd /mnt/e/uni/3\ -\ Undergraduate\ \(1\)/Year\ 2/DSGP/component\ 1/Dengue-Risk-Prediction-System-DSGP/Dengue_Forecasting

# Verify GPU visible
nvidia-smi  # Should show RTX 3050 6GB
```

### Step 4: Create Virtual Environment and Install Packages

```bash
# Create venv
python3.11 -m venv venv

# Activate
source venv/bin/activate

# Upgrade pip
pip install --upgrade pip setuptools wheel

# Install all packages
pip install -r requirements.txt
```

This will take several minutes. TensorFlow installation is the largest component.

### Step 5: 🔥 CRITICAL GPU TEST 🔥

**This is the most important step:**

```bash
python -c "
import tensorflow as tf
print('TensorFlow version:', tf.__version__)
gpus = tf.config.list_physical_devices('GPU')
print('GPU devices:', gpus)
print('Number of GPUs detected:', len(gpus))
if len(gpus) > 0:
    print('✓✓✓ SUCCESS: GPU detected - CP0 can be completed')
else:
    print('✗✗✗ FAILURE: No GPU detected - troubleshooting needed')
"
```

### Step 6: Report Results

**If GPU test shows 1 GPU detected:**

Come back to this chat and say:
> "WSL2 migration complete. GPU test passed."

Then paste the full output from the GPU test.

**If GPU test fails (0 GPUs):**

1. Check `nvidia-smi` output in WSL2
2. Verify driver version >= 510.00
3. Try `wsl --shutdown` from PowerShell, then relaunch WSL2
4. Report the error to me for troubleshooting

---

## 📚 Reference Documents

All created in `Dengue_Forecasting/docs/`:

| Document | Purpose |
|----------|---------|
| **WSL2_migration_guide.md** | Full step-by-step guide with troubleshooting |
| **CP0_STATUS.md** | Current status summary |
| **CP0_environment_report.md** | Windows environment details |
| **issues.md** | TensorFlow GPU issue tracking |
| **sources_read.md** | Phase 2 code review notes |

---

## 🔄 What Happens After GPU Test Passes

I will:

1. ✅ Update `CHANGELOG.md` with migration completion
2. ✅ Tag commit as `bench-phase0` 
3. ✅ Mark CP0 as complete
4. ✅ Begin Phase 1: Data audit and alignment verification

Phase 1 includes:
- Loading and validating locked input files
- Verifying dataset shapes and anchors
- Extracting alignment convention from Phase 2 code
- Running future-perturbation test (critical leakage check)
- Defining CV and test origin sets
- Proposing `first_origin` and `dev_window`
- Reaching CP1 for user approval

---

## ⏱️ Estimated Time

- WSL2 install (if needed): 10-15 minutes + restart
- NVIDIA driver: 5 minutes + restart
- Python setup: 5 minutes
- Package installation: 10-15 minutes
- GPU test: < 1 minute

**Total: ~30-45 minutes** (excluding restarts)

---

## 🆘 Troubleshooting Quick Reference

**nvidia-smi not found:**
- NVIDIA driver for WSL2 not installed
- Download from: https://developer.nvidia.com/cuda/wsl

**Python 3.11 not available:**
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11 python3.11-venv
```

**TensorFlow install fails:**
```bash
sudo apt install -y libhdf5-dev libssl-dev libffi-dev
pip install --upgrade pip
pip install tensorflow
```

**GPU test fails but nvidia-smi works:**
- Check driver version: `nvidia-smi | grep "Driver Version"`
- Must be >= 510.00
- Try: `wsl --shutdown` then relaunch

---

## 📂 Project Path in WSL2

```bash
/mnt/e/uni/3 - Undergraduate (1)/Year 2/DSGP/component 1/Dengue-Risk-Prediction-System-DSGP/Dengue_Forecasting
```

**Tip:** Create an alias in `~/.bashrc`:
```bash
alias dengue='cd /mnt/e/uni/3\ -\ Undergraduate\ \(1\)/Year\ 2/DSGP/component\ 1/Dengue-Risk-Prediction-System-DSGP/Dengue_Forecasting && source venv/bin/activate'
```

Then just type `dengue` to navigate and activate venv.

---

## 🎯 Success Criteria

**CP0 is complete when:**
1. ✅ WSL2 running Ubuntu
2. ✅ nvidia-smi shows RTX 3050 in WSL2
3. ✅ Python 3.11 venv created
4. ✅ All packages installed from requirements.txt
5. ✅ **TensorFlow GPU test shows 1 GPU detected** ⬅️ CRITICAL
6. ✅ Git configured
7. ✅ All locked files accessible
8. ✅ User reports success back to Claude

---

**Start your migration now. See you after the GPU test! 🚀**
