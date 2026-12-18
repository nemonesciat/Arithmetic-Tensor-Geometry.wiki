# Notation by chapter

*Volume II, chapters 24–97, reader draft 0.97a. Written 17 December 2026; chapters 58–75 added the same day and chapters 76–97 on 18 December.*

*Checked against Volume II reader draft 0.99 (17 December 2026) on 18 December 2026.* Draft 0.99 uses one convention for W in Chapter 84 (settings 1 and 2, so the lamps are 211, 121, 112) and says how it relates to the 100, 010, 001 of Chapter 31.

The book reuses letters freely: D, W, B, P and H each mean five or more things across chapters 24–57. Draft 0.57b removed the worst collisions and the book's own reference.md now has a notation section; this page remains as a chapter-by-chapter key. This page says what each letter means **in each chapter**, so a reader who opens the book in the middle, or returns after a break, can get their bearings.

**How this page was made.** By hand, from a full reading of the chapters. It lists the letters that carry a chapter's argument, not every letter that appears in a workshop. It is interim: the book's own [reference.md](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/reference.md) should eventually hold this ([issue 19](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/19)). If a line here disagrees with the chapter, the chapter is right; please correct the line.

## Conventions that hold throughout

| Symbol | Meaning |
|---|---|
| e, f | the lists (1, 0) and (0, 1); a word such as *efe* is the pure tensor e ⊗ f ⊗ e |
| 1, 2 in an address | the two settings of a binary switch; 121 is the entry with first digit 1, second 2, third 1 |
| D (as a tensor) | two unit lamps at 111 and 222, that is eee + fff |
| W (as a tensor) | three unit lamps at 211, 121, 112, that is fee + efe + eef |
| U, V | the two slices (boards) of a tensor at a chosen switch, unless the chapter says otherwise |
| a, b, c (Gram) | a = U · U, b = U · V, c = V · V |
| S | total squared length of a tensor (sum of squares of all entries) |
| Δ | usually the discriminant b² − 4ac of det(xU + yV); see chapters 24–25, 31 and 46–47 for other uses |
| cap(T) | infimum of squared length over determinant-one moves in every slot (from chapter 36) |
| t | a squeeze factor or a real parameter; a time in the interlude after chapter 34 |
| p | a prime |

**Logarithms.** Natural in chapter 31 (from "A logarithm of rank" to the end of the comparison theorem) and in chapter 40. Base two in chapters 46–47.

## Chapters 24–30

