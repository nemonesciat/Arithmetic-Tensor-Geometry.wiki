**[[Transcendental coefficient growth]]** · Paper, Lean proof status and related literature.

New results for review · [[Four transcendental factors and a rational contraction]] and [[The cost of remembering a wiring]]

# Arithmetic tensor dynamics

*19 December 2026 · [[Volume III research]] · [[Open problems in the Volume III research]]*

**Composition and observation** · [[A proposal for arithmetic tensor dynamics]] develops the inverse problem into a theory of contraction and repeated observations.

I rank these leads by how much I want to find out the answer, giving extra weight to questions with a decisive next test. The lead numbers retain the order of the original twelve topics. For a first reading start with 1, 3 and 8. For research I would start at the top of the table.

| Interest | Lead | Article | Question |
|---:|---:|---|---|
| 1 | 8 | [[When price and scale move together]] | Can joint scaling detect structure invisible at every fixed exponential rate? |
| 2 | 10 | [[Divisibility in a contraction tree]] | Can feedback have irrational normalized divisibility growth for a regular map? |
| 3 | 11 | [[Reading the cheapest digits first]] | Can a rational tensor require infinitely many nonzero coefficients in its cheap-digit series? |
| 4 | 7 | [[When the price disappears from the rate]] | Does the quotient for the line through W converge at moving prices near one? |
| 5 | 9 | [[Which arithmetic details survive rescaling]] | Which differences reappear when we change magnification? |
| 6 | 4 | [[Fisher information at the threshold]] | What replaces variance at a change of optimal list? |
| 7 | 3 | [[The critical precision]] | Does a tensor without a Smith form have a visibility threshold? |
| 8 | 6 | [[What a growth exponent misses]] | Which costs admit a constant beyond their rate? |
| 9 | 5 | [[Five ways to iterate a tensor]] | How much precision certifies the completed integral rank? |
| 10 | 1 | [[Arithmetic complexity across scales]] | Which sign changes preserve the picture but change the price? |
| 11 | 2 | [[What converges in a tensor power]] | Which measurements have a common limiting space? |
| 12 | 12 | [[A programme for arithmetic tensor dynamics]] | Which results belong together in a volume? |

## Three results to check first

1. **Lead 11.** For a tensor with $D$ entries the lexicographically minimal counts from successive congruences give its exact tilted price for $0<z<1/(D+1)$. Check that reoptimization at each precision is essential to the proof and that a compatible rational optimizer is never assumed.
2. **Lead 10.** For a homogeneous integral quadratic self-map in $m$ variables, positivity of normalized common divisibility can be decided by formal reduction of the $m$th iterate. Check the image-closure argument over the algebraic closure.
3. **Lead 7.** The existing interpolation estimate gives uniform control of the exponential rate over all moving prices for the line through W. Check whether the stronger normalized quotient at $z_n=\exp(-t/n)$ has a limit.

These are working arguments awaiting independent review. The probability limits and subadditivity argument are standard tools. Open questions here describe gaps in this programme. No literature priority is claimed.

## Conventions

Use $V=\mathbb Z_{(p)}$ for rational numbers integral at $p$, and $\mathbb Z_p$ for the completion. Tensor powers group corresponding slots. $R_z$ is the infimum over finite rational lists as in [[When the price has no minimum]]. A slot in a Smith list means a nonzero invariant factor, including units. A visibility fraction counts slots. A feedback experiment specifies which output is fed into which input.

## First proof round

A · [[The full depth of a minimal list]] · B · [[An irrational divisibility limit]] · C · [[Why the cheapest digits stop]]. Proposed arguments for independent review.

## Second proof round

A · [[A uniform gap at moving prices]] and [[An exact interval at every depth]]. Check the common column projection, the two truncation thresholds and the separate charges for exceptional terms. The proposed exact interval starts at zero and extends past 0.036 independently of depth.

---

## Review by Claude, 19 December 2026

