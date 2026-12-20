Allow any one coordinate of $r$ clocks to tick at a time. Each reader sees its own tuple and the same register. A nonlinear label is allowed. Still, two coarse records that coincide must remain equal under all translations. Their differences form a subgroup $K$ in the position coordinates.

The fine camera can confuse precisely the nonzero differences in the cube $\{0,1,-1\}^r$. Avoiding these differences is necessary and sufficient. Store the phase-one bits and the coset of the positions modulo $K$. The largest coarse fiber gives the matching lower bound.

$$
D_r=\frac{(2n)^r}{\max\{|K|:K\le(\mathbb Z/n\mathbb Z)^r,\ K\cap\{0,1,-1\}^r=\{0\}\}}.
$$

Over a prime field every additive subgroup is linear. By giving each possible ambiguous difference its own visible tag we can realize any undirected Cayley graph $G$ on the prime field with nonempty connection set. The denominator becomes the largest independent subspace in the strong graph power. Consequently the limiting cost per copy in bits is $\log_2(2p)-\log_2\Theta_{\rm lin}(G)$.

[Linear Shannon capacity of Cayley graphs](https://arxiv.org/abs/2009.05685) studies this coding invariant. The reduction in [[Paper XXIV The cost of making a diagram commute]] explains why linearity appears even when no linear encoder is required. Synchronous ticks alone need a separate analysis. See [[Calibration and the pentagon]].