| Ch. | Letters |
|---|---|
| 24 | **A**: the four-by-four board of an operation on two-by-two matrices. **X**: a fixed two-by-two matrix; **Y**: its input. **C₂(A)**: the six-by-six board of two-by-two minors. **u, v**: two lists whose shadows are measured. **T** = A⁻¹B. **Δ(k)**: greatest common divisor of all minors of size k. **I, U, V, D**: a basis adapted to the dial of chapter 23 (here D is a matrix with diagonal 1, −1). |
| 25 | **u, v**: the two allowed moves. **A**: an integer matrix. **U, V**: unimodular row and column changes. **D**: the diagonal Smith form. **d(i)**: the steps (invariant factors). **Δ(k)**: as in chapter 24. **m** = 2^k: a modulus; **e**: the exponent of 2 in a step. |
| 26 | **m**: the modulus already reached (a power of p). **a**: a solution modulo m. **t**: the new digit. **q** = f(a)/m. **f′**: formal derivative. **α**: a p-adic root. **F**: a list of polynomials; **J**: its Jacobian. **u, v**: correction digits, later correction lists. **a, b**: the two lists of a pure tensor (from "A tensor gains a digit"). **B**: the demanded change. |
| 27 | **a, b, c, d**: entries of the left matrix. **e, f, g, h**: entries of the right matrix (not the lists e, f). **P, Q, R, S**: the four outputs. **aeR** and the like: an address, "how much of ae goes to R". **Moves 1–84**: one per coefficient digit, twelve per product in the order a b c d, e g f h, P R Q S. **Home**: the address aeR. **B**: a requested binary change. |
| 28 | **A, B, C**: changes of basis in the final, middle and starting planes. **X, Y**: the two input matrices. **W**: the output board of one term. **m**: a power of 2. **H, K, L**: the binary digit boards in A = I + mH and so on. **u, v**: scaling bits of a term; on page 570 also entries of L, with **w**. **h(i,j), k(i,j)**: entries of H and K. **s**: an odd scaling, later a particular 2-adic number. |
| 29 | **r, s**: a quarter turn and a reflection of the square. **g, h, k**: group elements. **u, v, w**: the three nonzero arrows (1,0), (0,1), (1,1) over the field of two elements. **A, B, C**: as in chapter 28. **D, E, W**: the three boards (left, right, output) of one term. **G**: a common change in all three planes. **P(i,j)**: the projection fixing arrow i and killing arrow j, written "ij". |
| Interlude | **D(u,v)**: signed area. **S, S(t)**: a shear. **P(t)**: a change of scale. **f**: a conjugation invariant; **c** = f(S). **d(M)**: dimension of the fixed space. **N** = S − I. |
| 30 | **D, W**: the two tensors (first use). **A, B, C**: invertible changes in the three slots. **p, q** = e ± tf. **C(t)**: the centred family. **Z** = fff. **F(x,y)** = det(xU + yV); **a, b, c**: its coefficients. **u** = t²; **H(u)** = W + uZ. **X * Y**: grouped product. From "Two copies deserve another look": **a, b, c, d** are labels (neither win, first only, second only, both); **L**: a linear expression; **v**: its coefficient list; **s, t**: signs. |

## Chapters 31–36

| Ch. | Letters |
|---|---|
| 31 | **R**: rank across a cut. **f**: a spectral point. **X ≤ Y**: X is a restriction of Y. **ε, c, C**: rates in the modular comparison. **W(S)**: normalized mean width of a set S of points (not the tensor W). **soft_w**: soft maximum at scale w. **H**: a geometric tensor functional. **M**: an integer matrix; **r**: its rank; **s_i**: Smith factors; **L_p**: local score; **Δ**: product of the Smith factors (not a discriminant). **K**: a number field; **v**: a place; **n_v**: its weight; **F_v**: local size. **P_v**: a local functional; **λ**: its parameter; **E**: expectation. |
| 32 | **G**: the group of determinant-one changes in three slots. **S(t)**: the diagonal squeeze (t, 1/t). **P**: any continuous invariant. **Q**: the symmetric board of the quadratic F. **r, s, u, v, h**: entries of U and V after the reduction on page 675. **m, n**: squared lengths of the two boards. |
| 33 | **G₁, G₂, G₃**: Gram matrices of the three switches. **N** = ‖T‖². **A**: a determinant-one matrix; **u, v**: perpendicular unit arrows. **X**: the tensor after the initial rotations. **r, s, t**: three squeeze factors; **m**: the resulting multiplier at an address. |
| 34 | **Ledger**: three integers proportional to the lamp weights, in address order 211, 121, 112. **a, b, c**: ledger entries (not Gram entries); **d**: their common divisor; **p** = b + c; **u**: weight factor of a move. **P, Q**: actual weights of two slices; **r** = pair weight over solitary weight. |
| Interlude | **D**: differentiation; **exp(tD)**: translation. **X**: a vector field; **Φ**: its flow. **H**: a velocity matrix (diagonal 1, −1 in the squeeze). **A**: signed area. **J**: the quarter-turn velocity. **A, B, C**: velocity matrices in three slots. **r, s, q**: entries of a traceless H. |
| 35 | **g**: the gap, g² = (a − c)² + 4b². **G**: a Gram matrix. **L** = 2√(det G): least sum in one switch. **r** = g/S; **R**: the largest r over the three switches. **B**: the limit of the squared lengths, then the infimum over the orbit. **x, y** and **r, s, t, u**: entries of the diagonal board U and of V on pages 748–749. |
| 36 | **A, B**: two tensors with three boards (format 2 × 2 × 3). **h**: the score of the extra lamp (h = 0 gives A, h = 1 gives B); also a group element on page 760. **U, V, W**: the three boards as columns of four (W is not the tensor). **Z**: a test board. **N**: the normal, as a list and as a board. **P(T)** = det N, the degree-six invariant. **R**: a row change; **L**: its action on four positions. **a, b, c**: squared lengths of the three boards. **w**: the cube root of 2. **p** = det N; **K**: a target normal; **k**: a common factor. |

