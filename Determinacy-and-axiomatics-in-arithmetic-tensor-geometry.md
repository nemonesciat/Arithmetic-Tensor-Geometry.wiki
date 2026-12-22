# Determinacy and axiomatics in arithmetic tensor geometry

[Paper XLVII · A moving observer and the cost of missing data](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLVII-A-moving-observer-and-the-cost-of-missing-data) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvii-probe.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MovingProbe.lean) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/moving_probe.py)

## Second case study · One trajectory, different reconstruction tasks

1. **Logical classification.** Classify a tensor law with its observation protocol and class of admissible records. A fixed clock and periodic mask permit bounded lookahead. Variable masks of density zero already give a weak König’s lemma reversal.
2. **Arithmetic.** The same trajectory has Catalan coefficients over every finite residue ring. Prime-power isolation works for each prime divisor. The near-logarithmic hardness example uses an even modulus. The optimal odd-modulus loss rate is open.
3. **Internal observers.** If a bit must be decided after a finite inspection, two indistinguishable continuations can force different answers. This rules out a continuous strategy even when every individual solution is computable from its record. An embedded observer must also satisfy the local law, a stronger condition still to study.
4. **Autonomy.** A finite-state clock without input gives eventual periodicity. The reversal allows information in which readings are missing. Theorem 6 realizes the binary reversal with one fixed controller using only earlier retained readings. It reserves control positions. Next remove that convention.
5. **Determinacy.** Challenging a finite contradiction gives an open win condition. Producing a compatible infinite seed is a different task. Full AD is unnecessary for these compactness results. Seek a genuinely different payoff class before proposing stronger axioms.

[Paper XLVI · One reading or two?](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLVI-One-reading-or-two) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvi-pascal.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/PascalWitness.lean) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/pascal_witness.py)

## First case study across the five questions

1. **Consistency.** Finite realizations form a binary tree. A branch realizes every reading.
2. **Foundational strength.** Under one XOR rule, a complete table with one reading per site admits direct recursion. The general two-reading assertion with variable timing is equivalent over RCA₀ to weak König’s lemma. Full AD plays no role.
3. **Internal access.** A computable record can have solutions but no computable one. If a solution is unique it is computable in this model.
4. **Cost.** A forced parity has a finite certificate. Its minimum reading count is the shortest representation as a sum of measurement rows. For a fixed computable mandatory timetable, deciding span membership is exactly the oracle strength of uniform selection.
5. **Representation.** Optional slots without effective deadlines change what a computable observer can do. This gives a measurable difference between input conventions. Whether changing set-theoretic regularity assumptions changes an operational price with instruments held fixed remains open.

**Volume III · Independent research programme** · [[Paper XLV The cost of witnessing a hidden pattern]] · [[Paper XLIV What it costs to make one ball look like two]] · [[Volume III research programme]]

Can an observer afford to establish that something exists? Start by writing down the difference that counts as evidence. A nonzero tensor entry, a winning move, a point satisfying an equation and a proof accepted by a checker are different witnesses.

## A ledger for an existence claim

Record the admissible structures, the null cases, the legal observations, the witness relation, the tariff and the background theory. State who knows what, which moves are binding, and whether the budget is worst case or expected. Include the cost of presenting an object if it is part of the task.

| Claim | What must be supplied |
|---|---|
| Existence | A proof that some witness satisfies the relation |
| Verification | A procedure that checks a supplied witness |
| Pointwise discovery | For each alternative there is an affordable observation, possibly different for each |
| Uniform discovery | One strategy finds evidence for every alternative |
| Effective discovery | The strategy can be executed in the specified computational model |
| Foundational strength | A proof of sufficiency over a named base theory, and a reversal if necessity is claimed |

These form several comparisons, not a single linear scale. For example, a strategy can be effective with no finite worst-case bound.

## Three proposed rules for the models

1. **Soundness.** A positive certificate must be impossible under every null case.
2. **Simulation.** If a representation simulates each legal test of another with the same replies and at most a factor c in cost, it can simulate a witnessing strategy at that factor. Replace each node by its simulation and add along a path. Include any setup charge separately.
3. **Commitment.** A legal completed history has to describe a single permitted object when the game promises one. Prefix legality alone needs a justification.

These are explicit modelling assumptions and consequences. They do not amend set theory. Prices are intrinsic only relative to the operations whose costs are preserved.

## A first boundary between finite and infinite evidence

Take possible hidden objects to be natural numbers. Ask whether the number is below a chosen threshold. Increasing thresholds always find a witness against a fixed number. Any finite list fails on its largest threshold. A player answering no forever satisfies every finite consistency check without describing a natural number. Paper XLV formalizes the finite obstruction in Lean.

Now take possible objects to be infinite sequences. A public history specifies a tree of allowable prefixes. A committed object exists exactly if the tree has an infinite branch.

* With finitely many symbols per step, a tree reaching every depth has a branch by König's lemma. At each step choose the least child with unbounded remaining depth.
* With natural-number symbols, the tree of strictly decreasing finite sequences reaches every depth and has no branch.
* More generally, membership of a pair of infinite sequences in a closed relation can be checked for violations by finite prefixes. Asking if there exists a hidden sequence projecting to the public one gives an analytic set. Every analytic subset of Baire space has such a presentation. This is classical descriptive set theory, see [Kechris, Classical Descriptive Set Theory, chapter III](https://doi.org/10.1007/978-1-4612-4190-4).

This gives a concrete research target. Can fixed finite tensor rules and costed observations realize that projection phenomenon without embedding an arbitrary tree in their coefficients? A direct table of legal prefixes would simply encode the answer. Bound the local dimension, coefficient alphabet, memory and admissible inputs separately.

## Five lines of investigation

1. **Commitment and compactness.** Find finite bounds on when local consistency forces a global realization. Compare finite alphabets with growing precision. Start with integer tensors of bounded height and ask what survives as the bound grows.
2. **Determinacy.** For perfect-information play on natural numbers, finite witnessed wins are open. [Gale and Stewart](https://doi.org/10.1515/9781400881970-014) handle open games. [Martin](https://annals.math.princeton.edu/1975/102-2/p06) covers Borel games in ZFC. For each proposed tensor game classify the payoff first. Hidden commitments require separate analysis. Full AD asserts determinacy for every payoff in the usual integer games and conflicts with unrestricted choice.
3. **Effective witnesses.** Compare access to advice, a computable strategy and a strategy provable in a weak base theory. Study binary-tree compactness over RCA₀ before invoking stronger axioms. A Lean dependency report alone cannot settle logical necessity.
4. **Observation geometry.** Charge for single readings and for precision. Test whether Paper XLV's stripe replacement survives when a whole field cannot be acquired at once. Compare with [[Paper VI Sharp dyadic probes for binary biquadratic forms]] on learning rather than detecting.
5. **Regularity and volume.** [Mycielski and Świerczkowski](https://doi.org/10.4064/fm-54-1-67-71) connect determinacy and measurability. Paper XLIV asks a quantitative question inside the measurable regime. Seek results sensitive to the allowed class of sets while holding the instruments fixed. A numerical cost alone does not establish the need for AD.

**Review standard.** Separate known results, proposed applications and open problems. Record oracle power and proof assumptions. A claim that an axiom is required needs a lower bound in logic, just as a claim that a measurement is required needs a lower bound against all allowed observers.
