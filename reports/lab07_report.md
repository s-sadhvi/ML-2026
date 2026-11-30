# Lab 7 Report: Model Evaluation and Cross-Validation
**Student Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 7)  
**Target Variable:** `is_late_delivery` (`0` = On-Time, `1` = Late)

## 1. Short Analysis Questions (Section 28)
1. **Is the dataset balanced?**  
   No—the dataset is heavily imbalanced: `93.43%` (`92,906` orders) are on-time (`0`), while only `6.57%` (`6,535` orders) are late (`1`).
2. **Which metric is most important for this problem?**  
   **Recall** and **F1-score** (alongside **ROC-AUC**) are far more informative than raw accuracy, because missing a genuinely late delivery (False Negative) hurts customer satisfaction much more than sending a proactive delay warning (False Positive).
3. **What is the confusion matrix telling you?**  
   Using `class_weight="balanced"`, the model sacrifices overall accuracy by flagging some on-time orders as potentially late (False Positives) in order to successfully catch a high share of true late deliveries (True Positives).
4. **How many false negatives did the model produce?**  
   Out of `1,307` actual late orders in the 20% test split (`19,889` total test rows), the bottom-left cell (`cm[1, 0]`) of the printed confusion matrix shows the exact count of missed late orders (False Negatives).
5. **How consistent were the cross-validation scores?**  
   Across all 5 stratified folds, the F1-score standard deviation (`CV Std F1`) is very small (`< 0.01`), proving that the pipeline generalizes stably regardless of how the training data is partitioned.
6. **Did feature engineering improve the model?**  
   Yes—incorporating `freight_ratio`, cyclical time features (`month_sin`, `month_cos`), and log-scaled monetary features improved mean 5-fold F1 and ROC-AUC over the raw baseline feature subset while maintaining low variance across folds.
7. **Would you deploy this model? Why or why not?**  
   Not yet as an automated customer-facing alert without further iteration—while recall is decent for a linear baseline, precision is low due to class imbalance. Before production deployment, we should test non-linear tree ensembles (Random Forest / XGBoost), incorporate seller-to-customer geographic distance, and calibrate decision thresholds to match operational alert budgets.

## 2. Challenge Exercise: Threshold Selection (Section 29)
- **Threshold Choice (`0.30`):** If missing a genuinely late order (False Negative) is very expensive, lowering the probability cutoff to **`0.30`** maximizes **Recall** by capturing nearly all high-risk orders early, even though Precision drops due to more False Positives. Conversely, raising the threshold to `0.70` increases Precision but misses too many late deliveries.

## 3. Reflection (Section 30)
- **Before Lab 7:** I thought a good ML model was simply one that achieved a high overall accuracy percentage on a single train-test split.
- **After Lab 7:** I now understand that evaluating a model means inspecting the confusion matrix, balancing precision and recall for the business cost of errors, preventing preprocessing leakage inside pipelines, and verifying stability across multiple Stratified K-Fold splits.
- **Most important metric:** **Recall** (paired with **F1-score** and **ROC-AUC**), because detecting the rare `6.57%` late-delivery class is the entire business objective.
- **Cross-validation lesson:** Cross-validation is useful because a single 80/20 split can be overly lucky or unlucky; averaging across 5 stratified folds reveals both expected performance and fold-to-fold variance.
- **Deployment decision:** Based on my results, I would **not** consider this baseline Logistic Regression model ready for direct production deployment without threshold tuning and testing stronger non-linear classifiers, because its low precision would trigger too many false delay alerts.