## Chapters 37–45

| Ch. | Letters |
|---|---|
| 37 | **D(T)**: determinant of the four-by-four flattening (not the tensor D). **S(T)**: squared length. **F**: an integer invariant; **d**: its degree; **C**: a constant with ∣F(X)∣ ≤ C‖X‖^d. **H**: the opposite-pair sum. **u, v**: two columns inside H. **q**: a common denominator. |
| 38 | **[i, j]**: the wire weight j − i. **A, B, C**: the three pairings of four copies, (12)(34), (13)(24), (14)(23). **x, y**: lists of four digits, one per copy. **W(ABBA)** and the like: the reading of a closed drawing (not the tensor). **a, b, c, d**: diagonal scores at 1111, 1212, 2121, 2222. **E(x,y)**: the alternating test. **J**: the sum over four addresses, equal to 24D. **s**: a squeeze factor. |
| 39 | **O**: the origin. **v**: the weight (sign) vector of an address. **u**: a list of exponents, one per switch. **K**: the convex hull of the occupied weight vectors. **p**: the nearest point of K to O. **w**: a supporting direction. **r**: radius of a ball inside K. **m**: smallest nonzero squared score. |
| 40 | **x**: the list of squeeze records; **u**: a unit direction; **s**: amount spent. **m**: decay rate. **L(s)**: length after spending s. **d** = ‖p‖. **k**: an integer direction. **B**: the tensor after the limiting turns. **D**: the largest hull distance over all choices of axes (not the tensor). **r**: cost of a move; **c, C**: positive constants; **M(s)**: best length within budget s. |
| 41 | **A, B**: two two-by-two boards, all ones and all ones with a −1 (not the pairings, not chapter 36). **a, b, c, d**: entries of a board. **F**: an invariant polynomial. **L**: a limiting shortest array. **U, V**: two slices; **U** also a unitary matrix and **D** a Gram table on page 867. **x, s, w**: stretch logarithm, its sum at an address, squared magnitude there. **P, Q**: polynomials from the orbit closure theorem. **J(t)**: a product of three row additions. |
| 42 | **A, B, C**: pairings, as in chapter 38. **Words** such as 1212: a choice of one entry from each of four columns. **D**: erase one mark; **U**: add one mark (operators on lists). **f**: a list of coefficients. **n** = 2m: number of visitors. **P**: the polarization of F. **M(i,j)**: partial reading between two slices; **a, b, c**: its entries. **J**: a signed permutation. **p, q**: slice lengths. |
| 43 | **P, A, B, C, D**: five lamps (P at 1111, the others with a single 1). **p, a, b, c, e**: how many copies of each. **d**: total number of copies; **q**: the common count of the four small lamps. **Q**: the average of A, B, C, D. **b**: least number of copies that balance the support. **w**: least number of copies on which a whole drawing reads nonzero. **h, a, b, c, e**: the five scores, on page 907 only. **D**: an absolute determinant, on page 909. |
| 44 | **u, v**: two strips of the frame. **F, G, H**: readings kept in the drawer (H is not the pair sum here). **x, y**: two scores. **W**: any closed drawing; **d**: its number of copies. |
| 45 | **Content**: the greatest common divisor of a polynomial's coefficients. **X**: the four-by-four matrix of a four-switch tensor. **J**: the signed permutation of a double wire. **M** = Xᵀ J X J. |

