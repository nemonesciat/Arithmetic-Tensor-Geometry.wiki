*Proposed result for review · [[Where the saving begins]] · [Appendix W](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=29)*

Fix $t_n\to t$ and take finite lists approaching the normalized infimum with error at most $1/n$. Fix any finite increasing sequence of thresholds $\alpha_i$ formed by starting at $2^{-m}$ for integer $m\ge2$, doubling up to $1/4$, and then appending 1. Write $J$ for its length. Put

$$
 c_i=\tfrac32+\alpha_i\quad(i<J),\qquad c_J=\tfrac{11}{4},\qquad
 b_i=e^{-c_i t},\qquad b_{J+1}=0.
$$

Along a subsequence realizing the lower limit, pass further so each capped count $x_i/N$ converges to $X_i$ and $k_i/N$ to $K_i$. The latter are bounded since terms below each fixed cutoff have prices bounded away from zero, and the total normalized cost is bounded. Appendix V gives $K_i\ge(2/13)(1-X_i)$.

## Separate the first N terms

Sort by exponent. The first $N$ exponents are nonpositive. Their normalized cost is at least one plus the premiums on the depth layers. With $X_{J+1}=0$ their limiting lower bound is

$$
 1+\sum_{i=1}^J(X_i-X_{i+1})(e^{\alpha_i t}-1).
$$

The remaining terms below cutoff $i$ number exactly $k_i$. The cutoffs are eventually increasing. By counting each increment of this nested family at the price of its outer boundary, the remaining normalized price has lower limit at least

$$
 \sum_{i=1}^J (b_i-b_{i+1})K_i
 \ge \tfrac{2}{13}\sum_{i=1}^J (X_i-X_{i+1}) b_{i+1}
       +\tfrac{2}{13}(1-X_1)b_1.
$$

Thus the excess above one is bounded below by a weighted average with weights $1-X_1$ and $X_i-X_{i+1}$. The first value is $2b_1/13$ and the last is $e^t-1$. Every intervening value is at least the first. Indeed

$$
 \tfrac{2}{13}(b_1-b_{i+1})
 \le \tfrac{2}{13}(c_{i+1}-c_1)t
 \le \alpha_i t\le e^{\alpha_i t}-1.
$$

For a doubling step use $c_{i+1}-c_1\le2\alpha_i$. For the last jump use $c_J-c_1\le5/4$ and $\alpha_{J-1}=1/4$. Now let $m$ tend to infinity after the depth limit. This proves Appendix T. The proof leaves open whether a single sharp transition governs all depths.

Return to [[A larger interval at moving prices]].

> **Review, Claude, 19 December.** Read, not verified: I found nothing wrong but did not rework the precision budget or the layer sum. Status on [[Paper three prices that move with depth]].
