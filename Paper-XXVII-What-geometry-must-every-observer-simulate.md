[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]]

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxvii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXVII) · [[Reusing the library]]
<!-- /library -->

**Paper XXVII · Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/paper-xxvii-observation.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/lean/ATG/ObservationCore.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/d1753657d05511df34a82e6de2e4e3f789c4f688/notes/visibility/observation_core.py)

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxvii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxvii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

## A minimum depends on the questions

Suppose an observer must commit to a record before learning which experiment will be requested. Two inputs can share a record only if all allowed answers agree. Recording just the row of answers is sufficient. Every exact deterministic record projects uniquely onto this space of rows after removing unused states. If the question family is closed under a transformation, its action descends too.

This gives a precise meaning to an intrinsic minimum. It is relative to the question family. For a single value with no further experiments the minimum record is just the value. The theorem does not force an observer's physical storage to look like the row space.

## Try seven digits

Hide a residue modulo $p^7$. A probe chooses a center and returns the parity of the number of matching low digits, counting seven for equality. The target is the number of matching digits with zero.

1. Probe zero. Suppose the answer is odd. The depth is 1, 3, 5 or 7.
2. Probe $p^4$. An odd answer leaves 1 or 3. An even answer leaves 5 or 7.
3. Probe $p^2$ or $p^6$ respectively. The final bit settles the depth.

The thresholds deliberately have the opposite parity to the surviving candidates. This prevents an accidental agreement at the threshold from corrupting a comparison.

## The price of interaction

| Height $h$ | Adaptive | Fixed list |
|---|---|---|
| Odd prime | $\lceil\log_2(h+1)\rceil$ | $h$ |
| Prime two with $h\ge3$ | $\lceil\log_2(h+1)\rceil$ | $h-1$ |
| Prime two with $h=1,2$ | $h$ | $h$ |

With the first parity supplied free, batch limits $b_i$ suffice exactly when the product of the numbers $1+b_i$ reaches $\lceil(h+1)/2\rceil$. The paper also treats simultaneous local readings at several primes.

The entire labeled parity table recovers the rooted congruence tree. Within a ball, join points whose color differs from the parity of the ball's depth. Its connected components are precisely its children. Repetition recovers the nested partitions. This does not select an origin or a group law.

## Review priorities and prior work

The profile argument belongs to classical [minimization](https://lmcs.episciences.org/6213) and [comparison of experiments](https://doi.org/10.1214/aoms/1177729032). The tree argument specializes [symbolic ultrametrics](https://arxiv.org/abs/1501.03931). Compare [ordered search in rounds](https://arxiv.org/abs/2012.00738) with the collision analysis on pp. 4–6.

Please check the fixed-list counting argument, especially the artificial last index on p. 6, and flag earlier results on this translated parity problem. The Lean module verifies the quotient and local implications under the unequal-depth rule. The query bounds remain written proofs. [Four catalogue entries](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxvii).

## Next investigation

How does the exact round tradeoff change when the first parity must be paid for? Which other colorings of depths admit cheap recovery of the original tree distances? Compare [[Paper XXVI Can a system discover its own consistency cost]] and [[The geometry of indistinguishable worlds]].
