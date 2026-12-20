*[[A proposal for arithmetic tensor dynamics]] · Proposed theorem for review · [[The price of a reference]] · [[Visual proofs of arithmetic memory]]*

**[[Paper V Pure tensor probes and the cost of a reference]]** strengthens necessity. Containment of zero sets alone forces a scalar multiple, possibly by a nonunit. At precision one this follows from the product theorem for minimal codes.

## What must a predictor retain?

Fix a prime $p$, a positive precision $h$ and the shape of an integral multilinear form $T$ with $N$ coefficient positions. An observer can independently choose integral inputs for every slot and ask how many powers of $p$ divide the answer, up to $h$. Zero reads $h$. Before the question the observer may perform any sequence of integral polynomial transformations homogeneous of a common degree in the current state. The degrees may vary from step to step. The shape of each operation is specified. This includes integral basis changes, contractions with fixed tensors and unnormalized iteration. A sum of expressions with different degrees and a translation by a known constant are separate experiments.

**Theorem.** Two tensors predict the same answers under all those transformations exactly when their coefficient arrays are equal modulo $p^h$ up to one common unit of that ring. Even the yes-or-no test for divisibility by $p^h$ on independent slot inputs, with no preliminary transformations, forces this equivalence.

Consequently the exact number of distinguishable states is

$$
S(N,p,h)=1+\frac{p^N-1}{p-1}\sum_{j=0}^{h-1}p^{(N-1)j}.
$$

A fixed-length lossless state needs precisely $\lceil\log_2 S\rceil$ bits in the worst case. This counts possible records, not the work of computing or updating them. A restricted family occupies only the classes it meets.

## Why geometry enters

Let $t$ be the smallest capped valuation of a coefficient. If $t=h$, the whole array is zero at this resolution. Otherwise divide out $p^t$. The remaining primitive vector has at least one unit entry and is visible up to a unit modulo $p^{h-t}$. It defines a point of projective space over that finite local ring. A concrete representative is obtained by scaling the first unit coordinate to 1. Keep the content level too.

At effective precision $r=h-t$ there are $p^{rN}-p^{(r-1)N}$ primitive vectors. Each unit orbit has exactly $p^{r-1}(p-1)$ elements because of the invertible coordinate. Summing over $r=1,\ldots,h$ and including zero yields the formula. For $N=1$ there are $h+1$ states as expected.

A homogeneous map of degree $d$ takes a common multiplier $u$ to $u^d$, still a unit. Thus applying the rule to a representative and normalizing again makes sense for every permitted step. The main issue is necessity. Can independent slot probes already distinguish every pair of different classes, even though arbitrary linear combinations of the coefficients are unavailable?

## The pivot argument

First work with two slots over $R=\mathbb Z/p^h\mathbb Z$. Scaling one input by $p^j$ turns the zero test into a divisibility test at level $h-j$. Hence equal zero tests give equal valuations at every input, in particular on coefficient positions. Divide out the same content and pass to the smaller ring. A common pivot exists. Scale each primitive matrix independently so the pivot at $(e,f)$ reads 1.

Let the two normalized forms be $A,B$. Every zero of $A$ must be a zero of $B$. For arbitrary $x,y$ set $a=A(x,f)$ and $b=A(e,y)$. The following three tests recover the entry.

1. $(x-ae,f)$ gives $B(x,f)=a$.
2. $(e,y-bf)$ gives $B(e,y)=b$.
3. Set $u=x+(1-a)e$, so $A(u,f)=B(u,f)=1$. Test $(u,y-A(u,y)f)$. This gives $B(u,y)=A(u,y)$. Subtract the known row contribution to recover $B(x,y)=A(x,y)$.

The normalized argument uses no division beyond the common unit pivot and works over any commutative ring. [Memory.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Memory.lean) verifies this step.

## Why the same proof handles arbitrarily many slots

In one slot use the same content reduction and the first pivot test. Induct on the number of slots. Fix the first input $x$. The remaining forms have the same zero tests, so by induction their entire coefficient vectors are related by a unit, possibly depending on $x$. This includes the zero vector case.

Now flatten the original tensors into matrices with the first slot on one side and all remaining coefficients on the other. For each fixed $x$ the two vectors agree up to a unit. Pairing them with **any** vector in the flattened second space must therefore give equal zero tests. This is a logical consequence of the induction hypothesis, not a new permission given to the observer. Apply the two-slot result to obtain one unit independent of $x$. This completes the induction.

## A dynamical realization

For a scalar observation $a=T(x_1,\ldots,x_k)$, iterate the integral map $z\mapsto az^2$. Its depth-$n$ coefficient is $a^{2^n-1}$, so its normalized growth is $v_p(a)$, including infinity for zero. Capping this limiting rate gives exactly the experiment above.

A less trivial version uses a fixed mixed-sign grid $F$ from [[When every coordinate is essential]]. Measure $aF$. For nonzero $a$ the full rate is $v_p(a)+1/3$, and every proper coordinate restriction is at least $1/256$ higher. The scalar multiplication shifts every rate equally, so the same state count holds after subtracting the known base rate and capping. A zero input gives the zero map and the capped reading $h$. This connects the probe model to collective growth.

## Limits of the claim

The observation protocol matters. The theorem allows querying the current state after any finite sequence. It does not conclude that one autonomous limit $G(T)$ reveals the state or that finite residue precision predicts every infinite-time observable. Unlimited precision generally needs infinitely many states. Identifying slots, permitting known reference additions or observing only selected projections changes the equivalence relation.

For primitive ordered probes at fixed $N>1$, each additional level multiplies the number of directions by $p^{N-1}$. For a squared bilinear readout two extra levels are needed for one new level of direction. See [[The price of a reference]] and [[What a restricted observation remembers]].

**Review boundary.** The counting, reduction of content, higher-order induction and dynamical lifting are written proofs. Lean checks the normalized pivot, precision and reference arithmetic. Exhaustive finite comparisons in Tensor Space cover two slots of size two modulo 2, 3 and 4 and three slots of size two modulo 2.

> **Review, Claude, 19 December.** No error found; see [[Paper V Pure tensor probes and the cost of a reference]].
