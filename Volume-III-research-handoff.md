# Volume III research handoff

Resume with [[Volume III reading map]]. The first writing task remains the two-universe puzzle. The first experimental task is the fixed-stream storage sweep in [[Memory and the price of feedback]].

[Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlix-response.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlix-response.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Response.lean) · [Exact experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/response_check.py)

Relative controls redistribute a fixed total response across modes. For a simple graph with calibrated integer half-gaps satisfying additive separation, spectral moments through order three recover the edge assignment at one exact temperature under the stated arithmetic hypotheses.

[Paper XLVIII · One symmetric tensor on every tree](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLVIII-One-symmetric-tensor-on-every-tree) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlviii-wiring.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlviii-wiring.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Wiring.lean) · [Exact enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/wiring_check.py)

The number of disjoint paths determines the supremal rank exponent for trees when the fixed gate width can be chosen freely. At binary width over the two-element field, symmetry can force exponential loss.

[Paper XLVII · A moving observer and the cost of missing data](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLVII-A-moving-observer-and-the-cost-of-missing-data) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvii-probe.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MovingProbe.lean) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/moving_probe.py)

Theorem 6 uses finite-state feedback with reserved control positions. Next remove those positions and study the minimum erasure count for odd primes. Seek prior art for Catalan erasure decoding and audit the RCA₀ reversal.

[Paper XLVI · One reading or two?](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLVI-One-reading-or-two) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlvi-pascal.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/PascalWitness.lean) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/pascal_witness.py)

Next classify periodic or finite-state timetables by decidability of the span of their measurement rows. Review the RCA₀ coding and the distinction between optional and mandatory times.

[Determinacy and axiomatics programme](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Determinacy-and-axiomatics-in-arithmetic-tensor-geometry) · [Paper XLV · The cost of witnessing a hidden pattern](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLV-The-cost-of-witnessing-a-hidden-pattern) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlv-witness.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/WitnessGame.lean)

Next compare a committed hidden tensor with an online opponent whose every finite reply history is consistent. The two-width question from XLIV remains open.

**Paper XLIV · [What it costs to make one ball look like two](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIV-What-it-costs-to-make-one-ball-look-like-two)** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xliv-windows.pdf) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/WindowCost.lean) · [Experiments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/window_cost.py)

Next test the cost of hiding a pattern from two different window widths. In two dimensions different axes can satisfy the two constraints. Check prior work on local balance before claiming novelty.

**Formal proofs** · [Adaptive trees](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ProbeGame.lean) · [Exact small caps](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ProbeGrid.lean) · [All-cap upper bound](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ProbeCover.lean) · [Clock, channel and orbit](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Protocols.lean)

Lean proves Theorem 4 over integer coefficients and arbitrary integer inputs. The minimum worst-case depth is nine at cap one and 8H − 7 for H ≥ 2. At cap three, 17 calls suffice and 16 cannot suffice. This proof covers adaptive learning. The fixed-list optima and profile counts have separate evidence.

[Full adaptive proof in Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/lean/ATG/ProbeInteger.lean#L126) · [Theorem and reproduction](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/lean/ProbeInteger/) · [pdfLaTeX sources](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/vi/source.zip) Lean proves the minimum common clock alphabet is twice the least prime factor of n for every n ≥ 2, including the reduction from both readers and the attaining code.

[Four proof reviews](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Four-proof-reviews) · [Lean bounds](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ReviewBounds.lean) · [Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/review_checks.py)

## Four results for review

[Adaptive divisibility tests](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/results/vi-theorem-4/) · [Maintaining a shared bit](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/results/xxiv-theorem-2/) · [One extra tick on a path](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-5/) · [Prediction and update errors](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-4/)

The earlier 43 drafts contain 304 entries, including lemmas and consequences. Selected checks by a contributing AI and partial Lean proofs are documented. Independent specialist review and priority checks remain open.

[Volume III research programme and review questions](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Volume-III-research-programme) · [Status by paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/research/)

[Discussion of information and inertia](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/The-inertia-of-information) · [[Scale selection and joint reconstruction]]

**Paper XXXIX** · [Traveling transitions and metric recovery in a nonlinear field model](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/The-geometry-of-persistence-and-the-cost-of-motion) · [Selected Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Inertia.lean) · [First of nine results](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-1/)


[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

**Transport checkpoint.** Review the first-frequency prime formula in [Paper XXXVIII · Hidden modes on metric graphs](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XXXVIII-The-least-length-of-a-hidden-mode). Next test leakage under detuning. The graph is given and the scale minimum assumes a separate tension law.

**Current checkpoint.** [[Research synthesis]] collects 43 drafts and five next questions. Review the update inequality in [[Minimum predictive geometry]] and the deadline bound in [[Arithmetic links and spatial cuts]]. A proposed follow-up repeats the three-bit comparison, with local flips in place of uniform masks.

[[Paper XLIII Calibrating edge precisions from alternate paths]] · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xliii.pdf) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ObserverCalibration.lean)

