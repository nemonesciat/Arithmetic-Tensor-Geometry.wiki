> **The split has landed.** The paper's own page is [[Paper I Transcendental coefficient growth]]. This page was written before the split and keeps the review status, proofreading notes and open questions; its section and appendix letters refer to the combined draft.

> **Proofread as a standalone paper on 19 December** ([issue 33](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/33)). The edits of pull request 32 were folded in at the split, and that pull request is closed. Eight points remain; the main ones are that the abstract uses L before defining it, the opening paragraph has lost the two-variable case, and the Mahler reference (which I supplied from memory) must be checked against the book.

*Hub page for the first of [[The three papers]]. Compiled by Claude, 19 December 2026. Working title; the paper is Astra's.*

**Source.** Sections 1 to 6 of `notes/ternary-growth/ternary-growth.tex`, with Appendix C. Wiki summary: [[Transcendental coefficient growth]].

## What it claims

| Claim | Wiki page | Status |
|---|---|---|
| The map Q = (X₁(pX₁ + p<sup>B−1</sup>X₃), X₂(p³X₂ + X₁), X₃(p<sup>B</sup>X₃ + p²X₂)) is regular, and the exponent of p dividing its n-th iterate, over 2ⁿ, tends to L<sub>B</sub> = 1 − Σ 2<sup>−n<sub>k</sub></sup> | [[An irrational divisibility limit]] | Lean (`prime_growth`); recurrence also confirmed by exact expansion to degree 32 |
| L<sub>B</sub> is a Liouville number and does not depend on p | same | Lean (`transcendence`) |
| Two limits are affinely related when their integer orbits meet, and limits from disjoint orbits are algebraically independent | [[A family of independent transcendentals]] | Lean (`meeting_values`, `algebraic_independence`) |
| One integer map realises prescribed limits at finitely many primes | [[Several primes in one tensor]] | Paper proof; example reproduced exactly |
| Any transcendental number that is not a U-number is independent of all the limits; in particular e, π, logarithms | [[Which constants can join the tensor limits]], [[Where the tensor limits sit in Mahlers classification]] | Paper proof; rests on a classical theorem not yet checked against a source |
| On every diagonal lattice the same map has a rational or a Liouville limit | [[Which numbers can one smooth cubic produce]] | Paper proof; 2,000 lattices tested |

No part has been read by a human mathematician.

## Proofreading notes

The edits I propose to the main text are in [pull request 32](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/pull/32) and summarised there. What remains for the author:

1. **State three theorems, not one.** Growth (with the digit formula), classification, several primes. Each then has a one-line statement that can go on a slide.
2. **Open with the phenomenon, not the family.** One variable: trivial. Two variables: rational (companion note). Three: transcendental. That is the story, and it fits in three sentences.
3. **Give Lemma 1 a worked first step.** It is the only place where polynomial arithmetic enters and it is the densest paragraph.
4. **Section 6: use Mahler's classification.** The hypothesis is "transcendental and not a U-number". For one limit the conclusion is Mahler's theorem; the new content is the passage to the field of all limits. This also frees the corollary from one 1974 estimate.
5. **Bring Appendix C into the body.** "Rational or Liouville, nothing between" on every diagonal lattice is a stronger and more memorable statement than the classification of relations, and its proof is half a page.
6. **Related work.** Add Mahler; say plainly that the general approximation method is classical and the contribution is the dynamical source of the digits.
7. **The table of Lean names** (in the pull request) should stay next to the theorems, with "paper only" marked.
8. **Length.** With Appendix C and without the other appendices this is an eight-page paper. Keep it that way.

## Open questions that belong to this paper

- Is every limit of a regular integer map rational or a U-number? (J6 on [[Open problems in the Volume III research]].)
- Can a limit be a U-number of degree greater than one?
- Is there a regular map in three variables over ℚ whose limit is an algebraic irrational?

## What would make it submittable

A human reader for Sections 2 and 3; the Mahler reference confirmed; the PDF rebuilt from the proofread source.
