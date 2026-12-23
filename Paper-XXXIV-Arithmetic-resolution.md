# Paper XXXIV · Arithmetic resolution and the geometry of predictability

<!-- library -->
[2 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxiv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXXIV) · [[Reusing the library]]
<!-- /library -->

Review draft · [Manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxiv-resolution.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxiv-resolution.tex)

**Can the arithmetic representation determine which behaviors remain realizable and distinguishable?** Yes, for a fixed coordinate lattice. Transporting the lattice together with the dynamics restores conjugacy.

## Theorem 1 · A strict reversal

Start at zero. Each drive d sends w to 0.01w + d. Take B = (0.55,0), C = (0.336,0.448). Reflect with the matrix having rows (0.6,0.8) and (0.8,−0.6). Before rounding, BC strictly wins for the common mean quadratic loss in both frames. With nearest integer rounding after each step, BC ends at zero and CB at (1,0). In the reflected frame these outcomes exchange. Zero has strictly lower loss in each frame. [Lean checks the integer-scaled endpoints and comparisons](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Orientation.lean).

## Theorem 2 · One saved remainder

For symmetric step matrices with eigenvalues between 0 and 1 − ημ and lower bound 1 − ηL, save the remainder after each rounding and return it at the next step. With D the grid cell radius, the visible state error is at most D(1 + √(L/μ)) for any horizon from matching initial states. Storage error at most B in norm adds at most B/(ημ). [Lean checks scalar mixing and induction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Residual.lean). The spectral argument is in the draft. [Error feedback](https://proceedings.mlr.press/v97/karimireddy19a.html) and [fixed-point optimization](https://arxiv.org/abs/2301.09511) have substantial precedents.

## A ranking can improve while a winner becomes harder to distinguish

Of 160 triples at spacing 1/256, 138 had a unique winner at every orientation. In 95 of those 138 the winner changed. In one ridge example the winners were orders 23, 22 and 7 as the angle increased. The initial RMS update, grid and contraction were unchanged.

| Method | Agreement with unrounded pairs | Unique minimum |
|---|---:|---:|
| Nearest | 83.78% | 454/480 |
| Stochastic | 84.32% | 460/480 |
| One binary64 remainder vector | 97.86% | 408/480 |

These summaries reuse synthetic seeds. A tie earns half credit. The experiments establish no sharp universal transition. Next test whether feedback concentrates near-optimal schedules in a few observable lattice cells and how many extra residual bits buy separation at the minimum.

[[Paper XXXIII Learning order]] · [[Paper XXXIV Arithmetic resolution]] · [Experiment archive](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/03-optimization/representation) · [TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Schedule-Order)

[[Theory of arithmetic realizations]] · [[Paper XXXV Arithmetic realizations]] · [RoundedDynamics in Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RoundedDynamics.lean)

Related work · [Paper LI · The information economy of learning](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-LI-The-information-economy-of-learning) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/li.pdf) · [Protocol](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_protocol.md)
