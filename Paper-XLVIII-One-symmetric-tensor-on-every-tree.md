# One symmetric tensor on every tree

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlviii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLVIII) · [[Reusing the library]]
<!-- /library -->

[Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor) · Relative controls redistribute a fixed total response across modes. For a simple graph with calibrated integer half-gaps satisfying additive separation, spectral moments through order three recover the edge assignment at one exact temperature under the stated arithmetic hypotheses.

**Paper XLVIII · Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlviii-wiring.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlviii-wiring.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Wiring.lean) · [Exact enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/wiring_check.py)

If two trees admit the same number of independent paths between their inputs, must they carry the same amount of information? That depends on whether we can enlarge the local alphabet and which symmetries we impose.

## Draw the test

Color $m$ leaves red and $m$ blue. Leave the output uncolored. At every fork apply one and the same bilinear rule on $n$ coordinates. Group all red inputs together and all blue inputs together. The resulting array has three dimensions $n^m,n^m,n$. Count the fewest edges whose removal separates red from blue. Call this number $c$. It also counts the largest family of disjoint red-to-blue paths. The degree-three condition prevents edge-disjoint paths from sharing an internal vertex.

| Wiring | Paths | Supremal exponent per input pair |
|---|---|---|
| All red leaves on one side of the root and all blue on the other | 1 | 0 in the limit |
| Each red leaf first meets a blue one | $m$ | 1 |
| $k$ paired leaves of each color and a separated remainder | $k+1$ for $k<m$ | Limit of $k/m$ |
| Forest with a sublinear number of output legs | $c$ | Limit of $c/m$ |

The exponent uses base-$n$ log rank divided by $m$, counting the zero map as exponent zero. Fix **one width and gate for the entire sequence** before taking the upper limit. Then take the supremum over these choices. The table applies to ordinary tensor rank, asymptotic tensor rank and red versus all other legs matrix rank. For a forest, group the remaining outputs together. At a specified small width the supremum can be strictly smaller.

## Why a blank symbol works

Use one symbol as a blank and $n-1$ as colors. The symmetric gate accepts precisely three blanks or a blank and two identical colors in any order. A blank represents a real basis state. Failure gives a zero vector.

Select $c$ disjoint paths. Set every unused leaf and the output to blank. Each internal vertex must have zero or two occupied edges. Two different occupied supports with the same endpoints would differ by an even-degree forest, which cannot have any edges. The chosen paths are forced. Each carries its own color. The coefficient is exactly one when the endpoints agree along every path and zero otherwise.

This exhibits an identity matrix of size $(n-1)^c$ after ordering the columns. Its determinant remains a unit modulo every prime. Conversely, fixing the output and summing over the $n^c$ assignments at a separating cut expresses the remaining matrix as a sum of at most $n^c$ outer products. Restoring the output costs a factor at most $n$. We have

$$
\frac{c}{m}\log_n(n-1)\ \le\ \frac{\log_n R}{m}\ \le\ \frac{c+1}{m}
$$

for this gate, with the upper bound for any nonzero gate contraction. Taking the tree limit first and then allowing arbitrarily large fixed widths yields the cut density. The proof is uniform in tree size. The ratio of the two raw rank bounds can still be exponentially small.

## The binary obstruction

Write P for one red-blue pair. Parentheses mean apply the same gate to two outputs. Form A = (P,P), B = (P,A), and G = (A,(B,B)). This gives eight paths. Over the two-element field a fully symmetric two-state gate has just four bits, one for each possible number of ones in a triple. Swapping the output with an input must preserve the coefficients too.

* **Lean check.** For every such gate, specific rows of the matrix for A, B or G are dependent. A dependence survives embedding a subtree in a larger tree. The manuscript therefore bounds the first matrix rank by 255 out of 256.
* **Independent exhaustive calculation.** Evaluating the 16 gates gives maximum first matrix rank 145. Exactly two of the 23 unordered shapes on eight pairs lose rank for all 16 gates. Every smaller paired shape has at least one full-rank gate. Removing symmetry allows 48 of 256 gates to achieve 256 on G.
* **Asymptotics.** Join $k$ copies of G. The first matrix rank is at most $145^k$ by the enumeration. The output has just two coordinates so ordinary rank is at most $2\cdot145^k$. This gives an exponent at most $\log_2(145)/8$ even with cut density one. The weaker 255 in place of 145 already proves a strict gap.
* **Same gate, different arrangement.** The gate with weight bits 0010 attains full first rank when pairs are merged one at a time. A triangular matrix proves this at every size. Alternating those chains with repeated G gives a fixed gate for which the normalized rank has no limit although the cut density stays one.

The number 145 concerns a matrix flattening. It is not a computation of the exact three-leg tensor rank or of the limiting exponent.

## What was already known?

[Cui, Freedman, Sattath, Stong and Minton](https://arxiv.org/abs/1508.04644) study tensor network cuts and routing. [Hastings](https://arxiv.org/abs/1603.03717) treats identical tensors with growing edge dimension for a fixed network. [Buczyńska](https://arxiv.org/abs/1802.00222) studies tree cuts and tensor formats. [Snyman, Fox and Bryant](https://arxiv.org/abs/2111.14961) give an exact tree rank formula for positive nonsingular Markov models. Their result already gives the fixed-width characteristic-zero exponent here via a symmetric gate built from the rows of the identity plus the all-ones matrix.

The parts proposed for review are the simultaneous integral identity minor and the finite-field obstruction under full symmetry. Priority remains open. Lean verifies recursively supplied path labels and the finite obstruction. The graph, rank and limit arguments remain manuscript proofs. Ben Krueger directed the investigation. OpenAI Codex developed the arguments, code and text.

[[Rank under feedback]] · [[The sharp universal rank exponent]] · [[Paper library]]

Related work · [Paper L · Paradoxical wiring and information conservation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-L-Paradoxical-wiring-and-information-conservation) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/l.pdf) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paradox_check.py)
