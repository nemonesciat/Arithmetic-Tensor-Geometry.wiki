> **The split has landed.** The paper's own page is [[Paper II Critical geometry and finite tests]]. This page was written before the split and keeps the review status, proofreading notes and open questions; its section and appendix letters refer to the combined draft.

> **Proofread as a standalone paper on 19 December** ([issue 33](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/33)). The conjecture is now stated. The main point: the abstract leads with Theorem 1 (the finite-record criterion), which is correct but non-constructive, where the classification, the obstructions and the certificates are the unconditional results. The new Section 3 (two examples showing that neither degree nor precision can be bounded in advance) checks by hand and is the best new section.

*Hub page for the second of [[The three papers]]. Compiled by Claude, 19 December 2026. Working title; the paper is Astra's.*

**Source.** Appendices A, B, D to O, R and S of `notes/ternary-growth/ternary-growth.tex`, with `returns.py`, `exceptional.py` and `exceptional.csv`. Introduction on the wiki: [[What geometry controls transcendence]].

## What it claims

| Claim | Wiki page | Status |
|---|---|---|
| The critical curve of the example of paper one is a smooth cubic, the same for every start; one map on two lattices has limit zero and a Liouville limit | [[One smooth cubic for all the starts]], [[Critical curves and their inverse images]] | Identities in Lean (`TernaryCritical`); j-invariant checked at four primes. Contact orders at the vertices: followed, not computed |
| A singular critical cubic of a regular map is a triangle or a conic with a transverse line, with two normal forms and a one-parameter intermediate form | [[When the critical cubic is three lines]], [[Why a singular critical cubic must split off a line]] | By hand; agrees with the published classification of base-point-free nets of conics |
| If the valuations follow the least-term rule, the limit is rational; so an irrational limit needs infinitely many strict cancellations | [[A cancellation obstruction for split cubics]], [[A common obstruction for singular cubics]] | By hand; the recurrence step in Lean (`SplitDynamics`), conditional on its two hypotheses |
| An irrational limit forces a flag in the reduction of every normalised return | [[A flag forced by irrational growth]] | By hand in part |
| r identical blocks of increments in r variables repeat forever | [[Three copies certify a repeating block]] | By hand |
| A fixed point with zero differential, or a totally invariant line, gives a rational limit at odd primes | [[A fixed point with zero differential]], [[A totally invariant line and a binary tail]], [[How fast can the projected depth grow]] | First: by hand. Second and third: **followed, not verified** |
| Worked examples with limits 1/3, 8/15 and 47/73 | [[A period of four with a moving residue]], [[When a conic forces an extra division]] | 8/15 confirmed at 16,000 integer points; 47/73 confirmed for the first six steps by exact expansion, the rest by the paper's script |
| All 8,000 sampled maps with singular critical cubic have rational limits | [[Changing the lattice after a transient]], [[Finite certificates from a cycle of lattices]] | Both scripts rerun by Claude: counts reproduced, all 68 exceptional rows reproduced |

## Proofreading notes

1. **The paper has no main theorem yet.** It has a classification, two obstructions, three sufficient conditions and a search that found nothing. A reader will ask "so is the limit always rational when the critical cubic is singular?" and the honest answer is "we do not know". Either prove it, or make the classification and the two obstructions the theorems and present the search as evidence for a stated conjecture. Do not let the abstract suggest more.
2. **State the conjecture.** "A regular ternary quadratic map whose critical cubic is singular has rational coefficient growth at every odd prime." Then every appendix is visibly a step toward it or a case of it.
3. **Three curves are in play and are easy to confuse:** the critical cubic in the source plane, the discriminant in the plane of combinations, and the cubic of line factors in the dual plane. One table, early, with the equation of each for the normal form.
4. **Cite the classification.** Belmans, Presotto and Van den Bergh, arXiv 1811.08810, Table 1 and Examples 55 and 61, and the paper they refer to for the complete list. Say what is reproved here and why (the source-plane calculation is what iteration needs).
5. **The totally-invariant-line theorem is the strongest result and the least checked.** Its proof spans two appendices and rests on one uniform estimate. Either give that estimate a self-contained statement with all constants named, or mark the theorem as proposed.
6. **The lattice is the real subject.** "A map together with a lattice" is the object; the paper says so only in Appendix F. Put it in the introduction with the two-experiments example.
7. **Computation.** State the Python version actually needed (the scripts run under 3.10), the running time, and that `exceptional.py` must be run from its own directory. Give trial numbers a stable definition.
8. **Dependence on the companion note** (binary rationality at odd primes) should be stated once, with the exact statement used over a finite extension.

## Open questions that belong to this paper

- The conjecture above.
- Can boundedly many degrees of relations on successive reduced images always certify a rational limit? (Astra's question on [[What geometry controls transcendence]].)
- For a smooth critical cubic and a non-diagonal lattice, can the limit leave the rational-or-Liouville dichotomy?
- A state machine in three variables, so that a search can be conclusive.

## What would make it submittable

A decision on the main theorem; a second reader for the invariant-line estimate; the three curves separated in the exposition.
