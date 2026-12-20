*Reference page, compiled by Claude on 19 December 2026. It lists the theorems from outside the project that the Volume III research relies on: what each says, where it comes from, where we use it, and how well we have checked that the statement we use is the statement in the source.*

**Why this page exists.** A proof on this wiki is only as good as the outside results it quotes. Several were quoted from memory. This page makes that visible, so that a reader with the literature to hand can settle them. The theorems used by the book's two volumes are on [[Classical names]] and [[Research ledger]]; the theorems of the 2026 manuscripts are on [[The adelic comparison theorem]] and [[Verification register]].

**The last column.** *Read* means the statement was read in the source during this project. *Abstract* means only the abstract was read. *Memory* means it was written down from memory and not checked. *Elementary* means the proof is a few lines and is on the citing page or could be.

## Tensors and algebra

| Theorem | What it says, as we use it | Source | Used on | Checked |
|---|---|---|---|---|
| Smith normal form | A matrix over a principal ideal domain is equivalent to a diagonal one with each entry dividing the next; the entries are unique up to units | classical | every page on prices | Elementary |
| Generators of a subquotient | A submodule or quotient of a module over a principal ideal ring needs no more generators than the module | classical | [[Tensors of order three first steps]] (the flattening bound) | Elementary |
| Hall's marriage theorem | A matching saturating one side exists exactly when every subset has enough neighbours | classical | [[Tensors of order three first steps]], [[Between two fields]] | Memory |
| Uniqueness of a two-term decomposition | A tensor of rank two using two dimensions in each slot has exactly one decomposition into two products; likewise a diagonal tensor | Kruskal's theorem covers it | [[The line through W]], [[The price list at size two]], [[The tilted rank of the square]] | Memory |
| Alder–Strassen bound | A bilinear algorithm for multiplication in an algebra of dimension N with t maximal two-sided ideals needs at least 2N − t multiplications | Alder and Strassen, 1981 | [[The line through W]] (for one exact value only; the local case 2N − 1 is proved on the page) | Memory. On [[Sources wanted]] |
| Lagrange interpolation over a ring | Interpolation at nodes whose differences are units has integral coefficients | classical | [[The line through W]] | Elementary |
| Strassen's duality theorem | One tensor is asymptotically below another exactly when every point of the asymptotic spectrum says so | Strassen 1988; stated as Theorem 3.22 of Wigderson and Zuiddam | [[Spectral points in ten minutes]], Volume II | Read |
| Border rank over a truncated polynomial ring | The border rank of exponent H is the rank of x<sup>H−1</sup>·T over F[x]/(x<sup>H</sup>) | Yang, arXiv 2411.14676, §4.1 | [[What a digit of room is worth]] (as precedent, not as a premise) | Read |

## Probability and analysis

| Theorem | What it says, as we use it | Source | Used on | Checked |
|---|---|---|---|---|
| Sharp large deviations for lattice sums | The probability that a sum of n lattice variables exceeds a level decays like an explicit constant over √n times an exponential | Blackwell and Hodges 1959; Bahadur and Ranga Rao 1960 | [[What the rate forgets]], [[The constant beyond the rate]] | Memory for the original papers; a lecture-note statement was read. On [[Sources wanted]] |
| Lattice local limit theorem | The point probabilities of a normalised lattice sum converge uniformly to the normal density | classical; Hough's lecture notes | [[The constant after the rate]] | Read (lecture notes) |
| Fekete's lemma | A subadditive sequence divided by n converges to its infimum | classical | [[What a growth exponent misses]] | Elementary |
| Central limit theorem for triangular arrays | Sums of uniformly bounded independent variables with variance growing linearly are asymptotically normal | Lindeberg | [[Fisher information at the threshold]] | Memory |
| Mean value theorem for Dirichlet polynomials | The mean square over an interval of length T of a polynomial of length N is (T + O(N)) times the sum of squares of the coefficients | Montgomery and Vaughan | [[A fourth moment is a count]], Volume II | Read (survey and lecture notes) |

## Dynamics

