*[[Paper III Moving prices in arithmetic tensor powers]] · Proposed proof for review*

**Proposition.** The same $T$ is sharp for at most five rectangles in the continuous model. It suffices to exclude a saving at $t=T$ since each relative charge decreases with $t$.

Use the three corner thresholds $h_i$ from the proof of [[The sharp threshold for four rectangles]]. Assume their sum exceeds one and each is positive. The uncovered region has $x_i<h_i$ and coordinate infima $l_i=\max(0,1-h_j-h_k)$. Call the remaining two lower corners $a,b$. If either is coordinatewise at most $l$, four boxes suffice. Otherwise the nonempty sets of indices with $a_i>l_i$ and $b_i>l_i$ are disjoint, since points approach each infimum. After swapping and permuting, the first set is $\{1\}$ and the second is $\{2\}$ or $\{2,3\}$. Let its size be $m$.

For each exceptional index $j$ of $b$ the remaining index $k$ satisfies $a_1+b_j+h_k\le1$. Otherwise the three strict upper bounds $\min(h_1,a_1),\min(h_j,b_j),h_k$ admit a point of sum one missed by both boxes. Indeed $a_1\le h_1$ and $b_j\le h_j$, since each box must meet the uncovered region.

## An integer check

Put $A=\sum a_i$, $B=\sum b_i$. Summing the cross inequalities and adding the nonexceptional coordinates gives

$$
 mA+B+(m-1)h_2+h_3\le m+l_1+m l_2+2l_3.
$$

Use $a',b',c'$ equal respectively to $1,m,2$ when the corresponding $l_i$ is positive and zero otherwise. Expanding the positive parts and collecting terms yields a weighted sum of $(h_1,h_2,h_3,A,B)$ at most $d=m+a'+b'+c'$, with weights

$$
 w=(b'+c',\,m-1+a'+c',\,1+a'+b',\,m,\,1).
$$

Let $W=\sum w_i$. Divide each cost of positive weight into $w_i$ equal pieces and ignore zero weights. The arithmetic-geometric mean bounds the sum below by $W(e^{-Td}/\prod w_i^{w_i})^{1/W}$. This is at least one because

$$
 W^{3W}2^{6d}\ge7^{7d}\left(\prod w_i^{w_i}\right)^3.
$$

Here $0^0=1$ and $e^{3T}=7^7/2^6$. There are just sixteen integer checks, two choices of $m$ and eight sign patterns. The Lean theorem five_boxes verifies all sixteen. This leaves six or more boxes, and unrestricted decompositions, open.