## Chapters 46–57

| Ch. | Letters |
|---|---|
| 46 | **A, B, C**: sites in the plane. **d**: number of settings of a label. **i, j, k**: labels on the three edges. **a, b, c**: side lengths; **x, y, z**: vertex weights. **Δ(I)**: half the perimeter of the hull of I (the same number as W(S) in chapter 31). **w(Y)**: weight of a product of shared labels. **H**: one planar measurement; **f**: with H = Δ(S) log f. **P**: the supremum of all H. **B**: the largest input cost; **m**: number of terms. **Y, U**: the two tensors that fool every cut. |
| 47 | **Y**: target; **Z**: output; **G**: grid correction; **L**: ordinary residual, with Y = Z + G + L. **b**: denominator bits of Z; **q**: bits of congruence of G; **β** = b/(b + q). **r** = ‖L‖/‖Y‖; **α** = log(1 + 3r); **t** = α + β. **R**: diameter of the sites; **Δ**: half-perimeter; **D**: number of entries of Y, zeros included. **E**: a single-entry array. |
| 48 | **N**: an unknown norm. **E**: the Euclidean norm. **k**: the gain of a round. **e**: the first unit arrow; **v**: the flat arrow; **u, w**: unit arrows on the other seven lamps. **U**: three normalized rounds. **R, S**: two mirrors. **c(j)**: twice the cosine after j turns; **a(j)** = 2^j c(j). |
| 49 | **O**: a point off the strip. **p**: the pin (nearest point). **w**: a direction along the edge. **N**: the visitor's norm. **u, v**: Euclidean unit arrows; **t**: the angle between them; **A**: a total angle; **n**: number of steps. |
| 50 | **(a, b), (c, d)**: rows of an integer board. **N**: its determinant (not a norm). **S**: its squared length. **r** = S − 2N: the excess. **x, y, u, v**: two representations x² + y² = r and u² + v² = 4N + r. |
| 51 | **A, B, C**: coefficients of det(xU + yV) = Ax² + Bxy + Cy². **a, b, c, d**: entries of U; **e, f, g, h**: entries of V. **m, n**: squared lengths of two opposite faces. **t**: the score of one spare lamp. **F, C, d, Q**: an invariant, its constant, its degree, a product of primes. |
| 52 | **Q(x,y)** = x² + y². **J**: the quarter turn. **m**: a slope with 1 + m² = 0. **h** = (p − 1)/2. **(x, y), (a, b)**: the two inputs; **s, t**: the two outputs. **P, R**: the two products of the cheap recipe. **F** = Ax² + Bxy + Cy². |
| 53 | **s, t**: outputs, as in chapter 52. **k**: number of steps of seventeen. **m**: a root of −1 in a room. **a, b**: two remainders of one output (from "The fare home"). **z** = a + 17k. **Mark**: one counted arithmetic instruction. |
| 54 | **w**: the weight a visitor gives position one. **z**: an eighth root of unity. **H**: the sum of its eight powers. **Visitor k**: uses the kth power of two. **E, O**: reports on the even and odd lamps. |
| 55 | **p, q**: the primes 12,289 and 40,961. **n** = 2^k: the wheel size. **Home, Away**: the two operation counts. |
| 56 | **c**: the dial, with determinant x² − cy². **h**: with c = h². **F(z)**: the quadratic xa + (xb + ya)z + ybz². **e**: the marker with e² = 0 (not the list e). **d**: an error allowance. **A, B, C, D**: increments of the four entries on page 1146. |
| 57 | **h** = p^r u: the visitors' position. **k**: digits wanted. **m**: a root; **j**: its next digit. **D** = f(m)/p^k. **v**: with m = 5v. |

## Chapters 58–75

