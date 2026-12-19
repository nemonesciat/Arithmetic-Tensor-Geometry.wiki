# Fisher information at the threshold

*Lead 4 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

For the finite Smith valuations $e_i$ use $P(t)=\log\sum_i e^{te_i}$ and sample slot $i$ with probability $q_i=e^{te_i-P(t)}$. Differentiating yields $P'(t)=\mu_t$ and $P''(t)=I(t)$, the variance of $e_i$. This is Fisher information because the score is $e_i-\mu_t$. The parameter here is log price. Changing parameter changes the numerical information.

## Two widths in different units

Take $n$ independent slots at fixed $t$ with $I(t)>0$. The standard deviation of the average valuation is $\sqrt{I(t)/n}$. The budget per factor between the 10th and 90th percentiles therefore spans
$$
2\Phi^{-1}(0.9)\sqrt{I(t)/n}+o(n^{-1/2})
$$
by [[The critical precision]] applied with these weights and convergence of quantiles to a continuous strictly increasing limit.

Alternatively hold the budget fixed at $\lfloor n\mu_t\rfloor$ and change the parameter to $t+h/\sqrt n$. The mean per slot shifts by $hI(t)/\sqrt n+O(1/n)$ and the variance tends to $I(t)$. The visible fraction tends to $\Phi(-h\sqrt{I(t)})$. The triangular-array central limit theorem applies because the summands are uniformly bounded and the variance of the sum grows linearly. Thus the price window in log units scales as $1/\sqrt{n I(t)}$. More information broadens one window and narrows the other.

## Where the interpretation fails

For $W_p$ let $u=-\log z$. Its log cost is $\min(\log3,\log2+u)$. The left derivative at $\log(3/2)$ is 1 and the right derivative is 0. The function bends down at the switch. A log sum of positive exponential weights is convex, so no fixed list of energies represents this optimized curve on both sides.

**Question.** Which parts of the Fisher geometry belong to a single decomposition, and which survive optimization? A variance within a branch cannot account for a downward jump in slope. See [[Fisher information of a tensor]] for the separate real change-of-basis calculation.
