[[Home]] · [[Paper XXX Dimension from within]] · [[Review queue]]

**Follow-up observation for review.** This finite comparison is outside the five numbered statements in Paper XXX. It supplies a reason for different measurements to agree before applying any arithmetic restriction.

## How many readings could the other observer have obtained?

Two instruments record the same events at comparable physical resolution $\epsilon$. Write $X,Y$ for their finite records with a joint distribution. Suppose each possible $X$ is compatible with at most $K$ different $Y$ values and conversely. Only positive-probability records enter this comparison.

For a variable $X$ let $H_0$ be log support size, $H_1$ Shannon entropy and $H_2$ minus the log probability that two independent draws match. With a common logarithm base,

$$
|H_j(X)-H_j(Y)|\le\log K,\qquad j=0,1,2.
$$

**Proof.** Count neighbors for support size. For Shannon entropy, the chain rule bounds each conditional entropy by $\log K$. For collisions let $p_{xy}$ denote joint mass and $p_x,p_y$ its marginals. Cauchy–Schwarz gives

$$
\sum_y p_y^2\le K\sum_{x,y}p_{xy}^2\le K\sum_x p_x^2.
$$

Reverse the roles to obtain the other inequality. The bound is attained by adding an independent uniform $K$-way label to one record.

## A testable requirement

If $\log K=o(\log(1/\epsilon))$, corresponding upper and lower dimensions agree after normalization by $\log(1/\epsilon)$. Even slowly growing ambiguity can be harmless. Conversely, a limiting difference $\delta>0$ forces ambiguity at least $(1/\epsilon)^{\delta-o(1)}$.

This compares the same order of entropy across instruments. It does not force the three different orders to agree within one instrument. For that, Paper XXX imposes maximal use of the available path geometry. If a channel never uses some legal paths, support counts from observations need not recover the intended graph.

## Can we infer physical dimension?

A possible study would use independent calibrations of resolution and pair records of the same events. Estimate their ambiguity, compare growth rates over overlapping scales, and explicitly check spatial coverage. If the cells cover a region, have diameter at most a constant times the resolution, and every comparable ball meets only boundedly many cells, the counting exponent agrees with the box dimension of that region. This is the covering argument on page 9.

There are important obstacles. Finite data alone cannot certify an asymptotic bound on unseen records. An altered force law can change the exponent inferred from gravity. A diffusion measurement also depends on its dynamics. The [gravitational-wave comparison using GW170817](https://arxiv.org/abs/1801.08160), [dimension estimation from causal order](https://arxiv.org/abs/gr-qc/0207103) and [Carlip's review of dimension in quantum gravity](https://arxiv.org/abs/1904.04379) illustrate how different physical assumptions enter.

## Why use integers?

Compatibility counts require no modular arithmetic. Conditional entropy works with real probabilities. A fixed number of equally likely inputs at each step introduces an integer denominator. Removing that assumption removes the divisibility test. The arithmetic model isolates a property of the instrument. It is not evidence that spacetime itself has a finite alphabet.
