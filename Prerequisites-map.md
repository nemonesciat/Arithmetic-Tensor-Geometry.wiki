# Prerequisites map

*Last checked: 17 December 2026, against reader drafts 0.55a (Volume I) and 0.23a (Volume II).*

> **Volume II chapters 24–57.** The script-derived tables below stop at chapter 23. The book's own prerequisites.md has not been updated ([issue 19](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/19)), so Part 1b below was written by hand from a full reading of draft 0.57. The book's prerequisites.md has since been extended (drafts 0.57a and 0.75a); prefer it where the two disagree. Rows for chapters 58–75 were added here after reading draft 0.75a.

The book already answers "where should I start?" in [prerequisites.md](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/prerequisites.md), by goal, and gives a skills curriculum in [CURRICULUM.md](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/CURRICULUM.md). This page adds two things those do not have: which chapters lean on which, and what a reader needs beyond the book to open the research papers.

## Part 1. Which chapters lean on which

**How this was made.** A script read every chapter, collected each reference of the form "page N" or "Chapter N", and resolved it to the chapter containing that page using the contents tables. The table lists, for each chapter, the earlier chapters it points back to most often (up to three, most frequent first). This is a count of explicit references, so it shows what the text itself tells the reader to look back at. It does not capture dependence that is never signposted, and nobody has checked it by hand.

### Volume I

| Chapter | Leans most on |
|---|---|
| 1 What does geometry preserve? | — |
| 2 Vectors and rotations | 1 |
| 3 Orthogonality and cancellation | 2 |
| 4 What does a shared index cost? | 3 |
| 5 Gram matrices and volume | 4, 1 |
| 6 The cost of many copies | 4 |
| 7 The mathematics of optimality | 6, 3 |
| 8 From equations to tensor powers | 3, then 2, 4, 5, 7 |
| 9 How close is too close? | 8 |
| 10 When one equation has infinitely many solutions | 9, 8 |
| 11 What can a table of points reveal? | 8, 10 |
| 12 How small can the weights be? | 11 |
| 13 Lattices and fundamental regions | — (a fresh start) |
| 14 Minkowski's convex body theorem | 13 |
| 15 The arithmetic of rotations | 14, 13, 1 |
| 16 Division on a square grid | 15 |
| 17 Counting sums of two squares | 16 |
| 18 Which arrows read whole numbers? | 13 |
| 19 How can a wave recognize a lattice? | 18 |
| 20 How much weight lies on each circle? | 17 |
| 21 How do the primes supply the terms? | 20, 17 |
| 22 How does a square grid separate? | 20, 17 |
| 23 Can waves reconstruct a list? | 19 |
| 24 From five lamps to continuous waves | 23, 19, 22 |
| 25 How much area lies under the Gaussian? | 22, 24 |
| 26 Can we recover the height from the area? | 25 and its interlude, 24 |
| 27 Can two meters drift apart? | 26 |
| 28 Products, tensor products and infinitesimal change | 27, 26 |
| 29 What forces the quadratic exponent? | 28, 27, 8 |
| 30 Building a rotating wave | 29, 25 |
| 31 The Gaussian hears its own shape | 30 |
| 32 A bell at every integer | 18, 31 |
| 33 Can a wave find a point? | 32 |
| 34 Poisson summation and the dual lattice | 33, 31 |
| 35 The theta transformation | 22, 34 |
| 36 Measuring all scales | 35 |
| 37 The scale mirror and the central lamp | 36, 35 |
| 38 One derivative in every direction | 37, 1 |
| 39 How far does agreement travel? | 38, 32 |
| 40–44 Continuation, functional equation, zeros | 36, 39, 40 |
| 45 Workshop; 46 Epilogue | draw on 31, 38, 39, 40 |

**Three things the table shows.** Chapter 4 is the root of the tensor thread: 5, 6, 7 and 8 all point back to it. Chapter 13 opens a second, independent thread (lattices) that the wave chapters 18 and 19 build on. Chapter 8 is the place the threads first meet, pointing back to five earlier chapters.

### Volume II

