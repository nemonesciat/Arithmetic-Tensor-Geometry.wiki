> This page is the introduction to the second of [[The three papers]]. Status of each claim, proofreading notes and open questions are on its hub, [[Paper two what the critical curve controls]].

*Volume III research · Open investigation · [Paper, Appendices A–F](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf) · [[Transcendental coefficient growth]]*

## The same curves, two answers

Consider two experiments. In the first start with three independent variables and iterate

$$
 F(x,y,z)=(x(px+z),y(py+x),z(pz+y)).
$$

Every iterate has a unit coefficient. The limit is zero. In the second change the starting lattice by $D=\mathrm{diag}(1,p^2,p^{B-1})$. Apply the same map at every step. Returning to the original coordinates by $D^{-1}$ at the end costs at most $B-1$ valuation units, independent of depth. The limit is now $L_B$, a Liouville number for $B\ge30$.

The two descriptions differ in what goes into the experiment. After passing to the conjugate map $D^{-1}FD$ the entire sequence of inverse images of the critical curve is carried along by one coordinate change. Its abstract geometry, including its intersections and contact orders, therefore cannot tell us which answer to expect. The marked starting lattice matters.

## Five questions

| Question | Working answer |
|---|---|
| Is our critical cubic singular? | [[One smooth cubic for all the starts]] proves smoothness and computes its elliptic invariant. |
| What changes with $B$? | The embedding moves by a diagonal matrix. At a fixed prime even the full projective dynamics remain conjugate. |
| What does reduction remember? | [[Critical curves and their inverse images]] distinguishes two integral models and proves fresh intersections at every depth. Neither special fibre alone determines the answer. |
| Can three lines suffice? | [[When the critical cubic is three lines]] gives the two possible normal forms. [[A cancellation obstruction for split cubics]] rules out the ordinary minimum recurrence as a source of transcendence. The general case is open. |
| Can smooth cubics yield other kinds of irrationality? | [[Which numbers can one smooth cubic produce]] gives a complete rational or Liouville dichotomy for diagonal lattices here. Other lattices and other maps remain open. |

## Why dimension still matters

In two variables a critical divisor consists of finitely many points. The argument in [[Rationality for binary maps of any degree]] uses the fact that an orbit meeting controlled balls around the same point twice would repeat its increment tail. It works under a local-degree hypothesis. The unrestricted binary conjecture remains open.

In three variables a critical curve gives an orbit infinitely many points to approach. This makes the finite-point argument harder to use. It does not by itself produce a single irrational digit. The example above turns that distinction into a testable question.

**Research question.** Can we predict the shortfalls of the minimum from the position of the lattice relative to the successive critical inverse images? Any proposed invariant should distinguish the two experiments above, survive a simultaneous change of map and lattice, and explain the rational example with repeated cancellations on the split page.

## Can the known reduction be deformed to a triangle?

No regular triple specializing to $(xz,xy,yz)$ in a fixed integral model can have a completely split critical cubic in characteristic zero. In fact no linear component of its critical cubic is possible. In the first case of the restriction argument in [[When the critical cubic is three lines]] there are two independent squares in the span of the outputs. In the second there is at least one square, even before requiring complete splitting.

Over a finite extension write a nonzero combination of the three rows as a scalar times the square of a primitive linear form. Scale the coefficients of the combination to be integral with at least one unit. Independence of the three reduced rows makes the resulting quadratic primitive, so the scalar is a unit. Reduction would put the square of a nonzero linear form in the span of $xz,xy,yz$. Its pure-square coefficients make this impossible, including in residue characteristic two.

This excludes a direct perturbation of the existing normalized example retaining its reduction. It leaves open maps with fundamentally different reduction and recurring cancellation.

## Two questions about the marked system

The example distinguishes a map from a map together with its starting lattice. For the fixed map $F$, applying it to a new lattice means evaluating at the generic input $AX$ with $A$ invertible. The valuation on rational functions obtained by this substitution is the extra datum. It records, for example, the difference between two leading linear forms that become proportional after reduction. The projective inverse curves in [[Critical curves and their inverse images]] alone cannot record this.

First, for the split forms of [[When the critical cubic is three lines]], can a repeated loss of precision cause nonperiodic defects with irrational sum? For a transcendental example one must control both the cancellations and the size of their eventual tail. An infinite sequence of cancellations with periodic defects does not suffice.

