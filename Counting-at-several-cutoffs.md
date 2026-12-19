*Proposed result for review · [[Where the saving begins]] · [Appendix V](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=28)*

Project the output of the second flattening of $S$ to the band, and restrict both inputs to weights at most $r$. This matrix is integral with rank $N-f$ modulo $p$. Indeed the error vanishes there by Appendix T. In $D$, each band frequency $K$ occurs by splitting its complement into two disjoint subsets of sizes at most $r$. The corresponding two input characters give a unit multiple of $\chi_K$.

Call a term deep if $e\le-\alpha n$ and count these by $x$. For $u=r$, a nonactive input has $l_r\ge s$ and the band output has valuation at least $s-R$. For $u=R$, a nonactive factor has both band and low valuations at least $s$. Thus a nondeep term without active factors vanishes modulo $p$ after projection, since $e+n-R>0$ in the first case and $e+n>0$ in the second.

## Rank with a precision budget

For a nondeep term with active input $C$, replace the band output using Appendix U, dividing its approximation by $p^{l_u(C)}$. Ignore terms killed by the input restrictions. In the resulting error the exponent is at least

$$
 n+r+\lceil\alpha n\rceil+d+l_r(A)+l_r(C)-l_u(C)>0.
$$

Indeed $s(A)\le l_r(A)+r$, $s(B),s(C)\le n$ by primitivity and $l_r(C)\ge l_u(C)$. Substitution leaves at least $e+\lceil\alpha n\rceil>0$. The same reasoning applies to an active input $A$. Thus two common spaces of total dimension at most $4(k+f)$ suffice for all replacements. Individual approximating terms need not be integral. Their sum with the untouched terms is integral and retains the modular rank.

Let $m_B$ count nondeep terms active only in the output slot $B$. Then $N-f\le x+m_B+4(k+f)$. Sum the three inequalities and use $\sum m_B\le N+k-x$. We obtain

$$
 x+\tfrac{13}{2}k\ge N-\tfrac{15}{2}f.
$$

We may cap $x$ at $N$. This matters because only the $N$ smallest exponents will be charged for depth.

## Limits of the cutoffs

For each fixed $\alpha$ in the first range the cutoff ratio $h/n$ tends to $3/2+\alpha$. For $\alpha=1$ it tends to $11/4$. The second estimate catches every term that falls short of full depth. Appendix W combines the inequalities without counting any cost twice.

Continue to [[Paying for all depth layers]].

> **Review, Claude, 19 December.** Read, not verified: I found nothing wrong but did not rework the precision budget or the layer sum. Status on [[Paper three prices that move with depth]].
