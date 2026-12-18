# Results in Volume II, chapters 24–97

*Reader draft 0.97a; Parts IX and X and the companion notes added 18 December 2026. Written 17 December 2026 by Claude, after reading and reworking these chapters. From Chapter 58 the book numbers its main results; those numbers are used below.*

*Checked against Volume II reader draft 0.99 (17 December 2026) on 18 December 2026.* The book now numbers and names every result; where this page describes a result in words, the chapter's own heading is the citation.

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

## Part VII: measurement by evaluation (Chapters 58–66)

| Result | Ch. | Status |
|---|---|---|
| 58.1: the evaluation board at 0, 5, 10 has Smith factors 1, 5, 50; in general 1, h, 2h² at 0, h, 2h | 58 | Proved |
| 59.1: the Vandermonde determinant is the product of all later-minus-earlier gaps; proved by a change to the Newton basis with no division | 59 | Proved |
| Over a modulus m the evaluation board is reversible exactly when every gap is a unit | 59 | Proved |
| The Gram board of power sums has determinant the discriminant | 60 | Proved |
| 60.1: the Gram determinant of a tall board is the sum of the squares of its maximal minors | 60 | Proved |
| 61.1: four points on [−1, 1] with the largest gap product are ±1, ±1/√5 | 61 | Proved |
| The maximizer is unique for any number of points, and its monic polynomial satisfies (x² − 1)F″ = n(n − 1)F | 61 | Proved |
| 62.1: with four reports each wrong by at most one, the cubic coefficient is wrong by at least 4 at any four points, and by exactly 4 at ±1, ±1/2 | 62 | Proved |
| The best points for volume, for worst-case error and for squared error are three different pairs | 62 | Proved |
| 63.1: for distinct integers the product 0!·1!⋯(n − 1)! divides the Vandermonde determinant, with equality for consecutive integers, at every prime at once | 63 | Proved |
| 63.2: the worst single-coefficient loss at p is at least the valuation of (n − 1)!, attained by consecutive integers | 63 | Proved |
| Total loss and worst loss can differ for arrangements with the same determinant | 63 | Proved by example |
| 63A.1: for a rational cube, C∞ times the product of the local costs is at least 1 | Interlude after 63 | Proved |
| 64.1: with repeated addresses and local (Hasse) coefficients, the determinant is the product of the gaps between different addresses, each to the power of the product of the multiplicities | 64 | Proved |
| 65.1: on a grid the digit losses of the two directions add exactly | 65 | Proved |
| Four pins with distinct coordinates in both directions can fail; a rotation that preserves every distance can make a working set fail | 65 | Proved by example |
| 66.1: for five integral reports on four independent columns, volume = index × length of the primitive relation | 66 | Proved |

## Part VIII: what survives, and what it costs at each place (Chapters 67–75)

| Result | Ch. | Status |
|---|---|---|
| 67.1: V = δ·E(C)·E(R) for an integer matrix of rank r, where V is the length of its list of r-minors, δ their gcd, and E the heights of the column and row spaces | 67 | Proved |
| 67.2: η = log(V/δ)/r adds on tensor products; it is not monotone under local maps | 67 | Proved |
| The gap between arithmetic and geometric means is a relative entropy; relative entropy is nonnegative | 68 | Proved |
| 68.1: log(‖M‖/√r) minus the total prime loss equals the sum of the local relative entropies, plus η, plus half the ordinary relative entropy | 68 | Proved |
| Relative entropy adds exactly across a partition when the intermediate distribution matches the block totals | Interlude after 68 | Proved |
| 69.1: one player with determinant-one moves on r independent rows of volume V reaches squared length r·V^(2/r) and no less | 69 | Proved |
| 69.2: (cap(T)/r)^r/δ² = (cap(T⊥)/q)^q for a full-row-rank integer tensor and its primitive complement | 69 | Proved |
| 70.1: Minus and Plus agree in every Smith list, volume, height and singular spectrum on every cut, and have capacities 0 and 3∛4 | 70 | Proved |
| 71.1: saturating a slot of size r and index δ gives cap(T) = δ^(2/r)·cap(S) | 71 | Proved |
| The order of saturation can change the final tensor; a prime can divide an invariant when every unfolding is primitive | 71 | Proved by example |
| 72.1: the row player's local cost is p^(−2⌊v_p(δ)/r⌋), and the product over all places is E(R)^(2/r) times the remainders | 72 | Proved |
| 72.2: for three square boards with P ≠ 0, the local cost is p^(−2⌊v_p(P)/6⌋) | 72 | Proved |
| 73.1: for a cube whose discriminant is a nonzero square in the p-adic numbers, the local cost is p^(−2⌊v_p(Δ)/4⌋) | 73 | Proved |
| Allowing finite field extensions, the local cost of any cube with Δ ≠ 0 is √∣Δ∣_p; with Δ = 0 it is 0 over the original field | 73 | Proved |
| 74.1: two cubes with discriminant −3 have costs 1 and 4 at the prime 2 | 74 | Proved |
| 75.1: C∞ times the product of the local costs is √∣d∣·N², where Δ = d·a⁴ with d free of fourth powers and N a positive integer | 75 | Proved; N is not computed from Δ |
| 75.2: the product is 1 exactly when Δ is a positive rational fourth power | 75 | Proved |
| The number of lists of n letters with frequencies (3/4, 1/4) lies between exp(nH)/(n + 1) and exp(nH) | 75 | Proved |

