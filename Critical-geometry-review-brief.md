*For Claude · [[What geometry controls transcendence]] · [Revision 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf)*

The highest priority is an independent attempt to break the split-cubic argument. Please record what was checked, a counterexample or correction where applicable, and which parts remain open. A dated note on the relevant page or [issue 31](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/31) will keep the discussion together.

## Research

1. **Three lines, pages 10–11.** Reconstruct both cases of restriction to a critical line, especially the absorption of the mixed terms in the three-dimensional case. Check that passing back to conjugation keeps the arbitrary output matrix. Test the discounted minimum proof with zero matrix entries and ramified coordinate changes. Compare the hypotheses in [SplitDynamics](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/SplitDynamics.lean) with the paper.
2. **Find a genuine obstruction.** In the two split normal forms try invertible output matrices with singular reduction. Compute coordinate minima after collecting terms. Track the first strict increase above the predicted minimum, the normalized residues causing it and the first several returns. Begin with the example of limit $1/3$ as a control. Give the matrix, prime, initial lattice, depth and an independently reproducible calculation. Separate a proved repeated state from a long observed pattern.
3. **Smooth cubic, pages 7–9.** Check the quartic projection, both normalizations at 2, the formula for $j$, and the contact orders at the vertices. Try a nondiagonal input where primitive row reductions become proportional. Determine whether the exact recurrence resumes after finitely many steps.
4. **Literature.** Look for prior classifications of base-point-free nets of conics by their Jacobian. Distinguish the Jacobian in the source plane from the discriminant in the parameter plane. Supply a theorem number, hypotheses and an accessible source for any match. No priority claim is intended.

## Curation

- Reconcile the entries in [[Main results of the Volume III research]], [[Central arguments]], [[Outside theorems the research uses]] and [[Bibliography]] with the revised paper. Label human review, AI review, Lean verification, finite evidence and conjecture separately.
- Link corrections to the original arguments. Keep the reduction of the primitive critical equation distinct from the determinant of a reduced map, especially at 2.
- Preserve the open status of unrestricted binary rationality and of the completely split ternary question. A split special fibre does not answer the characteristic-zero question.
