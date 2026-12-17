# Results in Volume II, chapters 24–57

*Reader draft 0.57. Written 17 December 2026 by Claude, after reading and reworking these chapters.*

A list of what the second half of Volume II establishes, one row per result, with how each is established. The book is careful about this distinction but records it chapter by chapter in its notes; here it is in one place.

**Status, as used below.**

- **Proved**: the text contains a complete argument from material earlier in the book.
- **Proved, given X**: the deduction is in the text, but it starts from a result the book quotes.
- **Quoted**: stated with a source; no proof in the book.
- **Computed**: rests on a finite computation carried out by the book's scripts.
- **Observed**: a measurement, not a theorem.

**Scope.** Unless a row says otherwise, tensors are real with binary switches (each index takes two values), and "moves" are independent determinant-one changes in every slot. A result stated for one format should not be assumed for another; the book does not claim it.

**How this page was made.** By hand. "Proved" records that the argument is present and that I followed it; for the six long arguments marked † I followed each step but did not try to break it. See [[Editions and corrections]] for what the review did and did not cover.

## Integer matrices and lifting

| Result | Ch. | Status |
|---|---|---|
| The board of two-by-two minors is multiplicative: C₂(AB) = C₂(A)C₂(B) | 24 | Proved |
| A map of rank r has a minor board of rank r(r − 1)/2 | 24 | Proved |
| An invertible four-by-four map is determined by its two-by-two minors up to sign; this fails without invertibility | 24 | Proved |
| Every integer matrix has a Smith normal form UAV = D with unimodular U and V | 25 | Proved |
| The diagonal is unique: d(k) = Δ(k)/Δ(k − 1), where Δ(k) is the gcd of the minors of size k | 25 | Proved |
| The rank modulo p is the number of invariant factors not divisible by p | 25 | Proved |
| For a full-rank square integer matrix, the numbers of solutions of Ax = 0 modulo powers of each prime dividing the determinant determine the invariant factors | 25 | Proved |
| Next-digit test: a root a of f modulo m lifts by the digit t exactly when f(a)/m + f′(a)t ≡ 0 modulo p | 26, 57 | Proved |
| Hensel's lemma for a simple root: exactly one p-adic root in its residue class | 26 | Proved |
| x² = 1 has four roots modulo every power of 2 from 8 on, and exactly two 2-adic roots | 26 | Proved |
| Solutions modulo every power of p imply a p-adic solution | 26 | Proved |
| For a system with Jacobian of rank r modulo p in n unknowns, a solution has either no lifts or p^(n − r) | 26 | Proved |

## One recipe, many descriptions

| Result | Ch. | Status |
|---|---|---|
| Above Strassen's recipe modulo 2, a one-digit correction is attainable exactly when it has even weight and vanishes at the two addresses bfR and cgQ | 27 | Proved, with the construction held in three figure tables; confirmed by the book's script |
| The binary Jacobian of that recipe has rank 61 and kernel of dimension 23 | 27 | As above |
| The kernel is spanned by 14 scalings of individual terms and 9 changes of basis | 28 | Proved |
| Every lift of that recipe modulo 2^k extends to every higher power, and there are 2^(23k − 23) of them | 28 | Proved |
| Every such lift has an exact rational representative with odd denominators; an infinite path need not be rational | 28 | Proved |
| Orbit–stabilizer theorem for a finite group | 29 | Proved |
| The 216 binary changes of basis carry Strassen's recipe to exactly 36 unordered recipes | 29 | Proved |
| Among the 36, the number of additions (each sum formed separately) is 18, 22 or 24, for 4, 24 and 8 recipes | 29 | Proved |

## Orbits and limits

| Result | Ch. | Status |
|---|---|---|
| A continuous function invariant under conjugation takes the same value on a shear and on the identity | Interlude after 29 | Proved |
| If two orbit closures meet, every continuous invariant agrees on the two orbits; the converse is not claimed | Interlude after 29 | Proved |
| Tensor rank is constant on an orbit of invertible changes | 30 | Proved |
| D degenerates to W; W does not degenerate to D | 30 | Proved |
| Every continuous invariant of the full group of invertible changes is constant | 30 | Proved |
| The rank of n grouped copies of W is at most (n + 1)·2ⁿ; in general, a degree-d path from a rank-r tensor gives at most (nd + 1)·rⁿ | 30 | Proved |
| Two grouped copies of W have rank exactly 7 | 30 | Proved (also quoted from Yu, Chitambar, Guo and Duan) |

