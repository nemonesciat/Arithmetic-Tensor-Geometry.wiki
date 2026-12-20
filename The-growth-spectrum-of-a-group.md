# The growth spectrum of a group

*[[Finite groups as tensors]] · Research note 3 · 19 December 2026*

Write $c_p$ for the minimum coefficient valuation in the group basis, with $c_p(0)=\infty$. Mark a group element and read

$$
R_p(g)=\lim_{N\to\infty} c_p((1-e_g)^N)/N .
$$

Using just repeated squaring gives the same answer. The spectrum here means the multiset of readings, one per element at a specified prime. It depends on the marked basis. [[Group tensors in the asymptotic spectrum]] treats a different invariant.

## The finite calculation

The identity gives infinity. If the order $m$ has a nontrivial factor coprime to $p$, evaluate the cyclic subalgebra modulo $p$ at a nonidentity $m$th root of unity in the algebraic closure. Every power evaluates nontrivially, hence every minimum is zero.

If $m=p^a>1$, put $s=m/p$ and $d=m-s$. For $N\ge1$,

$$
c_p((1-e_g)^N)=\max(0,\lfloor (N-s)/d\rfloor),\qquad R_p(g)=1/d.
$$

This is a cyclic divisibility result already implied by Weisman and Wilson. See [Clark and Schauz, §4.3](https://arxiv.org/pdf/2201.02763#page=15). Here is a direct proof in tensor coordinates.

Set $X=e_g-1$. The powers from zero to $m-1$ form a unimodular triangular basis of the cyclic subring. Reduce by

$$
X^m=-\sum_{i=1}^{m-1}\binom mi X^i.
$$

Give a nonzero term $bX^i$ weight $d v_p(b)+i$. The binomial valuation is $a-v_p(i)$ since all coefficients of $(1+X)^{m-1}$ are units modulo $p$, by dividing $1+X^m$ by $1+X$ there. Every replacement has weight at least $m$, with equality only at $i=s$. Indeed valuation at least two gives weight strictly above $m$, and valuation one requires a positive multiple of $s$.

Following the unique equal-weight choice takes $t=\max(0,\lfloor(N-s)/d\rfloor)$ steps and ends at degree $N-td<m$ with coefficient valuation $t$. All other paths have strictly greater weight and cannot cancel that term. No final term has valuation below $t$, since $(t-1)d+m-1=td+s-1<N$ when $t>0$. This proves the formula.

## Reconstruction

Count the readings for orders dividing $p^j$, including the identity. This yields $K_{p,j}=|\{g:g^{p^j}=1\}|$. The counts multiply under direct product by pairing solutions. Mixed orders such as six have zero readings everywhere and are invisible individually.

For finite abelian $A$ write $m_a$ for the multiplicity of $C_{p^a}$ in the primary part. By the structure theorem,

$$
b_j=\log_p K_{p,j}=\sum_a m_a\min(j,a),\qquad
m_j=2b_j-b_{j-1}-b_{j+1}\quad(j\ge1).
$$

Thus the histograms over all primes reconstruct $A$ up to isomorphism. For $C_4$ the sequence begins $0,1,2,2$ and for $C_2^2$ it begins $0,2,2,2$. See [[Learning a group from probes]] for the failure outside this class.

## Why ordinary powers cannot give transcendence

Even for arbitrary $x\in\mathbb Z[G]$, left multiplication by $x^N$ has columns permuting the coefficients of $x^N$. Thus the same minimum is read from $L_x^N$. If the matrix is nilpotent the eventual answer is infinity. Otherwise let $\alpha$ be the least valuation of a nonzero eigenvalue over a finite splitting extension of the $p$-adics, normalized by $v(p)=1$.

Apply the matrix power to an eigenvector with minimum coordinate valuation zero to obtain $c_p(x^N)\le N\alpha$. In Jordan form each nonzero entry for large $N$ is $\binom Nj\lambda^{N-j}$ with bounded $j$. Its valuation is at least $N\alpha-O(1)$, and conjugating back costs only a constant. The limit is $\alpha$, rational. This rules out the transcendental mechanism of Paper I for ordinary associative powers. An observation or projection interposed at each step changes the problem.
