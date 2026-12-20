# Six rational directions

*[[Paper XVII The geometry of arithmetic memory]] · [Draft 2, Sections 8–9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvii-emergence.pdf#page=7) · [Exact enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/regular_memory.py)*

**Question.** Can an integer seed generate an algebraic irrational rate under one regular quadratic map? The algebraic part remains open. We can now settle rationality for every rational direction of one such map, including the small seed $(1,2)$.

At two take the Fibonacci example from [[Paper XI One tensor orbit three arithmetic spectra]].

$$
F(x,y)=(2y(x+2y),x(y-x)).
$$

It has no nonzero common zero over characteristic zero. Let $c_n$ be the minimum dyadic valuation in the unnormalized pair at time $n$. The rate is the limit of $c_n/2^n$.

## Complete rational exception list

An integer seed other than the origin has rational rate precisely when it lies on one of these six lines.

| Primitive representative | Next primitive representative | Rate of representative |
|---|---|---|
| $(0,1)$ | $(1,0)$ | $4/3$ |
| $(1,-1)$ | $(1,-1)$ | $1$ |
| $(1,0)$ | $(0,1)$ | $2/3$ |
| $(1,1)$ | $(1,0)$ | $5/6$ |
| $(2,-1)$ | $(0,1)$ | $7/6$ |
| $(4,1)$ | $(1,-1)$ | $3/2$ |

Multiplying a representative by a nonzero integer adds the dyadic valuation of the multiplier.

## Why it works

Normalize after each step. Every primitive pair enters the odd first-coordinate chart in at most two steps. On that chart the possible returns have pulse blocks 1 and 02. Discounting in base two changes 02 into 10 without changing the value. The resulting binary address parses uniquely into 1 and 10. Each inverse return contracts by one dyadic digit. Thus an eventually periodic expansion forces a repeated projective state. The reverse implication follows by summing a periodic tail.

For a coprime pair the output gcd divides 12. Its larger output magnitude is at least one eighth the square of the input height, where height is the maximum absolute coordinate. Primitive height above 96 therefore grows without bound. Starting with all 11,224 directions of height at most 96, retain those whose next primitive state is still in the candidate set. Successive counts are 172, 18, 8, 6 and 6. This last step is computer assisted.

The example $(1,2)$ needs no enumeration. Its successive primitive states begin $(20,1)$, $(11,-95)$ and $(17005,-583)$. This proves escape and therefore irrationality. Haar-almost-sure transcendence from Paper XI does not resolve a specified rational point.

## What cannot be hidden in the tensor?

Suppose a larger polynomial map reproduces exactly the two branches from [[Algebraic irrationals from arithmetic feedback]] up to common scaling on two nonvanishing polynomial readouts. Each branch condition is an algebraic equation. On the orbit closure each irreducible component forces a single label. Tracking those finitely many components forces eventual periodicity. An exact algebraic realization of these two branches cannot write the irrational address.

Selecting by divisibility is a different mechanism. The map above realizes two return lengths through the parity of a normalized ratio. See [[The cost of irrational arithmetic growth]] for restrictions on that mechanism.