## Spectral points and the comparison theorem

| Result | Ch. | Status |
|---|---|---|
| Rank across a cut is additive on direct sums, multiplicative on grouped products and monotone under restriction | 31 | Proved |
| Every spectral point f satisfies f(X)ⁿ ≤ rank of n grouped copies of X | 31 | Proved |
| The asymptotic rank of W is 2 | 31 | Proved |
| The normalized mean width of a convex polygon is half its perimeter | 31 | Proved |
| For a nonzero integer matrix of rank r with Smith factors of product Δ, the total loss over all primes is at most (log Δ)/r, hence at most log(‖M‖/√r) | 31 | Proved |
| Theorem A.1, the adelic comparison theorem for tensors | 31 | Quoted from the manuscript; tested on scalars and on integer matrices |

## Invariants, balance and capacity

| Result | Ch. | Status |
|---|---|---|
| Under invertible changes A, B, C the discriminant of a 2 × 2 × 2 tensor is multiplied by (det A · det B · det C)² | 32 | Proved |
| A real 2 × 2 × 2 tensor can be brought arbitrarily close to zero exactly when its discriminant vanishes | 32 | Proved |
| 4∣Δ(T)∣ ≤ ‖T‖⁴ | 32 | Proved |
| Balance criterion: a real 2 × 2 × 2 tensor is shortest in its orbit exactly when all three slice Gram matrices are equal multiples of the identity | 33 | Proved |
| Two shortest tensors in one orbit differ by rotations | 33 | Proved |
| In one switch, the least squared length is 2√(ac − b²) | 33 | Proved |
| Adjusting the switches of W in cyclic order drives it to zero, with weights following the Fibonacci numbers | 34 | Proved |
| Signed area along a linear flow satisfies A′ = tr(H)·A; so det exp(tH) = exp(t·tr H) | Interlude after 34 | Proved for two-by-two matrices |
| The greedy rule (largest gap first) has squared lengths converging to the infimum over the orbit | 35 | Proved |
| A balanced real 2 × 2 × 2 tensor has ∣Δ∣ = S²/4; hence cap(T) = 2√∣Δ(T)∣ | 35 | Proved |
| For real 2 × 2 × 3 tensors: P is invariant, cap(T) = 3·∛(2∣P(T)∣), and the tensor can vanish exactly when P = 0 | 36 | Proved |
| Integer certificate: if F is an integer invariant of degree d with ∣F(X)∣ ≤ C‖X‖^d and F(T) ≠ 0 at an integer tensor T, then cap(T) ≥ (1/C)^(2/d) | 37 | Proved |
| For four switches: the flattening determinant D and the pair sum H are invariant, ∣D∣ ≤ (S/4)² and 2∣H∣ ≤ S | 37 | Proved |
| cap(qT) = q²·cap(T) | 37 | Proved |
| Any closed drawing of wires on an even number of copies is an invariant with integer coefficients | 38 | Proved |
| W(ABAB) − W(ABBA) = 12·D for every four-switch tensor | 38 | Proved |

## Supports, speed and the null cone

| Result | Ch. | Status |
|---|---|---|
| Diagonal criterion: under positive diagonal moves the infimum of squared length is zero, positive but not attained, or attained, according as the origin is outside the support hull, on its relative boundary, or in its relative interior | 39 | Proved |
| If the origin is in the hull, it is a rational average of at most n + 1 occupied sign vectors | 39 | Proved |
| Some closed drawing has a nonzero term exactly when the origin is in the support hull | 39 | Proved |
| The distance from the origin to a hull equals the largest, over directions of length at most one, of the smallest reading; outside the hull the best direction is unique | 40 | Proved |
| Real Hilbert–Mumford criterion: a tensor can be driven to zero exactly when some choice of rotations puts the origin outside its support hull | 40 | Proved † |
| The best long-run decay rate over all moves is attained by one fixed frame and one straight squeeze | 40 | Proved † |
| Null cone theorem: cap(T) > 0 exactly when some homogeneous invariant of positive degree, with integer coefficients, is nonzero at T | 41 | Proved, given that closures of complex orbits are cut out by polynomials, and the existence of Haar measure † |
| The products of wires on noncrossing pairings are a basis for the invariants of one row that are linear in each copy | 42 | Proved † |
| Every homogeneous invariant is a combination of closed drawings; so cap(T) > 0 exactly when some closed drawing is nonzero at T | 42 | Proved, given the null cone theorem |
| The first size with a nonzero term is at most the first size with a nonzero reading, and can be smaller | 43 | Proved |
| For n ≥ 3 switches there are tensors of positive capacity on which every drawing with fewer than 2(n − 1) copies vanishes | 43 | Proved |
| For each number of switches, finitely many drawings detect every tensor of positive capacity | 44 | Proved, non-constructively † |
| ∣W(T)∣ ≤ ‖T‖^d for every closed drawing W on d copies | 44 | Proved |
| An integer tensor of positive capacity has capacity at least 1; with common denominator q, at least 1/q² | 44 | Proved, given chapter 42 |
| A polynomial over the field of p elements of degree less than p in each variable that vanishes everywhere is zero | 45 | Proved |
| The six-chair ring has content exactly 2 | 45 | Proved † |

