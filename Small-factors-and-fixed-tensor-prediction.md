# Small factors and fixed tensor prediction

[[Paper XXI Accessible invariants]] · Theorem 1

Can a fixed-dimensional integral quadratic tensor use extra precision to simulate arbitrary polynomial-space computations? At fixed prime the draft gives polynomial algorithms for both binary-time prediction and eventual vanishing of a coordinate, with precision charged explicitly.

## Local polynomial representation

For each residue vector $a$ modulo $p$, track the indicator of that residue class times every monomial in $x-a$ of total degree below $k$. Terms of degree at least $k$ vanish there modulo $p^k$. The target residue class is determined by $F(a)$ modulo $p$, so substitution and exact truncation give a linear update of size

$$
M=p^d\binom{d+k-1}{d}.
$$

At fixed dimension $d$ and prime $p$, this grows polynomially in the requested precision. The same algorithm applies if the requested output factors through a supplied polynomial update of bounded dimension even when the full tensor is large.

## Checking an infinite tail

Let $A$ be the update and $W$ the span of the initial linear representation and all its iterates. The images $A^jW$ shrink until stable. Each strict decrease divides cardinality by at least $p$. After $kM$ steps the image is stable, and the orbit there is periodic. For a linear readout, check the next $M$ outputs starting at $kM$. The characteristic polynomial propagates consecutive zeros forever, and periodicity excludes an earlier nonzero within this stable orbit if the tail vanishes.

This concerns explicit precision at one prime. Allow the prime to grow in binary, require an exact unbounded integer output, or change the observable, and the algorithm no longer gives the same conclusion.

[[The geometry of accessible invariants]] · [[Sources on computational tensor dynamics]]
