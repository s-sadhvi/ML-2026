# Lab 5 Report: Ordinary Least Squares (OLS) & Gradient Descent
**Student Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 5)

## Viva & Lab Report Questions (Section 6)

1. **Analytical vs. Iterative Comparison:**  
   Yes—after 1,500 epochs with $\alpha = 0.05$, Gradient Descent converges to virtually the exact same parameters ($m \approx 0.6410$, $c \approx 0.9487$, $R^2 \approx 0.7582$) as the closed-form OLS solution. Any tiny difference in the 5th or 6th decimal place occurs because Gradient Descent approaches the global minimum asymptotically over finite discrete steps rather than jumping directly to the exact analytical stationary point.

2. **Interpreting $R^2$ vs. $p$-value for Small Sample Sizes ($n = 3$):**  
   With only $n = 3$ observations, the degrees of freedom are $df = n - 2 = 1$. In a Student's $t$-distribution with $df = 1$, the tails are extremely heavy, requiring $|t| \ge 12.706$ to reach two-tailed significance at $\alpha = 0.05$. Even when $R^2$ is relatively high, a single degree of freedom yields a large standard error $SE(m)$, keeping the $t$-statistic modest and resulting in $p > 0.05$.

3. **Hypothesis Testing on the Slope ($m$):**  
   - **Null Hypothesis ($H_0$):** $m = 0$ (Height has no linear effect on Weight).  
   - **Alternative Hypothesis ($H_1$):** $m \neq 0$ (There is a statistically significant linear relationship between Height and Weight).

4. **Learning Rate Sensitivity:**  
   - **Increasing to $\alpha = 1.0$:** The step size is far too large for the curvature of the MSE surface; updates overshoot the minimum on every iteration, causing the parameters and MSE loss to oscillate wildly and diverge to infinity (`NaN`).  
   - **Decreasing to $\alpha = 0.0001$:** Each gradient step is tiny, so convergence becomes extremely slow—after 1,000–1,500 epochs, $m$ and $c$ will still sit near zero with high residual MSE, requiring tens of thousands of iterations to reach the optimal line.

5. **Computational Scalability:**  
   The multivariate OLS closed-form solution $\hat{\beta} = (X^T X)^{-1} X^T y$ requires multiplying and inverting a $d \times d$ matrix, which has $O(d^3)$ time complexity and $O(d^2)$ memory overhead (and fails if $X^T X$ is singular/collinear). Gradient Descent requires only $O(nd)$ operations per pass using matrix-vector products—and Mini-Batch/Stochastic Gradient Descent scales to millions of rows and features without ever constructing a $d \times d$ inverse matrix.
