# Paper XLVI · One reading or two?

<!-- library -->
[6 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlvi/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLVI) · [[Reusing the library]]
<!-- /library -->

[Paper XLVII · A moving observer and the cost of missing data](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLVII-A-moving-observer-and-the-cost-of-missing-data) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvii-probe.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MovingProbe.lean) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/moving_probe.py)

Review draft. One sensor visits each site twice. Catalan numbers govern how many missing measurements can leave a history computationally inaccessible.

**Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvi-pascal.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvi-pascal.tex) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/pascal_witness.py) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/PascalWitness.lean) · [[Determinacy and axiomatics in arithmetic tensor geometry]]

A finite observer has a record of measurements. Every finite part passes a consistency check. Does one history explain the entire record? Can the observer actually construct one?

## Try one cell

Place unknown bits along a half-line starting at site zero. At each tick, simultaneously replace every bit by its XOR with its left neighbour. Beyond the left edge use zero. The tensor assigning one to legal triples of old left bit, old bit and new bit is the same at every site.

At site 7 after four ticks we see the initial bit at 7 XOR the initial bit at 3. After eight ticks we see just the initial bit at 7. Comparing the readings recovers the old bit at 3. This is the identity $(I+S)^{2^k}=I+S^{2^k}$ in characteristic two, where S shifts the bits one place right.

## A threshold in the class of records

The observer receives a complete list of the measurements at each position j, including the time and value. Times are at most 2j. A solution is any compatible seed.

* **One reading per site.** Choose bits from left to right. Every reading contains the current seed bit exactly once plus known earlier terms. Choose zero at a blank site. This gives an algorithm relative to the input.
* **Two readings per site.** Finite consistency still guarantees existence in classical mathematics. The general existence principle is equivalent over the weak base theory RCA₀ to weak König’s lemma. Some computable records admit no computable seed. A second reading can remove the local variable and make a constraint on a distant earlier bit.
* **Fixed timetable.** The hard family allows one of two earlier times to be chosen at each sampled site. When every measurement is mandatory and all times are fixed computably, the least auxiliary information for a uniform solution algorithm is exactly the ability to decide membership in the span of the measurement rows. Every computably enumerable degree occurs. No one such fixed timetable yields the same reverse-mathematical equivalence just by varying the answers.
* **Incomplete lists.** A stream with optional readings and no end marker is different. At dyadic times that reveal seed bits directly, a uniform computable selector exists exactly when each site's possible readings have a computable deadline. Even one possible slot can hide an uncomputable wait.

These are worst-case claims about different input classes. A second measurement never increases the number of compatible seeds for a given record.

## How can every finite challenge pass?

Words fitting the first n sites form a binary tree. Truncating a word preserves earlier measurements. If every level is nonempty, weak König’s lemma supplies a branch. To prove the reverse implication, the paper uses pairs of observations at sparse sites to force a seed to separate two disjoint enumerated sets. Neither set can force the opposite value, so every finite block is consistent. Choosing the whole sequence is the hard step. The difficulty depends on the observation protocol and the infinite record. This does not show autonomous universal computation.

## What an internal observer can recover

A parity of finitely many initial bits has the same value on every compatible seed exactly when it is a finite sum of measurement rows. The fewest rows in such a sum give its certificate cost. In a computable record one can enumerate certificates. For a question promised to have a unique answer, the search terminates. A uniquely determined entire seed is therefore computable in this model. The obstruction is selecting among many completions.

## Evidence and prior work

Lean checks the two-reading identity, the one-reading construction and finite inspection lemmas. The foundational equivalence and oracle classifications are written proofs awaiting review. Direct evolution checks 65,835 tables, 45,056 paired identities and 135 compatible five-stage request strings. No finite test can certify an infinite computability claim.

See [Patey on infinite satisfaction](https://ludovicpatey.com/media/research/dichotomy-extended.pdf), [Brattka and Gherardi on parallel choice](https://arxiv.org/abs/0905.4679), [Moore on additive evolution](https://arxiv.org/abs/adap-org/9701001), [El Yacoubi and colleagues on observability](https://content.wolfram.com/sites/13/2021/09/30-3-7.pdf) and [Jeandel and Vanier on tilings](https://arxiv.org/abs/1102.1189). The narrow candidate for review is the one-versus-two result under the fixed XOR law, sparse sampling sites and linear deadline. Priority remains open.

**Next experiment.** Restrict the sensor schedule to a periodic or finite-state rule. When does that make the span decidable? Compare [[Paper XLV The cost of witnessing a hidden pattern]] on the price of detecting a signal.

Related work · [Paper L · Paradoxical wiring and information conservation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-L-Paradoxical-wiring-and-information-conservation) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/l.pdf) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paradox_check.py)
