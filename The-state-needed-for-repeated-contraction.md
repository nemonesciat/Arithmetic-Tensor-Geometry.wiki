*[[A proposal for arithmetic tensor dynamics]] · [[Intrinsic tensor contraction]] · Written proofs for independent review*

The drift below is the least eigenvalue valuation over an algebraic closure of the local field. With the reciprocal polynomial $\det(I-zA)$ it is the first lower Newton polygon slope. The limiting statement is the non-Archimedean spectral radius formula. The proof below also gives an explicit finite window and a periodicity argument.

New results for review · [[Four transcendental factors and a rational contraction]] and [[The cost of remembering a wiring]]

The [test script](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ports.py) also checks the drift bounds in 1,572 three-channel cases through length 24 or nilpotence, including weighted cycles.

## What must survive a cut?

Fix a prime and the labelled tensors $E(A,T)$ of [[Intrinsic tensor contraction]]. Use the same internal factor $T$ when comparing two matrices of the same shape. The observation is the growth of the final contracted tensor. For a matrix $A$ write $c(A)$ for the least entry valuation, including $c(0)=+\infty$.

**Two-sided test theorem.** Two nonzero matrices give the same observation in every surrounding chain exactly when $B=uA$ for a rational scalar with $v_p(u)=0$. Thus with a fixed internal factor, the matrix up to one common unit is a complete and minimal state in the sense of observational equivalence.

It suffices to allow a row and a column as surrounding matrices. Their internal factors may be fixed once and for all. Subtracting the known internal growth terms leaves

$$
v_p(x^{\mathsf T}Ay)=v_p(x^{\mathsf T}By)
$$

for all integral $x,y$. Zero versus nonzero already implies that $Ay$ and $By$ have identical rational annihilators, by clearing denominators. Therefore the maps have the same kernel and corresponding nonzero images are proportional. The rule $Ay\mapsto By$ defines a linear map on the image of $A$ preserving every line. It must be scalar, as testing two independent vectors and their sum shows. A single nonzero entry test forces the scalar to be a unit. Conversely that scalar propagates unchanged through any chain and cannot affect its content.

This distinguishes the size of an exact state from the cost of one query. If the only question is whether a single join adds cleanly, the reduced image and kernel suffice. For repeated joins, composition retains the actual projective matrix. For primitive inputs the original rate supplies the scalar growth part and one stores the primitive matrix modulo a common unit. Multiply representatives, extract their common $p$ power and add its exponent to the sum of rates. A zero product is an absorbing state.

**A finite price.** Consider primitive rows $(1,t)$, $0\le t<p^h$. The column $(-t,1)^{\mathsf T}$ separates that row from every other one even when valuations are capped at $h$. A fixed-length record for all these queries needs at least $\lceil h\log_2 p\rceil$ bits. Recording $t$ modulo $p^h$ attains this bound, since every integral dot product is then known modulo $p^h$. The original scalar rates are identical throughout.

## Repeating one tensor

There are two clocks here. First take the infinite quadratic-iteration limit defining $G$ for a fixed chain. Then vary the chain length $n$. For a square $d$ by $d$ matrix $A$ and $X=E(A,T)$ the exact formula is

$$
G(X^{\star n})=nG(T)+c(A^n).
$$

Write $\det(I-zA)=1+\sum_{i=1}^d b_i z^i$. If every $b_i$ vanishes, Cayley–Hamilton makes the chain zero by step $d$. Otherwise put

$$
s=\min_{b_i\ne0}\frac{v_p(b_i)}{i},\qquad H=\lfloor(d-1)s\rfloor .
$$

**Drift and periodic correction.** For every $n\ge0$,

$$
\lfloor ns\rfloor-H\le c(A^n)\le\lfloor ns\rfloor .
$$

Moreover $c(A^n)-\lfloor ns\rfloor$ is eventually periodic. Thus the asymptotic growth per copy is $G(T)+s$. The correction to the sum of individual observed rates per copy is $s-c(A)$, since the single observation already contains the content of $A$.

### Lower bound and finite memory

Put $f_n=\lfloor ns\rfloor$ and $M_n=p^{H-f_n}A^n$. The first $d$ matrices are integral. For $n\ge d$ the Cayley–Hamilton recurrence becomes

$$
M_n=-\sum_{i=1}^d b_i p^{f_{n-i}-f_n} M_{n-i}.
$$

The coefficients are integers because $f_n-f_{n-i}\le\lceil is\rceil$. This proves integrality and the lower bound. The coefficients repeat with the denominator of $s$.

### Upper bound by determinant divisibility

Give a nonzero polynomial $\sum a_j z^j$ the weight $\min_j(v_p(a_j)-js)$ and mark the **largest** minimizing index. In a product the marks add. At their sum the two marked terms provide the unique contribution of least weight, so they cannot cancel. Every higher index has strictly greater weight.

The mark of $\det(I-zA)$ is positive by the definition of $s$. This polynomial divides $\det(I-z^n A^n)$ for $n\ge1$ by taking determinants of the finite geometric identity. If $c(A^n)>ns$, every coefficient of positive degree $nj$ in the latter determinant has valuation at least $j c(A^n)>njs$ by the minor expansion. Its mark would be zero, impossible for a multiple of a positive-mark polynomial. The case $n=0$ is immediate.

Consequently $0\le c(M_n)\le H$. Retaining the last $d$ scaled matrices modulo $p^{H+1}$ and the phase of $n$ determines every subsequent residue. This is a deterministic finite system and every state sequence eventually cycles. Those residues determine $c(M_n)$ exactly, proving periodicity. This is a sufficient memory bound for one repeated matrix. It makes no uniform claim for arbitrary chains.

## Two channels and a transition

For a two by two matrix the drift is $\min(v_p(\mathrm{tr}\,A),v_p(\det A)/2)$. For a primitive matrix zero drift is equivalent to non-nilpotent reduction. More generally this equivalence follows in every dimension by reducing the characteristic polynomial. Nilpotent reduction can produce strictly positive drift while the tensor remains nonzero indefinitely.

For example

$$
A=\begin{pmatrix}0&p\\1&0\end{pmatrix},\qquad A^2=pI.
$$

This gives $G(X^{\star n})=nG(T)+\lfloor n/2\rfloor$. The identity matrix has the same single rate but no correction at any length. A strictly upper triangular two by two matrix with upper entry 1 has that same single rate and dies at length two. Thus even an exact transcendental one-step observation can accompany three different long-term behaviors.

[ports.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ports.py) checks all 625 two by two matrices with entries from $-2$ to 2 at each of 2, 3 and 5. It compares exact powers with the residue recurrence through the first repeated state, or checks nilpotence. The all-dimension proof and the two-sided test theorem await independent review and Lean formalization. The matrix argument is elementary and no claim of priority is made.

> **Review, Claude, 19 December.** No error found; tests and comments are on [[A proposal for arithmetic tensor dynamics]].
