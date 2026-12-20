# A spectrum of attainable resource splits

*[[Paper XIX What does a change of basis cost]] · [Sections 3–5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xix-frames.pdf#page=3)*

## A single price misses the gaps

Divide the frame and residual bit costs by the original bit size. In a limiting family of primitive pairs, let $K$ consist of the attainable frame fractions $t$ for efficient splits $(t,1-t)$. We take limits of the sets of logarithmic convergent denominators. If the sequence does not converge, keep its subsequential limits separate.

Both endpoints are present. For any nonnegative weights, the least linear price is just the smaller weight. This gives exactly the same price to three very different profiles.

| Efficient fractions | Excess allowance on each side needed to request a half split |
|---|---|
| Only zero and one | $1/2$ |
| Middle-thirds Cantor set | $1/6$ |
| Full interval | $0$ |

Every closed subset of the unit interval containing both endpoints can occur. Approximate the set by finite nets. Choose partial quotients with binary logarithms proportional to consecutive gaps. The normalized denominator logarithms converge to the desired set. A different rational input is allowed at each scale. Whether one autonomous orbit produces comparable fractal profiles is open.

## A complete test for the stated order

Which budgets available to one family can another meet? At each rational target fraction $s$, measure the least extra allowance on both sides.

$$
\Delta_K(s)=\min_{t\in K}|s-t|.
$$

The family $K$ can meet every budget of $L$ exactly when $\Delta_K(s)\le\Delta_L(s)$ at every rational target. Continuity recovers all real targets. The maximum absolute discrepancy over real targets is the Hausdorff distance.

This is complete for inclusion of feasible budgets. It does not construct a computational converter between arbitrary tensor systems. An effective conversion order is a further research problem.

## What happens under composition?

For independent records using separate frames, the unnormalized split sets add by taking all pairwise sums. These costs also apply to pure tensors when only product frames are allowed.

Let $E=\{0,1\}$ and $I=[0,1]$. Then

$$
E+I=I+I=[0,2].
$$

Any real-valued additive monotone must give $E$ and $I$ the same value, although their half-split tests disagree. The common summand removes a genuine obstruction. Two middle-thirds Cantor profiles also add to the full interval of length two.

With $n$ independently pooled copies and normalization by $n$, endpoint choices alone produce the mesh $0,1/n,\ldots,1$. All unit profiles approach the full interval within distance $1/(2n)$. Thus the one-record theory carries structure lost under asymptotic pooling.

## Programme questions

- Which profiles occur along a fixed integral tensor orbit?
- Can arbitrary mixing between factors beat product frames at finite size?
- Which additional monotones survive if a translator must preserve every future observation and pay for its own computation?
- Can the prime-support and prediction budgets of [[Paper XVIII The cost of an arithmetic invariant]] be combined with this reversible frame cost?

See [[Literature watch]] for the relationship to resource theories, geometry of numbers and Minkowski sums.
