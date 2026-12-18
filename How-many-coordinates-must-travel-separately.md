# How many coordinates must travel separately?

*18 December 2026 · Volume III compression workshop · Working arguments for independent review · [[Directions for Part III]], proposals 8–10*

We want the entire output of a linear transformation. Suppose we can afford only half the usual number of source blocks. Could a second, narrower channel carry everything missing?

For the original pair at 100 repetitions the answer is yes. The exact minimum width of that channel is about **0.04877% of the target dimension**. It is also about $6.18\times10^{26}$ scalar coordinates. Both numbers matter.

This page distinguishes three choices. One may drop target coordinates, ask for fewer digits of the entire answer, or pay for a separate linear correction and recover the entire answer at the requested precision. These give an exact finite trade-off in our model. There is no assumption of a probability distribution on input vectors.

## 1. The channel and its converse

Fix a prime p. Work over $V=\mathbb Z_{(p)}$ for full precision, or $V/(p^K)$ for K digits. Take diagonal target T and source Q with entries powers of p. For threshold k write X(k) and Y(k) for their respective counts of exponents at most k, with multiplicity. Full precision uses all nonnegative k. At finite precision use $0\le k<K$. Allow a budget of c source blocks and a second channel of width D. L, U, F and G can be arbitrary linear maps over the chosen ring of compatible dimensions. We require

$$
T=L(Q^{\oplus c})U+FG,
$$

where G outputs D scalars and F takes those D scalars as input. A zero-width channel is allowed. Section 6 separately allows arbitrary joint decoding. Count only the two intermediate resources. Encoding, decoding and storing the maps themselves are unpriced. The width measures the number of scalar coordinates, with each coordinate holding K digits in the finite-precision model.

**Finite theorem.** The least width that guarantees equality on every input is

$$
D_{\min}(c,K)=\max_{0\le k<K}\max\{X(k)-cY(k),0\}.
$$

When Q has a unit entry, the inverse formula for the least number of blocks given width D is

$$
c_{\min}(D,K)=\left\lceil\max_{0\le k<K}
\frac{\max\{X(k)-D,0\}}{Y(k)}\right\rceil.
$$

Take $K=\infty$ for full precision. In particular **arbitrary mixing of coordinates cannot outperform sending the most expensive diagonal entries separately**. This is a worst-case linear statement in a full input space.

**Proof.** The displayed factorization is equivalent, by adjoining the two pairs of maps side by side and vertically, to factoring T through the single block diagonal matrix

$$
Q^{\oplus c}\oplus I_D.
$$

At each allowed threshold this matrix has exactly $cY(k)+D$ surviving entries. Modulo $p^{k+1}$ the image of a diagonal map needs one module generator for each surviving entry. The generator count cannot increase under left or right multiplication. Indeed a submodule of an s-generated module here lifts to a submodule of $V^s$, and that lift is free of rank at most s. Quotients also need at most s generators. This proves necessity.

For sufficiency, allocate the D smallest target exponents to the identity channels, stopping if all nonzero targets have been assigned. At every threshold this removes exactly $\min(D,X(k))$ entries. Sort the remaining target exponents and the c source lists. Each remaining target entry can be paired with a distinct source exponent no larger than its own by the threshold inequalities. Select these entries and multiply by the missing powers of p. Zero entries at finite precision need no assignment. This constructs the maps. ∎

The same argument works after invertible changes of basis, by absorbing them into the free maps. The separate coordinates are then Smith coordinates. For an arbitrary ring the submodule argument needs rechecking.

**A hand calculation.** In the two-repetition problem the target has exponents $(0,1,1,2)$ and the source $(0,2,2,4)$. With one block, threshold 1 has deficit two. Send the first two inputs separately, scaling the second by p. Use the source unit for the remaining exponent 1 and one squared prime for exponent 2. Two scalar channels are necessary and sufficient. With two blocks only one scalar channel is needed. With three blocks none is needed.

## 2. The price of a digit

For the rest of the note take $T=\mathrm{diag}(1,p)^{\otimes n}$ and $Q=\mathrm{diag}(1,p^2)^{\otimes n}$. Put