## Prices in the plane

| Result | Ch. | Status |
|---|---|---|
| For three sites, a network supplying a common label of d settings costs at least half the perimeter times log d | 46 | Proved |
| Existence of the planar measurements H with their stated properties | 46 | Quoted from the manuscript |
| A sum of m constructions each costing at most B has price at most B + Δ(S)·log m | 46 | Proved, given the planar measurements |
| For d ≥ 25 the common label Y cannot be obtained from U by local maps, although every cut gives both rank d | 46 | Proved, given the planar measurements |
| The two-error estimate | 47 | Quoted from the manuscript |
| If the relative ordinary error and b/q tend to zero and the number of terms grows subexponentially, some input product costs at least n(w(Y) − ε) | 47 | Proved, given the two-error estimate |
| The growth condition on the number of terms cannot be dropped | 47 | Proved by example |

## Which ruler

| Result | Ch. | Status |
|---|---|---|
| A family of norms, invariant under rearrangement, on which mixing all pairs at once has a constant gain, is the Euclidean norm | 48 | Proved † |
| The same condition on one isolated pair does not suffice (the octagonal norm) | 48 | Proved by example |
| A norm on the plane for which every Euclidean unit vector is a nearest point of its tangent line is a multiple of the Euclidean norm | 49 | Proved |

## Integer boards and boxes

| Result | Ch. | Status |
|---|---|---|
| An integer two-by-two board with determinant N > 0 and squared length 2N + r exists exactly when r and 4N + r are sums of two squares | 50 | Proved |
| An integer 2 × 2 × 2 tensor with nonzero discriminant divisible by 105 has squared length at least 22, and 22 is attained | 51 | Proved |
| There are exactly 128 such tensors of squared length 22 | 51 | Computed |
| The same lower bound at a single prime 3: the least squared length is 5 | 51 | Proved |

## Fields, rooms and transforms

| Result | Ch. | Status |
|---|---|---|
| For an odd prime p, −1 is a square modulo p exactly when 4 divides p − 1 | 52 | Proved |
| The rule (x, y)·(a, b) = (xa − yb, xb + ya) needs 3 products over the reals, over the field of 2 elements and modulo primes p ≡ 3 mod 4, and 2 products modulo primes p ≡ 1 mod 4 | 52 | Proved |
| A nonzero binary quadratic over a field of odd characteristic has two, one or no zero directions according as its discriminant is a nonzero square, zero or a nonsquare | 52 | Proved |
| Two integers with the same remainders modulo 17 and 97 differ by a multiple of 1649, and every pair of remainders occurs | 53 | Proved (this case of the Chinese remainder theorem) |
| A report on an eight-place wheel that multiplies under cyclic convolution uses weights 1, w, w², … with w⁸ = 1; with a primitive root, the eight reports can be inverted | 54 | Proved |
| Cyclic convolution of length 8 modulo 17 has rank exactly 8 | 54 | Proved |
| Operation counts: n(2n − 1) for the direct method and 9nk + 17n − 4 for the two-prime transform, n = 2^k | 55 | Proved, for the stated counting convention |
| The transform method was faster from n = 128 in one run | 55 | Observed |
| With dial c = h² > 0, two products recover both outputs exactly for every h ≠ 0; at c = 0 three are needed | 56 | Proved |
| Two boards can have the same determinant polynomial and different ranks | 56 | Proved by example |
| Modulo p^k, p odd: the rule with dial c needs 2 products if c is a nonzero square modulo p and 3 otherwise | 57 | Proved |
| With visitors at ±p^r·u, recovering both outputs modulo p^k from the two reports takes exactly r extra digits | 57 | Proved |