| Theorem | What it says, as we use it | Source | Used on | Checked |
|---|---|---|---|---|
| Böttcher coordinate in families | For a monic polynomial the coordinate conjugating it to a power near infinity extends to the region above the highest critical level and is holomorphic in the polynomial and the point together | Branner and Hubbard; stated in DeMarco and Pilgrim, §2.3 | [[Two escape rates and one torus]] | Read (DeMarco and Pilgrim) |
| Continuity of the escape rate | The Green function is continuous in the point and the coefficients together | classical | both connectedness proofs | Memory |
| Ahlfors–Bers | The normalised solution of the Beltrami equation depends holomorphically on a holomorphic parameter | Ahlfors and Bers 1960 | [[A proof that the biquadratic locus is connected]] | Memory |
| Stretching is discontinuous on moduli space, continuous modulo basins | As stated | DeMarco and Pilgrim, citing Nakane, Tan Lei, Komori and Nakane | [[Is the biquadratic locus connected]] | Read |
| Degree of a proper holomorphic map | A proper holomorphic map between domains of the same dimension has finite fibres and a constant degree; each preimage counts positively | classical | [[Two escape rates and one torus]] | Elementary |
| Alexander duality | For a compact subset of a sphere, in Čech cohomology | classical | [[Is the biquadratic locus connected]] | Memory |
| Density of the interior of the Mandelbrot set | The interior is dense in the set | classical | [[From D to W how the parameter set degenerates]] | Memory |
| Levin's transversality | At a summable critical point the ratio of the parameter derivative to the dynamical derivative has a non-zero limit | Levin, arXiv 1111.6270 | [[From D to W how the parameter set degenerates]] | Abstract |
| No wandering domains, tame case | A rational function over a finite extension of ℚ<sub>p</sub> without wild recurrent Julia critical points has no wandering Fatou components | Benedetto; summarised as Theorem 17.4 of Benedetto et al., arXiv 1806.04980 | [[Two variables at odd primes]] (as context; the proof there does not use it) | Not checked by Claude |

## Arithmetic, logic and transcendence

| Theorem | What it says, as we use it | Source | Used on | Checked |
|---|---|---|---|---|
| Nullstellensatz with denominators | For a regular homogeneous map, a power of each coordinate lies in the ideal of the components, with a bounded power of p as denominator | classical | [[From tree coefficients to orbits]], [[Several primes in one tensor]] | Elementary |
| Gauss valuation | Least coefficient valuation is a valuation on the rational function field, with residue field the rational functions over the residue field | classical | [[From tree coefficients to orbits]], [[Two variables at odd primes]], [[A uniform gap at moving prices]] | Elementary |
| Liouville's theorem | A real number approximable by rationals to every order is transcendental | Liouville 1844; in Lean's library | [[Transcendental coefficient growth]] | Machine-checked: the Lean file compiles against it |
| Valuations of a definable set are Presburger | For a definable subset of (K<sup>×</sup>)<sup>m</sup> in a p-minimal field, the set of valuation vectors is definable in Presburger arithmetic | Cluckers, arXiv math/0206197, Theorem 6 | [[The price just before one]] | Read |
| Real quantifier elimination | The image of a semialgebraic set under a polynomial map is semialgebraic; its endpoints are algebraic | Tarski and Seidenberg | [[The price just before one]] | Memory |
| Dickson's lemma | Every infinite set of vectors of natural numbers contains a comparable pair | classical | [[Why the cheapest digits stop]], [[The price just before one]] | Elementary |
| Classification of base-point-free nets of conics | Four types by discriminant: elliptic, nodal, conic and line, triangle; the Jacobian is a triangle for the last two | Belmans, Presotto and Van den Bergh, arXiv 1811.08810, §4.2, Table 1 and Examples 55, 61; complete classification attributed there to another paper, not seen | [[When the critical cubic is three lines]] (as a comparison; the page proves its own classification) | Read |
| Jacobian of a binary quartic | The genus-one curve y² = quartic has Jacobian Y² = X³ − 27IX − 27J | Fisher, On binary quartics and the Cassels–Tate pairing, §2 | [[One smooth cubic for all the starts]] | Not checked by Claude; the resulting j agrees with the standard formula for that Weierstrass model |
| Mahler's classification and its invariance | Transcendental numbers fall into classes S, T, U; algebraically dependent ones lie in the same class; Liouville numbers are U-numbers | Mahler 1932; Bugeaud's book, Chapter 3 | [[Where the tensor limits sit in Mahlers classification]] | Memory |
| Transcendence measures for e, π, logarithms | For polynomials of bounded degree the value at the number is at least a fixed negative power of the height | Cijsouw 1974, Theorems 1 and 2 | [[Which constants can join the tensor limits]] | Not checked by Claude |
| Composition of cubes | The three forms of a cube share a discriminant; integral cubes correspond to balanced triples of ideals | Bhargava's thesis, §2.1 | [[Cost at a single prime]], [[The cost of a cube at an inert prime]] | Read |
| Generic orbits of cubes over a local field | For a quadratic field extension there are four generic orbits under the Levi group | Gan and Savin, arXiv 1306.0133, Proposition 12.1 | [[Cost at a single prime]] | Read |
| Count of integer matrices of given determinant | The number of 2 × 2 matrices with entries up to N and determinant h, with an explicit main term | Chapman and Mudgal, arXiv 2509.20259; determinant zero due to Ayyad, Cochrane and Zheng | Volume II, Chapter 91 | Read |