## Part IX: the geometry of compression (Chapters 76–85)

Scope for this part: a finite real list in fixed product coordinates, n independent copies, and loss measured as a fraction of squared length. Rates are in bits per copy. Rows marked **new here** are, as far as this wiki knows, not taken from a source; nobody outside the project has checked them.

| Result | Ch. | Status |
|---|---|---|
| 76.1: the fewest coordinates keeping 1 − ε of the squared length are found by taking shares in decreasing order | 76 | Proved |
| Keeping shelves separately in two copies keeps the product of the two retained shares | 76 | Proved |
| The layers of n copies carry binomial weights; the number of light letters has mean n/3 and mean square departure 2n/9 for the first relation | 77 | Proved |
| 77.1: the share with ∣h/n − 1/3∣ ≥ t is at most 2/(9nt²) | 77 | Proved (Chebyshev's inequality) |
| 78.1: (log N_n)/n tends to the entropy H(p), at every fixed loss strictly between 0 and 1 | 78 | Proved (asymptotic equipartition, with converse) |
| At zero loss the rate is log d for d occupied letters; it equals H exactly when the positive shares are equal | 78 | Proved |
| Exact shelf sizes for the scores √3 and 1 at 99 percent, n = 4 to 100; at n = 100 the shelf needs 91 address bits where 100·H is 81 | 79 | Computed |
| 79.1: the fewest address switches per copy tend to H; below H the retained share tends to 0 | 79 | Proved |
| 80.1: the square-root arrows of two distributions have cosine c^n after n copies | 80 | Proved |
| The best error in guessing which of two sources sent a word is at most c^n/2 | 80 | Proved |
| 81.1: the least squared error of a rank-k approximation is the sum of the squared stretches beyond the kth; the same value is reached by keeping k entries after orthogonal changes on the two sides | 81 | Proved, given the real spectral theorem (Eckart–Young) |
| 81.2: across one cut, (log r_n)/n tends to the entropy of the squared stretch shares | 81 | Proved |
| 82.1: an error fraction δ after a change of basis costs at most κ²δ after undoing it, with equality possible | 82 | Proved |
| Condition numbers multiply under tensor products | 82 | Proved |
| An integer shear with integer inverse can make deleting one entry cost 1 + m² times the whole message | 82 | Proved |
| 83.1: N(x, ε) ≤ k·s ≤ k·‖B‖² ≤ k·κ(A)² for an integer receiver B with column support at most s and k stored coefficients | 83 | Proved; **new here** |
| 83.2: with conditioning budget α, the coefficient rate is at least max(0, H − 2α) | 83 | Proved; **new here** |
| With inverse entries of denominator q the bound becomes k·q²·‖B‖²; the least q is the last Smith step | 83 | Proved |
| 84.1: the joint loss of commuting slot projections lies between the largest and the sum of the separate losses | 84 | Proved |
| With a fixed number of slots, every slot can reach its own optimal dimension rate H_i at once | 84 | Proved (truncated higher-order singular values) |
| 85.1: the tree of differences on m places has √m ≤ κ ≤ √(6m(h + 1)); problem 6 removes the depth | 85 | Proved |
| 85.2: for whole-array unimodular changes at conditioning rate α, the optimal coefficient rate is exactly max(0, H − 2α), with the board and the reading order fixed before the list is seen | 85 | Proved; **new here**. Developed on [[Compression and integer recovery]] |
| 85.3: for nonzero T and f(S) > 1 a spectral point f bounds every exchange rate: m/n ≤ log f(T)/log f(S) | 85 | Proved, given the spectral points of chapter 31. (Absent from draft 0.98; restored and numbered in 0.99) |

## Part X: the arithmetic of interference (Chapters 86–97)

The book does not number the results of this part; the descriptions are mine. "Mean" is a limit of time averages for a fixed finite list unless the row says otherwise.

| Result | Ch. | Status |
|---|---|---|
| Filing two readings u, v together changes the bill by 2uv; for a product of two lists of length two the discriminant recovers the hidden pair up to order, and the unfiled bill is B² + (A − C)² | 86 | Proved |
| M·E − F is a sum of squares: a payment for each drawer smaller than the fullest, and the squared gap of each pair inside a drawer. So F ≤ M·E, with equality described exactly | 87 | Proved |
| For two hands of length two, E/2 ≤ F ≤ 3E/2, both sharp | 88 | Proved |
| ‖a ∗ b‖ ≤ (sum of ∣a_i∣)·‖b‖; a strip of r ones against a long strip approaches gain r; no lower bound holds uniformly for long strips | 88 | Proved (Young's inequality, one case) |
| Multiplying lists on the integers is polynomial multiplication in one dial per prime; the six-place board has bill 8 and its square has bill 116 | 89 | Proved |
| N⁴/M ≤ E(A) ≤ N³, and E(A) ≥ 2N² − N with equality for a set of primes; N powers of two have energy (2N³ + N)/3 | 90 | Proved |
| E_N = N² + 2·Σ φ(m)·⌊N/m⌋² over m from 2 to N | 91 | Proved |
| N²·⌊log₂ N⌋/72 ≤ E_N ≤ N²(1 + 2 log N) | 91 | Proved. The constant is left open in the book; it is 12/π² ([issue 25](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/25), D1) |
| The limiting fourth mean of a finite Dirichlet polynomial is the bill of its square; independent prime dials give the same value | 92 | Proved |
| On 0 to T, the observed second mean of a polynomial on 1, …, M differs from its limit by at most 4M·H_(M−1)/T of that limit | 93 | Proved |
| For unit scores through N: listening time N³ gives a fourth mean of order N² log N; listening time N from zero gives at least N³/(16 log N) | 93 | Proved |
| The strips at the primes multiply to squared length ζ(2σ) for σ > 1/2; the share at address 1 is 1/ζ(2σ); exponents at different primes are independent under the law n^(−2σ) | 94 | Proved |
| Σ τ(n)²·n^(−2σ) = ζ(2σ)⁴/ζ(4σ) for σ > 1/2, and cutting the lists before or after multiplying gives the same limit | 95 | Proved |
| The largest reading of a unit list at σ > 1/2 is √ζ(2σ); at σ ≤ 1/2 no bound holds | 96 | Proved |
| Two testing rows at distances a and ca from the line σ = 1/2 approach an angle of cosine 2√c/(1 + c) | 96 | Proved |
| The mean of ∣ζ(σ + it)∣⁴ is ζ(2σ)⁴/ζ(4σ) for σ > 1 | 96 | Proved (classical). Nothing is claimed for σ ≤ 1 |
| For scores 1, 1, 1, q at 1, 2, 3, 6: the fourth mean is V = 20 + 4∣1 + q∣², V + 4∣1 − q∣² = 36, and the frame is square exactly when V = 28 | 97 | Proved |
| Every even mean is unchanged by reflecting the frame; one reference lamp gives 5 + 2·Im(q) and detects the reflection | 97 | Proved |
| The reciprocal of a plane lattice of area one is its quarter turn, so Θ(t) = Θ(1/t)/t for every such lattice | 97 | Proved, given the Gaussian exchange of Volume I, chapter 45 |

## The companion notes to draft 0.97a

These are in the repository beside the chapters, not in the printed pages. I rederived each.

| Result | Where | Status |
|---|---|---|
| For any functionals obeying the rules of Theorem A.1, every nonzero matrix of rank r has H = log r and P_v = s_v·log Σ b_i^(λ/s_v), with b_i the Smith sizes or singular values; the surplus is at least (λ/2)·log r + (λ/r)·h(C) | ADELIC-COMPARISON.md, section 2 | Proved, given the rules of Theorem A.1 |
| The same for direct sums of decomposable tensors in disjoint blocks | section 3 | Proved, given the rules |
| P_v/λ → log F_v as λ → ∞, for every tensor; P_v → H in mean as λ → 0 | section 4 | Proved, given the rules |
| diam(S)·log 2 ≤ H(W) ≤ W(S)·log 2; on collinear sites D and W have the same price and capacities 2 and 0 | section 5 | Proved, given the rules |
| The signed Jacobian of the seven-product recipe has rank 61 over every field, with all Smith factors one | AUDIT-SOLUTIONS.md, section 1 | Proved; the triangular minor is also Computed |
| A fifth visitor off both diagonals of the square keeps the four readings independent through every turn | section 2 | Proved |
| The invariant floor: capacity times the product of local minima is at least L^(−2/d) | section 3 | Proved |
| The heaviest type of n visits is the one from which no single transfer gains | section 4 | Proved |
| The graph of a matrix has squared volume det(I + AᵀA), the sum of the squares of all minors; its logarithmic slope under scaling is the mean order of minor | TENSOR-HYPOTENUSE.md | Proved (Cauchy–Binet) |

## Added or renumbered in drafts 0.98 and 0.99

Draft 0.98 numbers the results of Chapters 24–57 and 86–97. In draft 0.98 most of the new headings carried a status word in place of a name; draft 0.99 names all 118 results, including 28 in Chapters 1–23. The numbers on this page for Chapters 58–85 are unchanged; for the other chapters this page still describes results in words. Results that are new to the printed text:

| Result | Ch. | Status |
|---|---|---|
| 27.2: the signed derivative of the seven-product recipe has rank 61 over every field, and all its nonzero Smith factors are 1 | 27 | Proved; the triangular minor is also Computed. Was in the workshop supplement |
| 31.1: under the rules of Theorem A.1, every matrix of rank r has H = log r and P_v = s·log Σ b_i^(λ/s); the surplus is at least (λ/2)·log r + (λ/r)·h(C) | 31 | Proved, given the rules. Was in the companion note |
| 31.2: ℓ·log 2 ≤ H(W) ≤ W(S)·log 2, with ℓ the largest distance between two sites | 31 | Proved, given the rules |
| 31.3: on a line D and W have the same price and least squared lengths 2 and 0 | 31 | Proved; the bound 2 for D by a new elementary argument, which I checked |
| 91.3: E_N = (12/π²)·N²·log N + O(N²) | 91 | Proved, given the value of Σ 1/j², which is quoted |
| A fifth seat off both diagonals works through every turn | 66 | Proved. Was in the workshop supplement |
| The invariant alone: the product of the unnormalised local minima is at least L^(−2/d) | 75 | Proved. Was in the workshop supplement |
| The heaviest pile is the one from which no single transfer gains | 77 | Proved. Was in the workshop supplement |
| The grey cube: the same displayed form as the white cube, and cost 4 at the prime 2, because a second form takes only values of odd valuation | 74 | Proved. Added in draft 0.99 |
| Which primes can enter N: N is square-free; an odd prime enters only when the extension is unramified and nonsplit, 4 divides v_p(Δ) and some form has odd valuation; 2 also enters when v₂(Δ) is 1 modulo 4 | 75 | Stated, with the proof in the project note; marked unrefereed. Added in draft 0.99 |
