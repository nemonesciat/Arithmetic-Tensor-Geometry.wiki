# Paper XXI · Which invariants can we compute?

<!-- library -->
[9 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxi/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXI) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XXI](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxi) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxi/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxi/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

[Twenty-page draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxi-accessible.pdf) · [LaTeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxi-accessible.tex) · [Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/accessible.py) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Accessible.lean)

A coordinate is eventually zero if it vanishes at every sufficiently late time. Deleting a finite stretch from the beginning changes nothing about that answer. We can therefore use it as an invariant of a trajectory, even when the coordinate itself moves.

Consider $F(x)=T(x,x)$ where the two input slots of the integral tensor are symmetric. Work modulo $p^k$ at a fixed prime. The dimension and tensor are supplied unless fixed, precision is charged in full and the requested time is written in binary.

| Regime | Is the coordinate zero at time N? | Does it eventually stay zero? |
|---|---|---|
| Fixed dimension, precision varies | P | P |
| Powers of two, fixed precision | P | P |
| Powers of two, precision varies | P | coNP-complete |
| Odd prime, even at any fixed positive precision, dimension varies | PSPACE-complete | PSPACE-complete |

These are claims of the review draft. They concern worst-case decision problems, with no assumption that the classes are distinct.

## Five investigations

1. **Arithmetic domains.** [[Predicting quadratic tensors modulo powers of two]] explains why mixed terms reappear at four while fast prediction survives. The third and fourth pages contain the proofs.
2. **Fixed tensors.** [[Small factors and fixed tensor prediction]] gives an exact finite representation for every fixed dimension and prime. Variable precision alone does not supply universality for these two problems unless P equals PSPACE.
3. **Accessible invariants.** [[The geometry of accessible invariants]] gives the exact linear cost formula, a tractability test and a case where deciding the necessity of the final measurement is PSPACE-complete.
4. **Fractal memory.** [[A contracting sensor with a hard invariant]] computes the dimension of a family of limits and distinguishes supplied digits from generated dynamics.
5. **Geometry as computation.** [[When tensor contractions implement logic]] compares two arithmetic mechanisms and explains the scope of the three-body analogy.

## Draft 2 · Theorem 7

[[Reversible computation on a regular tensor]] combines regularity, three-index symmetry and bounded incidence with a permutation on encoded states. The same physical output has an easy coarse invariant and a PSPACE-complete fine invariant. [[A six variable regular gate]] isolates the Lean-checked common-zero lemma. The full restriction theorem and priority remain under review.

## Draft 3 · Theorem 8

[[Hard questions without a selected wire]] studies projective period parity and the ranks of the differential around the orbit. [[Same trajectories different derivatives]] describes every symmetric extension before regularity and sparsity restrictions. The two new examples give the same dynamics on the forward subspace with different complexity for rank questions. See pages 15–19.

## Review

Start with [[Can one measurement be discarded]] for a self-contained question. [[Sources on computational tensor dynamics]] distinguishes earlier work, proof dependencies and unresolved priority. The original ten Lean statements and the new gate module compile. The complexity classifications and reductions are written proofs pending independent review.

[[Paper XX The geometry of observation]] · [[Catalogue of tensor dynamics]] · [[Generation evolution and observation]]
