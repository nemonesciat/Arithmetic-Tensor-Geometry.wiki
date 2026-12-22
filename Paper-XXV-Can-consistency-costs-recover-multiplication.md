[[Paper library]] · [Statement index for XXV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxv) · [[Lean proof index]]

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXV) · [[Reusing the library]]
<!-- /library -->

**Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxv-reconstruction.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxv-reconstruction.tex) · [Selected Lean proofs](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Reconstruction.lean) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/reconstruction.py)

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxv/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxv/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

An observer knows the vector space, addition, scalar multiplication and unit. The hidden object is an associative multiplication over a finite field. The observer can request the exact shared-memory cost for permitted experiments. What can they reconstruct?

| Experiment | Conclusion |
|---|---|
| [[Two algebras with identical costs]] | Even all ordinary multiplier subfamilies can miss an isomorphism distinction. |
| [[Two coupled copies reveal multiplication]] | A single matrix at a time suffices at size two. |
| [[Can an internal observer recover multiplication]] | With sums and composition, length two suffices above dimension two. |
| [[What it costs to identify the hidden law]] | At fixed matrix size, exact coordinates can require exponentially many adaptive queries. |
| [[Changing the field of a reconstruction experiment]] | Compatible residue tables recover a marked integral tensor. |

**Review priorities.** Compare Theorem 2 with [Derksen, Klep, Makam and Volčič](https://arxiv.org/abs/2109.09418). They separate simultaneous similarity orbits using ranks of linear matrix pencils. Our special test uses minimum rank over unknown scalar shifts on the regular representation. The block elimination has precedents in [Higman linearization](https://arxiv.org/abs/2202.09883). Priority for the shift test and marked query bound is open.

Next · [[Paper XXVI Can a system discover its own consistency cost]]

Previous · [[Paper XXIV The cost of making a diagram commute]]
