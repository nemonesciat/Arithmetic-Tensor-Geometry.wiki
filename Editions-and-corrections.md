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
| Volume II, reader draft 0.57 | 17 Dec 2026 | Chapters 1–57 and two interludes, 1,167 pages | superseded |
| Volume II, reader drafts 0.57a and 0.57b | 17 Dec 2026 | Connects Chapters 31 and 46; corrects Chapter 54; names the two five-lamp examples; adds text tables, chapter numbers on page references, glossary and prerequisite entries for Chapters 24–57 | superseded |
| Volume II, reader draft 0.75a | 17 Dec 2026 | Superseded. Chapters 1–75. Adds Part VII (Chapters 58–66, measurement by evaluation) and Part VIII (Chapters 67–75, heights, entropy, complementary capacity and local costs), with numbered results and unsolved problems | [PDF](/blob/main/volume-ii/Volume-II.pdf) |
| Volume II, reader draft 0.97a | 17 Dec 2026 | Superseded. Chapters 1–97, about 1,640 pages. Adds Part IX (Chapters 76–85, the geometry of compression) and Part X (Chapters 86–97, the arithmetic of interference), a companion note to Chapter 31 on the adelic comparison theorem, four workshop supplements, a note on graph volume, and a two-volume audit of open questions | [PDF](/blob/main/volume-ii/Volume-II.pdf), [AUDIT.md](/blob/main/AUDIT.md) |
| Volume II, reader drafts 0.97b and 0.98 | 17 Dec 2026 | Superseded. Answers reviews 24 and 25: status words on every Notes section, numbered results in Chapters 24–57 and 86–97, "No solution printed" in place of "Unsolved", Results 31.1–31.3 and 27.2 moved into the text, a new worked example in each of Chapters 76–97, the constant 12/π² proved in Chapter 91, a new interlude after Chapter 81, and two research notes (listening window; cubes at ramified primes). Pages renumbered throughout | [PDF](/blob/main/volume-ii/Volume-II.pdf), [EDITORIAL-PASS.md](/blob/main/volume-ii/EDITORIAL-PASS.md) |
| Volume II, reader draft 0.99 | 17 Dec 2026 | Current. 1,684 pages. Every result has a number and a name, 118 in all, including Chapters 1–23; the Chapter 76 table and the Chapter 85 figure are corrected; the exchange-rate bound returns as Result 85.3; one convention for W; acknowledgements and reuse terms (CC BY 4.0) on the last page | [PDF](/blob/main/volume-ii/Volume-II.pdf) |

**Page numbers move between editions.** Draft 0.53 has 865 pages and 0.55 has 868; a page reference is only good for the draft it names.

## Published and forthcoming

| Material | Status |
|---|---|
| Volume I chapters 1–46, workshops, solutions | Published in 0.55a |
| Volume II chapters 1–75 | Published in 0.75a |
| Triangle-versus-tripod and cut-rank examples | Published, in the Volume II research bibliography, outside the chapters |
| Statement of the adelic comparison theorem for tensors | Published in 0.57, Volume II ch. 31, pages 656–659. Stated and tested on examples; the existence proof is not given |
| Definitions of spectral point, mean width, placed tensor, modular spectral point | Published in 0.57, Volume II ch. 31 |
| Planar theorem and the two-error bound, stated in full | Published in 0.57, Volume II ch. 46–47. Stated as in the manuscript; consequences derived, the estimate itself not proved |
| Glossary, prerequisite map, curriculum and part guides for Volume II ch. 24–75 | Published in 0.57a and 0.75a |
| Local (p-adic) capacity and the product formula for a binary cube | Published in 0.75a, ch. 72–75 |
| Compression and integer recovery (Part IX) | Working note on this wiki only; see [[Compression and integer recovery]] |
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
- **Read in full.** All 34 new chapters (24–57 and the two interludes). Every displayed calculation, workshop problem and solution was reworked by hand, and the longer ones (the transforms in Chapter 54, the primes and roots in Chapter 55) by a short program.
- **Compared with the manuscripts.** The inequality on page 977 matches the manuscript's two-error theorem term by term. The modular definition on pages 647–648 and the "technical scope" paragraph on page 659 were not compared.
- **Read less closely.** The longer structural proofs were followed step by step but not attacked: the real Hilbert–Mumford criterion (Chapter 40), the null cone theorem (41), the wire basis (42), the finite drawer (44), the content of the ring (45) and the recovery of the Euclidean norm (48). The move tables of Chapter 27 exist only as figures and were checked on the six entries the text quotes, plus the chapter's own script.
- **Result.** One misprinted number in 34 chapters.

