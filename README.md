# Procurement Collusion Signal Classification

An educational binary-classification experiment for identifying potential collusion signals in procurement records. The project explores feature engineering and model evaluation on an imbalanced classification problem. Model flags are not evidence of wrongdoing and should not be used to make real decisions about procurement participants.

## Pipeline

- Load the provided train/test tables and diagnose category mismatches.
- Clean numeric and categorical features; generate combined features.
- Build out-of-fold target encodings with smoothing.
- Train LightGBM with stratified cross-validation and compare F1, precision, recall and ranking metrics.
- Tune hyperparameters with 25 Optuna trials and ensemble three smoothing variants.
- Generate a submission file in the expected format.

## Data and reproducibility

The original notebook expects permitted train/test files, e.g. `Train Курсовая.xlsx` and `Test Курсовая.xlsx`, including a training label named `Картель` and the required source columns. Those files were not present in the supplied folder, so neither the original data nor prediction outputs are included.
## Getting started

Install Python 3 and Jupyter. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

On Windows, activate the environment using `.venv\Scripts\activate`.

Open `procurement_classification.ipynb` with authorized input files in the working directory. The original notebook includes Colab upload/download conveniences. Dependencies are listed in requirements.txt; review the data-loading cells before running.

The notebook has not been rerun without its original inputs. Reported cross-validation results should not be treated as independent test results: the feature-encoding and threshold/model-selection steps need a fully nested or held-out evaluation before drawing performance conclusions.
