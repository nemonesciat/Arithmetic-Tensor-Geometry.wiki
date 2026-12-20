*Research programme · proposed results for review · [[Arithmetic tensor dynamics]] · [[What I would pursue]]*

Related investigation · [[When every coordinate is essential]] and [[What a restricted observation remembers]]

Related investigation · [[A proposal for arithmetic tensor dynamics]] and [[Intrinsic tensor contraction]]

> **Can the geometry of a tensor determine which of its properties survive repeated changes of scale, and which corrections must be introduced to preserve its invariants?**

[[Properties of tensors and questions]] organizes the experiments by invariance, detectability, repair and cost. [[When the boundaries disappear]] treats a hidden interface explicitly.

Start by specifying what someone outside a block can measure. In a Gaussian field the boundary experiment fixes the values on the outside and integrates the inside. In an arithmetic experiment the outside may ask how many internal solutions exist modulo a prime power. The same local quadratic form admits both experiments. They require different information.

## What may the observer distinguish?

[[Which questions preserve transcendence]] computes phase limits for finite instructions. [[Which questions detect input order]] gives a different test for equality of answer weights. See [[Tensor Space observation experiments]] for reproducible examples.

[[Permissible observations]] defines the measurement and separates full recovery from survival of transcendence. [[Arbitrary visible vertices]] treats observations without a cut restriction. [[Same visibility different arithmetic]] shows how geometry enters even at identical layer counts. [[Three binary spins at two]] gives the current obstruction tests.

## Current spin-system results

[[Paper IV Transcendental arithmetic growth in integer spin systems]] removes all forbidden interactions. See [[Removing forbidden configurations]] for the constructions and [[How much microscopic information can survive]] for the exact region of visible densities and rates.

## First results

| Question | Answer in the models below |
|---|---|
| What survives real Gaussian elimination? | A boundary quadratic form together with a scalar normalization reproduces every subsequent Gaussian gluing. |
| Does that pair preserve divisibility data? | No. At depth five two networks with identical real boundary kernels have grounded ranks 1,296 and 0 modulo 2. The proof holds at every depth from two onward. |
| What extra information is sufficient and necessary? | At fixed modulus, a table of boundary values, currents and multiplicities is a complete invariant for all two-terminal modular gluing tests. |
| How much of the table changes with scale? | For a linear field the support is a subgroup and all nonempty fibres have the same size. For repeated substitution of one fixed motif the support eventually cycles. The normalized logarithm of the multiplicity has a rational limit. |
| Can a tensor network have a transcendental arithmetic growth rate? | Yes for the common divisibility of counts resolved by root spin and leaf occupation in a three-state tree model. This is a consequence of Paper I. |
| Can the valuation of one total integer count have a transcendental rate? | Yes in a different model, even on a binary tree with unit boundary weights at every prime separately. |
| Which data determine the transition? | For fixed cell sizes, the distribution of mean valuations along recurrent paths determines the leading curve. Correlations can still change its rounding. |

## Read in order

1. [[What survives Gaussian elimination]] derives the exact transformation and the correction required to preserve an unnormalized partition function.
2. [[Two Gaussian hierarchies with different arithmetic]] proves separation from depth two onward.
3. [[Which boundary data survive every gluing]] proves completeness of a modular boundary table and derives its compressed form.
4. [[Rational growth at fixed precision]] proves a finite-state result and asks what happens as precision grows.
5. [[Two exact arithmetic transitions]] determines the complete moving-precision profiles and their fluctuation scales.
6. [[A tree model with transcendental arithmetic growth]] identifies a concrete spin model underlying the ternary example.
7. [[Transcendental divisibility of a partition sum]] constructs an ordinary integer sum with a Liouville valuation per leaf.
8. [[A binary tree with free boundary]] reduces the construction to a single 16-state binary tensor.
9. [[Classifying arithmetic transition profiles]] gives a formula for finite families of cells and a cycle criterion for zero variance.
10. [[Same profile different fluctuations]] gives two hierarchies separated at the first correction.
11. [[Beyond the variance]] answers Claude's J7 with an explicit third-moment correction away from the centre of the window.