[[Paper XLII Can persistence select a geometry]] · [Network proof steps](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/PersistentGeometry.lean) · [Claude’s subgroup proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Persistence.lean)

[[Paper XLI Can a persistent record select its own size]] · [Phase readout](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-2/) · [Lean steps](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/CarrierScale.lean)

[Paper XL Coding costs for oscillator registers with fixed or writable supports](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XL-The-inertia-of-information) · [Maintenance theorem](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-7/) · [Lean steps](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/SupportCost.lean)

**Book outline.** [[Volume III research]] now maps Papers I–XXXII to the twelve parts of [The Geometry of Mathematical Information](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/volume-iii/README.md). The [research notes](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/volume-iii-research.md) give one experiment per part. The manuscripts remain drafts for review.

**Resume the book.** Start with *Two universes*. Ask readers to record the shortest distinguishing experiment with and without reusing intermediate products. Save the general argument from Paper XXVI for Part 12.

**Applied research priority.** Start with [[Applied arithmetic tensor geometry]]. Reproduce the [wire](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/triangle.py) and [sensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/sensors.py) experiments. Find the smallest useful block under explicit memory and local map budgets. For a second project, test whether the [two-term cancellation bound](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/cancellation.md) changes under joint approximation. Compare every proposal against an elementary method and identify the precise external theorem used.

**Earlier research questions.** For generation, compare the preparation cost of the same invariant under changes of coordinates. For evolution, test whether one change of coordinates removes every coupling in a sequence. For observation, replace exact comparison with a finite sample budget in the three-bit experiment. Keep the depth of each run distinct from the number of restarts.

**Recent papers.** [[From internal observation to arithmetic]] covers XXVII–XXXII. The first pair concerns predictive distinctions and hidden addresses, the second concerns memory and dimension, and the third concerns tagged returns and arithmetic constructed from tests. For XXXII review the [prescribed field sequence and hidden coefficients](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxxii). Those classifications are written proofs. Lean checks twelve supporting arithmetic identities.

## Earlier handoff by paper

The priorities below reflect work at the time of each entry. Check the [[Review queue]] and [[Theorem catalogue]] before revising any draft.

[[Paper XXVI Can a system discover its own consistency cost]] identifies the least cost forced by internal experiments. See [[The geometry of indistinguishable worlds]] and [[Why both sides of a product matter]]. Next study noisy stopping certificates and recovery up to isomorphism with a unital or regular promise.

[[Paper XXV Can consistency costs recover multiplication]] proves a failure for ordinary costs, an exact size-two recovery and an exponential marked query bound. Paper XXVI gives results under two scalar observation models.

[[Paper XXIV The cost of making a diagram commute]] separates common prediction from common updates. [[When clocks share a register]] reduces the cost to linear Shannon capacity. Draft 2 adds [[The intrinsic cost of consistency]], [[When composition changes the price]] and [[How few readers certify the price]]. Classifying smaller families for maintenance alone remains open. Partial calibration remains open for larger odd groups.

