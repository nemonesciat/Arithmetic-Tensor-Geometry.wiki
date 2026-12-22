# Paper VIII Realizing operations and growth by deletion

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/viii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=VIII) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for VIII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-groups-and-simulation#paper-viii) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/viii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/viii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

**New investigations.** [[Generation by pure deletion]] · [[Which refinements preserve transcendence]] · [[The first visible digit of a perturbation]]

> **Literature follow-up.** [[Prior work on projections and group profiles]] gives the precise link to Huang's Norton product and a directed Cayley eigenspace realization. [[Birch and Swinnerton-Dyer and arithmetic tensor geometry]] compares the local costs of replication and diagonal scaling on a single tensor leg.

*[[Finite groups as tensors]] · Draft for review*

[Read Paper VIII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/paper-viii-projection.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/paper-viii-projection.tex) · [Reproduce the search](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/deletion.py)

**Pure deletion suffices on a specified starting family.** Multiply in the cyclic group ring of order 4447. Delete all coefficients outside a fixed set of 171 labels after every square. No copying, merging, weighting or change of basis occurs in this repeated step.

## A reproducible certificate

In the units modulo 4447 take $a=3634$, $H=\langle a^3\rangle$ and $S_i=a^iH$ for $i=0,1,2$. Keep their union in the **additive** group. Multiplication by a unit acts on that group by automorphisms. Each orbit has 57 labels.

For output one, count the ordered sums from the three classes. Rows and columns give the classes of the two inputs.

$$
\begin{pmatrix}4&0&1\\0&0&0\\1&0&0\end{pmatrix}.
$$

Multiplication by the inverse of any retained output reduces its count to this matrix with indices cyclically shifted. Thus if $E$ repeats each variable on its class, the masked square $F$ satisfies $F(Eu)=ET(u)$ with

$$
T_i(u)=4u_i^2+2u_i u_{i-1}.
$$

## Three experiments with the same mask

| Initialization | Limit of minimum coefficient valuation divided by $2^n$ |
|---|---|
| Independent variables on all 171 labels | 1 |
| One variable per class | 1 |
| Class variables $X,4Y,2^{B-1}Z$ for $B\ge30$ | $1+L_B$, Liouville |

Every ordered representation pairs with its swap. There is no diagonal representation because there is at most one and the self count is even. Dividing the full map by two leaves three terms per row, so the all-ones point is fixed modulo two. This proves the first two entries by homogeneity. For the third, put $D=\mathrm{diag}(1,4,2^{B-1})$. Since $T(DX)=2DQ(X)$ for the dyadic map of [[Paper I Transcendental coefficient growth]],

$$
F^{\circ n}(EDX)=2^{2^n-1}EDQ^{\circ n}(X).
$$

The outer diagonal changes the minimum by at most $B-1$. This proves the transfer. The result concerns polynomial coefficients. The variables are tied and scaled once at initialization. A pure mask with transcendence on **all independent input variables** remains open.

## The general result

Paper VIII also realizes every integral multilinear operation by a projected product on a finite group. The readout in that theorem may combine coefficients. See [[Are tensors or algebras more fundamental]], [[The geometry of a projection]] and [[How small can a group realization be]].

[Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Deletion.lean) checks the period residues and the six counts at one. The transfer uses the written Paper I result. The symmetry argument above connects those finite checks to all retained coordinates.