| Non-Archimedean spectral radius | For a square matrix over a p-adic field, the least entry valuation of the n-th power grows like n times the least valuation of an eigenvalue; that valuation is the first slope of the Newton polygon of the characteristic polynomial | classical; any text on p-adic analysis | [[The state needed for repeated contraction]] (which sharpens it to a bounded periodic correction) | Memory |
| Gauss's lemma on content | The content of a product of polynomials is the product of the contents; over a discrete valuation ring, valuations of contents add | classical | [[Recovering products from one growth rate]], [[Four transcendental factors and a rational contraction]], and every "nonzero reductions multiply to a nonzero polynomial" step | Elementary |
| Myhill–Nerode theorem and the syntactic congruence | Two inputs are equivalent when no surrounding context separates them; the classes form the minimal exact state | classical automata theory | [[A proposal for arithmetic tensor dynamics]], [[The cost of remembering a wiring]] | Memory |
| Hilbert basis theorem, used as the "Hilbert method" | An ascending chain of polynomial ideals stabilises, so equality of two polynomially defined sequences at all heights is decidable | Hilbert; Bojańczyk, The Hilbert Method for Transducer Equivalence | [[Which questions detect input order]] (Paper IV, Proposition 4) | Basis theorem from memory; the survey not read by Claude |
| Weak approximation | Rational numbers can be chosen close to prescribed targets at finitely many places at once, here the real place and one prime | classical | [[Removing forbidden configurations]] (Paper IV, §§3–6) | Elementary; the explicit formula in the paper checked by hand |
| Kronecker substitution | A product of multivariate polynomials can be read from a product of univariate ones when exponents are spaced so that no two wanted terms collide | Kronecker | [[Encoding tensor operations in one number]] | Elementary; the worked example checked |
| Convergence of powers of a stochastic matrix | Powers of a finite stochastic matrix converge along residue classes of a period to rational limits | Perron–Frobenius theory | [[Which questions preserve transcendence]] (Theorem F) | Memory |

| Product of minimal codes | The Kronecker product of two minimal linear codes over a finite field is minimal | Cohen, Mesnager and Patey, IMACC 2013, Proposition 5; restated as Proposition 1.2 of Bartoli, Bonini and Güneş | [[Paper V Pure tensor probes and the cost of a reference]] (the field case of its first theorem) | Statement read in Bartoli et al.; the original not seen |
| Minimality criterion over Galois rings | A code is minimal exactly when, for every nonzero vector, the columns it annihilates generate its whole orthogonal module | Chatterjee, Mesnager, Mishra, Maji and Hansda, arXiv 2603.26614, Proposition 14 | Paper V, as the nearest general criterion | Statement read |

## What a reader could settle in an afternoon

Every row marked *Memory* or *Not checked*. The three that matter most, because a claimed theorem rests on them alone: the Alder–Strassen bound (one exact value on [[The line through W]]), the sharp large-deviation constant ([[What the rate forgets]]), and Cijsouw's transcendence measure ([[Which constants can join the tensor limits]]).
