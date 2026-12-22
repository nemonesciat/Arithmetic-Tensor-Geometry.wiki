# Paper XIX What does a change of basis cost

<!-- library -->
[5 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xix/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XIX) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XIX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-prices-and-resources#paper-xix) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xix/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xix/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 1 · 20 December 2026 UTC · [[The geometry of resource exchange]]*

[Paper](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xix-frames.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xix-frames.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/FrameCost.lean) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/frame_cost.py)

**What is being preserved?** An integer state must be recoverable from a unimodular frame and its coordinates in that frame. We charge the logarithms of the largest entries. This is a cost in expanded numbers. A short algorithm may generate large entries.

## Transferring the price

Let $H$ be the largest absolute entry of the original primitive column, $M$ the largest absolute entry of the frame and $R$ that of the transformed state. In two coordinates the inverse matrix gives

$$
H\le2MR.
$$

In particular flattening the state to a unit vector requires a frame of comparable height. But the inequality alone misses which intermediate splits are possible.

| State family | Can both heights stay within a constant times the square root of the original height? |
|---|---|
| $(H,1)$ | No. The best remaining height at frame budget $B$ is $\max(1,H-B)$. |
| Consecutive Fibonacci numbers | Yes. Consecutive convergents near the square-root scale give a frame. |

For $(H,y)$ with $0<y<H$, let $q$ run over the continued-fraction denominators of $y/H$. Every pair of budgets $(q,H/q)$ is feasible. Conversely every feasible pair dominates one of these after doubling both budgets. Thus the denominators describe all attainable splits within one bit per budget.

[[A spectrum of attainable resource splits]] develops the limiting geometry, including Cantor sets, pooling and the failure of additive prices.

## What if the frame is discarded after every update?

Consider the orbit of $(1,2)$ in [[Six rational directions]]. Its primitive heights satisfy $\log H_n=\Theta(2^n)$. For any unimodular sequence $A_n$ keeping the transformed states bounded, the frame entry cost grows at least on this scale. The final convergent attains the same order.

The full update becomes

$$
B_n=A_{n+1}\circ F\circ A_n^{-1}.
$$

Section 8 proves that in every two consecutive steps some index $j$ has a coefficient of magnitude at least $c H_j^2$ for a fixed positive $c$. The chain rule preserves absolute Jacobian determinant at corresponding points. Euler's identity bounds the derivative in the radial direction. The critical quadratic of this tensor cannot vanish in two consecutive directions, so another derivative must carry the growth. This does not price a program that only predicts the constant displayed state.

## Beyond two coordinates

For $r$ coordinates, $H\le r! M^{r-1}R$. The powers $(1,N,\ldots,N^{r-1})$ attain the exponent by subtracting $N$ times the preceding original coordinate. The complete approximate feasibility test asks whether the body

$$
\{z:\|z\|_\infty\le M,\ |\langle z,v\rangle|\le R\}
$$

contains $r$ independent integer vectors. If so, increasing both budgets by at most a factor $r$ suffices for an integer basis. This also proves invariance of the limiting budgets under a fixed rational change of initial coordinates, with primitive reduction.

**Review status.** Nine Lean lemmas cover supporting algebra, including the explicit Jacobian and critical image. The script checks 7,042 primitive vector and budget combinations through height 32. General theorems are manuscript proofs. Priority review is pending.
