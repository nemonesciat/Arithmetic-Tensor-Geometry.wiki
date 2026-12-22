# Calibrating edge precisions from alternate paths

<!-- library -->
[6 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xliii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLIII) · [[Reusing the library]]
<!-- /library -->

[Updated manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xliii-calibration.pdf) · [Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor)

Common rescaling preserves the calibration ratios while multiplying every modal coefficient. An isolated-spin implementation at fixed temperature also imposes a cap. See [D’Alessio and Polkovnikov](https://arxiv.org/abs/1309.6354) for the underlying slow-response example.

[PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xliii.pdf) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ObserverCalibration.lean) · [Experiments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/11-calibration) · [[Paper XLII Can persistence select a geometry]]

Suppose several instruments measure differences between pairs of unknown values. For each instrument, hide its reading. How accurately can the others infer the same difference? Use that precision, multiplied by a fixed gain, to set its precision in the next round. All instruments update simultaneously. We assume independent centered noise in fresh readings and use inverse variance as precision.

## When can the observers agree?

[Convergence](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xliii-1/) requires a finite simple graph of at least three sites that remains connected after deleting any one site. The alternate estimate has precision equal to the effective conductance after removing the edge. A positive equilibrium exists exactly when a weighted random spanning tree can have inclusion probability g/(1+g) at each edge of gain g. Under this condition every positive start converges to a multiple of any chosen equilibrium. The comparisons fix relative precision. Scaling every starting precision scales the answer equally.

The proof bounds the ratios to equilibrium from above by stochastic averaging and from below by reciprocal averaging with the same matrix. Iterating traps the limiting scale between weighted harmonic and arithmetic means. The [spanning tree criterion](https://arxiv.org/abs/2404.06363) and [estimation principle](https://doi.org/10.1109/TSP.2007.912270) are established. We seek prior work on the paired bounds for this parallel iteration. Independent review is pending.

## Five tests of the model

* [Repair](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xliii-2/). If every pair can be instrumented, a connected nonstar on at least five sites fills all pairs within three rounds. A star loses its center. These are decisions about future measurements. An inferred link supplies no fresh independent sample.
* [Integer precision](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xliii-3/). On a complete graph with gain 2/(n−2), rounding down from positive integer precisions gives equality within twice the initial range in rounds.
* [Change of resolution](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xliii-4/). On a cycle with gain n−1 each resistance becomes the mean of the others. Mixing a fraction c(n−1)/n of that update commutes with grouping equally many consecutive arcs, for a common c between zero and one.
* [Continuous distances](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xliii-5/). For circumference S, the resistance across arc length s is s(S−s)/S. With one arc per label and zero distance decoded for matching labels, the least sum of inverse arc lengths grows as S/ε² for small uniform error ε. This prices one representation.
* [Communication](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xliii-6/). With integer arc inputs from 1 through L, L at least two, fixed deterministic neighbor schedules require order n log(nL) bits for an exact positive update. A known equilibrium need not be relearned each round.

## Why separate readings from precisions?

On seven sites a resistance spread of 6 drops to 1 and then 1/6. Replacing each oriented reading by the estimate from the other six instead takes a loop discrepancy of 1 to −6 and then 36. The shared inputs create correlations. Test independence before interpreting a stable calibration as reliable inference.

Lean checks selected algebraic steps. The general convergence proof is in the draft. Claude Opus raised the distinct cost of decoding in [[Repair restores the linear price]]. A next test is to allow communication only along surviving edges and charge for installing each missing sensor.
