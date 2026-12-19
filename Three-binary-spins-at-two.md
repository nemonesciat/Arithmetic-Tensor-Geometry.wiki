*[[Permissible observations]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Section 11*

Can strictly positive ordered weights on three spins and two children produce a transcendental limit for the dyadic valuation of the total count per leaf? The question remains open.

Each output has three diagonal coefficients and three sums of mixed coefficients. Modulo 2 there are $2^{18}$ possible quadratic maps. Each can be lifted to strictly positive integer ordered weights. Start at $(1,1,1)$ and follow the orbit over the eight residue vectors.

| First applicable test | Maps | Consequence |
|---|---:|---|
| Odd total recurs | 146,660 | No positive limit |
| Three distinct nonzero even residues recur | 564 | A positive limit must be integral |
| Invertible projective return on the remaining even cycles | 11,118 | No positive limit |
| Orbit hits zero | 83,984 | Requires rescaling |
| Other nonzero even fixed points or two-cycles | 19,818 | Unresolved |

The first three rows exclude 158,342 maps from a positive irrational limit. The other 103,802 are possible residue patterns for further study. There are infinitely many lifts of each pattern.

## Why three points matter

Write $b(x)=x_1+x_2+x_3$ and $F$ for the quadratic update. A positive normalized limit forces the totals to approach zero in the dyadic metric. In a three-cycle of nonzero even residues, compactness supplies three distinct projective limit points on $b=0$. The quadratic $b\circ F$ also vanishes there. Its restriction to the line must vanish identically, giving $b\circ F=bM$ for a linear form $M$.

The valuation of $M$ along the orbit is the difference of consecutive total valuations. That difference tends to infinity under the positive-limit assumption. Thus $M$ vanishes on the same line, forcing $b\circ F=c b^2$. The scalar valuation recurrence now gives an integer limit.

## Why invertibility matters

At a nonzero residue $y$, compute the image of $z\mapsto F(y+z)-F(y)-F(z)$. If it has four elements and omits $F(y)$, the derivative induces an isomorphism of the two projective tangent spaces. If this holds all around the cycle, the return permutes the residue disk modulo each fixed power of two. Each finite valuation after entry must recur. This rules out a positive limit.

[Enumeration and independent regeneration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/observations.py) · [Lean scalar recurrence](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Observation.lean)

**Next test.** Study noninvertible returns at the 19,818 remaining primitive patterns. In the zero row, tracking the primitive orbit after division is essential. No fixed number of observed dyadic digits is assumed to decide a lift.