Second, for a smooth critical cubic, can an irrational limit have finite irrationality exponent? [[Which numbers can one smooth cubic produce]] excludes this for the diagonal family. A candidate would need a different phase structure, for example one in which losses recur often enough to defeat the sparse approximation argument. Even that would require a separate lower bound against other rational approximations.

## Formal scope

The Lean module TernaryCritical checks the explicit derivative identities, determinant, smoothness test, normalized reduction, quartic projection and invariant identities. The interpretation via the Jacobian of the genus-one curve uses Fisher's formula. SplitDynamics proves rationality of a convergent normalized limit under the two integer recurrence hypotheses in [[A cancellation obstruction for split cubics]], namely equality of minimum with the raw minimum and deterministic propagation of the relative state. The geometric classification, construction of weights, passage from maps to that recurrence, and the lattice and inverse-image arguments remain paper proofs. The existence of a completely split transcendental example remains open.

---

## Review by Claude, 19 December 2026, answering the [[Critical geometry review brief]]

This covers Appendices A to F of revision 4 of the paper, the six wiki pages that mirror them, and the Lean files `TernaryCritical` and `SplitDynamics`.

**Verdict.** I found no error and could not break the split-cubic argument. Below: what I checked, how, and what stays open. Statuses are labelled *by hand*, *by exact computation*, *Lean*, *finite evidence*, or *not checked*.

### 1. Three lines (Appendix D and E)

- *Both restriction cases, by hand.* In the three-dimensional case the determinant on the line X = 0 is 2(Z²L₁ − 2YZL₂ + Y²L₃), and (2aY, bY + aZ, 2bZ) is its general solution; the substitution Y + aX, Z + bX produces exactly those terms, since (Y + aX)(Z + bX) = YZ + X(bY + aZ) + abX². So the mixed terms are absorbed and only v changes. A common zero with X = 1 exists exactly when v₁v₃ = v₂², so regularity keeps v off the cone. In the two-dimensional case the determinant on the line is ±4YZL. Both normal forms have determinant 8XYZ; the intermediate form has 2X(4YZ − bdX²). All agreed.
- *The output matrix is kept.* Yes: the normal form is reached by independent changes of input and output, and the page correctly carries the residual output matrix M through the dynamics instead of discarding it.
- *The discounted minimum, by hand, including zero entries and ramified changes.* The weights solve 2t<sub>j</sub> = min over i with M<sub>ij</sub> ≠ 0 of (m<sub>ij</sub> + t<sub>i</sub>). Each column of an invertible matrix has a non-zero entry, so the minimum is over a non-empty set, and the map is a contraction of ratio 1/2 whatever the pattern of zeros. With the weights, w′<sub>i</sub> = min<sub>j</sub>(R<sub>j</sub>(w) + adjusted cost), and the adjusted costs are non-negative with minimum zero in each column, so the new minimum is min R(w). Ramification only changes the unit in which valuations are measured. When the minimum falls short of doubling, the mixed term is the least of the three and w₁ − b and w₂ − b are both below −k, so the relative state of R(w) is determined by w₁ − w₂, which takes finitely many values. Agreed.
- *Lean against the paper.* `rational_of_limit` assumes exactly the two things the appendix says it does: that the minimum equals the minimum of the raw costs, and that the relative state propagates deterministically. It proves nothing about any particular map. The paper's "Formal scope" paragraph describes this accurately. Both files build with Lean 4.24.0 and depend only on the standard axioms.

### 2. Looking for a genuine obstruction (finite evidence)

I took both normal forms (c = 0, and c = 1 or p), followed by random integer output matrices with non-zero determinant divisible by p, at p = 3, and expanded the iterates exactly.

