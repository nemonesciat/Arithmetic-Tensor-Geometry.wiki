*Compiled by Claude, 19 December 2026, from the LaTeX source of the paper's 19 December edition. This page documents where and how the paper uses the theory. It checks none of the mathematics.*

The paper is [The Riemann hypothesis for elliptic curves over ℚ and their symmetric powers](https://github.com/openai/math/blob/main/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/paper.pdf), OpenAI, 988 pages. It is one of four manuscripts released on 19 December; the other three, including the one on the Birch and Swinnerton-Dyer rank conjecture, say they use its estimates. See [[Literature watch]] for the release and [[Where the theory is used]] for the wider list.

## How this page was made, and its limits

- I downloaded the paper and its source and extracted every citation of the theory's papers mechanically: 154 citations. I read each one in its sentence.
- I read in full: the abstract; the introduction's passages on the global height, the local contributions and simultaneous approximation; the introduction's table of waypoints; the opening of Chapter 3; the statements of Theorem 3.5, the Euclidean product formula, the localized packet estimate, Theorem 4.1 and Proposition 3.154; and Example 3.6.
- I counted, chapter by chapter, where tensor functionals and the Part I theorems are invoked.
- **I read no proof to the end and verified nothing.** A statement here that the paper "uses" a result means the paper says so at that place.
- The paper is one day old and unreviewed. So are the papers it builds on.

## The short answer

The theory is the foundation of Part I (Chapters 2 to 4), and Part I is the foundation of the rest.

1. **Chapter 2** builds a geometry of filtrations and of entropy on lattices of subobjects, following two appendices of the Hodge-filtrations paper.
2. **Chapter 3** proves a new comparison theorem for tensors at all places at once, **Theorem 3.5, the "Arithmetic tensor product formula"**, in arbitrary dimension. It then builds a machinery of "pressure", "taps", "packets" and frequency cells on top of it, following the extended Riemann hypothesis paper step by step.
3. **Chapter 4** feeds Theorem 3.5 into a construction that controls ranks, heights and reductions of many subspaces at once: **Theorem 4.1, "Simultaneous approximation"**.
4. **Chapters 5 and 6** turn that into arithmetic vector bundles and evaluation maps. Chapter 6 invokes Theorem 4.1 twelve times.
5. **Chapters 7 to 12**, where the elliptic curve, Frobenius and the critical line appear, cite none of the theory's papers and never mention a tensor functional. They use what Chapters 4 to 6 deliver.

In the paper's own words: "Arithmetic tensor geometry then gives simultaneous estimates for many subspaces, allowing us to retain their maps and reductions in a single approximation."

There is one more dependence of a different kind. The paper uses the **extended Riemann hypothesis for Dedekind zeta functions** as a theorem (its Lemma 3.20), citing OpenAI's proof of 11 December and a second, Lean-formalized proof. That earlier proof is itself built on the theory.

## The sources it draws on

| Short name | Paper | Citations |
|---|---|---:|
| ATG | [Arithmetic tensor geometry](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/paper.pdf), 11 December | 19 |
| Hodge | [Adelic comparison for tensors and Hodge filtrations](https://github.com/openai/math/blob/main/preprints/Adelic-comparison-for-tensors-and-Hodge-filtrations-December-11-2026/paper.pdf), 11 December | 40 |
| Simultaneous | [Simultaneous adelic comparison and arithmetic tensor geometry](https://github.com/openai/math/blob/main/preprints/Simultaneous-adelic-comparison-and-arithmetic-tensor-geometry-December-14-2026/paper.pdf), 14 December | 23 |
| Euclidean | Euclidean geometry in the asymptotic spectrum of tensors, 24 November (the predecessor) | 19 |
| Circuits | Circuit lower bounds for Hamiltonian cycle and the permanent, 24 November | 6 |
| ERH | The extended Riemann hypothesis for Dedekind zeta functions, 11 December | 36 |
| abc | The abc conjecture, 11 December | 1 |
| Lean ERH | Alpöge–Anonymous–Claude, Lean proofs, project 14, in a readable edition by A. V. Sutherland, 16 December | 5 |
| Bryant–Tupper | Two papers on diversities (2014, 2024) and a set of slides | 5 |

## Where the citations fall

| Chapter | ATG | Hodge | Simultaneous | Euclidean | Circuits | ERH | abc | Lean ERH | B–T 2014 | B–T 2024 | B–T slides |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1. Introduction | 1 | 1 | 1 | 1 |  | 1 |  | 1 |  |  |  |
| 2. Filtrations, specialization and height |  | 16 |  | 1 | 1 |  |  |  |  |  |  |
| 3. Adelic comparison and prescribed divisibility | 17 | 13 | 16 | 16 | 4 | 26 | 1 | 2 | 2 | 1 | 1 |
| 4. Simultaneous approximation of arithmetic lattices | 1 | 10 | 4 | 1 | 1 | 8 |  | 1 | 1 |  |  |
| 5. Arithmetic vector bundles and reduction at a prime |  |  |  |  |  |  |  |  |  |  |  |
| 6. Evaluation on frequency bands and at points of an elliptic curve |  |  | 2 |  |  |  |  |  |  |  |  |
| 7. Multiplication by sections on powers of an elliptic curve |  |  |  |  |  |  |  |  |  |  |  |
| 8. Quaternionic forms from an auxiliary elliptic curve |  |  |  |  |  |  |  |  |  |  |  |
| 9. Frobenius graphs and local intersection estimates |  |  |  |  |  |  |  |  |  |  |  |
| 10. Symmetry of the two factors and the global degree bound |  |  |  |  |  |  |  |  |  |  |  |
| 11. Sums of Frobenius traces and the critical line |  |  |  |  |  | 1 |  | 1 |  |  |  |
| 12. The analytic rank and uniform estimates for prime sums |  |  |  |  |  |  |  |  |  |  |  |
| **Total** | **19** | **40** | **23** | **19** | **6** | **36** | **1** | **5** | **3** | **1** | **1** |

Other counts, from the source: the phrase "tensor functional" occurs 44 times in Chapter 3, 39 in Chapter 4, 3 in Chapter 2, and nowhere from Chapter 5 on. Theorem 3.5 is invoked 14 times in Chapter 3 and 8 in Chapter 4. Theorem 4.1 is invoked 9 times in Chapter 4, once each in Chapters 5 and 7, and 12 times in Chapter 6. Chapters 11 and 12 do not contain the word "tensor".

## The uses, one by one

### 1. Vocabulary and basic objects

The paper adopts the theory's language without redefining its origins.

| Object | Taken from |
|---|---|
| Tensors whose legs are placed at points; apartments | Hodge §A1; Simultaneous, Definitions 1.1–1.2 |
| Strassen's restriction order | as reviewed in Euclidean §§1 and 2.4 |
| A "wire": an identity matrix of dimension M with its two legs at two points | ATG §1.1 |
| The width of a set of points | "Δ(S) in ATG §1.1 and W(S) in Hodge §A1" |
| Signals, taps, sectors | ERH §4.1 and §7; Circuits §11.1 |
| The scale parameter | t is the reciprocal of the scale λ of Hodge §A1 |

### 2. The new comparison theorem (Chapter 3, Sections 3.1 to 3.3)

**Statement, as I read it.** Over a number field there is a geometric tensor functional H and, at each finite place and each integer t, a family of local functionals with a fixed average. Each is additive on products, monotone under restriction and jointly convex in the positions of the legs. A direct sum has value given by a soft maximum scaled by the Gaussian width of the set of points. For every nonzero tensor T and every finite set of places containing those where T is not integral, the weighted sum over those places of H(T) minus the averaged local value is at most 1/t times the weighted sum of the logarithms of the Euclidean norms of T at the archimedean places.

**How the paper relates it to earlier work.**
- The comparison in the ERH paper (§4.3) takes a supremum over admissible local functionals; here the local deficit is averaged over a family fixed in advance.
- "For the plane, Theorem 1.3 of [Simultaneous] gives a simultaneous comparison over all positive scales. Here we need a single choice of functionals on the union of apartments of arbitrarily large dimension."

**What the proof draws on, by step.**

| Step in the paper | Source used |
|---|---|
| Geometry of the tensor spectrum | Euclidean, throughout |
| Existence of rational modular flats in every dimension | ATG, Theorem 5.8 |
| Modular comparison and the blocking argument; errors "through b bits" | ATG, Definition 5.1, Lemma 5.2 |
| Recovering a comparison of tensors from a strict inequality on the spectrum | Euclidean, Lemma 2.2; ATG, Lemma 5.3 |
| Strict comparison and the midpoint construction | Euclidean, Lemma 2.3, Theorem 3.1; ATG, Lemma 5.5, Proposition 5.7; Hodge, Lemma A.5 |
| The exterior-algebra construction for the midpoint inequality | Euclidean, Lemma 3.2, Proposition 3.3; compare abc, Proposition 10.1; Simultaneous, Lemma 2.1; ERH, Lemma 4.4 |
| Two cuts of a product of wires; shifted rank bounds | Euclidean, Theorem 4.1 |
| Rigidity of a patch of a normed plane; the parallelogram law | Euclidean, Lemma 4.2, Theorem 4.3, Lemma 4.4 |
| The adelic envelope and stationarity | Hodge, Lemma A.5, §§A7–A9 |
| The local laws at each place | Simultaneous §2.1 |
| Auxiliary grid, smoothing, boundary tests | Hodge §§A3–A4, Lemma A.7 |
| Extracting a tensor that violates modular comparison | Hodge §A5, Lemma A.8 |
| Second-moment argument; precision estimates | Hodge §A6; ATG §§5.3 and 16.1 |
| Compatibility on intersecting apartments | Simultaneous, Theorem 1.3; Hodge §A7, Lemma A.10 |
| Integral restrictions at a finite place | Euclidean, Lemma 2.2, Theorem 3.1(i); ATG, Propositions 3.1, 3.3 |
| Recovering all wire distances from one coordinate | Circuits (5.3) and §6 |
| A tensor on the vertices of a cube; adding a "star" | ERH, Lemmas 16.3–16.8 |
| Reduction to the residue field; Gauss valuation | ERH, Lemma 4.3; Simultaneous, Proposition 2.5 |
| Normalisation over number fields | ERH §4.3 |

### 3. Pressure, taps, packets (Chapter 3, Sections 3.4 to 3.6 and 3.9)

Here the paper follows the extended Riemann hypothesis paper closely, with the simultaneous-comparison paper as a second source. This is where the 26 ERH citations of Chapter 3 fall.

| Device | Source |
|---|---|
| Testing vanishing on a frequency interval by taps and "the pressure of a dummy reading" | ERH §§7.1, 7.5, 11.1–11.2, 12.1; Simultaneous §11.1 |
| Copying a symbol to several points; the iterated width bound | ERH, Lemma 6.1; Euclidean, Proposition 5.2; ATG (A.3) |
| Sectors and rules for taps; the translation argument | ERH, Definition 7.1 to Remark 7.5, Lemma 7.6; Circuits §11.1 |
| The measure for linear signals | ERH §7.4, Theorem 7.8, Lemmas 7.9–7.10; ATG §§B.4–B.5; Bryant–Tupper 2024 |
| Comparing piecewise linear bounds by paths, trees and cycles | ERH, Definition 7.11, Theorem 7.12 |
| Bounding degrees by varying intercepts | ERH, Lemma 11.1; Simultaneous §11.1 |
| Cutting into frequency cells | ERH, Definition 5.1, Lemma 10.2, §§10.3–10.4; Simultaneous, Lemma 9.7 |
| The tilt and its Witt algebra | Simultaneous, Theorem 15.5 and Definitions 15.7 to 15.13 |
| Copying digits; recovering a reading from a shell | ERH, Theorem 8.2, Corollary 8.3; Simultaneous, Theorem 10.6, Corollary 15.21 |
| The method of types for degree histograms | Simultaneous §3.5; ERH §12.1 |
| Angular tags and gates; packets of every order | ERH §§15.1–15.3, 17.1; Lemma 19.3 |

The output of this part is a "localized packet estimate", which Chapter 4 uses.

### 4. Scores and the two-wire Gaussian law (Chapter 3, Sections 3.10 and 3.11)

| Step | Source |
|---|---|
| The functional on the plane is "an ordinary spectral system … in the units of" | ATG, Section 3 |
| Joint convexity in the placements | ATG, Lemma 3.2; Euclidean, Proposition 3.3 |
| Value of a wire for the archimedean functional | Hodge §B1 |
| Comparison with independent blocks, exchanges between columns, conditioning | Hodge, Lemma B.14; compare Circuits (8.1) |
| The scored exterior-power formula | ATG, Theorem B.1 |
| "The logistic law in rank one" | ATG §B.4 |

**Proposition 3.154 (two-wire estimate).** For a switch in which each of d rows of an identity matrix can go to either of two destinations a distance w apart, the normalized log volume differs from a Gaussian expectation by at most an absolute constant times w, for every d. The paper says the order in w is sharp and that the estimate "may be of independent interest".

### 5. Filtrations, lattices and entropy (Chapter 2)

All but two of this chapter's citations are to two appendices of the Hodge-filtrations paper.

| Topic | Source |
|---|---|
| Two chains generate a distributive lattice, argued by lengths | Hodge §B3, Lemma B.6 |
| Shifted positive parts and relative displacement | Hodge §B3, Lemmas B.5–B.6, Theorem B.7 |
| The four-point inequality; the tensor-product metric theorem | Hodge, Theorem B.12 |
| Entropy by reading permutations; bounds on states | Hodge §§D1–D3, Lemma D.4 |
| Grading by a subgroup; swap argument; transport across a section | Hodge §§D4–D6, Proposition D.8, Theorem D.9 |
| The order and metric of "emitters"; the integrated distance formula | Hodge §§D3–D8, Propositions D.6, D.11, Theorem D.12 |
| Purity, truncation, normalization by length | Hodge §§D8–D9, Lemma D.13, Proposition D.15 |
| A midpoint inequality forces a quadratic form | Euclidean §4.3, "as used in" Hodge, Theorem B.12 |
| Relative positions against a third flag | Circuits §9.3 |

### 6. Simultaneous approximation (Chapter 4)

Chapter 4 states its use of Chapter 3 directly: "Theorem 3.5 supplies a geometric tensor functional and tensor functionals at all finite places with a common archimedean bound." It then reuses the Hodge appendices (ten citations: balanced readings, the lattice of states, normalized volumes and scores, linear models and witnesses, additivity on tensor products), the ERH and simultaneous-comparison devices of item 3 (frequency measures, masks, cell projections, shells, weighted Witt coordinates), the copying argument of the Euclidean paper, and the two-wire comparison (Hodge, Lemma B.14; ATG, Theorem B.1).

Its result, Theorem 4.1, asserts the existence of an "entropy geometry" on labels, measured at all finite places, in which ranks, heights and reductions are controlled simultaneously. This is the object the rest of the paper uses.

### 7. After Part I

- **Chapter 5** cites none of the theory's papers. It invokes Theorem 4.1 once.
- **Chapter 6** cites the simultaneous-comparison paper twice, for Witt coordinates (§§15.3, 15.6), and invokes Theorem 4.1 twelve times. The introduction says of this chapter: "Tensor comparison allows us to retain both [realizations] in the limit."
- **Chapters 7 to 10** cite none.
- **Chapter 11** uses the extended Riemann hypothesis for ℚ in one scalar estimate.
- **Chapter 12** cites none.

### 8. The extended Riemann hypothesis as an input

Lemma 3.20 states that all nontrivial zeros of every Dedekind zeta function have real part 1/2, with a count of prime ideals. Its proof reads: "The assertion about zeros is [ERH, Theorem 1.1]. Another proof, formalized in Lean, is given in [Alpöge–Anonymous–Claude, project 14]." The lemma is used in Chapter 3 (interpolation over auxiliary number fields, in the construction of packets), in Chapter 4, and in Chapter 11.

So the paper's conclusions are conditional on that result. The paper cites two proofs of it; I have checked neither.

## What is new here, according to the paper

- A comparison theorem in arbitrary dimension with a single choice of functionals, where the earlier one was for the plane.
- Local deficits averaged over a fixed family, where the ERH paper took a supremum.
- The two-wire Gaussian estimate.
- Everything in Parts II and III, which is number theory built on Part I and is outside this page.

## A point about credit

The paper states that the width function in its direct-sum rule "is the mean-width diversity of Bryant and Tupper", and that "as Bryant and Tupper observed", the tensor theorem of the Euclidean paper realizes this function as the value of the binary diagonal tensor. It cites their 2014 paper, a 2024 paper, and a set of slides whose title is "Euclidean tensor geometries, attribution issues, and OpenAI regurgitation of diversity theory". I have not seen the slides. The wiki's page [[Capacity as geometry]] describes the same width and does not mention Bryant and Tupper; it should.

## Where this meets the wiki

| In the paper | On the wiki |
|---|---|
| The product formula for an integer as the model for the comparison (opening of Chapter 3) | [[The product formula as a conservation law]] |
| Theorem 3.5 | [[The adelic comparison theorem]], [[The comparison theorem for matrices]] |
| Example 3.6: for diag(1, p) the geometric value is log 2 and the local value is log(1 + p<sup>−1/t</sup>) | [[Cost at a single prime]], [[The tilted rank and the p-adic Fisher form]] |
| A wire of dimension M between points a distance s apart has value s log M; every matrix of rank M has the same value | [[Capacity as geometry]] |
| Width as twice the expected maximum of a Gaussian projection; half the perimeter in the plane | [[Capacity as geometry]] |
| The two-wire estimate, a Gaussian law for two identity blocks | [[A sharp block count for two diagonal matrices]], [[What the rate forgets]] (relation not yet examined) |
| Entropy, method of types | [[Entropy three ways]] |

## What remains to do

1. Read Sections 3.10 and 3.11 and compare Proposition 3.154 with the sharp block count.
2. Read the proof of Theorem 3.5 far enough to state its hypotheses exactly on [[The adelic comparison theorem]].
3. Done: the other three manuscripts are documented on [[How the rest of the December 19 release uses arithmetic tensor geometry]].
4. Find the Bryant–Tupper slides and papers and correct the credit on [[Capacity as geometry]].

<details><summary>All 154 citations, in order of appearance</summary>

| Ch. | Section | Source | Where in the source |
|---|---|---|---|
| 1 | Introduction | Euclidean | cited as a whole |
| 1 | Introduction | ATG | Theorem 5.8 |
| 1 | Introduction | Hodge | proof of Theorem B.12 |
| 1 | Introduction | Simultaneous | Theorem 1.3 |
| 1 | Introduction | ERH | Theorem 1.1 |
| 1 | Introduction | Lean ERH | cited as a whole |
| 2 | Length, directed gaps and two chains | Hodge | § B3, Lemma B.6 |
| 2 | The metric cone of filtrations | Circuits | §9.3, (9.3)–(9.4), Proposition 9.3 |
| 2 | Grading along a chain of subobjects | Hodge | Theorem B.12 |
| 2 | Shifted lattices and relative displacement | Hodge | § B3, Lemmas B.5–B.6 and Theorem B.7 |
| 2 | Entropy and the lattice of subobjects | Hodge | §§ D1–D3, Lemma D.4 |
| 2 | Grading by a subgroup and its quotient | Hodge | § D4 |
| 2 | Grading by a subgroup and its quotient | Hodge | §§ D1, D5, Proposition D.8 |
| 2 | Grading by a subgroup and its quotient | Hodge | § D6, Theorem D.9, (D4) |
| 2 | The order and metric of emitters | Hodge | §§ D3–D4, Proposition D.6, (D3), Example D.7 |
| 2 | The order and metric of emitters | Hodge | § D7, Proposition D.11 |
| 2 | The order and metric of emitters | Hodge | § D8, Theorem D.12, (D7) |
| 2 | Generic indicators and the effect of a group flag | Hodge | §§ D8–D9, Lemma D.13 and Proposition D.15 |
| 2 | Height and minimization on the cone of states | Hodge | §§ D6–D7, E2–E3 |
| 2 | Euclidean boxes and changes of basepoint | Euclidean | §4.3, before Lemma 4.4 |
| 2 | Euclidean boxes and changes of basepoint | Hodge | proof of Theorem B.12 |
| 2 | Metric systems and their categories | Hodge | § D1, Lemma D.1 |
| 2 | Metric systems and their categories | Hodge | § D2 |
| 2 | Local valuations and convolution | Hodge | Theorem B.12 |
| 3 | Local valuations and convolution | ATG | §1.1 |
| 3 | Placed tensors and tensor restriction | Euclidean | §§1 and 2.4 |
| 3 | Placed tensors and tensor restriction | Hodge | § A1 |
| 3 | Placed tensors and tensor restriction | Simultaneous | Definitions 1.1–1.2 |
| 3 | Placed tensors and tensor restriction | ATG | §1.1 |
| 3 | Placed tensors and tensor restriction | Hodge | § A1 |
| 3 | Placed tensors and tensor restriction | Hodge | § A1 |
| 3 | Placed tensors and tensor restriction | ERH | §4.3 |
| 3 | Placed tensors and tensor restriction | Bryant–Tupper 2014 | Example 10 and (3) |
| 3 | Placed tensors and tensor restriction | Bryant–Tupper slides | slides 14–15 |
| 3 | Placed tensors and tensor restriction | Euclidean | Theorems 1.1 and 5.3 |
| 3 | Placed tensors and tensor restriction | Simultaneous | cited as a whole |
| 3 | Testing vanishing on a frequency interval | ERH | §§7.1, 7.5, 11.1–11.2, 12.1 |
| 3 | Testing vanishing on a frequency interval | Simultaneous | §11.1 |
| 3 | Testing vanishing on a frequency interval | ERH | §4.1 |
| 3 | Dedekind zeros and the count of prime ideals | ERH | Theorem 1.1 |
| 3 | Dedekind zeros and the count of prime ideals | Lean ERH | project 14 |
| 3 | The arithmetic product formula on Euclidean spaces | Euclidean | cited as a whole |
| 3 | The arithmetic product formula on Euclidean spaces | ATG | Theorem 5.8 |
| 3 | Tensor comparisons and the geometry of placements | ERH | Lemma 4.3 |
| 3 | Tensor comparisons and the geometry of placements | Simultaneous | Proposition 2.5 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | Lemma 3.2 and Proposition 3.3 |
| 3 | Tensor comparisons and the geometry of placements | abc | Proposition 10.1 |
| 3 | Tensor comparisons and the geometry of placements | Simultaneous | Lemma 2.1 |
| 3 | Tensor comparisons and the geometry of placements | ERH | Lemma 4.4 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | Proposition 5.2 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | Theorem 5.3 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | §5.1 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | §5.1, pp. 24–25 |
| 3 | Tensor comparisons and the geometry of placements | ATG | Definition 5.1 and Lemma 5.2 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | Lemma 2.2 |
| 3 | Tensor comparisons and the geometry of placements | ATG | Lemma 5.3 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | Lemma 2.3 and Theorem 3.1 |
| 3 | Tensor comparisons and the geometry of placements | ATG | Lemma 5.5 and Proposition 5.7 |
| 3 | Tensor comparisons and the geometry of placements | Hodge | Lemma A.5 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | Theorem 4.1 |
| 3 | Tensor comparisons and the geometry of placements | Euclidean | Lemma 4.2, Theorem 4.3 and Lemma 4.4 |
| 3 | The adelic bound from modular comparison | Hodge | Lemma A.5 and §§ A7–A9 |
| 3 | The adelic bound from modular comparison | Simultaneous | §2.1 |
| 3 | The adelic bound from modular comparison | ATG | Theorem 5.8 |
| 3 | The adelic bound from modular comparison | ATG | Definition 5.1 |
| 3 | The adelic bound from modular comparison | Hodge | §§ A3–A4, Lemma A.7 |
| 3 | The adelic bound from modular comparison | Hodge | § A5, Lemma A.8 |
| 3 | The adelic bound from modular comparison | Hodge | § A6 |
| 3 | The adelic bound from modular comparison | ATG | §§5.3 and 16.1 |
| 3 | Compatibility on intersecting apartments | Simultaneous | Theorem 1.3 |
| 3 | Compatibility on intersecting apartments | Hodge | § A7, Lemma A.10 |
| 3 | The metric extension for integral restrictions | Euclidean | Lemma 2.2 and Theorem 3.1(i) |
| 3 | The metric extension for integral restrictions | ATG | Propositions 3.1 and 3.3 |
| 3 | The metric extension for integral restrictions | Euclidean | Theorem 4.1 |
| 3 | Recovering all the wire distances | Circuits | (5.3) and §6 |
| 3 | A tensor on the vertices of a cube | ERH | Lemmas 16.3–16.4 |
| 3 | A tensor on the vertices of a cube | ATG | Theorem 4.2 |
| 3 | A tensor on the vertices of a cube | Circuits | Lemma 2.2, pp. 8–9 |
| 3 | Adding a star by permutations of tensor copies | ERH | Lemma 16.6 |
| 3 | Adding a star by permutations of tensor copies | ERH | Lemmas 16.7–16.8 |
| 3 | Normalization for number fields | ERH | §4.3 |
| 3 | Copying a symbol to several points | ERH | Lemma 4.3 |
| 3 | Copying a symbol to several points | ERH | Lemma 6.1 |
| 3 | Copying a symbol to several points | Euclidean | Proposition 5.2 |
| 3 | Copying a symbol to several points | ATG | (A.3) |
| 3 | Arrays of polynomial coefficients | Circuits | §11.1 |
| 3 | Arrays of polynomial coefficients | ERH | Definition 7.1, Lemma 7.2, Example 7.3, Lemma 7.4 and Remark 7.5 |
| 3 | Arrays of polynomial coefficients | ERH | Lemma 7.6 |
| 3 | The measure for linear signals | ERH | §7.4, Theorem 7.8 and Lemmas 7.9–7.10 |
| 3 | The measure for linear signals | ATG | §§ B.4–B.5 |
| 3 | The measure for linear signals | Bryant–Tupper 2024 | Theorems 5 and 7 |
| 3 | Comparing piecewise linear bounds | ERH | Definition 7.11, Theorem 7.12 and Remark 7.13 |
| 3 | The uniform height bound | ERH | Example 7.3, Lemma 11.1 and §§11.1–11.2 |
| 3 | The uniform height bound | Simultaneous | §11.1 |
| 3 | Cutting into frequency cells | ERH | Definition 5.1, Lemma 10.2 and §§10.3–10.4 |
| 3 | Cutting into frequency cells | Simultaneous | Lemma 9.7 |
| 3 | The tilt and its Witt algebra | Simultaneous | Theorem 15.5(i),(iii),(vi), Definitions 15.7, 15.10 and 15.13 and Proposition 15.11 |
| 3 | Copying digits | ERH | Lemma 7.14, Theorem 8.2, Corollary 8.3 and §8.3.2 |
| 3 | Copying digits | Simultaneous | Theorem 10.6 and Corollary 15.21 |
| 3 | Entropy loss and the gain from a projected valuation | ERH | Lemma 11.1 |
| 3 | Archimedean certificates for the height bound | Simultaneous | §3.5 |
| 3 | Archimedean certificates for the height bound | ERH | §12.1 |
| 3 | Archimedean certificates for the height bound | Simultaneous | §3.5 |
| 3 | Operations on the observed tuple | Simultaneous | Lemma 3.4 |
| 3 | Operations on the observed tuple | Hodge | § D3 |
| 3 | Splitting with bounded supports | ERH | Lemma 15.1 |
| 3 | Splitting with bounded supports | Simultaneous | §6.7 |
| 3 | Shell probes | ERH | §8.3.2 |
| 3 | Shell probes | Simultaneous | Corollary 15.21 |
| 3 | Packets of every order | ERH | §§15.1–15.3 and 17.1 |
| 3 | The power lemma for multiplying the order by a prime | ERH | Lemma 19.3 with k=2 |
| 3 | The completed zeta function | ERH | Theorem 1.1 |
| 3 | The completed zeta function | Lean ERH | cited as a whole |
| 3 | Scores and normalized log volume | Bryant–Tupper 2014 | (3) |
| 3 | Scores and normalized log volume | ATG | Section 3 |
| 3 | Scores and normalized log volume | ATG | Lemma 3.2 |
| 3 | Scores and normalized log volume | Euclidean | Proposition 3.3 |
| 3 | Scores and normalized log volume | Hodge | § B7, pp. 42–43 |
| 3 | Scores and normalized log volume | Hodge | § B1 |
| 3 | The Gaussian law for two wires | Hodge | Lemma B.14, pp. 43–45 |
| 3 | The Gaussian law for two wires | Circuits | (8.1) |
| 3 | The Gaussian law for two wires | ATG | Theorem B.1 |
| 3 | The Gaussian law for two wires | ATG | § B.4, p. 101, "The logistic law in rank one" |
| 4 | Metric and height rules | Hodge | § D1 |
| 4 | Separating flags, binary permutations and integral matrix gr | Hodge | Lemma D.2, (D1), pp. 102–103 |
| 4 | A second lattice obtained from addition of labels | Hodge | Definition D.5, Theorem D.9, Definition D.10, Proposition D.11 and Theorem D.12 |
| 4 | A common Gaussian lift preserving minimizers | Hodge | §§ D1 and D5 |
| 4 | Local metrics from tensor functionals | Hodge | §§ B1 and B7 |
| 4 | Local metrics from tensor functionals | Bryant–Tupper 2014 | Example 10, (3) |
| 4 | Contractions and increasing differences | Hodge | discussion after Lemma B.2 |
| 4 | Valuations on subspaces defined by row equations | Circuits | proof of Proposition 9.2 |
| 4 | Valuations on subspaces defined by row equations | Hodge | Definition B.3 and Proposition B.4 |
| 4 | Valuations on subspaces defined by row equations | Hodge | Proposition B.4 |
| 4 | Making the valuation additive on tensor products | Hodge | Proposition B.11 |
| 4 | Polynomial observations of labels | ERH | Lemma 6.1 |
| 4 | Polynomial observations of labels | ERH | Lemma 7.6 |
| 4 | Polynomial observations of labels | ERH | Theorem 7.8 and Lemmas 7.9–7.10 |
| 4 | Polynomial observations of labels | ERH | Definition 7.11 and Theorem 7.12 |
| 4 | Cutting and transporting an observation | ERH | Definition 5.1, Lemma 10.2 and §§10.3–10.4 |
| 4 | Cutting and transporting an observation | Simultaneous | Lemma 9.7 |
| 4 | Copying an arbitrary finite abelian p-group symbol | ERH | Theorem 8.2 and Corollary 8.3 |
| 4 | Copying an arbitrary finite abelian p-group symbol | Simultaneous | Theorem 10.6 and Corollary 15.21 |
| 4 | Integral bases in a nearly maximizing sector | ERH | Lemma 11.1 |
| 4 | Integral bases in a nearly maximizing sector | Simultaneous | §11.1 |
| 4 | Excess height in a sector | ERH | Theorem 1.1 |
| 4 | Excess height in a sector | Lean ERH | cited as a whole |
| 4 | Finite tensors realizing depth conditions | Simultaneous | §§15.3 and 15.6, Lemmas 15.14 and 15.18 |
| 4 | An additive functional with distinguished factors | Euclidean | Proposition 5.2 |
| 4 | A single comparison tensor for separating flags | Hodge | Lemma B.14 |
| 4 | A single comparison tensor for separating flags | ATG | Theorem B.1 |
| 6 | A neutral bundle for the restricted data | Simultaneous | §§15.3 and 15.6 |
| 6 | A neutral bundle for the restricted data | Simultaneous | §15.6 |
| 11 | Convergence for a fixed focus profile | ERH | Theorem 1.1 |
| 11 | Convergence for a fixed focus profile | Lean ERH | cited as a whole |

</details>