| Chapter | Leans most on |
|---|---|
| 1 How small can a large number be? | — (refers to Volume I) |
| 2 The triangle with a missing side | 1 |
| 3 Completing the rational numbers | 1, 2 |
| 4 The determinant at every scale | 3 |
| 5 The height of a direction | 4 |
| 6 The arithmetic of a plane | 5 |
| 7 Short arrows in a rational plane | 6 |
| 8 The height of what is missing | 7, 6 |
| 9 How many short solutions? | 7, 8 |
| 10 Can cancellation win? | 9, 7, 8 |
| 11 The cost of repetition | 10 |
| 12 The price of a prescribed pattern | 11 |
| 13 Exact and approximate reconstruction | 12, 4 |
| 14 The cost of error | 13, 5 |
| 15 Two ways to be wrong | 12, 13 |
| 16 Repeating an imperfect construction | 11, 12, 15 |
| 17 Why seven products are necessary | 11, 12, 15 |
| 18 What survives reduction? | 17, 13 |
| 19 When two products agree | 18, 17 |
| 20 The price of cancellation | 18, 13, 17 |
| 21 One account for all places | 20, 5 |
| 22 The same map twice | 17 |
| 23 Inside the determinant | 22, 17 |

Chapters 1–10 form one chain. Chapters 11, 12 and 17 are the hubs of the second half.


## Part 1b. Volume II chapters 24–97, by hand

Each row names what the chapter actually uses, not everything it mentions. "II.n" is Volume II chapter n.

| Thread | Chapters | Leans on | Can be read without |
|---|---|---|---|
| Minors, integer grids, lifting | 24, 25, 26 | II.6, II.22–23; 25 needs 24; 26 needs 25 and II.3 | everything after 26 |
| Strassen's recipe one digit at a time | 27, 28, 29 | 26 (the Jacobian test), II.17; each needs the one before | 24–25 except Smith form in 26 |
| Orbits and their closures | 29b, 30 | 29 (orbits), II.13 (border rank, interpolation) | 27–28 |
| Measurements and the adelic theorem | 31 | 25 (Smith factors), 30 (D and W), II.4, II.15 | 26–29 |
| Invariants, balance, capacity | 32, 33, 34, 34b, 35, 36 | 30; 33 needs 32; 35 needs 33 and 34b; 36 needs 32 and 35 | 24–29, 31 |
| Integer certificates and wires | 37, 38 | 36; 38 needs 37 | 34, 34b |
| Supports, speed, the null cone | 39, 40, 41 | 38, 33; 40 needs 39; 41 needs 33, 37 and 39 | 34–36 for 39–40 |
| Are the wires enough | 42, 43, 44, 45 | 38 and 41; 43 needs 39; 44 needs 42–43; 45 needs 44 and 24 | 40 |
| Planar prices and two errors | 46, 47 | Volume I ch. 4, II.15; 47 needs 46. Chapter 31 covers the same ground but neither chapter relies on it | 32–45 |
| Which ruler | 48, 49 | Volume I ch. 29; 49 needs 39 (nearest point) | 46–47 |
| Integer boards against real bounds | 50, 51 | 41 (the two squares identity), 48 (closing pages); 51 needs 35 and 50 | 42–47 |
| Fields, rooms and transforms | 52, 53, 54, 55 | 50; each needs the one before; 54 also uses 48 (the mixer) | 32–47 |
| Roots that meet, roots that lift | 56, 57 | 52, 30 (W); 57 needs 26 (Hensel) and 56 | 53–55 |

