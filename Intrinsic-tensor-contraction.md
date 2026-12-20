*[[A proposal for arithmetic tensor dynamics]] · [[Recovering a tensor from its own growth]] · Proposed results for review*

New results for review · [[Four transcendental factors and a rational contraction]] and [[The cost of remembering a wiring]]

**Beyond uniform blocks.** [[When adding two transcendentals erases their growth]] gives a proposed sum with transcendental path rates and rational output.

## Can two growth rates predict a contraction?

Yes on closed families with a compatible interface. Even transcendental inputs with all their digits available can fail outside such families. Here $G$ is the minimum coefficient valuation of the diagonal quadratic iterate divided by $2^n$ in the limit, at one fixed prime. Assign the zero tensor rate $+\infty$.

There are two distinct tests. The first uses the original three-coordinate tensors and fixed copy tensors. The second has a genuine sum over a shared index. Neither requires evaluating a polynomial at an externally chosen real number.

## Alignment already matters in three coordinates

For cyclic $T_s$ as in [[Recovering a tensor from its own growth]], contract corresponding coefficient slots against three copy tensors $\Delta_{abc}=[a=b=c]$, retaining one external leg at each copy. This computes entrywise multiplication $T_s\odot T_t$ in the chosen basis. This wiring is basis dependent.

For $s+t=2u$ componentwise the resulting six coefficients are the squares of the corresponding coefficients of $T_u$. Thus

$$
G(T_s\odot T_t)=2G(T_u).
$$

Indeed the squared coefficients double the cost of every term. At every depth the same leading choices work, including ties. In the proof of [[An irrational divisibility limit]] the residual unit coefficients are still 1 and the monomial exponent update is identical, so the no-cancellation induction is unchanged. Equivalently the shifted recurrence has subtraction 2 instead of 1 and starts at $2u$. Every coordinate valuation doubles. This squares coefficients before iteration, not the polynomials after iteration.

For aligned copies the output rate is exactly the sum. More generally multiplying the two input tensors independently by integer scalars shifts their rates by the respective valuations and preserves this identity because the scalar exponent at depth $n$ is $2^n-1$.

Now take $s=(1,3,31)$. The second tensor can have either the same triple or the rotation $t=(31,1,3)$. Both input pairs have rates $(L_{31},L_{31})$. In the second case the average is $(16,2,17)$, cyclically $(2,17,16)$. Hence the two outputs are

$$
2L_{31}\in(0,2),\qquad 2G(T_{(2,17,16)})\in(2,4).
$$

Both are transcendental by the recovery formula (the second descent starts at 14 with 15 steps and passes 30). This refutes **every** function of just the two rates for this wiring. One can repair the loss on this family by recording each rotation relative to the external labels and using the decoder. Only the relative orientation matters for the resulting rate.

## A summed contraction with a closed arithmetic law

Let $T,U$ be cyclic factors or their finite Kronecker products as in [[Recovering products from one growth rate]]. For a nonzero rectangular integral matrix $A$ define $E(A,T)$ to be the direct sum over labels $(i,j)$ of $A_{ij}T$. Its two input legs and its output leg each carry the pair of labels. Its only surviving coefficients have identical labels on all three legs. Put $c(A)=\min_{ij}v_p(A_{ij})$. Then

$$
G(E(A,T))=G(T)+c(A).
$$

Indeed blocks iterate independently. At depth $n$ each nonzero block adds $(2^n-1)v_p(A_{ij})$ to the coefficient minimum for $T$. Minimize and divide by $2^n$.

Pair the three right label legs of the first tensor with the three left label legs of the second, summing over each pair. Keep the outer labels and pair the remaining internal coordinates by Kronecker product. These are ordinary coordinate contractions using the specified bases. The three shared indices have to agree, leaving exactly one sum. Thus

$$
E(A,T)\star E(B,U)=E(AB,T\otimes U).
$$

For $A=p^a A_0$ and $B=p^b B_0$ with primitive matrices at $p$, the product theorem gives

$$
G(X\star Y)=G(X)+G(Y)+c(A_0B_0).
$$

Consequently **addition alone works exactly when the reduced product is nonzero**, or equivalently when the image of the second reduction is not contained in the kernel of the first. The correction counts the successive powers of $p$ through which that entire product still vanishes. An identically zero product costs infinity.

This is a restricted contraction of labelled dynamical tensors. A generic contraction may have no quadratic self-map as its output at all.

## A closed family and a sharp obstruction

For square labels restrict to matrices whose primitive reduction fixes a specified nonzero vector. This condition is closed under normalized multiplication, so growth is additive for every finite chain. Invertible reductions furnish another closed family. Even rectangular chains work with compatible fixed vectors at successive interfaces.

For arbitrary labels take $A=(1,1)$ and $B_N=(1,p^N-1)^{\mathsf T}$ for any $N\ge1$. Both are primitive, positive and have full support, with exactly the same reductions for all $N$. The product is $p^N$. The input growth rates are constant and the correction is $N$. With distinct independent cyclic factors the two inputs and every output are transcendental. No fixed number of residue digits works uniformly either, since all $N$ above that precision look alike.

## Audit

[Contraction.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Contraction.lean) treats the doubled recurrence, the distinct signals, the three-label sum, extraction of powers, exact divisibility criterion and cancellation identity. The polynomial interpretation, block limits and product argument are written proofs for review. [ports.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ports.py) checks the wiring and unbounded-loss examples at three primes.

Continue to [[The state needed for repeated contraction]]. For encoding operations by powers of an auxiliary transcendental see [[Encoding tensor operations in one number]].

> **Review, Claude, 19 December.** No error found; tests and comments are on [[A proposal for arithmetic tensor dynamics]].
