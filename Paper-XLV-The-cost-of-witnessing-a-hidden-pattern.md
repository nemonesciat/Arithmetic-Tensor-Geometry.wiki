# Paper XLV · The cost of witnessing a hidden pattern

<!-- library -->
[3 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLV) · [[Reusing the library]]
<!-- /library -->

[Paper XLVI · One reading or two?](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLVI-One-reading-or-two) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvi-pascal.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/PascalWitness.lean) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/pascal_witness.py)

Review draft. Under the same binary evolution, an observer can verify every finite prefix of a record yet have no algorithm for constructing one compatible infinite history.

**Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlv-witness.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlv-witness.tex) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/witness_game.py) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/WitnessGame.lean) · [[Determinacy and axiomatics in arithmetic tensor geometry]]

A designer secretly fills a four-dimensional binary cube with eight plus signs and eight minus signs. The observer tests for a signal against an all-zero reference. One setting retains two coordinates and averages out the other two. It returns four means. One nonzero mean is a witness.

If the sign is the product of the signs of coordinates 1 and 3, the only successful setting retains 1 and 3. Averaging either factor away gives zero. Six pairs give six possible hiding places. Why should testing all six settings suffice against *every* legal pattern?

## The budget matters

Count the average number of coordinate flips that change the sign at a uniformly chosen point. Give the designer a budget of two. Every such balanced pattern has a nonzero Fourier component involving at most two coordinates. Retaining those coordinates reveals it. Allow three and a product of three signs defeats the entire menu.

| Coordinates | Retained | Designer budget | Settings needed in worst case |
|---|---|---|---|
| 4 | 2 | 2 | 6 |
| 10 | 5 | 5 | 252 |
| 20 | 10 | 10 | 184,756 |

A disclosed successful setting costs one test to check. At 20 coordinates a setting returns 1,024 means. These are counts of instrument settings. They are not bit or runtime bounds. The successful setting may itself require advice to find.

## The three results

**1. Adaptive search.** Follow the all-zero replies. Before the first witness this is the only possible path. Worst-case guaranteed detection therefore costs exactly the price of a cheapest list that detects every admissible pattern. This standard certificate argument does not apply unchanged when the goal is reconstruction.

**2. A geometric reduction.** On a product of cycles fix one even divisor of each side length as that axis's window width. Each test averages a chosen subset of axes over those widths at every position. To hide from all purchased tests, choose axes touching every test. Charge twice the directional weight divided by the width for each chosen axis. The cheapest such choice equals the minimum weighted boundary per site among *all* balanced hiding patterns. Multiplying alternating stripes realizes the price. The proof uses commuting rational projections and counts sign changes along paths.

A check on the 6 by 2 grid caught a necessary qualification for the stronger replacement statement. With width two on both axes, a single split across the long axis costs one third. Every nonempty product of width-two stripes costs at least one. When all tests already detect the original pattern, the cheapest balanced split is a valid fallback.

**3. Covering designs.** If each test retains a fixed number of binary axes, its retained set must contain each affordable support somewhere in the list. This gives a classical [covering design](https://arxiv.org/abs/math/9502238). With equally many retained and averaged axes and budget equal to the retained count, a uniform random list of b distinct settings guarantees exactly b divided by the total number of settings in the worst case.

## Evidence and limits

The Lean file proves the list reduction, a transfer theorem conditional on domination, and the absence of a uniform threshold plan. The geometric domination proof and random probabilities remain manuscript arguments. The experiment checks 39,534 balanced masks across four grid and width settings. The possible contribution is the unequal-axis replacement theorem and its use for whole fields. Compare [Boolean analysis](https://arxiv.org/abs/2105.10386), [decision tree complexity](https://www.sciencedirect.com/science/article/pii/S030439750100144X) and [certificate games](https://arxiv.org/abs/2211.03396). Priority remains open.

The fixed-width assumption excludes the two-width example in [[Paper XLIV What it costs to make one ball look like two]]. Next vary widths on one axis, or price a single position instead of a field.

Related work · [Paper L · Paradoxical wiring and information conservation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-L-Paradoxical-wiring-and-information-conservation) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/l.pdf) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paradox_check.py)
