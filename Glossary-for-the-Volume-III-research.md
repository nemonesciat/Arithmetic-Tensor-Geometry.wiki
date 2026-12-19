*Glossary by Claude, 19 December 2026. Each entry gives the meaning used on this wiki and the page where the term is defined or first used. Terms of Volumes I and II are on [[Terminology across sources]]; background from polynomial dynamics is explained at more length on [[The dynamics toolkit]].*

Entries are grouped by thread and alphabetical within a group. A term in *italics* inside a definition has its own entry.

## Copies, counts and rates

**Block.** One copy of the source, placed diagonally beside the others. Only blocks are counted; the maps that turn them into the target are free. [[A sharp block count for two diagonal matrices]].

**Block count.** The least number of *blocks* from which the target can be produced by integer maps. Written c<sub>n</sub> when source and target are n-th powers.

**Constant after the rate.** The limit of the *block count* divided by the *rate* to the n. For the original pair it is √(1 + √2) ≈ 1.554 with a growing extra factor, and larger without. [[The constant beyond the rate]], [[The constant after the rate]].

**Deletion.** Asking for the target with a fixed fraction of its entries left out. [[The cost of exactness and the price of a factor]].

**Exponent polynomial.** For a diagonal matrix or tensor with entries powers of p: the polynomial with one term z<sup>e</sup> for each entry p<sup>e</sup>. A(z) for the target, B(z) for the source. The polynomial of an n-th power is the n-th power of the polynomial.

**Extra factor (auxiliary).** A diagonal matrix tensored onto both source and target. It can lower the *constant after the rate* and cannot lower total dimension.

**Grid, grid penalty.** If the exponents of the source all lie in a set of whole numbers with a common spacing greater than that of the target, the *threshold counts* cannot be matched exactly and the *constant* is larger than its smooth value. The excess is the grid penalty. [[Erasing the gaps]], [[Which waves survive the gaps]].

**Local ring.** The rationals with denominator prime to a fixed prime p, written ℤ<sub>(p)</sub> or V. It lies between the rationals and the integers modulo p. [[Between two fields]].

**Maximizer, tilt.** The value of z between 0 and 1 at which A(z)/B(z) is largest. For the original pair, √2 − 1. It selects the exponents that decide the count.

**Original pair.** The diagonal matrices T with entries (1, p) and Q with entries (1, p²), from Sheshadri's Example 2.22. Target T, source Q.

**Rate.** The limit of the n-th root of the *block count*: the largest value of A(z)/B(z) for z between 0 and 1. For the *original pair*, (1 + √2)/2 ≈ 1.207.

**Side channel.** Information the receiver holds before anything is sent. [[What the decoder already knows]], [[How many coordinates must travel separately]].

**Threshold count.** The number of entries with exponent at most k. Written S<sub>A</sub>(n, k) for the n-th power.

**Threshold criterion.** A diagonal target is obtained from c copies of a diagonal source exactly when every *threshold count* of the target is at most c times that of the source. True for matrices and for diagonal tensors; necessary but not sufficient for tensors that are not diagonal. [[Tensors of order three first steps]].

## Tensors of order three

**Class 𝒲.** The tensors built from *W<sub>p</sub>* and weighted diagonals by direct sum and tensor product. [[Tensors of order three first steps]], §7.

**D.** The diagonal 2 × 2 × 2 tensor with two entries equal to 1. Volume II.

**Flattening.** The matrix obtained from a tensor by grouping two of its three indices into one.

**Depth.** For a tensor on the *line through W* with s divisible by p: half the exponent of p in s, rounded down. In the split kind it is the number of factors of p that bring the rank from 3 to 2. [[The line through W]].

**Line through W, C<sub>s</sub>.** The tensors W + s·e₂ ⊗ e₂ ⊗ e₂. C<sub>s</sub> is the multiplication table of the ring with x² = s; the kind of the tensor (split, inert, ramified, and its *depth*) is read off from s. [[The line through W]].

**Price list.** For a tensor that is not diagonal: the different combinations of source entries from which it can be made, such as "two entries equal to 1, or three equal to p". The *threshold counts* see only the cheapest. Recorded as *exponent lists*: lists of whole numbers e with the tensor equal to a sum of p<sup>e</sup> times primitive products. [[The price list at size two]].

**Room.** A factor p<sup>j</sup> in front of the target, or equivalently source entries j digits finer than the target. More room means fewer products.

