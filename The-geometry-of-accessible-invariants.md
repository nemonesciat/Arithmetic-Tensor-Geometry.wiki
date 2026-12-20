# The geometry of accessible invariants

[[Paper XXI Accessible invariants]] · [[Can one measurement be discarded]]

## What counts as information?

On a specified affine family of seeds let $f(z)$ be the answer about the orbit, with $q$ varying parameters in $R=\mathbb Z/p^k\mathbb Z$. Permit fixed linear measurements of these parameters, each returning one ring element. Decoding may be arbitrary. The fixed part of the seed and the rule are known.

A translation $v$ is invisible if $f(z+v)=f(z)$ for every $z$. All such translations form a submodule $H$. Write $\bar H$ for its image modulo $p$ in the ambient parameter space. The least number of measurements is

$$
w(f)=q-\dim_{\mathbb F_p}\bar H.
$$

Every sufficient measurement has kernel inside $H$. A matrix with $w$ rows leaves at least $q-w$ independent directions after reduction of its kernel, by elimination over the prime power ring. Conversely lift a basis of $\bar H$ to periods, complete it to a basis and read the other coordinates. This proves equality.

**Why reduction matters.** Over the integers modulo four the question “is x even?” has two periods, zero and two. Both reduce to zero. We still need one measurement. The formula charges whole ring measurements, not bits.

## How do we find the geometry?

For a full linear output sequence over an odd field, start with the output kernel. Repeatedly remove directions $v$ for which some $T(v,e_i)$ leaves the current subspace. This means taking the intersection of the relevant inverse images at each step. The surviving kernel defines the smallest closed linear quotient. If its dimension is bounded, [[Small factors and fixed tensor prediction]] gives an efficient procedure.

For a single invariant this can overestimate the need. A shift that squares each next coordinate and appends zero eventually erases everything. Predicting the entire history of its first coordinate requires all directions in a closed linear quotient, yet its eventual zero answer is constant.

On the other hand, [[Can one measurement be discarded]] shows that finding even the last invisible direction can be PSPACE-complete when the predicate is specified by a tensor and seed family. The formula for cost and the algorithm to determine it are separate mathematical questions.

## Next question

Can a polynomial-time test recognize a large class of inexpensive invariant observations beyond those coming from small closed factors? A useful candidate would be a filtration where directions become invisible after a bounded number of changes of precision.
