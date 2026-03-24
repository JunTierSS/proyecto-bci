# Proyecto BCI — DeFi Liquidation Risk Prediction

Machine learning project for predicting liquidation risk in DeFi (Decentralized Finance) protocols, developed as part of the MDS Programming Lab course at Universidad de Chile.

## Overview

The project analyzes on-chain wallet behavior and market indicators to classify whether a DeFi borrower is at risk of liquidation. Models were trained across 3 phases with a final AUC of **0.90**.

## Project Structure

| File / Folder | Description |
|---|---|
| `fase_1_entrega.ipynb` | Phase 1 — EDA and feature engineering |
| `fase_2_entrega.ipynb` | Phase 2 — Model selection and tuning |
| `fase_2_auc_0.87/88/90.ipynb` | Phase 2 — Iteration history |
| `fase_3_modelo_final_con_preprocesamiento.ipynb` | Phase 3 — Final model with preprocessing pipeline |
| `fase_3_modelos.ipynb` | Phase 3 — Model comparison |
| `EDA/` | Exploratory data analysis plots |
| `informe.pdf` | Final report |
| `anexo_informe.pdf` | Report annex |
| `requirements.txt` | Python dependencies |

## Tech Stack

- **Python** — Pandas, NumPy, Scikit-learn
- **Gradient Boosting** — XGBoost, LightGBM
- **Hyperparameter Tuning** — Optuna
- **Visualization** — Matplotlib, Plotly

## Results

| Phase | AUC |
|---|---|
| Phase 2 (initial) | 0.87 |
| Phase 2 (optimized) | 0.90 |
| Phase 3 (final model) | **0.90** |

## Setup

```bash
pip install -r requirements.txt
```
