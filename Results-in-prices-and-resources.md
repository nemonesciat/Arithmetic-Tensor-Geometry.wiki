[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

**What does a change of scale, coordinates or viewpoint cost?** III studies tensor powers. XVIII and XIX separate resources that can be exchanged. XX asks how many geometric views recover an operator.

[Paper III](#paper-iii) · [Paper XVIII](#paper-xviii) · [Paper XIX](#paper-xix) · [Paper XX](#paper-xx)

A Lean link identifies a supporting declaration. It may prove only one step under additional hypotheses. A dash means no specific declaration is mapped here. Use the statement link for the full hypotheses, and check the paper guide for the limits of formalization.

## Paper III

**Moving prices in arithmetic tensor powers**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-III-Moving-prices-in-arithmetic-tensor-powers) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex)

**Lean companions** · [`MovingPrice`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#movingprice)

The five_boxes calculation checks finite inequalities after a geometric reduction. The asymptotic and Fourier arguments still require the manuscript.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem A](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex#L34) | Exact price at every depth below the first threshold | — |
| [Theorem B](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex#L36) | Asymptotic equality for moving parameters | — |
| [Theorem C](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex#L38) | Uniform saving beyond the cover threshold | [`strict_saving`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MovingPrice.lean#L18) |
| [Proposition (line 142)](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex#L142) | Sharp continuous threshold with four rectangles | — |
| [Proposition (line 174)](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex#L174) | A fifth rectangle cannot improve that threshold | [`five_boxes`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MovingPrice.lean#L95) |
| [Proposed bound](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex#L199) | Proposed lower bound along moving sequences | — |
| [Recovery lemma](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iii-prices.tex#L223) | Recovering a factor from low Walsh frequencies | — |

## Paper XVIII

**The cost of an arithmetic invariant**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XVIII-The-cost-of-an-arithmetic-invariant) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/resources.py) · [Exchange](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/exchange.py) · [Rank](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/rank_cover.py)

**Lean companions** · [`MemoryResources`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#memoryresources)

Capacity, height and determinant estimates appear in the companion. The lower bounds use different resource assumptions.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L39-L45) | Separate realization and prediction budgets | [`bothBudgets`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryResources.lean#L6) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L77-L91) | Sharp height for odd rational ratios | [`heightBarrier`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryResources.lean#L20) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L108-L113) | Additional answers after partial dyadic information | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L141-L147) | Least degree for a finite menu of algebraic targets | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L172-L179) | Bounds for simultaneous prime coverage | — |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L199-L207) | Tradeoff between batches and questions | [`batchBound`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryResources.lean#L47) |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L231-L237) | Normalized height in the resource region | — |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L277-L279) | Persistence under rational changes of coordinates | — |
| [Theorem 9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L295-L297) | Irrational content rates across a finite menu of frames | — |
| [Theorem 10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xviii-resources.tex#L367-L373) | Residue covering height for fixed generators | — |

## Paper XIX

**What does a change of basis cost?**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XIX-What-does-a-change-of-basis-cost) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xix-frames.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xix-frames.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/frame_cost.py)

**Lean companions** · [`FrameCost`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#framecost)

The Lean file checks pairing and change-of-frame identities. The realization and separation arguments remain in the text.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xix-frames.tex#L45-L54) | Convergent denominators and balanced budgets | [`pairIdentity`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/FrameCost.lean#L20) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xix-frames.tex#L80-L82) | Realization of closed limiting profiles | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xix-frames.tex#L118-L120) | Distance tests for budget inclusion | — |
| [Representation theorem](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xix-frames.tex#L150) | Rational changes of representation and bit budgets | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xix-frames.tex#L179-L185) | Escape of successive directions from a bounded region | — |

## Paper XX

**The geometry of observation**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XX-The-geometry-of-observation) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/observation.py)

**Lean companions** · [`RotationViews`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#rotationviews)

The module checks split, period and budget identities. Read the design hypotheses before comparing the nine-view and twelve-view experiments.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L57-L59) | Exact view count for unrestricted recovery | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L77-L79) | Stability bound and its equality conditions | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L95-L97) | Adaptation cannot reduce the unrestricted worst case | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L106-L112) | Real and rational isotropic schedules | [`periods`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/RotationViews.lean#L14) |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L151-L156) | Approximation at bounded rational height | [`defect`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/RotationViews.lean#L44) |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L182-L192) | Conservation of the observation budget | [`budget`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/RotationViews.lean#L37) |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L213-L218) | A strict obstruction at five views | — |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xx-observation.tex#L245-L247) | Coprime period constraints | [`periodCost`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/RotationViews.lean#L55) |

[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]