Conventions for these chapters: a **visitor** is an evaluation point and its **address** is the point; a **lamp** is a basis polynomial and its **score** a coefficient; **v_p(x)** is the exponent of p in x; logarithms are natural from chapter 67 on.

| Ch. | Letters |
|---|---|
| 58 | **a, b, c**: coefficients of a + bx + cx². **f**: that polynomial. **h**: the spacing of three visitors. |
| 59 | **x₁, …, x_n**: addresses. **t**: the visitor now entering; **a, b, c**: earlier addresses (not coefficients). **V**: the evaluation (Vandermonde) board. From "The height above a chord": **a, t, b** are three addresses in order and **h** a height. |
| 60 | **V**: evaluation board; **G** = VᵀV, the Gram board of power sums. **s_k**: sum of kth powers of the addresses. **F**: the monic polynomial with those roots; **Q(t)**: its reversal. |
| 61 | **s**: inner visitors at ±s; **m**: midpoint of the inner pair. **V(s)**: the gap product (not a board). **F**: monic polynomial of the addresses; **G** = F/(x − t). **q**: square of an interior address. |
| 62 | **L_t**: the polynomial that is 1 at t and 0 at the other addresses. **w(t)**: its leading coefficient, the weight of the report at t. **T(x)** = 4x³ − 3x. **q** = s². **A, B, C, D**: the four columns of the evaluation board; **e**: the part of D perpendicular to the others. |
| 63 | **v_p(d)**: exponent of p in d. **m**: population of a remainder box (also a modulus). **d(t)**: product of the gaps from t to the other visitors. **e**: extra digits; **k**: digits wanted. |
| Interlude | **Δ**: discriminant of a cube. **C∞** = cap/2. **C_p**: infimum of the squared largest p-adic entry size over determinant-one moves at p. **M**: largest entry size. |
| 64 | **u**: a small step, x = t + u. **D_k f(t)**: coefficient of u^k in f(t + u). **d** = b − a. **h**: separation of two visitors about to meet. **U, V**: residual value and slope (solution 5). |
| 65 | **a, b, c, d**: coefficients of a + bx + cy + dxy. **h, k**: side lengths of a rectangle. **T**: an array of coefficients; **V, U**: evaluation boards for the two directions. **e, g**: worst losses in the two directions. **t** = 1/√2. |
| 66 | **A, B, C, D, E**: the five pins and their reports. **M**: the 5 × 4 board with rows (1, x, y, xy). **z**: a primitive relation. |
| 67 | **M**: integer board of rank **r**. **C, R**: its rational column and row spaces. **U, W**: integer bases of the full lattices in C and R; **L, K**: their integer left inverses; **A** = LMKᵀ. **δ**: gcd of the r-minors (this is the Δ of chapter 31). **V**: length of the list of r-minors (not a board). **E( )**: Euclidean height of a subspace. **η** = log(V/δ)/r. |
| 68 | **a_i**: pile sizes; **A**: their sum; **q_i** = a_i/A. **p**: demand frequencies; **q**: allowances. **K(p, q)**: relative entropy. **H(p)**: entropy (not a functional). **u**: the uniform distribution. **D**, **D_p**: the loss at a prime. **w**: shares of squared singular values. **L** = log(‖M‖/√r). |
| Interlude | **p, q, m**: three distributions on four labels; m has the block totals of p and the within-block proportions of q. |
| 69 | **r**: number of rows; **n**: their length; **q** = n − r. **V**: volume of the rows. **z**: primitive list of maximal minors, so the minors are δz. **h**: the other players' combined move; **k**: its inverse transpose. **∧^r h**: its action on r-minors. **m**: infimum of ‖(∧^r h)z‖. **T⊥**: the complementary tensor. |
| 70 | **Minus, Plus**: the two stacks. **s**: their common sign. **a, b, c**: three signs in the workshop. |
| 71 | **M** = AU with U a basis of the saturation; **δ** = ∣det A∣. **S**: the saturated tensor. **h** = δ^(1/r). **u, v**: two scores in the collectors' family. **F**: an integral invariant of degree **d**; **L**: its constant (not a logarithm). **P**: the degree-six invariant of chapter 36. |
| 72 | **c_p**: row player's local cost. **C_p**: cost with all players. **a**: least valuation of the maximal minors; a = rk + b. **m**: least entry valuation. **c∞**, **C∞**: normalized real costs. **U, W**: p-adic Smith changes. |
| 73 | **I_p** = √∣Δ∣_p. **C_p**: cost over the p-adic numbers. **G_p**: cost allowing finite extensions. **A, B, C**: coefficients of the pencil. **L**: matrix of left factors. **a, b**: scores of two opposite lamps; **h** = v_p(a) + v_p(b). **r**: a fourth root of Δ. **e**: ramification index. |
| 74 | **White, Ochre**: the two cubes. **j**: smaller valuation of x and y. **z**: a root of z² + z + 1. **c**: a parameter in the pencil x² + cy². |
| 75 | **m**: largest attainable least valuation at p. v_p(Δ) = 4k + r; **j** = k − m. **d**: fourth-power-free part of Δ with its sign; **a**: with Δ = d·a⁴; **N**: product of p^j. **n**: number of tickets; **h**: visits to the smaller pile; **H**: entropy. |

