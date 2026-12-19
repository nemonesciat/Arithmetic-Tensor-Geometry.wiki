# Five ways to iterate a tensor

*Lead 5 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

The operation determines the state space and the comparisons that make sense.

| Operation | State after a step | A useful test |
|---|---|---|
| Tensor with a fixed factor | A larger tensor | Normalize log cost by depth |
| Feed output back | A vector in the original space | Test escape or periodicity |
| Apply changes of basis | A point of an orbit | Specify the group and normalization |
| Raise precision | A compatible system of residues | Ask whether decompositions lift |
| Contract a network | A tensor on its free legs | Specify the graph and pairings |

Raising precision describes an inverse system of reductions. A low-precision tensor has many lifts. A sequence of arbitrary basis changes likewise has no intrinsic time evolution until a rule chooses the next change.

## A convergence theorem for the fourth row

Fix an integral tensor $T$ and write $r_k$ for the least length of a product decomposition modulo $p^k$, $k\ge1$. Then
$$
\lim_{k\to\infty} r_k=\operatorname{rank}_{\mathbb Z_p}(T)
$$
where the right side means the least length using integral $p$-adic factors.

Reduction makes $r_k$ nondecreasing. Coordinate expansion bounds it by the number of entries. It stabilizes at an integer $r$. Pad shorter lists by zeros. In the compact space of all length-$r$ tuples of integral $p$-adic factors, the tuples solving the equation modulo $p^k$ form nested nonempty closed sets. Their intersection gives an exact list. Conversely every exact list reduces at every level. No prior compatibility of the minimizing lists was needed.

For $C_{-1}$ at 5, two integral products suffice at every finite precision by the lifted square root of $-1$. Three are necessary over the rationals. See [[When the price has no minimum]]. This also separates integral $p$-adic rank from the demand for an exact list over the local ring of rational numbers.

**Next question.** Can the last jump in $r_k$ be bounded in terms of input size? Format alone fails already for $\operatorname{diag}(1,p^M)$, whose second slot first appears at $k=M+1$. For a specified tensor family, which extra data bound the stabilization depth of its powers?
