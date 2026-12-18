# Classical names for the book's vocabulary

*Volume II, chapters 24–97, reader draft 0.97a. Written 17 December 2026; the tables for chapters 58–75 were added the same day and those for chapters 76–97 on 18 December.*

*Checked against Volume II reader draft 0.99 (17 December 2026) on 18 December 2026.*

The book builds its mathematics from lamps, switches, wires, chairs, rooms and visitors, and mostly avoids the standard names. That works while reading it. It stops working the moment a student opens one of the papers the chapter notes cite, because none of those words appear there. This page gives, for each of the book's terms, the name a textbook or paper would use, so that a chapter can be followed by further reading.

**How this page was made.** By hand, from a full reading. The right-hand column is the standard term **as I know it**; where the book's own notes give the name, the row says "book's notes". The book does not endorse these equivalences except where marked, and a few are close matches, not exact ones; those are marked "roughly". Corrections are welcome.

See also [[Terminology across sources]], which compares the book with the 2026 manuscripts and their expositions. This page compares the book with the older, classical literature.

## Tensors and their parts

| The book says | The literature says | Notes |
|---|---|---|
| lamp | entry (coefficient) of a tensor | |
| score | the value of that entry | |
| address, e.g. 121 | multi-index | the book uses digits 1 and 2 where papers often use 0 and 1 |
| switch, slot | tensor factor; mode; leg | chapter 31 notes that the manuscripts say *leg* |
| setting, digit | value of one index | |
| board | a matrix: a slice or a flattening of the tensor | |
| slice | slice | same word |
| lay out as a square (ch. 37) | flattening; matricization | |
| cut rank | flattening rank; rank across a bipartition | |
| pure term | rank-one tensor; simple tensor; product state | |
| recipe | tensor decomposition; a bilinear algorithm | |
| products, payments | bilinear multiplications; the count is the tensor rank | book's notes, ch. 52 |
| grouped product X * Y | Kronecker product of tensors (tensor product with factors regrouped) | |
| shared label with d settings | unit tensor of size d; diagonal tensor; generalized GHZ state | the manuscripts say *shared index* |
| D (two opposite lamps) | the GHZ state on three qubits | name from quantum information |
| W (three neighbours) | the W state | same name; reference 36 uses it in its title |
| restriction, X ≤ Y | restriction (Strassen's preorder) | |
| degenerates to | degeneration; lies in the orbit closure | |
| limit rank | border rank | book's notes, ch. 56 |
| spectral point; asymptotic spectrum | same | Strassen's terms, defined in ch. 31 |

## Integer matrices and lifting (chapters 24–26, 57)

| The book says | The literature says | Notes |
|---|---|---|
| area board C₂(A) | second compound matrix; the exterior square Λ²A | book's notes, ch. 24 |
| shadows of a parallelogram | Plücker coordinates of a 2-plane | |
| reversible integer change | unimodular matrix; element of GL(n, **Z**) | |
| steps d(1), d(2), … | invariant factors (some texts: elementary divisors) | book says *invariant factors* once |
| the record Δ(k) | determinantal divisors | same word |
| the diagonal answer | Smith normal form | same name |
| a path of residues | a p-adic integer | book's ch. 3 |
| child, lift, the next digit | Hensel lifting | book's notes |
| derivative with no limit | formal derivative | same word |
| finite branching argument | König's lemma | book names it |
| move (ch. 27) | a column of the Jacobian of the decomposition map; a tangent vector to the variety of rank-seven tensors | |
| freedom of description | the fibre of the decomposition map through a given recipe; gauge freedom | the book uses *gauge* in a workshop |
| a room | a residue ring **Z**/m, usually a finite field **Z**/p | |
| return ticket | reconstruction by the Chinese remainder theorem | book names the theorem |

## Groups and orbits (chapters 29–30)

| The book says | The literature says | Notes |
|---|---|---|
| allowed moves | a group action | defined in ch. 29 |
| what the observer misses | the stabilizer | defined in ch. 29 |
| group size = orbit × stabilizer | the orbit–stabilizer theorem | same name |
| set of orbits | quotient set | same name |
| changing the three bases of a recipe | the action of GL₂ × GL₂ × GL₂ on decompositions of the matrix multiplication tensor | see references 34 and 35 |
| same change on the way in and out | conjugation; similarity | same words |
| one-way journey | degeneration that is not an equivalence | |
| interpolation dial | border rank to rank conversion by polynomial interpolation (Bini's argument) | roughly |

## Invariants, balance and capacity (chapters 32–41)

| The book says | The literature says | Notes |
|---|---|---|
| determinant-one moves in every slot | the action of SL₂ × SL₂ × SL₂ (in general a product of special linear groups) | book says SL(2, **R**) |
| turn | rotation; element of SO(2) (unitary in the complex case) | |
| squeeze | a diagonal element of SL₂; a point of the maximal torus | |
| can disappear | is unstable; lies in the null cone | same words in ch. 32 |
| survives | is semistable | the book never says *semistable* |
| a shortest board that is reached | polystable point (closed orbit) | roughly; matches ch. 39's "attained minimum" |
| capacity | capacity (Gurvits; Bürgisser, Garg, Oliveira, Walter, Wigderson) | same word; the book uses real matrices and squared length |
| Cayley's polynomial Δ | Cayley's hyperdeterminant of a 2 × 2 × 2 tensor | same name |
| mixture xU + yV | matrix pencil | the book says *pencil* from ch. 51 |
| normal board and P (ch. 36) | the hyperdeterminant of format 2 × 2 × 3 | roughly: P has the right degree, six, and the right invariance; the book does not make the identification |
| pair sum H (ch. 37) | the degree-two invariant of four qubits | reference 43 |
| Gram table of the slices | one-body marginals (reduced density matrices); the moment map | |
| balanced | critical point of the norm; minimal vector; locally maximally mixed | Kempf–Ness theorem; reference 42 |
| the balance criterion (ch. 33) | Kempf–Ness theorem, real case | book's notes |
| gap g | the norm of one component of the moment map | roughly |
| one switch at a time | alternating minimization; tensor scaling (the tensor analogue of Sinkhorn's algorithm) | book's notes, ch. 34 |
| velocity matrix of trace zero | element of the Lie algebra sl₂ | ch. 34 interlude names the Lie algebra |
| integer certificate | a lower bound on capacity from a nonvanishing integral invariant | |
| the null cone theorem (ch. 41) | Hilbert's characterization of the null cone as the common zeros of invariants of positive degree | the book proves a real version |
| take apart a move | singular value decomposition; the KAK (Cartan) decomposition | book names SVD |
| averaging over turns | the Reynolds operator; integration against Haar measure | book names Haar measure |
| turn a phase into a stretch | Weyl's unitarian trick; Zariski density of the compact form | |

## Supports and speeds (chapters 39–40)

| The book says | The literature says | Notes |
|---|---|---|
| weight vector of an address | weight of a monomial under the torus | |
| the hull K | weight polytope; Newton polytope of the support | |
| origin outside / on the boundary / inside | unstable / semistable not polystable / polystable, for the torus | |
| the diagonal criterion | Hilbert–Mumford criterion for a torus | |
| real Hilbert–Mumford criterion | Hilbert–Mumford criterion (Birkes, for real groups) | book names it |
| a single straight squeeze | one-parameter subgroup | same word in ch. 40 |
| best direction; the pin | Kempf's optimal (most destabilizing) one-parameter subgroup | reference 45 |
| decay rate | the Hilbert–Mumford numerical function, normalized by the length of the subgroup | roughly |
| nearest-point argument | separating hyperplane theorem | |
| fewest occupied corners | Carathéodory's theorem | book's notes |

## Wires and counting (chapters 38, 42–45)

| The book says | The literature says | Notes |
|---|---|---|
| wire with weight [i, j] | contraction with the antisymmetric tensor ε; a bracket | |
| closed drawing | a complete contraction; an invariant in the symbolic method; a tensor network with no open legs | |
| copies, chairs | the degree of the invariant | |
| C = B − A | the Plücker (Grassmann) relation among brackets | book points to ch. 6 |
| pairings without crossings | noncrossing perfect matchings; the Temperley–Lieb or web basis | reference 47 |
| 1, 2, 5, 14 | Catalan numbers | book's notes |
| every row invariant is a sum of wire products | first fundamental theorem of invariant theory for SL₂, multilinear case | book's notes, ch. 42 |
| the bills; erase a mark, add a mark | lowering and raising operators of sl₂; highest-weight vectors | the identity DU − UD = (n − 2k) is the sl₂ commutation relation |
| the first time we go into debt | the reflection principle for ballot sequences | |
| give the copies different names | polarization | same word |
| balanced list of copies | an invariant monomial for the torus | reference 44 |
| the finite drawer | finite generation up to radical; Hilbert's basis theorem | reference 48 |
| leader; corner; tip | leading monomial; monomial ideal; its generator | |
| no infinite list of tips | Dickson's lemma | reference 48 |
| ranking by degree, then by first score | graded lexicographic order | |
| reduce on scratch paper | polynomial division by a Gröbner-style reduction | roughly |
| loose ends; joining pieces | partial contraction; the Cauchy–Schwarz bound on a tensor network | |
| content; primitive | content of a polynomial; primitive polynomial (Gauss) | same words |
| silent instrument | a polynomial that is nonzero but vanishes at every point of a finite field | |

## Prices, rulers and norms (chapters 31, 46–49)

| The book says | The literature says | Notes |
|---|---|---|
| site | point of the plane where a tensor factor is placed | the manuscripts say *point* |
| wire (ch. 46) | a shared index priced by distance | not the wire of ch. 38; chapter 45 ends by pointing this out |
| half the perimeter of the hull; Δ(S); W(S) | mean width (up to normalization) | by Cauchy's formula for convex bodies in the plane |
| soft maximum | log-sum-exp | |
| ordinary inspector; grid inspector | the archimedean place; a p-adic place | |
| one account for all places | the product formula | book's ch. 4 and 21 |
| ruler; meter | norm | the book says *norm* from ch. 48 |
| octagonal ruler | a polyhedral norm whose unit ball is a regular octagon | |
| mixer | the 2 × 2 Hadamard matrix; a butterfly | |
| three rounds on eight lamps | the Walsh–Hadamard transform of length 8 | |
| two mirrors make a turn | a product of two reflections is a rotation | |
| a denominator that will not go away | a rotation by an angle whose cosine is −3/4 has infinite order (2-adic valuation argument) | |
| pin; foot | nearest point; orthogonal projection | |
| the visitor's test (ch. 49) | Birkhoff–James orthogonality agreeing with Euclidean orthogonality | roughly |

## Fields, wheels and transforms (chapters 50–57)

| The book says | The literature says | Notes |
|---|---|---|
| a square that folds | isotropic vector of the form x² + y² | book uses *isotropic* |
| primes that let the square fold | primes p ≡ 1 mod 4, where −1 is a square | |
| pairing the factors two ways | Wilson's theorem | book's notes |
| sums of two squares; the two-miss criterion | representation by x² + y²; the identity behind Gaussian integers | |
| multiplying pairs with i² = −1 | multiplication in **Z**[i], or in **F**_p[i] | |
| two listening points | evaluation at the two roots; diagonalizing the algebra | when the roots exist the algebra splits as a product of two fields |
| directions, including the vertical one | points of the projective line | book names it |
| window | an affine chart | |
| a nonzero square or not | the quadratic character; the discriminant modulo squares | |
| wheel | the group algebra of **Z**/n; polynomials modulo zⁿ − 1 | |
| multiplying two wheels | cyclic convolution | book names it |
| visitor | a character of **Z**/n; evaluation at an nth root of unity | |
| reports | discrete Fourier coefficients | |
| a price whose first return is at eight | primitive eighth root of unity | same name |
| calling one address by name | Fourier inversion; orthogonality of characters | |
| seat the even lamps together; meetings | the radix-2 Cooley–Tukey split; butterflies | |
| the whole procedure | number-theoretic transform | book names it |
| frequency pairs k and −k | Parseval's identity over a finite field | |
| two rooms and a promise | multi-modular arithmetic with an a priori bound | |
| marks | arithmetic operation count | |
| a lamp for a slope; the marker e | dual numbers; the ring k[e]/(e²) | book names them |
| two roots meet | a degeneration of the split algebra k × k to the dual numbers | this is the W state as a limit of GHZ states |
| contact with the surface | tangency to the determinantal hypersurface; the zero matrix is its singular point | |
| paying with a digit | working to higher p-adic precision before dividing | |
| the small classification (ch. 57) | the rank of a quadratic algebra over **Z**/p^k is decided by reduction modulo p | roughly |

## Measurement by evaluation (chapters 58–66)

| The book says | The literature says | Notes |
|---|---|---|
| visitor; address | evaluation point; node | |
| evaluation board | Vandermonde matrix | book's notes, ch. 59 |
| new lamps that hide from earlier visitors | Newton basis; divided differences | book's notes |
| the polynomial L_t; weights w(t) | Lagrange basis polynomial; barycentric weights | book names Lagrange interpolation |
| the gap product squared | discriminant | same word |
| sums of powers from coefficients | Newton's identities | book's notes |
| sum of squared minors | Cauchy–Binet formula, Gram case | book's notes |
| best seats for volume | Fekete points (on an interval: zeros of (1 − x²)P′) | book's notes, ch. 61 |
| the pushes on a visitor | electrostatic equilibrium (Stieltjes) | |
| the wave no visitor can catch | Chebyshev polynomial; Chebyshev extreme points | book's notes, ch. 62 |
| worst error with blunt pencils | the norm of a row of the inverse; a Lebesgue-type constant for one coefficient | roughly |
| one shared allowance | least squares; the minimum-norm estimator | book's notes |
| consecutive integers win at every prime | the superfactorial divides every integer Vandermonde determinant; a p-ordering in Bhargava's sense | the second is my gloss |
| floors; meetings in a box | Legendre's formula for the valuation of a factorial | book's notes |
| the divided lamp that counts subsets | binomial coefficient polynomials; integer-valued polynomials | |
| local coefficients D_k | Hasse derivatives | book's notes, ch. 64 |
| visitors that meet; a queue with repeats | Hermite interpolation; confluent Vandermonde matrix | book's notes |
| two combs | tensor-product interpolation; Kronecker product of Vandermonde matrices | book's notes |
| pins that silence a message | a non-unisolvent set of nodes | |
| a relation among reports | a parity check; a syzygy of the evaluation map | |

## Heights, complements and local costs (chapters 67–75)

| The book says | The literature says | Notes |
|---|---|---|
| height E of a space | height of a rational subspace (Schmidt); covolume of its integer lattice; norm of the primitive Plücker vector | cited in the research note, issue 23 |
| index δ | index of a lattice in its saturation; gcd of maximal minors; product of invariant factors | |
| saturation | saturation (primitive closure) of a sublattice | same word |
| surviving volume V | product of the nonzero singular values; norm of the top exterior power | |
| the stretches | singular values | book says so |
| relative entropy K | Kullback–Leibler divergence | book's notes |
| matching cost H | Shannon entropy | book's notes |
| drawers | the chain rule for relative entropy; an information projection | book's notes |
| trade an occupied space for its missing space | castling transform (Sato–Kimura) | book's notes, ch. 69 |
| the partner move | the contragredient (inverse transpose) action; Hodge star duality on Plücker coordinates | |
| every receipt agrees | equal flattening spectra and equal one-body data; a pair not separated by local unitary or cut invariants of that kind | roughly |
| the collectors | successive saturation; passing to a primitive form | |
| cost at a prime | a p-adic analogue of capacity; minimal sup-norm on an orbit of SL over the p-adic numbers | the book's own definition |
| cannot rent half a digit | the value group of an unramified field is the integers | book says *unramified* |
| making a mark | passing to a ramified extension | book names the ramification index |
| changing the directions alone | passing to an unramified extension that splits the form | |
| represented values of the pencil | the set of values of a binary quadratic form; its class modulo norms | |
| white and ochre | forms f and p·f(x, y/p): same discriminant, different class of represented values | the Hilbert symbol separates them; my gloss |
| the conservation law | a product formula over all places; an adelic formulation | |
| a ticket with more than one address | the method of types; the asymptotic equipartition property | book's notes, ch. 75 |

## Compression (chapters 76–85)

| The book says | The literature says | Notes |
|---|---|---|
| drawer, address | coordinate, index | |
| share | squared amplitude; the probability x_i²/‖x‖² | |
| a shelf of k drawers | best k-term (k-sparse) approximation | |
| N(x, ε) | size of the smallest ε-support; a smoothed support size | roughly; the logarithm is a smooth entropy of order zero |
| layer | type class of a binary word; Hamming-weight class | |
| type of a word | type, or empirical distribution; the method of types | |
| charge of a letter | self-information, or surprisal, −log p | |
| the band; a typical word | the typical set | book's notes |
| Result 77.1 | Chebyshev's inequality | book says so |
| Result 78.1 | asymptotic equipartition; the fixed-length source coding theorem and its converse | book says so |
| switches of an address | bits of a fixed-length index | |
| overlap of two desks | Bhattacharyya coefficient | book says so |
| half the squared chord | squared Hellinger distance | book says so |
| guessing which desk sent it | binary hypothesis testing with equal priors; the Bayes error | |
| stretches of a board | singular values | |
| Result 81.1 | Eckart–Young theorem, Frobenius norm | book says so |
| rate across a cut | entropy of the squared singular values; for a unit vector, the entanglement entropy across that cut | roughly; the second name is my gloss |
| price of recovery | spectral condition number | book says so |
| a projection that leans | oblique projection | book says so |
| a board with integer inverse | unimodular matrix | same word |
| conditioning budget | growth rate of the logarithm of the condition number | no standard name that I know |
| the observers' separate spaces | multilinear (Tucker) ranks; truncated higher-order singular value decomposition | book says so |
| the tree of differences | an integer differencing transform on a binary heap; in spirit a lifting scheme | roughly |
| piles under shuffles | orbits of the symmetric group permuting the copies | |
| exchange rate between two tensors | asymptotic restriction rate; Strassen's asymptotic spectrum bounds it | book cites spectral points |

## Interference (chapters 86–97)

| The book says | The literature says | Notes |
|---|---|---|
| filing by the sum of the digits | polynomial multiplication; setting the two variables equal | book says so |
| a drawer | a fibre of the addition (or multiplication) map | |
| the bill | squared ℓ² norm | |
| sliding a strip | convolution | book says so |
| the strip bound | Young's convolution inequality, the case ℓ¹ ∗ ℓ² → ℓ² | book says so |
| prime dials | the Bohr lift: one variable on the unit circle for each prime | book says "finite Bohr lift" |
| the drawer sum on the integers | Dirichlet convolution | book says so |
| a shop; how many products share an address | a finite set A; its multiplicative energy | book says so |
| the room a product needs | the size of the product set A·A; the Cauchy–Schwarz bound ∣A·A∣ ≥ ∣A∣⁴/E(A) | |
| collision entropy | Rényi entropy of order two | book says so |
| first point of a ray | primitive, or visible, lattice point | |
| the count of integers prime to m | Euler's totient φ | |
| second mean, fourth mean | second and fourth moments (mean values) of a Dirichlet polynomial | |
| the listening bound of chapter 93 | a weak form of the mean value theorem for Dirichlet polynomials: the integral of ∣D(it)∣² over 0 to T lies between (T − cN)·‖a‖² and (T + cN)·‖a‖² for a polynomial of length N, with c an absolute constant. It follows from Hilbert's inequality in the form of Montgomery and Vaughan | checked 18 December 2026 against lecture notes citing Montgomery's *Ten lectures*, section 7.2, Theorem 1; the classical version has no logarithm |
| the opening chord | large values near t = 0; failure of uniformity in the length of the polynomial | |
| a strip at a prime | an Euler factor | |
| the number of divisors | the divisor function d(n) or τ(n) | |
| the divisor bill ζ(2σ)⁴/ζ(4σ) | Ramanujan's formula for the Dirichlet series of d(n)² | from memory |
| testing row | reproducing kernel of the Hilbert space of Dirichlet series with square-summable coefficients | book says so |
| reference lamp | a phase reference; interferometric (heterodyne) measurement | roughly |
| the mirror of a lattice | the dual lattice; the functional equation of its theta function, from Poisson summation | |
| the frame's two diagonals | the parallelogram law | book says so |
