[[Paper library]] · [Statement index for XXVI](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxvi) · [[Lean proof index]]

<!-- library -->
[6 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxvi/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXVI) · [[Reusing the library]]
<!-- /library -->

**Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxvi-internal-cost.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxvi-internal-cost.tex) · [Seven Lean results](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/InternalCost.lean) · [Experiments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/internal_cost.py)

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxvi/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxvi/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

Paper XXV supplied the minimum cost to the observer. Here each experiment returns one field element. Can the observer discover the cost and the multiplication itself?

| Question | Answer |
|---|---|
| [[What can a world discover about itself]] | The record determines a smallest explanation and the minimum cost forced by any explanation. |
| [[The first experiment that separates two worlds]] | Height $2n-1$ is sharp for distinguishing costs of minimal systems of dimension at most $n$. |
| [[The geometry of indistinguishable worlds]] | Even knowing the dimension and preparing a basis can leave every cost from one to $n-1$ possible. |
| [[Measuring the minimum without a cost oracle]] | With calibrated probes, an unknown linear map costs exactly $n^2-1$ scalar queries in the worst case. |
| [[Why both sides of a product matter]] | For arbitrary bilinear laws, cost, isomorphism class and table each require $n^3$ queries under the two-sided protocol. |

**For review.** The classical height upper bound and minimal realization come from [Marušić and Worrell, Proposition 11](https://jmlr.csail.mit.edu/papers/volume16/marusic15a/marusic15a.pdf) and [Kiefer, Marušić and Worrell](https://arxiv.org/abs/1410.5352). Please check the cost comparison, sharp witness, exact leaf count and calibration assumptions. Priority for these applications is open.

Previous · [[Paper XXV Can consistency costs recover multiplication]]
