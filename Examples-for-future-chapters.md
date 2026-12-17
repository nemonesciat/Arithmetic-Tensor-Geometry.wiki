# Examples for future chapters

*Last checked: 17 December 2026.*

Elementary constructions found in the research papers and in outside expositions. Each has its source, what a student needs first, and an exercise. Ordered by how little machinery is needed. Examples taken from an outside author are attributed and should be credited if used.

## Ready now

### 1. The triangle and the shared index
- **Source.** *The conjectures of Leopoldt and Gross–Kuz'min*, paragraph "Role of arithmetic tensor geometry".
- **Construction.** Three factors x, y, w sit on a unit equilateral triangle. Compare x₁y₁ + x₂y₂ with x₁w₁y₁ + x₂w₂y₂.
- **Needs.** Volume I ch. 4.
- **Exercise.** Compute the price of each sum. Which costs more, and by how much per bit?

### 2. Triangle gives 2, tripod gives 9/4
- **Source.** *The matrix multiplication exponent is nine fourths*; entry 3 of the Volume II research bibliography.
- **Needs.** Volume I ch. 4, 6–8.
- **Exercise.** For a tripod with unit arms, compute the pairwise distances and the three-way price, and form the ratio 6 ÷ 8/3.

### 3. A tensor every cut misreads
- **Source.** *Arithmetic tensor geometry*; entry 2 of the research bibliography. Recomputed independently by Don Gunter.
- **Needs.** Volume I ch. 4 (cut rank).
- **Exercise.** Show every cut rank equals d, then find the least d with d³ > 27(d − 1)².

### 4. Same height, different coordinates
- **Source.** Pengbin Feng, arXiv:2612.21913, §5.5.
- **Construction.** The vectors (3, 4) and (6, 8): Euclidean lengths 5 and 10, but at the prime 2 the second has largest coordinate of size 1/2, so both have logarithmic height log 5.
- **Needs.** Volume II ch. 1–5.
- **Exercise.** Do the same for (6, 8) and (9, 12). Why can no rescaling change the height?

### 5. A hidden factor of p
- **Source.** Don Gunter, *Taking Arithmetic Tensor Geometry Apart*, idea 3.
- **Construction.** The matrix with rows (1, 1) and (1, 1 + p). Its entries share no factor, yet it reduces to diag(1, p).
- **Needs.** Volume II ch. 4 (Smith normal form).
- **Exercise.** Reduce it by integer row and column operations. What is its rank modulo p?

## Needs one new idea

### 6. Same law, different integer machine
- **Source.** Don Gunter, same post, Part II.
- **Construction.** A = diag(3, 3, −3) and B = 3I − 2J, with J the all-ones matrix. Same characteristic polynomial, minimal polynomial and traces; Smith factors 3, 3, 3 against 1, 3, 9.
- **Needs.** Volume II ch. 4 and ch. 18.
- **Exercise.** Reduce both modulo 3. One vanishes at once; how many applications does the other need? Find a rational matrix P with BP = PA and compute its determinant.

### 7. Rank as a height
- **Source.** *Adelic comparison for tensors and Hodge filtrations*, opening.
- **Construction.** For a matrix with its two factors a unit apart, measure log rank. Keep additivity under tensor product and monotonicity under local maps; allow more factors.
- **Needs.** Volume I ch. 4; the term *spectral point* (now defined in Volume II ch. 31).
- **Exercise.** Check that cut rank is additive on direct sums, multiplicative on tensor products and cannot rise under local maps.

### 8. The product formula for a matrix
- **Source.** Don Gunter, idea 4; he credits one of his reviewers.
- **Construction.** For a nonzero integer matrix of rank r with Smith factors of product Δ, the per-prime losses sum to at most (log₂ Δ)/r, which is at most log₂(‖M‖_F / √r).
- **Needs.** Volume II ch. 4; Cauchy–Binet; the arithmetic–geometric mean inequality.
- **Exercise.** Verify both inequalities for the matrix in example 5 with p = 3.

### 9. Combining primes when the combination moves
- **Source.** *Vojta's conjecture and strong Bombieri–Lang*, introduction.
- **Needs.** Volume II ch. 4, 21.
- **Exercise.** Not yet designed. A two-prime, 2 × 2 toy version is wanted.

## For a later volume

### 10. Powerful numbers
- **Source.** *The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions*.
- **Needs.** The statement needs only Volume I ch. 21; the proof needs simultaneous comparison.
- **Exercise.** List the powerful numbers below 1000 and the smallest gaps between them. Test d > n^(1 − 3/√10)/52 on the progressions you find.

### 11. Periods as integrals
- **Source.** *Schanuel's conjecture*, introduction: write z as the integral of du/u from 1 to e^z.
- **Needs.** Volume I ch. 24–26.
- **Exercise.** Not yet designed.

## Open questions for the book

- Which of 7–9 can be stated and proved for 2 × 2 matrices only?
- Is there an example where the Euclidean price and a p-adic price disagree that fits on one page?
