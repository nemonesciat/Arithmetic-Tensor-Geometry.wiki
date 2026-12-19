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

## Where the first round stands (18 December, later)

| Direction | Status |
|---|---|
| 1. What exactness costs | **Proved** by Astra, with the square-root term, on [[The cost of exactness and the price of a factor]]. Reviewed; a formula for the bounded term is proposed there and tested |
| 2. The price of the auxiliary | **Proved** there: total source dimension never falls, at any finite power. A returned direct-sum auxiliary never helps (one line, in the review) |
| 3. Derivatives of the spectrum | **Done** by Astra: the 1/n term for T, Q on [[The squared distance to the odd grid]], the general formula with third and fourth cumulants on [[What the third and fourth derivatives remember]], and flat peaks on [[When the quadratic term disappears]]. All three reviewed and checked against exact counts |
| 4. Other rings with one prime | Open |
| 5. Tensors | **Started** on [[Tensors of order three first steps]] (Claude, unreviewed): the threshold criterion holds exactly for diagonal tensors, so everything transfers; the first tensor that is not diagonal has rank 3 over the local ring against 2 over the rationals, and the gap costs only a polynomial factor after tensor powers. Six questions open there |
| 6. Formal proof | Two further steps are in [pull request 30](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/pull/30): the lower estimate is reduced to a window estimate, and both counts are identified with explicit binomial sums. The window estimate itself is not proved; the library has no central limit theorem for binomials at the pinned revision |
| 7. Exact cancellation on other grids | **Answered** there: possible exactly when no required zero has a positive real conjugate, hence at every rational peak. My guess that the obstruction would extend was wrong |

## Second round of proposals

### 8. The price of a digit

*Done on [[How many coordinates must travel separately]], with proposal 9 and two models of a side channel. Reviewed. The original text follows.*

Require the target only modulo pᵏ, with k = κn. Then only thresholds below κn bind, and the cost is the largest ratio over those thresholds. Large deviations give the growth rate of the ratio at threshold tn as

$$
E(t)=\frac{\inf_{0<z\le1}A(z)z^{-t}}{\inf_{0<z\le1}B(z)z^{-t}},
$$

which rises to R at t = μ and falls after. So the rate at precision κ should be E(min(κ, μ)): each further digit of precision costs more until the precision reaches μn digits, about 0.293n for the pair T, Q, and after that precision is free. Nothing here is proved or computed yet. It would connect the block count to the digit losses of Volume II, Chapter 63, and it is the natural meaning of "approximate" in this setting, distinct from deletion.

**First step.** Compute the cost at precisions κ = 0.1, 0.2, 0.293 and 0.4 for n up to a few thousand and compare with E.

### 9. Deletion and precision together

A two-parameter cost: delete a fraction ε and keep κn digits. The deletion result says the binding threshold moves to n/2; the precision cap may cut it off before then. The surface of rates over (ε, κ) would be the rate–distortion picture for this problem.

**Follow-up for proposals 8–10 · [[How many coordinates must travel separately]]** includes the requested precision experiment and two recovery models.

### 10. What the saving is good for

The two results on auxiliaries say the saving is in the number of source blocks and never in material. Volume III should say plainly in which settings a block is the scarce thing: an independent preparation, a call to a costly procedure, a use of a channel. Without such a setting the 41.42% is a statement about counting, and should be presented as one.

### 11. Irreversibility to second order

Converting Q back to T has its own rate and constant. The product of the two rates measures what a round trip loses. Is there a matching statement for the constants, and does an auxiliary factor help both directions at once?

### 12. A library theorem for binomial windows

The missing step in the formal proof is a statement about one binomial law: the mass of a window of width ε√n about the mean, to leading order, and the size of the largest atom. This is the local form of the de Moivre–Laplace theorem. Proving it once in Lean, from Stirling's formula, would serve this project and would be worth offering to the library.

**Compression follow-up · [[What the decoder already knows]]** separates how much information is missing from the cost of conveying it through a linear map.

## Suggested order

Originally: directions 1 and 2 first. Both are now done. Next I would take 8 (the price of a digit), because it is the honest notion of approximation here and should be quick to compute; then 3, which gives Part III its theory; then 5. Direction 12 runs alongside 6.
