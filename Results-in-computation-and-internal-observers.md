[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

**What can observers discover about the laws of their world?** XXI separates computational tasks. XXII and XXIII compare experiments. XXIV prices shared memory. XXV and XXVI ask how to reconstruct a law with and without a cost oracle. For XXVII–XXXII see [[From internal observation to arithmetic]].

[Paper XXI](#paper-xxi) · [Paper XXII](#paper-xxii) · [Paper XXIII](#paper-xxiii) · [Paper XXIV](#paper-xxiv) · [Paper XXV](#paper-xxv) · [Paper XXVI](#paper-xxvi) · [Paper XXVII](#paper-xxvii) · [Paper XXVIII](#paper-xxviii) · [Paper XXIX](#paper-xxix) · [Paper XXX](#paper-xxx) · [Paper XXXI](#paper-xxxi) · [Paper XXXII](#paper-xxxii)

A Lean link identifies a supporting declaration. It may prove only one step under additional hypotheses. A dash means no specific declaration is mapped here. Use the statement link for the full hypotheses, and check the paper guide for the limits of formalization.

## Paper XXI

**Which invariants can we compute?**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XXI-Accessible-invariants) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/accessible.py)

**Lean companions** · [`Accessible`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#accessible) · [`ReversibleGate`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#reversiblegate) · [`OrbitGeometry`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#orbitgeometry)

The gate algebra and sensor identities support the reductions. A Lean gate identity alone does not establish a complexity classification.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L65-L67) | Polynomial time at fixed dimension | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L74-L76) | Dyadic state prediction at binary time | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L102-L104) | A coNP-complete dyadic decision problem | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L127-L129) | PSPACE completeness at odd primes | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L154-L156) | Hardness of deciding the cost of one more digit | — |
| [Proposition (line 181)](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L181) | Exact linear observation cost from translation invariance | [`invariant`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Accessible.lean#L8) |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L204-L210) | The limiting sensor preserves valuation differences | — |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L245-L253) | Reversible computation with regular symmetric tensors | [`swapOnBits`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/ReversibleGate.lean#L90) |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxi-accessible.tex#L364-L373) | Equal encoded dynamics with different rank sets | — |

## Paper XXII

**The geometry beyond an orbit**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XXII-The-geometry-beyond-an-orbit) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/transverse.py) · [Recording ring](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/internal_record.py)

**Lean companions** · [`Transverse`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#transverse) · [`InternalRecord`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#internalrecord)

The circuit induction and response identities have formal checks. The geometry and complexity bounds require the manuscript.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L52-L58) | When internal transcripts agree | [`inside`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Transverse.lean#L8) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L77-L83) | The nonregular hypersurface in an extension fibre | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L116-L123) | Minimum directions needed to leave the subspace | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L146-L158) | A computational distinction at high order | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L228-L230) | A fixed local translation-invariant rule | — |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L272-L279) | A symmetric quadratic ring recording its law | [`circuit`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/InternalRecord.lean#L10) |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L310-L316) | The first returning signal at exponential order | — |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxii-beyond.tex#L367-L373) | The obstruction survives repeated additive kicks | — |

## Paper XXIII

**Can internal observers tell two worlds apart?**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XXIII-Can-internal-observers-tell-two-worlds-apart) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/local_worlds.py) · [Joint masks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/joint_selection.py) · [Depth checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/diagram_cost.py)

