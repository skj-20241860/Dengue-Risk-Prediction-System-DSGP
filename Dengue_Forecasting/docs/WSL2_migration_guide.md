# WSL2 Migration Guide for Dengue Forecasting Component 1

**Purpose:** Enable TensorFlow GPU support (CUDA) for LSTM training  
**Date:** 2026-11-28  
**Status:** Required before completing CP0

---

## Prerequisites

### 1. Install WSL2 (if not already installed)

Open PowerShell as Administrator and run:

```powershell
wsl --install
```

This installs:
- WSL2 with Ubuntu (default)
- Virtual Machine Platform
- Windows Subsystem for Linux feature

**Restart your computer** after installation.

### 2. Verify WSL2 Installation

```powershell
wsl --list --verbose
```

Expected output should show Ubuntu with VERSION 2.

If you see VERSION 1, upgrade:
```powershell
wsl --set-version Ubuntu 2
```

### 3. Install NVIDIA CUDA Drivers for WSL2

**Important:** Use WSL2-specific drivers, NOT regular Windows CUDA toolkit.

1. Download from: https://developer.nvidia.com/cuda/wsl
2. Install the driver (runs on Windows, enables GPU passthrough to WSL2)
3. **Do NOT install CUDA toolkit inside WSL2** - the Windows driver handles GPU access

Verify after installation:
```bash
# Inside WSL2
nvidia-smi
```

Should show your RTX 3050 6GB GPU.

---

## Migration Steps

### Step 1: Launch WSL2 and Navigate to Project

```bash
# From PowerShell or Windows Terminal
wsl

# Inside WSL2, navigate to project
cd /mnt/e/uni/3\ -\ Undergraduate\ \(1\)/Year\ 2/DSGP/component\ 1/Dengue-Risk-Prediction-System-DSGP/Dengue_Forecasting
```

### Step 2: Install Python and Essential Tools

```bash
# Update package lists
sudo apt update && sudo apt upgrade -y

# Install Python 3.11 or 3.10 (TensorFlow tested versions)
sudo apt install -y python3.11 python3.11-venv python3-pip

# Install development tools
sudo apt install -y build-essential git

# Verify Python version
python3.11 --version
```

### Step 3: Configure Git (if not already done)

```bash
git config --global user.name "betzyy"
git config --global user.email "your-email@example.com"

# Verify
git config --global user.name
git config --global user.email
```

### Step 4: Create Virtual Environment in WSL2

```bash
# Remove old Windows venv (if present)
rm -rf venv

# Create new Linux venv
python3.11 -m venv venv

# Activate
source venv/bin/activate

# Upgrade pip
pip install --upgrade pip setuptools wheel
```

### Step 5: Install Packages from requirements.txt

```bash
# Install all packages
pip install -r requirements.txt

# This will install TensorFlow with CUDA support automatically on Linux
```

### Step 6: Verify TensorFlow GPU Detection

**CRITICAL TEST:**

```bash
python -c "
import tensorflow as tf
print('TensorFlow version:', tf.__version__)
gpus = tf.config.list_physical_devices('GPU')
print('GPU devices:', gpus)
print('Number of GPUs detected:', len(gpus))
if len(gpus) > 0:
    print('✓ SUCCESS: TensorFlow can see GPU')
else:
    print('✗ FAILURE: No GPU detected')
"
```

**Expected output:**
```
TensorFlow version: 2.X.X
GPU devices: [PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]
Number of GPUs detected: 1
✓ SUCCESS: TensorFlow can see GPU
```

**If GPU not detected:**
1. Verify `nvidia-smi` works in WSL2
2. Check NVIDIA driver version: `nvidia-smi | grep "Driver Version"`
3. Driver should be >= 510.00 for WSL2 CUDA support
4. Restart WSL2: `wsl --shutdown` from PowerShell, then relaunch

### Step 7: Verify Locked Input Files

```bash
# Check all files are accessible
ls -lh data/processed/

# Should show:
# validated_weekly_cases.csv
# phase2_pca_transformed_dataset.csv
# phase2_pca_loadings.csv
# phase2_covariance_matrix.csv
# phase2_correlation_pairs.csv
# phase2_component_selection.csv
# phase2_scaler.pkl
# phase2_pca.pkl
```

