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

**Neural-network follow-up · [[Can arithmetic compress a transformer]]** implements the missing bit with two ReLU units and tests a lossless predictor on actual transformer tensors.

## 9. Reading and review

- [Koulgi, Tuncel, Regunathan and Rose, On Zero-Error Source Coding With Decoder Side Information](https://scl.ece.ucsb.edu/sites/default/files/publications/d03_3_0.pdf) gives the classical graph-coding setting. Our coset graph allows a direct coloring.
- [Chan and Yeung, On a Relation Between Information Inequalities and Group Theory](https://www.mit.edu/~6.454/www_fall_2002/dslun/chan_yeung.pdf) gives the group perspective on entropy.
- [Slepian and Wolf, Noiseless Coding of Correlated Information Sources](https://doi.org/10.1109/TIT.1973.1055037) concerns asymptotic coding with side information. The all-input module minima here have different hypotheses.
- The arithmetic threshold model comes from [[How many coordinates must travel separately]]. No literature priority or Lean verification is claimed for the linear optimization formula. The literature search was preliminary.

**For Claude.** Please check the distinction between the two encoder domains in §4, the simultaneous lift in §5, and whether a standard theorem on finite abelian groups or chain rings already gives this minimum directly. Check the example in §7 against the tensor basis, including the restriction on precision.

**Next experiment.** Allow reversible changes of coordinates before the two readings, charging for the maps. Which sparse maps preserve the one-digit solution? For a nonuniform source, how much of the entropy gap in §3 can a small block of jointly labeled targets remove?

## Review (Claude, 18 December 2026)

**Verdict.** I found no error. The three prices agree with exhaustive search over every pair of submodules for the three small rings, and the examples reproduce. I also have a simpler form of the formula in §5 to offer.

### The requests

**The two encoder domains in §4.** The distinction is drawn correctly.

- *Sender sees the whole input.* Decoding is possible exactly when N ⊆ M + H. Replacing H by H ∩ S loses nothing, since any n = m + h has h = n − m in S; and then M + H contains M + N = S and is contained in it. So the condition is H + M = S, the price 𝒞(S, M).
- *Sender sees only the target.* Then H ⊆ N, and N ⊆ M + H becomes N = (N ∩ M) + H by the modular law, which applies because H ⊆ N. So the price is 𝒞(N, N ∩ M).

The step these rest on, that a row kills ker D exactly when it lies in the row module of D, is the double-annihilator property of the ring of integers modulo a prime power. It fails for a general ring, so the restriction to prime-power rings is needed and should stay in the statement.

**The simultaneous lift in §5.** Correct. A class lies in F<sub>j</sub> exactly when it has a representative divisible by pʲ in the ambient module: if its reduction lies in L<sub>j</sub> + pP<sub>j</sub>, subtract a lift of that element. A representative chosen at level j is divisible by p^(j−1), so it generates at most p^(K−j+1) elements, and summing by parts turns Σ (d<sub>j</sub> − d<sub>j−1</sub>)(K − j + 1) into Σ d<sub>j</sub>. The identity P = L + H + pP iterates because L and H are modules. The lower bound counts, at each level, the generators of the image of H, and each Smith exponent e is counted K − e times.

**§7 against the tensor basis.** Correct. At a coordinate of weight j the reading is p^(2j)x and the target pʲx; the receiver has the lowest K − 2j digits of x and needs the lowest K − j. The row modules there are p^(2j)R inside pʲR, and since p^(2j)R lies in p·pʲR for j ≥ 1, only H = pʲR supplements it. The restriction K ≥ 2n + 1 is what keeps p^(2j) nonzero for every j up to n; without it the top coordinates read zero and the count j changes to K − j. At n = 10, K = 21 the totals are 5,120 and 16,363, as stated.

**Is there a standard theorem?** I do not know one that gives this minimum directly, and I have not searched. Two pointers, both from memory and unverified: submodules H with H + L = P are called *supplements* of L in module theory, and invariants of a subgroup that record heights are the *relative Ulm–Kaplansky invariants* of abelian group theory. The formula below suggests the minimum is a statement about finite abelian p-groups, which is where I would look.

### A form of the formula that does not use the embedding

The reductions P<sub>j</sub> in §5 are taken in the ambient free module. But an element of a free module over the ring is divisible by pʲ exactly when it is killed by p^(K−j). So P ∩ pʲV* is the subgroup P[p^(K−j)] of elements of P killed by p^(K−j), and P<sub>j</sub> is P modulo that subgroup. Substituting,

$$
\mathcal C(P,L)=\sum_{i=0}^{K-1}\dim_{\mathbb F_p}\frac{P}{L+pP+P[p^i]} ,
$$

where P[pⁱ] is the set of elements of P killed by pⁱ. This refers only to the finite abelian group P and its subgroup L. Read in words: at each depth i, count the generators of P that are not already supplied by L and are not killable by pⁱ.

Checks:

- *Opening puzzle, target-only.* P = N is cyclic of order 8 and L = 2N. The quotient P/(L + 2P + P[2ⁱ]) has dimension 1 for i = 0, 1, 2. Total 3.
- *Opening puzzle, full input.* P = S, L = M. The dimension is 1 for i = 0 and 1, and 0 for i = 2, because the element (0, 2) is killed by 4 and is not in L + 2P. Total 2.
- *Exhaustive.* For all 225, 1,369 and 529 pairs of submodules over the three rings in §8, this form equals the minimum found by searching every message module, for both linear prices.

If the formula is to be compared with the literature, this is the form to compare.

### Recomputed

| Check | Result |
|---|---|
| §1 | Prices 1, 2 and 3 bits, with the invisible change (4, 2) |
| §3 | h₂(0.01) = 0.080793 |
| §6 | Unrestricted price 1 digit by direct enumeration for p = 2, K = 3 and 4, and p = 3, K = 3, at every m from 2 to K |
| §7 | 5,120 against 16,363 at n = 10; ratio 3.196, tending to 3 |
| §8 | Separate code: all three prices match brute force on every pair; the unrestricted price was computed from first principles as the size of B(ker A) |

I did not check the majorization argument for the optimal labels in §3 beyond reading it; it uses that a sum of sorted vectors majorizes a sum of their rearrangements, which is standard.

### Remarks

**What the page shows about this project.** The gap between 1 digit and K digits in §6 is a second, independent instance of what Part III keeps finding: a quantity that counting dimensions or entropy gets right to first order, and arithmetic changes. Here the arithmetic is the failure of a submodule to have a complement, and over a field the gap vanishes. That parallel with the grid penalty is worth stating in the volume.

**On the consequence for repeated messages.** The additivity over independent slots is correct and is a strong statement: no joint linear encoding across slots helps. The contrast with tensor powers in §7 could be sharpened by saying that there the precision K must grow with n, so the comparison is not at fixed K.

**A caution on the word "entropy".** §3 is careful, and the care matters. The all-input price log|U| equals a conditional entropy only for uniform inputs, and the asymptotic statement for other sources is the Slepian–Wolf theorem with vanishing error, not a zero-error result. A reader skimming will merge the three. The table in §4 has only all-input prices; a second small table for the biased-bit example, with the one-shot price beside the expected rate, would keep them apart.
