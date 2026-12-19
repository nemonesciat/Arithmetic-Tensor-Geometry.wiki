*[[Arithmetic Renormalization]] · [[The price of one bit]] · Paper IV, Section 19 · Proposed finite-state theorem*

## A region and a scale

In a binary spin model let each prescribed spin cost $r$ units of valuation. A partial assignment with $k$ prescribed sites gives a vector of conditional sums, one coordinate per root spin. Multiply the vector by $p^{rk}$ and take the integral span over the local valuation ring. For rational $r$ use a finite extension containing the required fractional power of $p$.

Divide the resulting lattice by its common power $p^{g_h}$. The normalized lattice $M_h$ describes a region of possible linear combinations at height $h$. The exponent $g_h$ records the scale that was removed. An element of the span need not come from one physical answer.

## Evolve the region

1. Pair two generator vectors using the ordered tensor $W$. Let $B$ be the integral span of all outputs.
2. Add the coordinate projections $p^r P_i B$ to $B$ to permit a prescribed output spin. Call the sum $U$.
3. Let $c$ be the least valuation among coordinates in $U$. The new region is $p^{-c}U$ and the scale updates by $g_{h+1}=2g_h+c$.

This discrete evolution preserves inclusions before normalization. Its geometry comes from the allowed contractions and the integral lattice. There is no proposed curvature identity here.

## Why the region must repeat

Assume every ordered weight is a unit. Some coordinate of a normalized generator is a unit. Pinning that coordinate makes a pure axis available at cost at most $r$. Pair two copies. Every output coordinate now has valuation $2r$ if we scale the chosen axis to cost exactly $r$. A final projection reaches any chosen axis at cost $3r$. Normalization can only improve the bound. Thus with $s$ spins,

$$
 p^{3r}\mathcal O^s\subseteq M_h\subseteq\mathcal O^s .
$$

The quotient is finite at a fixed rational price. A deterministic update on these intermediate lattices must eventually repeat. Equal normalized states at heights $a<b$ give

$$
 F(r)=\lim_h g_h/2^h=(g_b-g_a)/(2^b-2^a).
$$

The [Lean file](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/PriceGeometry.lean) checks this implication assuming a finite state space, the recurrence and convergence. The lattice inclusion is a written proof.

## What happens as the price rises?

Write $m_h$ for the free minimum and $d_j=m_{j+1}-2m_j$. These nonnegative increments measure what is gained by summing an untouched subtree. One prescribed site can interrupt at most one such gain at each height. Consequently a price of at least $\sum_{j<H}d_j$ makes the free block optimal at height $H$, guaranteeing $m_H/2^H\le F(r)\le\lambda$.

In Paper IV a price of order $(1+H)^5$ suffices for error of order $(1+H)^4 2^{-H}$. The rational values approach a Liouville limit. The bounded regions depend on price, so there is no contradiction. If every entry is one, the same tree instead gives $2\min(r,v_p(s))$, a rational plateau.

For the exceptional approximation argument see [[Reading transcendence from price geometry]]. That proof uses the more restricted cut experiment.