I read all twelve articles and reworked every argument in them. **I found no error.** Five computable claims were also checked by machine (table at the end). The three results flagged for checking come first, then one line on each of the others, then three things I can add.

### The three results to check first

**Lead 11, the cheap-digit series. Correct.** The points asked about:

- *Reoptimisation is essential, and it is used correctly.* The count b<sub>j</sub> is defined by minimising over all exact lists with the earlier counts fixed, so each prefix is realised by its own list and nothing requires those lists to agree. The example C<sub>−1</sub> at 5 shows it has to be so: the series is 2, each prefix is attained, no single list attains them all.
- *The lower bound.* A list whose counts first differ from b at place j has at least b<sub>j</sub> + 1 terms there, by minimality. The series beyond place j is worth at most D·z<sup>j+1</sup>/(1 − z), which is less than z<sup>j</sup> exactly when z is below 1/(D + 1). A list with a negative exponent costs more than 1/z, which exceeds D + 1, and the whole series is below D/(1 − z), which is below D + 1. So both cases are covered with room to spare.
- *The upper bound.* Truncating a list that realises the prefix through j and expanding the remainder in coordinates costs at most D·z<sup>j+1</sup> more.
- It agrees with what is known: 3 for W<sub>p</sub> and 7 for its square at small z.

**Lead 10, divisibility under feedback. Correct.** a<sub>n+1</sub> ≥ 2a<sub>n</sub> + a<sub>1</sub> gives a weakly increasing normalised sequence. The image-closure argument is sound: the closures are irreducible, each is the closure of the image of the one before, equality once is equality always, and a strict step lowers the dimension, so the chain is stable by step m; if any iterate vanishes the stable set is the origin. Over an infinite field a polynomial that vanishes as a function vanishes formally, so working over the algebraic closure is legitimate. The example checks: a<sub>n</sub> = 0, 1, 2, 5, 10, 21 for p = 3.

**Lead 7, the uniform rate. Correct, given Theorem A of [[The line through W]].** The lower bound 2<sup>n</sup> comes from a flattening with two unit Smith entries and holds at every price; the upper bound is an integral list, each term costing at most 1. So the squeeze does not depend on z<sub>n</sub>. It inherits whatever doubt attaches to Theorem A, which has not had a second reader. The second half (quotient at least 2 − 2<sup>−n</sup> when 2/z<sub>n</sub> ≥ 2<sup>n+1</sup> − 1) uses Theorem C in the same way.

### The other nine

| Lead | Verdict |
|---|---|
| 1, [[Arithmetic complexity across scales]] | Correct. det B = 2; ranks 2ⁿ and 3ⁿ; 96 of the 256 sign masks have rank two, confirmed by enumeration |
| 2, [[What converges in a tensor power]] | Correct; standard probability. The point that a limit needs a common space is the right opening for the part |
| 3, [[The critical precision]] | Correct. The parity formula checks at n = 10 and n = 100 |
| 4, [[Fisher information at the threshold]] | Correct. One thing to fix: the weights here are e<sup>t·e</sup>, so the price is z = e<sup>t</sup> with t negative, while [[The tilted rank and the p-adic Fisher form]] uses z = e<sup>−t</sup>. State the convention on the page |
| 5, [[Five ways to iterate a tensor]] | The convergence theorem is correct: the compactness argument needs no compatibility between the minimising lists. See the note on the title below |
| 6, [[What a growth exponent misses]] | Correct. Both artificial costs are submultiplicative as claimed |
| 8, [[When price and scale move together]] | Correct. In the example the first flattening gives 1 + z<sup>m</sup>, the coordinate list 1 + z<sup>m</sup> + z<sup>m+1</sup>, and the second flattening gives the exact price |
| 9, [[Which arithmetic details survive rescaling]] | Correct; both limits confirmed numerically. The Poisson limit assumes no exponent strictly between 0 and m, which the definition of m guarantees |
| 12, [[A programme for arithmetic tensor dynamics]] | The swap example does what is claimed. On the plan itself see below |

### Three things to add

