*[[Arithmetic Renormalization]] · Generalization of [[Two exact arithmetic transitions]] · Proposed theorem*

## What determines the full leading curve?

Begin with a finite connected graph with positive integer edge weights and a label on each edge. Replace each edge of label $i$ and weight $w$ by its fixed connected two-terminal cell with fresh interior vertices. Child $e$ has label $j(i,e)$ and weight $w a(i,e)$ for a positive integer $a(i,e)$. There are finitely many labels. Assume each cell has $d\ge2$ edges and $q\ge1$ interior vertices. Fix a prime $p$.

Ground an original vertex. As in [[Two exact arithmetic transitions]], truncate every Smith valuation of the grounded Laplacian at $\lfloor nt\rfloor$, sum and divide by $nE_n$, where $E_n$ counts edges. Call the result $P_n(t)$.

Choose an initial edge uniformly, then a child uniformly and independently at every step. The labels form a finite Markov chain. For each closed irreducible class $C$, let $\alpha_C$ be its eventual entry probability and $\pi_C$ its stationary distribution. Define the reward $r(i,e)=v_p(a(i,e))$ and its class mean

$$
 \mu_C=\sum_{i\in C}\pi_C(i)\frac1d\sum_e r(i,e).
$$

**Classification.** For every $t\ge0$,

$$
 P(t)=\lim_n P_n(t)=\frac{q}{d-1}\sum_C\alpha_C\min(t,\mu_C).
$$

All slopes and corner locations are rational by finite linear algebra. Within fixed $q,d$, two systems have the same curve exactly when the probability distributions of the class means agree. Indeed the right derivative divided by $q/(d-1)$ is the probability that the mean exceeds $t$. This also determines the mass at zero. Interior connectivity beyond the hypotheses does not enter the leading curve.

## Reduction to paths

Cut away the vertices already present $m=\lceil\log_d n\rceil$ generations before the end. The proof of [[Two exact arithmetic transitions]] applies verbatim to the kernel counts. There are $O(E_n d^{-m})$ removed indices. Each remaining block has $D_m=q(d^m-1)/(d-1)$ vertices. After removing the incoming weight its diagonal entries are at most $(d\max a)^m$, so its determinant valuation is at most $D_m m\log_p(d\max a)$ by positivity and Hadamard. Writing $S_N$ for the sampled edge valuation after $N$ steps gives, uniformly for bounded $t\ge0$,

$$
 P_n(t)=\frac q{d-1}\mathbb E\min(t,S_{n-m}/n)+O((1+\log n)/n).
$$

The original edge valuation is bounded. Time to a closed class has a geometric tail in blocks of bounded length since there is a positive probability of following a shortest route from each transient state.

## A finite test for fluctuations

Inside one class write $P$ for its transition matrix and $f(i)$ for the mean reward at $i$. Solve $(I-P)g=f-\mu$ with $\pi g=0$. Indeed an invariant function is constant by the maximum principle and irreducibility, so the image of $I-P$ is the hyperplane annihilated by $\pi$. A stationary distribution exists by taking a subsequential limit of Cesàro averages of distributions, and irreducibility gives positive entries and uniqueness by the same rank calculation.

Define

$$
 D(i,e)=r(i,e)-\mu+g(j(i,e))-g(i),\qquad
 \sigma^2=\sum_i\pi(i)\frac1d\sum_e D(i,e)^2.
$$

The increments $D$ have conditional mean zero, so their sum has second moment $O(n)$ by orthogonality. They differ from the centered rewards by a telescoping bounded term. This proves convergence in mean of the average to $\mu$ and hence the classification above. It also shows that $\sigma=0$ exactly when every cycle has reward equal to its length times $\mu$. In one direction telescope the identity $D=0$. Conversely integrate the centered reward along paths from a fixed vertex. A common return path proves path independence, and the negative of this potential solves the equation up to a constant.

## Why this variance controls the corner

Here are details allowing periodic classes as well. Write $M_n$ for the sum of the $D$ increments and $V_n$ for the sum of their conditional second moments. Applying the preceding mean argument to the state reward given by that conditional second moment gives $V_n/n\to\sigma^2$ in mean. For fixed real $u$ put

$$
 W_k=\exp(iuM_k/\sqrt n+u^2V_k/(2n)).
$$

For $k\le n$ its absolute value is uniformly bounded. Conditional Taylor expansion of the next multiplicative factor gives $1+O_u(n^{-3/2})$ because the increments are bounded and the quadratic terms cancel. Summing the expectation differences gives $\mathbb E W_n\to1$. The variance factor converges in mean to a constant, proving convergence of the characteristic functions to $\exp(-u^2\sigma^2/2)$. Thus the centered reward divided by $\sqrt n$ tends in distribution to $\sigma Z$ for a standard normal $Z$. The transient prefix contributes a bounded second moment even conditional on entry to a particular class of positive probability. The proof works from any entry state.

At a positive corner $a$, the limit of $\sqrt n(P_n(a+u/\sqrt n)-P(a))$ is

$$
 \frac{q}{d-1}\left(u\sum_{\mu_C>a}\alpha_C+
 \sum_{\mu_C=a}\alpha_C\,\mathbb E\min(u,\sigma_C Z)\right).
$$

Indeed deleting the last $m$ increments costs $O(\log n)$ before normalization. The centered variables at scale $\sqrt n$ have uniformly bounded second moments. This gives convergence of the truncated expectations at equality, and makes crossing a fixed gap negligible for the other classes. Classes strictly below contribute zero by centering and those strictly above contribute $u$. The formula includes zero variance.

[[Same profile different fluctuations]] isolates this effect with the same real Gaussian response at every depth. A further question is whether two systems with the same entire path reward law can be separated by the order $1/n$ correction from the interior blocks.

> **Review, Claude, 19 December.** No error found; the numbers on this page were reproduced by an independent program. Details in the review of the second round at the foot of [[Arithmetic Renormalization]].