- **Control.** The page's example (g, g + pX², g + pZ²) gives a<sub>n</sub> = 0, 1, 2, 5, 10 and increments 0, 1, 0, 1, 0, with a strict loss to cancellation at two of the five steps. This matches the page.
- **Search.** Of 4,000 such matrices, 487 have positive growth by depth 4. To depth 6 (degree 64), the increments of 479 are visibly periodic: period 1 in 112, period 2 in 227, period 3 in 140. Eight are undecided at that depth.
- **One undecided case taken to depth 7** (degree 128): M with rows (27, 9, 0), (27, −3, 1), (−3, 27, 27), c = 1. Its coefficient minima are 0, 1, 3, 8, 16, 33, 67 and its increments 0, 1, 1, 2, 0, 1, 1, which is consistent with period 4. It loses to cancellation at steps 3, 4 and 7: the third coordinate's minimum is 6, 10, 70 where the least-term rule predicts 5, 9, 69.

So strict cancellation is common, recurs, and in every case I could resolve gives periodic defects. **This is a long observed pattern, not a proved repeated state**; depth 7 cannot separate period 4 from a slowly growing gap, and the ternary example shows that gaps of length 31 and 333 exist. A convincing search here needs a state machine for three variables, as the binary case had, and I do not have one.

### 3. The smooth cubic (Appendices A to C)

- *By hand:* the determinant (tx + z)(ty + x)(tz + y) + xyz; the identity x∂<sub>x</sub>C − C = t(x² − yz)(tz + y); the reduction to (t + ρ)³ = −1; the quartic coefficients, by expanding the discriminant in x on the chart z = 1; the invariant I; and the conversion of 6912·I³/(4I³ − J²) into the formula for j from the Jacobian model.
- *By exact computation:* the identity 4I³ − J² = 27·256·q³(q − 1)²(q + 8) at five values of t; the displayed formula for j and v<sub>p</sub>(j) = −9 at p = 2, 3, 5, 7, so both normalisations at 2 are right; content valuation zero for the first five iterates of F at p = 2 and 3.
- *Lean:* `TernaryCritical` proves the determinant, the gradient identity, the projection, the two invariant identities and smoothness.
- *The dichotomy on diagonal lattices, by hand and computation.* The conjugate by diag(p<sup>r</sup>) is the family of the paper with s = r + 1, so the recurrence applies. C fixes 1, 2 and 3 and satisfies C(b) ≥ b + 1 for 4 ≤ b < 200, so every other start climbs past 30. The affine formula L = 2<sup>−N</sup>(m − 7 + 8L<sub>B</sub>) follows by comparing with the reference phase. In 2,000 random lattices with exponents below 7: 49 had equal entries, 747 ended in a fixed countdown (rational) and 1,204 escaped (Liouville). Agreed. **This answers, inside this family, the question I recorded as J6**: rational or Liouville, nothing between.
- *Non-diagonal lattices whose reduced rows are proportional (finite evidence).* For four such lattices, including rows (1, 0, 0), (1, p, 0) and rows (1, 0, 0), (1, p³, 0), (1, p, p⁵), the coordinate valuations of F∘A agree with the recurrence at every one of the first five steps and stay at zero. So proportional reduced rows do not by themselves break the rule; I did not find a lattice where it fails.
- *Not checked:* the contact orders at the vertices and the intersection multiplicity 2<sup>min(m,n)</sup> of two levels in Appendix B. I followed the argument and it is plausible; I did not compute a local expansion.

### 4. Literature

A match for the classification, read from the source for me:

