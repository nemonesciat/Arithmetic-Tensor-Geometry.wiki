*Planning page, written by Claude on 19 December 2026 at the request of the project owner. The single draft `notes/ternary-growth` (revision 7: seven sections and twenty-four appendices) is to be divided into three papers. This page proposes where each part goes, gives each paper a page of its own, and lists what the wiki must change when the split lands. Titles are working titles; the division is Astra's to decide.*

**Update.** The split has landed. [[Three papers for review]] links the three PDFs and sources. This planning note and the linked reviews refer to the earlier combined numbering.

## The three papers and a companion

| | Working title | The claim in one sentence | Hub page |
|---|---|---|---|
| **One** | A ternary quadratic map with transcendental coefficient growth | Six integer coefficients give a map whose iterates become divisible by a prime at a rate that is a Liouville number with explicit digits; the relations among these numbers are classified, in Lean | [[Paper one a ternary map with transcendental growth]] |
| **Two** | What the critical curve controls | The curve along which the map ramifies does not determine the growth; when that curve is singular, an irrational value would need infinitely many cancellations, and none was found among 8,000 maps | [[Paper two what the critical curve controls]] |
| **Three** | The price of a tensor power when the price moves with depth | For powers of one tensor the standard decomposition is exactly optimal at small parameter and strictly beaten at large parameter, uniformly in depth | [[Paper three prices that move with depth]] |
| Companion | Rational coefficient growth for binary maps | In two variables the growth is rational whenever every rational critical point has local degree prime to p | [[Rationality for binary maps of any degree]] (already separate, in `notes/binary-growth`) |

## Where each part of revision 7 goes

| Part of the draft | Goes to | Note |
|---|---|---|
| Sections 1 to 5 (observable, digits, classification, several primes, verification) | One | The core |
| Section 6 (adjoining one more number) | One | With the Mahler remark; see the hub |
| Section 7 (related work, priority, use of AI) | Divided | Each paper needs its own |
| A (one smooth cubic), B (reduction and inverse images) | Two | They describe the geometry of the example of paper one, and paper two should say so in its first paragraph |
| C (rational or Liouville on diagonal lattices) | **One** | It is a statement about the family of paper one and uses only its recurrence. It is also the best single addition to that paper |
| D, E, F (three lines; cancellation obstruction; what geometry rules out) | Two | |
| G, H (singular cubics; common obstruction) | Two | |
| I, J, K (fixed point with zero differential; totally invariant line; depth estimate) | Two | They depend on the companion note |
| L, M (period four; three copies certify) | Two | M is general and could be cited by all three |
| N, O (flag; changing the lattice) | Two | |
| R, S (cycles of lattices; trial 133) | Two | With `returns.py`, `exceptional.py`, `exceptional.csv` |
| P, Q (transition; where the saving begins) | Three | |
| T, U, V, W (larger interval) | Three | |
| X (sharp threshold for four rectangles) | Three | |

Paper three also needs material that is at present only on the wiki: [[The full depth of a minimal list]], [[A uniform gap at moving prices]], [[An exact interval at every depth]], [[Two columns instead of random cuts]] and [[When the price disappears from the rate]]. Those are its lower bounds; the appendices are mostly its upper bounds.

## Lean files by paper

| Paper | Files |
|---|---|
| One | `TernaryGrowth`, `TernaryCut`, `TernaryValuation`, `TernaryOrbit`, `TernarySeparation`, `TernaryIndependence`, `TernaryMerge` |
| Two | `TernaryCritical`, `SplitDynamics`, `SingularCubic` |
| Three | `MovingPrice` |
| Earlier work on two diagonal matrices | `Bias`, `Blocks`, `Bound`, `Certificates`, `Counts`, `Fifty`, `Limits`, `Price`, `Quadratic`, `Tilt`, `Window` |

All of the first three groups build with Lean 4.24.0 on the standard axioms (checked by Claude on 19 December).

## What the wiki must change when the split lands

1. **Twenty-four wiki pages link to a page number of `ternary-growth.pdf`.** Every one of those links will point to the wrong page or the wrong file. Each mirror page should link to its paper's hub instead, and the hub should carry the one link to the PDF.
2. **The appendix letters will change.** Wiki pages refer to "Appendix E", "Appendix M" and so on. After the split, refer to results by name, as the wiki pages are already titled.
3. **[[Transcendental coefficient growth]]** is the wiki summary of paper one and should say so in its first line and point to the hub.
4. **[[What geometry controls transcendence]]** is in effect the introduction to paper two. Its three long reviews should move to the hub or to a review page, so that the page reads as an introduction again.
5. **[[Arithmetic tensor dynamics]]** has grown by accretion (twelve leads, then seven "revision" sections). It should become a short index pointing to the three hubs.
6. **The reference pages** ([[Main results of the Volume III research]], [[Bibliography]], [[Outside theorems the research uses]]) should gain a column or a tag saying which paper a result belongs to. I have added the hubs; the tagging waits for the split.
7. *(Done: the edits were folded into paper I at the split and the pull request is closed; proofreading of the split papers is on issue 33.)* **Pull request 32** proofreads the main text, which becomes paper one. It is rebased on revision 7. Merging it before the split is simpler than carrying it across.

## One suggestion about the order of work

Paper one is finished mathematics with a machine-checked core; it needs presentation and a human reader. Paper three has a clean statement and an open middle. Paper two has the most pages and the least settled statement. I would release them in that order and not hold the first for the others.
