# Verification register

*Original survey, 17 December 2026. Supplement for [[Applied arithmetic tensor geometry]] below.*

**Supplement.** Andrew Sutherland reports successful checks of the formal challenges for [RH](https://math.mit.edu/~drew/erh/), [abc](https://math.mit.edu/~drew/abc/) and [BSD and related results](https://math.mit.edu/~drew/openai-bsd/). The reports specify the tested revisions. The [family 386 scope note](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/386.md) separates rank over the rationals from the full formula over global function fields. This update records the reports without rerunning the builds or auditing the equivalence of every formal statement. The earlier survey follows.

One row per claim, not per paper. The **Lean** column reports what the source repository's own formalization notes say is covered; we have not run the Lean code. "Not covered" quotes those notes too. The **Independent** column records checks by people other than the authors, with who reported them. The summary page is [[Verification status and outside reading]].

**Reading the Lean column.** A machine-checked statement shows the formal statement follows from the axioms. Whether the formal statement says what the informal theorem says is a separate question; Eto audited that for the five Riemann hypothesis statements only.

## The theory itself

| Claim | Lean (per the repository's notes) | Independent | Known objections or corrections |
|---|---|---|---|
| Euclidean prices exist over every field; a bit shared by a finite set of sites costs the normalized mean width of the convex hull, half the perimeter for three sites | Covered in finite dimension ([379](/379.md)). The extension to infinite-dimensional Hilbert space is not. | None found | None found |
| Two-error theorem (*Arithmetic tensor geometry*, main theorem) | Not covered: the notes for [382](/382.md) say the challenge statements "do not cover the papers' general tensor bounds" | Gunter recomputed the paper's cut-rank example and the d = 25 threshold exactly; this project did the same for d = 2 to 7 | None found |
| Adelic comparison theorem for tensors (Theorem A.1) | Not covered as a general statement ([382](/382.md)). Eto reports that the Riemann hypothesis development proves a planar, finite-place version by a different route. | None found | None found |
| Simultaneous adelic comparison; absolute spectral height inequalities | Not covered: the notes for [385](/385.md) say the formalization "does not cover the main results of the other three papers" | None found | None found |

## Complexity (family 379)

| Claim | Lean | Independent | Notes |
|---|---|---|---|
| ω = 9/4 over every field, division-free model | Covered | Upper bound re-derived independently (arXiv:2610.28627, 2610.30054, 2611.09716) | — |
| Allowing division does not change the exponent | Covered | None found | — |
| At each side n ≥ 2, any circuit needs at least ⌈n^{9/4}/2⌉ nonscalar multiplications or divisions (the paper's Corollary) | **Not covered** | None found | The half comes from extracting the bilinear part of a gate |
| At each side n, an exact bilinear recipe needs at least ⌈n^{9/4}⌉ products (stated after the Corollary, from border rank at least n^{9/4}) | The notes do not say | None found | This is the form the book quotes, in the Volume II research bibliography; checked against the paper on 17 December 2026 and it matches, including the value 23 at side 4 |
| VF ⊊ VBP ⊊ VP ⊊ VNP over every field | Covered; the explicit grid lower bound is not | None found | — |
| Hamiltonian cycle and permanent lower bounds | Polynomial version covered; the stronger quasi-polynomial bound is not | None found | — |
| Sunflower bound | Partly; the stated threshold for sets of size at most k is not covered | None found | — |

## Transcendence (family 382)

| Claim | Lean | Independent | Notes |
|---|---|---|---|
| Schanuel's conjecture over ℂ; e and π algebraically independent | Covered | Reported verified by outside mathematicians (Scientific American, quoting Hector Pasten's interest in it) | — |
| p-adic Schanuel for every prime | Covered | None found | — |
| Four exponentials; independence of logarithms | Covered | None found | — |
| Leopoldt and Gross–Kuz'min for every number field and prime | Covered | None found | — |
| π, ζ(3), ζ(5), … algebraically independent; Zagier's dimension formula | Covered | None found | — |
| Mumford–Tate for abelian varieties | **Not covered** | None found | — |
| Monodromy theorem for period relations; adelic comparison of Hodge filtrations | **Not covered** | None found | — |
| Decidability of the real exponential field | **Not stated** in the challenge files | None found | — |

## Diophantine problems (family 383)

| Claim | Lean | Independent | Notes |
|---|---|---|---|
| abc for integers with explicit, computable constant; abc over number fields | Covered | [Sutherland’s checks](https://math.mit.edu/~drew/abc/) for the listed integer challenges. Check scope separately for number fields. | — |
| Truncated Vojta inequality in bounded degree, effective | Covered | None found | — |
| Lang's geometric conjecture; strong Bombieri–Lang over finitely generated fields | Covered | None found | — |
| Rational points on curves bounded in terms of genus and field alone | **Not covered**: the notes say the finiteness statement "does not give a bound for curves in terms of the genus and number field alone" | None found | — |
| Effective Zilber–Pink for mixed Shimura varieties | Covered | None found | — |

## Zeta functions (family 384)

| Claim | Lean | Independent | Notes |
|---|---|---|---|
| Riemann hypothesis; extended RH for every Dedekind zeta function; GRH for primitive Dirichlet characters | Covered | Eto compiled the development, confirmed the three standard axioms, replayed it with two independent kernel checkers, and audited the five statements. Scientific American reports outside verification and that Andrew Sutherland is running independent checks. | Eto: the formal ERH quantifies over all continuations and would be vacuous alone; he checked in Lean that it is not |
| Zeros of finite-order Hecke L-functions; zeros and poles of Artin L-functions in the open strip | Covered | As above | Not Artin's holomorphy conjecture: poles on the critical line are not excluded (Eto, citing the paper) |

## Beal and powerful numbers (family 385)

| Claim | Lean | Independent | Notes |
|---|---|---|---|
| Beal's conjecture; Fermat's Last Theorem as a corollary | Covered, **by a different proof from the paper's** | None found | The Lean proof therefore does not check the paper's use of spectral height inequalities |
| Erdős–Mollin–Walsh; gap bounds for powerful progressions | **Not covered** | None found | — |

## Reported in general terms

Scientific American reports that bugs, possibly easy to fix, have been found in certain of the December proofs. It does not say which. No row above can be marked with an objection until someone names the paper.

## Corrections on record at the source

From the repository's release history: on 7 October 2026 three manuscripts were withdrawn after a sign error and fourteen were revised; on 29 October a formalization's namespaces were fixed. None of these is in the tensor-geometry families.

## Correction to this wiki

An earlier version of our pages described the November lower bound for ω as "not yet fully verified", relying on press coverage. The repository's formalization notes say the equality ω = 9/4 is covered in Lean. What remains unformalized is the finer bound at each fixed size n.
