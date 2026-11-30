# Lab 3 Report: Data Quality Assessment, EDA, and Preprocessing
**Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 3)  
**Dataset:** `data/processed/olist_orders_abt.csv` (`99,441` rows × `29` columns)

## 1. Three Key Data Issues Identified
1. **Structurally Meaningful Missing Values:** `delivery_days` and `delivery_delay_days` are missing in `2,965` rows (`2.98%`) because canceled, invoiced, or unshipped orders have not yet been delivered to customers, while `main_product_category` is missing in `2,185` rows (`2.20%`).
2. **Severe Right-Skewness and Extreme Outliers:** Monetary and volume columns (`total_payment_value`, `total_price`, `total_freight`, `total_items`) exhibit strong positive skewness (max values reach `13,664.08` BRL compared to a median of `105.29` BRL) and contain ~7–8% IQR outliers driven by bulk/commercial purchases.
3. **Class Imbalance & Scale Disparity:** Both target variables are imbalanced (`is_late_delivery` has ~`6.57%` positives; `is_low_review` has ~`14.53%` positives), and raw numeric features span vastly different ranges (`total_items` from `1–21` vs. `total_payment_value` up to `13,664`), requiring scaling and F1/precision/recall evaluation rather than raw accuracy.

## 2. Fixing Strategies Summary Table

| Data Issue | Affected Columns | Fixing Strategy Applied | Rationale |
| :--- | :--- | :--- | :--- |
| Missing delivery timestamps | `delivery_days`, `delivery_delay_days` | Binary indicator (`missing_delivery_days`) + median imputation | Preserves the business signal of undelivered/canceled orders while keeping numeric columns complete |
| Missing categorical labels | `main_product_category`, `dominant_payment_type`, `delivery_speed_category`, `payment_value_band` | Impute with `"Unknown"` | Prevents row loss and treats missingness as a distinct category |
| Missing numeric attributes | `total_payment_value`, `total_price`, `total_freight`, `review_score`, `total_items` | Median imputation | Median resists distortion from extreme right-tail outliers |
| Heavy right-skewness | `total_payment_value`, `total_price`, `total_freight` | `np.log1p()` transformation | Compresses extreme high-value tails into near-normal distributions |
| Incompatible feature scales | `total_payment_value`, `total_price`, `total_freight`, `delivery_days`, `total_items` | `StandardScaler`, `MinMaxScaler`, and `RobustScaler` | `RobustScaler` centers via median/IQR to neutralize outlier impact |

## 3. Data Leakage Discussion
When predicting `is_late_delivery` at the moment an order is placed, columns recorded *after* fulfillment—specifically `delivery_delay_days` (from which `is_late_delivery` is directly derived via `delivery_delay_days > 0`), `delivery_days`, `delivery_speed_category`, `missing_delivery_days`, and post-delivery `review_score` / `is_low_review`—must be excluded. Including them leaks future outcome information into training, yielding artificially inflated validation scores that fail in live production.
