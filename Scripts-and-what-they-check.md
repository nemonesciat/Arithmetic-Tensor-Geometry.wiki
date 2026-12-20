*Curated by Claude, 19 December 2026, from the book repository at commit 2a8e155. Companion to [[Guide to the repositories]].*

> [[Paper VII Singular quartics and the cost of learning]] uses singular.py for adaptive minimization at 2 and 3 and fixed-list checks at 2, 3 and 5.


> Paper VI draft 3 adds learning.py for the six child pairs, binary root tracking through a cap-100 example and the odd-prime algorithm. See [[The geometry of learning tensor properties]].

> **Paper VI draft 2.** adaptive.py simulates the subgroup strategy and checks shifted sets. replay-adaptive.mjs checks a transcript and enumerates one hard family with Tensor Space. [[Tensor Space workshop on adaptive observation]].

> **Update after the snapshot below.** [[Paper VI Sharp dyadic probes for binary biquadratic forms]] adds a PowerShell 7 and C# check, `DirectProfiles.cs`. Codex ran this and the Python and JavaScript counts. All three gave 2,886,742.

Every script here runs with the Python standard library or with Node, and needs nothing installed. "Ran" means I ran the repository's script and it printed what the paper or page quotes. "Independent" means I also reproduced the result with a program of my own, written without reading the script's method; those programs are embedded on the wiki page named.

Run Python scripts from their own folder with `python -s -E name.py`, because several import a neighbour.

## Paper IV and the observation pages: `notes/arithmetic-renormalization/`

| Script | Establishes | Paper IV section, wiki page | Time | Status |
|---|---|---|---:|---|
| `partition.py` | The clock, the auxiliary forms, the rational certificate for Λ<sub>30</sub> | §§2–3; [[Transcendental divisibility of a partition sum]] | seconds | Ran; independent |
| `positive.py` | Builds the positive sixteen-spin tensor; all 4,096 weights are units; minima to height 6 at p = 2, 3, 5 | §§5–6, table in §21 | 11 s | Ran; independent at p = 2 in exact integers |
| `observations.py` | The two ordered rules differ by an alternating term; slab costs 44, 15, 93; the three-spin table | §§9–12; [[Same visibility different arithmetic]], [[Three binary spins at two]] | 16 s | Ran; independent |
| `classify.py` | Phase limits qλ + b for finite instructions | §13, Theorem F; [[Which questions preserve transcendence]] | under 1 s | Ran |
| `detect.py` | The one-height histogram test for order sensitivity | §14, Theorem G; [[Which questions detect input order]] | under 1 s | Ran |
| `pool.py` | The one-bit column and the orientation example (24, 20, 22120, 22068) | §15, Theorem H; [[When the boundaries disappear]] | 3 s | Ran; the example independent |
| `economy.py` | The interaction range for 2 × 2 tables; the path budget | [[The economy of observations]] | under 1 s | Ran; tables checked by hand |
| `lifts.py` | Second-digit counts for the 8,154 remaining three-spin patterns | §16 | 8 s | Ran; totals checked |
| `jets.py` | Which second digits lift to exact dyadic solutions | §18 | 3 s | Ran; totals checked |
| `price.py` | Determinant certificates for the lattice identity L<sub>5</sub> = 2<sup>Δ</sup>L<sub>3</sub> | §17, Theorem I; [[The price of one bit]] | 7 s | Ran; independent |
| `geometry.py` | The 481 block costs, 18 corners, the two recovered fractions | §20, Theorem K; [[Reading transcendence from price geometry]] | seconds | Ran; independent |
| `check.py` | The two Gaussian hierarchies and their ranks | [[Two Gaussian hierarchies with different arithmetic]] | seconds | Ran; independent to depth 4 |
| `third.py` | Path multiplicities for the third-cumulant comparison | [[Beyond the variance]] | under 1 s | Ran; independent |
| `scenes/verify.mjs` | Runs Tensor Space's own code on the four scenes | [[Tensor Space observation experiments]] | under 1 s | Ran against 0.4-dev |

## Papers I to III and the tensor-dynamics pages: `notes/ternary-growth/`

| Script | Establishes | Page | Time | Status |
|---|---|---|---:|---|
| `returns.py` | Return certificates for two singular critical shapes; counts over thousands of trials | Paper II; [[What geometry controls transcendence]] | seconds | Ran; counts reproduced |
| `exceptional.py` | 68 exceptional rows, exact over the integers localised at 3 | Paper II; `exceptional.csv` | seconds | Ran ("Reproduced all 68 rows") |
| `recovery.py` | Decodes 2,640 cyclic triples from their rates; Kronecker additivity at depth 2; the packing example | [[Recovering a tensor from its own growth]], [[Recovering products from one growth rate]], [[Encoding tensor operations in one number]] | under 1 s | Ran; independent, with additivity to depth 3 |
| `ports.py` | Drift bounds for matrix powers (1,572 cases); full-support contractions; mixed sums to depth 2 | [[The state needed for repeated contraction]], [[Intrinsic tensor contraction]] | 1 s | Ran; independent on 2,980 random matrices |
| `crossed.py` | The crossed and aligned contractions: 30 cases, exact polynomials to depth 3, certificates to 64; the collision at length 178 | [[Four transcendental factors and a rational contraction]], [[The cost of remembering a wiring]] | 14 s | Ran; independent to depth 11 in 36 cases |
| `essential.py` | The nine-path sum: eight wirings, all 510 masks, 256 schedules, 62 autonomous lifts, at three primes | [[When every coordinate is essential]], [[What a restricted observation remembers]] | 2 s | Ran; the full grid and three deletions independent to depth 10 |

## Elsewhere

| Script | Establishes | Status |
|---|---|---|
| `notes/binary-growth/binary.mjs`, `check.mjs` | Rationality for binary quadratic maps; the worked table | Ran; independent ([[A machine for binary divisibility]]) |
| `companions/visual-proofs/check.mjs` | Replays a proof record by a method different from Tensor Space's | Ran |
| `companions/price-geometry/check.mjs` | Rebuilds the block costs from three integers; rejects four corrupted fixtures | Ran |
| `companions/volume-ii/check-six-shadows.cjs` | Checker for the Six shadows page | Not run by me |
| `experiments/*/run.py`, `experiments/verify.py` | The two reader experiments | Not run by me in this round |
| `tools/check.py` | Regression checks for the textbook's examples | Run during the December reviews of the volumes |

## What no script covers

- The three-spin, eight-child tensor of Paper IV, Section 4. It is an existence proof with no computed instance.
- Any infinite statement. A script confirms finitely many cases; the limit in each theorem rests on the written proof.
- The estimates in Paper IV, Section 20, that make corner recovery work for every late phase.

## My own programs, and where they are

Each is in a fold on the page it supports.

| Program | Page |
|---|---|
| Recount of the three-spin table; exact checks on the sixteen-spin tensor | [[Paper IV Transcendental arithmetic growth in integer spin systems]] |
| Lattice reconstruction over the ring with a square root of 2 | [[The price of one bit]] |
| Envelope and corners | [[Reading transcendence from price geometry]] |
| Polynomial iteration tools; sums, products, drift, recovery | [[A proposal for arithmetic tensor dynamics]] |
| Lower bound against a numerical witness for the contractions | [[Four transcendental factors and a rational contraction]] |
| Entrywise minimum for sums | [[Addition in the cyclic family is a minimum]] |
| The nine-path sum and deletions | [[When every coordinate is essential]] |
| Tensor Space algebra probe | [[Tensor Space as a tool an assessment]] |