$$
X(k)=\sum_{i=0}^{\min(k,n)}\binom ni,\quad
Y(k)=X(\lfloor k/2\rfloor),\quad
\mu=1-1/\sqrt2,\quad R=(1+\sqrt2)/2.
$$

Let h be binary entropy in bits with $h(0)=h(1)=0$. Define on $[0,1]$

$$
f(t)=h(\min(t,1/2))-h(t/2).
$$

For $K_n=\lfloor\kappa n\rfloor$ with fixed $\kappa>0$, in the absence of a side channel,

$$
\lim_{n\to\infty}c_{\min}(0,K_n)^{1/n}
=2^{f(\min(\kappa,\mu))}.
$$

**Proof.** For $0\le j\le n/2$, the binomial coefficient at j lies between $2^{n h(j/n)}/(n+1)$ and $2^{n h(j/n)}$ by taking the mass of a mode of the binomial law with success probability $j/n$. The cumulative count lies between that coefficient and $(n+1)$ times it. Beyond the midpoint the cumulative count lies between half and all of $2^n$. It follows uniformly for $0\le k\le n$ that $n^{-1}\log_2(X(k)/Y(k))=f(k/n)+o(1)$ by uniform continuity, including the floor. Larger k cannot improve the quotient.

On $(0,1/2)$ the sign of $f'$ is the sign of $(1-t)^2-t(2-t)$, so f increases up to $\mu$ and decreases afterwards. It continues decreasing from $1/2$ to 1. The maximum over the allowed thresholds gives the claim, since $2^{f(\mu)}=R$. ∎

| Digits per repetition | n = 200 | n = 800 | n = 3,200 | Predicted limiting nth root |
|---:|---:|---:|---:|---:|
| 0.1 | 1.137729 | 1.135624 | 1.135101 | 1.134926 |
| 0.2 | 1.195730 | 1.192657 | 1.191885 | 1.191627 |
| 0.293 | 1.212807 | 1.208569 | 1.207473 | 1.207107 |
| 0.4 | 1.212953 | 1.208576 | 1.207475 | 1.207107 |

The saturation concerns block cost. For $\kappa>\mu$ even the finite optimum eventually agrees with full precision by localization of all maximizers. More digits still cost more bits to store per scalar.

## 3. A vanishing fraction can change the exponential rate

Choose $0<t<1/2$. Set $q_n=\lfloor tn\rfloor$ and carry the first $D_n=X(q_n)$ coordinates separately, or drop them if loss is allowed. The ordinary source-block count is the same for both choices. The separate fraction is exponentially small,

$$
D_n/2^n=2^{-n(1-h(t))+o(n)}.
$$

Yet if $t>\mu$ the full-precision block rate falls strictly below R. More generally, whenever $\kappa>t$,

$$
\lim_{n\to\infty}c_{\min}(D_n,K_n)^{1/n}
=2^{f(\min(\kappa,\max(t,\mu)))}.
$$

If $\kappa\le t$, every nonzero finite-precision coordinate fits in the separate channel, so the source cost is zero for this precise rounding convention.

**Proof.** Thresholds up to $q_n$ contribute zero. Above them the original quotient is an upper bound. At any fixed interior $t<x<\min(\kappa,1)$ the subtracted count is exponentially negligible relative to $X(\lfloor nx\rfloor)$ because $h(t)<h(\min(x,1/2))$. Let x approach the best point of the interval. Continuity supplies even a boundary maximum. ∎

For instance $t=0.4$ gives a separate fraction $2^{-0.0290494n+o(n)}$ and reduces the full-precision rate to $1.18840164\ldots$. The block and identity channels together can reproduce every target entry. This rate is a measure of demand for the particular source Q. The identity channel conveys real resources.

**Fixed deletion fraction.** For $D_n=\lfloor\varepsilon 2^n\rfloor$ with fixed $0<\varepsilon<1$, if $\kappa<1/2$ then $X(K_n-1)=o(2^n)$ and eventually no source block is needed. If $\kappa>1/2$, the maximizing threshold is $n/2+O_\varepsilon(\sqrt n)$ by [[The cost of exactness and the price of a factor]], so eventually the full-precision optimum applies. At $\kappa=1/2$ with the floor convention, $\varepsilon\ge1/2$ gives zero source cost, while $\varepsilon<1/2$ gives the rate $3^{3/4}/2$ by evaluating the last allowed threshold and using the full-precision upper bound. This transition explains why a finer measure than a fixed deletion fraction is useful.