### Step 8: Test Phase 2 Notebook Accessibility

```bash
# Check notebook exists
ls -lh Feature_engineering.ipynb

# Verify it's readable
python -c "import json; json.load(open('Feature_engineering.ipynb'))"
```

### Step 9: Test Package Imports

```bash
python -c "
import pandas as pd
import numpy as np
import sklearn
import statsmodels.api as sm
import lightgbm as lgb
import tensorflow as tf
import matplotlib.pyplot as plt
import seaborn as sns
import joblib

print('✓ All packages import successfully')
print(f'pandas: {pd.__version__}')
print(f'numpy: {np.__version__}')
print(f'scikit-learn: {sklearn.__version__}')
print(f'statsmodels: {sm.__version__}')
print(f'lightgbm: {lgb.__version__}')
print(f'tensorflow: {tf.__version__}')
"
```

### Step 10: Update CHANGELOG and Complete CP0

```bash
# After successful migration, report back to Claude
# Claude will update CHANGELOG.md and mark CP0 complete
```

---

## Troubleshooting

### GPU Not Detected in WSL2

**Problem:** `nvidia-smi` not found or shows no GPU

**Solution:**
1. Ensure NVIDIA driver for WSL2 is installed on Windows
2. Driver version must be >= 510.00
3. Download from: https://developer.nvidia.com/cuda/wsl
4. Restart after installation: `wsl --shutdown` then relaunch

### Python Version Issues

**Problem:** Ubuntu default Python is 3.10 or older

**Solution:**
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11 python3.11-venv python3.11-dev
```

### Permission Issues on Windows Files

**Problem:** Cannot write to `/mnt/e/...` files

**Solution:** This is normal for Windows-mounted drives. Files are still accessible for reading and writing through WSL2.

### TensorFlow Installation Fails

**Problem:** Compilation errors during TensorFlow install

**Solution:**
```bash
# Install system dependencies
sudo apt install -y libhdf5-dev libssl-dev libffi-dev

# Retry installation
pip install tensorflow
```

---

## Post-Migration

### Working in WSL2

**Start WSL2:**
```bash
# From PowerShell or Windows Terminal
wsl
```

**Activate virtual environment:**
```bash
cd /mnt/e/uni/3\ -\ Undergraduate\ \(1\)/Year\ 2/DSGP/component\ 1/Dengue-Risk-Prediction-System-DSGP/Dengue_Forecasting
source venv/bin/activate
```

**IDE Setup:**
- VS Code: Install "WSL" extension, then `code .` from WSL2 directory
- JetBrains: Configure remote Python interpreter pointing to WSL2 venv

### Git Workflow

Git commands work normally in WSL2:
```bash
git status
git add .
git commit -m "message"
git push
```

### File Editing

- Files at `/mnt/e/...` are the same files as `E:\...` on Windows
- Changes made in WSL2 are visible in Windows and vice versa
- Use WSL2 terminal for Python execution
- Use Windows or WSL2 for editing (both work)

---

## Verification Checklist Before Proceeding to Phase 1

- [ ] WSL2 installed and Ubuntu running
- [ ] `nvidia-smi` shows RTX 3050 6GB in WSL2
- [ ] Python 3.11 (or 3.10) installed
- [ ] Virtual environment created in WSL2
- [ ] All packages from requirements.txt installed
- [ ] **TensorFlow GPU test returns 1 GPU detected**
- [ ] Git configured (user.name, user.email)
- [ ] All locked input files accessible via `ls data/processed/`
- [ ] Phase 2 notebook readable
- [ ] All package imports successful
- [ ] CHANGELOG.md updated with migration completion

---

## Commands Summary (Quick Reference)

```bash
# Launch WSL2
wsl

# Navigate to project
cd /mnt/e/uni/3\ -\ Undergraduate\ \(1\)/Year\ 2/DSGP/component\ 1/Dengue-Risk-Prediction-System-DSGP/Dengue_Forecasting

# Activate venv
source venv/bin/activate

# Check GPU
nvidia-smi

# Test TensorFlow GPU
python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"

# Deactivate venv
deactivate

# Exit WSL2
exit
```

---

**After completing migration, return to Claude and report GPU test results.**
