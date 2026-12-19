*[[Volume III project one]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Sections 19–20, Theorems J and K · Proposed proofs for independent review*

## Can a graph explain a transcendental number?

For the dyadic example in Paper IV, certain corners of a price graph carry enough information to reconstruct exceptionally accurate rational approximations to its limiting value. You need the exact slopes, the intercept and the switching price. The visual impression of a staircase is insufficient.

The first step is to distinguish two experiments.

| Function | What is charged? | What we can establish |
|---|---|---|
| $F(r)$ | Each individual spin inspected at a prescribed site | Rational at every rational price, with eventual repetition of the normalized lattice |
| $C(r)$ | Each retained block, with block heights restricted to multiples of three | A rule for extracting Liouville approximations from the corners |

Both approach the same Liouville number $\lambda$. A conversion from one block to its skeleton costs approximately two sites, but arbitrary site observations are a larger class. We have no theorem identifying the corners of the two functions.

## Read one corner

Let $M_n$ be the least root-conditioned valuation of a free tree of binary height $3n$. The block price is

$$
 C(r)=\inf_{n\ge0}(M_n+r)/8^n.
$$

A line of slope $8^{-n}$ represents a particular block size. At a switch to slope $8^{-k}$ the two plans have equal price. In the finite hull through index 480 we see switches from 8 to 39 and from 43 to 376. For the first switch, multiply the price by 392 and round to the nearest integer. It gives 38880. The reconstructed fraction is

$$
 \frac{M_8+38880/392}{8^8}=\frac{13308395237}{205520896}.
$$

This is precisely the rational approximation from Section 3 after adding the binary shift 53. It was obtained here from a price intersection. [Replay the finite graph and verify both examples](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/companions/price-geometry).

## Why it keeps working

Let $D_n=8^n\lambda-M_n$. The gap below the limiting height of line $n$ is $(D_n-r)/8^n$. If the next line is very far away in index, the switch price is extremely close to $D_n$. The relation at the corner is exact.

$$
 D_n-r_*=(D_k-r_*)8^{n-k}.
$$

That observation alone cannot yield a small denominator. The second ingredient comes from the valuation dynamics. During the long descending part of a phase the valuation increments follow an arithmetic progression. Discounting that progression gives a rational expression with denominator dividing 49. The peak can occur one step earlier, which costs a factor eight. Thus the grid is $1/392$.

The clock proves that each sufficiently late phase supplies an exposed peak, followed by a jump past the end of the phase. Eventually the test $k>2n$ singles out these exits. The rounded reconstruction

$$
 Q_n=\frac{M_n+\mathrm{round}(392r_*)/392}{8^n}
$$

has error $Q_n-\lambda=\eta 8^{-e}$ for some $0<\eta<1$, where $e$ is the phase end and $e/n$ grows without bound. The denominator is at most $392\cdot 8^n$. The strictly positive errors therefore beat every fixed inverse power of that bound. This is the Diophantine step in the argument.

The geometry selects the windows. The arithmetic recurrence supplies the grid and proves that the error never vanishes. Neither a graph with many corners nor an arbitrary succession of rational values would suffice.

## What to investigate next

Can the unrestricted individual-read price recover the same windows? [[How a lattice evolves with price]] explains its finite orbits. Seek the first price at which a particular normalized orbit stops being optimal, and compare the resulting switches with the cut indices. A second question is whether another polynomial clock produces a different rounding grid. These are open questions.