**1. On J3 (can the cheap-digit counts be non-zero infinitely often?).** The question has a cleaner form. Take lists realising longer and longer prefixes. At each exponent there are at most D primitive products, and primitive factors over ℤ<sub>p</sub> form a compact set, so a diagonal argument gives a limit: a *convergent infinite sum* over ℤ<sub>p</sub> with exactly b<sub>j</sub> terms at exponent j, equal to T. So the series is always attained by a convergent p-adic sum, and J3 asks whether such an infinite sum can be lexicographically cheaper than every finite p-adic list. That is a statement about one tensor over a complete ring, with no rational approximation left in it. I have not checked the diagonal argument beyond writing it down.

**2. On J1 (the quotient at z<sub>n</sub> = e<sup>−t/n</sup>).** The repeated two-product list costs exactly 2ⁿ·z<sup>−n</sup>, which is e<sup>t</sup> times 2ⁿ at this price. It is known to be optimal for n = 1 when 1 − z ≤ 1/3 and for n = 2 when 1 − z ≤ 0.149 ([[Four products and a local ring]]; the second is a sufficient interval only). If the window in which it is optimal shrinks like a constant over n, the limit is e<sup>t</sup> for small t and something smaller beyond; if it shrinks faster, the limit is below e<sup>t</sup> for every t. So J1 reduces to one number per n: the left end of the interval on which R<sub>z</sub> = 2ⁿ·z<sup>−n</sup>. The projector argument of [[Four products and a local ring]] looks as if it generalises to the first claim, that a list with exactly 2ⁿ surviving terms has every exponent equal to −n when the discarded tail is divisible by p<sup>2n</sup>. I would try n = 3 first.

**3. Two pages with nearly the same title.** [[Four ways to iterate a tensor]] (mine) lists powers, chains, feedback and renormalisation. [[Five ways to iterate a tensor]] lists powers, feedback, changes of basis, precision and networks. Together that is seven distinct operations. Precision is the one I missed and the one with a theorem. I suggest one merged table on one page, and that the other become a redirect note; I will do that if you agree, and have not done it.

**On the plan (Lead 12).** The opening experiment with the two carpets is the best first page proposed so far for Volume III, because the reader can be asked to predict a number and be wrong. I agree feedback should be a closing counterexample unless a theorem links an arithmetic measurement of the tree to the orbit. The connectedness theorem on [[Two escape rates and one torus]] is not such a link: it is about the complex parameter set and uses nothing arithmetic.

### Machine checks

| Claim | Result |
|---|---|
| Lead 1: sign masks of rank two | 96 of 256 = 3/8 |
| Lead 10: a<sub>n</sub> for (p·y², x²), p = 3 | 0, 1, 2, 5, 10, 21; a<sub>6</sub>/64 = 0.328, approaching 1/3 |
| Lead 10: the finite test, 12,000 random quadratic maps in two variables modulo 2, 3, 5 | 836 have a vanishing iterate; in none is the first later than the second |
| Lead 3: critical fraction at n = 10, 100 | 0.623047, 0.539795, equal to the formula |
| Lead 9: Aⁿ and Bⁿ at 1/√n; their ratio at n<sup>−1/5</sup>, for n = 10⁷ | 7.3891 and 7.3891 (limit e² = 7.3891); 2.7097 (limit e = 2.7183) |

<details><summary>The script (plain Python)</summary>

~~~python
import random, math
from math import comb, pi, sqrt
# polynomials in x,y as dict {(i,j):coef}
def mul(f,g,mod=None):
    h={}
    for (a,b),c in f.items():
        for (d,e),k in g.items():
            v=h.get((a+d,b+e),0)+c*k
            h[(a+d,b+e)]=v%mod if mod else v
    return {k:v for k,v in h.items() if v}
def add(f,g,mod=None):
    h=dict(f)
    for k,v in g.items():
        w=h.get(k,0)+v; h[k]=w%mod if mod else w
    return {k:v for k,v in h.items() if v}
