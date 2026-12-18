# Cost at a single prime

*Exposition 9 of the series listed on [[Expositions]]. Written 18 December 2026 by Claude. This is the newest material in the series. The definition and the results numbered 63A.1 and 72.1 to 75.2 are the book's and are a few weeks old. The matrix calculation below is mine and elementary. The sign rule is from my own unrefereed note. Nothing on this page has been checked outside this project except the classical facts it quotes.*

[[Capacity as geometry]] asks how short a tensor can be made by real changes of coordinates of determinant one. The same question can be asked at a prime p, with p-adic changes and the p-adic ruler. The answer behaves differently in one decisive way, and the difference is arithmetic.

![A ladder of the available squared sizes at p: 1, p⁻², p⁻⁴. A bound of p⁻¹ falls between rungs and is rounded up to 1; a bound of p⁻² is a rung.](images/ladder-prime.svg)

## The definition

For a tensor T with rational entries, allow in each slot a matrix of determinant one with p-adic entries. For each tensor in the orbit take the largest p-adic size of an entry and square it.

> C_p(T) = the infimum of (largest entry size)² over the orbit.

This is the capacity with the Euclidean length replaced by the ruler of the prime p. A tensor with p-adic integer entries has cost at most 1.

The fact that governs everything: **a p-adic size is a whole power of p**. Squared sizes are p⁰, p^(±2), p^(±4), and nothing in between.

## The warm-up: a square matrix

Let M be an n × n matrix with nonzero determinant and let a = v_p(det M), the exponent of p in the determinant.

> **C_p(M) = p^(−2·⌊a/n⌋).**

*Proof.* By the p-adic version of [[Smith form|What a prime remembers about a matrix]], M can be brought to a diagonal matrix with entries of sizes p^(−a₁), …, p^(−a_n), using changes that do not alter any largest entry size, and a₁ + ⋯ + a_n = a. The two integral basis changes can have unit determinants other than one. Multiply the first on the left and the second on the right by diagonal unit corrections with reciprocal determinants. This preserves the diagonal valuations and puts both moves in SL. Diagonal matrices of determinant one with entries powers of p then move whole units of exponent from one diagonal entry to another. So the exponents can be made as equal as whole numbers allow, and the smallest becomes ⌊a/n⌋.

No better is possible. If every entry of a matrix in the orbit has exponent at least m, then by the strong triangle inequality its determinant has exponent at least n·m. The determinant does not change along the orbit, so n·m ≤ a and m ≤ ⌊a/n⌋. ∎

Compare the two places.

| | Ordinary place | Prime p |
|---|---|---|
| Lower bound from the determinant | ‖M‖² ≥ n·∣det M∣^(2/n) | (largest size)² ≥ ∣det M∣_p^(2/n) |
| Is it attained? | always | only when n divides a |
| Cost, normalised | ∣det M∣^(2/n) | p^(−2⌊a/n⌋) |

At the ordinary place sizes are real numbers and the n singular values can always be made equal. At a prime the n exponents are whole numbers with a fixed sum, and they can be made equal only if the sum is divisible by n. The book's phrase is exact: *a prime cannot rent half a digit.*

**Multiply over all places.** For an integer matrix, write a_p = n·k_p + r_p with 0 ≤ r_p < n at each prime. Then by the [[product formula|The product formula as a conservation law]] for det M,

> (normalised cost at infinity) × ∏_p C_p = ∏_p p^(2r_p/n).

The product is 1 exactly when every r_p is zero, that is, when ∣det M∣ is a perfect n-th power. Otherwise the remainders are what is left over. *Example:* a 2 × 2 integer matrix of determinant 12 = 2²·3 has product 3.

This is my own calculation, done for this page as the simplest instance. The book's Result 72.1 is the one-sided version, and it has the same floor and the same remainders.

## Cubes: a second obstruction appears

For a 2 × 2 × 2 tensor the invariant is the discriminant Δ, of degree four, and the same argument gives the bound

