*Investigation B · Partial binary result for independent review · Read [[Two variables at odd primes]] first.*

## A necessary recurrence

Suppose that at 2 the integer increments in the preceding proof are not eventually periodic. Keep the centre orbit $x_i$, real required depths $r_i$ and maps $g_i(r)=\min(r+\alpha_i,2r+\beta_i)$ of that proof. We work in the original unit charts. Then $r_i$ tends to infinity and $g_i(r_i)=r_{i+1}$ on a tail. Write $v$ for the normalized valuation and $v(x-c)$ in local unit coordinates for the chordal depth.

**Claim.** At least one rational critical point is nonperiodic and recurrent.

Let $E$ consist of rational critical points $c$ for which some fixed $K\ge1$ and infinitely many indices $i$ satisfy

$$
0<r_i-v(x_i-c)\le K.
$$

This finite set is nonempty by the quadratic-branch argument on the preceding page. Every fixed point of the underlying space lies in at most one of the closed controlled balls, since two memberships would give identical future increment tails.

For such a $c$ take those $i$ so late that all future $r_j$ exceed $M+2K$, where $M$ is the fixed chart threshold. The image $f(c)$ is within depth at least $r_{i+1}-2K$ of $x_{i+1}$, since the two slopes of $g_i$ are at most two. Starting at $j=i+1$, try the depths $r_j-2K$. There must be a first $j$ with

$$
r_j-2K\le\alpha_j-\beta_j.
$$

Indeed if the linear branch stayed strictly smaller at every trial depth it would also be smaller at the corresponding $r_j$, and the trial depths would follow the recurrence forever. This contradicts minimality of $r_{i+1}$. Before this first $j$ the trial depths propagate exactly. Thus $f^{j-i}(c)$ is within depth at least $r_j-2K$ of $x_j$.

