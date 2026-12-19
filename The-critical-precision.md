# The critical precision

*Lead 3 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

Let an integral matrix have positive rational rank $r$. Choose uniformly among its $r$ nonzero Smith slots and let $X$ be the valuation, including units of valuation zero. Write $\mu=\mathbb E X$ and $\sigma^2=\operatorname{Var} X$. The $n$th power has $r^n$ such slots. Their valuations are the sums of $n$ independent copies of $X$ under uniform sampling.

## A precision threshold

For budget $k\ge0$, the fraction $F_n(k)$ of slots surviving modulo $p^{k+1}$ equals $\Pr(S_n\le k)$ for the sum $S_n$. This counts nonzero cyclic summands, not the number of elements in the image. Put $F_n(k)=0$ for negative budgets.

If $\sigma>0$, the law of large numbers gives limits 0 and 1 at $k=\lfloor\alpha n\rfloor$ below and above $\mu$. More precisely, for fixed real $s$,
$$
F_n(\lfloor n\mu+s\sqrt n\rfloor)\longrightarrow \Phi(s/\sigma),
$$
where $\Phi$ is the standard normal cumulative distribution function. The rounding error after standardization is at most $1/(\sigma\sqrt n)$. Apply the central limit theorem and continuity of $\Phi$. At equality the limit is $1/2$. If $\sigma=0$ all slots have exactly valuation $n\mu$ and equality gives 1.

## How the finite threshold approaches its limit

For $T=\operatorname{diag}(1,p)$ the critical fraction for odd $n$ is exactly $1/2$ by symmetry. At $n=2j$ it is $1/2+\binom{2j}{j}/(2\cdot4^j)$, an excess asymptotic to $1/(2\sqrt{\pi j})$ by Stirling's formula. The same limiting curve hides a parity effect.

**Next question.** For a higher-order tensor, define $r_n(k)$ as the least number of integral products giving its power modulo $p^{k+1}$. Normalize by the least number for an exact integral decomposition. Do the fractions have a single transition? Even the denominator needs care. Arbitrarily accurate decompositions need not lift to an exact rational one. See [[Five ways to iterate a tensor]].
