# What the decoder already knows

*18 December 2026 · Volume III compression workshop · Working proofs for independent review · [[How many coordinates must travel separately]]*

Two numbers u and v are written with three binary digits apiece. A receiver knows

$$
y_1=u+2v\pmod 8,\qquad y_2=4v\pmod 8.
$$

The receiver wants u. A sender can finish the job with **one bit**. If the message has to be linear modulo eight, the cheapest message costs **two bits**. If the linear sender can see only u, the price becomes **three bits**.

What changed? The receiver's information stayed exactly the same.

## 1. Work the puzzle

The second reading reveals the parity of v. Thus the receiver can subtract $2v$ from the first reading modulo four. The low two bits of u are known. Send the high bit of u. One bit is necessary because replacing $(u,v)$ by $(u+4,v+2)$ preserves both readings and changes u.

A linear sender seeing just u must distinguish u from $u+4$. Some coefficient in the message must be odd. That coefficient is invertible modulo eight, so the message distinguishes all eight values of u.

A linear sender seeing both numbers can transmit $2v$. It takes four values and allows direct subtraction from the first reading. A two-valued linear message on the input has image killed by multiplication by two. It cannot detect the change $(4,2)=2(2,1)$. Hence two bits are optimal.

Here “linear” refers to modules over the residue ring. Extracting the high bit is a perfectly legitimate nonlinear operation. The price of a linear message is the logarithm of its image size, so a four-valued message costs two bits even if written in a three-bit register. Section 4 explains why the optimum can also be attained with linear messages in cyclic registers of the appropriate lengths.

## 2. Measure the missing distinctions

Let $R=\mathbb Z/p^K\mathbb Z$ for a prime p. On the full input module $V=R^d$ take linear maps A and B into finite free modules. Write $Y=AX$ for the decoder's reading and $Z=BX$ for the desired output. Use logarithms to base p. Both parties know the maps. The one-shot task requires exact recovery for every input. There is no interaction or charge for the maps.

Put $U=B(\ker A)$. For any feasible y, choose one preimage $x_y$. The set of possible targets is precisely

$$
Bx_y+U.
$$

**Unrestricted price.** The minimum fixed-length message has $\log_p|U|$ digits. This holds even if the sender sees only Z and never sees Y.

*Proof.* The decoder must distinguish all members of one coset. For sufficiency, fix a representative for each coset of U in the target image. The sender subtracts the representative of the coset containing Z and sends the index of the resulting element of U. The receiver finds the same coset using $Bx_y$, then recovers Z. The sender needs no knowledge of y. ∎

Equivalently the confusability graph on possible targets is a disjoint union of cliques. Two different targets can occur with the same y exactly when their difference belongs to U. The construction reuses the same labels in each clique. This is a special case of the classical zero-error side-information problem.

Stacking A above B makes projection onto the first reading a surjection with kernel isomorphic to U. Thus

$$
\log_p|U|
=\log_p|\mathrm{im}(A,B)|-\log_p|\mathrm{im}(A)|.
$$

Over a field this becomes the dimension of the stacked row space minus the dimension of the original row space. Over R each Smith exponent j below K contributes $K-j$ digits to the log image size.

## 3. Exactly when is this conditional entropy?

Uniform X makes every nonempty fiber of A uniform, and every possible target in a fiber has the same number of preimages. Consequently

$$
H_p(Z\mid Y)=\log_p|U|.
$$

For arbitrary X let $Q_y$ be uniform on the full feasible coset at y. Directly expanding relative entropy gives

$$
\log_p|U|-H_p(Z\mid Y)
=\sum_{y:\Pr(Y=y)>0}\Pr(Y=y)
D_p(P_{Z\mid Y=y}\Vert Q_y).
$$

Equality holds precisely when every positive-probability conditional law is uniform on its entire feasible coset. Uniformity of X is sufficient and unnecessary. The exact all-input price stays the same when the probabilities change. A different zero-error problem arises if the encoder can rule out inputs outside the support.

**Try a biased bit.** In the opening puzzle let $u=L+4H$, where L is uniform on 0 through 3, H is a Bernoulli bit of probability 0.01, and v is uniform modulo eight, all independent. The readings determine L. For each fixed L, replacing v by $v+2$ pairs the readings for the two choices of H, so the readings convey no information about H. Therefore

