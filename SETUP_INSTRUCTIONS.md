# Conda Environment Setup Instructions

## Step 1: Create the Conda Environment

Open Terminal and run:

```bash
conda create -n tess-pipeline python=3.9
```

**What this does:** Creates a new environment named "tess-pipeline" with Python 3.9

**When prompted:** Type `y` and press Enter to confirm

---

## Step 2: Activate the Environment

```bash
conda activate tess-pipeline
```

**What this does:** Switches to your new environment

**You'll see:** `(tess-pipeline)` appears at the start of your terminal prompt

---

## Step 3: Install Packages with Conda

```bash
conda install pandas numpy matplotlib scipy astropy
```

**What this does:** Installs core scientific packages

**When prompted:** Type `y` and press Enter

---

## Step 4: Install Packages with pip

```bash
pip install lightkurve wotan transitleastsquares
```

**What this does:** Installs astronomy-specific packages

**Note:** These might take a few minutes to download

---

## Step 5: Install Jupyter Kernel

```bash
python -m ipykernel install --user --name=tess-pipeline
```

**What this does:** Makes this environment available as a kernel in your notebook editor (for example VS Code or JupyterLab)

---

## Step 6: Select the Kernel in Your Editor

1. Open the notebook in your editor
2. Look at the top-right corner of the notebook
3. Click on the kernel selector (might say "Select Kernel" or show current kernel)
4. Choose **"tess-pipeline"** from the list

---

## Step 7: Test It Works

Run Cell 0 in your notebook. It should complete without errors.

If you see import errors, the packages didn't install correctly. See Troubleshooting below.

---

## Quick Verification (Optional)

In Terminal (with environment activated), test imports:

```bash
python -c "import pandas, numpy, matplotlib, lightkurve, wotan, transitleastsquares; print('All packages imported successfully!')"
```

If this works, your environment is ready!

---

## Troubleshooting

**If conda command not found:**
- You might need to initialize conda: `conda init zsh` (then restart terminal)

**If packages fail to install:**
- Try: `conda install -c conda-forge pandas numpy matplotlib scipy astropy`
- Then: `pip install lightkurve wotan transitleastsquares`

**If the kernel doesn't appear in your editor:**
- Make sure you ran Step 5
- Restart the editor
- Try selecting kernel again



