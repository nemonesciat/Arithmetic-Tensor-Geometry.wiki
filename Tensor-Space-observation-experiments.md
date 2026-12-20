*[[Tensor Space]] · [[Tensor Space tutorial]] · [[Permissible observations]] · [Four downloadable scenes and a lesson](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/arithmetic-renormalization/scenes) · Tensor Space 0.2*

Related results · [[The minimum memory of a tensor]] and [[Visual proofs of arithmetic memory]]

Related investigation · [[When every coordinate is essential]] and [[What a restricted observation remembers]]

New results for review · [[Four transcendental factors and a rational contraction]] and [[The cost of remembering a wiring]]

Related investigation · [[A proposal for arithmetic tensor dynamics]] and [[Intrinsic tensor contraction]]

Proposed exercise · [[Encoding tensor operations in one number]] uses exponent collisions to distinguish the terms that belong in a contraction from the terms that would corrupt it.

## Predict, then change what can be observed

1. Open **equal.json** and compare chains B and E. Both read 18. One matrix has an added alternating part. Why does any equal pair of inputs miss it?
2. Open **ordered.json**. Keep the matrices and change the endpoints. The results are 2 and 3. Reverse the choices and obtain 2 and 1. Compare the two matrix ranks in the field at 2. See [[Which questions detect input order]].
3. Open **stopping.json**. Follow the three coordinates through the slab transitions. The final counts are 1 continuing, 21 stopped and 42 fully visible. The fraction $21/64$ tends toward $1/3$ as the matrix repeats. [[Which questions preserve transcendence]] explains why this fraction matters.
4. Open **return.json**. Select chain A and then C in Spaces. Both first maps have rank one. Only the first loses the last direction after another step. [[Three binary spins at two]] uses the projective form of this test.

The Network inspector includes endpoint vectors and covectors. Spaces displays the map between them. A change of experiment can expose a real difference even if a previous scalar answer was identical.

## Using scenes as research material

Pair each conjecture with a small prediction the reader can test, a saved scene, and an exact calculation. These scenes use native three-dimensional chains. They illustrate slices, transition counts and derivatives. They do not simulate the full sixteen-spin tree. Keep large coefficients and prime-power valuations in exact arithmetic.

A useful extension would let two panels share a tensor while using different questions. For tree models the display would show the visible vertices, the answer sectors, their exact common exponent and the per-leaf rate side by side. Preserve both input order and the observation rule in saved files. The diagram in [[Same visibility different arithmetic]] is a first test case for such a view.

## A fifth experiment on paper

Use the two tables in [[The economy of observations]]. Predict the price of a column before and after seeing a row. Change the entries while keeping their parity and total fixed. [Check the exact ranges and path budgets](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/economy.py). A future interface could highlight the cells that merge and show their common exponent after each step. See [[A language for observations]].

## Exact price experiment

[Proof viewer notes, data and independent checker](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/companions/price-geometry) accompany [[Reading transcendence from price geometry]]. Start with the switch from 8 to 39. Keep the finite truncation visible and distinguish exact replay from the infinite theorem.
