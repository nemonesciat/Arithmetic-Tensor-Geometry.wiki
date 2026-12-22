*Lead 2 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

Tensor powers live in changing spaces. Before taking a limit, specify a common space for the measurement. For $T=\mathrm{diag}(1,p)$ the $n$th power has $2^n$ entries on its diagonal. Choosing one uniformly gives a valuation $S_n$ distributed as a binomial with parameters $n,1/2$.

## Three limits of the same list

* On the nonnegative integers the mass escapes. For each fixed $K$, the probability of $S_n\le K$ is at most $(K+1)n^K/2^n$ for $n\ge1$. There is no weak probability limit on that space.
* On the unit interval $S_n/n$ converges in probability to $1/2$ since its variance is $1/(4n)$.
* On the real line $(2S_n-n)/\sqrt n$ converges in distribution to the standard normal by the central limit theorem.

There is also a topological distinction. Each standardized law has finite support, so its total variation distance from the continuous Gaussian remains 1. Weak convergence cannot be upgraded to convergence in that distance.

## When the order of limits matters

Write $F(n,K)=\Pr(S_n\le K)$. Sending $K$ to infinity first gives 1 and then 1 again as $n$ grows. Sending $n$ to infinity first gives 0 and then 0 again. A precision budget that moves with the power interpolates between those results. See [[The critical precision]].

**Question for tensors.** Which measurement is canonical when there is no Smith diagonal? Flattenings give intrinsic distributions once a grouping of slots is named. The exponents of an arbitrary decomposition can be changed by adding cancelling products. Before asserting a distributional limit one must either fix a selection rule or prove independence from it.

[[The sharp universal rank exponent]] · [[Rank under feedback]] · [[From independent copies to observable histories]]
