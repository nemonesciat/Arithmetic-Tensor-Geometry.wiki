# Paper XI One tensor orbit, four arithmetic growth laws

<!-- library -->
[5 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xi/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XI) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XI](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-arithmetic-growth#paper-xi) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xi/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xi/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 2 · [Paper](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xi-feedback.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xi-feedback.tex) · [Lean identities](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Feedback.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback.py)*

**New in draft 2.** [[The dyadic output orbit and its distributions]] gives the complete four-law classification and the distribution of occupied bins. The original three representatives below show why static invariants miss the distinction. [[Paper XII Comparing tensor powers under embeddings that preserve iteration]] separates them at every equal power, even allowing arbitrarily many parallel copies.

**Can rank, capacity or the standard asymptotic spectrum predict the diversity of arithmetic growth rates?** The following example gives a negative answer for determination by these invariants, even taken together. There is a positive comparison when a transformation respects iteration.

At two let $A=X(X-Y)$ and $B=2Y(X+2Y)$. Use every primitive numerical input, meaning that at least one coordinate is odd. Count the fractional rates at $n$ binary digits as in [[Counting distinguishable arithmetic outputs]]. The last column uses Haar probability conditioned on primitivity.

| Ordered output | Growth of bin count | Exponent | Probability of transcendence |
|---|---|---:|---:|
| $(A-B,A)$ | Linear | 0 | 0 |
| $(B,-A)$ | Fibonacci order | $\log_2\varphi$ | 1 |
| $(A,B)$ | $2^n$ | 1 | 0 |

Here $\varphi=(1+\sqrt5)/2$. The corrections at the **first step agree at every input**. What changes is which pair enters the next step.

## Why the static invariants agree

Both output substitutions are invertible over the integers with determinant one. The polarized tensors are in the same orbit under a change of one slot. Each restricts to each other. Consequently the usual restriction-monotone spectral points agree, as do tensor rank, border rank, asymptotic rank and the independent-slot capacity from [[Capacity as geometry]]. The common ordinary rank is two over the reals and three over the rationals and dyadic field. Section 6 gives the pencil calculation.

An output substitution generally changes iteration. For a genuine linear conjugacy the fractional spectrum is unchanged. More generally, if $GJ=JF$ with $J$ injective and linear over the local field, the fractional spectrum of $F$ is contained in that of $G$. A left inverse gives the reverse valuation bound on the embedded space. Normalizing a start changes the rate only by an integer.

## Three mechanisms

1. For $(A-B,A)$ every orbit either stays on the branch with correction two after at most one initial step, or enters a periodic tail after a finite run of twos and a bounded transition. Every finite run length occurs. The count is linear.
2. For $(B,-A)$ work in the chart $X$ a unit. The odd ratio $Y/X$ gives a one-step return with correction one. An even ratio gives a two-step return with corrections zero and two. Those two contributions are the binary block 10 after carrying. Both inverse returns halve distances. The resulting blocks 1 and 10 give Fibonacci growth. Each address is uniquely determined by its rate, so the countably many algebraic values have null preimage. Other starts reach the chart in at most two steps.
3. For $(A,B)$ the interval in [[A Cantor set of arithmetic growth rates]] is realized on a null set. Almost every input eventually leaves that set and has rational rate.

The distinction concerns **how large the output set is** and **how much input measure reaches it**. Neither determines the other. This is a statement about non-determination. No random ensemble of tensors or statistical independence is assumed.

## What happens under composition of systems?

- The direct sum takes the minimum of the two rates. The fractional spectrum is the union and its exponent is the maximum.
- A tensor product on pure starting tensors adds the two rates. Its fractional spectrum is their sum modulo one. Two copies of the Fibonacci example fill every bin. Two copies of the linear example occupy at most quadratically many bins. The product result is restricted to pure starts.

## Review priorities

Check the return chart and its exceptional directions, the binary carry, the endpoint convention, the sum of two copies of the return set and the prevalence calculation under lattice changes. Sections 8–9 give a compact proof of four laws at one format and an example preserving the entire spectrum while changing prevalence. See [[Prevalence and diversity of arithmetic growth]] and [[Literature watch]]. The main theorems remain written arguments with selected formalized identities.

[[The sharp universal rank exponent]] · [[Rank under feedback]]