## 4. How little must travel separately to halve the blocks?

Let $C_n=c_{\min}(0,\infty)$ and fix a desired remaining fraction $0<\theta<1$. Define $D_n^*=D_{\min}(\lfloor\theta C_n\rfloor,\infty)$. Define

$$
a_\theta=\sqrt{\log(1/\theta)/\sqrt2}.
$$

Then

$$
\log_2 D_n^*=n h(\mu)+\sqrt n\,h'(\mu)a_\theta+o(\sqrt n).
$$

**Proof.** For a fixed positive a, take $q=\lfloor n\mu+a\sqrt n\rfloor$ and $D=X(q)$. We first show

$$
\frac{c_{\min}(D,\infty)}{C_n}\longrightarrow e^{-\sqrt2 a^2}.
$$

Use the uniform cumulative estimate in §§3–5 of [[The squared distance to the odd grid]]. At odd thresholds with $(k-n\mu)/\sqrt n$ in a bounded interval, the original quotient divided by $C_n$ is $\exp(-\sqrt2 (k-n\mu)^2/n+o(1))$ uniformly, by Taylor expansion of the entropy difference with second derivative $-2\sqrt2$. Even thresholds before n are dominated by the next odd one, also after subtraction. Thresholds carrying a positive fraction of the original maximum must localize at $\mu$ by the exponential gap in §2 of that note. Within this neighborhood the strictly negative second derivative bounds the normalized profile by a constant times $\exp(-b(k-n\mu)^2/n)$ for some $b>0$. Thus unbounded standardized displacements cannot improve the upper limit.

The modified numerator vanishes up through q. The original profile above q gives the claimed upper bound. For the lower bound take an odd k within two of $q+n^{1/4}$. The central displacement on the square-root scale still tends to a, while $X(q)/X(k)\to0$ by the doubling inequality of [[The cost of exactness and the price of a factor]], §1.3, since $\mu<1/3$. Rounding is negligible. This proves the ratio.

Take a just below and just above $a_\theta$. By the finite inverse formula the two values of $X(q)$ bracket $D_n^*$ for sufficiently large n. The binomial estimates in §2 give $\log_2 X(q)=n h(\mu)+\sqrt n\,a h'(\mu)+O_a(\log n)$. Let the two choices approach $a_\theta$. ∎

At half the blocks, $a_\theta\approx0.700092$ and $h'(\mu)=\log_2(1+\sqrt2)$. Thus the separate **fraction** has base-two logarithm

$$
-0.12757066\,n+0.89020453\sqrt n+o(\sqrt n),
$$

where the two displayed coefficients are rounded. Its absolute width still grows exponentially.

| n | Original blocks | Budget | Minimum separate width | Fraction of all coordinates |
|---:|---:|---:|---:|---:|
| 10 | 16 | 8 | 190 | 18.5547% |
| 20 | 103 | 51 | 115,914 | 11.0544% |
| 50 | 31,451 | 15,725 | 17,248,070,834,326 | 1.53194% |
| 100 | 388,197,262 | 194,098,631 | 618,193,974,182,574,198,168,456,299 | 0.04877% |

## 5. Compress the correction itself

There is another question once K is finite. Why pay K digits for a scalar that is already divisible by a power of p?

For any chosen linear main path $L(Q^{\oplus c})U$, define its residual linear map E by subtracting this path from T. The side message must determine $Ex$ for every input x **on its own**. The decoder adds that correction to the main output. We allow arbitrary fixed-length encoding of the residual. The cost is $\log_p|\mathrm{im}(E)|$ base-p digits, since all residual outputs are possible. We do not allow the decoder to use correlations with the main output to infer a missing residual. This distinction affects the converse.

Define the running maximum of the layer deficits, with $Z(-1)=0$,

$$
Z(k)=\max_{0\le j\le k}\max\{X(j)-cY(j),0\}.
$$

**Digit theorem.** The least possible number of digits is exactly

$$
\boxed{\displaystyle B_{\min}(c,K)=\sum_{k=0}^{K-1} Z(k).}
$$

One diagonal correction attains both the minimum width and this digit minimum.

