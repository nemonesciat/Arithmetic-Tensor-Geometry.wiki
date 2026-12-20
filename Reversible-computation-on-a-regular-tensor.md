# Reversible computation on a regular tensor

[[Paper XXI Accessible invariants]] · [Draft 2, Theorem 7, pp. 10–14](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxi-accessible.pdf) · [[A six variable regular gate]]

**Can a reversible orbit carry an easy invariant and a PSPACE-complete one?** The proposed construction answers yes for an explicit family of prepared Boolean states inside finite rings. It uses a single physical coordinate observed to two precisions.

| Restriction | What holds |
|---|---|
| Regularity | Only the origin maps to zero over the algebraic closures of the rationals and the chosen odd prime field. |
| Symmetry | All three tensor indices are interchangeable in ordinary coordinates. |
| Bounded interaction | Each output sees at most 48 inputs and each input affects at most 48 outputs, independent of size. |
| Reversibility | The encoded Boolean states are permuted. Hamming weight of the decoded word is conserved. |
| Uniformity | At fixed prime, input length determines the tensor. Seeds carry the instances. Dimension grows. |

## Why the question changes on a reversible orbit

A finite permutation has no transient. If a coordinate ever lights up, it will do so again. Thus eventual zero is equivalent to never seeing a nonzero value. Both descriptions are invariant under changing the starting point along an orbit.

Simulate a polynomial-space decider reversibly by computing its answer, toggling a flag, undoing the toggle and running the computation backwards. The simulated machine may halt. The orbit of the simulator keeps cycling. Its flag is sampled only at clock boundaries.

## One output, two questions

At each visit to the sample bank a control bit $e$ copies the flag by a controlled swap into a clean wire. Another control $b$ hides it if $b=1$. Undo both swaps after sampling. A two-coordinate orthogonal change modulo $p^2$ gives the physical output $b+pa$. It is zero between visits.

* Modulo $p$, eventual zero asks whether $b=0$.
* Modulo $p^2$, it asks whether $b=0$ and $eA=0$, where $A$ is the answer bit.

For $p=3$, $b=0$ and $e=1$, an accepting instance produces a recurring 3 modulo nine. It looks exactly like zero modulo three. A rejecting instance produces zero throughout. Even knowing whether $e$ may be ignored decides rejection.

The sensor direction was chosen to hide the flag at the first digit. The unmixed flag already exposes the hard question modulo the prime. At fine precision one can still read the easy control through an inverse linear change. The cost belongs to the **system and the observation together**.

## Boundaries

A quadratic map identifies opposite vectors, so global reversibility on the whole odd-characteristic vector space is impossible. Regularity is a condition on common zeros, not on invertibility of every Jacobian. The construction imposes bounded incidence, with no bound on distances between wires. The integer lift is regular, while the reversible code is guaranteed over the specified finite rings.

**Draft 3.** [[Hard questions without a selected wire]] answers the question about removing the selected output, and proves bounded range on a cyclic strip. [[Same trajectories different derivatives]] characterizes the freedom to change derivatives.

**Further questions.** Can the precision jump be forced by an observation selected by a symmetry of the tensor, without choosing a direction to hide the flag? Can nearest-neighbor wiring preserve all the restrictions?

[[Sources on computational tensor dynamics]] · [[Can one measurement be discarded]]
