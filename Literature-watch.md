# Literature watch

A dated log of checks for new work. The subject is weeks old and moving, so the aim is a short entry each day a check is made: what was looked at, what was new, and what was only seen in a search summary and still needs reading.

**How to add an entry.** Put the newest first. Say what you searched and where. Mark each item *read* (you read the abstract or the text) or *listed* (a search returned it and you have not opened it). Do not record a claim about a paper you have only seen listed.

**Standing sources to check.**

1. [openai/math](https://github.com/openai/math): commits, new preprint folders, changes to `lean/docs`.
2. arXiv listings for "arithmetic tensor geometry", "adelic comparison", "asymptotic spectrum".
3. The expositions already summarised on [[Verification status and outside reading]], for new versions.
4. News coverage, for reports of independent checking. Record what the checker says was checked, not the headline.

---

## 18 December 2026 (checked by Claude)

**Source repository.** No change. The last commit to openai/math is the release of 15 December (the 14 December manuscripts). No new preprint folders, no open issues.

**New to this wiki.** Abstracts read unless marked.

| Item | What it is | Why it matters here |
|---|---|---|
| Baiying Liu, [An alternative proof of the extended Riemann hypothesis for Dedekind zeta functions](https://arxiv.org/abs/2612.21460), arXiv 2612.21460, v2 of 15 Dec | Proposes a proof of ERH for Dedekind zeta functions and finite-order Hecke L-functions that "combines a covolume comparison inspired by Alpöge's construction ... with OpenAI's adelic comparison and spectral geometry of tensors". Lean formalization "in progress" | The first paper by another author that **uses** the adelic comparison theorem as an input. It is a use, not a check: it inherits whatever status the theorem has |
| Huayi Chen and Yijun Yuan, [On the tensor product of semistable Hermitian adelic vector bundles over an adelic curve](https://arxiv.org/abs/2611.28474), arXiv 2611.28474 | Proves tensor semistability for Hermitian adelic vector bundles; the number field case is Bost's tensor semistability conjecture in all ranks. The key estimate is the covolume of integral Specht lattices, proved with "an exact hypergeometric law weighted by the square of a Vandermonde product" | **Closest outside work to Part VIII.** Heights of tensor products of lattices, covolumes, and a Vandermonde square: the same objects as Chapters 60, 63 and 67. See the ledger for the question this raises |
| Huanyi Zhou, [Asymptotic spectral geometry and the complexity of tensors](https://arxiv.org/abs/2611.38525), arXiv 2611.38525, v3 of 7 Dec | Develops "asymptotic spectral geometry over any field"; capacities as geometric medians and fractional matchings; asymptotic rank of complete-graph tensors; a search summary says its AI disclosure mentions studying the November announcements (I read the abstract, not the disclosure) | Independent development of the planar/metric side (Chapters 31, 46). Its "capacity" is a different notion from the book's Chapters 36–44; the terminology page should say so |
| Péter Vrana and Jeroen Zuiddam, [The asymptotic spectrum of tensors is connected](https://arxiv.org/abs/2611.34664), arXiv 2611.34664 | Proves path-connectedness of the asymptotic spectrum of complex tensors of each order k ≥ 3, answering a question of Strassen, by a "method of types" on Strassen semirings | Background for Chapter 31's definition of the asymptotic spectrum. Uses types, as the wiki's compression note does |
| Hongzhou Lin and Mikhail Belkin, [Proof or hack? Hacks are contagious, intelligence is less so](https://arxiv.org/abs/2612.15466), arXiv 2612.15466 | Proposes a test for whether a very large machine-checked proof exploits the verifier, by asking weaker models to transfer its techniques | Bears on what "verified in Lean" establishes; relevant to [[Verification register]] |
| Ito Masaki, [ArithmeticTensorGeometry](https://github.com/ItoMasaki/ArithmeticTensorGeometry) (code, README read) | A Python library that "reproduces the finite-dimensional examples" of the foundational preprint: costs of shared indices on placed points, cut ranks, finite two-error bounds; Lean checks for all 255 nonzero binary 2 × 2 × 2 inputs on a unit triangle. Describes itself as an independent experimental implementation | An independent reimplementation of the same examples Chapter 46 works by hand (the README's first example is the unit triangle with costs 1 and 1.5). A candidate for cross-checking the book's numbers |
| The Decoder, [Math professor calls OpenAI's new extended Riemann hypothesis proof "a psychedelic dream..."](https://the-decoder.com/math-professor-calls-openais-new-extended-riemann-hypothesis-proof-a-psychedelic-dream-conjured-up-by-a-superhuman-ai/) (article read) | Reports that Andrew Sutherland independently checked the Lean proofs: the ERH proof "passed every test he ran"; several versions of abc "also passed every check"; "only one other statement failed a comparison test because of a difference in a supporting lemma". Sutherland notes the tests "check only the statements as written in Lean" | More specific than what the register had. The failing statement is not named in the article; Sutherland's own log should be read before recording which it is |

**Background located later the same day**, while writing [[The adelic comparison theorem]] (search summaries only): Christandl, Vrana and Zuiddam on quantum functionals; Wigderson and Zuiddam's survey of asymptotic spectra; Gaudron and Rémond on minima and slopes of tensor products; Bryant and Tupper on mean-width diversities. All four are cited by the theorem's manuscript. A search for an "arithmetic" or "adelic" notion of tensor rank under other names found nothing beyond these.

**Background read on 18 December 2026, for the expositions.** Unlike the entries above, these were read as text, in the sections named.

- **Strassen's asymptotic spectrum.** Wigderson and Zuiddam, *Asymptotic spectra: theory, applications and extensions*: the introduction, the section defining the restriction preorder, tensor rank and subrank, and the statement of the duality theorem (their Theorem 3.22: a is asymptotically below b exactly when every point of the asymptotic spectrum gives a a value at most that of b). Also Zuiddam's 2025 Trento slides on the duality theorem. Confirmed: a spectral point is monotone under restriction, multiplicative on tensor products, additive on direct sums and normalised on unit tensors; asymptotic rank is the maximum over the spectrum and asymptotic subrank the minimum; the theory dates from Strassen's papers of 1986, 1987, 1988 and 1991; the explicit points known are the flattening ranks, Strassen's support functionals (for tensors whose support is an antichain in some basis) and the quantum functionals; and the slides say it is not known whether these are all. The book's Chapter 31 states the same definitions.
- **Bhargava's cubes.** Bhargava's thesis, section 2.1: the three forms of a cube, their common discriminant as the unique invariant, the Cube Law and its equivalence with Gauss composition. Recorded on [[The cost of a cube at an inert prime]]. Neither the thesis section nor the summary I had of Chinta and Nair (arXiv 2602.06898) treats cubes over the p-adic integers, so the local sign rule on that page still has no source.
- **Mean values of Dirichlet polynomials.** Lecture notes of J. Harrison (Warwick, 2024/25) stating the mean value theorem from Montgomery's *Ten lectures*, and a survey (arXiv 0907.4931) stating Hilbert's inequality in the form of Montgomery and Vaughan and deducing a mean value from it. Consequence for the book's Chapter 93 recorded on [[Open questions]]: listening time of larger order than N² suffices for the fourth mean of a shelf through N.
- **Not found in what was read:** the attribution of Σ d(n)²·n^(−s) = ζ(s)⁴/ζ(2s) to Ramanujan, and any statement of the constant 12/π² for the multiplicative energy of 1, …, N. Both remain "from memory" on the pages that use them.

**Search of 18 December 2026 for the two research notes** (the listening window and the cube rule). Read through a fetching tool: the opening 40,000 characters of each paper verbatim unless stated, the rest in summary.

*The listening window.*

- [Dong, Wang, Zhang and Zhao, *Moments of orders 2 to 4 for character sums and zeta sums*](https://arxiv.org/abs/2612.12677), arXiv 2612.12677, submitted 8 December 2026 and revised 16 December. **This anticipates the scale and the constant.** For the fourth moment of Σ a(n)·n^(it) over T ≤ t ≤ 2T, normalised by 1/T, with the supremum taken over coefficients of size at most one, it states that T/N⁴ times the supremum tends to π/2 when N²/(T·log 2N) → ∞, and to infinity when that ratio tends to 0. A twist a(n) = n^(−it₀) moves the window, so the supremum includes the window centred at zero, and π/2 is twice the π/4 of the note. The parameter N²/(T·log N) is the note's T/L inverted. The paper states nothing for a bounded ratio, and I did not find in it the note's two further statements: that every window gives the count up to a factor 1 + o(1) above the scale, and the formula T·E_N + (π/4)·N⁴ at the scale. Its first version, of 8 December, had the constant without the condition.
- [Chapman and Mudgal, *Counting 2 × 2 integer matrices with a given determinant*](https://arxiv.org/abs/2509.20259), arXiv 2509.20259. For entries between −N and N and determinant h with 1 ≤ h ≤ 2N², the number of matrices is (16/ζ(2))·N²·Σ 1/d over divisors d of h, with error N^ε·(h + N). This is a pointwise form of the note's divisor bound and of its averaged lemma (the average of the main term over h is 16·N², which is the note's density 2 on each of eight sign patterns). It does not give the joint distribution with the size of the product that the note's lemma also needs.
- **The constant 12/π² is classical.** The same paper records that the number of such matrices with determinant 0 is (16/ζ(2))·N²·log N + O(N²) and attributes it to Ayyad, Cochrane and Zheng. Dividing by the eight sign patterns gives (12/π²)·N²·log N for positive entries. So the constant I added to the review of Chapter 91, and the book's Result 91.3, are a known theorem.
- Goldston and Gonek, *Mean value theorems for long Dirichlet polynomials and tails of Dirichlet series*, Acta Arithmetica 84 (1998). The general framework: the mean square of a Dirichlet polynomial longer than the interval is governed by correlations of its coefficients. The note is an instance. Abstract only.

*The cube rule.*

- [Gan and Savin, *Twisted Bhargava cubes*](https://arxiv.org/abs/1306.0133), sections 6 to 12 read verbatim. Over a field, every cube can be brought to a reduced form (1, 0, f, b) with discriminant b² + 4f₁f₂f₃. Over a p-adic field, for the split cubic algebra and a quadratic *field* K, there are **four** generic orbits with that K under the Levi group (their Proposition 12.1). That agrees with the four sign patterns of [[The cost of a cube at an inert prime]], and shows the count is the same when K is ramified. The paper counts orbits under a slightly larger group than the three special linear groups and says nothing about integral points in a rational orbit.
- For an integral pencil the discriminant b² − 4ac is 0 or 1 modulo 4. The earlier pointer to Wen, arXiv 1510.07334, Lemma 2.16, could not be matched to the current version. The congruence here follows directly by reducing b² modulo four.
- **Not found:** any statement of the least power of p by which a rational cube must be scaled to become integral, in any of these or in the searches. Bhargava's parametrisation of integral cubes by ideals of the quadratic order of the same discriminant is the framework in which such a statement would follow, and a specialist may regard the rule as a corollary. I did not find it written down.

**Cited by the author's notes after the search above (not read by me):** Ganguly and Guria, on nonzero determinants with smooth weights ([arXiv 2508.14793](https://arxiv.org/abs/2508.14793)); O'Dorney, on integral cubes through balanced triples of ideals (Research in the Mathematical Sciences, 2016). The listening-window note now derives its short-window constant from Theorem 1.4 of Dong, Wang, Zhang and Zhao and lists what it adds; the cube note cites Gan and Savin and O'Dorney and makes no claim of priority.

**Listed, not read.**

- "Reading OpenAI's Proof of the abc Conjecture: Arithmetic Tensor Geometry and the Interplay of Addition and Multiplication", on ResearchGate; apparently a companion to Eto's ERH reading paper. Not opened.
- A podcast episode ("Math Deep Dive"), a Japanese-language article on note.com, and a post by Bartosz Naskręcki saying he is studying the subject. Not opened.
- "The edge of the asymptotic spectrum of tensors", arXiv 2604.01386; "Recombining earlier mathematics in an AI-assisted proof", arXiv 2612.00887. Not opened.

**Nothing found.** No refereed publication, and no report of a third party checking the adelic comparison theorem itself, as opposed to the formal statements that the repository's own notes say do not cover it.

**Follow-ups this check suggests.**

1. Read Chen and Yuan for whether their semistability is the arithmetic counterpart of the book's "balanced" (see [[Research ledger]], questions).
2. Read Sutherland's verification log and name the statement that failed its comparison test.
3. Run Ito's library against Chapter 46's tables.
4. Add Zhou's meaning of "capacity" to [[Terminology across sources]] once the paper has been read, not before.
