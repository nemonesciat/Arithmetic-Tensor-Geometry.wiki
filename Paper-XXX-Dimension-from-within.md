[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]]

<!-- library -->
[5 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxx/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXX) · [[Reusing the library]]
<!-- /library -->

**Paper XXX · Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/paper-xxx-exchange.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/lean/ATG/DimensionExchange.lean) · [Exact finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e52a255c88d94c7a172b6bf4cddf8415d0b6f439/notes/visibility/dimension_exchange.py)

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxx/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxx/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

## What can transformations reveal about dimension?

A finite tensor routes an internal state and one of $B$ equally likely fresh inputs to an observable edge and a new internal state. Consecutive edges trace a path in a strongly connected graph. Each additional edge refines resolution by a calibrated factor $s>1$. Neither a coordinate system nor a spatial dimension is an input.

The number of legal histories gives a counting dimension $D_0$. The average information per history gives $D_1$. The chance that two independent runs match gives a collision dimension $D_2$. Divide all rates by $\log s$ to compare them. In general

$$
D_2\le D_1\le D_0.
$$

The maximum-entropy law makes all three agree. Conserving total probability is weaker. It still allows very uneven probabilities. Preserving all incoming information at the level of rates requires a separate check that the output entropy per tick reaches $\log B$.

## When exact exchange is possible

Let $\lambda$ be the growth factor of legal paths and $g$ the gcd of closed walk lengths. Theorem 2 gives the precise condition for a finite stationary device of the specified kind to attain full geometric dimension.

$$
L=\lambda^g\in\mathbb N,\qquad L\mid B^g.
$$

The proof repeats a closed walk until no fixed initial denominator can conceal the mismatch. For sufficiency it splits vertices into copies and distributes equal input choices over graph phases. A system with four fresh choices per tick can approximate an independent uniform three-way output arbitrarily well but cannot attain it exactly. The twenty-tick construction reaches a collision dimension of approximately 0.999999898 in base three.

## Three calibrations

For three distinct prime scale factors, suppose each stationary instrument reaches the maximum and they agree exactly. Let $G$ be the gcd of their graph periods and $V$ the smallest exponent of the corresponding scale prime in its input budget. The set of possible common dimensions across such triples is

$$
\{k/G:0\le k\le GV,\ k\in\mathbb Z\}.
$$

The rationality argument invokes the [Six Exponentials Theorem, Section 2](https://webusers.imj-prg.fr/~michel.waldschmidt/articles/pdf/DION2005proceedings.pdf). The period and budget restrictions then come from divisibility. Regrouping one instrument's ticks does not provide independent calibrations. Equal numbers alone do not identify the three spaces.

## Hidden and evolving geometries

- Hiding an independent $k$-way label on every edge increases the full dimensions by $\log k/\log s$ without changing any visible word probability.
- The quadratic clock from [[How much of a world can it remember]] can drive a choice of two or four branches at each tick. The three readings then agree at every finite depth but oscillate indefinitely. The sign gate and an unbounded integer clock are explicit extra resources.
- [[When do observers measure the same dimension]] gives an additional criterion using the number of mutually compatible records and discusses the physical question.

## Review priorities

[Five theorem entries](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxx). The Lean module checks integer arguments, phase identities and the constraints after rationality. The graph arguments and analytic proofs are written. Please compare pp. 4–5 with earlier constrained coding results and check the change of quantifiers on p. 7. Priority remains unestablished.

The [Parry law](https://doi.org/10.1090/S0002-9947-1964-0161372-1), the [two-copy entropy calculation](https://arxiv.org/abs/1709.09699) and [state splitting in constrained coding](https://research.ibm.com/publications/bounds-on-the-number-of-states-in-encoder-graphs-for-input-constrained-channels--1) are prior work. [[Paper XXIX Can an observer learn the dimension of its world]] treats another notion of dimension, the number of simultaneous arithmetic coordinates.
