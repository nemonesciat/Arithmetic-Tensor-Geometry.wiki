*First research project for [[Volume III research]] · Working chapter plan and verification record*

Related results · [[The minimum memory of a tensor]] and [[Visual proofs of arithmetic memory]]

Related investigation · [[When every coordinate is essential]] and [[What a restricted observation remembers]]

Related investigation · [[A proposal for arithmetic tensor dynamics]] and [[Intrinsic tensor contraction]]

Inverse question · [[Recovering a tensor from its own growth]] asks when the observation identifies its source.

# What does it cost to preserve a property?

> A tensor determines what transformations are possible. Geometry determines which observations are accessible. Arithmetic determines what survives their interaction.

Treat this as a thesis to test. A change in the tensor, the permitted observations or the arithmetic readout can change the conclusion. The first project holds one tensor and one arithmetic target fixed and varies access and symmetry.

## The problem for the reader

A binary tree carries a positive integer weight for every spin assignment. You may inspect individual spins and return just one bit. Sum the weights separately for yes and no. How few spins must you inspect to retain exactly one third of the original exponential rate of divisibility by two? What changes if your answer must survive every interchange of two child subtrees?

Start by predicting whether adaptation helps. In the model of [[The price of one bit]] the answer changes when symmetry is imposed.

## A route through the project

| Stage | Reader's task | Evidence to produce |
|---|---|---|
| 1. Define the experiment | Distinguish a tensor, a question and a readout using [[A language for observations]] | A four-cell table with all sector sums |
| 2. Price interaction | Compare the row and column questions in [[The economy of observations]] | Derive both extremes of the interaction range |
| 3. Detect orientation | Use the first two [[Tensor Space observation experiments]] | Two equal diagonal contractions and one distinguishing input |
| 4. Change scale | Derive the stopping probability in [[Which questions preserve transcendence]] | Explain why a rational multiplier preserves a Liouville number |
| 5. Forget interfaces | Compare the histogram and single bit in [[When the boundaries disappear]] | Identify exactly which realization each proof uses |
| 6. Optimize | Establish the block bounds and lattice recurrence in [[The price of one bit]] | A lower bound valid for every observer and a matching construction |
| 7. Require symmetry | Work through the sibling flags and the two mandatory levels | The three exact prices at a common target |

## A small laboratory exercise

Take eight leaves. Set every spin above the four parents of leaves to 0. In each sibling pair of parents require equal flags. Demand exactly one pair of ones, then check only its four leaves for zeros. How many internal sites and leaves are read in the worst case? Why does swapping the two halves preserve the answer? What changes if the inspected leaves must be listed before either flag is known?

There are seven internal reads and four leaf reads. Either half can carry the flag, so a fixed set implementing this same event must include all eight leaves. The two accepted placements have equal weight, giving one extra power of two. This example motivates the asymptotic problem. The optimal fixed question at large heights is allowed to be a different event.

## From price to arithmetic type

Work through [[How a lattice evolves with price]] and [[Reading transcendence from price geometry]]. Compare the two budgets before plotting them. Reproduce the switch from 8 to 39 and explain why a finite picture cannot certify infinitely many approximations. The proof of the infinite statement is in Section 20.

## Completion and review

- **Written argument available.** Paper IV Sections 6, 9 and 10 specify the tensor and local computations. Sections 13–15 explain the observation classes. Section 17 proves the three prices. [Read the draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-iv-spin.pdf).
- **Reproducible checks available.** In the [research directory](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/arithmetic-renormalization) run observations.py and price.py with assertions enabled. Compare every determinant and read total with Section 17. QueryCost.lean verifies selected steps.
- **Before treating the chapter as reviewed.** Independently reconstruct the lattice certificate, audit the uniform cost bound for adaptive transcripts, check the moving basis in the separate three-spin appendix, and distinguish written arguments from machine-checked ones. No independent review of the new claims is recorded.
- **Further research.** Locate the next change of slope, determine which optimal policies have finite descriptions independent of height, and test which conclusions persist at odd primes. The smaller-spin problem has its own ledger at [[Three binary spins at two]]. It is independent of the sixteen-spin price theorem.

Return to [[Properties of tensors and questions]] for the broader programme.
