# Paper IX How many inputs reveal a group law

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/ix/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=IX) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for IX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-groups-and-simulation#paper-ix) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/ix/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/ix/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

> **Literature correction to draft 1.** Anonymous complete types encode exactly the classical subgroup profile. Unbounded arity was established by [Glauberman and Grabowski](https://theoryofcomputing.org/articles/v011a015/v011a015.pdf) and strengthened by [Wilson](https://theoryofcomputing.org/articles/v015a019/v015a019.pdf). See [[Prior work on projections and group profiles]] for the equivalence and the narrower witness-count question.

*[[Finite groups as tensors]] · Draft for review*

[Read Paper IX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/paper-ix-words.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/paper-ix-words.tex) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/WordProfiles.lean)

**Three variables suffice when labels persist. No fixed number suffices when we only count the answers.** For each ordered tuple we ask every group word without named constants whether its value is the identity. The anonymous experiment retains the histogram of entire answer patterns, a stronger observation than the individual count for each word.

## A hierarchy with no uniform ceiling

Take any even $m\ge4$ and odd prime $p$. Use a space $V$ of dimension $m+2$. The two groups in [[Reconstructing algebra from questions]] generalize by taking the two kernel lines generated respectively by

$$
\omega_j=e_1\wedge e_2+\cdots+e_{j-1}\wedge e_j,\qquad j=m,m+2.
$$

Each group has a central space $W$ of dimension $\binom{m+2}{2}-1$. The product is addition plus half the image of the wedge in this quotient. The rank of the kernel generator distinguishes the groups.

For fewer than $m$ inputs let $U$ be the span of their projected vectors. Every bivector in that span has rank below $m$. Both quotient maps are injective on its exterior square. Match their images and extend the match to an invertible linear change of coordinates on $W$. This matches all words simultaneously for that tuple, bijectively over the entire fiber of central labels. Different spans can require different matches.

The first separating count is the identity fiber of

$$
[x_1,x_2]\cdots[x_{m-1},x_m].
$$

The sum of wedges has rank at most $m$, so only the first kernel can contribute nonzero witnesses. The exact excess is $|W|^m(p-1)|\mathrm{Sp}_m(\mathbb F_p)|$ by counting symplectic bases. For $m=4,p=3$ it is $3^{56}\cdot2\cdot51840$.

The labeled threshold remains three for every pair in this family. A common matching of all triple answers would preserve $xy=z$. The anonymous threshold grows because observations lose the links between tuples. For any given finite group its generator number still gives an upper bound by testing the complete type of a generating tuple.

**Review target.** Check the quantifiers on the tuple-dependent match and compare with the initial marked subgroup information in [Brachter and Schweitzer](https://arxiv.org/abs/2003.13745). No iterative color refinement is allowed here.
