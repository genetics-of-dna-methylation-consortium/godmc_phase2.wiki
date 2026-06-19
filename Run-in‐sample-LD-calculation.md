### 1. Set up your environment for running Hail:

Use conda to create the environment as in module 04 (see [conda installation guide](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)). In your godmc_phase2 directory, please run:
```bash
conda env create -f ./resources/genetics/hail_env.yml
```
This environment will use ~4.1 GB of storage.

### 2. Check successful hail install
```bash
conda activate hail_env
pip list | grep hail
```
This should show: `hail 0.2.135`
