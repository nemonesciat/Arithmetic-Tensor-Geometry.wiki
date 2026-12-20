# Verification status and outside reading

*Follow-up on 20 December 2026 UTC.* [[Birch and Swinnerton-Dyer and arithmetic tensor geometry]] records the author's stated formalization scope and selected manuscript passages. [[Prior work on projections and group profiles]] changes the assessment of Paper IX. The earlier survey below dates from 18 December. See [[Literature watch]] for dated checks.

## What "verified" means here

The manuscripts are preprints. The publishing repository itself describes its contents as being at different stages of verification. This page separates three things that are easy to blur.

| Kind of check | Where to look | What it does and does not show |
|---|---|---|
| Formalization in Lean | The `lean/docs/NNN.md` page for each family in [openai/math](https://github.com/openai/math) | A machine-checked proof of the formal statement. Whether that statement matches the informal theorem is a separate question a reader should check. |
| Independent human or third-party checking | Reported case by case | Confirmation by people other than the authors. |
| Independent re-derivation | Separate papers | The strongest evidence. Example: the upper bound ω ≤ 9/4 of 2 October 2026 was re-derived in arXiv:2610.28627, 2610.30054 and 2611.09716. |

## What has been reported so far

These are reports from the press, not findings of this project.

- *Scientific American*, ["Math war erupts as OpenAI undercuts Anthropic proof claims"](https://www.scientificamerican.com/article/math-war-erupts-as-openai-undercuts-anthropic-proof-claims/): external mathematicians have verified some of the December proofs, including the proof of Schanuel's conjecture; bugs, possibly easy to fix, have been found in certain others. Andrew Sutherland is reported to be hosting the Lean files and running independent verification.
- The same article reports mixed reactions to the theory itself and says it is too early to tell whether others will take it up.
- The November lower bound ω ≥ 9/4 was described in earlier coverage as not yet fully verified. The repository's own formalization notes say the equality ω = 9/4 is covered in Lean; see the [[Verification register]].

A claim-by-claim table is kept on the [[Verification register]].

## What this project has checked itself

- The book's account of the two-error theorem matches the statement in the foundational paper.
- The little Coppersmith–Winograd example in the Volume II research bibliography was recomputed by script for d = 2 to 7, and the threshold d = 25 confirmed.
- Nothing in the application papers has been checked by us beyond reading how they cite the theory.
- The d = 25 threshold has since been found independently by Don Gunter (see below).

## Expositions by others

Summaries are in our own words and say how much of each source we read. Read on 17 December 2026.

### Tokuhiro Eto, *Reading OpenAI's Proof of the Extended Riemann Hypothesis: An Introduction to Arithmetic Tensor Geometry*

[Hexagon 2612.01637v1](https://hexagonmath.org/2612.01637v1), 13 December 2026, 38 pages. Hexagon labels the text as primarily AI-generated under the author's direction. *We read the introduction, the assessment in §5.5, the limitations in §§10.5–10.6 and the conclusion; the rest only by its section headings.*

**The best starting point for a mathematician.** It is an introduction to the proof and to the framework, and says of itself that it is neither a summary nor a reconstruction.

- **How it presents the theory.** §4 moves from the rank of a matrix as a measure of information to "placed tensors", whose indices sit at points of a plane. The measuring functionals behave like a soft logarithm of rank, and combine direct sums by a log-sum-exp whose temperature is the mean width of the positions. §5 adds one functional at each prime, which detects divisibility that the entries do not show, and a product formula that ties these to archimedean size and reduces to the classical one on scalars.
- **How the theory enters the proof.** The proof is a two-sided bound on one quantity, the "excess per output". A hypothetical zero off the line gives an excess of primes, and the product formula turns that into an upper bound tending to zero. A separate geometric construction, which uses neither the counted primes nor the excess, gives a lower bound that grows. The model is Stepanov's method in Bombieri's form.
- **What it says is classical and what is new.** Classical: Strassen's restriction preorder and asymptotic spectrum, explicit spectral points, and the mean width of finite point sets. Presented as new: indices placed in a metric space with compatible spectral points, the forced mean-width value, local functionals at all places, and the tensor product inequality. Its one-line verdict is that the framework is a synthesis of Strassen's spectrum, convex geometry and heights, joined by the placement of indices.
- **A caution it states.** Arithmetic tensor geometry "does not by itself prove ERH"; the proof-specific layer is built in the Riemann hypothesis paper.
- **Verification it reports.** The author compiled the Lean development, checked that it uses only the three standard axioms, replayed it with two independent kernel checkers, and audited whether the five formal statements mean what they should. The author did not verify that the Lean proof follows the paper step by step.
- **How much of the theory is formalized.** No theorem of the three foundational tensor papers is itself one of the checked challenge statements. What the Lean proof reaches is a planar, finite-place slice of the theory, with the product formula proved tensor by tensor by a different route. Spectral flats in every dimension, the quantitative bounds of the foundational paper, the archimedean local functionals and the Hodge-theoretic parts appear only in the papers.
- **Open questions it lists.** Whether the residue-field functional is new in the Riemann hypothesis paper; whether the Lean route to the product formula is equivalent to the one in the adelic comparison paper; whether the method can give explicit square-root bounds for prime sums directly.

It also compares the proof at length with the earlier Alpöge–Claude proof (§§3 and 8), which we did not read.

### Don Gunter, *Taking Arithmetic Tensor Geometry Apart*

[Medium](https://medium.com/@rantnrave31/taking-arithmetic-tensor-geometry-apart-3122f2d92d75), December 2026, about 11 minutes. *Read in full.*

**The most hands-on of the four.** The author says he is not judging the big claims; he rebuilds each idea with exact integer arithmetic and checks it by script, with a view to an exact-arithmetic compiler project of his own. He read the foundational paper's introduction and main theorem, and Eto's introduction.

- **Five ideas, each with a small example.** (1) Positions set a price: a shared index costs half the perimeter of the convex hull per bit, so 5 for the points (0,0) and (3,4), and 3/2 for a unit triangle. (2) The functional H as a soft logarithm of rank, with the log-sum-exp rule for direct sums. (3) What one prime sees: the matrix with rows (1, 1) and (1, 1+p) has entries with no common factor yet behaves like diag(1, p), and its local score is log₂(1 + 1/p), computed from Smith invariant factors. (4) A product-formula inequality for integer matrices, proved by classical means and described as a matrix-sized shadow of the tensor inequality, not a proof of it. (5) The two-error theorem read as a programmer: the divisible error is register wraparound and the fractional places are fixed-point bits.
- **An independent check of an example we use.** He recomputes the little Coppersmith–Winograd comparison exactly for d = 3, 4, 6, 10 and finds the same threshold, d = 25, that this project's research bibliography reports.
- **A point of his own.** Two integer matrices can share characteristic polynomial, minimal polynomial and all traces yet have different Smith factors and behave differently modulo 3: diag(3, 3, −3) against 3I − 2J. They are similar over the rationals but not over the integers. The lesson he draws is that a per-prime profile belongs to the integer realization, not to the abstract law.
- **Limits he states.** The wire-cost bound applies only once a layout is shown to be a wire model of the kind the theorem covers. The residue-arithmetic experiment he proposes is classical and is not a speedup supplied by the theory.

Useful for our Volume II: examples (3) and the matrix pair are at the level of the Smith normal form chapter.

### Pengbin Feng, *Arithmetic Tensor Geometry and the Cost of Sharing Information*

[arXiv:2612.21913](https://arxiv.org/html/2612.21913), 14 December 2026, listed under statistics applications. The acknowledgments say the analysis and verification were carried out with an AI model. *We read §1, §§5.5–5.7, §6, and parts of §7 and §8. Sections 2–4 and 9–20 and the appendices were not read, so nothing is said about them here.*

**A long tour by examples, then applications of its own.** It is new work that builds on the OpenAI papers and applies the ideas to machine-learning questions; it is not a critique. In the parts read it calls the abc, Riemann hypothesis and matrix-exponent results "proposed", not established.

- **Opening.** Three parties joined pairwise by wires share a bit; a counting argument (three inequalities summed) gives the lower bound 3/2 per bit for the triangle.
- **Heights and places by example.** The vectors (3, 4) and (6, 8) have the same logarithmic height, log 5, because the factor 2 gained at the Euclidean place is lost at the prime 2. A numerical example of the adelic comparison inequality shows how a bound on the total loss across places rules out certain tensors.
- **Complexity examples.** Strassen's seven products worked through with the numbers 1 to 8; the 9/4 computation as 6 ÷ 8/3; small numerical examples for the sunflower and tape-multiplication bounds.
- **Number theory examples.** For abc: 1 + 80 = 81 and 3 + 125 = 128, both with radical 30, and a short table of record triples. For the Riemann hypothesis: weighted sums over primes in (10, 20] and (100, 200], both close to log 2.

The numerical examples in the parts read were rechecked and are correct as arithmetic. The later sections on neural networks, retrieval and PDEs are outside what we read.

### Andreas Holmstrom, *Arithmetic tensor geometry* (PeakMath)

[peakmath.org](https://www.peakmath.org/arithmetic-tensor-geometry/), 14 December 2026. *Read in full.*

A one-minute news post, not an exposition. It relays the number theorist Abhishek Saha's description of the theory as alien, remarks that the definitions look more down-to-earth than much of modern number theory, and links to the abc, Riemann hypothesis and foundational papers. It reports no verification and says the overlap with Alpöge's unreleased proof is unknown.

## Related, outside the theory

Levent Alpöge announced results obtained with Claude on several of the same problems (7 December 2026, per press reports). Those proofs were not public when the coverage we read was written, so we cannot say whether they use related methods.


## Added 18 December 2026

- **Independent Lean checks, in more detail.** The Decoder reports that Andrew Sutherland ran independent checks of the Lean proofs: the extended Riemann hypothesis proof "passed every test he ran", several versions of abc "also passed every check", and "only one other statement failed a comparison test because of a difference in a supporting lemma". He notes the tests "check only the statements as written in Lean". The article does not name the failing statement. **Correction, later the same day:** Sutherland's own pages for the extended Riemann hypothesis and for Beal both read "Current state: all pass" and report no failed statement. I found no page of his for abc, so the report of one failed comparison rests on news summaries only. His pages say that whether the checked statements "say what the papers claim is a separate question".
- **A paper that uses the theory.** Baiying Liu, arXiv 2612.21460, proposes an alternative proof of the extended Riemann hypothesis using the adelic comparison theorem. This is a use of the theorem, not a verification of it.
- **An independent implementation.** Ito Masaki's Python library reproduces the finite-dimensional examples of the foundational preprint, with Lean checks of small cases.
- **Neighbouring mathematics.** Chen and Yuan on tensor products of semistable adelic vector bundles; Zhou on asymptotic spectral geometry; Vrana and Zuiddam on the connectedness of the asymptotic spectrum.

- **A second textbook.** *Arithmetic Tensor Geometry Done Right: an undergraduate introduction* ([perelmanai.github.io/atg](https://perelmanai.github.io/atg/)), 126 pages, no author named. Seventeen chapters from tensors and mean width to the applications, with solutions. It follows the manuscripts' own order and vocabulary, where *What Survives Transformation?* builds from invariants and takes far longer over each idea; the two overlap most at heights and the product formula. Its Chapter 13 proves the comparison theorem for integer matrices in half a page.
- **Tensors over rings.** Karthik Sheshadri, arXiv 2612.00999, shows that over the p-adic integers there are measurements of tensors that neither the rationals nor the residue field can see, and computes them for diagonal tensors. This is the closest outside counterpart to the book's local costs.
- **A formalization target.** The Tau Ceti project merged "Arithmetic prices of placed tensors, part I" on 16 December. Not read.

Details, links and what was and was not read are on [[Literature watch]].