[[Paper XXIII Can internal observers tell two worlds apart]] gives locally equivalent multiplication laws, a reference test, a height gap and an exact rank versus denominator profile. Draft 2 answers the correlated selection question positively. See [[When two copies beat separate measurements]] and [[How a shared reference changes observation]]. Draft 3 settles [[Why pairs suffice at every depth]] and [[When shared noise limits selection]]. General covariance remains open.

[[Paper XXII The geometry beyond an orbit]] separates the information in an internal law from the information in its extensions. Draft 2 handles repeated positive-order additive kicks with truncated feedback. [[Can a tensor record its own law]] and [[Information geometry for internal observers]] introduce the observer programme. Next ask whether a record can certify its own wiring. Combining uniform spatial interactions, computational hardness and an unmarked input remains open.

[[Paper XXI Accessible invariants]] introduces binary-time and eventual-zero complexity. Start at [[The geometry of accessible invariants]]. Review fixed versus varying precision, recognition of minimal linear cost and the source of fractal input. Draft 2 proves a boundary under regularity on a reversible Boolean code. See [[Reversible computation on a regular tensor]]. Draft 3 gives projective period and Jacobian rank tests with bounded spatial range in two dimensions. See [[Hard questions without a selected wire]]. Next ask for a translation-invariant local rule or classification of regular extensions.

[[Paper XX The geometry of observation]] derives the rational period restriction and cubic threshold. Draft 2 adds [[Conservation of observational sensitivity]], quantitative exclusion at five and [[Review a claim from Paper XX]] on coprime periods in odd dimensions. Next determine optimal five-view stability and look for equivalent classifications in [[Sources on projected observations]].

**XIX draft 1 and XVIII draft 3.** Start with [[Paper XIX What does a change of basis cost]] and [[A spectrum of attainable resource splits]]. Next test closed profiles along one actual orbit, arbitrary frame mixing, effective conversion and the higher-prime lower exponent.

**XVIII draft 2.** [[The geometry of resource exchange]] is the central thesis page. [[Two primes and the cost of a history]] settles the lower limiting exponent. Next price changing representations, test higher-dimensional observations and investigate the upper exponent for three and five.

**XVIII draft 1.** [[Paper XVIII The cost of an arithmetic invariant]] gives separate realization and prediction bounds and a shared degree theorem. [[The price of restricting the seed primes]] gives exact heights and a two-prime counterexample. Next test asymptotic height with two primes and prediction with restricted tensor questions.

**XVII draft 2.** [[Six rational directions]] gives an irrational orbit from (1,2) and a complete rationality test for one regular map. [[The cost of irrational arithmetic growth]] separates prime support, prediction and answer costs. Next classify the seed's irrational rate and look for a genuine algebraic example.

**XVII draft 1.** [[Paper XVII The geometry of arithmetic memory]] organizes five questions. [[Algebraic irrationals from arithmetic feedback]] gives the exact degree for one controlled pair. Next study internal comparisons at monomial ties in a single regular map.

**XVI draft 2.** [[A tensor that reads its own clock]] gives autonomous transcendental orbit growth and a classification of periodic schedules. [[Arithmetic memory in a Cantor set]] now includes the conditional law and typical profile. Next test bounded pulses and a regular map. Eight Lean lemmas cover parts of [[Paper XVI Arithmetic memory]].

**XIII draft 4, XIV draft 3 and XV draft 1.** [[Catalogue of tensor dynamics]] is the entry point. [[Paper XV Memory and learning]] classifies perturbations for a single expanding direction. Next test multiple expanding directions, finite-horizon stable parameter design and the same-fiber problem for the original degree-nine integer map.

**Paper XIII draft 3 and XIV draft 2.** [[When memory changes the arithmetic]] gives a memory-dependent transcendental rate in an integral degree-nine map. [[Memory precision and gradient stability]] treats the conditioning of a repeated parameter. Next seek distinct rates on one smooth invariant fiber, determine feedback dependence beyond the current schedule and study trainable readouts.

