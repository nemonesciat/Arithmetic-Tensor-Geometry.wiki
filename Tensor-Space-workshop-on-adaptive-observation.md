*[[Tensor Space]] · [[Seventeen adaptive questions]] · Workshop proposal and tested replay data*

**Working companion.** [Download the offline replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/learning.html) · [[Illustrated guide to the six papers]]. The standalone demonstration implements the fixed transcript. The [Tensor Space roadmap](https://github.com/nemonesciat/Tensor-Space/blob/main/ROADMAP.md) records the requests for an integrated workshop and proof provenance.

**Extension for the workshop.** Offer a known parity toggle for the three-odd-entry mask. Show 14 versus 17 calls at cap three. For [[Why 108 fixed questions suffice]], display each parent as a two-by-two tile. Hide any two children and draw the pair of forms that becomes indistinguishable. Use the [checked examples](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/learning.py).

## Guess the profile

Start from the Arithmetic workshop in Tensor Space 0.14 or later. Try the alternating form against zero with tied inputs, then separate the inputs. Next use the hidden square at cap three. Ask which question distinguishes the pair. The proposed next exercise asks the learner to determine all possible answers for one hidden form.

**Proposed addition to Arithmetic.** Let the learner choose a pair of points in a six-by-six grid. Order both axes by (1,0), (1,1), (1,2), (1,3), (0,1), (2,1). Keep computed answers hidden until the learner asks or can deduce them. Start with the nine parity samples in order (1,0), (0,1), (1,1) in both slots. Offer two buttons, *Ask here* and *Find a separating question*. Count paid calls separately from deductions. A repeated or forced query should explain why it was redundant.

1. **The short path.** Use nine odd samples. Stop after nine questions and explain why no remaining query can split the candidates.
2. **The hard path.** Load the [17-call fixture](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/adaptive-17.json). After nine answers there are 256 profiles in this example. Display the eight subsequent binary splits. Ask the learner to predict which squares change after each answer.
3. **The adversary.** Highlight the first two parity cells, enumerate the two or four compatible hard masks, then show how choosing a minimum cost keeps both candidate families alive. Separate this universal lower-bound exercise from replaying a single path.

## Requested proof and catalog features

- Show the congruence imposed by each reading, the current number of profiles and a pair of compatible forms with different answers at a selected undecided cell.
- In the catalog, link the grid to its sample values, basis order, precision, strategy and transcript. Hide coefficients in learner mode. Export a separate verifier record with the witness.
- Use the existing proof timeline to distinguish a recomputed answer, an inferred answer and a Lean-checked lemma. Verify maximality separately before claiming a replay proves optimality.
- Keep arithmetic exact. Start at cap three with 36 cells. Use integer arithmetic with explicit size checks before scaling up.

## Acceptance test

The [replay checker](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/replay-adaptive.mjs) imports the evaluation functions in Tensor Space at commit 2f4a4eb. It reproduced every answer, all 16,384 profiles of the normalized mask with pivot A, and four arrays per profile. The target grid is

~~~text
010100
111111
020200
222222
102012
201031
~~~

This fixture is for a workshop implementation. The current graphical interface has no required import support for it. [Run instructions](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/memory-review.md).
