# Lab 4 Report: Scikit-Learn Preprocessing and Modeling Pipeline
**Student Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 4)  
**Target Variable:** `is_late_delivery` (`0` = On-Time, `1` = Late)

## Why Scikit-Learn Pipelines Prevent Data Leakage
When preprocessing is performed manually across an entire dataset before splitting, statistics such as column medians, scaling means/standard deviations, and one-hot category vocabularies incorporate information from the test set. Encapsulating `SimpleImputer`, `StandardScaler`, and `OneHotEncoder` inside a `ColumnTransformer` and `Pipeline` guarantees that `.fit()` learns parameters strictly from `X_train` during training, while `.transform()` applies those exact training statistics to `X_test` and unseen production records.

## Reflection Questions (Part S)
1. **What is the main purpose of a Scikit-Learn pipeline?**  
   To chain sequential preprocessing transformations and model estimation into a single, reproducible object that enforces strict train-test isolation and simplifies deployment.
2. **Why should preprocessing be fitted only on training data?**  
   To prevent test-set statistics (medians, means, variances, or unseen categories) from leaking into the model training phase, which would produce overly optimistic evaluation metrics.
3. **What is the role of `ColumnTransformer`?**  
   It routes different subsets of columns to specialized sub-pipelines in parallel—applying numeric imputation/scaling to numerical columns and constant imputation/one-hot encoding to categorical columns—before concatenating the outputs.
4. **Why do numerical and categorical columns need different preprocessing?**  
   Numerical columns require continuous distribution handling (e.g., median imputation and z-score standardization), whereas text/categorical columns must be converted into numeric binary indicator vectors via encoding.
5. **Why should identifiers not be used as features?**  
   High-cardinality IDs (`order_id`, `customer_id`, `customer_unique_id`) uniquely label individual records rather than generalizable patterns, causing models to overfit/memorize and exploding dimensionality if one-hot encoded.
6. **Why is `delivery_delay_days` a leakage column?**  
   Because `is_late_delivery` is directly computed from `delivery_delay_days > 0`, and the actual delivery date is unknown at order placement time.
7. **Why is `OneHotEncoder(handle_unknown="ignore")` useful?**  
   If a test or production order contains a rare city or category absent from the training split, `handle_unknown="ignore"` encodes it as an all-zero vector instead of crashing inference.
8. **Why did we use median imputation for numerical columns?**  
   E-commerce monetary and duration features (`total_payment_value`, `total_freight`) are heavily right-skewed with extreme outliers; the median is robust against outlier distortion compared to the mean.
9. **Which algorithms are sensitive to scaling?**  
   Distance-based and gradient-based models—including Logistic Regression, Support Vector Machines (SVMs), K-Nearest Neighbors (KNN), Principal Component Analysis (PCA), and Neural Networks.
10. **Why should we save the complete pipeline and not only the model?**  
    Saving the full pipeline (`models/late_delivery_pipeline.joblib`) bundles the exact fitted imputers, scalers, and one-hot encoders alongside the classifier so raw incoming rows can be transformed identically during future inference.