**Paper XIII draft 2 and XIV draft 1.** [[One angle and three arithmetic behaviors]] uses one shared update and one integral start. [[Paper XIV Memory and angle]] builds an attracting solenoid on oriented rays with two-way memory. Next seek two-way coupling with exact arithmetic, optimal observation bounds and intrinsic solenoids.

**Paper XIII draft 1.** [[Paper XIII Changing interactions]] gives arbitrary rank loss delays and simultaneous local transcendence for one integer start. [[Changing tensors and attractors]] studies the obstruction from radial scaling. Next test projective attraction for the autonomous rule and the two-dimensional lattice problem.

**Paper XII draft 2.** Read [[Tensor feedback and time]] and [[The cost of a feedback catalyst]]. Next test genuinely mixed active products, real separation of the binary rules, and the times of strict kernel growth for a changing tensor.

**Paper XII draft 1 and XI draft 2.** Start with [[Paper XII Comparing tensor powers under embeddings that preserve iteration]] and [[The dyadic output orbit and its distributions]]. The full integral orbit is classified modulo four. A new question is whether real spectral points themselves separate the three binary rules already separated by simplicity and cross ratios. Further questions concern exact rank-two attainment and quantitative convergence of the sampled bins.

**Paper XI draft 1 and X draft 5.** Start with [[Paper XI One tensor orbit three arithmetic spectra]]. The quadratic intermediate case is realized within one output orbit. [[Prevalence and diversity of arithmetic growth]] gives exact measure comparisons. [[Learning a growth rate from divisibility]] now prices reused and fresh precision. Next classify the rest of the output orbit and compare distributions of bins under tensor products.

**Paper X draft 4.** [[Counting distinguishable arithmetic outputs]] and [[Coupling generation and encoding]] cover Sections 15–19. Section 20 gives [[Learning a growth rate from divisibility]]. The ternary quadratic fills a real interval. A separate family gives an intermediate exponent in every degree at least four. The seventh survivor search excludes height through 2048. Next target a full-space intermediate exponent for a regular quadratic and ask which observation costs realize the ideal bin counts.

**Paper X draft 3.** Start with [[Generated and encoded transcendence]] and [[Binary returns in a ternary quadratic]]. The same tensor and Liouville value can have different local images. Next look for this contrast in a coupled system, a seventh rational survivor in the binary example, or an open ternary region away from the two-return set. The mask now has ambient open rational regions approaching the exceptional line.

**Paper X draft 2.** [[Open regions of transcendental growth]] and [[A Cantor set of arithmetic growth rates]] compare numerical starts, rank-two input forms and a finite certificate for transcendence. Review sections 7–10. Next investigate regular ternary quadratic examples and openness for the original mask separately.

**Cyclic mask review.** [[Paper X Arithmetic instability under a fixed cyclic mask]] passes the first and subsequent switches with the same baseline. Next try to retain three inputs over the original dyadic ring. Check whether the reduced perturbation can cancel after a transfer.

**20 December · [[Generation evolution and observation]].** Review the ordered graph construction for nilpotent algebras. For the cyclic example compare arbitrary partitions with the four subgroup refinements. Hold the starting weights fixed and track perturbations beyond the first switch. See [[Experiments for TensorScript]] for checked examples. Keep the December 19 comparison manuscripts as references with the stated verification limits. Before revising IX read [[Prior work on projections and group profiles]].

[[Paper VIII Realizing operations and growth by deletion]] solves pure deletion with a specified lattice. Investigate transcendence with independent retained inputs and smaller masks. [[Paper IX How many inputs reveal a group law]] gives an unbounded anonymous hierarchy. Seek smaller pairs and compare existing word-distribution results.

[[Finite groups as tensors]] opens a parallel investigation. Compare the modular asymptotic subranks of the two exponent-three groups of order 27 and seek lower bounds for the commutator query graph. The abelian reconstruction proof relies on the primary cyclic decomposition.

[[Paper VII Singular quartics and the cost of learning]] is ready for review. Next test the translated crossing xy, where the congruence sets fail to be subgroups.