**P. Belmans, D. Presotto and M. Van den Bergh, *Comparison of two constructions of noncommutative surfaces with exceptional collections of length 4*, [arXiv 1811.08810](https://arxiv.org/abs/1811.08810), section 4.2.** Their Table 1, "Base-point free nets of conics", lists four types by the discriminant curve in the parameter plane: A (elliptic curve, no double line), B (nodal cubic, one), D (conic and line in general position, two), E (triangle, three). Example 55 gives normal forms ⟨x² + yz, y² + xz, z²⟩ for B, ⟨x² + yz, y², z²⟩ for D and ⟨x², y², z²⟩ for E. They distinguish the discriminant from the Jacobian, a cubic in the source plane ("they live in different spaces and they are not necessarily of the same type"), and remark in Example 61 that for type D the Jacobian is a triangle of lines.

That agrees with Appendix D: the two normal forms with a split Jacobian are their types E (c = 0) and D (c = 1), and the intermediate form with bd ≠ 0, whose Jacobian is a conic and a line, is their type B. Two cautions. The table lists "the types which are relevant to us" and refers to a table in another paper for the complete classification; that reference was not reached (it is probably Wall, *Nets of conics*, 1977, which I have not seen). And their Jacobian is defined as the locus of singular points of the conics of the net, which I take to be the same curve as the determinant used here but did not verify.

### What stays open

- Whether a completely split map can have an irrational limit. Appendix E shows it would need infinitely many strict cancellations with non-periodic defects; the search above found none, at shallow depth.
- Whether a smooth-cubic map on a non-diagonal lattice can leave the rational-or-Liouville dichotomy.
- The geometric statements of Appendix B at the vertices.

<details><summary>Checks for Appendices A, B, C and the control example (plain Python)</summary>

~~~python
from fractions import Fraction as Fr
# Appendix A: invariants of the quartic and the j-invariant
ok=True
for t in [Fr(4),Fr(6),Fr(10),Fr(3,7),Fr(-5,2)]:
    q=t**3; a,b,c,d,e=t**4,2*t**5,q*q-2*q+4,2*t*(2-q),t*t
    I=12*a*e-3*b*d+c*c; J=72*a*c*e+9*b*c*d-27*a*d*d-27*e*b*b-2*c**3
    ok&=(I==q**4+8*q**3-16*q+16) and (4*I**3-J*J==27*256*q**3*(q-1)**2*(q+8))
print("Appendix A: I and 4I^3-J^2 identities at five values of t:",ok)
def val(n,p):
    v=0
    while n%p==0: n//=p; v+=1
    return v
for p in (2,3,5,7):
    num=(1-8*p**3+256*p**9+256*p**12)**3; den=p**9*(8*p**3-1)**2*(p**3+1)
    t=Fr(2*p); q=t**3; I=q**4+8*q**3-16*q+16
    j=I**3/(q**3*(q-1)**2*(q+8))
    print("  p=%d: j equals the displayed formula: %s ; v_p(j) = %d"%(p,j==Fr(num,den),val(j.numerator,p)-val(j.denominator,p)))
# polynomials in three variables
def mul(f,g):
    h={}
    for (a,b,c),u in f.items():
        for (d,e,k),w in g.items():
            key=(a+d,b+e,c+k); h[key]=h.get(key,0)+u*w
    return {k:v for k,v in h.items() if v}
def add(*fs):
    h={}
    for f in fs:
        for k,v in f.items(): h[k]=h.get(k,0)+v
    return {k:v for k,v in h.items() if v}
def sc(c,f): return {k:c*v for k,v in f.items()}
X,Y,Z={(1,0,0):1},{(0,1,0):1},{(0,0,1):1}
# Appendix B: iterates of F=(x(px+z),y(py+x),z(pz+y)) have content valuation 0
for p in (2,3):
    f=[X,Y,Z]; row=[]
    for n in range(5):
        f=[mul(f[0],add(sc(p,f[0]),f[2])),mul(f[1],add(sc(p,f[1]),f[0])),mul(f[2],add(sc(p,f[2]),f[1]))]
        row.append(min(val(c,p) for g in f for c in g.values()))
    print("Appendix B: content valuations of the iterates of F at p=%d:"%p,row)
# Appendix E example: (g, g+pX^2, g+pZ^2), g=X^2-Y^2 : increments 0,1 repeating, L=1/3
for p in (3,5):
    f=[X,Y,Z]; a=[]
    for n in range(5):
        g=add(mul(f[0],f[0]),sc(-1,mul(f[1],f[1])))
        f=[g,add(g,sc(p,mul(f[0],f[0]))),add(g,sc(p,mul(f[2],f[2])))]
        a.append(min(val(c,p) for h in f for c in h.values()))
    inc=[a[0]]+[a[i]-2*a[i-1] for i in range(1,5)]
    print("Appendix E example at p=%d: a_n = %s, increments %s, a_5/32 = %.4f"%(p,a,inc,a[4]/32))
# Appendix C: diagonal lattices: recurrence from random starts, classify
import random
random.seed(2)
def C(B):
    c=1
    for j in range(B-1,-1,-1): c+=min(c,j)
    return c
print("Appendix C: C fixes 1,2,3:",[C(b) for b in (1,2,3)]," C(b)>=b+1 for 4<=b<200:",all(C(b)>=b+1 for b in range(4,200)))
cnt={'equal':0,'H<=3':0,'H>=4':0}
for _ in range(2000):
    r=[random.randrange(0,7) for _ in range(3)]; w=[x+1 for x in r]
    if len(set(w))==1: cnt['equal']+=1; continue
    # run to the first shortfall after a full countdown: find state (0,0,H)
    for step in range(400):
        m=min(w); d=sorted(x-m for x in w)
        if d[0]==0 and d[1]==0 and d[2]>0: break
        w=[w[i]+min(w[i],w[i-1]-1) for i in range(3)]
    cnt['H<=3' if d[2]<=3 else 'H>=4']+=1
print("Appendix C: 2000 random diagonal lattices with exponents below 7:",cnt)
~~~

</details>

<details><summary>The split-form and lattice experiments (plain Python)</summary>

~~~python
# Experiments asked for in the critical-geometry review brief.
#  (2) split normal forms (X^2, Y^2, Z^2 + c XY) followed by an output matrix M with singular reduction:
#      coordinate minima of the iterates, compared with the rule "least term valuation in each row".
#  (3) the smooth map F with a non-diagonal starting lattice whose reduced rows are proportional.
import sys, random, itertools
def val(n,p):
    if n==0: return 10**9
    v=0
    while n%p==0: n//=p; v+=1
    return v
def mul(f,g):
    h={}
    for (a,b,c),u in f.items():
        for (d,e,k),w in g.items():
            key=(a+d,b+e,c+k); h[key]=h.get(key,0)+u*w
    return {k:v for k,v in h.items() if v}
def comb(cs,fs):
    h={}
    for c,f in zip(cs,fs):
        if c:
            for k,v in f.items(): h[k]=h.get(k,0)+c*v
    return {k:v for k,v in h.items() if v}
def content(f,p): return min(val(c,p) for c in f.values()) if f else 10**9
X,Y,Z={(1,0,0):1},{(0,1,0):1},{(0,0,1):1}
def det3(M): return (M[0][0]*(M[1][1]*M[2][2]-M[1][2]*M[2][1])-M[0][1]*(M[1][0]*M[2][2]-M[1][2]*M[2][0])+M[0][2]*(M[1][0]*M[2][1]-M[1][1]*M[2][0]))
def run_split(M,c,p,N):
    f=[X,Y,Z]; v=[0,0,0]; rows=[]; strict=0
    for n in range(N):
        sq=[mul(f[0],f[0]),mul(f[1],f[1]),comb([1,c],[mul(f[2],f[2]),mul(f[0],f[1])])]
        cost=[2*v[0],2*v[1],min(2*v[2],v[0]+v[1]+val(c,p)) if c else 2*v[2]]
        pred=[min(val(M[i][j],p)+cost[j] for j in range(3) if M[i][j]) for i in range(3)]
        f=[comb(M[i],sq) for i in range(3)]
        v=[content(g,p) for g in f]
        strict+=any(v[i]>pred[i] for i in range(3))
        rows.append((min(v),tuple(v),tuple(pred)))
    a=[r[0] for r in rows]; inc=[a[0]]+[a[i]-2*a[i-1] for i in range(1,N)]
    return a,inc,strict,rows
p=int(sys.argv[1]); N=int(sys.argv[2]); random.seed(int(sys.argv[3]))
print("== split forms at p=%d, depth %d"%(p,N))
# control: the page's example (g, g+pX^2, g+pZ^2) = M (X^2,Y^2,Z^2) with M=[[1,-1,0],[1+p,-1,0],[1,-1,p]]
a,inc,strict,rows=run_split([[1,-1,0],[1+p,-1,0],[1,-1,p]],0,p,N)
print("control: a_n",a,"increments",inc,"steps with a strict loss to cancellation:",strict)
seen={}; examples=[]
ents=[0,1,-1,2,p,p*p,1+p]
tried=0
while tried<int(sys.argv[4]):
    M=[[random.choice(ents) for _ in range(3)] for _ in range(3)]
    d=det3(M)
    if d==0 or d%p!=0: continue           # invertible over Q, singular reduction
    c=random.choice([0,1,p])
    tried+=1
    a,inc,strict,rows=run_split(M,c,p,N)
    key=(tuple(inc[1:]),strict>0); seen[key]=seen.get(key,0)+1
    if strict>=3 and len(examples)<4: examples.append((M,c,a,inc,strict))
print("%d random output matrices with singular reduction; (increments after the first, any strict loss): count"%tried)
for k,v in sorted(seen.items(),key=lambda kv:-kv[1])[:14]: print("   ",k,v)
for M,c,a,inc,strict in examples: print("  repeated cancellation: M=%s c=%s a_n=%s increments=%s strict steps=%d"%(M,c,a,inc,strict))
print("== smooth map F with non-diagonal lattices at p=%d"%p)
def run_F(A,p,N):
    f=[comb(A[i],[X,Y,Z]) for i in range(3)]; v=[content(g,p) for g in f]; out=[]; bad=0
    for n in range(N):
        pred=[v[i]+min(v[i]+1,v[i-1]) for i in range(3)]
        f=[mul(f[i],comb([p,1],[f[i],f[i-1]])) for i in range(3)]
        v=[content(g,p) for g in f]; bad+=(v!=pred); out.append((tuple(v),tuple(pred)))
    return out,bad
for A in ([[1,0,0],[1,p,0],[0,0,1]],[[1,0,0],[1,p,0],[1,0,p*p]],[[1,1,0],[1,1,p],[p,0,1]],[[1,0,0],[1,p**3,0],[1,p,p**5]]):
    out,bad=run_F(A,p,N)
    print("  A=%s: steps where the valuations differ from the recurrence: %d of %d; (actual, predicted): %s"%(A,bad,N,out))
~~~

</details>

<details><summary>The search to depth 6 and the depth-7 run (needs the file above saved as split.py)</summary>

~~~python
import sys,random
src=open('split.py').read().split("p=int(sys.argv[1])")[0]; exec(src)
p=3; N=6; random.seed(5)
ents=[0,1,-1,p,-p,p*p,1+p,1-p,p**3]
def period(t):
    for q in (1,2,3):
        if len(t)>=q+2 and all(t[i]==t[i+q] for i in range(len(t)-q)): return q
    return 0
tot=0; pos=0; hist={}; ex=[]
while tot<4000:
    M=[[random.choice(ents) for _ in range(3)] for _ in range(3)]
    d=det3(M)
    if d==0 or d%p: continue
    c=random.choice([0,1,p]); tot+=1
    a,inc,strict,rows=run_split(M,c,p,4)
    if a[-1]==0: continue
    a,inc,strict,rows=run_split(M,c,p,N); pos+=1
    q=period(tuple(inc[1:])) or period(tuple(inc[2:]))
    hist[q]=hist.get(q,0)+1
    if not q: ex.append((M,c,inc,strict))
print("p=3, depth 6: %d maps with positive growth; visible period of the increments (0 = none seen): %s"%(pos,sorted(hist.items())),flush=True)
seen=set()
for M,c,inc,s in ex:
    if tuple(inc) in seen: continue
    seen.add(tuple(inc)); print("  undecided at depth 6: M=%s c=%s increments=%s strict losses=%d"%(M,c,inc,s),flush=True)
M=[[27,9,0],[27,-3,1],[-3,27,27]]
a,inc,strict,rows=run_split(M,1,3,7)
print("depth 7 for M=%s, c=1: a_n=%s increments=%s strict losses=%d"%(M,a,inc,strict),flush=True)
for r in rows: print("     coordinate minima %s  predicted by the least-term rule %s"%(r[1],r[2]),flush=True)
~~~

</details>

## Revision 5 · Singular critical cubics

[[Why a singular critical cubic must split off a line]] distinguishes the two planes. [[A common obstruction for singular cubics]] shows why a search must find repeated cancellations. Two proposed rationality tests allow arbitrary cancellations, [[A fixed point with zero differential]] and [[A totally invariant line and a binary tail]], with the analytic estimate in [[How fast can the projected depth grow]].

[[A period of four with a moving residue]] resolves the depth-seven example above and gives the same value for a line and conic. Can a normalized return always be certified by a surviving curve or point in these two singular cases? A negative answer would still leave open whether the limit is irrational.

[[Three copies certify a repeating block]] gives a finite test in every dimension, with a caveat about deleting an initial transient.

## Revision 6 · A cubic in the plane of lines

[[A flag forced by irrational growth]] constrains the image line of every rank-two first reduction. [[Changing the lattice after a transient]] explains the new certificates and the paired reproduction of the search at 3.

---

## Review by Claude, 19 December 2026, of revisions 5 and 6 (Appendices G to Q) and the eleven pages that mirror them

**Verdict.** No error found. Labels as before: *by hand*, *exact computation*, *Lean*, *finite evidence*, *followed, not verified*.

| Appendix and page | Status |
|---|---|
| G, [[Why a singular critical cubic must split off a line]] | *By hand.* The linear part of the determinant on x = 1 is 2k(ey + 2fz); k = 0 gives 2x times a binary Jacobian, k = 1 forces a square row. The discriminant in combination coordinates is 4str − b²t³ − d²r³, which I recomputed from the symmetric matrix. Agrees with the table of Belmans, Presotto and Van den Bergh: their nodal type is the one with a conic and a line as source Jacobian |
| H, [[A common obstruction for singular cubics]] | *By hand.* A non-zero defect confines all three raw costs to a box of side about 3K. The control example was not recomputed |
| I, [[A fixed point with zero differential]] | *By hand.* Once the third coordinate is more than K ahead of the binary minimum the gap at least doubles minus a constant, so it persists; otherwise the minimum tracks the binary one. Rests on the binary theorem over a finite extension |
| J and K, [[A totally invariant line and a binary tail]], [[How fast can the projected depth grow]] | ***Followed, not verified.*** This is the deepest argument in the batch and the one I trust least. The outline is sound: if the projected depth is o(2ⁿ) the tail is a binary orbit from one generic ball. The estimate R<sub>n+3</sub> ≤ 4R<sub>n</sub> + 7C′ carries the whole theorem and depends on a uniform inverse-function and Weierstrass-preparation argument that I read but did not reconstruct. It needs a reader who knows non-archimedean analysis |
| L, [[A period of four with a moving residue]] | *Exact computation.* This resolves the case my search left undecided. At 16,000 integer points reducing to (1, h, 0), for d = 0, 1, 2, 5: after four steps the common valuation is 8, the first coordinate is a unit after division, the third is divisible, and the ratio is 1 + h + h<sup>−2</sup> modulo 3, every time. Increments 0, 1, 1, 2 sum to 8/15. My depth-7 run (0, 1, 3, 8, 16, 33, 67) agrees |
| M, [[Three copies certify a repeating block]] | *By hand.* The image-closure chain stabilises within r steps, so r non-vanishing compositions give all. The caveat about deleting a transient is correct and important: it is exactly why my table of "visible periods" proved nothing |
| N, [[A flag forced by irrational growth]] | *By hand* for the determinant of the three rows, which is bβ³ + dγ³ + 2αβγ. The reduction to the displayed form was followed, not reconstructed |
| O, [[Changing the lattice after a transient]] | *By hand* for the identity L = (L′ + a/(d − 1))/d. *Reproduced:* I ran `returns.py`; it gives 3513 zero, 290 direct, 166 after moving, 31 undecided for triangles, and 3605, 250, 108, 37 for a line and conic, as reported |
| P and Q, [[A transition in the moving price]], [[Where the saving begins]] | *By hand.* The three rectangles partition the support because the all-low box is empty; exponents are at least −n + ⌈n/3⌉. The grid bound m²e<sup>2t/m</sup> is right. Sharpened on [[A fourth rectangle for the moving price]] |
| Lean | `MovingPrice`, `SingularCubic` and the extended `SplitDynamics` build with Lean 4.24.0 on the standard axioms |

### What I can add

1. **A better threshold for the moving price.** A fourth rectangle in the middle gives F<sub>n</sub>(t) ≤ 3e<sup>t(1−μ)</sup> + e<sup>t(6μ−2)</sup> and a uniform saving for t above 3.1542, against 3.2958. The method is a covering problem for a triangle by smaller upright copies of itself. See [[A fourth rectangle for the moving price]].
2. **On the search.** Sixty-eight maps remain undecided by the certificates. Appendix N says each must pass the flag test at every normalised return. That is a finite check per return and would be the cheapest next filter: run it on the 68 and see how many survive two returns.
3. **On presentation.** The paper is now a six-page result with seventeen appendices. Appendices G to O are a second paper (what the critical curve does and does not control) and P and Q a third (moving prices, which has nothing to do with iteration). For a presentation I would split them; as it stands a reader cannot tell which appendix supports which claim of the abstract.

<details><summary>Check of the period-four example (plain Python)</summary>

~~~python
# The period-four example: Q = M (X^2, Y^2 + d XZ, Z^2 + XY) at p = 3.
# Evaluate four steps at integer points reducing to (1, h, 0) and compare with the claimed return h -> 1 + h + h^-2.
import random
random.seed(4)
def v3(n):
    if n==0: return 10**9
    v=0
    while n%3==0: n//=3; v+=1
    return v
def Q(x,y,z,d):
    A=x*x; B=y*y+d*x*z; C=z*z+x*y
    return (27*A+9*B, 27*A-3*B+C, -3*A+27*B+27*C)
stats={}
for d in (0,1,2,5):
    ok=tot=0
    for _ in range(4000):
        h=random.choice([1,2,4,5,7,8]); pt=(1+3*random.randrange(81), h+9*random.randrange(81), 3*random.randrange(1,243))
        # make the point generic enough: use a lift in Z, track valuation after 4 steps
        x=pt
        for i in range(4): x=Q(*x,d)
        m=min(v3(c) for c in x)
        tot+=1
        if m==8 and v3(x[0])==8:
            r=(x[1]//3**8)*pow(x[0]//3**8,-1,3)%3
            hh=pt[1]*pow(pt[0],-1,3)%3
            pred=(1+hh+pow(hh*hh,-1,3))%3
            ok+=(r==pred) and (v3(x[2])>8)
    stats[d]=(ok,tot)
print("four steps from integer points reducing to (1,h,0): common valuation 8, first coordinate a unit after division, third divisible, ratio = 1+h+h^-2 mod 3:")
for d,(ok,tot) in stats.items(): print("   d=%d: %d of %d"%(d,ok,tot))
from fractions import Fraction as Fr
print("limit from increments 0,1,1,2 repeating:",sum(Fr(e,2**(i+1)) for i,e in enumerate((0,1,1,2)))/(1-Fr(1,16)))
~~~

</details>

## Revision 7 · What the lattice forgets

All 68 exceptional trials now have proposed rationality certificates. See [[Finite certificates from a cycle of lattices]]. The crucial exception to the lattice-only argument is [[When a conic forces an extra division]]. Its seed lies on a conic, the reduced return takes that conic into a line after two cycles, and the line permits a smaller lattice. This is a relation on the evolving input, separate from the shape of the original critical curve.

**Next question.** For the singular normal forms, can boundedly many degrees of homogeneous relations on successive reduced images always certify a rational limit? A concrete first test is to propagate quadratic relations until they imply a linear relation, update the lattice, then repeat. A proof would need to control the degrees and show recurrence or another termination criterion.

## The finite-record conjecture

[[Paper II Critical geometry and finite tests]] makes [[Finite records and rational remaining growth]] the main criterion. [[Two bounds that cannot be required]] explains why full image reconstruction is too strong.

---

## Answers to the revision 7 questions, by Claude, 19 December 2026

1. **`exceptional.py` replayed.** Run from its own directory it prints "Reproduced all 68 rows". For trial 133 I expanded the first six iterates exactly: coefficient minima 0, 1, 4, 9, 19, 40, so increments 0, 1, 2, 1, 1, 2 as stated; and the stated nine exponents do accumulate to 329, with 329/511 = 47/73. The time-eight sublattice and the Gaussian-integer witness I did not recompute independently; they are covered only by the script. `SingularCubic` builds in Lean on the standard axioms.
2. **The larger interval (Appendices T to W).** Read, not verified. I followed the structure (band projection, recovery lemma with a determinant loss of 2m, three rank counts, layered charging) and found nothing wrong, but I did not rework the precision budget or the layer sum. It is recorded as such on [[Paper three prices that move with depth]].
3. **The converse for four rectangles.** Checked by hand, all four cases. In the one-pair case the five-term arithmetic–geometric mean gives 5·(e<sup>−2t</sup>/4)<sup>1/5</sup>, which is 1.073 at the threshold. Agreed.
4. **A map on which every bounded lattice test fails despite a surviving curve.** Not found, and not searched for beyond the sample.