**Lean companions** · [`LocalWorlds`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#localworlds) · [`JointSelection`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#jointselection) · [`DiagramCost`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#diagramcost)

The packing result assumes the valuation and support inequalities. The manuscript supplies the lattice and counting arguments.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L84-L86) | Indistinguishable local transcripts and distinct integral orders | [`parity`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/LocalWorlds.lean#L20) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L103-L109) | Finite instruments and matched evolution | [`transfer`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/LocalWorlds.lean#L71) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L131-L133) | A common calibrated component separates the pair | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L150-L152) | Every proper calibrated view can agree | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L172-L177) | A sharp modular height gap | [`starHeight`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/LocalWorlds.lean#L104) |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L213-L220) | Exact rank versus denominator in the star example | [`starSingleton`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/LocalWorlds.lean#L119) |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L302-L308) | Graph bound for the critical exponent | [`cut`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/LocalWorlds.lean#L123) |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L324-L331) | Supporting lines for the closed price region | — |
| [Theorem 9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L350-L362) | Optimal two-copy selection at the 70 threshold | [`maskPrice`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/JointSelection.lean#L66) · [`strict`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/JointSelection.lean#L69) |
| [Theorem 10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L479-L485) | Singles and pairs suffice at every depth | [`packing`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/DiagramCost.lean#L8) |
| [Theorem 11](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiii-local.tex#L532-L539) | Equal-correlation noise and the next pair threshold | [`nextPair`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/DiagramCost.lean#L160) · [`noiseThreshold`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/DiagramCost.lean#L122) |

## Paper XXIV

**The cost of making a diagram commute**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XXIV-The-cost-of-making-a-diagram-commute) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/diagram_cost.py) · [Draft 2 checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/consistency.py)

**Lean companions** · [`DiagramCost`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#diagramcost) · [`Consistency`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#consistency)

The prime-clock lower bound and scalar-subspace calculations have Lean companions. The capacity reduction and counting proofs are in the paper.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L51-L57) | Stable common records and predictive colouring | [`iterate`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/DiagramCost.lean#L51) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L80-L85) | A bit predicts but the shared price is twice the least prime factor | [`primeClock`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/DiagramCost.lean#L135) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L96-L98) | One erroneous update per cycle is optimal | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L121-L126) | Independent clocks and subgroup avoidance | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L147-L154) | A reduction to linear Shannon capacity | — |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L183-L185) | Shared versus independent calibration scales | — |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L195-L200) | Two reflections give unbounded composition cost | — |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L220-L226) | Common scalar subspaces determine the linear price | [`quotientStable`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Consistency.lean#L24) · [`sameScalar`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Consistency.lean#L37) |
| [Theorem 9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L249-L255) | Subadditivity for the full linear reader family | [`compose`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Consistency.lean#L8) · [`scalarProduct`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Consistency.lean#L53) |
| [Theorem 10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L271-L277) | Average error from disjoint conflicting pairs | [`errorPair`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Consistency.lean#L64) |
| [Theorem 11](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L292-L298) | Partial calibration and two triples of clocks | — |
| [Theorem 12](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxiv-commuting.tex#L319-L327) | Strong blocking sets certify the full one-step price | — |

## Paper XXV

**Can consistency costs recover multiplication?**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XXV-Can-consistency-costs-recover-multiplication) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxv-reconstruction.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxv-reconstruction.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/reconstruction.py)

**Lean companions** · [`Reconstruction`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#reconstruction)

The full projection test checks elimination of the unknown shift. Read the rank interpretation and adaptive lower bound in the paper.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxv-reconstruction.tex#L46-L52) | Nonisomorphic algebras with identical ordinary costs | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxv-reconstruction.tex#L69-L78) | Size-two matrix experiments recover multiplication | [`recover`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Reconstruction.lean#L32) · [`schur`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Reconstruction.lean#L19) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxv-reconstruction.tex#L98-L105) | Depth two or three for internal product tests | [`scalarResidual`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Reconstruction.lean#L70) |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxv-reconstruction.tex#L124-L130) | Exponential query cost for a marked law | — |

## Paper XXVI

**Can a system discover its own consistency cost?**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XXVI-Can-a-system-discover-its-own-consistency-cost) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/internal_cost.py)

**Lean companions** · [`InternalCost`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#internalcost)

The Lean witness is for successful basis recurrences. The tree interpretation, quotient argument and query counts are in the paper.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.tex#L40-L46) | The observable quotient realizes the smallest possible cost | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.tex#L63-L65) | Height 2n − 1 suffices under a dimension bound | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.tex#L80-L82) | Sharp depth and leaf count for the chain and cycle | [`bounds`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/InternalCost.lean#L17) · [`sharp`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/InternalCost.lean#L65) |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.tex#L109-L111) | One record accommodates all costs from 1 to n − 1 | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.tex#L129-L131) | Exact query count for calibrated linear actions | [`blind`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/InternalCost.lean#L75) · [`pivot`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/InternalCost.lean#L78) |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xxvi-internal-cost.tex#L150-L152) | Two-sided probes require n³ readings even for isomorphism | [`twoSides`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/InternalCost.lean#L81) |

## Paper XXVII

[[Paper XXVII What geometry must every observer simulate]] · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/lean/ATG/ObservationCore.lean)

| Statement | Result | Formal evidence |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.tex#L54) | Every reachable exact record projects uniquely onto its answer profiles. | [Factorization](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/lean/ATG/ObservationCore.lean#L25) through [transition](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/lean/ATG/ObservationCore.lean#L39) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.tex#L74) | The parity table determines the congruence tree. | Written proof |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.tex#L94) | Adaptive cost and exact batch condition given parity. | [Threshold rule](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/lean/ATG/ObservationCore.lean#L49) and [collision rule](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/lean/ATG/ObservationCore.lean#L57) only |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.tex#L111) | Fixed cost is the height, saving one at prime two from height three. | Written proof |

## Paper XXVIII

[[Paper XXVIII Can an observer recover the geometry of its world]] · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean)

| Statement | Result | Formal evidence |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.tex#L51) | Exact adaptive and fixed costs between interval scales. | [Default-branch arithmetic](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean#L57) only |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.tex#L67) | The worse directed exponent gives a metric. | [Composition through triangle](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean#L20) in bound form |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.tex#L96) | Hamming drops classify all visible levels and remaining row symmetries. | [Contrast inequality](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean#L72) and [four-point obstruction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean#L101) |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.tex#L122) | Exact certificate and online landmark counts. | [Scalar identity](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean#L63) only |

## Paper XXIX

[[Paper XXIX Can an observer learn the dimension of its world]] · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean)

| Statement | Result | Formal evidence |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.tex#L42) | Compatible arithmetic dimensions are the divisors of a common gcd. | Written proof |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.tex#L60) | Sharp worst-case witness threshold under replacements and erasures. | Written proof |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.tex#L79) | Exact memory for evidence with downward closed prerequisites. | [Update and readout](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean#L67), [valid suffixes](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean#L139), [injection](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean#L153) |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.tex#L99) | Exact clean reversible cost at a finite horizon. | [Recovery of history cuts](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean#L202) |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.tex#L117) | The reversible state minimum persists through all fault budgets below the horizon. | [Cancellation under common padding](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean#L240). Construction of the padding is a written proof. |

## Paper XXX

[[Paper XXX Dimension from within]] · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/lean/ATG/DimensionExchange.lean)