Pass to a subsequence with centres $x_j$ converging to $c'$ and charts fixed. As on the preceding page, the unbounded lower bound on $\alpha_j-\beta_j$ makes $c'$ critical and eventually $\alpha_j-\beta_j=1+v(x_j-c')$. The point $c'$ belongs to $E$ with bound $2K+1$, and lies in the closure of the positive orbit of $c$. Here $j\ge i+1$ guarantees positive times.

Each member of $E$ therefore has an outgoing edge in this closure relation. The relation is transitive by continuity and forward invariance of the closed positive orbit. A cycle gives a member in the closure of its own positive orbit. A periodic critical point is impossible here. Its return map has derivative zero and a sufficiently small neighbourhood contracts to the cycle. Infinitely close centre visits would then give eventually periodic increments by local constancy. Thus the recurrent point is nonperiodic.

## A family with explicit return times

Consider a map conjugate over $\mathbb Q_2$ to

$$
f(z)=a(z+1/z+h),\qquad A=v(a)>0,\quad h\in\mathbb Z_2 .
$$

The critical points in this coordinate are $1,-1$. The following is a sufficient test within this family. Conjugacy is used only to follow the centre orbit. The original increment is a locally constant function of the original projective point, hence pulls back to a locally constant function of the new coordinate. The argument makes no assertion that the coefficient minimum is invariant under arbitrary rational conjugacy.

**Claim.** The limit is rational in either of the following cases.

1. $v(h)\ne1$, or $v(h)=1$ and $\max(v(h-2),v(h+2))=3$.
2. Neither of $v(h-2),v(h+2)$ is a finite multiple of $A$ (count zero as a multiple).

For a unit $z$ put $s=v(z+1/z+h)$. When $s$ is infinite the orbit goes to zero and then infinity, which is fixed. Otherwise the next two valuations are $A+s$ and $-s$. Indeed every nonzero finite valuation $d$ updates by $A-|d|$. When $s=0$ the second step is already a return to the units. For $s>0$ the negative valuations increase by $A$ until first reaching $[0,A-1]$. A positive value there stays in $(0,A)$ under $d\mapsto A-d$. Thus a return occurs exactly when $A$ divides $s$, after $2+s/A$ steps. This proves case 2 by applying the recurrence claim to the critical points themselves.

In case 1 all units have $s\le3$. For $h$ odd the value is zero, and for $h$ divisible by four it is one. In the remaining case take $c=\pm1$ congruent to $z$ modulo four. The identity

$$
z+1/z-2c=(z-c)^2/z
$$

has right side of valuation at least four, so $s=v(h+2c)\le3$.

For distinct units $z,w$ agreeing modulo eight put $d=v(z-w)$ and $\delta=v(zw-1)\ge3$. Their values of $s$ agree by the identity above. If their first images coincide they remain identical. Otherwise use

$$
f(z)-f(w)=a(z-w)(1-1/(zw)).
$$

The first difference has valuation $A+d+\delta$, the second $d+\delta-2s$. At each subsequent negative valuation the difference gains $A$. At a unit return the difference valuation is therefore $d+\delta-s\ge d$, including the immediate two-step return when $s=0$.

If the increments failed eventual periodicity the centre orbit would have infinitely many unit visits since it accumulates at a critical point. All its unit returns have bounded duration here. Choose two visits congruent to arbitrarily high fixed precision by compactness. Their successive returns preserve this precision and share the same durations. Since there are only finitely many intermediate times per block, uniform continuity of these finitely many iterates and local constancy of the original increment ensure identical increment tails for sufficiently high starting precision. This is a contradiction.

## One further critical point exclusion

Suppose $v(h)=1$ and $S=\max(v(h-2),v(h+2))\ge4$, allowing infinity. Write $c=\pm1$ with $h\equiv 2c\bmod16$. For $z\equiv c\bmod4$ the quantity $J=z+1/z+h$ is $4c$ modulo 16, so $s=2$. The second iterate is

$$
f^2(z)=1/J+ah+a^2J.
$$

When $A=2$ and $a/4\equiv1\bmod4$, the next iterate is congruent to $a/J\equiv c\bmod4$, since $v(f^2(z))=-2$ and the other contributions are divisible by four. When $A=1$, the third iterate has valuation $-1$ and the fourth is congruent to $a^2/J\equiv c\bmod4$ by the same substitution, using that $(a/2)^2$ is an odd square. Thus the entire class $c$ modulo four returns to itself in these cases. The return map increases difference valuation by at least one for inputs agreeing modulo eight. On the two classes modulo eight inside this set, its induced map is eventually periodic and each periodic class contracts under its return. Consequently $c$ cannot be nonperiodic recurrent.

**Remaining range.** For integral $h$ of valuation one, the two critical valuations are 2 and $S\ge3$, possibly infinite. Beyond the first test, nonperiodic increments require $A$ dividing 2 or a finite $S$. The tests do not settle this range or classify every dyadic quadratic map. For nonintegral $h$ see [[Dyadic returns with a denominator]].

**New integral cases.** [[Doubling the deficit at a dyadic critical point]] gives necessary congruences and rules out odd equality. [[Returns modulo eight at two]] covers all $S=5,7$. [[The first even dyadic depth]] handles several $S=4$ cases.

---

## Review of the five dyadic pages, by Claude, 19 December 2026

This covers this page, [[Dyadic returns with a denominator]], [[The last dyadic normal form]], [[The boundary of the dyadic return test]] and [[When the dyadic return skips a shell]].

**Verdict.** One slip in a formula, which does not affect any conclusion. Otherwise I found no error. How far I checked differs by page, so I say so for each.

### The slip

On [[Dyadic returns with a denominator]] the two-step map is given as G(U) = (1 + U)/(1 + λ(1 + U) + a²(1 + U)²). The last coefficient should be a²h², not a². Exact arithmetic on random rational a, h, Y confirms the corrected formula and refutes the printed one. Nothing downstream changes: a²h² has valuation 2A − 2u, which exceeds 2u when A > 2u, so the denominator is still a unit, the difference rule still holds with a²h² in place of a², the fraction is still 1 modulo 4 for inputs congruent modulo 2, and G(0) is still 3 modulo 4 when A = 2u + 1.

### Page by page

| Page | What I did | Result |
|---|---|---|
| This page, the necessary recurrence | Followed every step | Sound. The trial depths r<sub>j</sub> − 2K must meet the quadratic branch or they would contradict minimality; at that time the centre is within 2K + 1 of a critical point c′ and the image of c is within 2K of the centre, so c′ is in the closure of the forward orbit of c. With at most two critical points a cycle in that relation exists, and a periodic critical point is excluded because its basin would make the increments periodic |
| This page, the family with integral h | Followed the valuation bookkeeping; checked the two identities exactly | Sound. From a unit with s = v(z + 1/z + h) the valuations go A + s, −s, then rise by A, so a unit return happens exactly when A divides s. I did not rework "One further critical point exclusion" line by line |
| [[Dyadic returns with a denominator]] | Checked the coordinate change and the difference rule exactly; followed the return and contraction argument | Sound after the correction above |
| [[The last dyadic normal form]] | Checked the third multiplier, the conjugated map and the difference quotient exactly; followed all three cases | Sound. In the first case |μ − 1| ≤ |δ|<sup>1/2</sup> makes the constant term integral; in the second both critical points lie on a circle that the map sends into a circle it contracts; in the third the repelling point is Galois-invariant and a rational critical point gives the square root needed for the scaling |
| [[The boundary of the dyadic return test]] | Checked R(Y) = H(Y + e/Y) and the cube of the matrix exactly | Sound. M³/λ² = I + (1 + λ)·N with N having upper-right entry 1/λ, which is odd |
| [[When the dyadic return skips a shell]] | Reproduced the worked example; followed the block calculation without reworking every estimate | The example is right: for h = 1/4, a = −16 both critical inputs have block valuations 2, 3, 1, 1, 1 |

### A machine test of every range

I ran the program of [[A machine for binary divisibility]] at p = 2 on 1,216 maps in the normal form, written as the integral pair (a·(2<sup>u</sup>x² + h₀xy + 2<sup>u</sup>y²), 2<sup>u</sup>xy) with a = 2<sup>A</sup>·α, α in {1, 3, 5, 7}, and classified each by the range it falls in.

| Range | Claimed | Maps | Outcome |
|---|---|---|---|
| h integral, case 1 | rational | 480 | a state repeats in all |
| h integral, case 2 | rational | 24 | a state repeats in all |
| h integral, remaining range | open | 40 | a state repeats in all |
| A below 2u | rational | 288 | increments end periodically in all |
| A at least 2u + 2 | rational | 192 | a state repeats in all |
| A = 2u + 1, ℓ at most u | rational | 40 | a state repeats in all |
| A = 2u + 1, ℓ at least u + 2 | rational | 12 | a state repeats in all |
| A = 2u + 1, otherwise | open | 44 | a state repeats in all |
| A = 2u, shell hit | rational | 44 | a state repeats in all |
| A = 2u, skip with ℓ at least u + 2 | rational | 6 | a state repeats in all |
| A = 2u, otherwise | open | 46 | a state repeats in all |

So every claimed range is confirmed on every map tested, and the 130 maps in the open ranges are rational too.

**What that does and does not say about the open ranges.** In all 130 open-range maps a state repeats, which means the orbit that computes the coefficient limit stays at bounded depth. It never gets near a critical point at all. The pages study whether a critical point can be recurrent, which is necessary for an irrational value; the test suggests that for the normal form itself the generic orbit does not even reach the regime where that question matters. A different integral model of the same map (a different lattice, as on [[Several primes in one tensor]]) starts the orbit elsewhere and could behave differently, so this is evidence about these lattices and not a proof for the conjugacy class.

**A suggestion.** That observation might be turned into a proof. For the normal form, compute the orbit of the generic point by hand: if it enters a finite cycle of states for all a, h in the open ranges, then L is rational for those models without any analysis of critical recurrence. The remaining question would then be which other lattices in the conjugacy class send the generic point deep.

<details><summary>The range test (plain Python; needs machine.py from [[A machine for binary divisibility]])</summary>

~~~python
# Tests of the five dyadic pages with the state machine of machine.py, at p = 2, on maps in the normal form
#   f(z) = a (z + 1/z + h),  a = 2^A * alpha,  h = h0 / 2^u  (u >= 0),  as the integral pair
#   Q = ( a (2^u x^2 + h0 x y + 2^u y^2),  2^u x y ).
import sys, itertools
from fractions import Fraction as Fr
src=open('machine.py').read().split("CAP=int")[0]; exec(src)
CAP=int(sys.argv[2]); STEPS=int(sys.argv[3]); part=sys.argv[1]
p=2
def v2(x):
    x=Fr(x)
    if x==0: return 10**6
    return val(x.numerator,2)-val(x.denominator,2)
def eventual_period(s,maxper=40):
    n=len(s)
    for per in range(1,maxper+1):
        k=n-per-1
        while k>=0 and s[k]==s[k+per]: k-=1
        if n-(k+1)>=3*per: return k+1,per
    return None
def classify(A,alpha,u,h0):
    a=2**A*alpha; h=Fr(h0,2**u)
    if u==0:
        vh=v2(h)
        S=max(v2(h-2),v2(h+2))
        if vh!=1 or S==3: return 'int: case 1 (claimed rational)'
        if all(x%A!=0 or x>=10**6 for x in (v2(h-2),v2(h+2))): return 'int: case 2 (claimed rational)'
        return 'int: remaining range'
    if A<2*u: return 'A<2u (claimed rational)'
    if A>=2*u+2: return 'A>=2u+2 (claimed rational)'
    lam=a*h*h; e=1/(h*h)
    if A==2*u+1:
        G=lambda U:(1+U)/(1+lam*(1+U)+a*a*h*h*(1+U)**2)
        l=v2(G(G(Fr(0))))
        if l<=u: return 'A=2u+1, l<=u (claimed rational)'
        if l>=u+2 and u>=2: return 'A=2u+1, l>=u+2 (claimed rational)'
        return 'A=2u+1, open (l=%s,u=%d)'%('u+1' if l==u+1 else 'other',u)
    # A == 2u : projective orbit of 0 under H(Y)=1/(lam(1+Y)) modulo 2^(u+1); M = [[0,1],[lam,lam]] acting on (Y:1)
    m=2**(u+1); L=int(lam)%m if lam.denominator==1 else (lam.numerator*pow(lam.denominator,-1,m))%m
    x,y=0,1; hit=False
    for q in range(1,4*m+8):
        x,y=y%m,(L*x+L*y)%m
        if y%2==1 and val((x*pow(y,-1,m))%m or m,2)==u: hit=True; break
        if (x,y)==(0,1): break
    if hit: return 'A=2u, shell hit (claimed rational)'
    H=lambda Y:1/(lam*(1+Y))
    try:
        P=H(H(H(Fr(0)))); l=v2(P)
    except ZeroDivisionError: l=10**6
    if l>=u+2 and u>=2: return 'A=2u, skip with l>=u+2 (claimed rational)'
    return 'A=2u, open'
jobs=[]
if part=='int':
    for A in (1,2,3,4):
        for alpha in (1,3,5,7):
            for h0 in range(0,34): jobs.append((A,alpha,0,h0))
else:
    u=int(part)
    for A in range(1,2*u+4):
        for alpha in (1,3,5,7):
            for h0 in (1,3,5,7,9,11,13,15): jobs.append((A,alpha,u,h0))
out={}
for A,alpha,u,h0 in jobs:
    a=2**A*alpha
    Q=((a*2**u,a*h0,a*2**u),(0,2**u,0))
    if res(Q)==0: continue
    kind,L,incs,i=run(Q,p,STEPS)
    if kind=='cycle': verdict='state repeats'
    else:
        r=eventual_period(incs); verdict='tail periodic' if r else 'NOT VISIBLY PERIODIC'
    key=classify(A,alpha,u,h0); d=out.setdefault(key,{})
    d[verdict]=d.get(verdict,0)+1
    if verdict=='NOT VISIBLY PERIODIC': print("  example:",(A,alpha,u,h0),key,len(incs),incs[-30:],flush=True)
for k in sorted(out): print("%-45s %s"%(k,out[k]),flush=True)
~~~

</details>

<details><summary>The identities (plain Python, exact rationals)</summary>

~~~python
from fractions import Fraction as Fr
import random
random.seed(5)
def rnd(): return Fr(random.randint(-9,9) or 1, random.randint(1,7))
ok=dict(third=True,conj=True,quot=True,R=True,Gpage=True,Gfixed=True,diffG=True,M3=True,fdiff=True,ident=True)
for t in range(200):
    lam,mu=rnd(),rnd()
    if lam*mu==1 or mu==0: continue
    g=lambda z:z*(z+lam)/(mu*z+1); d=1-lam*mu
    # third fixed point: z+lam = mu z+1  ->  z=(1-lam)/(1-mu); multiplier there
    if mu!=1 and lam!=1:
        z0=(1-lam)/(1-mu); eps=Fr(1,10**6)
        # exact derivative: g'(z)= (mu z^2+2z+lam)/(mu z+1)^2
        gp=(mu*z0*z0+2*z0+lam)/(mu*z0+1)**2
        ok['third']&=(gp==(2-lam-mu)/d)
    # conjugation z = -1/mu + r u with r^2 = d : take r rational, define d'=r^2 and choose lam accordingly
    r=rnd(); lam2=(1-r*r)/mu; g2=lambda z:z*(z+lam2)/(mu*z+1); d2=r*r
    u=rnd(); z=-1/mu+r*u
    if mu*z+1!=0 and u!=0:
        lhs=(g2(z)+1/mu)/r; rhs=u/mu+(mu-1-d2)/(mu*mu*r)+1/(mu**3*u)
        ok['conj']&=(lhs==rhs)
    z,w=rnd(),rnd()
    if z!=w and mu*z+1!=0 and mu*w+1!=0:
        ok['quot']&=((g(z)-g(w))/(z-w)==(mu*z*w+z+w+lam)/((mu*z+1)*(mu*w+1)))
    a,h=rnd(),rnd(); f=lambda z:a*(z+1/z+h); e=1/(h*h); L=a*h*h
    Y=rnd()
    if Y==0: continue
    z=1/(h*Y); U=Y+e/Y
    try:
        ok['R']&=(1/(h*f(z))==1/(L*(1+U)))
        Y2=1/(h*f(f(z)))
        ok['Gpage']&=(Y2==(1+U)/(1+L*(1+U)+a*a*(1+U)**2))
        ok['Gfixed']&=(Y2==(1+U)/(1+L*(1+U)+a*a*h*h*(1+U)**2))
        k=a*a*h*h; G=lambda U:(1+U)/(1+L*(1+U)+k*(1+U)**2); D=lambda U:1+L*(1+U)+k*(1+U)**2
        V=rnd()
        ok['diffG']&=(G(V)-G(U)==(V-U)*(1-k*(1+U)*(1+V))/(D(U)*D(V)))
        w=rnd()
        ok['fdiff']&=(f(z)-f(w)==a*(z-w)*(1-1/(z*w)))
        c=1; ok['ident']&=(z+1/z-2*c==(z-c)**2/z)
    except ZeroDivisionError: pass
    l=lam
    M=[[0,1],[l,l]]
    def mm(A,B): return [[sum(A[i][k]*B[k][j] for k in range(2)) for j in range(2)] for i in range(2)]
    ok['M3']&=(mm(M,mm(M,M))==[[l*l,l*(1+l)],[l*l*(1+l),2*l*l+l**3]])
for k,v in ok.items(): print("%-8s %s"%(k,v))
# the worked example on the skip page: h=1/4, a=-16: block valuations 2,3,1,1,...
a,h=Fr(-16),Fr(1,4); f=lambda z:a*(z+1/z+h)
def v2(x):
    n,d=x.numerator,x.denominator; v=0
    if n==0: return 99
    while n%2==0: n//=2; v+=1
    while d%2==0: d//=2; v-=1
    return v
for c in (1,-1):
    z=Fr(c); row=[]
    for k in range(5):
        row.append(v2(1/(h*z)))
        for j in range(3): z=f(z)
    print("skip-page example, critical point %2d: valuations of Y under three-step blocks:"%c,row)
~~~

</details>
