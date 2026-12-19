**[[Transcendental coefficient growth]]** · Paper, Lean proof status and related literature.

Applications · [[Recovering a tensor from its own growth]] and [[Recovering products from one growth rate]]

*Investigation B · Proposed theorem for review · [[An irrational divisibility limit]]*

How many different numbers does the ternary example produce? Replace 30 by any integer $B\ge30$. There is an exact test for algebraic relations within this family.

**Proposed classification.** Two starting integers on the same forward orbit, allowing a shift, give constants related by a rational affine equation. Choosing one starting integer from each different orbit gives an algebraically independent family over $\mathbb Q$. There are infinitely many such orbits.

## 1. From coefficients to digits

Fix a prime $p$, put $s=(1,3,B)$ and take the cyclic integral map

$$
Q_i=X_i(p^{s_i}X_i+p^{s_{i-1}-1}X_{i-1}).
$$

Let $a_n$ be the least valuation among coefficients of its $n$th iterate. Write $L_B=\lim a_n/2^n$. The regularity and independence arguments of [[An irrational divisibility limit]] work unchanged. The shifted coordinate valuations start at $w=s$ and update by

$$
w'_i=w_i+\min(w_i,w_{i-1}-1).
$$

The differences from the minimum start at $(0,2,B-1)$, then $(0,1,B)$, $(0,0,B)$ and $(1,0,B)$. Rotate this last state to $(0,B,1)$. The minimum doubles at every step except the last of these three, when it falls one short of doubling.

Define $C(B)$ by starting at $c=1$ and performing $c\gets c+\min(c,j)$ for $j=B-1,B-2,\ldots,0$. The next phase starts after $B+1$ steps at $(0,C(B),1)$ up to rotation, with one shortfall at the last step. Hence

$$
B_0=B,\quad B_{k+1}=C(B_k),\qquad
n_0=3,\quad n_{k+1}=n_k+B_k+1,\qquad
L_B=1-\sum_{k\ge0}2^{-n_k}.
$$

The bounded shift between $a_n$ and the minimum of $w$ disappears after normalization. This is a digit formula for the complement $1-L_B$.

| Start | Next two phase lengths before the extra switch step | First four positions of ones in the complement |
|---:|---:|---|
| 30 | 332, 52515 | 3, 34, 367, 52883 |
| 31 | 357, 60890 | 3, 35, 393, 61284 |
| 32 | 383, 70263 | 3, 36, 420, 70684 |

The second position recovers $B$ by subtracting four. The constants are distinct, but distinctness alone is much weaker than independence.

## 2. Separation of neighbouring sequences

Put $r=\min\{j\ge0:2^j\ge B-j-1\}$. The first $r$ updates double $c$. Afterwards the descending argument of the minimum is always chosen. Therefore

$$
C(B)=2^r+\frac{(B-r)(B-r-1)}2.
$$

We need the quantitative bound

$$
\frac{C(D)}{C(B)}-1\ \ge\ \frac32\left(\frac{D}{B}-1\right)
\qquad(D>B\ge30).
$$

Indeed $r(B+1)$ either stays fixed or increases by one. In the first case $C(B+1)-C(B)=B-r$. In the second it is $2^r=B-r-1$. In either case the difference is at least $3B/4$, since $r+1\le B/4$. For the latter inequality use $r\le\lceil\log_2 B\rceil$ and $\log_2 B+2\le B/4$ for $B\ge30$. Summing differences and using $C(B)\le1+B(B-1)/2\le B^2/2$ proves the bound. The explicit formula also gives $C(B)\sim B^2/2$.

It follows that $C$ is strictly increasing and the ratio $C^k(D)/C^k(B)$ tends to infinity for every fixed $D>B$. Here $C^k$ denotes composition.

## 3. When two constants are related

If $D=C(B)$, dropping the first digit and shifting the tail gives

$$
L_B=\frac78-2^{-(B+1)}(1-L_D).
$$

Thus a shared forward iterate gives an affine relation with a nonzero rational slope. Injectivity of $C$ shows that two orbits meet precisely when the smaller start reaches the larger. Iterate until reaching or passing the larger integer to decide this in finitely many steps. In particular 30 and 332 give dependent numbers despite both being transcendental.

There are infinitely many integers outside the image of $C$ on this range, since its successive differences grow without bound. No two such integers belong to the same orbit.

## 4. Interleaving any finite set of distinct orbits

Choose a finite collection from distinct orbits. Advance each start until it first reaches a common integer threshold $H$ larger than all the original starts. The new starts, in increasing order, satisfy

$$
H\le D_1<\cdots<D_m<C(H)\le C(D_1).
$$

Advancing replaces each constant by an invertible rational affine transform, preserving the question of algebraic independence.

At level $k$ the phase parameters $C^k(D_i)$ occur in the indicated order followed by $C^{k+1}(D_1)$. The ratio across each adjacent pair tends to infinity by §2, including the last pair by comparing $D_m$ with $C(D_1)$. The digit position $n_{k+1}(D_i)$ is asymptotic to $C^k(D_i)$ since consecutive phase parameters have ratios tending to infinity and all earlier terms have negligible sum. Consequently the union of the digit positions, after a finite initial part, has no coincidences and in increasing order satisfies $N_{j+1}/N_j\to\infty$. Every coordinate contributes infinitely many times.

## 5. Why even a polynomial relation is impossible

Let $x=(L_{D_1},\ldots,L_{D_m})$ and let $x_j$ truncate every complementary series through position $N_j$, subtracting the partial sums from 1. All coordinates have denominator dividing $2^{N_j}$ and the maximum error is at most $2^{1-N_{j+1}}$.

Suppose a nonzero integer polynomial $P$ of least total degree $d$ among relations vanished at $x$. Its gradient is bounded on the unit cube. Thus $|P(x_j)|\le K2^{1-N_{j+1}}$. A nonzero value would be at least $2^{-dN_j}$ by clearing denominators. Therefore $P(x_j)=0$ for all sufficiently large $j$.

Each successive truncation now changes just one coordinate. For any chosen coordinate take the infinitely many steps changing it. The difference quotient of $P$ is zero along those segments, so the corresponding partial derivative vanishes at $x$ by continuity. Some partial derivative is a nonzero polynomial in characteristic zero. This contradicts the minimal degree of $P$.

Thus every finite selection of representatives is algebraically independent. For an arbitrary finite list of starts, eliminating the affine relations within orbits leaves no further polynomial relations.

**Scope.** This classifies the numbers within this particular tensor family. It does not decide whether any given constant occurs elsewhere in the literature, or compare it with a named transcendental. See [[Several primes in one tensor]] for simultaneous realization.

> **Review.** Checked by Claude, 19 December: no error found. See the review of the second and third proof rounds at the foot of [[Arithmetic tensor dynamics]].

**Geometry.** At each prime the family is projectively conjugate. [[Which numbers can one smooth cubic produce]] classifies all diagonal starting lattices for the normalized example.
