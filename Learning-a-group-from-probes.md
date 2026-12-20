# Learning a group from probes

*[[Finite groups as tensors]] · Research note 6 · 19 December 2026*

A learning cost needs an oracle. Here labels are arbitrary, the identity is known and one question reads $R_p(g)$ for a chosen label. No label for a product is returned.

## A sharp promise problem

For $n\ge2$ distinguish $C_p^n$ from $C_{p^2}\times C_p^{n-2}$. Worst-case exact identification requires and suffices with $p^{n-1}$ distinct nonidentity questions, adaptive or fixed. A single bit per question suffices, testing whether $(1-e_g)^p$ vanishes modulo $p$. Indeed it reduces to $1-e_{g^p}$.

In the second group exactly $p^{n-1}$ elements satisfy $g^p=1$, including the identity. One more query than the number of nonidentity elements in that set forces a witness. Conversely any shorter all-order-$p$ transcript fits either group by assigning the queried labels to distinct nonidentity elements killed by $p$. This also defeats adaptive strategies along that transcript. It says nothing about an oracle returning actual product labels.

## A failure no number of single questions fixes

Compare $C_p^3$ to the upper unitriangular three by three group over $\mathbb F_p$ for odd $p$. In coordinates the latter multiplies by

$$
(a,b,c)(u,v,w)=(a+u,b+v,c+w+av).
$$

Raising to power $r$ gives $(ra,rb,rc+\binom r2 ab)$. Thus every nonidentity element has order $p$ in both groups. Even the full collection of marked single-element readings at **every** prime agrees under any identity-preserving relabeling.

Allow one more operation, forming a commutator before reading. Infinity now detects commuting. The test in the second group is $av-bu=0$. There are $p^2$ choices for $(u,v)$ when $(a,b)=0$, otherwise $p$ choices. The two central coordinates are free. Hence exactly $p^3(p^2+p-1)$ ordered pairs commute, giving 297 of 729 at three. All 729 commute in the abelian case.

## How many paired questions?

For this promise there is a simple deterministic strategy. Fix a nonidentity label and compare with up to $p^2-1$ other distinct nonidentity labels. A noncentral element has only $p^2-2$ possible commuting partners after excluding itself and the identity. A failed search therefore certifies a central label under the nonabelian hypothesis. Try up to $p$ different first labels, since the center contains only $p-1$ nonidentity labels. A single noncommuting pair settles the question.

**A cheaper fixed schedule.** Arrange $p^2$ nonidentity labels in a circle. Ask each label about its next $(p+1)/2$ neighbors, for $p^2(p+1)/2$ questions. Suppose all queried pairs commute. In the unitriangular group delete the at most $p-1$ central labels. The remaining query graph stays connected. Disconnecting it would require two gaps of at least $(p+1)/2$ deletions each. Along every remaining edge the two nonzero planar vectors are proportional, so all remaining labels belong to one line in the plane lifted through the center. That lift contains only $p^2-1$ nonidentity elements, including every deleted label. This contradicts the sample size.

## Exactly fourteen questions on nine labels at three

The circle takes 18 fixed questions. We can do better. Number nine distinct nonidentity labels from 0 to 8 as temporary indices. Take the binary cube on indices 0 through 7, joining indices differing in one bit. Replace the edge from 0 to 1 by a path through 8 and add the edge from 8 to 7. This gives 14 edges. The [finite check](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/survey.py) verifies connectivity after each of the 36 possible double deletions. The same holds for fewer deletions, since any two surviving vertices can be retained when extending a deletion to two. The preceding line argument now applies unchanged.

Conversely, along the all-commuting transcript any schedule of at most 13 questions using at most nine labels has a vertex of degree at most two after padding to nine labels. Assign its neighbors to the two nonidentity central elements, using arbitrary other vertices to fill any unused central places. Assign the chosen vertex to a noncentral element over one planar line and the six remaining vertices to the six noncentral elements over a different line. Every queried edge commutes. Thus that transcript can occur in either group, even if the choice of edges was adaptive.

The nine-label budget matters. Does querying more labels ever save questions? See [[The growth spectrum of a group]] for the individual measurement.