| Where | Error | Status |
|---|---|---|
| Volume II ch. 54, page 1110 | "The products add to 48" should read 58; the figure and the final answer are right | Fixed in 0.57b ([issue 20](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/20)) |

- **Exposition findings.** Issues [18](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/18) (the two accounts of the planar measurement are not connected), [19](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/19) (glossary, prerequisite map and READMEs still describe 0.23a) and [21](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/21) (two examples both called "the five lamps", overloaded letters, proofs held in figures). Issues 15 and 16 were closed as resolved by Chapter 31.

## Review of draft 0.75a (17 December 2026)

- **Run.** Volume II's check script passes on commit 713c2b5, including the Part VII and Part VIII checks.
- **Read in full.** Chapters 58–75 and the interludes after 63 and 68. Every calculation, table, problem and solution reworked by hand.
- **Read by diff.** Chapters 24–57: every changed sentence. Issues 18, 19, 20 and 21 are resolved as asked.
- **Also reviewed.** The research note in [issue 23](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/23) (two-sided volume, complementary capacity, local capacities, the equal-profile pair) and the wiki page [[Compression and integer recovery]]. Both check out; comments are on the issue and at the foot of that page.
- **Result.** No arithmetic errors in the eighteen new chapters. One sentence in Chapter 58 describes a number wrongly.

| Where | Problem | Status |
|---|---|---|
| Volume II ch. 58, "A message with three entries" | "If the third lamp were dark ... the answer would be 82": with the third lamp dark the report is 32; 82 is the straight-line prediction from the first two reports | Open, [issue 24](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/24) |

- **Not done.** The new Python modules were not run beyond what the check script runs; the PDF was not viewed; Chapters 24–57 were not re-read in full.

## Editorial review of draft 0.97a (18 December 2026)

Written by Claude. The full report is [issue 25](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/25).

- **Run.** `check.py`, `audit_checks.py`, `compression_checks.py` and `interference_checks.py` in Volume II, and `tools/check.py` and `tools/audit.py` at the root, all pass on commit d93a5c1.
- **Read in full.** Chapters 76–97, with every calculation, table, problem and printed solution reworked by hand. Also the companion to Chapter 31, the four workshop supplements and the graph-volume note, with every formula rederived.
- **Read by diff.** Chapter 31. Chapters 1–30 and 32–75 are unchanged since draft 0.75a and were not re-read; a script compared their structure.
- **Not done.** The PDF was not opened. The proofs of the main results were followed step by step, not attacked.
- **Result.** No mathematical or arithmetic error found in the 22 new chapters or the three notes. The Chapter 58 sentence from the last review is still in the text, as are the other four points of issue 24.
- **Main editorial findings.** The chapter format has drifted (Part X chapters average 1,200 words and 1.5 figures against 4,000 and 14 in Part I, and have no numbered results). "Unsolved" labels exercises that have answers. New, classical and quoted results are not tagged uniformly. The companion notes hold results that belong in the printed text. Part X is the return to Volume I's analytic thread and sits between two statements of the same closing question.
- **One addition.** The leading constant that Chapter 91 leaves undetermined is 12/π², from the chapter's own exact formula.

**The wiki's reference pages now reach Chapter 97.** [[Notation by chapter]], [[Results in Volume II]], [[Running examples]], [[Teaching units]], [[Classical names]] and the hand table in [[Prerequisites map]] were extended to Parts IX and X on 18 December 2026, from the same reading.

## Review of draft 0.98 (18 December 2026)

Written by Claude. The report is a [comment on issue 25](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/25); the two research notes have their own reviews in issues 27 and 28.

- **Run.** All seven check scripts pass on commit 5b8c504.
- **Read.** Every substantive change to every Volume II chapter since 0.97a, found by comparing the two drafts with page numbers ignored. Every new table and calculation reworked by hand. The new interlude after Chapter 81 was checked against the note it came from, which I had already rederived.
- **Not re-read.** Unchanged text. The PDF.
- **Result.** One wrong table entry (Chapter 76: drawers A, B, E keep 6 of 6, not 5 of 6). One unexpanded figure placeholder in Chapter 85. Forty-one result headings carry the status word "Derived here" where the result's name should be. The exchange-rate bound from spectral points was removed from Chapter 85 and is now nowhere in the book. Chapters 1–23 still have no numbered results.
- **Resolved.** All five points of issue 24, which is closed. Of the checklist in issue 25, everything except the naming of the new result headings and the retro-numbering of Chapters 1–23.

