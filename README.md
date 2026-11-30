# End-to-End E-Commerce Delivery Prediction & Customer Segmentation (Olist)

An end-to-end machine learning project exploring the **Olist Brazilian E-Commerce Dataset** (`99,441` orders across `9` relational tables). Built for my 5th-semester B.E. CSBS Machine Learning coursework at **IET-DAVV, Indore**, this repository covers raw relational data auditing, Analytical Base Table (ABT) design, leakage-safe `scikit-learn` pipelines, hyperparameter tuning, and RFM customer segmentation.

**Author:** Sadhvi Singh  
**Course:** Machine Learning (2026)  
**Tools:** Python 3.13, `pandas`, `NumPy`, `scikit-learn`, `SciPy`, `Matplotlib`, `Seaborn`, Jupyter

---

## Key Highlights & Results
* **Leakage-Safe Pipelines:** Built reproducible `ColumnTransformer` and `Pipeline` workflows that isolate train/test splits and drop post-delivery leakage fields (`delivery_delay_days`, `review_score`, actual delivery timestamps) prior to fitting.
* **Feature Engineering & Selection:** Identified a `93.43%` on-time vs. `6.57%` late-delivery class imbalance (`is_late_delivery`) and engineered domain ratios (`freight_ratio`, `items_per_seller`, `seller_diversity`), log transforms, and cyclical time features (`month_sin`/`cos`, `hour_sin`/`cos`), filtering collinearity via correlation ($|r| > 0.90$), Mutual Information, and Random Forest importance.
* **Hyperparameter Tuning:** Tuned L1/L2 regularized `LogisticRegression` across $C \in [0.01, 100]$ using 5-fold `StratifiedKFold` cross-validation, achieving `0.6993` test recall and `0.6593` ROC-AUC on the minority class.
* **Customer Segmentation:** Aggregated `96,478` delivered orders into `93,358` unique customer profiles (`customer_unique_id`) using log-scaled RFM features and partitioned buyers into `4` behavioral segments via K-Means (`k = 4`) and 2D PCA projection.

---

## Repository Structure
* `data/raw/` — Original Olist relational CSV files (gitignored)
* `data/processed/` — Generated ABT, feature-engineered dataset, and customer segments
* `notebooks/` — Executable Jupyter notebooks for Labs 1 through 9
* `reports/` — CSV metric tables, data dictionaries, and lab analysis write-ups
* `figures/` — Saved plots, confusion matrices, and PCA charts
* `models/` — Serialized joblib preprocessing + classification pipelines (gitignored)

---

## Completed Labs

| Lab | Notebook | Summary |
| :--- | :--- | :--- |
| **Lab 1** | `Lab01_Olist_Dataset_Introduction.ipynb` | Audited all 9 relational tables (`99,441` orders), schema types, missingness, and initial data dictionary. |
| **Lab 2** | `Lab02_Building_Analytical_Base_Table.ipynb` | Consolidated multi-table order, item, payment, and review records into `olist_orders_abt.csv` (`1` row = `1` order). |
| **Lab 3** | `Lab03_Data_Quality_EDA_Preprocessing.ipynb` | Investigated outliers, skewness, missing-value mechanisms, and pre-delivery target correlations. |
| **Lab 3.1** | `Lab03_1_Understanding_Data_as_Tensors.ipynb` | Constructed 1D–5D NumPy tensors for grayscale/RGB images and video sequences, demonstrating spatial loss during flattening. |
| **Lab 4** | `Lab04_Scikit_Learn_Preprocessing_and_Modeling_Pipeline.ipynb` | Built a leakage-free `ColumnTransformer` + `LogisticRegression` baseline pipeline and serialized `late_delivery_pipeline.joblib`. |
| **Lab 5** | `Lab05_OLS_and_Gradient_Descent.ipynb` | Implemented Ordinary Least Squares (OLS) and Batch Gradient Descent from scratch with $R^2$, $t$-stat, and $p$-value diagnostics. |
| **Lab 6** | `Lab06_Feature_Engineering_and_Feature_Selection.ipynb` | Engineered 15 domain, ratio, cyclical, and log features and applied variance, correlation, MI, and RF feature selection. |
| **Lab 7** | `Lab07_Model_Evaluation_and_Cross_Validation.ipynb` | Evaluated confusion matrices, ROC-AUC, threshold trade-offs (`0.30`, `0.50`, `0.70`), and 5-fold stratified CV stability. |
| **Lab 8** | `Lab08_Hyperparameter_Tuning_and_Model_Selection.ipynb` | Tuned L1/L2 penalties and regularization strength `C` via `GridSearchCV` and analyzed L1 feature sparsity. |
| **Lab 9** | `Lab09_Customer_Segmentation_using_KMeans.ipynb` | Aggregated customer-level RFM metrics, evaluated $k \in [2, 8]$ via Elbow and Silhouette curves, and profiled 4 customer clusters. |
