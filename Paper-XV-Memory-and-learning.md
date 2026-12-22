# Paper XV Memory and learning

<!-- library -->
[1 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XV) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-feedback-and-memory#paper-xv) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xv/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xv/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 1 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xv-behavior.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xv-behavior.tex) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MemoryLearning.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/learning.py)*

**Do memory and learning compete?** Sometimes. Fix the system, what is observed, what the learner may change, and the error being minimized. Different answers can occur even with the same stored histories.

## The controlled comparison

Let a unit complex number triple its angle and let the memory update by $w'=u+w/4$. Observe only the real part of memory. Sample the initial angle uniformly and hold the initial state fixed during differentiation.

| Change applied at each step | Mean square terminal sensitivity after $n$ steps |
|---|---|
| Real offset in memory | Between 1 and $16/9$ for every positive horizon |
| Angular offset | At least $(3^{n-1}-1)^2/8$ |

Both rows use the very same system at zero offset. The derivative for the first row is a geometric sum. For the second it is a sum of sines at distinct frequencies, whose squared contributions add under uniform sampling. The choice of trainable direction changes the conditioning even when the entire memory geometry stays fixed.

## The general test

Assume one uniformly expanding direction, uniformly contracting transverse dynamics, a dense curve tangent to expansion, and a mixing invariant probability with full support. A perturbation of a stored coefficient may turn into an angle change later. The test accounts for that deferred effect by summing all future contributions after dividing out the intervening expansion.

* If the total projection of the one-step forcing onto expansion vanishes everywhere, sensitivity of the state stays bounded.
* Otherwise **every fixed smooth scalar observation nonconstant on the attractor** has exponentially large sensitivity on a set of initial states of probability bounded below for every sufficiently long horizon. Those sets may depend on the horizon.

For [[Paper XIV Memory and angle]] the angular bias is in the second class. For simultaneous fitting of this bias and a terminal offset with noiseless planted squared-error labels, the Hessian condition number grows at least as a constant times $2.8^{2n}$. Singular cases count as infinite. This applies in the specified coordinates. Training only a final linear coefficient can have constant curvature. Larger sensitivity can also improve local statistical information when the other parameters are known.

## A case where both scores improve

Use equiprobable independent signs, newest first, in $X=(1-r)\sum_{j\ge0} r^j b_j$. Compare the worst separation between two-bit prefixes with the fraction of variance explained by an optimal linear prediction of each sign.

| Retention | Two-bit gap | Newest sign | Previous sign |
|---|---:|---:|---:|
| 1/8 | 0.1875 | 98.44% | 1.54% |
| 1/4 | 0.2500 | 93.75% | 5.86% |
| 3/8 | 0.1875 | 85.94% | 12.08% |

The first change improves both two-bit separation and prediction of the previous sign. The newest sign becomes harder to predict. The three rows have total linear memory score one across all lags. The best gap for $k$ bits occurs at retention $(k-1)/(2k)$ for $k\ge2$. No single retention is optimal at all depths.

For prior work see [Dambre et al. on computational capacity](https://www.nature.com/articles/srep00514) and [Zucchet and Orvieto on sensitivity to recurrent parameters](https://papers.neurips.cc/paper_files/paper/2024/hash/fbb07254ef01868967dc891ea3fa6c13-Abstract-Conference.html). The specific criterion and examples in the draft await independent review.

[[Catalogue of tensor dynamics]] · [[Memory precision and gradient stability]] · [[Two pasts in one smooth fiber]]
