# Heart Failure Risk Stratification with Autoencoders and Explainable AI

This repository implements a pipeline for **unsupervised risk discovery** (autoencoders + KMeans) and **explainable classification** of heart failure patients.

## Structure
- `data/` — dataset (`heart_failure_clinical_records_dataset.csv`)
- `notebooks/` — main analysis notebook (clean; figures auto-saved to `results/`)
- `results/` — generated figures
- `src/` — optional code modules

## Reproduce
```bash
pip install -r requirements.txt
jupyter notebook notebooks/heart_failure_risk_analysis.ipynb
```