## Chapters 76–85 (Part IX)

Conventions for these chapters: a **drawer** or **address** is a coordinate, and a **word** is an address of n copies; a **share** is a squared entry divided by the squared length; logarithms are to base two from chapter 78 to chapter 85, and the unit is the bit. **The first relation** is (1, 1, 0, 0, −2) and **the turned relation** is (1, −1, −1, 1, 0), both from chapters 66 and 75. The capital letters A, B, C, D, E are also the names of the five drawers, so E is a drawer, an average and (in Part X) a bill.

| Ch. | Letters |
|---|---|
| 76 | **x**: the list; **y**: what is put back. **p_i**: share at i. **ε**: allowed fraction of squared length lost. **N(x, ε)**: fewest coordinates that keep 1 − ε. **n**: number of copies. |
| 77 | **h**: number of light letters (A or B) in a word. **C(n, h)**: binomial coefficient. **M_h**: share of layer h. **X_i**: mark at position i. **E[ ]**: average weighted by shares (the chapter warns that E is also a drawer). **t**: tolerance on h/n. |
| 78 | **L_i** = −log p_i: charge of a letter. **S(w)**: charge of a word; **P(w)**: its share. **H**: entropy in bits. **V**: variance of the charge. **t**: half-width of the band; **b**: share outside it. **M**: number of typical words. **s** = n(H + t), **r** = n(H − t). **N_n**: N for n copies. |
| 79 | **h**: number of the smaller letter. **R**: running shortage. **B_n**: fewest binary switches addressing the shelf. **D, k**: positions and places kept, in C(D, k). **a**: rounding error per stored entry. |
| 80 | **p, q**: two distributions. **a, b**: the unit arrows of their square roots. **c**: their dot product. **θ_n**: angle after n copies. **P, Q**: shares of one word at the two desks. **t**: a small departure (problems 5–6). |
| 81 | **M**: the board across a cut (a matrix, not a count). **u, v**: unit arrows. **L**: a space of dimension at most k; **P**: projection onto it. **σ_i**: stretches. **a_i** = ‖Pu_i‖². **w_i**: squared stretch shares. **r_n**: least rank at the allowed loss. |
| 82 | **A**: an invertible board; **B**: its inverse. **e**: error in the stored list. **‖ ‖_o**: operator norm. **κ**: condition number. **δ**: error fraction at the transformed desk. **m**: size of the shear. |
| 83 | **B**: the integer receiver; **z**: stored list with at most **k** nonzero entries. **s**: largest column support. **A**: unimodular board. **κ_n**, **k_n**: condition number and count at n copies. **α**: conditioning budget. **q**: common denominator of B. |
| 84 | **d**: number of slots. **L_i**: space kept at slot i. **e_i**: loss from projection i alone; **e**: joint loss. **H_i**: entropy across cut i. **k_i**: dimension at desk i. |
| 85 | **m**: block size (and, in the last section, a number of copies). **h**: depth of the tree, the integer part of log m. **A**: the differencing board; **B**: its inverse. **d**: number of letters, dark ones included. **M**: number of typical words; **t** = n^(−1/4). **R(α)**: the rate. **f**: a spectral point; **S, T**: two tensors. |

