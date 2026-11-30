# Lab 6 Report: Feature Engineering & Feature Selection
**Student Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 6)  
**Dataset:** `data/processed/olist_orders_abt.csv` $\rightarrow$ `data/processed/olist_orders_feature_engineered.csv`

## 1. Feature Engineering Deliverable Summary (Section 26)

| Item | Student Response |
| :--- | :--- |
| **Original number of features** | 29 total columns in Lab 2 ABT (19 safe non-ID, non-leakage features before engineering) |
| **Number of engineered features** | 15 new features created (`average_item_price`, `freight_ratio`, `items_per_seller`, `seller_diversity`, `is_weekend`, `is_business_hour`, `is_year_end`, `month_sin`, `month_cos`, `hour_sin`, `hour_cos`, `log_total_price`, `log_total_freight`, `price_band`, `items_x_price`) |
| **Most useful engineered feature** | `freight_ratio` (alongside cyclical `month_sin` / `month_cos` and `log_total_freight`) |
| **Why was it created?** | Raw shipping cost (`total_freight`) depends heavily on item price and weight; dividing `total_freight` by `total_price` normalizes shipping burden relative to order value and flags bulky or long-distance shipments prone to delay. |
| **Features removed during selection** | Raw collinear/redundant columns (`total_price`, `total_freight`, `total_payment_value`, `items_x_price`, `order_year`, `order_day`) plus all ID and post-delivery leakage columns |
| **Why were they removed?** | `VarianceThreshold`, correlation matrix filtering ($|r| > 0.90$), and Mutual Information/Random Forest ranking showed high multicollinearity between raw monetary sums, interaction products, and their log-transformed counterparts. |
| **Leakage risks found** | `delivery_days`, `delivery_delay_days`, `review_score`, `review_comment_count`, `has_review_comment`, and `is_low_review`—all recorded *after* fulfillment and unavailable at checkout prediction time. |
| **Baseline model result** | Logistic Regression on 9 baseline features (`Accuracy`, `F1_Score`, `ROC_AUC` saved in `reports/lab06_mini_experiment_results.csv`) |
| **Engineered model result** | Logistic Regression on 20 selected engineered features improves ROC-AUC and F1-score by capturing non-linear cyclical seasonality (`month_sin`, `month_cos`) and log-scaled monetary ratios. |
| **Final conclusion** | Domain-driven ratios, cyclical encodings, and log transforms turn raw operational logs into stronger predictive signals, while correlation and importance filtering prevent redundancy. |

## 2. Challenge Exercise: Three Engineered Features (Section 27)

1. **Freight Ratio (`freight_ratio`)**
   - **Original feature(s):** `total_freight`, `total_price`
   - **Formula:** `total_freight / total_price`
   - **Business interpretation:** Proportion of total product value spent on shipping.
   - **Why might it help ML?** Normalizes freight cost across small and large orders; unusually high ratios indicate heavy items or remote delivery routes with elevated late-delivery risk.
   - **Potential leakage risk:** None—both item price and shipping fee are fixed at order checkout.

2. **Cyclical Month Encoding (`month_sin`, `month_cos`)**
   - **Original feature(s):** `order_month`
   - **Formula:** $\sin(2\pi \cdot \text{order\_month}/12)$ and $\cos(2\pi \cdot \text{order\_month}/12)$
   - **Business interpretation:** Encodes seasonal shopping cycles (such as Q4 Black Friday/holiday congestion) on a continuous circle so December (`12`) and January (`1`) remain adjacent.
   - **Why might it help ML?** Linear and distance-based models treat raw month numbers `1` and `12` as maximally far apart; sine/cosine pairs preserve true calendar proximity.
   - **Potential leakage risk:** None—order timestamp is known immediately upon purchase.

3. **Items per Seller (`items_per_seller`)**
   - **Original feature(s):** `total_items`, `unique_sellers`
   - **Formula:** `total_items / unique_sellers`
   - **Business interpretation:** Average number of items fulfilled by each distinct merchant in an order.
   - **Why might it help ML?** Distinguishes single-merchant bulk orders from fragmented multi-seller orders that require separate carrier handoffs.
   - **Potential leakage risk:** None—cart items and assigned sellers are known when the order is placed.

## 3. Reflection (Section 28)
- **Before Lab 6:** I thought a feature was simply any raw column already stored inside a database table.
- **After Lab 6:** I now understand that a feature is a deliberate mathematical or domain-informed representation of underlying business behavior engineered specifically to help a model detect patterns without leaking future outcomes.
- **Most useful engineered feature:** `freight_ratio` combined with cyclical month encodings (`month_sin`, `month_cos`), as shipping cost intensity and seasonal carrier congestion directly affect delivery timelines.
- **Most important lesson:** Feature engineering is an empirical, leakage-sensitive process—creating thoughtful domain ratios and removing redundant features via statistical/model selection yields cleaner, more generalizable models than blindly adding dozens of raw columns.