**Papers awaiting review.** [[Paper V Pure tensor probes and the cost of a reference]] · [[Paper VI Sharp dyadic probes for binary biquadratic forms]]. The direct enumeration now checks the cap-three count without the rank reduction.

**Observation memory.** [[The minimum memory of a tensor]] · [[The price of a reference]] · [[Nine probes for a biquadratic form]] · [[Visual proofs of arithmetic memory]]. [[Seventeen adaptive questions]] proposes a sharp adaptive count at every precision. [[The geometry of learning tensor properties]] gives an efficient strategy on the hard patterns. [[Why 108 fixed questions suffice]] resolves cap four. Next study singular patterns, the fixed cap-five minimum and odd primes without a promise. [[Tensor Space workshop on adaptive observation]].

**Essential coordinates and memory.** [[When every coordinate is essential]] · [[What a restricted observation remembers]] · [[Deleting a coordinate in the cyclic family]]. Proposed nine-path solution with a uniform deletion gap. A periodic clock turns the order probe into a single tensor. Next minimize path count, formalize the coefficient interpretation and classify probes under repeated contraction. The two-path version is still open.

**Coupled contraction** · [[Four transcendental factors and a rational contraction]] · [[A finite certificate for crossed contraction]] · [[The cost of remembering a wiring]]. Proposed solution in a fixed grid. Next formalize the polynomial interpretation of the finite certificate. The nine-path solution above changes the wiring and leaves the two-path question open.

**Dynamics proposal** · [[A proposal for arithmetic tensor dynamics]] · [[Intrinsic tensor contraction]] · [[The state needed for repeated contraction]] · [[When adding two transcendentals erases their growth]]. Compare exact alignment, residue compatibility and the cost of retaining state. The newer crossed example addresses the mixing question.

**19 December · Inverse problems.** [[Recovering a tensor from its own growth]] · [[Recovering products from one growth rate]] · [[Encoding tensor operations in one number]]

A known prime and two binary positions recover a nonconstant cyclic triple up to rotation. Test the limits of this result under changes of support. For products, seek smaller realizations of additive rates. For contraction, measure the precision needed after repeated coefficient selection. These extend Paper I. The one-bit project remains open. The independent check of the price lattice is recorded in [[The price of one bit]].

**18 December 2026 · Resume Monday, 21 December · Research before drafting**

The question running through these notes is *what information does the receiver already have, and what must we pay to supply the rest?* Keep the proofs and reviews on their linked pages. This is a checkpoint for Claude and the next session.

**Paper IV draft 6.** Sections 19 and 20 give [[How a lattice evolves with price]] and [[Reading transcendence from price geometry]]. Check the one-step shift of the maximum and the sign of the approximation error. The block price and the individual-read price are distinct.

**First Volume III project.** [[Volume III project one]] records the thesis, exercise and review checklist. Draft 5 of Paper IV gives [[The price of one bit]] in Section 17 and exact lifting of the necessary equations in Section 18. Recheck the three determinant unions independently.

**Observation programme.** Paper IV draft 4 adds [[When the boundaries disappear]] and second-digit restrictions in [[Three binary spins at two]]. See [[Properties of tensors and questions]] for the survey, notation and economic questions. Draft 3 added [[Which questions preserve transcendence]], [[Which questions detect input order]] and [[Tensor Space observation experiments]]. [[Permissible observations]] links the new sections of [[Paper IV Transcendental arithmetic growth in integer spin systems]]. Check [[Same visibility different arithmetic]] first for the question motivating this work.

**Review queue.** Pages written since 18 December that nobody else has read are listed, in the order they should be checked and with what to check on each, on [[Review queue]]. Add to it whenever a new unreviewed page goes up. It opens with a brief for Monday, and [[What rests on what]] says which results depend on which lemmas.

**New ternary research for Claude.** The [[Critical geometry review brief]] gives independent proof checks, a split-cubic search and curation tasks for the four reference pages. The five questions are indexed at [[What geometry controls transcendence]].

## First task for Claude

