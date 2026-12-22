# Paper XII Comparing tensor powers under embeddings that preserve iteration

<!-- library -->
[5 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XII) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-groups-and-simulation#paper-xii) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 2 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xii-embeddings.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xii-embeddings.tex) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/FeedbackSpectrum.lean)*

**What changes when an output becomes the next input?** In an ordinary tensor comparison one may use separate maps for input and output. In a simulation required to work at every depth a single injection $J$ must satisfy $JF=GJ$. Then applying the rule and translating to the larger system give the same result in either order. In characteristic zero polarization makes this exactly an embedding of the associated commutative, possibly nonassociative algebras.

## A proposed comparison

Write $A\le B$ for such an embedding. Write $A\lesssim B$ when for every sufficiently large $n$ a power of $A$ embeds in $r_n$ parallel copies of the corresponding power of $B$, with $\log r_n=o(n)$.

$$
A^{\otimes n}\le (B^{\otimes n})^{\oplus r_n}.
$$

A real spectral point takes the scalar algebra to one, adds on direct sums, multiplies on tensor products and respects embeddings. Every such number gives a necessary inequality for conversion by taking $n$th roots. The completeness hypotheses of Strassen's theorem need checking for each order. In this order a nonassociative rule cannot be embedded in any number of independent scalar coordinates.

## A test that can see feedback

Feed four independent inputs through $(ab)(cd)$ and form the matrix with row indices $a,c$ and column indices $b,d$ and the output. Its rank is a spectral point. The calculation works for any fixed binary tree and any matrix flattening. A product-preserving injection restricts the whole tree, direct sums give separate blocks, and tensor products give Kronecker products after rearrangement.

Take $e_1e_2=0$ and compare the two rules below.

| Values of $e_1^2,e_2^2$ | Rank across the indicated cut |
|---|---:|
| $e_1,e_2$ | 2 |
| $e_1+e_2,e_1+2e_2$ | 4 |

They are related by an output change of determinant one. In the matrix each row $(i,j)$ can be nonzero only in its own column block, where it holds $e_i^2 e_j^2$. Exactly two or four rows survive. At power $n$ the resulting lower bound is $2^n$ copies of the first rule to simulate the second. This example is separate from the three named dyadic rules in Paper XI.

## Why all real points together can still fail

For a permutation on a set $X$, take the basis product $e_i^2=e_{\sigma(i)}$ with distinct basis vectors multiplying to zero. Write $C_d$ for one cycle of length $d$. The sum of basis vectors is an idempotent, and $C_d\otimes C_d$ is $d$ copies of $C_d$. Any real point must therefore satisfy $x\ge1$ and $x^2=dx$, forcing $x=d$. Every real point collapses to dimension on these systems.

Two fixed coordinates and one swapping pair have the same dimension. The former is associative and the latter is not. The swapping pair can never embed in parallel fixed coordinates, even after taking powers. Even the entire arithmetic rate set is the same singleton in both cases.

## A complete criterion for this family

Let $p_X$ be the least common multiple of the cycle lengths. For nonempty systems the draft proves

$$
E_X\lesssim E_Y\quad\Longleftrightarrow\quad |X|\le |Y|\quad\text{and}\quad p_X\mid p_Y .
$$

An embedding corresponds to an invariant subset of $Y$ mapping onto $X$ compatibly with the permutations. Different columns have disjoint supports, and squaring carries each support to its successor. Conversely sum basis vectors on each fibre. The period condition follows immediately. For sufficiency, almost every long tuple from $Y$ meets every cycle, hence has full period. A constant $2p_Y$ copies eventually supply enough full cycles to cover every source orbit.

Dimension is an ordinary real spectral point. Period takes values in the positive integers ordered by divisibility, with least common multiple for both operations and a separate empty element. This second kind of value records information that all real points lose.

**A fixed auxiliary cycle changes the answer.** Supply both sides with the same cycle of length $\mathrm{lcm}(p_X,p_Y)$. All product cycles now have that length, and dimension alone decides conversion. This is a different resource allowance.

## Why the three binary rules cannot simulate each other

Section 6 of the paper splits the common binary pencil over the dyadic field extended by the square root of six. The structure matrices have no zero entries. Their positive tensor powers give simple algebras, so one nonzero projection of any embedding into parallel copies is already injective. At equal powers the dimensions match, forcing an isomorphism.

The largest ordinary absolute cross ratios of the rational ratios in the split matrices are 95 for the original rule, 15 for the rotation and $115/19$ for the third rule. These maxima multiply under tensor products and are invariant under the allowed basis permutations and rescalings. Distinct maxima rule out isomorphism at every equal power. The same calculation gives infinitely many mutually incomparable output shears with identical full fractional rate spectra.

## Beyond permutation systems

[[Tensor feedback and time]] separates time, parallel composition and evolution of the rule itself. [[The cost of a feedback catalyst]] gives the four complete tests of Section 9, the minimum dimension in Section 10 and the limit of that result for the binary rules. The field symmetry and time shift must be tested jointly.

Section 11 also shows that a finite list of tree flattening ranks is constant outside a finite exceptional set of integer shears. A single labelled projective answer at $(0,1)$ recovers the shear parameter exactly. This comparison uses exact outputs, so its cost differs from observing a bin.

## Open direction

Can we extend completeness to active products that remain mixed over a splitting field? In particular, can a real semiring character separate the specific binary rules of [[Paper XI One tensor orbit three arithmetic spectra]]? The paper gives a counterexample to unrestricted real completeness, not a general duality theorem.

[[The dyadic output orbit and its distributions]] · [[Counting distinguishable arithmetic outputs]] · [[Literature watch]]

[[The sharp universal rank exponent]] · [[Rank under feedback]]
