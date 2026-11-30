# ML-2026: Machine Learning Engineering Studio

## Project Overview
This repository contains laboratory work for the Machine Learning course (Unit 1: Mathematical Foundations, Data Engineering & Feature Engineering), using the **Olist Brazilian E-Commerce Public Dataset**.

**Submitted by:** Sadhvi Singh  
**Course:** Machine Learning (2026)

## Folder Structure
- `data/raw/` — Original downloaded Olist CSV files (ignored in Git)
- `data/processed/` — Cleaned datasets generated in future labs
- `notebooks/` — Jupyter notebooks for lab experiments
- `src/` — Reusable Python scripts and functions
- `reports/` — Summary tables, data dictionaries, and lab documentation
- `figures/` — Generated charts and visual outputs
- `models/` — Saved machine learning models

## Lab 1 Summary
- Set up the Python virtual environment (`.venv`) and standardized ML folder structure.
- Loaded and audited all 9 relational CSV files (`99,441` orders, `96,096` unique customers).
- Checked schema data types, missing value percentages, and duplicate rows.
- Created exploratory charts and an initial data dictionary.

## Setup Instructions
1. Download the Olist Brazilian E-Commerce dataset from Kaggle and place all 9 CSV files in `data/raw/`.
2. Create and activate a virtual environment, then run `pip install -r requirements.txt`.
3. Open and run `notebooks/Lab01_Olist_Dataset_Introduction.ipynb`.