## Chapters 86–97 (Part X)

Conventions for these chapters: **filing** adds the entries whose addresses have the same sum (or, on the integers, the same product); a **drawer** is now the set of entries filed together; a **bill** is a sum of squared magnitudes. Logarithms are natural, declared in chapter 91; the one exception is the base-two logarithm in chapter 90, problem 8, and log₂ N written out in chapter 91. **A mean** is a time average, or an average over independent dials, and the chapter says which.

| Ch. | Letters |
|---|---|
| 86 | **z, w**: the dials of the two hands. **u, v**: the two readings that meet in the middle drawer. **(a, b), (c, d)**: the two hands' lists. **A, B, C**: the three drawer readings (problem 6). |
| 87 | **x_j**: readings in one drawer of size **m**. **s**: their sum; **u** = s/m. **M**: size of the fullest drawer. **E**: bill before filing. **F**: bill after filing. |
| 88 | **E, F** as in 87. **a, b**: two strips; **c_k**: their convolution. **r, s**: lengths of two strips of ones (s is no longer a sum). |
| 89 | **z**: dial of the prime 2; **w**: dial of 3. **F(z, w)**: the six-place board as a polynomial (not the bill F). **A** = (1 + z)², **B** = 1 − z². **a, b**: lists on the positive integers; **c(n)**: their Dirichlet convolution. **e**: the list with a one at address 1. |
| 90 | **A**: a finite set of positive integers. **r(n)**: number of ordered pairs from A with product n. **E(A)**: multiplicative energy. This is the *filed* bill, the F of chapter 87 for a board of ones; the unfiled bill is N². **N**: size of A. **M**: number of distinct products. |
| 91 | **N**: the shelf is 1, …, N. **r_N(n)**: orders reaching n. **E_N**: energy of the shelf. **(u, v)**: first integer point on a ray; **m**: its larger coordinate. **φ**: Euler's count. **L**: side of a square border. |
| 92 | **F**: the board of 89. **D(t)**: sum of a(n) exp(−it log n). **c(m)**: coefficients of D². **U, V**: second and fourth means (problem 5). |
| 93 | **B**: a polynomial on addresses 1, …, **M**; **b(j)**: its scores. **S**: sum of squared magnitudes. **h** = k − j: distance in places. **H_j**: sum of reciprocals through j. **V**: observed mean on 0 to **T**. |
| 94 | **σ**: real exponent. **q** = p^(−2σ). **J**: largest exponent kept. **r**: number of primes kept. **L**: an initial shelf. **ζ(u)**: sum of n^(−u). |
| 95 | **τ(n)**: number of divisors. **S**: local squared bill, 1 + 4q + 9q² + …. **r_N(n)** as in 91. |
| 96 | **s** = σ + it. **a**: a list of squared length one, and later a small distance to the line σ = 1/2. **k_s**: the testing row. **D_a(s)**: the reading. **u, v**: two real positions. **c**: ratio of two distances. **B**: a bound. |
| 97 | **q**: the moving tip, a complex number of magnitude one (not p^(−2σ)). **θ**: its angle. **a(n)**: scores at 1, 2, 3, 6. **V**: limiting fourth mean. **W**: mean with the reference lamp (problem 5). **L**: a lattice of area one; **u, v**: its generators; **J**: a quarter turn. **Θ(t)**: its Gaussian sum. |
