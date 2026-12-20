[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

**How does a changing tensor store its history?** XIII and XIV construct changing systems and attractors. XV studies learning. XVI and XVII connect memory to arithmetic growth.

[Paper XIII](#paper-xiii) · [Paper XIV](#paper-xiv) · [Paper XV](#paper-xv) · [Paper XVI](#paper-xvi) · [Paper XVII](#paper-xvii)

A Lean link identifies a supporting declaration. It may prove only one step under additional hypotheses. A dash means no specific declaration is mapped here. Use the statement link for the full hypotheses, and check the paper guide for the limits of formalization.

## Paper XIII

**Transcendental lattice growth with a fixed kernel in a changing tensor**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XIII-Changing-interactions) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiii-changing.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiii-changing.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/changing.py) · [Demo](../visibility/changing.html) · [Memory](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/memory_rate.py)

**Lean companions** · [`ChangingTensor`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#changingtensor)

Clock delay and update identities are formalized separately from the attractor and growth arguments.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiii-changing.tex#L46-L57) | Delayed loss and arithmetic growth in the shared update | [`atDelay`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/ChangingTensor.lean#L30) · [`firstZero`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/ChangingTensor.lean#L37) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiii-changing.tex#L151-L153) | An attracting set that retains histories | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiii-changing.tex#L183-L190) | An attracting circle in the invariant family | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiii-changing.tex#L247-L257) | A mixing projective system with no common factor | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiii-changing.tex#L336-L342) | A doubling solenoid for small positive feedback | — |

## Paper XIV

**A solenoid with two-way feedback from an integral homogeneous map**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XIV-Memory-and-angle) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiv-memory.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiv-memory.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/phase_memory.py) · [Gradients](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/memory_rate.py)

**Lean companions** · [`ChangingTensor`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#changingtensor) · [`MemoryLearning`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#memorylearning)

Cone bounds and scalar estimates support the proof. The conjugacy and decoding claims need the paper.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiv-memory.tex#L31-L38) | Quantitative trapping and solenoid recovery | [`stableCone`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/ChangingTensor.lean#L150) |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiv-memory.tex#L150-L152) | Derivative estimates along trapped trajectories | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xiv-memory.tex#L222-L229) | Nonconstant readout and detectable response | — |

## Paper XV

**Memory and learning in fractal tensor dynamics**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XV-Memory-and-learning) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xv-behavior.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xv-behavior.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/learning.py)

**Lean companions** · [`MemoryLearning`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#memorylearning)

The Lean module checks scalar transport and sensitivity bounds used in the response criterion.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xv-behavior.tex#L44-L50) | When a tied parameter excites the unstable direction | [`transverse`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MemoryLearning.lean#L15) |

## Paper XVI

**When removable couplings leave arithmetic memory**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XVI-Arithmetic-memory) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/coupling.py) · [Clock](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/autonomous.py)

**Lean companions** · [`Coupling`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-A-to-D#coupling)

Look for telescoping, clock orbit and switching calculations. The series argument is a separate analytic step.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L56-L62) | Exact memory count at finite precision | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L85-L92) | When a compatible shear removes the coupling | [`fixedObstruction`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Coupling.lean#L18) |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L116-L121) | Extremal obstruction under switching | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L133-L135) | Prescribing memory digits in a Cantor family | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L159-L170) | A fixed quadratic reads its own clock | [`clockOrbit`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Coupling.lean#L63) |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L198-L200) | Growth under a periodically repeated word | [`mixedOrbit`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Coupling.lean#L75) |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L217-L219) | Linear independence of the valuation series | — |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvi-coupling.tex#L244-L246) | Conditional distribution of memory digits | — |

## Paper XVII

**The Geometry of Arithmetic Memory and the Emergence of Invariants**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XVII-The-geometry-of-arithmetic-memory) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/emergence.py) · [Regular map](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/regular_memory.py)

**Lean companions** · [`Emergence`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#emergence)

The companion includes controller arithmetic and forecast bounds. Consult the paper for degree and irrationality hypotheses.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex#L57-L63) | Algebraic degree and controller limits | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex#L127-L129) | Unique minimizing monomials and rationality | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex#L165-L171) | Rationality and preperiodicity for a dyadic map | — |
| [Recurrence lemma](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex#L208) | Recurrence on a long interval | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex#L216-L218) | Escape from bounded prime support | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex#L228-L230) | Superlinear state cost for algebraic irrational growth | — |
| [Theorem 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xvii-emergence.tex#L249-L255) | Additional bits for an incomplete forecast | [`forecastBudget`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Emergence.lean#L46) |

[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]