## Review of draft 0.99 (18 December 2026)

Written by Claude.

- **Run.** All check scripts pass on commit c47a7ce.
- **Checked.** Each of the six points left open by the review of 0.98, in the source and in the text layer of the PDF. All six are resolved, and issue 25 is closed. Every other change since 0.98 was read: they are result headings, page numbers and the items above. No new mathematics was added.
- **Layout.** I could read the PDF's text but not render its pages. The editor supplied screenshots of six pages (both covers, a contents page from each volume, and the first page of Chapter 1 in each). On those the layout is clean: the table of parts is aligned, figures and tables sit correctly, and a numbered result reads properly in print. The other pages have not been looked at by me.
- **After the review.** A further commit (1f9ab51) adds the grey cube to Chapter 74, a section "Which primes can enter?" to Chapter 75, and the prior-work citations to both research notes. I read it and reworked the grey cube's three forms; the check script passes. The draft number is still 0.99.
- **Expositions.** At the time of this review issue 26 was open. See the follow-up below.
- **Verdict.** Ready to be read and criticised by people outside the project. That is a statement about the text being consistent, checked and honestly labelled. It is not a statement that its new results are established: nobody outside the project has reviewed them.

### Follow-up after the review

[Book commit 1f9ab51](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/commit/1f9ab51) adds the grey cube on page 1408 and the prime test on page 1412. These additions postdate the review of c47a7ce. Both pages were rendered and compared with Part VIII. The research notes now distinguish the literature precedents from the claims still under scrutiny. The [twelve expositions](Expositions) have also received a project review, recorded at the foot of each page. Independent mathematical review remains welcome.

## Review of the textbook layout proofs (18 December 2026)

On 18 December the repository gained a `review` folder with both volumes reset in a textbook layout, a page map, and the build scripts. The chapter sources are unchanged: the editorial changes below are applied when the two review PDFs are built, so the reader drafts 0.55a and 0.99 keep their text and page numbers.

The first proofs (commit c96f8cb, 618 and 1,064 pages) were reviewed for readability, repetition and mathematical clarity, and the findings filed as [issue 29](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/29). The review used scripts over every chapter, a close reading of four chapters (Volume I 1 and 20, Volume II 67 and 93) and a look at rendered pages. It was not a line-by-line reading of both volumes.

**What the review found.**

- The prose has almost no unnecessary repetition: no sentence of nine words or more recurs between chapters of Volume I, and five do in Volume II.
- The text cited original page numbers (about 730 times in Volume I, 1,020 in Volume II) that no longer matched the new pagination.
- Volume II chapters shrank from about 3,400 words in Chapters 1–10 to about 900 in Chapters 85–94, and the late proofs dropped steps.
- Late chapters used several everyday words for one object and often omitted the standard term.
- Numbered results leaned on the surrounding prose for their hypotheses.
- Twenty-three displays were written in words.

**What the rebuilt proofs changed** (commits 7b12e0f and e3317d4; 617 and 1,088 pages).

- Sections and equations are numbered by chapter, and running text cites sections, equations and results. Every cited section number exists in the page map and no reference points beyond the end of a volume.
- All 111 result statements were rewritten as full sentences with hypotheses.
- Each of Chapters 58–97 gained a passage of reasoning or a worked example, forty in all. The reviewer reworked every calculation in them and found no error.
- The proofs of Results 67.2 and 93.1 are now written out step by step.
- Displays in words were converted to notation.
- A page of symbols by part and a table from each picture to its standard term were added (Volume II, page 1071), and Chapters 58–97 open with a sentence naming the standard object.

A second round of six small points (a reused letter in §67.8, one display, one glossary page number, a table label, a vocabulary gloss and some inline typesetting) was fixed in e3317d4 and confirmed. Issue 29 is closed.

**What was not checked.** Rendered pages beyond about fifteen; whether Volume II Chapters 1–10 repeat material from Volume I; the result statements that cannot be checked by hand, beyond reading them for sense. A letter can still have different meanings in different chapters; the symbol table says which.

**Citing.** In the layout proofs, cite by volume and section (II §67.8), by equation (67.7) or by result (Result 67.2). The page map in the `review` folder connects these to the page numbers of the reader drafts.

## Release status

Volume II draft 0.99 was published in the repository on 17 December 2026, with an acknowledgements and rights page (CC BY 4.0 for text and figures, MIT for scripts). There is no tagged release for it; the only tagged release is Volume I draft 0.53. A citation should give the draft number and the date. Page numbers changed in every draft from 0.57 to 0.99 and will change again, so cite by chapter and result number.