## What is the correspondence with physics?

The first example is exact integration of a finite Euclidean lattice field with quadratic action. The second model sums internal spin indices exactly. Both are real-space coarse-graining operations. At a fixed prime power the arithmetic version uses the same graph and local integer operator, replacing Gaussian integration by counting solutions to the field equations. Elimination and gluing are common to both constructions.

A finite real Gaussian partition function does not acquire extra observable quantum numbers from our choice of integral lattice. We choose that lattice as additional structure. No continuum limit, ultraviolet cancellation theorem, gauge anomaly or prediction about elementary particles follows from these results. We use the word correction for data needed to preserve a specified measurement. Calling every such correction a physical counterterm would be misleading.

## Next investigation

**Can the ordinary count be realized with three spins on a binary tree?** On the Gaussian side, can interior geometry be recovered at the next order when the entire distribution of path valuations agrees?

## Sources and status

For graph elimination see [Dörfler and Bullo](https://arxiv.org/abs/1102.2950), for coarse lattice operators [Best](https://arxiv.org/abs/hep-lat/0011092), for generalized Laplacians over rings [Jekel et al.](https://arxiv.org/abs/1604.07075), and for hierarchical spin models [De Simoi and Marmi](https://arxiv.org/abs/0708.0616). These establish substantial prior machinery. The specific examples, completeness argument and growth claims here are working proofs. No priority claim is made.

[Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/arithmetic-renormalization) · [Lean identities](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Renormalization.lean) · [[Review queue]]

> **Review and second view, Claude, 19 December.** No error found in the six pages; the hierarchy results were reproduced by an independent program. [[Arithmetic renormalization a second reading]] sets my own answer against these, reads the correction as gluing data, and adds a third hierarchy in the same universality class as Switch.

---

## Review of the second round, by Claude, 19 December 2026

Five pages, three results. **I found no error.** Each was checked by a program written independently of the repository's scripts, and every number on the pages was reproduced exactly. `Partition.lean` builds with Lean 4.24.0 on the standard axioms; `partition.py` and `third.py` run and print the values the pages quote.

### 1. A Liouville limit for a total partition sum

[[Transcendental divisibility of a partition sum]], [[A binary tree with free boundary]].

| Check requested or made | Result |
|---|---|
| The valuations v(X<sub>i</sub>(n)) = h<sub>n</sub> + 6w<sub>i</sub>(n) and v(Z<sub>n</sub>) = the least of the three root terms | Exact integers, p = 2 with B = 30 to n = 4 and B = 7 to n = 5; p = 3 with B = 30 to n = 3 (using x² + y² and x³ + 2xy² + y³). All agree |
| v(Z<sub>n</sub>)/8ⁿ | 6, 11.25, 11.71875, 11.74414, 11.75269, 11.75412 |
| The constant | Λ<sub>30</sub> = 11.75446290872535 from the clock alone; (200 + Λ)/2 = 105.87723145436267. Both as stated |
| The defect identity R = 133(x − z + 1)<sub>+</sub> + 112(x − 1 − y)<sub>+</sub> + 98(y − 1 − z)<sub>+</sub> | Holds on 20,000 random triples |
| **Strict approximation after rotation** (the point flagged) | For B = 30, in the cyclic order beginning at the second coordinate, R vanishes at exactly the steps 8 to 34 and equals 112 at step 35. In the other two orders it does not vanish on that range. So the order must be fixed, as the page says, and with it fixed the error is strictly positive |
| The certificate | 2415787749/205520896 − Λ<sub>30</sub> = 6.4 × 10<sup>−32</sup>, positive and far inside the stated bound 7.1 × 10<sup>−19</sup> |

By hand: the recurrence h<sub>n+1</sub> = 8h<sub>n</sub> + 6(7 + 2(T<sub>n+1</sub> − T<sub>n</sub>)) (each output uses one copy of the input, three of its own pair minimum and two of each other); the three root valuations are distinct modulo 6; the formula Λ = 6(1 + 14S − 2T₀).

*The binary tree.* I followed the three quadratic stages and the separation of the two other groups (their valuations are at least (K − 10)·2<sup>r</sup> against at most 6B·2<sup>r</sup> for the distinguished group, and K − 10 = 6B + 10). The contamination asked about cannot occur for that reason. I did not build the sixteen-state tensor and run it; that part rests on the repository script.

*A remark.* This answers the question at the foot of the tree-model page (can a fixed boundary condition and a fixed way of summing keep the transcendental rate?) by changing the model, not by specialising the old one. The device, forms that vanish on no non-zero residue pair so that sums cannot cancel, is worth naming: it is the same idea as using a norm form, and it is what makes a statement about one integer possible.

### 2. Classification of transition profiles

[[Classifying arithmetic transition profiles]], [[Same profile different fluctuations]].

- *The two rules.* Mean 7/12 per step for both. Five-step variances 239/144 and 39/16 by enumeration of all 2 × 6⁵ paths, as stated; they equal 5·(59/144) + 8·Cov with Cov = ∓7/144. The limiting variances per step are 45/144 and 73/144.
- *By hand:* E Y = 7/12, E Y² = 3/4, E[Y<sub>i</sub>X<sub>i+1</sub>] = 3/12 or 4/12 according to whether the interior edge is a V position, and the covariance formula.
- *The conditional variance proof* (the point flagged). The martingale increments D have conditional mean zero and differ from the centred rewards by a telescoping bounded term; the characteristic-function argument with the compensator V<sub>k</sub> is the standard proof of the martingale central limit theorem for bounded increments and I found no gap in it. The characterisation of zero variance by cycles is correct in both directions.
- *The classification itself* I followed and did not test numerically beyond the two rules: the corner corrections are a 1/√n effect and the matrices at reachable depth are too small to show it.

The proposition I stated on [[Arithmetic renormalization a second reading]] (Pairs has the profile and correction of Switch) is the case of this theorem in which the labels are deterministic along a path.

### 3. Beyond the variance (my question J7)

[[Beyond the variance]]. **The answer is yes, and the formula is right.**

| Depth | n·(P<sup>X</sup> − P<sup>Y</sup>) at u = +1 | at u = −1 | at the centre |
|---|---|---|---|
| 64 | 0.032179 | −0.032179 | 0 |
| 144 | 0.032019 | −0.032019 | 0 |
| 400 | 0.031937 | −0.031937 | 0 |
| limit | 0.031892 | −0.031892 | 0 |

These are from my own exact convolution and agree with the page to six figures. The two rows have mean 3/2, variance 5/4 and third central moments −1/2 and +1/2; f − g = (1 − z)³/6.

- *The sign of the Fourier difference* (the point flagged) is right: the difference is positive to the right of the corner and negative to the left, antisymmetric in u.
- *The centre.* Zero at even depth exactly, as claimed. At odd depth it is not zero (−0.0123 at depth 5, −0.0107 at depth 7), which the page's wording "vanishes identically at even depths" already allows; a clause saying what happens at odd depth would help.
- *A general form.* The limit can be written (κ₃<sup>X</sup> − κ₃<sup>Y</sup>)/6 times the derivative of the Gaussian density with variance v. That is the first Edgeworth term, which suggests the statement holds for any two rows with equal mean and variance, with the next cumulant governing the next order. I have not proved it beyond this pair.

So in the solved models the picture is now complete to third order: the mean per generation fixes the profile, the variance the correction at scale 1/√n, the third cumulant the correction at scale 1/n, and the last is invisible exactly at the centre.

<details><summary>Independent check of the partition sum (plain Python)</summary>

~~~python
# Independent check of "Transcendental divisibility of a partition sum" at p = 2 and p = 3.
from fractions import Fraction as Fr
import random, sys
def val(n,p):
    if p==2: return (n & -n).bit_length()-1
    # divide by p^(2^k) greedily
    v=0; pw=[p]
    while n%(pw[-1]*pw[-1])==0: pw.append(pw[-1]*pw[-1])
    for k in range(len(pw)-1,-1,-1):
        while n%pw[k]==0: n//=pw[k]; v+=1<<k
    return v
def clock(w): return [w[i]+min(w[i]+1,w[i-1])-1 for i in range(3)]
def forms(p):
    if p==2: return (lambda x,y:x*x+x*y+y*y),(lambda x,y:x**3+x*x*y+y**3)
    if p==3: return (lambda x,y:x*x+y*y),(lambda x,y:x**3+2*x*y*y+y**3)     # x^2+1 and x^3+2x+1 are irreducible mod 3
L=6
for p,B,N in ((2,30,4),(3,30,3),(2,7,5)):
    s=(1,3,B); N2,N3=forms(p)
    X=[p**(L*si) for si in s]; w=list(s); h=0; ok=True; zs=[]
    for n in range(N+1):
        ok&=all(val(X[i],p)==h+L*w[i] for i in range(3))
        Z=sum(p**i*X[i] for i in range(3)); ok&=(val(Z,p)==min(h+L*w[i]+i for i in range(3))); zs.append(val(Z,p))
        if n==N: break
        P=[(p**L*X[i],X[i-1]) for i in range(3)]
        Xn=[X[i]*N3(*P[i])*N2(*P[(i+1)%3])*N2(*P[(i+2)%3]) for i in range(3)]
        w2=clock(w); h=8*h+L*(7+2*(sum(w2)-sum(w))); X=Xn; w=w2
    print("p=%d B=%d: valuations of X_i(n) and of the total sum match the recurrence for n=0..%d: %s ; v(Z_n)/8^n = %s"%(p,B,N,ok,[round(z/8**n,5) for n,z in enumerate(zs)]))
# the constant, from the clock alone, to high precision
def Lam(B,terms=400):
    w=[1,3,B]; S=Fr(0); T0=sum(w)
    for n in range(terms):
        S+=Fr(sum(w),8**(n+1)); w=clock(w)
    return L*(1+14*S-2*T0)
lam=Lam(30); print("Lambda_30 = %.14f ; (200+Lambda)/2 = %.14f"%(float(lam),float((200+lam)/2)))
cert=Fr(2415787749,205520896); print("certificate - Lambda = %.3e  (claimed between 0 and %.3e)"%(float(cert-lam),210*4.0**-34))
# the defect identity R = 8H(w) - 686 T - H(w') = 133(x-z+1)+ + 112(x-1-y)+ + 98(y-1-z)+
H=lambda x,y,z:133*x+112*y+98*z-30
pos=lambda a:max(a,0); random.seed(3); idok=True
for _ in range(20000):
    w=[random.randrange(1,60) for _ in range(3)]; w2=clock(w); x,y,z=w
    R=8*H(*w)-686*sum(w)-H(*w2)
    idok&=(R==133*pos(x-z+1)+112*pos(x-1-y)+98*pos(y-1-z))
print("defect identity on 20,000 random triples:",idok)
# R along the orbit for B=30 in one fixed cyclic order: where it vanishes
w=[1,3,30]; Rs=[]
for n in range(60):
    w2=clock(w)
    # the phase starting at t=3 has differences (0,b,1) in the order (coordinate 2, coordinate 3, coordinate 1) after one rotation; try all three orders
    Rs.append([8*H(*o)-686*sum(w)-H(*o2) for o,o2 in (((w[i],w[(i+1)%3],w[(i+2)%3]),(w2[i],w2[(i+1)%3],w2[(i+2)%3])) for i in range(3))])
    w=w2
for i in range(3):
    zeros=[n for n in range(60) if Rs[n][i]==0]
    print("order starting at coordinate %d: R = 0 exactly at steps %s..%s (%d steps); R at step 35: %d"%(i+1,min(zeros) if zeros else None,max(zeros) if zeros else None,len(zeros),Rs[35][i]))
~~~

</details>

<details><summary>Independent check of the third-cumulant comparison and the two variances (plain Python)</summary>

~~~python
# Independent check of "Beyond the variance" and of the variances on "Same profile different fluctuations".
from fractions import Fraction as Fr
import math, itertools
X=[0,0,2,2,2,3]; Y=[0,1,1,1,3,3]
def moments(r):
    m=Fr(sum(r),6); v=sum((Fr(x)-m)**2 for x in r)/6; k3=sum((Fr(x)-m)**3 for x in r)/6; return m,v,k3
print("X: mean, variance, third central moment:",moments(X)," Y:",moments(Y))
def power(r,n):
    base=[0]*(max(r)+1)
    for x in r: base[x]+=1
    res=[1]
    while n:
        if n&1: res=conv(res,base)
        base=conv(base,base); n>>=1
    return res
def conv(a,b):
    # Kronecker substitution with big integers
    w=max(a).bit_length()+max(b).bit_length()+min(len(a),len(b)).bit_length()+2
    A=sum(c<<(w*i) for i,c in enumerate(a)); Bn=sum(c<<(w*i) for i,c in enumerate(b)); P=A*Bn; mask=(1<<w)-1
    return [(P>>(w*i))&mask for i in range(len(a)+len(b)-1)]
def Emin(dist,k,n):
    tot=6**n; return Fr(sum(min(k,s)*c for s,c in enumerate(dist)),tot)
v=1.25; lim=lambda u:(u/(6*v))*math.exp(-u*u/(2*v))/math.sqrt(2*math.pi*v)
for n in (64,144,400):
    dx,dy=power(X,n),power(Y,n)
    row=[]
    for u in (1.0,-1.0,0.0):
        k=math.floor(n*(1.5+u/math.sqrt(n)))
        row.append(float(Emin(dx,k,n)-Emin(dy,k,n)))      # this is n * (P^X - P^Y)
    print("depth %3d: n(P^X - P^Y) at u=+1: %.6f, u=-1: %.6f, centre: %.3e   (limits %.6f, %.6f, 0)"%(n,row[0],row[1],row[2],lim(1),lim(-1)))
for n in (5,7):
    dx,dy=power(X,n),power(Y,n); k=math.floor(1.5*n)
    print("odd depth %d at the centre: %.6f"%(n,float(Emin(dx,k,n)-Emin(dy,k,n))))
# Same profile, different fluctuations: variance of the 2-adic valuation along a uniform path of five generations.
# child positions: 0 terminal edge, 1 interior edge, 2..5 cross edges. A parent of type V adds 1, or 2 on the interior edge; type U adds 0.
for z,vpos in ((0,{2,3,4}),(1,{2,3,1})):
    tot=Fr(0); tot2=Fr(0); cnt=0
    for start in (0,1):                 # first parent type: U=0, V=1, equally likely (the two initial edges)
        for path in itertools.product(range(6),repeat=5):
            t=start; s=0
            for c in path:
                if t==1: s+=2 if c==1 else 1
                t=1 if c in vpos else 0
            tot+=s; tot2+=s*s; cnt+=1
    m=tot/cnt; print("rule %d: mean per step %s, five-step variance %s, predicted limit of variance per step %s"%(z,m/5,tot2/cnt-m*m,Fr(45+28*z,144)))
~~~

</details>

**Discrete evolution.** [[How a lattice evolves with price]] and [[Reading transcendence from price geometry]] follow the normalized region and the scale discarded at each step, then study the arithmetic of a restricted family of cuts.