| Statement | Result | Formal evidence |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.tex#L65) | Agreement at maximum entropy and conditional information loss. | Written proof using the Parry law |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.tex#L89) | Exact realization requires and suffices that the period power of the growth rate be an integer dividing the period input budget. | [Integer clearing](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/lean/ATG/DimensionExchange.lean#L9), [period reduction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/lean/ATG/DimensionExchange.lean#L36) and [phase identities](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/lean/ATG/DimensionExchange.lean#L50) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.tex#L123) | Above capacity, finite devices approach saturation. | Written proof. [Collision identity](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/lean/ATG/DimensionExchange.lean#L65) for the example |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.tex#L151) | Classification of common dimensions at three prime scales. | [Arithmetic after rationality](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/lean/ATG/DimensionExchange.lean#L78). Six Exponentials is external |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.tex#L177) | Three finite-depth readings agree but oscillate under a quadratic clock and sign gate. | Written proof |

## Paper XXXI

[[Paper XXXI Can exchange laws determine geometry and arithmetic]] · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/lean/ATG/ExchangeReconstruction.lean)

| Statement | Result | Formal evidence |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.tex#L40) | Return words through twice the vertex bound recover the graph and probability field. | Written proof |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.tex#L69) | Cylinder geometry, ordered interval quotient and uniform convergence. | Written proof |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.tex#L85) | Simple cycle probabilities characterize finite uniform-input realizability. | [Integer potential equivalence](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/lean/ATG/ExchangeReconstruction.lean#L48), [copy identity](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/lean/ATG/ExchangeReconstruction.lean#L80) and [monic obstruction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/lean/ATG/ExchangeReconstruction.lean#L70) |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.tex#L135) | Least input alphabet for independent synchronous copies. | [Prime test](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/lean/ATG/ExchangeReconstruction.lean#L64) and [deficit arithmetic](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/lean/ATG/ExchangeReconstruction.lean#L85) |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.tex#L159) | Two gaps between graph growth, fastest cylinder contraction and exact exchange cost. | Written proof |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/notes/visibility/paper-xxxi-reconstruction.tex#L179) | Finite discrepancy for a forbidden rational loop. | [Cleared monic obstruction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/9f7198ef33603d44106b0d0815d4ee83d35cb495/lean/ATG/ExchangeReconstruction.lean#L70) only |

## Paper XXXII

[[Paper XXXII Can an observer construct arithmetic from exchange laws]] · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/notes/visibility/paper-xxxii-arithmetic.pdf) · [Lean module](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/lean/ATG/ConstructedArithmetic.lean)

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/notes/visibility/paper-xxxii-arithmetic.tex#L46) | Signed ratios of finite tests construct exactly the visible ordered field under independent resets and exact comparison. | [Addition](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/lean/ATG/ConstructedArithmetic.lean#L56), [multiplication](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/lean/ATG/ConstructedArithmetic.lean#L63), [comparison identity](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/lean/ATG/ConstructedArithmetic.lean#L76) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/notes/visibility/paper-xxxii-arithmetic.tex#L73) | A rank bound gives a finite prediction table and a separating suffix. | Written proof |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/notes/visibility/paper-xxxii-arithmetic.tex#L92) | At rank r, every sequence adjoining one real per depth through 2r − 1 occurs with positive one-dependent binary data. | [Affine extraction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/lean/ATG/ConstructedArithmetic.lean#L82) only |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/notes/visibility/paper-xxxii-arithmetic.tex#L138) | For a last-diagonal change, parity attains total variation at the first distinguishing depth. | [Scalar change](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/lean/ATG/ConstructedArithmetic.lean#L87) only |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/1540ca91465a0f5945e948b8d0c2b247cda91557/notes/visibility/paper-xxxii-arithmetic.tex#L166) | Minimal positive presentations of the constructed law can hide up to (r − 1)² generators with a fixed uniform initial row, or r(r − 1) with a variable row. | Written proof |

[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]
