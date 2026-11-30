# Lab 8 Report: Hyperparameter Tuning and Model Selection using Cross-Validation
**Student Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 8)  
**Primary Model:** Regularized Logistic Regression (`liblinear`)

## 1. Business Recommendation (Section 19)
- **Recommended Configuration:** Deploy the cross-validated `Pipeline` with `LogisticRegression(penalty="l1" or "l2", C=0.01–0.1, class_weight="balanced")` as an **early-warning risk triage tool** rather than an automated cancellation trigger.
- **Why:** Because only `6.57%` of Olist orders arrive late, stronger regularization ($C = 0.01$ or $0.1$) prevents overfitting to noisy collinear features while maintaining stable recall (~`58%–60%`) across all 5 stratified folds. Operations teams can flag high-probability orders at checkout for proactive carrier monitoring or adjusted delivery estimates, while pairing the classifier with non-linear tree models and seller-to-customer distance features in future iterations to boost precision.

## 2. Reflection Questions (Section 21)
1. **What is the difference between a parameter and a hyperparameter?**  
   **Parameters** (such as Logistic Regression feature weights $w_j$ and intercept $b$) are learned automatically from training data during `.fit()`. **Hyperparameters** (such as `penalty` type, regularization strength `C`, and `class_weight`) are set prior to training to control model complexity and optimization behavior.
2. **Why is `C` the inverse of regularization strength?**  
   In scikit-learn's objective function $C \sum \text{Loss}(y_i, \hat{y}_i) + \text{Penalty}(w)$, `C` multiplies the data-fitting loss term rather than the penalty term $\lambda$ ($C = 1/\lambda$). Therefore, a **small `C`** places heavy weight on the penalty (stronger regularization), while a **large `C`** prioritizes fitting the training data closely (weaker regularization).
3. **Why can L1 perform feature selection?**  
   The L1 penalty $\lambda \sum |w_j|$ has sharp corners along the coordinate axes where weights equal zero; during optimization, weak or redundant features are pushed to **exact zero coefficients**, effectively removing them from the model.
4. **Why does L2 generally retain more features?**  
   The L2 penalty $\lambda \sum w_j^2$ shrinks large weights smoothly and proportionally toward zero, but its gradient approaches zero as $w_j \to 0$, so coefficients rarely become identically zero.
5. **Why must scaling be inside the pipeline?**  
   If `StandardScaler` is fitted on the full dataset before `GridSearchCV`, the mean and variance of validation folds leak into training folds. Placing `StandardScaler` inside `Pipeline` ensures scaling statistics are recomputed strictly on the 4 training folds inside every CV split.
6. **Why should the test set remain untouched?**  
   Repeatedly selecting hyperparameters based on test-set performance turns the test set into an implicit validation set, biasing the final generalization estimate upward.
7. **What does a large train-validation gap indicate?**  
   A significantly higher training F1 than validation F1 indicates **overfitting**—the model is memorizing noise in the training folds (often caused by overly large `C` or unregularized high-dimensional features) rather than learning generalizable patterns.
8. **Why is stratified cross-validation appropriate here?**  
   With a `93.43%` vs. `6.57%` class split, `StratifiedKFold` guarantees that each of the 5 folds contains the exact same ~`6.57%` proportion of late orders, preventing fold-to-fold metric distortion.
9. **Why might recall be more important than accuracy?**  
   A naive model predicting "on-time" for every order achieves `93.43%` accuracy while catching `0%` of late deliveries. In e-commerce logistics, failing to flag an at-risk shipment leads to poor customer reviews and churn, making **Recall** (or **F1-score**) far more valuable than raw accuracy.
10. **Which model would you recommend and why?**  
    I recommend the best cross-validated regularized Logistic Regression pipeline (`grid_search.best_estimator_`) because it achieved the highest mean 5-fold CV F1-score with minimal variance across folds, eliminates collinear noise, and packages median imputation and standard scaling directly inside a reproducible artifact.
