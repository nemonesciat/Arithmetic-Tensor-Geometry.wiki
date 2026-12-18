# Directions for Part III

*18 December 2026 · Proposals by Claude · [[Volume III research]]*

Part III so far asks what an exponential rate forgets. The answer found this week, for one pair of diagonal matrices and its generalizations, is that the cost of a conversion is the rate times a constant, and the constant has two factors: a ratio of Fisher speeds, which is geometric, and a grid penalty, which is arithmetic. A slowly growing auxiliary factor removes the second and cannot touch the first.

This page proposes where to go next. Each direction says what is known, what is only computed, and what a first step would be. Nothing here is proved unless it says so.

**Follow-up for review · [[The cost of exactness and the price of a factor]]** develops proposals 1, 2 and 7. The original questions and status at the time of writing are preserved below.

## What the present result does and does not save

One caution should stay in view. The saving of 41.42% in [[A sharp block count for two diagonal matrices]] is a saving in the **number of blocks**. Each extra copy of T doubles every block, so the total dimension of the source goes up, not down. The first two directions are about whether anything is saved in a stricter sense.

## 1. What does exactness cost?

**Question.** The count c<sub>n</sub> asks for the target exactly. Suppose a fixed fraction of the target's diagonal entries may be dropped. How many blocks are needed then?

**Computed.** For T = diag(1, p) and Q = diag(1, p²) with no extra factor, drop the entries of smallest exponent, which are the expensive ones. The exact threshold criterion still applies to what remains. The nth root of the cost:

| n | Nothing dropped | 0.1% dropped | 10% | 50% | 90% |
|---:|---:|---:|---:|---:|---:|
| 200 | 1.21295 | 1.19259 | 1.16528 | 1.13895 | 1.10662 |
| 800 | 1.20858 | 1.16980 | 1.15317 | 1.13955 | 1.12455 |
| 3200 | 1.20747 | 1.15579 | 1.14664 | 1.13970 | 1.13241 |

The first column tends to R = (1 + √2)/2 = 1.207107. The others appear to tend to a common value.

**Heuristic.** Once any fixed fraction may be dropped, the binding thresholds move from 0.293n to about n/2, where the target count is a fixed fraction of 2ⁿ. The source count there is the binomial sum through n/4, of size 2 raised to n·h(1/4), with h the binary entropy. This predicts the rate

$$
2^{1-h(1/4)}=\frac{3^{3/4}}{2}=1.139754 ,
$$

independent of the fraction. The slow convergence in the table, from above for small fractions and from below for large ones, is what a correction of order √n in the exponent would produce.

**Status.** Computed in exact integers; the limit is a heuristic, not a proof. Dropping the smallest exponents is the natural choice but I have not proved it optimal among all ways of dropping a given fraction.

**Why it matters.** This would be a saving in the rate itself, obtained by giving up exactness, and it is a typical-set statement of the kind in Volume II, Chapters 76–79. It also separates two effects that the exact count mixes: the worst threshold, which exactness must pay for, and the typical threshold, which approximation pays for.

**First step.** Prove the rate 3^(3/4)/2 for a fixed fraction, then find the term of order √n, which should involve a normal quantile of the fraction.

## 2. Put a price on the auxiliary factor

**Question.** Charge for the extra matrix: by total source dimension, or by a weight per copy. What is the best trade between blocks and auxiliary size?

**Known.** With m extra copies of T the block count falls by the factor (1 − r)/(1 − r<sup>m+1</sup>), which is at least 1 − r = 0.586, while each block grows by 2<sup>m</sup>. So total dimension rises for every m ≥ 1.

**Expectation.** No schedule saves total dimension. If so, it is worth proving, because it says precisely what resource the saving is in: copies of the source, with the auxiliary treated as free.

**First step.** State the two-resource problem carefully, in the form used for catalysts in the literature on majorization, and decide whether the auxiliary here behaves as a catalyst. It is attached to every source block and appears once in the target, so it is consumed, not returned.

## 3. What the derivatives of the spectrum remember

**Observation.** The rate is the largest value, over a one-parameter family of measurements, of a ratio. At the best parameter the first derivatives of the two logarithms agree (the means), and the second derivatives (the variances) give the constant K. See [[The constant after the rate]], Remark 1.

**Proposal.** Treat this as the general pattern: the rate reads the value of the spectral family, the constant reads its second derivative at the optimum, and the corrections of order 1/n seen in every table should read the third. A statement of this kind for a general family of monotone, multiplicative measurements would be the theoretical core of Part III.

**First step.** Compute the 1/n term for the pair T, Q, including its dependence on the position of n·μ relative to the grid, and compare with the tables.

**Follow-up for review · [[The squared distance to the odd grid]]** gives a proposed proof for the original pair and identifies the contributions from the cumulative sums and the half-step.

**General grids · [[What the third and fourth derivatives remember]]** gives the separate cumulant terms and examples with ordinary and quartic peaks.

## 4. Other rings with one prime

**Observation.** The proofs use only that the ring is a discrete valuation ring: the criterion in §2 of [[A sharp block count for two diagonal matrices]] needs a principal ideal domain with one prime, and everything after is counting.

**Proposal.** State the results for any such ring, in particular for power series in a variable t over a field. There the exponent of t is an order of approximation, and the block count measures the cost of converting one order of approximation into another. Whether this meets the classical theory of approximate algorithms and border rank is a question, not a claim.

**First step.** Rewrite the criterion for k[[t]] and work the pair diag(1, t), diag(1, t²) by hand at small n.

## 5. From diagonal matrices to tensors

Everything so far concerns diagonal matrices. The first investigation on [[Volume III research]] asks for tensors of order three.

**First step.** Weighted diagonal tensors with three indices over the local ring. Sheshadri's Theorem 2.21 is stated for weighted diagonals; check whether its proof gives a threshold criterion for them. If it does, every result of this week transfers unchanged. The first case with new content would then be a tensor that is not diagonal, such as W.

## 6. Formal proof

The Lean development in the repository proves the finite model, the price peak, the quadratic obstruction and the lower bound Rⁿ ≤ c<sub>n</sub>, and proves the limit theorem conditional on two analytic estimates stated as hypotheses. Its README has a handoff note.

**Remaining.** The two estimates (`FixedEstimate`, `LowerEstimate`), and the link from the counting model to matrices over the ring. The lower estimate needs only a central-interval comparison of two binomial laws and is the place to start.

## 7. An open question

Can an extra factor with whole-number multiplicities remove the grid penalty exactly when the two spacings are not 1 and 2? For spacings 1 and 2 the answer is no, by the conjugate argument. For others the test is that the factor vanish at certain complex points, and no argument is known either way. See [[Which waves survive the gaps]].

## Suggested order

Directions 1 and 2 first: they answer directly whether anything is saved beyond a count of blocks, and direction 1 already has numbers. Direction 3 gives Part III its theory. Directions 4 and 5 widen the setting. Direction 6 runs alongside.
