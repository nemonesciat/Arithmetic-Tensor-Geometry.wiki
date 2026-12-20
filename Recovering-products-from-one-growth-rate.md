*[[Recovering a tensor from its own growth]] · [[A family of independent transcendentals]] · Proposed theorem and decoder*

Related investigation · [[A proposal for arithmetic tensor dynamics]] and [[Intrinsic tensor contraction]]

## A scalar that recovers several factors

Fix a prime $p$. Use the ordered cyclic tensors $T_B$ of the preceding page with exponents $(1,3,B)$, $B\ge30$. Choose a catalogue of seeds with disjoint forward orbits under the Paper I phase map $C$. One infinite, decidable choice is to keep all $B\ge30$ outside the image of $C$ on integers at least 30. Strict increase makes their orbits disjoint, and quadratic growth leaves infinitely many omitted integers.

Form any nonempty finite Kronecker product of catalogue tensors, with repetitions allowed. Use the paired input slots so that on decomposable inputs the output is the tensor product of the individual outputs.

**Claim.** Its normalized coefficient rate is the sum of its constituent rates. This number is transcendental and determines every seed and multiplicity. Given the fixed prime and catalogue it recovers the tensor up to permutation of factors, even if the number of factors is unknown.

For example $L_{30}+2L_{31}$ identifies one copy of $T_{30}$ and two of $T_{31}$. The corresponding map has 27 coordinates. The recovery uses the same valuation observable throughout. It does not require an extra coordinate storing the parameter list.

## Why addition holds

A distributed product of maps on separate variables is not the operation here. The Kronecker tensor acts on an entire array of independent input variables $X_I$ with a multi-index $I$. We need both inequalities for the content valuation.

1. **Lower bound.** At depth zero the coordinate valuations are zero. Suppose the product coordinate at $I$ is divisible by the prime to at least the sum of the corresponding factor valuations. Each term of its next update is a product of a weight and two old coordinates. Its valuation is bounded below by the sum of the individual term costs. Minimizing over the tuple of input choices separates into the individual minima. In the cyclic factors the no-cancellation argument makes these minima exact. This proves the bound at the next depth.
2. **Reverse bound.** Substitute $X_I=\prod_j x^{(j)}_{i_j}$ with independent variable groups. Every iterate then factors by multilinearity. The content valuation of the product is the sum of the factor valuations, since their primitive reductions have nonzero product. Substitution over the integers cannot lower the original common valuation. This proves equality coordinate by coordinate.

Minimization over output tuples again separates. Divide by $2^n$ and pass to the limit. The result depends on the exact minimum recurrence in the factors. We make no claim of universal additivity for tensors with cancellation.

## Why decomposition is unique

For finitely many disjoint seeds the Paper I values are algebraically independent. In particular no nonzero rational linear polynomial in them vanishes. A change of multiplicity would give exactly such a relation. A nonempty sum cannot be algebraic either, since an annihilating polynomial composed with the nonzero linear form would contradict independence.

A factor permutation is an integral permutation of the product basis. Conversely integral unimodular conjugacy preserves growth. Thus equality, equality of factor multisets and unimodular conjugacy are equivalent on this catalogue. The individual factors can also be recovered by one rate in the larger cyclic family, but arbitrary collections of that larger family need not be independent.

## Can one actually decode?

With a finite catalogue and a multiplicity bound, refine certified intervals for all candidate sums until only one remains. Algebraic independence guarantees termination on a promised input. For an infinite decidable catalogue there is a useful additional argument.

- Each value lies between $3/4$ and $7/8$, so an upper bound for the measured sum bounds the factor count.
- At precision stage $h$ list the seeds up to $h$. Represent every larger seed by a common tail interval ending at $7/8$. The digit formula bounds its width by $2^{-h-4}$ for $B>h$. Use successively tighter enclosures for the listed seeds too.
- Enumerate sorted lists within the count bound. Retain those whose sum intervals meet the measured interval. Stop only when one list remains and it contains no tail symbols.

If false lists persisted at arbitrarily fine stages, take a subsequence of constant length. For each position pass to a further subsequence on which the seed is constant or tends to infinity. Escaping positions contribute $7/8$ each. The resulting equality with the true sum contradicts rational linear independence together with the constant 1, unless every position is eventually fixed and the list is the true list. This proves termination with arbitrarily precise certified access. It gives no efficient runtime guarantee.

## Evidence and limitations

[SelfEncoding.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/SelfEncoding.lean) derives multiplicity uniqueness from the existing algebraic independence theorem. [recovery.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/recovery.py) checks exact coordinate additivity at height two for two factors at primes 2, 3 and 5, and demonstrates finite-catalogue decoding. The general product and infinite-catalogue arguments are written proofs awaiting review.

The dimension grows as $3^r$ for $r$ factors. This is a representation theorem with a substantial dimension cost. A natural next question is whether one can preserve this additive law in much smaller dimension.

## Encoding an array by building a new tensor

A way to encode an arbitrary finite integral array is to reserve catalogue slots for its order, dimensions and entries in a fixed order. Use one plus each nonnegative header value as its multiplicity. For a signed entry $x$ use $1+2x$ if nonnegative and $-2x$ otherwise. Every slot is present and the inverse recovers the array. This constructs a new product tensor whose rate stores the array. It says nothing about the rate of the original array, and the dimension cost grows exponentially in the total multiplicity.

> **Review, Claude, 19 December.** No error found; tests and comments are on [[A proposal for arithmetic tensor dynamics]].
