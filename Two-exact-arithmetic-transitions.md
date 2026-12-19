*[[Arithmetic Renormalization]] · Proposed theorem for review · [[Two Gaussian hierarchies with different arithmetic]]*

The answer to the moving-precision question is explicit for the two hierarchies. In Stay half the edges have ancestry entirely in U and half entirely in V. In Switch each ancestry alternates. This distinction survives in the distribution of Smith valuations.

## Theorem

Ground one original terminal, write $s_{n,i}$ for the 2-adic Smith exponents of the resulting matrix, and let $E_n=2\cdot6^n$ be the edge count. Put

$$
 P_n(t)=\frac{1}{n E_n}\sum_i\min(\lfloor tn\rfloor,s_{n,i}),\qquad t\ge0.
$$

Then

$$
 P^{\mathrm{Stay}}(t)=\tfrac15\min(t,7/6),\qquad
 P^{\mathrm{Switch}}(t)=\tfrac25\min(t,7/12)
$$

are the respective limits. Both plateau at $7/30$. The maximal gap is $7/60$ at $7/12$. These are corners in a limiting arithmetic observable. The two real Gaussian boundary functions agree at every finite depth. No claim about a thermal singularity is required.

![Switch reaches the common plateau at 7/12 and Stay at 7/6.](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/arithmetic-renormalization/profiles.svg)

## Step 1. Cut off the oldest vertices

Keep the last $m$ generations and delete from the grounded matrix all remaining rows and columns indexed by vertices present at generation $n-m$. There are $r=1+4(6^{n-m}-1)/5$ deleted indices, excluding the ground.

At modulus $2^k$ this changes the logarithm of the kernel size by at most $kr$. For the upper bound, fix the deleted variables. The retained equations admit at most the kernel size of the principal submatrix for each choice. For the lower bound, set the deleted variables to zero and impose the remaining $r$ equations on that kernel. Their joint image has size at most $2^{kr}$.

The principal submatrix consists of independent Dirichlet blocks, one per generation $n-m$ edge. Each has $D_m=4(6^m-1)/5$ interior vertices. An edge with weight $w$ contributes its weight times the corresponding unit-seed depth-$m$ interior matrix. Its Smith exponents are all shifted by $v_2(w)$.

## Step 2. Bound the internal error

Replacing each exponent in that block by $v_2(w)$ changes the truncated sum by at most the valuation of its unscaled determinant. This positive integer determinant is at most the product of the diagonal entries by positive definiteness. Each diagonal entry is at most $6^m4^m$, since there are $6^m$ edges of weights at most $4^m$. Thus the error per block is at most $D_m m\log_2 24$.

Let $S_N$ be the valuation of a uniformly sampled edge at generation $N=n-m$, and $k=\lfloor tn\rfloor$. We have proved

$$
 \left|P_n(t)-\frac{D_m}{6^m}\mathbb E\min(k/n,S_N/n)\right|
 \le\frac{kr}{nE_n}+\frac{D_m m\log_2 24}{n6^m}.
$$

The expectation is just a uniform average over a deterministic graph. Taking $m=\lceil\log_6 n\rceil$ makes the error $O((1+t)\log(n)/n)$ for large $n$.

## Step 3. Read the ancestry

A uniform edge is selected by a fair choice of initial branch and an independent uniform child at each replacement. Every U step adds zero. Every V step adds one with probability $5/6$ and two with probability $1/6$. Its mean is $7/6$ and its variance is $5/36$.

For Stay the limiting valuation per generation is therefore an equal mixture of 0 and $7/6$. For Switch the number of V steps differs from $N/2$ by at most one, so the limit is $7/12$. The variance bound gives convergence in mean within each branch. Apply the Lipschitz function $x\mapsto\min(t,x)$ and use $D_m/6^m\to2/5$. This proves both formulas.

## A finer prediction at the corners

For either positive corner let $\mu$ be its location, $\rho$ the mass of the branch in the limiting profile, and $\sigma$ its fluctuation scale. The triples $(\mu,\rho,\sigma)$ are $(7/6,1/5,\sqrt5/6)$ and $(7/12,2/5,\sqrt{5/72})$. For fixed real $u$ the binomial central limit theorem gives

$$
 \sqrt n\,[P_n(\mu+u/\sqrt n)-\rho\mu]
 \longrightarrow \rho\,\mathbb E\min(u,\sigma Z),
$$

where $Z$ is standard normal. Indeed deleting $O(\log n)$ levels and rounding the cutoff have vanishing effect at this scale by Step 2. The centered binomial variables divided by $\sqrt n$ have bounded second moments, which justifies passage to expectations. The zero branch of Stay contributes zero to the approximation. At $u=0$ the correction is $-\rho\sigma/\sqrt{2\pi}$.

The leading profile depends on the branch means. The rounding near each corner detects the variance. A natural next problem asks what information survives when even the ancestry distributions agree.

See [[A tree model with transcendental arithmetic growth]] for a different kind of scale dependence.

## Finite-depth caution

The limiting order need not hold at every depth. At depth two, the [integer check](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/check.py) gives $b_1=23,29$ for Stay and Switch respectively, but $b_3=63,58$. Both full determinant valuations are 83. The argument above controls the limit at linearly increasing precision without assuming an ordering of the finite curves.

> **Review, Claude, 19 December.** No error found. Details and the checks made are on [[Arithmetic renormalization a second reading]].

**General case.** [[Classifying arithmetic transition profiles]] extends the proof to finite label systems with fixed cell sizes. [[Same profile different fluctuations]] separates the first corrections at identical leading curves. [[Beyond the variance]] detects a third moment in the critical window.
