# Hard questions without a selected wire

[[Paper XXI Accessible invariants]] · [Theorem 8, pp. 15–19](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxi-accessible.pdf) · [[Same trajectories different derivatives]]

The earlier construction selected one output. Can the orbit itself reveal a hard answer? In draft 3 the observer gets no special direction or measurement matrix.

## An intrinsic test of the cycle

A reversible computation runs forward, toggles a persistent bit by the answer, and uncomputes its work. The toggle survives the return. Let $A$ be the answer to the quantified Boolean formula. The reversible clock uses $C=2\cdot3^s+1$ ticks. Let $L$ be the odd number of layers per tick. The least projective period is

$$
\pi=LC(1+A).
$$

The counter rules out shorter returns. A nonempty word occupies one bank at a time. Distinct nonzero Boolean words cannot be scalar multiples, a fact preserved by the linear encoding. Thus even after forgetting overall scale, the period is even exactly on acceptance. The rank construction below is unnecessary for this test.

## A geometric test of the surrounding map

Compute the ranks of the Jacobian around the orbit. Subtract the smallest rank from each. This set of differences is unchanged by invertible linear conjugation, choosing another phase, or passing to projective differentials.

| Ordinary formula | Quantified formula | Differences in the second extension |
|---|---|---|
| Unsatisfiable | False | 0, 2, 4 |
| Satisfiable | False | 0, 2, 4, 5 |
| Unsatisfiable | True | 0, 2, 4, 6 |
| Satisfiable | True | 0, 2, 4, 5, 6 |

The first extension always gives 0, 2, 4. Both maps agree exactly on the whole forward subspace, including every encoded trajectory.

On the prescribed input family, asking whether an odd affine rank occurs is NP-complete, its complement is coNP-complete, and deciding whether the rank spread reaches six is PSPACE-complete. The minimum rank is twice the conserved Hamming weight minus two. The formula pair is retained in the prepared data. Membership in NP uses that preparation, with no such claim on arbitrary seeds.

## What was engineered?

The period test concerns the abstract cycle. The derivative test is intrinsic to the map and orbit together. The construction deliberately places the two answers in the derivative through extra local terms. Neither result establishes typical behavior, spatial homogeneity or a separation of complexity classes.

## Locality and conservation

Adjacent swaps place each controlled exchange on a consecutive triple. The banks wrap around a two-dimensional strip. Each output depends only on sites within one bank and four columns. The rule may vary across sites. Each bank transition preserves the number of decoded ones. It constrains the rank minimum while leaving the period and the maximum rank computationally expressive.

**Open question.** Can a single spatially homogeneous rule preserve these statements without extra layers dedicated to the derivatives?

[[Reversible computation on a regular tensor]] · [[Sources on computational tensor dynamics]]
