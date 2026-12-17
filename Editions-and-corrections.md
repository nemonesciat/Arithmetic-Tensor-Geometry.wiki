# Editions and corrections

*Last checked: 17 December 2026.*

Which edition contains what, and what has been corrected. When citing the book, give the draft number and the printed page.

## Editions

| Edition | Date | Contents | Where |
|---|---|---|---|
| Volume I, reader draft 0.53 | 15–16 Dec 2026 | First public draft: 44 chapters, 865 pages | [release notes](/blob/main/releases/v0.53.md) |
| Volume I, review draft 0.55 | 17 Dec 2026 | 868 pages. Adds notes pages 866–868 (what we import; a circle before the general law; which bounds do we quote), the general chain rule in Chapter 38, and Chapter 39 in two sections | [REVIEW-055.md](/blob/main/REVIEW-055.md) |
| Volume I, reader draft 0.55a | 17 Dec 2026 | Current | [PDF](/blob/main/First-Course.pdf) |
| Volume II, reader draft 0.23a | 17 Dec 2026 | Chapters 1–23, 476 pages | superseded |
| Volume II, reader draft 0.57 | 17 Dec 2026 | Current. Chapters 1–57 and two interludes, 1,167 pages. Adds 34 chapters in one commit (027a13a), a folder of two reproducible experiments, and a timing program for Chapter 55 | [PDF](/blob/main/volume-ii/Volume-II.pdf) |

**Page numbers move between editions.** Draft 0.53 has 865 pages and 0.55 has 868; a page reference is only good for the draft it names.

## Published and forthcoming

| Material | Status |
|---|---|
| Volume I chapters 1–46, workshops, solutions | Published in 0.55a |
| Volume II chapters 1–57 | Published in 0.57 |
| Triangle-versus-tripod and cut-rank examples | Published, in the Volume II research bibliography, outside the chapters |
| Statement of the adelic comparison theorem for tensors | Published in 0.57, Volume II ch. 31, pages 656–659. Stated and tested on examples; the existence proof is not given |
| Definitions of spectral point, mean width, placed tensor, modular spectral point | Published in 0.57, Volume II ch. 31 |
| Planar theorem and the two-error bound, stated in full | Published in 0.57, Volume II ch. 46–47. Stated as in the manuscript; consequences derived, the estimate itself not proved |
| Glossary, prerequisite map and curriculum for Volume II ch. 24–57 | Not yet written (issue 19) |
| Items on [[Examples for future chapters]] | Proposals only |

## Corrections to the book

| Date | Where | What was wrong | Fixed in |
|---|---|---|---|
| 17 Dec | Vol. I ch. 40, clock figure and text | Three arrows were described as a quarter, half and full turn; the third is three quarters of a turn | [PR 1](/pull/1) |
| 17 Dec | Vol. I ch. 21 | Euclid's lemma was justified by a page that itself relied on it; now cites the identity 1 = up + va | PR 1 |
| 17 Dec | Vol. I ch. 13 | det(UV) = det U × det V was used without proof; the 2 × 2 expansion is now written out | PR 1 |
| 17 Dec | Vol. I ch. 14 | Minkowski's theorem for curved regions was presented as proved; now flagged, with the equality case stated for polygons | PR 1 |
| 17 Dec | Vol. I ch. 25 | An intermediate-value step replaced by the squeeze (1 + 1/n)ⁿ ≤ e ≤ (1 + 1/n)ⁿ⁺¹ | PR 1 |
| 17 Dec | Vol. I ch. 36 | The full theta integral was said to converge for some s; it diverges for every s > 0 | PR 1 |
| 17 Dec | Vol. I ch. 15, 25, 34 | Three wrong cross-references | PR 1 |
| 17 Dec | Vol. I ch. 7, solution 4 | Lower bound for 4 × 4 matrix multiplication restated; later moved to the Alder–Strassen bound on page 868 | PR 1, then draft 0.55 |
| 17 Dec | Vol. I ch. 37 | Symbol J still used for the reflected sum after the rename to S | [PR 13](/pull/13) |
| 17 Dec | Vol. II ch. 18, 22 | Two workshop statements tightened; one wrong page reference | PR 13 |

Structural changes made in response to review (issues 2–10 and 14) are recorded in [REVIEW-055.md](/blob/main/REVIEW-055.md) and in the closed issues.

## A correction to the review

The first review of the book questioned its statement that ω = 9/4, on the basis of knowledge that predated the October and November 2026 results. That doubt was wrong and was withdrawn in [issue 9](/issues/9). It is recorded here because a history of corrections should include the reviewer's.

## Corrections at the source

The research manuscripts have their own correction record in the openai/math [release history](https://github.com/openai/math/blob/main/history.md), including three withdrawals on 7 October 2026. See [[Verification register]].

## Review of draft 0.57 (17 December 2026)

What was done, so a reader knows how far to trust the entries above.

- **Run.** Volume II's check script passes on commit 027a13a, including its link checks; the experiments' six tests pass.
- **Read in full and reworked by hand.** Chapters 31, 46 and 47, the three that state results from the 2026 manuscripts. Every number in their text, workshops and solutions agrees. The inequality on page 977 matches the manuscript's theorem term by term.
- **Read in part.** The first half of Chapter 41 (the null cone theorem).
- **Not read.** The other 30 new chapters, beyond their closing summaries and sources. Those are classical material with standard references; nothing in the summaries is out of line, but that is not a review.
- **Findings.** Issues [18](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/18) (the two accounts of the planar measurement are not connected) and [19](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/19) (glossary, prerequisite map and READMEs still describe 0.23a). Issues 15 and 16 were closed as resolved by Chapter 31.