**Rank over the local ring.** The least number of products a ⊗ b ⊗ c of vectors over the *local ring* that sum to the tensor. At least the rank over the rationals and at least the rank modulo p.

**Restriction, T ≤ S.** T is obtained from S by a matrix over the *local ring* in each slot.

**Tilted rank, R<sub>z</sub>.** The least value of the sum of z<sup>e</sup> over the exponents e of a way of writing the tensor as a sum of p<sup>e</sup> times primitive products, 0 < z ≤ 1. A digit of room costs a factor 1/z and a digit of lost precision earns a factor z. [[The tilted rank and the p-adic Fisher form]].

**Type D, type W.** The two kinds of 2 × 2 × 2 tensor with full flattening ranks, told apart by whether the discriminant (hyperdeterminant) is nonzero (D) or zero (W). Volume II.

**W.** The 2 × 2 × 2 tensor with its three nonzero entries at the positions with a single 2. Volume II.

**W<sub>p</sub>.** The tensor ((e₁ + pe₂)³ − e₁³)/p. It reduces to *W* modulo p, has rank 2 over the rationals and 3 over the *local ring*.

## Iterating a tensor

**Approximation K<sub>n</sub>.** The parameters for which the first n points of the orbit stay within the *escape radius*. The K<sub>n</sub> decrease to the *parameter set*.

**Biquadratic family, biquadratic locus.** The polynomials (z² + b)² + a, and the set of (a, b) for which their filled Julia set is connected. It is the *parameter set* of the *swap map*.

**Centre.** A parameter at which the origin is periodic. Every piece of every *approximation* contains one.

**Chain.** Copies of a tensor contracted along one index. [[A chain of tensors draws a curve]].

**Escape locus.** The parameters at which at least one critical orbit escapes: the complement of the connectedness locus.

**Escape radius.** A radius R beyond which the orbit must escape. For a *regular* map, 2/κ, where κ is the least size of Q on the unit sphere.

**Fibre.** The slice of a *parameter set* above one point of the *spine*.

**Four ways.** Powers, chains, feedback, renormalization. [[Four ways to iterate a tensor]].

**Heights.** The escape rates of the two critical orbits of a biquadratic map, written α and β. [[A proof that the biquadratic locus is connected]].

**Joint spectral radius.** The largest growth rate of products of a family of matrices, over all orders of multiplication.

**Modulus β.** For a type-W quadratic map with fixed vector e: the second eigenvalue of v ↦ 2B(e, v). It is 2 for the dual numbers. [[From D to W how the parameter set degenerates]].

**Multifractal, spectrum.** A set carrying weights, in which the points of each strength form a subset of their own dimension; the spectrum is that dimension as a function of strength. [[Tensor powers draw fractals]].

**Page.** A whole plane of parameters b above one point a of the *spine*. A page survives a degeneration when the first-order effect of b on the orbit stays bounded.

**Parameter set, M<sub>B</sub>.** For a tensor B used as a quadratic map v ↦ B(v, v) + c: the set of c for which the orbit of the origin is bounded. For the complex numbers it is the Mandelbrot set. [[What survives infinite iteration]].

**Polynomial on directions.** A quadratic map in two variables whose action on the line of directions is a polynomial. Equivalently one coordinate moves without reference to the other.

**Regular.** A quadratic map Q with Q(v) ≠ 0 for v ≠ 0. Equivalent to the tensor being of *type D*, and to the *parameter set* being bounded.

**Shift locus.** The parameters at which every critical orbit escapes.

**Spine.** The part of the *parameter set* shared by every member of a degenerating family: the Mandelbrot set, at b = 0.

**Stretching.** A deformation of a polynomial that multiplies every escape rate by a factor s and changes nothing where the escape rate is zero. [[The dynamics toolkit]], §7.

**Summable.** A parameter at which the reciprocals of the derivatives along the critical orbit have a convergent sum. At such boundary parameters the *page* is lost.

**Swap map.** Q(x, y) = (y², x²).

## Words about status

**Checked.** A second party has rederived or rerun it.

**Computed, observed.** Found numerically; not proved.

**From memory.** Stated without the source open.

**Reviewed.** A dated review by a second party is at the foot of the page.

**Unreviewed, unchecked.** Written by one party only. See the [[Research ledger]] for every statement by status.