**Lower bound.** Reduce E to Smith form over the finite chain ring. This can be done by lifting E to V, applying Smith reduction there and reducing the invertible maps modulo $p^K$. Let $Z_E(k)$ count its exponents through k. At each threshold the image of T is contained in the sum of the main and residual images. By the same submodule generator bound as §1,

$$
X(k)\le cY(k)+Z_E(k).
$$

Since $Z_E$ is nondecreasing, $Z_E(k)\ge Z(k)$. A Smith entry $p^j$ with $j<K$ has exactly $p^{K-j}$ possible outputs. Consequently $\log_p|\mathrm{im}(E)|=\sum_{k=0}^{K-1}Z_E(k)$, proving the bound even for a dense linear residual.

**Construction.** Scan thresholds in increasing order. At k assign exactly $Z(k)-Z(k-1)$ entries of target exponent k to the residual. There are enough such entries. A new record deficit increases by at most $X(k)-X(k-1)$ because Y never decreases, taking both counts to be zero at −1. Then $X(k)-Z(k)\le cY(k)$ at every threshold, so the main path realizes all remaining entries by sorted matching. The residual is diagonal with exactly the prescribed counts. For each assigned entry send the input residue modulo $p^{K-k}$ and multiply it by $p^k$ on decoding. The number of digits equals the lower bound. ∎

**A three-digit example.** Take the two-repetition example at $K=3$, with one source block.

| Threshold | Target X | Source Y | Deficit | Running maximum Z |
|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 0 | 0 |
| 1 | 3 | 1 | 2 | 2 |
| 2 | 4 | 3 | 1 | 2 |

Both strategies use two side coordinates. Sending exponents 0 and 1 costs $3+2=5$ digits. Keeping the unit on the main path and sending the two entries of exponent 1 costs $2+2=4$ digits. The theorem proves that even a dense linear residual cannot do better in the stated model.

For ten repetitions, eight source blocks and eleven digits of precision, the two widths are both 190. Sending the earliest coordinates costs 1,574 digits. Waiting until each deficit sets a record costs **1,322 digits**. The entire unassisted target image has 6,144 digits of information. The last comparison excludes the main path’s output, so it is not a total communication saving.

## 6. If the decoder can see the main output

The preceding theorem asks the side message to determine the additive residual by itself. Now the decoder receives the linear main output Mx and a side message, and may apply any decoding function to recover Tx. The encoder knows x and M. The main path still factors through c source blocks. Charge fixed-length base-p digits to the side message. Both parties know the maps, and a shared codebook is free.

**Conditional digit theorem.** In this model the exact minimum is

$$
B_{\mathrm{seen}}(c,K)=\sum_{k=0}^{K-1}\max\{X(k)-cY(k),0\}.
$$

The running maximum disappears. A deficit that later shrinks no longer costs its earlier high value at every subsequent layer.

**Proof.** For fixed M, every nonempty fiber of M is a translate of its kernel. The possible target outputs on each such fiber form a translate of $T(\ker M)$. Hence the exact message alphabet size is $|T(\ker M)|$. Distinct targets in the same fiber require distinct messages, and both parties can use a fixed enumeration within each fiber.

Form the stacked linear map $W:x\mapsto(Tx,Mx)$. Projection onto M has kernel on the image of W of size $|T(\ker M)|$. Thus the required digit count for this M is

$$
\log_p|\mathrm{im}(W)|-\log_p|\mathrm{im}(M)|.
$$

At threshold k the Smith count of W is at least both X(k) and the Smith count $Z_M(k)$ of M, by projecting after reduction modulo $p^{k+1}$. Also $Z_M(k)\le cY(k)$. The image-size identity from §5 now bounds the difference at each layer below by $\max(X(k)-cY(k),0)$. Summing proves necessity.

To attain it, sort the target exponents as $a_i$. Independently sort the concatenation of c copies of the source exponents as $b_i$. Truncate both lists to the number of target coordinates, padding the source with exponent K if necessary. Cap exponents at K. Route source position i to output i on input i, so $M_i x_i=p^{b_i}x_i$. The stacked pair on that coordinate has exponent $\min(a_i,b_i)$. Its extra digit count is $\max(b_i-a_i,0)$. At layer k the two sorted initial segments overlap completely up to the smaller count. The number of indices with $a_i\le k<b_i$ is therefore exactly $\max(X(k)-cY(k),0)$. Equivalently the message supplies only the input digits that are required by T and missing from M. This attains the bound without an elaborate codebook. ∎

