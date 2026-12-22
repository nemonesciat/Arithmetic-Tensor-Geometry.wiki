[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

**Which observations preserve information, and how many suffice?** IV follows information through a spin system. V introduces reference costs. VI compares fixed and adaptive probes. VII varies the singularity.

[Paper IV](#paper-iv) · [Paper V](#paper-v) · [Paper VI](#paper-vi) · [Paper VII](#paper-vii)

A Lean link identifies a supporting declaration. It may prove only one step under additional hypotheses. A dash means no specific declaration is mapped here. Use the statement link for the full hypotheses, and check the paper guide for the limits of formalization.

## Paper IV

**Transcendental arithmetic growth in integer spin systems**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-IV-Transcendental-arithmetic-growth-in-integer-spin-systems) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex)

**Lean companions** · [`Partition`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#partition) · [`Pooling`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#pooling) · [`Observation`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#observation) · [`Questions`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#questions) · [`Visibility`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#visibility) · [`PriceGeometry`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#pricegeometry) · [`QueryCost`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#querycost) · [`TernaryGrowth`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternarygrowth)

The clock, merging identities and price calculations have separate modules. The construction and observation thresholds need the written arguments.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem A](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L36) | Positive integer spin systems with Liouville growth | — |
| [Theorem B](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L38) | Boundary cuts preserving the full rate | — |
| [Lemma 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L63) | The discounted clock sum is Liouville | [`isLiouville`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/TernaryGrowth.lean#L198) |
| [Theorem C](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L199) | Convex hull of attainable budgets and rates | — |
| [Proposition 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L220) | Sparse observations for a general positive binary tensor | — |
| [Theorem D](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L234) | A sharp density test for arbitrary vertex sets | — |
| [Theorem E](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L282) | Equal visible counts with different rates | — |
| [Proposition 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L474) | A nilpotence obstruction in the primitive table | — |
| [Proposition 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L506) | Low-complexity answer indicators | [`certificate`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Pooling.lean#L22) |
| [Theorem F](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L519) | Periodic subsequences for finite instructions | — |
| [Theorem G](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L566) | Order sensitivity at a fixed height | [`histogram`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Pooling.lean#L6) |
| [Proposition 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L588) | Deciding equality of all answer weights | — |
| [Theorem H](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L606) | One pooled bit with a prescribed rate | — |
| [Theorem I](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L680) | Computer-assisted prices with and without orientation | — |
| [Theorem J](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L835) | Eventual periodicity at rational prices | — |
| [Theorem K](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-iv-spin.tex#L880) | Recovery at widely separated corners | — |

## Paper V

**Pure tensor probes and the cost of a reference**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-V-Pure-tensor-probes-and-the-cost-of-a-reference) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-v-memory.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-v-memory.tex)

**Lean companions** · [`Memory`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#memory) · [`MemoryPapers`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#memorypapers)

The proportionality lemma covers a normalized bilinear step. The pure-probe classification also requires the reduction in the paper.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-v-memory.tex#L59-L62) | Inclusion and equality of pure-probe zero sets | [`proportional`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryPapers.lean#L8) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-v-memory.tex#L108-L120) | Effective precision and the price of a reference | [`reference`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Memory.lean#L49) |

## Paper VI

**Sharp dyadic probes for binary biquadratic forms**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-VI-Sharp-dyadic-probes-for-binary-biquadratic-forms) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-vi-probes.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex)

**Lean companions** · [`Adaptive`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#adaptive) · [`Learning`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#learning) · [`MemoryPapers`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#memorypapers) · [`Memory`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#memory)

The profile total is checked from a supplied histogram. The enumeration and the global optimality arguments are distinct checks.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L62-L67) | Fixed separating lists and 36 forced cells at cap three | [`liftsThree`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryPapers.lean#L26) |
| [Lemma 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L110-L117) | A pair differing only in prescribed cells | [`isolatedTable`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryPapers.lean#L40) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L154-L157) | Computer-assisted count of 2,886,742 profiles at cap three | [`histogramTotal`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryPapers.lean#L46) |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L200-L207) | Adaptive depth is 8H − 7 from cap two | [integer_adaptive](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/lean/ATG/ProbeInteger.lean#L126) |
| [Lemma 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L216-L220) | Largest answer class on an affine translate | [`constant_tests`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Adaptive.lean#L7) |
| [Lemma 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L271-L274) | Four representatives per profile in the lower-bound family | — |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L382-L387) | Exponential bounds on fixed lists | — |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L415-L421) | Exactly 108 fixed probes at cap four | — |
| [Theorem 9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L486-L493) | Equal fibres over the binary field | — |
| [Lemma 10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L519-L521) | Covering cost of independent parameters | — |
| [Theorem 11](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/notes/ternary-growth/paper-vi-probes.tex#L537-L549) | Polynomial paths and smooth probes | — |

## Paper VII

**Singular quartics and the cost of learning**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-VII-Singular-quartics-and-the-cost-of-learning) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-vii-singular.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-vii-singular.tex)

**Lean companions** · [`Singular`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#singular)

The branch lemma proves upper and lower adaptive costs for a leading comparison. The quartic reduction and fixed lists need the written proof.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-vii-singular.tex#L71-L78) | Optimal branching costs on a profile tree | [`branch`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Singular.lean#L141) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-vii-singular.tex#L131-L143) | Singular quartics with equal terminal information and unequal cost | — |
| [Lemma 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-vii-singular.tex#L208-L211) | Comparison at the same terminal subgroup | — |

[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]
