*[[Permissible observations]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Sections 11–12*

Can strictly positive ordered weights on three spins and two children produce a transcendental limit for the dyadic valuation of the total count per leaf? The question remains open.

Each output has three diagonal coefficients and three sums of mixed coefficients. Modulo 2 there are $2^{18}$ possible quadratic maps. Each can be lifted to strictly positive integer ordered weights. Start at $(1,1,1)$ and follow the orbit over the eight residue vectors.

| First applicable test | Maps | Consequence |
|---|---:|---|
| Odd total recurs | 146,660 | No positive limit |
| Three distinct nonzero even residues recur | 564 | A positive limit must be integral |
| Invertible projective return on the remaining even cycles | 11,118 | No positive limit |
| Rank-one return with nonzero trace after the preceding tests | 11,664 | A positive limit must be rational |
| Orbit hits zero | 83,984 | Requires rescaling |
| Nilpotent projective return on the remaining even cycles | 8,154 | Unresolved |

The first four rows exclude 170,006 maps from a positive irrational limit. The other 92,138 are possible residue patterns for further study. There are infinitely many lifts of each pattern.

## Why three points matter

Write $b(x)=x_1+x_2+x_3$ and $F$ for the quadratic update. A positive normalized limit forces the totals to approach zero in the dyadic metric. In a three-cycle of nonzero even residues, compactness supplies three distinct projective limit points on $b=0$. The quadratic $b\circ F$ also vanishes there. Its restriction to the line must vanish identically, giving $b\circ F=bM$ for a linear form $M$.

The valuation of $M$ along the orbit is the difference of consecutive total valuations. That difference tends to infinity under the positive-limit assumption. Thus $M$ vanishes on the same line, forcing $b\circ F=c b^2$. The scalar valuation recurrence now gives an integer limit.

## Why invertibility matters

At a nonzero residue $y$, compute the image of $z\mapsto F(y+z)-F(y)-F(z)$. If it has four elements and omits $F(y)$, the derivative induces an isomorphism of the two projective tangent spaces. If this holds all around the cycle, the return permutes the residue disk modulo each fixed power of two. Each finite valuation after entry must recur. This rules out a positive limit.

## Why a nonnilpotent return also obstructs irrationality

Suppose the total valuation $s_n$ divided by $2^n$ tends to a positive number. On a primitive orbit the projective points approach the line of zero total. Unless the scalar recurrence already settles the problem, intersecting this line with its inverse image, or with the remaining linear factor, forces approach to a cycle of at most two points at distance at most $2^{-\eta 2^n}$ for some $\eta>0$.

An invertible derivative over the dyadic field contradicts this speed. For a rank-one return with nonzero trace choose coordinates diagonalizing its linear part. A fixed high iterate has first component with a nonzero linear term in the first coordinate. Solve that equation to sufficiently high finite order as a polynomial in the second coordinate. Along the orbit the substitution preserves both the current and next return valuations. Their leading orders in that one coordinate force $s_{n+r}=2^r s_n+C$ eventually on a phase of period $r$. Section 12 gives the precision argument. This new step is a proposed proof for specialist review.

On the two-dimensional tangent quotient, nilpotence is tested by applying the return twice and checking whether all results are radial. The [return scene](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/scenes/return.json) shows why rank alone misses this distinction.

[Enumeration and independent regeneration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/observations.py) · [Lean scalar recurrence](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Observation.lean)

**Next test.** Study the 5,736 fixed-point and 2,418 two-cycle patterns with nilpotent return. Test whether nilpotence lifts to characteristic zero. In the zero row, tracking the primitive orbit after division is essential. No fixed number of observed dyadic digits is assumed to decide a lift.

## Section 16. Which second digits survive?

Each of the 8,154 primitive nilpotent residue patterns has 262,144 possible second digits across its eighteen quadratic coefficients. Two returns erase the initial second digit of a projective point because its update is affine with square-zero linear part. Evaluate the sums along this unique lifted cycle and the trace and determinant of its projective return. A positive irrational limit requires all these quantities to vanish modulo four by the field argument in Section 12.

| Period | 16,384 passing lifts | 32,768 passing lifts | 65,536 passing lifts |
|---|---:|---:|---:|
| One | 0 | 4,488 | 1,248 |
| Two | 552 | 1,818 | 48 |

Entries count residue maps. [Exact affine enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/lifts.py) leaves **300,613,632 of 2,137,522,176** lifts. All 8,154 patterns retain candidates. For 5,040 patterns the equations have full row rank and lift to all precisions over the dyadic integers. This only solves necessary equations. An integer realization with the required orbit speed remains open. The 83,984 patterns hitting zero are outside this test.

## Section 18. Exact continuation of the necessary equations

Which coefficient choices modulo four are reductions of dyadic solutions of the cycle, zero-sum and nilpotence equations? Of the 300,613,632 candidates, **236,544,000** extend through every precision. This removes 64,069,632 candidates while retaining all 8,154 residue maps.

For a fixed point choose the limiting point as one basis vector. Four independent mixed coefficients determine the tangent matrix up to a unit. Even when its reduction is zero, the matrix divided by two must still be nilpotent. Exactly 32,768 coefficient lifts per fixed pattern pass.

For a two-cycle choose its two points as the first two basis vectors. The tangent matrices share a mixed coefficient. One matrix must be singular and the product must have trace zero. After extracting a common factor and solving the determinant with a unit pivot, the exceptional trace equation is a two-term dot product. If all four entries are even, it must vanish modulo eight before division by four. This extra test suffices for continuation. Section 18 gives the proof and [jets.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/jets.py) enumerates the possibilities.

**Next obstruction to seek.** Restrict the higher terms of the projective return using the required approach speed of the specified orbit. Exact solvability over the dyadic integers alone does not guarantee positive integer coefficients or irrational growth. The 83,984 zero-hit patterns still require rescaling.
