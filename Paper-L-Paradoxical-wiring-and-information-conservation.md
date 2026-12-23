# Paradoxical wiring and information conservation

<!-- library -->
[6 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/l/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=L) · [[Reusing the library]]
<!-- /library -->

**Paper L · Review draft 1** · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/l.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-l-paradox.tex) · [Lean steps](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Paradox/) · [Exact test](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paradox_check.py)

## Why four bits can cost eight

A central vertex has a known label. Four neighboring vertices each have a four-bit label. The observer has to report the differences from the center, beginning at the low bit. Some complete labels arrive free between deadlines.

| Deadline | Labels still unknown | Cost if asked only now | Extra bits due now |
| --- | ---: | ---: | ---: |
| 1 | 4 | 4 | 4 |
| 2 | 2 | 4 | 2 |
| 3 | 1 | 3 | 1 |
| 4 | 1 | 4 | 1 |

The observer can keep every answer. The sender may even send the whole code in advance. Eight bits are still necessary because the observer had to distinguish possibilities before some of the labels became free.

For a graph of differences with fixed edge precision limits, full vertex disclosures that accumulate over time, and one new digit requested per round, the largest cumulative bill with standalone budget $B$ and $H$ rounds is

$$
\sum_{j=1}^{H}\lfloor B/j\rfloor.
$$

A star attains the bound. It is a bound on a communication game. It does not price the free observations, and it assumes the sender knows the schedule.

## The game and its price

A pair of worlds conflicts when the receiver has identical information in both at some deadline but owes different answers. Such worlds must get different messages. Split by side information, then by the answer, and repeat. Separate side classes can reuse colors. Different answers in the same side class require disjoint colors. This gives alternating maxima and sums, the recursion for a cograph.

Call a map a reduction when it preserves side agreement and answer disagreement at every round. Composing reductions preserves these conditions. A code pulls back along a reduction. Price is therefore monotone, and independent parallel games with the same clock add their logarithmic costs. Sharing an input breaks the independence premise.

### What the price forgets

Suppose two games each ask for one secret bit. In the first it is due immediately, in the second it is due tomorrow. Each costs one bit. With no side information, a reduction from the first to the second would have to preserve a distinction today when the second game has no distinction to make. There is no such map. Equal cost therefore does not imply mutual reducibility.

The [small game test](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paradox_games.py) checks all 3,600 pairs of nested two-round partitions on four labeled worlds. Independent brute-force clique and coloring searches agree with the recursion on every game. The 52 observed graphs exhaust the labeled graphs on four vertices except the 12 paths of length three.

## What changes at infinity?

* **Space.** Two outgoing differences per site on the free tree give twice as many independent output bits per requested site. For $n$ requested sites with $k$ forest components, the observer reads $n+k$ extra sites. Fix the root and the entire tree can be reconstructed by finite paths.
* **Arithmetic.** Keep only the edges that still request digit $j$. The cost at that digit is the number of unknown vertices minus the number of components with no disclosed vertex. This works even for composite bases. Carry and borrowing are handled by taking differences before extracting digits.
* **Foundations.** Over ZF, solving every compatible graph of mixed dyadic precision is equivalent to choice for pairs. A graph of disjoint unordered pairs with odd differences forces one even endpoint per pair. Conversely, each component has two refinements at the next bit. Make one selection across all possible refinement problems, then recurse.
* **Determinacy.** On the circle, requiring opposite bits one irrational rotation apart passes every finite test. A global coloring would have a color class of measure one half invariant under twice the rotation. Ergodicity rules out a measurable coloring. Under AD with dependent choice there is no such coloring. In ZFC a coloring exists. This distinction does not arise in the rooted tree calculation.

## Evidence and review

The Python test checks all 729 binary triangle schedules of two rounds with 64 worlds per schedule, testing both distinct-message lower bounds and decoding. Lean checks a first-difference injection and arithmetic and endpoint steps. The full theorems, especially the relative ZF claims, are manuscript arguments.

Zero-error graph coloring, the Ornstein–Weiss map, cograph recursion and the binary coloring obstruction are established background. Compare [Tian and Diggavi on successive refinement](https://arxiv.org/abs/cs/0605001), [Gaboriau and Seward on entropy](https://arxiv.org/abs/1509.02482), [Philbin et al. on splines](https://arxiv.org/abs/1706.00105) and [Mycielski and Świerczkowski on determinacy](https://doi.org/10.4064/fm-54-1-67-71). The exact deadline comparison is a candidate for review. Priority is open.

Next questions include whether the bound survives adaptive disclosures, and whether cyclic difference constraints at odd primes can express the same selection problems as arbitrary sets of that prime size.

[Paper VI · Adaptive observations](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/vi/) · [Paper XLV · Witnesses](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlv/) · [Paper XLVII · Histories](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlvii/) · [Paper XLVIII · Wiring](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlviii/)

Related work · [Paper LI · The information economy of learning](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-LI-The-information-economy-of-learning) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/li.pdf) · [Protocol](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_protocol.md)
