*[[A proposal for arithmetic tensor dynamics]] · [[Intrinsic tensor contraction]] · Mixing examples for review*

The addition here is **tensor addition before iteration**. The statement is about two tensors with transcendental growth, not a claim that the sum of two positive copies of one transcendental number is rational.

## A sum whose growth is exactly three sevenths

Fix any prime $p$ and $B\ge30$. In the notation of [[Recovering a tensor from its own growth]] let

$$
T=T_{(1,3,B)},\qquad R=T_{(B,1,3)}.
$$

They have identical transcendental rates $L_B$ because they are cyclic rotations. Yet

$$
G(T+R)=3/7,\qquad G(T+T)=L_B+v_p(2).
$$

All coefficients on the common support are positive. There is no cancellation between opposite signs, and no assumption of an odd prime.

**Proof.** The diagonal coefficients of the sum are $p+p^B,p^3+p,p^B+p^3$. Their valuations are $(1,1,3)$, since each pair has unequal valuations. Each cross coefficient is the preceding diagonal coefficient divided by $p$. Thus the shifted valuation recurrence is exactly that for $(1,1,3)$. At a tie during iteration the two monomials have nonzero residual coefficients. The leading-exponent proof of [[An irrational divisibility limit]] works for arbitrary unit parts. In particular it gives exact coordinate minima.

Start with $(m,m,m+2)$, $m\ge1$. The next three shifted triples are

$$
(2m,2m-1,2m+1),\quad(4m,4m-2,4m-1),\quad(8m-2,8m-4,8m-4).
$$

Rotate once to recover the initial shape. Starting at $m_0=1$ we obtain $m_{k+1}=8m_k-4$ and hence

$$
m_k=\frac47+\frac37\,8^k.
$$

The minima at intermediate steps are $2m_k-1$ and $4m_k-2$. Dividing each subsequence by its own $2^n$ gives $3/7$ throughout in the limit. Removing the bounded coordinate shifts does not affect it. The formula for $T+T$ follows from scaling by 2.

## How this becomes a summed contraction

Use two shared labels with blocks $T,R$ on the left and identical blocks $U,U$ on the right. There is one outer label on each side. Use the three-leg pairing in [[Intrinsic tensor contraction]]. The output is exactly

$$
T\otimes U+R\otimes U=(T+R)\otimes U.
$$

For a cyclic factor $U$ the product proof applies because the sum still has an exact minimum recurrence. Both path rates equal $L_B+G(U)$, while the output has rate $3/7+G(U)$. The discrepancy $3/7-L_B$ is transcendental and negative. This differs from the nonnegative integer correction in the uniform block model. Comparing with the two identical left blocks $T,T$ keeps even the two input direct-sum rates unchanged.

Take the one-dimensional multiplication tensor $U(x,y)=xy$ for a rational output, or take a cyclic $U$ to retain a transcendental output. Thus the choice of surviving factor matters.

**Why this happens.** Once the maps have been added, each node of the iteration tree can use a different summand. Following one summand for the entire tree misses these possibilities. The least valuation at each diagonal position can come from a different source. Here this changes a growing sequence of gaps into a periodic sequence.

## A rank-two sum with a rational answer

Take $U=T_{(1,1,3)}$ and change only its first diagonal coefficient by multiplying it by $1+p$ to produce $V$. They are linearly independent. Consider

$$
W=T\otimes U+R\otimes V.
$$

Since $T,R$ are independent as well, the flattening between left and right tensor factors has rank two over the rationals. Indeed dual functionals selecting the left factors produce independent images $U,V$. Both paths have rate $L_B+3/7$, yet **the sum has rational rate $6/7$**.

Here is the stability argument. For maps with the same ordered support, suppose corresponding nonzero weights have equal valuations and equal leading units modulo $p$. If one map attains the termwise valuation minimum in every coordinate at every iteration, so does the other. Induct on the polynomial iterates starting with the variables. Divide each new coordinate by its predicted prime power. Only minimizing terms remain modulo $p$, and their reductions agree by the preceding step. The nonzero reduced polynomial of the reference map therefore certifies the other map and propagates equality of the initial forms.

First apply this to $U,V$. Next compare $W$ with $(T+R)\otimes U$. At each supported position the two contributions on the left have strictly different valuations, since the original triples differ at every index. The right weights have identical valuations and residues after normalization, so the winning term and its initial unit are unchanged. The reference product attains every predicted minimum by [[Recovering products from one growth rate]]. Stability proves the claim. With $U=T_{(1,3,30)}$ instead, all four individual factors have transcendental growth and the output has rate $3/7+L_{30}$, still giving a transcendental discrepancy.

## A stronger example

[[Four transcendental factors and a rational contraction]] answers the question below in the given grid. The proof uses [[A finite certificate for crossed contraction]].

The rational flattening has rank two but the normalized leading coefficients still agree with a product model. Can one certify a rational output when every factor has transcendental growth and the leading data admit no such product comparison?

[Contraction.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Contraction.lean) checks the three-step recurrence and affine identity. The stability lemma, product interpretation and limit proof are written arguments awaiting review. [ports.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ports.py) compares exact polynomial valuations and initial forms at depths one and two for both choices of $U$, at 2, 3 and 5 with $B=31$.

> **Review, Claude, 19 December.** No error found; tests are on [[A proposal for arithmetic tensor dynamics]]. The first example is a case of a general rule: [[Addition in the cyclic family is a minimum]].