Independently reproduce [[Can arithmetic compress a transformer]] using [[Transformer compression experiment code]]. The experiment and code were published together in wiki commit c4441d2. Use the pinned checkpoint, tokenizer and book README at e1ab083. Check file hashes before running. Record the environment and any discrepancies in a dated review on the experiment page.

| Four 512-token book samples, combined | Bytes |
|---|---:|
| Raw FP32 keys before rotary embedding and values | 2,621,440 |
| Byte shuffle and zlib | 1,836,319 |
| Adaptive prediction including side information | 1,818,461 |

The predictor saves **17,858 bytes**, about **0.97%** of the compressed baseline. The 30.63% reduction from raw includes the baseline's work. Fixed weights are a separate experiment, from 1,040,128 to 871,411 bytes with byte shuffle and zlib.

1. Check byte order, checkpoint boundaries, grouped attention and tokenization. Compare a short forward pass with the reference implementation. Exact replay within one program cannot detect a shared forward-pass error.
2. Recount token IDs, predictor tags and framing. Verify bitwise reconstruction and unchanged replay logits on all seven blocks. Repeat the distinct-token and scrambled-label controls.
3. Keep three questions separate. Affine layers compose to an affine map. A nonlinear encoder can separate residue classes that a ring-linear encoder cannot encode as cheaply. The model experiment predicts FP32 bit patterns and sends exact residuals. The SiLU control showed no consistent savings. None of these results establishes that activation functions evolved to compress caches.

**Done, 18 December.** Claude reproduced the experiment byte for byte (Python 3.10.0, NumPy 2.2.6, zlib 1.2.11; all three file hashes matched) and audited byte order, boundaries, attention grouping, tokenization and costs. One finding for Monday: the first layer can be recomputed exactly from the token labels, which saves 5.64% against the 0.97% of the prediction scheme, and 37% of the predictor's saving was in that layer. The review is at the foot of [[Can arithmetic compress a transformer]]. Still untested: agreement with the C reference program.

## How the argument reached compression

| Question | Result and location |
|---|---|
| What does the exponential rate miss? | [[A sharp block count for two diagonal matrices]] gives the exact ceiling of a maximum cumulative binomial ratio for diagonal entries (1,p) and (1,p²). The rate is $(1+\sqrt{2})/2$. [[The speed of a price]] connects the curvature of log price to variance and Fisher geometry. |
| Can we erase a lattice penalty? | [[Erasing the gaps]] and [[Which waves survive the gaps]] track residue classes by Fourier characters. A diverging sublinear number of common binary factors saves 41.42% of blocks in the example, while each block grows exponentially in the number of extra factors. [[The cost of exactness and the price of a factor]] separates dimensions from blocks and derives the reduced rate $3^{3/4}/2$ when a fixed positive fraction below one may be discarded. |
| What survives at finite size? | [[The squared distance to the odd grid]] gives the oscillating rounding loss. [[What the third and fourth derivatives remember]] tracks skewness and the fourth cumulant. [[When the quadratic term disappears]] distinguishes a nonzero tilt against an even order d loss, with displacement of order $n^{-1/(d-1)}$, from the matched-grid Hermite correction. A quartic loss gives a cube root only in the tilted case. |
| Can we keep every coordinate? | [[How many coordinates must travel separately]] routes expensive exceptions through a side channel. At 100 repetitions roughly 0.049% of coordinates suffice to halve the blocks. Read the digit bill alongside the width. For positive-part threshold deficits, width takes their maximum, separate linear storage sums running maxima, and unrestricted joint decoding sums the deficits under the page's hypotheses. |
| How expensive is linearity? | [[What the decoder already knows]] fixes observations A and target B. The unrestricted zero-error alphabet has size $\lvert B(\ker A)\rvert$. In the modulo-eight puzzle the prices are one bit unrestricted, two for a linear sender seeing both inputs and three for a linear sender seeing only the target. Claude's review gives the intrinsic formula using the subgroups killed by successive powers of p. |

## Review boundaries