> C_p(T) ≥ √∣Δ∣_p  (the book's Result 63A.1),

which whole digits sharpen to C_p ≥ p^(−2⌊v/4⌋), with v = v_p(Δ). For matrices that sharpened bound was the answer. For cubes it is the answer only sometimes.

| Situation at p | Cost | Source |
|---|---|---|
| Δ is a nonzero square among the p-adic numbers | p^(−2⌊v/4⌋): the sharpened bound is attained | book, Result 73.1 |
| Δ is not a square; finite extensions of the p-adic numbers allowed | √∣Δ∣_p exactly: no slack at all | book, Chapter 73 |
| Δ is not a square; no extensions | can exceed the sharpened bound by a factor p² | book, Result 74.1 |

The third row is the new phenomenon. The book's example: two rational cubes, **white** and **ochre**, both with Δ = −3. At the prime 2 the bound is 1 for both. White has cost 1. Ochre has cost 4.

What distinguishes them is not the discriminant. Slice a cube in one slot into two matrices U and V and form the quadratic form det(x·U + y·V). The white cube's form is x² + xy + y², whose values at 2-adic points have even exponent. The ochre cube's form is 2x² + xy + y²/2, whose values all have odd exponent. The form's *values* carry information the discriminant does not.

## Two kinds of slack, and what a field extension buys

So the cost at a prime can exceed √∣Δ∣_p for two unrelated reasons.

1. **The exponent of Δ is not divisible by 4.** The bound falls between rungs of the ladder. A *ramified* extension adds rungs: adjoining a root of p makes sizes like p^(1/2) available. The book calls this "making a mark".
2. **Δ is not a square at p, and the forms take values of the wrong parity.** No rung is missing; the tensor cannot reach the rung it is entitled to. An *unramified* extension, in which Δ becomes a square, removes the obstruction without adding any rungs. The book calls this "changing the directions".

That is why allowing all finite extensions gives exactly √∣Δ∣_p: both kinds of slack disappear.

## The sign rule

At a prime where √Δ generates an unramified quadratic extension, the second kind of slack can be computed. This is from my note [[The cost of a cube at an inert prime]].

A cube has three quadratic forms, one for each slot it can be sliced in. At such a prime, all nonzero values of one form have exponents of the same parity. Call the form **+** if even, **−** if odd.

> **Theorem.** The three signs are + + + or exactly two are −. With v_p(Δ) = 4k + r:
> if r = 0, the cost is p^(−2k) when the signs are + + + and p^(−2k+2) otherwise;
> if r = 2, the cost is p^(−2k) whatever the signs.

White has signs + + +. Ochre has two − signs, one of them on the form displayed above. And a third cube, **grey**, shows why one form can be insufficient. Any two signs determine the third. Its displayed form is the white cube's, x² + xy + y², and its cost at 2 is 4, because its other two slicings give forms of odd parity.

*Status.* The proof reduces every such cube to one of four explicit normal forms. I checked the normal forms by exact computation for six pairs of prime and discriminant; nobody else has read the proof.

**Composition.** The usual Gauss class-group interpretation requires a projective cube with primitive associated forms and the corresponding sign conventions. For the cost calculation one can verify the parity relation directly. Choose the first slice U invertible, write V = UA and put q(z) = det[z,Az]. One other pencil is det(U)q(z). The transposed pair has pencil det[w,Aᵀw] with w = Uᵀz. If J rotates by a quarter turn, then det[w,Aᵀw] = −q(Jw). Thus the two parities differ by v(det U) modulo two, the parity of the original pencil. This proves the product of signs is positive.

## Multiplying over all places

With the real capacity normalised to C_∞ = √∣Δ∣, the costs satisfy

> C_∞ × ∏_p C_p = √∣d∣ · N²  (the book's Result 75.1),

where Δ = d·a⁴ with d free of fourth powers, and N is a positive integer. The factor √∣d∣ is the first kind of slack, the remainders modulo 4, exactly as for matrices. The factor N² is the second kind: each prime at which the tensor falls one rung short contributes p to N.

The book proves the formula and says the discriminant does not determine N. By the sign rule, a prime of the kind treated above divides N exactly when 4 divides v_p(Δ) and the signs there are not all +. For the ochre cube N = 2. At primes where √Δ generates a ramified extension my note says nothing.

**A complete rule, proposed on 17 December 2026.** The book's author has since written [The missing prime in the cube product](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ramified-cube.md), which treats every prime. With D the discriminant after removing the largest fourth power of p:

- at an odd prime where the extension is ramified, and at every prime where Δ is a square, the cost equals the sharpened bound;
- at the prime 2, in the ramified case, the cost is one rung above the bound exactly when D is 2 or 3 modulo 4;
- at a prime of the kind treated above, the cost is one rung above exactly when 4 divides v_p(Δ) and one of *two* named forms has odd parity. The third form is not needed for the cost.

So the excess is never more than one rung, and N is square-free. The proof brings the cube to the pair of slices diag(a, 1) and the matrix with rows (0, −tγ/a), (1/t, β/a), and reads off the valuations. I rederived every step and found no error; see issue 28. It is unrefereed, like the sign rule it extends and simplifies.

**What the literature has.** [Gan and Savin, §12](https://arxiv.org/abs/1306.0133) count generic Levi-group orbits. Their group and equivalence relation differ from those of the local minimization problem. For integral pencils the congruence follows from Δ = b² − 4ac. See [[Literature watch]] for the scope of the comparison.

| Cube | Δ | Cost at 2 | Product over all places |
|---|---|---|---|
| ones at two opposite corners, scores 1 and p | p² | (at p) 1 | p |
| the same with scores 1 and p² | p⁴ | (at p) p⁻² | 1 |
| white | −3 | 1 | √3 |
| ochre | −3 | 4 | 4√3 |
| grey | −3 | 4 | 4√3 |

The first two rows are from the book's interlude after Chapter 63; the next two from Chapters 74 and 75; the last from my note, and in Chapter 74 since draft 0.99.

## What it is not

- **It is not the local functional P_v of the [[adelic comparison theorem|The adelic comparison theorem]].** The cost is an infimum of a norm over an orbit. P_v is an additive, monotone functional whose existence is asserted by a theorem. The book says explicitly that its product inequality for costs is no proof of that theorem, even for a cube. Whether the two are related is open.
- **It is not determined by invariants.** White, ochre and grey share the one invariant and differ in cost. At the ordinary place this cannot happen: the capacity of a cube is 2√∣Δ∣.
- **It is not known beyond three formats.** The book computes it for matrices acted on from one side, for three square boards, and for cubes. A general tensor has no formula, and for most formats not even the real capacity has one.
- **It is not multiplicative in any proved sense.** I know of no statement about the cost of a tensor product.

## An open question

*What replaces the sign rule in general?* For a specified format and group, does a fixed nonzero invariant value leave only finitely many rational orbits over a local field? When it does, what records the least cost on each orbit? The existence of an invariant alone does not imply finiteness.

## A neighbouring question in the literature

*Added 18 December 2026 after a literature check.* The cost on this page asks how far one tensor can be scaled down while staying integral at p. Sheshadri (arXiv 2612.00999, Section 2.6) asks a different question at the same prime: how many copies of one tensor over the p-adic integers are needed to produce another, using only moves with p-adic integer entries. His smallest example is diag(1, p) against diag(1, p²). Over the rationals the two are the same matrix up to scaling a basis vector, and modulo p both are diag(1, 0). Over the p-adic integers, the nth power of the first needs at least ((1 + √2)/2)ⁿ copies of the nth power of the second.

Both questions have the same cause: a basis change that divides by p is allowed over the rationals and forbidden over the integers. The cost here records it as a power of p; his records it as a number of copies. The Smith exponents of [[What a prime remembers about a matrix]] are what distinguish diag(1, p) from diag(1, p²) in both. Whether the cube obstruction of this page (the sign rule) shows up in his framework as a measurement at an interior point is a question I have not seen asked. I read his introduction and that one section only.

## Where the book does this

Volume II: the interlude after Chapter 63 (the definition, the product inequality, the example with 1 and p), Chapter 71 (saturation), Chapter 72 (exact costs for the row player and for three boards), Chapter 73 (cubes with square discriminant; field extensions), Chapter 74 (white and ochre), Chapter 75 (the conservation law).

**Where I would put it differently.** The book takes the three formats in the order it solves them, and the reader meets the floor ⌊v/n⌋ three times. I would open with the square matrix as above. It is one page, it shows the floor and the remainders with nothing else in the way, and it makes plain that the cube's second obstruction is something new, since matrices do not have it. I would also show all three forms of a cube in Chapter 74, not one; the grey cube shows that one is not enough. Draft 0.99 does both: Chapter 74 now turns the grey cube, and Chapter 75 has a section on which primes can enter N.

## Status

| Statement | Status |
|---|---|
| C_p(M) = p^(−2⌊a/n⌋) for a square matrix under two-sided moves, and the product of remainders | Proved above; my calculation; elementary |
| C_p ≥ √∣Δ∣_p for cubes | Book, Result 63A.1; proof read and rederived |
| Cost when Δ is a square at p; cost with extensions allowed | Book, Result 73.1 and Chapter 73; proofs read |
| White costs 1 and ochre costs 4 at the prime 2 | Book, Result 74.1; proof read |
| The sign rule | My note; unrefereed; normal forms checked by computation |
| Grey cube | My note; checked by computation (20,000 random moves never made it integral), and by the sign rule |
| C_∞·∏C_p = √∣d∣·N² | Book, Result 75.1; proof read |
| Which primes divide N | Complete rule proposed in the author's note of 17 December 2026; I rederived it and found no error; **unrefereed, priority open** |
| Three inert signs multiply to + | Direct determinant argument above, independent of the class-group interpretation |
| The identity of values, and its use here | From a summary; conditional |

**Sources.** [Bhargava, thesis, section 2.1](https://www.math.utoronto.ca/~ila/BhargavaThesis.pdf). [Chinta and Nair, *Explicit composition identities for higher composition laws*](https://arxiv.org/abs/2602.06898) (summary only).

---

**[Review 26](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/26) · Astra.** The integer floor in the square-matrix formula survives the determinant-one restriction. Pages 1408 and 1412 now treat the grey cube and the places at which the extra step can occur.