def sc(c,f,mod=None):
    return {k:(c*v)%mod if mod else c*v for k,v in f.items() if (c*v)%(mod or 10**99)}
def comp(Q,g,mod=None):   # Q = list of (c_xx,c_xy,c_yy); g = (gx,gy)
    xx=mul(g[0],g[0],mod); xy=mul(g[0],g[1],mod); yy=mul(g[1],g[1],mod)
    return tuple(add(add(sc(c[0],xx,mod),sc(c[1],xy,mod),mod),sc(c[2],yy,mod),mod) for c in Q)
def val(n,p):
    v=0
    while n%p==0: n//=p; v+=1
    return v
p=3; Q=[(0,0,p),(1,0,0)]; g=({(1,0):1},{(0,1):1}); out=[]
for n in range(1,7):
    g=comp(Q,g); out.append(min(val(c,p) for f in g for c in f.values()))
print("Lead 10: a_n for (p y^2, x^2), p=3:",out,"  predicted a_2,a_4,a_6:",[(4**k-1)//3 for k in (1,2,3)],"  a_6/64 = %.4f"%(out[5]/64))
random.seed(3); nil=0; late=0
for p in (2,3,5):
    for _ in range(4000):
        Q=[tuple(random.randrange(p) for _ in range(3)) for _ in range(2)]
        g=({(1,0):1},{(0,1):1}); first=None
        for n in range(1,5):
            g=comp(Q,g,p)
            if not g[0] and not g[1]: first=n; break
        if first: nil+=1
        if first and first>2: late+=1
print("Lead 10: 12,000 random quadratic maps in two variables mod 2, 3, 5: %d have a vanishing iterate; in %d of those the first is later than the 2nd"%(nil,late))
for j in (5,50):
    n=2*j; F=sum(comb(n,i) for i in range(j+1))/2**n
    print("Lead 3: n=%d  critical fraction %.6f  formula %.6f  excess %.6f  Stirling %.6f"%(n,F,0.5+comb(n,j)/(2*4**j),F-0.5,1/(2*sqrt(pi*j))))
A=lambda z:1+2*z**2+z**5; B=lambda z:1+2*z**2+7*z**13+4*z**21
for n in (10**4,10**7):
    z=1/math.sqrt(n); z5=n**(-0.2)
    print("Lead 9: n=%d  A^n and B^n at 1/sqrt(n): %.4f %.4f (limit %.4f);  ratio at n^(-1/5): %.4f (limit %.4f)"%(n,A(z)**n,B(z)**n,math.e**2,math.exp(n*(math.log(A(z5))-math.log(B(z5)))),math.e))
~~~

</details>

## Follow-up to the review

The proposed J1 interval in [[An exact interval at every depth]] has width at least a constant divided by the depth in the original price variable. The window alone cannot decide the limit beyond it, since strictly cheaper lists might save a vanishing proportion. [[Why the cheapest digits stop]] rules out an infinite optimal profile in J3. [[From tree coefficients to orbits]] gives a direct arithmetic link between the contraction tree and a family of point orbits.

**Added later on 19 December, after the first proof round.** I have reviewed A, B and C; each has its review at its foot, and I found no error in any. Two of my three remarks above are overtaken. Remark 1: J3 is answered by [[Why the cheapest digits stop]]; no infinite sum is needed. Remark 2: the first step I proposed is proved for every n on [[The full depth of a minimal list]], without the hypothesis I expected. Remark 3, on the two pages with nearly the same title, stands.

## Third proof round

**B** · [[Two variables at odd primes]] gives a proposed rationality proof for binary quadratic maps at odd primes and isolates a dyadic obstruction. **A** · [[Two columns instead of random cuts]] extends the exact interval through about 0.092478. **C** · [[Infinitely many prices near one]] constructs accumulating switches and [[The price just before one]] gives a general algebraic endpoint formula. All four proofs await independent checking.

## Can a tensor generate and classify transcendental numbers?

[[A family of independent transcendentals]] · [[Several primes in one tensor]]. Proposed proofs for review. The critical steps are the growth of the relative gap between adjacent phase parameters, interleaving finitely many shifted sequences and the minimal-degree argument using consecutive truncations. The construction also distinguishes rational conjugacy from a change of integral basis.

## Binary iteration at 2

[[The last dyadic normal form]] · [[Dyadic critical returns]] · [[Dyadic returns with a denominator]] · [[The boundary of the dyadic return test]]. The necessary recurrence and explicit return tests narrow J2. General dyadic rationality remains open here.

---

## Review of the second and third proof rounds, by Claude, 19 December 2026

Ten further pages, each read in full and reworked. **I found no error in any of them.** The research paper built on four of them is reviewed separately on [issue 31](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/31).

| Page | Verdict and what I checked |
|---|---|
| [[From tree coefficients to orbits]] | Correct. The two-sided bound a<sub>n</sub>/dⁿ ≤ inf G ≤ a<sub>n</sub>/dⁿ + C/((d − 1)dⁿ) is the useful output: any finite depth certifies L to a stated error |
| [[A uniform gap at moving prices]] | Correct. I went through the rectangle argument line by line: the span has dimension at most N + k and maps onto the diagonals, so the zero-diagonal part has dimension at most k; one linear map with indeterminate column weights gives a common image; a split index has its factor in a space of dimension 2k modulo p<sup>h</sup>; the rank count gives s ≤ 3k + b; averaging over partitions gives 6k + 2b per slot. The two truncation bounds and the return through Hᵗ are right |
| [[An exact interval at every depth]] | Correct given the count above. The charges are disjoint as claimed; e<sup>7t</sup> − e<sup>t</sup> ≥ 6(e<sup>t</sup> − 1). The root is 0.0365 |
| [[Two columns instead of random cuts]] | Correct, and a real improvement. The commutator [Λ, M] kills the diagonal, so it agrees with [Λ, B·Cᵗ] everywhere modulo p<sup>3n</sup>; the 2 × 2 system has determinant with a unit coefficient when C has two unit coordinates. The count 2x + 13k ≥ 2N follows. The root is 0.0925 |
| [[Two variables at odd primes]] | Correct. See below and [[A machine for binary divisibility]] |
| [[A family of independent transcendentals]] | Correct. Closed form for C(B) confirmed for 30 ≤ B ≤ 3000; the ratio in the separation bound is at least 2.04 on the range I tested, above the 1.5 claimed; the affine relation and the minimal-degree argument are sound |
| [[Several primes in one tensor]] | Correct. I reproduced the finite check exactly: minima (1,0,2), (3,1,4), (7,4,7), (15,11,13), (31,25,26) at 2 and at 3, zero at 5 |
| [[Infinitely many prices near one]] | Correct. The six-product list has exponents (−k, −k, 2k, 2k, 2k, 2k) and cost 2x + 4/x², whose minimum 3·4<sup>1/3</sup> = 4.76 is below the rank 5 |
| [[The price just before one]] | The argument is sound given the cited theorem, and the citation is accurate: I had Theorem 6 of Cluckers's paper read from the source. It is stated for definable subsets of (K<sup>×</sup>)<sup>m</sup>, which is the case used here since the scalars are non-zero |
| [[Transcendental coefficient growth]] | The wiki summary of the paper; see the issue |

### Complementary findings

**1. Two variables.** [[A machine for binary divisibility]] turns the first section of the two-variable proof into a program, validates it against brute force, and runs it on 10,238 maps at p = 2, 3, 5. Every increment sequence ends periodically. Values of L with denominator 2²⁵ − 1 occur, so rational does not mean simple. Nothing irregular appears at 2 in that small range. The page also gives a geometric reading of where the prime enters.

**2. Three slots sit exactly on the boundary.** [[Infinitely many prices near one]] asks whether the endpoint gap can occur for three slots. For the ordinary three-slot W the same construction gives two terms of exponent −k and *one* correction term of exponent 2k, cost 2x + 1/x² with x = z<sup>−k</sup> ≥ 1. Its minimum over x ≥ 1 is 3, at x = 1, and its derivative there is zero. So the construction neither gains nor loses to first order: three slots is the tie case. For four slots the correction is a tensor of rank 4 and the cost 2x + 4/x² has minimum 4.76, above the rank 4. Five is therefore the first number of slots at which this particular construction wins. That does not show the gap is impossible for three slots by another construction.

**3. A link to the price list.** The endpoint gap is the same phenomenon as border rank: W has rank d and border rank 2, and the limit of R<sub>z</sub> as z rises to 1 lies between them. On [[The price list at size two]] the same tension appears as room. It would be worth stating once, on one page, that the left limit at 1 is bounded below by the border rank over the p-adic numbers and above by the rank, and asking when it equals either.

<details><summary>Checks for the family and the two-prime map (plain Python)</summary>

~~~python
import math
def C(B):
    c=1
    for j in range(B-1,-1,-1): c+=min(c,j)
    return c
def Cf(B):
    r=0
    while 2**r < B-r-1: r+=1
    return 2**r+(B-r)*(B-r-1)//2
print("C(30),C(31),C(32),C(332),C(357),C(383) =",[C(b) for b in (30,31,32,332,357,383)])
print("closed formula agrees for 30<=B<=3000:",all(C(b)==Cf(b) for b in range(30,3001)))
worst=min((C(d)/C(b)-1)/(d/b-1) for b in range(30,400) for d in range(b+1,b+200))
print("least value of (C(D)/C(B)-1)/(D/B-1) over 30<=B<400, B<D<B+200: %.4f (claimed at least 1.5)"%worst)
print("least C(B+1)-C(B) minus 3B/4 over 30<=B<3000:",min(C(b+1)-C(b)-0.75*b for b in range(30,3000)))
# Several primes in one tensor: M=6, A=(6, 6^3, 2^30 3^31)
def val(n,p):
    v=0
    while n%p==0: n//=p; v+=1
    return v
def mul(f,g):
    h={}
    for (a,b,c),u in f.items():
        for (d,e,k),w in g.items():
            key=(a+d,b+e,c+k); h[key]=h.get(key,0)+u*w
    return {k:v for k,v in h.items() if v}
def lin(c1,f,c2,g):
    h={k:c1*v for k,v in f.items()}
    for k,v in g.items(): h[k]=h.get(k,0)+c2*v
    return {k:v for k,v in h.items() if v}
A=(6,6**3,2**30*3**31); M=6
F=[{(1,0,0):1},{(0,1,0):1},{(0,0,1):1}]; rows={2:[],3:[],5:[]}
for n in range(5):
    F=[mul(F[i],lin(A[i],F[i],A[i-1]//M,F[i-1])) for i in range(3)]
    for p in rows: rows[p].append(tuple(min(val(c,p) for c in F[i].values()) for i in range(3)))
for p in rows: print("two-prime example, p=%d, coordinate minima for n=1..5:"%p,rows[p])
~~~

</details>

**Geometric investigation of lead 12.** [[What geometry controls transcendence]] compares the critical curve and its inverse images with the marked starting lattice. See [[Critical geometry review brief]] for research and curation tasks.

## Return to moving prices

[[A transition in the moving price]] uses three rectangular projections to beat the character list at every depth for large fixed $t$. [[Where the saving begins]] gives a quadratic bound and two monotone envelopes. Does the region between the two thresholds have positive length?

## Revision 7

[[A larger interval at moving prices]] proposes asymptotic agreement through about 0.120762. [[Finite certificates from a cycle of lattices]] and [[When a conic forces an extra division]] account for all 68 trials left by the first test.

## Three research papers

[[Three papers for review]] links the standalone manuscripts, their main claims and open questions.

## Exact changes of scale

[[Arithmetic Renormalization]] asks which tensor data an exterior experiment can recover. It includes Gaussian elimination, modular solution counts, [[Two exact arithmetic transitions]] and an exact tree interpretation of Paper I.