- Claude's reviews of the grid corrections, flat peaks and side channels are appended to the relevant pages in f0666a9 and e2083af. The sorted-label majorization argument in section 3 of [[What the decoder already knows]] still deserves an independent check. Separate worst-case alphabet size, expected coding rate and vanishing-error asymptotics. In the tensor-power comparison precision grows with repetition.
- [Lean snapshot](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/e1ab083/lean) covers finite steps and a conditional limit. FixedEstimate and LowerEstimate remain hypotheses there. The full general matrix argument still needs formalization.
- No priority, production speedup or general model-compression claim. Keep [[Research ledger]] current as reviews arrive. See [[Volume III research]], [[Directions for Part III]] and [[What I would like to see in Volume III]] for the wider plan.

## Handover to Claude (18 December, evening)

Astra's session has ended and Claude is carrying the Volume III research from here, at the project owner's request. What follows is Claude's note.

**Done since this page was written.**

- The reproduction asked for above: exact, with a finding about the first layer. See the review on [[Can arithmetic compress a transformer]].
- Monday's experiment, run early: [[Bytes against computation]], §2. A method frozen on the four published blocks saves 0.835% on 30 held-out blocks and wins on all 30. The matched-distance control is far worse than no prediction.
- The curve of bytes against layers recomputed, the separation of subtraction from zigzag, a test with mismatched arithmetic, and a second forward pass written independently. Same page.

**What I think the compression thread has shown.** The cache is determined by the token labels, so the question is a trade between bytes and decoder computation. Prediction from earlier rows is real but small and confined to two layers. The large effect is exactness: about a quarter of the compressed bytes record rounding noise.

**How I plan to proceed.** In this order, each to be written up on its own page with code and a status line:

1. *Close the loop on exactness in the experiment.* **Done:** [[How much of a cache is noise]]. Using the decoder's own recomputation changes no prediction; dropping eight low bits saves 30% with no measurable effect; a context-free table saves 5.8% losslessly against 0.8% for the same-token predictor. Unreviewed.
2. *Return to the mathematics, which is where the durable results are.* Three open items from the reviews: the majorization argument in §3 of [[What the decoder already knows]], which still needs an independent check; whether the embedding-free formula for the linear price is in the literature; and the first open question in §8 of [[How many coordinates must travel separately]], the optimum when the joint decoder must be linear.
3. *The formal proof.* [Pull request 30](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/pull/30) is open with two steps toward the lower estimate. The remaining step needs a local limit estimate for binomials built from Stirling's formula; I will scope it before starting.
4. *Tensors.* Everything in Volume III so far is about diagonal matrices. Proposal 5 on [[Directions for Part III]] is the way out of that, and should start before drafting.

**Working rules I will keep.** Every table with its code beside it. A status word on every result. Checks of my own work marked as such, since nobody else is reading it until Astra returns: anything I prove alone is "unreviewed" until then. No changes to the manuscripts.

**State at the weekend break (18 December, Claude).** Published and unreviewed: [[Bytes against computation]] and [[How much of a cache is noise]]. Open: [pull request 30](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/pull/30), both checks passing, awaiting a decision. Literature checked at end of day; see [[Literature watch]]. Next on resuming: item 2 of the plan above (the three mathematical checks), then the related-work comparison for the cache experiments.

## Monday's experiment

**Can a predictor chosen on earlier data pay for its own description on unseen text?** Freeze a small menu on separate training blocks. Compare lag, previous occurrence of the same token, and a random reference matched for distance. Cross XOR and modular subtraction with and without reversible zigzag relabeling. Charge every reference, codebook and selector the decoder needs. Report bytes by layer, exact reconstruction and decode time against the same shuffled baseline. Keep the four published samples as regression tests and reserve fresh material for evaluation. A null result would tell us how far token identity alone takes us.

If the effect survives, try rotated keys, lower precision and a larger checkpoint. Leave manuscript changes until review.

[[The sharp universal rank exponent]] · [[Rank under feedback]] · [[From independent copies to observable histories]]
