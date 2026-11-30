# Lab 9 Report: Customer Segmentation using K-Means Clustering
**Student Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 9)  
**Dataset:** Order-level ABT aggregated to `customer_unique_id`

## 1. Data Preparation Summary (Section 22)

| Item | Result |
| :--- | :--- |
| **Order rows used** | `96,478` delivered orders (out of `99,441` total orders) |
| **Unique customers** | `93,358` unique delivered customers (`customer_unique_id`) |
| **Recency reference date** | One day after latest purchase (`2018-08-30 00:00:00`) |
| **Monetary field used** | `total_payment_value` (captures full checkout spend including freight) |
| **Features used** | `recency_days`, `frequency`, `monetary`, `average_order_value`, `average_freight`, `average_items_per_order`, `average_unique_products_per_order` |
| **Transformations applied** | `np.log1p()` applied to all 7 non-negative skewed features |
| **Scaling method** | `StandardScaler` ($z = (x - \mu)/\sigma$) |

## 2. Selection of $k$ and Cluster Interpretation
- **Why $k = 4$:** Evaluating $k \in [2, 8]$ shows a noticeable bend in inertia around $k = 4$ while keeping a solid silhouette score and separating four actionable behavioral profiles: (1) **Recent Single-Item Standard Buyers**, (2) **Older / Lapsed Low-Spend Buyers**, (3) **High-Spend Single-Order Buyers**, and (4) **Multi-Item / Repeat Purchase Buyers**. *(Exact median profiles and counts are saved in `reports/lab09_cluster_profile_summary.csv`.)*
- **Two Key Limitations:**
  1. Over `96%` of Olist customers have only `1` recorded order (`frequency = 1`), limiting true longitudinal loyalty tracking.
  2. Spherical Euclidean clusters in K-Means are sensitive to discrete jumps in `frequency` and `average_items_per_order`, and 2D PCA captures only ~`60%–65%` of total variance.

## 3. Reflection Questions (Section 23)
1. **How does clustering differ from classification?**  
   Classification is **supervised**—it learns to predict known target labels (`is_late_delivery`). Clustering is **unsupervised**—no target labels exist, and the algorithm discovers inherent groupings based on feature similarity.
2. **Why aggregate orders to customers?**  
   Because the business unit of analysis is the *person* (`customer_unique_id`), not an individual transaction. Aggregating prevents repeat buyers from appearing as multiple separate people and lets us compute customer-level `frequency` and total `monetary` spend.
3. **What do recency, frequency, and monetary value measure?**  
   - **Recency:** Days elapsed since the customer's most recent order (lower = more recent).  
   - **Frequency:** Total count of completed orders placed by that customer.  
   - **Monetary value:** Cumulative amount spent across all of that customer's orders.
4. **Why can skewed spending influence K-Means?**  
   K-Means minimizes squared Euclidean distances and computes cluster centroids using arithmetic means; a few extreme high-spending outliers pull centroids toward the tail and distort cluster boundaries.
5. **Why is scaling important?**  
   Without `StandardScaler`, features measured in hundreds of Reais (`monetary`, `recency_days`) numerically overwhelm features measured in small integers (`frequency` $\approx 1$–$3$), causing distance calculations to ignore frequency completely.
6. **What does inertia measure?**  
   Inertia is the within-cluster sum of squared distances from each point to its assigned cluster centroid (lower values indicate tighter clusters, though inertia always decreases as $k$ grows).
7. **What does silhouette score measure?**  
   It measures how close each point is to its own cluster compared to the nearest neighboring cluster, ranging from `-1` (misassigned) to `+1` (well-separated).
8. **Why might the highest silhouette score not yield the most useful business segments?**  
   In skewed e-commerce data, $k = 2$ often achieves the highest silhouette score simply by splitting the tiny `~3%` repeat-buyer group from the `~97%` one-time buyers, hiding important differences in recency and order value within the main customer base.
9. **Why are cluster IDs not ranked categories?**  
   Labels `0, 1, 2, 3` are arbitrary integer identifiers assigned by random centroid initialization—Cluster `3` is not "higher" or "better" than Cluster `0` without inspecting each group's actual feature medians.
10. **What evidence would be needed before calling a cluster "loyal customers"?**  
    Sustained repeat purchase frequency (`frequency >= 2` or `3`), recent activity (`low recency_days`), multi-month tenure between first and last purchase, and consistently positive review scores—rather than a single large purchase.
11. **How can the recency reference date affect the results?**  
    Because `recency_days = analysis_date - last_purchase_timestamp`, shifting the reference date shifts all raw recency values by a constant offset; after `np.log1p()` transformation, a larger offset compresses relative differences between recent buyers.
12. **State two limitations of this experiment.**  
    First, the dataset is heavily dominated by one-time buyers (`~97%` with `frequency = 1`), restricting behavioral separation. Second, K-Means assumes equal-sized spherical clusters and does not incorporate product category preferences or geographic region.
