*[[Arithmetic Renormalization]] · 3 of 6 · Proposed completeness theorem*

Fix a prime power $q=p^k$ and work over $R=\mathbb Z/q$. For a connected positive integer network with two terminals, ground the second terminal. Prescribe voltage $x$ at the first. Each edge carries the current given by its weight times the voltage difference. Require zero net current at every internal vertex. Define

$$
 F_G(x,j)=\#\{\text{interior assignments with net current }j\text{ at the first terminal}\}.
$$

Net current at the second terminal is automatically $-j$. Count assignments in ordinary integers, even though the equations are modular.

## Precisely what an exterior can distinguish

For every other two-terminal graph $H$, glue it in parallel, sharing just the terminals. Count solutions of the grounded homogeneous Laplacian system on the composite. This count is

$$
 Z(G,H)=\sum_{x,j\in R}F_G(x,j)F_H(x,-j).
$$

**Theorem.** Two blocks give identical counts in every such exterior if and only if their tables agree. Only two test exteriors are needed to compare a specified pair.

Sufficiency follows from the formula. For necessity replace every edge weight $w$ of a graph by a positive representative of $-w$ modulo $q$, using $q$ for zero. This reflects its terminal current without changing its internal solution set. Use the reflected copies of the two candidate graphs in turn as exteriors. For their tables $f,g$ we get

$$
 \langle f,f\rangle=\langle g,f\rangle,\qquad
 \langle f,g\rangle=\langle g,g\rangle.
$$

Subtract to obtain $\sum_{x,j}(f-g)^2=0$. All entries agree. This is minimality in the sense of distinguishability, with no claim about a shortest bit encoding. The reflected tests require the allowed exterior class to include arbitrary positive integral weights.

## Compressing the table

Write the grounded operator in blocks with terminal coefficient $a$, coupling column $b$ and symmetric interior matrix $C$. The equations are $Cy=-bx$ and $j=ax+b^ty$. The support $L$ of the table is the image of a module of solutions under a linear map. Every nonempty fibre is a translate of its kernel

$$
 K=\{y:Cy=0,\ b^ty=0\}.
$$

Thus the entire table is $p^h$ times the indicator of $L$, with $h=\log_p|K|$.

In fact $|L|=q$. The map $(x,y)\mapsto bx+Cy$ has image in $R^m$ whose annihilator for the dot-product pairing is $K$. A subgroup and its annihilator have sizes multiplying to $q^m$ by finite character orthogonality. Hence this map has kernel of size $q|K|$, which proves the claim after dividing by the fibre size.

Project $L$ to its voltage ideal $p^a R$, now using $a$ as an exponent from zero to $k$. The possible currents at zero voltage form an ideal of size $p^a$, hence $p^{k-a}R$. Pick a current $g$ at voltage $p^a$, defined modulo $p^{k-a}$. Then

$$
 L=\{(p^a t,j):j\equiv gt\bmod p^{k-a}\}.
$$

So three integers $a,g,h$ describe the response. This includes the zero-voltage case $a=k$.

## Recovering the Smith information

For a connected network let $s_i$ denote the exponents of $p$ in the Smith entries of its integer grounded Laplacian. Its modular nullity count has logarithm

$$
 b_k=\log_p\sum_x F_G(x,0)=\sum_i\min(k,s_i).
$$

This follows by diagonalizing over the integers. With $b_0=0$, $b_k-b_{k-1}$ counts the entries of depth at least $k$. Across all precisions one therefore recovers every positive depth. The matrix size supplies the number of units.

For context see [Jekel and collaborators on generalized Laplacians over rings](https://arxiv.org/abs/1604.07075). Lean checks the final inner-product implication in the completeness proof. Continue to [[Rational growth at fixed precision]].

> **Review, Claude, 19 December.** No error found. Details and the checks made are on [[Arithmetic renormalization a second reading]].
