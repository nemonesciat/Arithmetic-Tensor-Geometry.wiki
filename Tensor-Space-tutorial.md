*Tutorial by Claude, 19 December 2026. Lessons 1 to 9 were written for Tensor Space 0.4; lessons 10 to 12 for 0.20 (commit 905b206). The code behind lessons 1 to 9 is unchanged in 0.20 and passes the same tests, but I have not stepped through those nine again in the new interface. Every number below was read off the running tool or recomputed independently, except where a lesson says otherwise. Hub: [[Tensor Space]].*

Each lesson asks for a prediction first. Make it before you click; the tool is most useful when it surprises you. A lesson takes five to ten minutes.

**Before you begin.** Download **Tensor Space.html** from the [repository](https://github.com/nemonesciat/Tensor-Space) and open it in a desktop browser. In version 0.20 it opens on a browser of examples; choose **Continue to workspace**. The tabs are in the middle of the top bar: Workbench, Network, Spaces, Model, Three legs, Curvature, Proofs.

## Lesson 1. One map, five spaces

*Tab: Spaces. Idea: one integer matrix means something different to the reals, to the integers and to each prime.*

The tool opens here, with A = diag(2, 3, 5) acting on five panels.

1. Read the captions. The sphere panel says det A = 30. The integer panel says index 30: the image of the integer lattice is a sublattice, and one lattice point in every 30 is hit. The three finite-field panels each say rank 2.
2. **Predict:** change the top-left entry from 2 to 1. Which captions change, and to what?
3. In the inspector on the right, type 1 in the top-left component and press Enter.

<details><summary>What happens</summary>

The determinant and the index both become 15. The field with 2 elements regains a dimension: rank 3, all 8 points hit. The fields with 3 and 5 elements still show rank 2. A prime p loses a direction exactly when p divides one of the diagonal entries, and the index is the product of everything the primes lost. **Undo** restores the 2.
</details>

Further reading: [[What a prime remembers about a matrix]].

## Lesson 2. A chain and its two readings

*Tab: Network. Idea: wiring is composition; the picture reads left to right and the formula right to left.*

1. Choose **Examples → Stretch & shear**. Three objects appear: a vector A = (1,1,1), a map B that doubles the first coordinate, a map C that adds the second coordinate to the first.
2. Read the contraction at the bottom. A feeds B feeds C, and the formula is written C · B · A. The network result is (3, 1, 1).
3. **Predict:** set the top-left entry of B to 0. What is the result, and what happens to B's sphere?
4. Try **Collapse**, which replaces the chain by its result, then **Undo**.

<details><summary>What happens</summary>

B now flattens the first coordinate, so its sphere becomes a disk. The result is (1, 1, 1): B sends (1,1,1) to (0,1,1) and the shear adds the second coordinate back to the first. *(This lesson is taken from the tool's README; I ran the other Network example, below, but not this edit.)*
</details>

## Lesson 3. The same matrix at two primes

*Tab: Network. Idea: rank depends on where you compute it.*

1. Choose **Examples → Prime collapse**. The map A is diag(1, 2, 1), followed by an identity. The tool switches to **Modular** with p = 2.
2. Read the inspector: rank 2, determinant 0. The middle entry has become 0.
3. **Predict:** what are the rank and determinant at p = 3? At p = 5?
4. Change the prime in the top bar.

<details><summary>What happens</summary>

At p = 3 the rank is 3 and the determinant is 2. The same holds at every odd prime, since only 2 divides an entry. Click **Real** to see the stored integers again; nothing was lost by looking modulo 2.
</details>

## Lesson 4. Two matrices that one question cannot tell apart

*Tab: Proofs → Bilinear forms. Idea: asking a matrix about x and x is a weaker question than asking it about x and y.*

The desk opens with A, all entries 2, and B, which differs from A in two places: 3 above the diagonal and 1 below it. The claim on screen is that xᵀAx = xᵀBx for every integer vector x.

1. Panel 1 shows the nine entries of D = B − A. Only two are nonzero: +1 at x₁x₂ and −1 at x₂x₁.
2. **Predict:** is the claim true?
3. Click the amber cell, then **Check this group**. The tool adds the two coefficients of the same monomial: 1 + (−1) = 0. Click **Check remaining zeros**. Panel 2 now reads 6/6, "All coefficients vanish".
4. **Predict:** now let the two inputs differ. Click **Separate the slots**. The claim becomes xᵀAy = xᵀBy. Which of your six steps is still allowed?

<details><summary>What happens</summary>

With one vector, x₁x₂ and x₂x₁ are the same monomial, so their coefficients may be added, and they cancel. The claim is true. With two vectors, x₁y₂ and x₂y₁ are different monomials. There are now nine groups, not six, and the tool refuses the pairing. It answers with a counterexample: x = (1,0,0), y = (0,1,0), where A gives 2 and B gives 3.
</details>

This is the small model behind [[Which questions detect input order]].

## Lesson 5. Where the number 2 gets in the way

*Tab: Proofs → Bilinear forms. Idea: "skew-symmetric means zero diagonal" needs division by 2.*

1. Click **Try a skew matrix modulo 2**. Now A is zero and B has a single 1 in the top-left corner, with the ring set to the integers modulo 2.
2. B equals minus its transpose here, because 1 = −1. **Predict:** does xᵀBx vanish for every x?
3. Read panel 2.
4. Change the ring to **Modulo 4** and the top-left entry of B to 2. Ask the same question.

<details><summary>What happens</summary>

No. The tool gives x = (1,0,0): A gives 0 and B gives 1. A skew matrix satisfies 2D₁₁ = 0, and modulo 2 that says nothing. Modulo 4 with the entry 2, the matrix is again equal to minus its transpose, and again x = (1,0,0) refutes the claim, because 2 is not zero but 2 × 2 is.
</details>

## Lesson 6. A proof you can hand to someone else

*Tab: Proofs → Bilinear forms, then a terminal. Idea: a proof record should be checkable by a program that shares nothing with the one that made it.*

1. Complete the proof of Lesson 4 and click **Export proof**. Open the saved file in a text editor. It contains the two matrices, the ring, the question and six moves such as `[2, 4]`. It contains no verdict.
2. Click **Replay file** and choose the file. The desk rebuilds the proof by recomputing every move.
3. Edit the file: delete one move, and replay. Then duplicate a move, and replay.
4. For a check that does not use Tensor Space at all, save [check.mjs](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/check.mjs) and run `node check.mjs yourfile.json`. It evaluates both matrices on basis vectors and their sums, a different method from the desk's.

<details><summary>What happens</summary>

With a move deleted the proof is incomplete: one group is left open and nothing is concluded. With a move duplicated the file is refused. On the unedited sample record the outside checker prints "Verified. Every coefficient group is present exactly once and vanishes."
</details>

## Lesson 7. Reading a Lean theorem

*Tab: Proofs → Lean reader. Idea: a formal statement is a tree, and a picture can explain why it is true without replacing the proof.*

1. The bundled theorem is `ATG.gen_tensor`: for lists a and b of exponents, the generating function of their "tensor" (all pairwise sums) is the product of their generating functions.
2. Click nodes of the tree to see each sub-expression's type. Below it are the three theorems the proof refers to.
3. In the illustration, a = (0, 1, 2) and b = (0, 1, 1). Each cell is one sum. **Predict:** what is the coefficient of x² in the product?
4. Click a cell showing 2.
5. Use **Open .lean or JSON** on any `.lean` file from the book's `lean/ATG` folder to get a list of its theorems with their tactic lines marked.

<details><summary>What happens</summary>

The coefficient is 3: the cells 2+0, 1+1 and 1+1. The repeated 1 in b counts twice, which is the point of using lists. The proof is by induction on b: each new entry j adds one row, which is xʲ times the generating function of a.
</details>

The reader displays; it does not verify. Lean itself checked the theorem.

## Lesson 8. Taking curvature apart

*Tab: Curvature. Idea: a curvature tensor at a point splits into three parts, and each part does something different to nearby paths.*

1. Choose **Load example → Mixed curvature**. On the right, the Ricci tensor has diagonal 7, 6, 2, 7 and scalar curvature S = 22.
2. Click the Ricci entry 6. The tool shows its four sources: R₁₂₁₂ + R₂₂₂₂ + R₃₂₃₂ + R₄₂₄₂ = 4 + 0 − 1 + 3.
3. Untick **Trace-free Ricci term** and **Scalar term**, leaving Weyl. **Predict:** what is the Ricci tensor now?
4. Switch the signature to **Lorentzian +++−**, then load **Pure Weyl**. Scroll to **Geodesic deviation** and press **Play** with the light beam selected.
5. Switch the observer to **Free fall** and play again.
6. Load **Constant curvature** and compare both observers.

<details><summary>What happens</summary>

The Weyl part has zero Ricci tensor; that is what defines it. For Pure Weyl, the light beam's circle is squeezed in one direction and stretched in the other. Its area is unchanged to first order, falls to about 0.79 of its starting value part-way through, and reads 1.105 at the end of the run (parameter 1.097). The Ricci panel does not move. In free fall the volume reads 0.1735 at the end (time 1.344). For constant positive curvature the light beam does not change at all, while freely falling separations grow like cosh t.
</details>

The animation solves J″ = −TJ with a fixed tidal matrix. It is a local model at one point, as the tool says, and cannot follow a geodesic across a real spacetime.

## Lesson 9. Why d applied twice gives zero

*Tab: Curvature, the two folded panels at the top. Idea: an identity is a pairing of terms.*

1. Open **Exterior derivative · Why does d² vanish?** and choose degree 1. The form is x₁x₂x₃x₄ dx₁.
2. Its derivative has three terms, and applying d again gives six signed terms. **Predict:** how do they cancel?
3. Hover over any of the six.
4. Open **Proof experiment · What did the diagonal lose?** Move the slider a. Watch vᵀMv, which never changes, and dα, which reads 2a.

<details><summary>What happens</summary>

The six terms cancel in three pairs. Each pair inserts the same two differentials in opposite orders, and swapping two differentials changes the sign. In the second panel, the quadratic readout is 2(x + y)² for every a, the same blindness as in Lesson 4. The exterior derivative sees 2a. Modulo 2 that is zero again, even though the two ordered slots still tell odd a from even.
</details>

## Lesson 10. A tensor with three legs, one prime at a time

*Tab: Three legs. Version 0.20. Idea: a matrix rank modulo a prime is only the first digit of what the prime knows.*

1. Choose **Load a tensor → Weighted copy**. The two slices are diag(2, 0) and diag(0, 4), so the output is z = (2x₀y₀, 4x₁y₁).
2. In panel 2, with prime 2, read the flattening along the output leg. Its Smith factors are 2 · 4 and their orders at 2 are 1 · 2. The rank modulo 2 is 0.
3. **Predict:** how many different outputs z are possible modulo 2? Modulo 4? Modulo 8?
4. Scroll to **Which outputs survive?** and switch between mod 2, mod 4 and mod 8.

<details><summary>What happens</summary>

1, 2 and 8. Modulo 2 both channels are invisible. Modulo 4 the factor 2 has appeared and gives two values; the factor 4 is still zero. Modulo 8 the first channel has four values and the second two. A factor of order e first shows itself modulo p<sup>e+1</sup>. The same grid marks which outputs need unequal inputs: with x = y only 4 of the 8 are reached.
</details>

This is the display the first assessment asked for. Background: [[What a prime remembers about a matrix]], [[Cost at a single prime]].

## Lesson 11. What flattening cannot see

*Tab: Three legs. Idea: three matrix ranks do not determine a tensor's rank.*

1. Load **GHZ · copy** and read the three flattenings: each has Smith factors 1 · 1.
2. Load **W tensor**. **Predict:** what are its three flattenings?
3. Read them.

<details><summary>What happens</summary>

Also 1 · 1 on every leg, at every prime. The two tensors are nevertheless different in kind: the first is a sum of two products and the second needs three, though it is a limit of sums of two. The quantity that tells them apart is the hyperdeterminant, which is 1 for the first and 0 for the second. The tab states that its ranks are matrix ranks, not tensor rank; this pair is why that sentence matters.
</details>

Background: [[The line through W]], [[Tensors of order three: first steps|Tensors of order three first steps]].

## Lesson 12. A square that hides a digit

*Tab: Proofs → Arithmetic memory → Squared forms. Idea: observing (xᵀAy)² instead of xᵀAy halves the precision.*

1. The reference A is the identity and the candidate B is diag(1, 3), at the prime 2 with cap 2.
2. Read the two lines under the matrices: the bilinear readings are **Distinct**; the squared readings are the **Same**. The state counts beside them are 136 and 16.
3. On the right, choose test 3, with x = (1, 1) and y = (−1, 1). The values are 0 for A and 2 for B; their squares are 0 and 4.
4. **Predict:** what changes if the cap is raised to 3?

<details><summary>What happens</summary>

At cap 2 the squares 0 and 4 both read 2, so the square cannot separate the matrices. At cap 3 they read 3 and 2 and it can. A squared readout at cap H carries the same information as the bilinear one at cap H/2 rounded up. The counts 136 and 16 are the numbers of distinguishable 2 × 2 matrices at caps 2 and 1.
</details>

Background: [[The price of a reference]], [[Paper V Pure tensor probes and the cost of a reference]].

## Exercises

1. In Lesson 1, find an integer matrix with determinant 1 whose rank is 3 at every prime, but which is not the identity. What does the integer panel show? *(Try a shear.)*
2. In Lesson 4, find a B different from A for which the claim with independent vectors is true modulo 2 but false over the integers.
3. In Lesson 5, explain why the same experiment modulo 3 or 5 cannot produce a skew matrix with a nonzero diagonal.
4. In Lesson 8, load **Pure trace-free Ricci** in Lorentzian mode. Predict which of the three deviation panels stay still, then check.

## Where to go next

- [[Tensor Space observation experiments]]: four saved scenes that use the Network and Spaces tabs on examples from Paper IV.
- [[Tensor Space as a tool an assessment]]: what the tool can and cannot yet do for the research.
- The [roadmap](https://github.com/nemonesciat/Tensor-Space/blob/main/ROADMAP.md), for what is planned.