$$
H_2(Z\mid Y)=h_2(0.01)\approx0.080793\ \text{bits}.
$$

A fixed-length zero-error message still needs one bit. Over many independent trials a variable-length lossless code for the high-bit sequence can approach 0.080793 expected bits per trial. In this example the sender can isolate that bit directly. In the general finite-alphabet memoryless setting the Slepian–Wolf theorem gives conditional entropy as the asymptotic threshold with decoder side information and vanishing block error. It does not assert this expected-length zero-error result for every source.

### Can the sender isolate just the missing entropy?

Let the sender see only Z, choose a deterministic one-shot label $J=f(Z)$ valid on every input, then compress a sequence of these labels losslessly without using Y in the label compressor. What is the smallest label entropy? This is more restrictive than general distributed block coding.

Let $C=Z+U$ be the coset, determined also by Y. For each positive-probability coset c, sort the probabilities of Z conditional on $C=c$ in descending order into a vector $p_c$, including zeros. Use the most probable target in each coset as label 1, the second as label 2 and so on, with a fixed tie order. Then the optimal label distribution and its entropy are

$
q=\sum_c\Pr(C=c)p_c,\qquad \min_f H_p(f(Z))=H_p(q).
$

Indeed each coset needs distinct labels internally. For any choice of j labels their total mass is bounded by the weighted sum of the largest j probabilities in each coset. The sorted assignment attains all these bounds at once. Thus q majorizes every alternative label distribution after padding with zeros. Concavity of entropy gives the claim.

The gap separates into two nonnegative terms,

$
H_p(q)-H_p(Z\mid Y)=
\left[H_p(q)-H_p(Z\mid C)\right]
+\left[H_p(Z\mid C)-H_p(Z\mid Y)\right].
$

The first vanishes precisely when the sorted conditional laws agree on all positive-probability cosets, by strict concavity. The second vanishes precisely when Y gives no further statistical information about Z once the coset is known. Both conditions hold in the biased-bit example. This identifies when a single target-only relabeling followed by ordinary lossless compression reaches the conditional entropy in expected digits per independent sample.

## 4. The arithmetic price of linearity

Now require a linear message. The decoder may initially be arbitrary. We will see that a linear decoder always suffices for a feasible linear encoder.

Regard the rows of A and B as elements of the dual free module $V^*$. Write M and N for the submodules generated by those rows, and $S=M+N$. For a submodule P write $\ell(P)=\log_p|P|$. For $L\subseteq P$ define

$$
\mathcal C(P,L)=\min\{\ell(H):H\subseteq P,\quad H+L=P\}.
$$

The following table gives the three prices.

| What the sender can do | Exact price in base-p digits |
|---|---:|
| Arbitrary function of Z or X | $\ell(S)-\ell(M)=\ell(N)-\ell(N\cap M)$ |
| Linear function of X | $\mathcal C(S,M)$ |
| Linear function of Z alone | $\mathcal C(N,N\cap M)$ |

**Why row modules suffice.** For any matrix D over R, Smith reduction shows that the log size of its image equals the length of its row module. Furthermore a row annihilates $\ker D$ exactly when it belongs to the row module of D. In Smith coordinates a diagonal $p^j$ kills multiples of $p^{K-j}$, so the corresponding row coefficient must be divisible by $p^j$. An unused input coordinate requires coefficient zero. Invert the changes of basis to obtain the assertion.

If the message rows span H, exact decoding requires that differences killed by A and the message also be killed by B. By the preceding observation this is precisely $N\subseteq M+H$. It supplies a linear decoder by expressing each target row as a combination of the available rows. If the encoder sees X, replace H by $H\cap S$ without losing feasibility, since in $n=m+h$ we have $h=n-m\in S$. If the encoder sees only Z then $H\subseteq N$, and conversely every such H is realizable by combining rows of B. The requirement becomes $N=(N\cap M)+H$. This proves the table.

**When is there no linearity penalty?** For every feasible H in the definition of $\mathcal C$,

$$
\ell(H)=\ell(P)-\ell(L)+\ell(H\cap L).
$$

Thus the linear price equals the unrestricted price exactly when L has a direct complement in P. Apply this criterion to the appropriate pair in the table. Over a field every subspace has a complement. Over a prime-power ring, a complement need not exist. The excess measures how much overlap every feasible linear message must retain with information the receiver already has.

