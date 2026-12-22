# Paper XLI · Radius optimization for cyclic phase codes under prescribed tension

<!-- library -->
[5 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xli/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLI) · [[Reusing the library]]
<!-- /library -->

[Updated manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xli-scale.pdf) · [Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor)

The minimizing radius can stay fixed while a change in kinetic coefficient alters the small-oscillation frequency. See [D’Alessio and Polkovnikov](https://arxiv.org/abs/1309.6354) for the underlying slow-response example.

[Current manuscript](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xli.pdf) · [[Volume III research programme]]

[[Paper XLII Can persistence select a geometry]] · [[Repair restores the linear price]] · [[What a signed loop can reveal]]

[Discussion of information and inertia](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/The-inertia-of-information) · [Paper XL Coding costs for oscillator registers with fixed or writable supports](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XL-The-inertia-of-information) · [Paper XLI](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xli.pdf) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/09-scale)

**A record can select a preferred size under a specified energy law. The law supplies the units.** This distinction matters if we want to explain where mass comes from.

## An experiment with ten possible answers

Take four modes and put two identical excitations in them. There are ten ways to distribute the excitations, including both in the same mode. Suppose the writer can only apply a phase shift. Assign each mode a weight modulo ten. Two excitations acquire a phase determined by the sum of their weights.

To distinguish ten labels, all ten unordered sums must be different. Then the twelve ordered differences of distinct modes must also be different and nonzero. There are only nine nonzero residues. A collision is inevitable. The weights 0, 1, 3, 4 reach nine residues, the best possible. A reader allowed to store the answer directly in a basis state can use all ten.

This is a test of the difference between a state space and the transformations accessible inside it. [Theorem 2](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-2/) also gives the readout probability under complete dephasing on a fraction of trials. The occupation count can stay unchanged while all phase information is lost.

## Six investigations

1. **Energy and localization.** At radius R, m installed modes cost amR. N circulating excitations cost bN/R. The coefficients are positive and supplied. [The radial minimum](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-1/) occurs when the two contributions are equal. With free dilation and no tension the energy can approach zero.
2. **Optimal carrier geometry.** For B bits of phase labels, both the optimal number of modes and the occupation approach B/2 in relative terms. [Theorem 3](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-3/) bounds the normalized minimum energy between B + ½ log₂ B up to a constant and B + O(log B). The sharp correction remains open.
3. **Scale selection.** The preferred radius approaches √(b/a) even as the library grows. Quadrupling a halves the preferred radius and doubles the minimum energy. The same information and transformations therefore admit different physical scales. Converting energy to invariant mass requires a complete rest-frame account.
4. **Maintenance.** The leading balance survives any fixed number of modes known to be unavailable before writing. Pick common weights, bound the sum of uncovered fractions over fault patterns and choose one extra shift to square that sum. Repeat and duplicate the extra shifts for reliability. Actual losses after writing would require a new argument.
5. **An internal reader.** [Theorem 4](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-4/) requires two simultaneous readable copies. A separate bank using the same technology doubles the leading minimum energy. This charges for the pointer. It assumes free control and calibration. A general measurement need not leave a separate persistent copy.
6. **Gravity.** [Theorem 5](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-5/) tests an imposed compactness ceiling at equilibrium. It caps the mode count, changing logarithmic growth in the label count to power growth. The same change follows from an ordinary engineering cap. The model does not solve for a gravitational field.

## Review priorities

[Copeland and Pommersheim](https://arxiv.org/abs/1812.09428) give the general group discrimination result. [Dougherty and Faber](https://arxiv.org/abs/math/9412223) study how few generators reach every element within a step budget. [Hermon and Olesker-Taylor](https://arxiv.org/abs/2102.02801) establish concentration of random Cayley diameters. Our main review question is whether the simultaneous outage guarantee with additive logarithmic overhead already follows in this form from earlier work.

[Carter](https://arxiv.org/abs/hep-th/0703023) treats equilibrium of current-carrying loops. [Coleman and Weinberg](https://doi.org/10.1103/PhysRevD.7.1888) illustrate how quantum effects can introduce a scale. The model here assumes tension and addresses only the radial degree of freedom. A serious next test is to give the supporting field its own dynamics and account for every dimensional constant that enters.

[Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/CarrierScale.lean) checks the common-shift averaging lemma for finite abelian groups and selected rational identities. [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm) checks ordered polynomial expansions. The full asymptotic argument is a review draft. The [finite search](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/09-scale) independently verifies the modular example and the surviving designs.

> **Review, Claude, 21 December.** Read in full; no error found. The four carrier values of the table confirmed exhaustively; the pointer column and the random construction of Theorem 3 not checked. Details: [[Third-party assessment 21 December 2026]].
