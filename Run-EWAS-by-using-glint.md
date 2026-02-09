### 1. Clean conda cache to avoid old metadata conflicts (Optional).
The first step that ensures unused tar files and packages are cleaned out to avoid loading them instead of getting fresh ones). **You can skip this if you do not want it and are confident in your environment’s housekeeping.**

```
echo "Cleaning Conda cache..."
conda clean --all -y
```

### 2. Create the environment skeleton
```
echo "Creating Conda environment skeleton..."
conda env create -f hase_glint_env.yml
```

### 3. Initialize shell for conda (needed to run 'activate' inside a script)
```
eval "$(conda shell.bash hook)"
```

### 4. Activate the environment
```
echo "Activating hase_py2_glint..."
conda activate hase_py2_glint
```

### 5. Install Python packages using legacy-safe flags
```
echo "Installing Python dependencies via Pip..."
pip install --no-cache-dir \
    numpy==1.16.6 \
    scipy==1.2.3 \
    pandas==0.24.2 \
    numexpr==2.7.3 \
    tables==3.5.2 \
    h5py==2.10.0 \
    scikit-learn==0.20.3 \
    statsmodels==0.10.1 \
    bitarray==2.9.2 \
    matplotlib==2.2.5 \
    cvxopt==1.2.0 \
    argparse \
    subprocess32==3.5.4 \
    pyarrow==0.16.0 \
    pycryptodome==3.20.0 \
    pycryptodomex==3.20.0
```

### 6. Final Sanity Check
```
source config
python ${hase}/hase.py -h
$glint
```

### install Rpackages
```
install.packages("genio")
```

### 7. Run EWAS
```
conda activate hase_py2_glint
```