*[[Paper IV Transcendental arithmetic growth in integer spin systems]] · Theorems B and C · For review*

## One density, two answers

Take the positive binary model at $p=2$ and $B=30$. With $N=2^n$ leaves the total valuation per leaf tends to $\lambda\approx64.75446290872535$. Every completely specified spin assignment has odd weight. What if we sum some spins and keep the others?

- Sum pairs of sibling leaves throughout the tree, retaining their parents and every higher spin. The common valuation per leaf is exactly $44/2=22$.
- Keep the left half of the leaves as singleton blocks and sum the entire right subtree below its root. The common valuation per leaf tends to $\lambda/2\approx32.37723145436267$, a Liouville number.

Both cuts have asymptotically one block per two leaves. The first gives a rational value and the second a transcendental one.

## The measurement

Partition all leaves into complete descendant subtrees. Retain each block root spin and all spins above the cut. Sum the weights below the cut at those fixed spins. Measure the minimum valuation across the resulting sectors, divided by $N$. This is the common divisibility still present at that resolution.

Let $m_h$ be the minimum of the sixteen root-conditioned valuations at height $h$. For blocks of sizes $s_i=2^{h_i}$, with $M$ blocks, put

$$
 \rho=M/N,\qquad A=\frac1N\sum_i m_{h_i}.
$$

This is exact. Every upper weight is a unit and all choices of minimizing root states extend simultaneously. There are $2M-1$ visible spins. This measures the number of labels retained, without any hypothesis on their Shannon entropy.

## The full-rate threshold

For constants depending only on this model,

$$
 c\rho\le\lambda-A\le C\rho(4+\log(1/\rho))^4.
$$

Consequently $A\to\lambda$ **if and only if** $M=o(N)$. Even $N/\log N$ blocks, rounded to integers, suffice. A fixed positive block density cannot preserve the entire value.

Here is the argument. Integrality implies $m_{h+1}\ge2m_h$. Each rational $m_h/2^h$ is strictly below the irrational limit. Sections 5–7 of Paper IV bound the unnormalized deficit $2^h\lambda-m_h$ below by a positive constant and above by $C(1+h)^4$. Sum the deficits and use concavity of $(4+\log x)^4$ for $x\ge1$. The lower and upper estimates need not be sharp together.

## The two asymptotic curves

The complete region of attainable limiting pairs is the convex hull of

$$
 \{(2^{-h},m_h/2^h):h=0,1,\ldots\}\cup\{(0,\lambda)\}.
$$

Each block contributes its point with weight $s_i/N$. Conversely allocate equal large subtrees in the desired proportions, then cut uniformly within each at the assigned height. Leave a subtree whole for the limiting point. Rounding the allocation has vanishing effect. The generating set is compact, so its convex hull is closed.

At any fixed density the lower and upper rates are the two endpoints of the vertical section of this hull. Each needs only two limiting heights by the supporting-line argument. Every rate between them is attainable. Thus placement matters even with an identical asymptotic budget of labels.

**Scope.** This is a threshold for a particular cut observation on a particular family. [[Arbitrary visible vertices]] now gives a separate full-value criterion for arbitrary vertex sets in a modified ordered realization. The convex hull here is still specific to cuts. For noisy measurements and more general networks see [[Permissible observations]]. The next question is which other geometries admit an exact additive formula across the cut.
