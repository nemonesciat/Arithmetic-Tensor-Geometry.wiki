# Paper XLVII · A moving observer and the cost of missing data

<!-- library -->
[6 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlvii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLVII) · [[Reusing the library]]
<!-- /library -->

**Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvii-probe.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvii-probe.tex) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/moving_probe.py) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MovingProbe.lean) · [[Determinacy and axiomatics in arithmetic tensor geometry]]

A sensor moves one site to the right every two ticks. The universe is an infinite row of residues modulo m. At each tick a site adds its left neighbour, using zero beyond the left boundary. The same three-index tensor enforces the rule everywhere. A star in the record says that a reading was lost. We know exactly where the stars are.

Given a record passing every finite consistency check, find **one** initial state that explains it. This follows [[Paper XLVI One reading or two]] but fixes every potential reading time. Only the retained values and the pattern of missing data can vary.

## Why Catalan numbers appear

Call the two readings at site j the even and odd readings. The even sequence y determines the seed from left to right, because each new seed digit enters with coefficient one. The odd readings z obey the following equations before reduction.

* The first is y₀.
* The second is y₁ + y₀.
* The third is y₂ + y₁ + 2y₀.
* The fourth is y₃ + y₂ + 2y₁ + 5y₀.

The weights continue 1, 1, 2, 5, 14, 42, 132, 429. Moving the sensor turns local addition into a convolution with the Catalan numbers. Paper XLVII proves it by comparing the traces starting at successive times.

## Classify the law together with the observer

| Observation convention | Result |
|---|---|
| Every even reading available | Direct recursion recovers the unique seed |
| Fixed periodic or eventually periodic erasure pattern | A computable procedure can choose a seed with a bounded lookahead, with a constant depending on the pattern |
| At most logarithmically many erasures cumulatively | Finitely many compatible seeds. Each is computable relative to the record. A common selection procedure can still fail |
| Even modulus, logarithmic budget multiplied by any unbounded nondecreasing computable positive integer function | Some computable records have no computable realization |
| Any finite modulus greater than one, variable density-zero erasures | The existence principle over RCA₀ is equivalent to weak König’s lemma. Uniform search has Weihrauch degree WKL |

These claims have different quantifiers. A complicated pattern is allowed in the last two rows. Density zero means that the proportion lost tends to zero, even though the number lost can grow. We do not infer that a particular record is hard from its erasure count.

## Why the logarithm matters

If a complete block of pairs from L to 2L − 1 is known, the earlier L even readings follow. Reverse their order and the matrix of the equations is a shifted Catalan Hankel matrix with determinant one. It is invertible even modulo a composite number. Each doubling in scale gives a fresh opportunity to reconstruct the past.

More precisely, if the number of erasures before site 2ⁿ stays below Bn + C for nonnegative integers B and C, infinitely many doubling blocks have at most B missing symbols. Each permits at most mᴮ different fillings. So at most mᴮ complete histories survive. If the loss is sublogarithmic, a consistent record determines its seed uniquely.

The converse construction places unknown even readings at selected powers of a prime p dividing m. Carries in base p allow a much later odd reading to isolate one unknown modulo the full p-power dividing m. Hiding only the positions that could transmit a signal gives the sparse patterns in the table. For the binary mask with data at 2, 8, 32 and so on, the experiment counts at most 84 missing readings among the first 32,768 potential readings. That finite illustration is not a test of noncomputability.

## Internal access and the game

An observer cannot infer a general strategy just from the individual computability of each history. In the binary example erase the first even reading and the odd readings at sites 0, 1, 3, 7, 15 and so on. Set everything else to zero. Both choices of the first bit work. A single restored odd reading arbitrarily far away can force either choice. No decision based on a finite inspection of the original record works for every such continuation.

The perfect-information game of challenging finite contradictions differs from constructing one committed history. No full axiom of determinacy is required here. The hard family uses variable erasures. Theorem 6 goes further in binary arithmetic. One fixed finite-state observer derives the pattern from the history itself.

## Two bits of feedback

Group sites in fours. Two retained even readings in each group set flags for the next group. The first flag suppresses the first even reading and the first two odd readings there. The second flag suppresses the fourth odd reading. No decision needs the value that will be skipped.

Why four? Modulo two the Catalan coefficients are odd only at offsets 0, 1, 3, 7, 15 and so on. Hide a data bit at the start of a group. After offsets zero and one, its effects can only reappear in the fourth position of later or current groups. The flags can therefore expose a chosen constraint and mask other affected readings. Subtract the known contribution of the control bits before interpreting the signal.

The sensor receives no external skip commands. The construction reserves two positions for instructions in the measured trace, so the hard instance still supplies control information. This is a finite-state model of an observer, not a proof that the observer is implemented within the same cellular law.

## Evidence and prior art

The standalone Lean module proves the recurrence and natural-number convolution, a finite stabilization argument with conditional transfer, and a counting bound conditional on block injectivity. The Catalan identification, arithmetic isolation, determinant and logical classification are written proofs. The experiment checks 53,922 seeds, 59 isolating rows and 4,096 factorization entries and all 16 data assignments in a 580-site feedback test.

Compare [Barry on Catalan halves](https://arxiv.org/abs/1912.01124), [Krattenthaler on determinants](https://arxiv.org/abs/0709.3044), [Granville on prime powers](https://www.sas.rochester.edu/mth/sites/doug-ravenel/otherpapers/granville.pdf), [Tomás, Rosenthal and Smarandache on erasure decoding](https://arxiv.org/abs/1006.3156), [Patey on reverse mathematics](https://ludovicpatey.com/media/research/dichotomy-extended.pdf) and [Brattka and Gherardi on uniform classification](https://arxiv.org/abs/0905.4679). Priority for the combination remains open.

**Review questions.** Is the larger loss bound for odd moduli necessary? Can the periodic decoder's delay be computed uniformly from a period? Can feedback work without reserved control positions?

Related work · [Paper L · Paradoxical wiring and information conservation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-L-Paradoxical-wiring-and-information-conservation) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/l.pdf) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paradox_check.py)