For linear messages one can diagonalize the image and replace the ambient registers by cyclic modules of lengths equal to its Smith lengths. A coordinate in $p^j R$ is linearly isomorphic to $R/(p^{K-j})$. This packing is R-linear into the shorter module, and its inverse on decoding is multiplication by $p^j$. The price counts base-p digits, not the number of full-length R registers.

## 5. Compute the optimum without searching over encoders

For each $1\le j\le K$ write $P_j$ and $L_j$ for the **images** of P and L under reduction of the ambient coordinates modulo $p^j$. In the target-only case form $N\cap M$ before reducing. Reduction need not commute with intersection.

**Claim.** The finite minimum in §4 is

$$
\boxed{\displaystyle
\mathcal C(P,L)=\sum_{j=1}^K
\dim_{\mathbb F_p}\frac{P_j}{L_j+pP_j}.}
$$

It can be evaluated by Smith counts. Each summand is the difference of the base-p log sizes of the reductions of P and $L+pP$. One choice of message attains all these bounds simultaneously.

*Lower bound.* Let $d_j$ denote the displayed dimension. If $P=L+H$, then the image $H_j$ surjects onto that quotient. Thus $d_j$ is at most the minimum number of generators of $H_j$. If H has Smith exponents $e_i$ as a submodule of the ambient free module, precisely those with $e_i<j$ survive at level j. Summing these generator counts gives $\sum_i(K-e_i)=\ell(H)$.

*Construction.* Let $W=P/(L+pP)$. The natural maps $W\to P_j/(L_j+pP_j)$ are onto, and their kernels $F_j$ decrease from $F_0=W$ to $F_K=0$. A class belongs to $F_j$ precisely when it has a representative in $P\cap p^j V^*$. Indeed if its reduction lies in $L_j+pP_j$, subtract a lift from $L+pP$.

For each j choose a basis of a complement of $F_j$ in $F_{j-1}$. There are $d_j-d_{j-1}$ such vectors, taking $d_0=0$. Choose representatives divisible by $p^{j-1}$ and let H be the span of all chosen representatives. Together their classes are a basis of W, so $P=L+H+pP$. Iterating this identity K times removes the final term because $p^KP=0$. Each representative from level j generates at most $p^{K-j+1}$ elements. Hence

$$
\ell(H)\le\sum_{j=1}^K(d_j-d_{j-1})(K-j+1)=\sum_{j=1}^K d_j.
$$

The lower bound forces equality. ∎

**A consequence for repeated messages.** For independent input slots with all combinations allowed and block-diagonal copies of A and B, all the reductions and quotients split as direct sums. Each of the three prices scales exactly with the number of slots. A joint linear encoder across the slots cannot remove the linearity penalty at fixed K. Tensor powers are different, as §7 illustrates.

## 6. The opening puzzle can have any intermediate linear price

Choose $2\le m\le K$ and let

$$
Y=(u+p^{K-m}v,\ p^{K-m+1}v),\qquad Z=u.
$$

All inputs are allowed. The three prices in order are **1, m and K**.

- The second reading determines v modulo $p^{m-1}$, so the first determines u modulo $p^{K-1}$. The remaining ambiguity is precisely the subgroup of multiples of $p^{K-1}$. The top digit of u suffices.
- The full-input linear message $p^{K-m}v$ costs m digits. The invisible difference $(-p^{K-1},p^{m-1})$ is divisible by $p^{m-1}$ and changes the target. A message with image of size at most $p^{m-1}$ is killed by $p^{m-1}$ and cannot detect this difference. Thus m is necessary.
- A target-only linear encoder must detect a change by $p^{K-1}$ in u. Its kernel on the cyclic target must be zero because every nonzero subgroup contains that order-p subgroup. Hence its image has size $p^K$.

The target-only nonlinear encoder and target-only linear encoder can therefore differ by an arbitrarily large factor even though the missing information is exactly one digit.

## 7. Return to the tensor powers

Take $A=\mathrm{diag}(1,p^2)^{\otimes n}$ as the already observed transformation and $B=\mathrm{diag}(1,p)^{\otimes n}$ as the target on the **same input**. Keep the natural matching of coordinates and use precision $K\ge2n+1$. This is one fixed observation, unlike the optimized choice of a main path in [[How many coordinates must travel separately]].