| Measuring by evaluation (Part VII) | 58, 59, 60, 61, 62, 63, 64, 65, 66 | 25 (Smith form), 26 (digits), II.4 (product formula); each needs the one before, except that 61–62 can be skipped on the way to 63, and 64 on the way to 65 | 27–57, apart from 52 for one remark in 65 |
| A capacity at a prime (interlude after 63) | — | 35 (the cube's capacity), 31, 37, 44, 48–51 for the four appearances | Part VII itself |
| Heights and the exact account (Part VIII, first half) | 67, 68, interlude | II.6–9 (heights of subspaces), 25, 31 (the loss bound), 60 (sum of squared minors), 66 (one missing direction) | 32–57 |
| Complements, cuts and saturation | 69, 70, 71 | 67; 36 (three boards); 24 (minor boards); 71 needs 37 | 68 |
| Local costs and the conservation law | 72, 73, 74, 75 | 71, 69, 35, 36, the interlude after 63; 74 needs 52 (represented values) in spirit only; 75's last section needs 68 | 58–62, 64–65 |
| Shelves, layers and typical words (Part IX, first half) | 76, 77, 78, 79 | 66 and 75 for the two relations, as examples only; 68 for entropy, with the unit changing to bits in 78; each needs the one before | 24–65, 67, 69–74 |
| Who chooses the coordinates | 80, 81, 82 | 78; 81 needs 67 (stretches) and the real spectral theorem; 82 needs 81 | 79 |
| Integer changes and the exact rate | 83, 84, 85 | 82 and 78; 83 uses 25 (Smith steps) in one section; 84 needs 81 and W from 30; 85 needs 83, and 31 (spectral points) for its last two sections | 79, 80; 84 on the way to 85 |
| Filing and interference (Part X, first third) | 86, 87, 88, 89 | Volume I ch. 15 and ch. 44; 88 needs 86–87; 89 needs 88 | all of Volume II before 86, apart from one backward glance at 85 in 88 |
| Equal products, and how long to listen | 90, 91, 92, 93 | 87 (the gap identity); 91 needs 90; 92 needs 89 and Volume I ch. 44; 93 needs 92 and Volume I ch. 26 | 94–97 |
| Infinite strips, testing rows, the hinge | 94, 95, 96, 97 | Volume I ch. 21, 41–43 and 45; 95 needs 91, 92 and 94; 96 needs 94–95 and 93, and uses 80 for one comparison; 97 needs 92 and Volume I ch. 1 and 45 | 90–91 and 93, for 97 alone |

Shortest routes a teacher might take: 24–26 then 57 for p-adic lifting; 32–33, 35–38 for capacity with integer certificates; 52–55 as a self-contained unit on fast multiplication by transforms; 76–79 for typical sets; 86–89, 92 and 97 for the hinge experiment, straight from Volume I.

## Part 2. From the book to the papers

Tokuhiro Eto's introduction (see [[Verification status and outside reading]]) sorts the material behind the December proofs into layers, classical at the bottom. We use his layers here because he gives sources for each; the right-hand column is ours.

| Layer (after Eto, §5.5) | What it is | Where the book stands |
|---|---|---|
| 1. Strassen's theory | Restriction and degeneration of tensors; the asymptotic spectrum and its duality theorem | Restriction is in Volume I ch. 4. The words "spectral point" and "asymptotic spectrum" do not occur in either volume. |
| 2. Explicit spectral points | Support functionals, quantum functionals | Not in the book. |
| 3. Euclidean tensor geometry | Indices at points; half-perimeter (mean width) as the forced price | Volume I ch. 4 (half-perimeter, sites, wires). The triangle and tripod are in the Volume II research bibliography. |
| 4. Arithmetic tensor geometry | Spectral points compatible with 2-adic and size errors; local functionals at every place | Volume II follows the two-error theorem (ch. 13–16). Places and heights are in ch. 1–5 and 21. |
| 5. Adelic comparison | The product formula for tensors | Volume II has the product formula for numbers and determinants (ch. 4) and "one account for all places" (ch. 21). The tensor version is cited, not proved. |
| 6. Each application's own machinery | For the Riemann hypothesis paper: Dwork's congruences, Stepanov's method, digit arithmetic | Outside the book's scope. |

**Classical background the manuscripts themselves cite.** This list is taken from the history section of *The matrix multiplication exponent is nine fourths* and from the definitions in *Arithmetic tensor geometry*; it is not a reading list from memory.

- Strassen's seven-product identity and his asymptotic spectrum of tensors.
- The line from Pan, Bini and Schönhage through Coppersmith–Winograd and the laser method, which the paper credits for the earlier upper bounds.
- The survey of the asymptotic spectrum by Wigderson and Zuiddam, which the paper recommends for the framework.
- For lower bounds: Bläser, Landsberg, and Landsberg–Michałek on the rank and border rank of matrix multiplication.

We have not checked bibliographic details of these beyond the names as the paper gives them. Full references are in the paper's bibliography.

## What a reader should be able to do before opening the foundational paper

From the two tables above, in the book's terms:

1. Compute the half-perimeter price of a shared index on a triangle (Volume I ch. 4).
2. Say what a local map may and may not do, and why it cannot raise a cut rank (Volume I ch. 4).
3. Measure a rational number at every place and check the product formula (Volume II ch. 1–4).
4. State what the two errors are and why they are different (Volume II ch. 15).
5. Then learn one new term the book does not yet supply: *spectral point*. See [[Terminology across sources]].
