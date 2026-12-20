# Two pasts in one smooth fiber

*[[Paper XIII Changing interactions]] · [Draft 4, Section 14](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xiii-changing.pdf#page=15)*

Can arithmetic distinguish two pasts if the present angle and every future angle agree? We can now arrange this on a smooth doubling solenoid. The example uses a smooth function on the circle and an additional arithmetic observation. The degree-nine polynomial problem in [[When memory changes the arithmetic]] remains open for two actual points of one fiber.

## Constructing the two histories

Let $\tau$ be a smooth circle-valued map with $\tau(-u)=\tau(u)$ and $\tau(u)=u$ on the first quadrant. A smooth cut-off on an arc gives one, as described in the paper. For sufficiently small positive gain use

$$
w'=u\tau(u)-u/5+w/5,\qquad
u'=u^2\exp(i\epsilon\,\mathrm{Im}(w)|w-u|^2).
$$

The first history stays at $(1,1)$. For the second, at time $-j$ take both entries equal to $\exp(2\pi i/2^j)$ for $j\ge1$. These states successively double the angle. At time minus one the pair is $(-1,-1)$, and its image is $(1,-1)$. Both present states therefore have full pasts on the same attractor.

The two future angles are constantly one. Their future memory values are respectively $1$ and $1-2/5^n$. Their difference tends to zero in the ordinary metric.

## Measuring the same two histories

Use $d_0=1$ and $d_{n+1}=|9+w_n|^2d_n^9$. In the first history the multiplier is always 100, a unit at eleven. In the other it equals $4(5^{n+1}-1)^2/5^{2n}$. The normalized valuation rate is zero in the first history and transcendental in the second.

$$
\lim_{n\to\infty}9^{-n}v_{11}(d_n)
=2\sum_{j\ge0}\frac1{9^{5\cdot11^j}-1}
$$

The phase correction is zero along both chosen histories. The result isolates dependence on the past. It does not establish that two-way feedback or fractality is necessary. Only the forward observations in this example need rational arithmetic.

[[Catalogue of tensor dynamics]] · [[Paper XV Memory and learning]]
