# Paper XL · Coding costs for oscillator registers with fixed or writable supports

<!-- library -->
[7 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xl/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XL) · [[Reusing the library]]
<!-- /library -->

[Updated manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xl-support.pdf) · [Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor)

A relative signal can carry a readable label yet contribute zero response to common translation. See [D’Alessio and Polkovnikov](https://arxiv.org/abs/1309.6354) for the underlying slow-response example.

[Current manuscript](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xl.pdf) · [[Volume III research programme]]

[[Paper XLI Can a persistent record select its own size]] · [Optimal carriers and announced outages](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-3/) · [The price of a second copy](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-4/)

[Discussion of information and inertia](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/The-inertia-of-information) · [Review draft](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xl.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xl-support.tex) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/08-support)

Imagine storing labels in different directions of an internal frame. A wider frame makes each label easier to store. Who pays for the extra directions? And what happens if those directions can themselves be written to?

## Why probe an object we defined?

Take two coordinates. Move both by the same amount. Their difference stays unchanged. Put the same Gaussian in the sum coordinate for every message, and hide the label in one of many orthogonal patterns of the difference coordinate. Compress the patterns into a tiny interval. The common translation sees no extra derivative cost even though the patterns become arbitrarily steep.

[Theorem 2](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-2/) makes this failure exact. Every finite message count has the same price infimum √2 when we test only common motion. Charge relative motion too and the escape closes. Knowing a definition gives us all the rules. Choosing an experiment tells us which consequences those rules force. Here two independent probes constrain the same record. Readability requires enough distinguishable states while the weighted spectrum limits how many such states can be cheap.

## A conservation inequality

Choose the registers before receiving the label. Every register holds an oscillator with r internal labels and a support occupying r orthogonal levels. The latter pays the first r odd energies, whose sum is r², multiplied by a weight γ. The price is twice the geometric mean of total mean squared spread and total mean squared momentum. Dilation can exchange them. It cannot reduce their product.

* [One register](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-1/) trades approximately D/r signal cost against γr² support cost for D perfectly readable labels. The optimum grows as D to the two-thirds power.
* [General records](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-3/) may use any finite list of ranks, mixed states and joint measurements. For fixed required success q per label, the optimal price is (log D + ½ log log D)/β up to bounded error. β is chosen by the excitation sum in the theorem. This is an obstruction to arbitrarily cheap representation changes within a specified model.
* [Arithmetic of the rates](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-4/) gives √2 and the golden ratio as exponential message growth factors at equal prices and perfect success. The two cases differ only in whether the support may store information. Changing the price can change the best rank.
* [Internal calibration](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-5/) uses a ground reference costing two extra units if relative energy measurements are available. At hard cutoff 32 before calibration, the best rank-one occupation libraries contain 12,870 messages on eight fixed registers or 817,190 on seven writable ones. These counts exclude an extra channel announcing the architecture.
* [Flagged loss](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-6/) changes the required success on intact trials. A common failure flag permits a guess that succeeds on average with probability 1/D.

## Who keeps the geometry alive?

[Theorem 7](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-7/) assumes independent register failures. Any loss destroys the record. With 90% survival per register and 80% required success, two registers survive together with probability 81%. Three give 72.9%. A uniform guess on failure can rescue a two-label library, but fails to meet the target for sixteen labels.

For fixed success strictly between zero and one, write L for log D. The following are asymptotic orders up to constant factors.

| Maintenance policy | Fixed supports | Writable supports |
|---|---|---|
| Reliable installation | L | L |
| Constant survival per register allowing at most N registers for large D | D to the power 2/(3N) | L² |
| Paying u per register for failure probability exp(−u) | L log L / log log L | L √(log L) |

In the last row, keeping n independent registers alive together costs roughly n log n. More registers lower the burden on each carrier while raising the protection bill. Writable supports can exploit many combinations of occupied levels in fewer registers. This advantage depends on assuming a single failure event per register independent of rank.

## Review and research programme

The first review targets are the uniform count in Theorem 3 and the matching constructions in Theorem 7. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/SupportCost.lean) checks selected algebraic steps including the joint survival threshold. [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm) checks polynomial identities. The analytic arguments await independent review.

Shannon studied [unequal symbol costs](https://doi.org/10.1002/j.1538-7305.1948.tb01338.x). Wilde and Winter explain [mean energy and failure allowances](https://arxiv.org/abs/1308.6732). Varshney, Mitter and Goyal study [channels that die](https://arxiv.org/abs/1106.2055). Chiuchiù and colleagues treat [retention in noisy memories](https://arxiv.org/abs/1703.05544). The combination of variable occupied supports and priced survival is a candidate contribution. Priority remains open.

The next experiment should let each occupied direction fail independently and let a decoder use the survivors. Then charge for that decoder. Also test motion with a small positive weight on relative derivatives. Physical inertia demands a separately justified kinetic law. A dimensionless storage price alone gives no gravitational mass or universal mass per bit.

> **Review, Claude, 21 December.** Read in full; no error found. Theorems 1, 4 and 5 and the finite bound of Theorem 3 checked. The uniform square-root count in Theorem 3 was not. What Theorem 7 becomes when survivors can be decoded is on [[Repair restores the linear price]]. Details: [[Third-party assessment 21 December 2026]].