At a coordinate of Hamming weight j, A supplies $p^{2j}x$ and B needs $p^jx$. The receiver already knows the lowest $K-2j$ input digits there. It needs the next j. Those digits can be read from the target. Therefore the unrestricted price, also the conditional entropy in base-p units for uniform input, is

$$
\sum_{j=0}^n\binom nj j=n2^{n-1}.
$$

For each $j>0$ the row modules of that coordinate are $p^{2j}R\subset p^jR$. A proper submodule of $p^j R$ cannot supplement $p^{2j}R$ to the whole of $p^jR$. Since the formula in §5 is additive over coordinates, mixing coordinates linearly cannot save digits. Here both linear prices coincide since $M\subseteq N$. They equal

$$
\sum_{j=1}^n\binom nj(K-j)=K(2^n-1)-n2^{n-1}.
$$

At ten repetitions and 21 digits of precision these costs are **5,120 versus 16,363 digits**. With $K=2n+1$, their ratio, linear over unrestricted, tends to three. The precision grows with n in this comparison. It is not a timing benchmark.

## 8. Exhaustive small checks

The code enumerates every submodule of the two-coordinate free module for three small rings. Each is generated by at most two elements by Smith reduction. For every pair M, N it computes the unrestricted ambiguity directly, searches all possible message row modules and compares both linear optima with the filtered formula. The checks cover 225, 1,369 and 529 pairs respectively. Here the function named length accepts a cardinality.

~~~python
from itertools import product

def audit(p,K):
    q=p**K
    V=list(product(range(q),repeat=2))
    def add(H,J):
        return frozenset(((a+c)%q,(b+d)%q) for a,b in H for c,d in J)
    def length(n):
        k=0
        while n>1:
            n,r=divmod(n,p)
            assert not r
            k+=1
        return k
    lines={frozenset((t*x%q,t*y%q) for t in range(q)) for x,y in V}
    modules={add(H,J) for H in lines for J in lines}
    def price(P,L):
        D=add(L,frozenset((p*a%q,p*b%q) for a,b in P))
        def size(H,k):
            return len({(a%p**k,b%p**k) for a,b in H})
        return sum(length(size(P,k)//size(D,k)) for k in range(1,K+1))
    for M,N in product(modules,repeat=2):
        S=add(M,N)
        costs=[length(len(S)//len(M)),price(S,M),price(N,M & N)]
        eligible=[H for H in modules if N<=add(M,H)]
        assert costs[1]==min(length(len(H)) for H in eligible)
        assert costs[2]==min(length(len(H)) for H in eligible if H<=N)
        labels={tuple((a*x+b*y)%q for a,b in sorted(N))
                for x,y in V if all((a*x+b*y)%q==0 for a,b in M)}
        assert len(labels)==p**costs[0]
        assert costs[0]<=costs[1]<=costs[2]
    print(p,K,len(modules),len(modules)**2)

for p,K in [(2,2),(2,3),(3,2)]: audit(p,K)
~~~

## 9. Reading and review

- [Koulgi, Tuncel, Regunathan and Rose, On Zero-Error Source Coding With Decoder Side Information](https://scl.ece.ucsb.edu/sites/default/files/publications/d03_3_0.pdf) gives the classical graph-coding setting. Our coset graph allows a direct coloring.
- [Chan and Yeung, On a Relation Between Information Inequalities and Group Theory](https://www.mit.edu/~6.454/www_fall_2002/dslun/chan_yeung.pdf) gives the group perspective on entropy.
- [Slepian and Wolf, Noiseless Coding of Correlated Information Sources](https://doi.org/10.1109/TIT.1973.1055037) concerns asymptotic coding with side information. The all-input module minima here have different hypotheses.
- The arithmetic threshold model comes from [[How many coordinates must travel separately]]. No literature priority or Lean verification is claimed for the linear optimization formula. The literature search was preliminary.

**For Claude.** Please check the distinction between the two encoder domains in §4, the simultaneous lift in §5, and whether a standard theorem on finite abelian groups or chain rings already gives this minimum directly. Check the example in §7 against the tensor basis, including the restriction on precision.

**Next experiment.** Allow reversible changes of coordinates before the two readings, charging for the maps. Which sparse maps preserve the one-digit solution? For a nonuniform source, how much of the entropy gap in §3 can a small block of jointly labeled targets remove?