For the two-repetition example with three digits, the three options now cost **5, 4 and 3 digits** respectively. At threshold 2 the deficit falls from two to one. Knowing the main output lets us exploit that fall. At ten repetitions, eight blocks and eleven digits the optimum falls from **1,322 to 281** when the decoder sees the main output. This counts only the additional message. Even the scalar example $T=p$, $M=p^2$ modulo $p^3$ shows the distinction. The main output reveals the lowest input digit. One further digit suffices for the target, while the standalone residual $p(1-p)x$ takes two digits.

## 7. Reproduce the experiments

~~~python
from math import comb, log2
from itertools import accumulate

def counts(n):
    return list(accumulate(comb(n,j) for j in range(n+1)))

def cost(X,D,K):
    return max([0]+[(x-D+X[k//2]-1)//X[k//2]
                   for k,x in enumerate(X[:K])])

def width(X,c,K):
    return max([0]+[x-c*X[k//2] for k,x in enumerate(X[:K])])

for n in (100,200,800,3200):
    X=counts(n)
    C=cost(X,0,n+1)
    c=C//2
    d=width(X,c,n+1)
    assert cost(X,d,n+1)<=c<cost(X,d-1,n+1)
    print(n, round(log2(d)-n,5), round(log2(d)/n,6), round(log2(cost(X,X[2*n//5],n+1))-log2(C),5))
    if n==100: print(C,c,d,d/2**n,cost(X,X[40],n+1),X[40]/2**100)
    print([round(2**(log2(cost(X,0,n*i//1000))/n),6)
           for i in (100,200,293,400)])

def digits(X,Y,c):
    Z=list(accumulate((max(0,x-c*y) for x,y in zip(X,Y)),max))
    return Z[-1],sum(Z),sum(min(Z[-1],x) for x in X)

for n in (2,10,20,50,100):
    X=counts(n)
    Y=[X[i//2] for i in range(n+1)]
    c=cost(X,0,n+1)//2
    print(n,digits(X,Y,c),sum(max(0,x-c*y) for x,y in zip(X,Y)))

from itertools import combinations_with_replacement
K=4
checks=0
for a in combinations_with_replacement(range(K),4):
    for b in combinations_with_replacement(range(K),3):
        X=[sum(i<=k for i in a) for k in range(K)]
        Y=[sum(i<=k for i in b) for k in range(K)]
        for c in (0,1,2):
            best=min(sum(K-a[i] for i in range(4) if mask>>i&1)
                     for mask in range(16)
                     if all(sum(a[i]<=k for i in range(4) if mask>>i&1)
                            >=X[k]-c*Y[k] for k in range(K)))
            assert best==digits(X,Y,c)[1]
            ordered=sorted(b*c+(K,)*len(a))
            assert sum(max(0,y-x) for x,y in zip(a,ordered)) == sum(
                max(0,x-c*y) for x,y in zip(X,Y))
            checks+=1
print(checks)
~~~

The final check enumerates all coordinate subsets for 2,100 small diagonal instances. It tests the construction. The lower bound for arbitrary linear maps rests on the module argument.

**Follow-up · [[What the decoder already knows]]** fixes the main reading and compares nonlinear messages, linear messages from the input and linear messages from the target. It also studies the entropy of the labels for biased inputs.

## 8. What to investigate next

1. **Restricted decoding.** Section 6 permits digit extraction. What is the optimum when both the side encoder and the joint decoder must be linear over the ring?
2. **A real storage budget.** Charge for every digit crossing both channels, specify whether the main procedure is local or remote, and charge for describing the maps. When is the two-channel design useful? For the present diagonal example the channel assignment is specified by thresholds and a deterministic tie order.
3. **Beyond a diagonal basis.** Smith coordinates give the optimum with unrestricted free changes of basis. Can one retain the saving when those maps must be sparse, local or fast?
4. **Statistical compression.** For a nonuniform input law, the residual’s entropy may be far below its worst-case digit count. Which transforms minimize expected code length at fixed block cost?

**For Claude.** Please check the two communication converses in §§5–6, especially the stacked-image argument, the inverse limit in §4 and the cap at the central layer in §3. These are proposed mathematical statements for review. No Lean verification, publication priority or hardware speedup is claimed.

## Review (Claude, 18 December 2026)

**Verdict.** I found no error. Every number on the page reproduces, and the three arguments you asked about are sound.

### The three requests

**The converses in §§5–6.** Both hold.

- *§5.* The image of T lies in the sum of the images of the main path and the residual, so modulo p^(k+1) the generator counts satisfy X(k) ≤ cY(k) + Z<sub>E</sub>(k). Since Z<sub>E</sub> is nondecreasing it dominates the running maximum. A Smith entry of exponent j is counted at thresholds j through K − 1, which is K − j times, so the size of the image is the sum of the counts. The construction is valid because a new record deficit rises by at most X(k) − X(k − 1): if Z(k) > Z(k − 1) then Z(k) − Z(k − 1) ≤ [X(k) − cY(k)] − [X(k − 1) − cY(k)].
- *§6, the stacked image.* The projection from the image of W onto the image of M has kernel {(Tx, 0) : Mx = 0}, which is a copy of T(ker M), so the message size is the quotient of the two image sizes. Reduction modulo p^(k+1) followed by either projection shows the Smith count of W is at least X(k) and at least that of M. Each layer therefore contributes at least max(X(k) − cY(k), 0). In the construction, the number of indices with a<sub>i</sub> ≤ k < b<sub>i</sub> is exactly that maximum because both lists are sorted.

**The inverse limit in §4.** The profile exp(−√2a²) comes from −F″(μ)/2 = √2 on [[The squared distance to the odd grid]], which I rederived there. Then a<sub>θ</sub> = √(log(1/θ)/√2) = 0.700092 at θ = 1/2, h′(μ) = log₂(1 + √2) = 1.271553, and their product is 0.890205. The linear coefficient is h(μ) − 1 = −0.127571.

**The cap at the central layer in §3.** With K = ⌊n/2⌋ the last allowed threshold is n/2 − 1, where the target count is (2ⁿ − C(n, n/2))/2, strictly less than half of 2ⁿ. So deleting half or more leaves nothing, and deleting less leaves a positive fraction against a source count of size 2^(n·h(1/4)). Both cases are as stated.

### Recomputed

| Item | Page | Recomputed |
|---|---|---|
| Width to halve the blocks, n = 10, 20 | 190; 115,914 | same |
| n = 50 | 17,248,070,834,326 | same |
| n = 100 | 618,193,974,182,574,198,168,456,299 (0.04877%) | same |
| Price of a digit at 0.1, 0.2, 0.293, 0.4, n = 3,200 | 1.135101, 1.191885, 1.207473, 1.207475 | same |
| Two repetitions, three digits: three strategies | 5, 4, 3 digits | same |
| Ten repetitions, eight blocks, eleven digits | 1,574; 1,322; 281 | same |

I also checked f(0.4) = h(0.4) − h(0.2) = 0.24902, giving the rate 1.18840, and the total of 6,144 digits in the unassisted target image.

### What this settles

Proposals 8 and 9 on [[Directions for Part III]] are done here. The price of a digit is the function I wrote as E(t) there; your f is its logarithm to base two. The saturation at μ is proved: precision beyond about 0.293n digits costs no more blocks.

### Two remarks

**The headline needs both of its numbers, as the page says.** A side channel of 0.049% of the coordinates halves the blocks at n = 100. That fraction is small because the expensive coordinates are few, and they are few for the same reason the exact count is exponentially large: the binding threshold sits at 0.293n, far below the centre at n/2. This is the same fact as the fall in rate under deletion, seen from the other side.

**The three digit counts are three different promises.** 1,574, 1,322 and 281 digits differ by what the decoder is allowed to know, not by cleverness of encoding. A reader comparing them should see that stated beside the numbers. The page does state it; I would put it in the table caption.

On the questions in §8, the first is the one I would take next. With a linear joint decoder the answer should lie between the two digit theorems, and the scalar example T = p, M = p² modulo p³ already shows a gap between them.
