# Timeline

*Last checked: 17 December 2026.*

Every line carries its source. **[H]** is the [release history](https://github.com/openai/math/blob/main/history.md) of the openai/math repository. **[E]** is Eto's introduction. **[SA]** is the Scientific American article. Both are linked on [[Verification status and outside reading]]. **[P]** means the date comes from the paper or page itself. Lines marked **(unconfirmed here)** rest on press coverage or a search result that we did not trace to a primary source.

## Before the theory had a name

| Date | Event | Source |
|---|---|---|
| 2 Oct 2026 | Upper bound ω ≤ 9/4 for matrix multiplication announced. | (unconfirmed here: date from press coverage; the release history we hold starts on 7 October) |
| 7 Oct 2026 | Three manuscripts withdrawn after a sign error; 14 others revised. Share of top-line results formalized put at about 42%. | [H] |
| Oct–Nov 2026 | The 9/4 upper bound is re-derived by others: arXiv:2610.28627, 2610.30054, 2611.09716. The *nine fourths* paper credits Lü for arbitrary characteristic, Amanov–van den Berg–Zuiddam for every field, and Shpilka for explicit algorithms. | arXiv identifiers; the paper's history section |
| 26 Oct 2026 | Local smoothing and "ETH is false" manuscripts released. | [H] |
| 20 Nov 2026 | Alpöge releases a formal proof of the Riemann hypothesis found with Claude. Later shortened by Sernau and collaborators. | [E] |
| 23 Nov 2026 | *VP and VNP are different* released; the result is dated 6 November. | [H] |

## Euclidean tensor geometry

| Date | Event | Source |
|---|---|---|
| 24 Nov 2026 | Seven manuscripts on Euclidean tensor geometry (family 379), including *Euclidean geometry in the asymptotic spectrum of tensors* and *The matrix multiplication exponent is nine fourths* (the matching lower bound). Also strongly polynomial linear programming (family 380). | [H] |
| late Nov 2026 | The lower-bound proof is described in the press as not yet fully verified. The repository's formalization notes list ω = 9/4 as covered in Lean. | press (unconfirmed here); formalization notes for family 379 |
| 4 Dec 2026 | Six manuscripts on exotic four-spheres (family 381). No stated use of the tensor theory. | [H] |
| 7 Dec 2026 | Alpöge announces further results with Claude on problems later covered by families 383 and 384, sharing formal statements only. | [H] |

## Arithmetic tensor geometry

| Date | Event | Source |
|---|---|---|
| 11 Dec 2026 | Date printed on *Arithmetic tensor geometry* and eleven companion manuscripts. | [P] |
| 12 Dec 2026 | Those twelve manuscripts released: transcendence (family 382), Diophantine problems (383), the extended Riemann hypothesis (384). The release notes say the family builds on the November Euclidean theory. | [H] |
| 13 Dec 2026 | Eto's 38-page introduction posted. Reports compiling the Lean development and checking its axioms independently. | [P] |
| 14 Dec 2026 | Four more manuscripts (family 385): Beal's conjecture, Erdős–Mollin–Walsh, *Simultaneous adelic comparison*, *Absolute spectral height inequalities*. | [H] |
| 14 Dec 2026 | Feng's arXiv paper and Holmstrom's PeakMath note posted. | [P] |
| mid Dec 2026 | Gunter's exact-arithmetic reconstruction posted; it recomputes the d = 25 threshold. | [P] (page shows "December 2026", no day) |
| mid Dec 2026 | Scientific American reports that outside mathematicians have verified some of the December proofs, Schanuel's among them, and found possibly fixable bugs in certain others. | [SA] |

**A note on 11 versus 12 December.** Sources disagree on the date of the main release. The manuscripts are dated 11 December; the repository's history lists them under 12 December. Both are correct for what they describe.

## This book

| Date | Event | Source |
|---|---|---|
| 15 Dec 2026 | First chapters of *What Survives Transformation?* committed. | repository log |
| 16 Dec 2026 | Volume II reaches chapter 10. | repository log |
| 17 Dec 2026 | Volume I review draft 0.55; licences added (CC BY 4.0 for text, MIT for code); Volume II reaches chapter 23 in reader draft 0.23a. Wiki opened. | repository log |
| 17 Dec 2026 | Volume II reader draft 0.57: chapters 24–57 added in one commit, including the first statement in the book of the adelic comparison theorem (ch. 31) and of the two-error bound in full (ch. 47). | repository log |
| 17 Dec 2026 | Drafts 0.57a and 0.57b correct Chapter 54 and connect Chapters 31 and 46. A research note (issue 23) proves a two-sided volume identity, a complementary capacity formula and exact local capacities for two formats. Draft 0.75a adds Parts VII and VIII (Chapters 58–75), including a product formula for the capacity of a binary cube (Results 75.1 and 75.2). | repository log; issue 23 |
| 14–15 Dec 2026 | Baiying Liu posts an alternative proof of the extended Riemann hypothesis for Dedekind zeta functions that uses the adelic comparison theorem as an input (arXiv 2612.21460). | [[Literature watch]], 18 Dec |
| 18 Dec 2026 | First literature-watch entry; research ledger started. No new release in the source repository since 15 Dec. | [[Literature watch]] |
| 17 Dec 2026 | Volume II reader drafts 0.75a, 0.97a, 0.98 and 0.99 in one day: Parts VII to X (Chapters 58–97), an interlude on graph volume, results numbered and named throughout, and status words on every notes section. Draft 0.99 is 1,684 pages with 118 numbered results and is the released edition. | [[Editions and corrections]] |
| 17 Dec 2026 | Two research notes by the book's author: the sharp listening scale N²/log N for the fourth mean of the shelf 1..N, and a rule for the local cost of a binary cube at every prime. Both reviewed the same day (issues 27 and 28). | [[Research ledger]] |
| 18 Dec 2026 | Literature search for the two notes. The listening scale and its constant are in a preprint of 8 December (Dong, Wang, Zhang and Zhao, arXiv 2612.12677). The cube rule was not found; its orbit count is in Gan and Savin (2014). The constant 12/π² of Result 91.3 is classical. | [[Literature watch]] |
| 18 Dec 2026 | The wiki's series of twelve expositions is complete. | [[Expositions]] |
| 18 Dec 2026 | A second literature check finds a second textbook on the subject, a paper on tensors over rings (Sheshadri, 1 Dec), and a formalization target merged by the Tau Ceti project on 16 Dec. | [[Literature watch]] |
| 18 Dec 2026 | Expositions 13 and 14 published: the comparison theorem for matrices, and the measurements between two fields. | [[Expositions]] |
| 18 Dec 2026 | Both volumes published in a textbook layout for review (617 and 1,088 pages), with numbered sections and equations. A readability review (issue 29) led to section references, full result statements and expanded arguments in Volume II Chapters 58–97. | [[Editions and corrections]] |

## Not on this timeline

We saw a headline dated 15 December saying that Alpöge's further proofs had been released. We have not read anything beyond the headline, so it is not entered above.
