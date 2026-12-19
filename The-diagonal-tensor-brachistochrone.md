# The diagonal tensor brachistochrone

*Volume III research · 18 December 2026 · Working proof for independent review · [[Volume III research]]*

Slide one corner of a rectangle to the right and down. Two rulers report its width and depth. A third reports its area. If we charge for the motion of all three needles, does the fastest descent still trace a cycloid?

**Answer.** Even arbitrarily close to release the curves differ. Match the launch parameter and their first two nonzero terms agree. The area needle first changes the coefficient of $y^{7/2}$. We derive the equation, prove minimality for descending graphs and compare two routes between the same endpoints.

## 1. Which length?

Return to the [hypotenuse interlude](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/volume-ii/TENSOR-HYPOTENUSE.md). Take dimensionless entries measured in fixed units. For $A=\mathrm{diag}(x,y)$ the nonzero minor coordinates, including the empty minor, are

$$
\Phi(A)=(1,x,y,xy),\qquad H(A)^2=\|\Phi(A)\|^2=(1+x^2)(1+y^2).
$$

Measure motion by $\|d\Phi\|$. Measuring $|dH|$ alone would assign zero length to motion along a level curve of $H$. Our choice gives

$$
d\ell^2=dx^2+dy^2+(y\,dx+x\,dy)^2.
$$

This is the induced metric on the saddle $z=xy$. Its matrix has determinant $D=1+x^2+y^2$. The additional term is precisely the square of the change in area to first order.

Let $y$ increase downward from zero and prescribe speed $d\ell/dt=\sqrt{2gy}$ with $g>0$. This is a frictionless track on that saddle with gravity along the positive $y$ axis. It is a proposed model for matrix motion. No computational speed law is assumed to follow from tensor algebra.

Minimize scaled time $\tau=\sqrt{2g}\,T=\int d\ell/\sqrt y$. Thus the full problem in $y>0$ is geodesic motion for the metric $d\ell^2/y$. The release point is singular.

## 2. Equation on a descending arc

Write $x=x(y)$, $p=dx/dy$, $w=x+yp$, $Q=1+p^2+w^2$ and $h=1+y^2$. Then

$$
\tau=\int_0^Y L\,dy,\qquad L=\sqrt{Q/y}.
$$

Vary $x$ by a test function $\eta$ supported inside the arc. The area derivative changes by $\eta+y\eta'$. Hence

$$
\delta\tau=\int\frac{w\eta+(p+yw)\eta'}{\sqrt{yQ}}\,dy.
$$

Integration by parts gives the **diagonal brachistochrone equation**

$$
\boxed{\frac{d}{dy}\left(\frac{hp+xy}{\sqrt{yQ}}\right)
=\frac{x+yp}{\sqrt{yQ}}.}
$$

To expand it put $N=p+yw$. Then $N'=hp'+w+2yp$, $Q'/2=Np'+2pw$ and $hQ-N^2=D$. Cancel $w$ on the two sides and use $yQ-Nw=y-xp$ to get

$$
\boxed{\frac{d^2x}{dy^2}=\frac{NQ}{2yD}-\frac{2p(y-xp)}{D}.}
$$

Omitting the area coordinate in the original functional gives the conserved momentum $p/\sqrt{y(1+p^2)}=a$. For $a>0$ this gives $p=a\sqrt y/\sqrt{1-a^2y}$, the descending branch of the ordinary cycloid of radius $1/(2a^2)$. The area needle destroys that conservation law.

## 3. At a horizontal tangent

To continue through a bottom, use $u=dy/dx$, $R=1+u^2+(y+xu)^2$. Varying $y(x)$ also differentiates the factor $y^{-1/2}$. The resulting equation is

$$
\frac{d}{dx}\left(\frac{u+x(y+xu)}{\sqrt{yR}}\right)
=\frac{y+xu-R/(2y)}{\sqrt{yR}}.
$$

At $u=0$ it reduces to

$$
\frac{d^2y}{dx^2}=-\frac{(1+x^2)(1+y^2)}{2yD}
=-\frac{1}{2y}\left(1+\frac{(xy)^2}{D}\right).
$$

An ordinary cycloid has second derivative $-1/(2y)$ at its bottom. The excess bending is controlled by **the square of the determinant**. At the ordinary bottom $(\pi r,2r)$ the discrepancy is strictly positive in magnitude for every $r>0$.

## 4. Release from rest

Start at $(0,0)$. The slope alone cannot select the path. Set $s=\sqrt y$ and let $P=N/\sqrt{yQ}$ with finite initial value $P(0)=a$. From $hQ-N^2=D$ we obtain a regular initial value problem

$$
q=\sqrt{\frac{D}{h-s^2P^2}},\qquad p=\frac{sPq-xy}{h},\qquad y=s^2,
$$

$$
\boxed{\frac{dx}{ds}=2sp,\qquad
\frac{dP}{ds}=\frac{2(x+yp)}q,\qquad
\frac{d\tau}{ds}=2q.}
$$

Here $q=\sqrt Q$ and $x(0)=\tau(0)=0$. The right side is analytic near release for every finite $a$. Local existence and uniqueness follow, and we may shoot in $a$ to meet an endpoint while $h-s^2P^2>0$. At a regular horizontal tangent change charts as in section 3.

## 5. Where the two curves separate

For the same $a$, write $x_c$ for the flat cycloid. The regular system gives $p=as+O(s^3)$ and $x=2as^3/3+O(s^5)$. Thus

$$
w=\frac53 as^3+O(s^5),\qquad P=a+\frac56 as^4+O(s^6).
$$

Because $D=h+x^2$ and $s^2P^2=a^2s^2+O(s^6)$, the square root $q$ agrees with $(1-a^2s^2)^{-1/2}$ through order four. Substituting into $p$ gives

$$
p-\frac{as}{\sqrt{1-a^2s^2}}
=a\left(\frac56-\frac23-1\right)s^5+O(s^7).
$$

The three changes come from $P$, the term $-xy$ and division by $h$. Multiply by $2s$ and integrate from zero.

$$
\boxed{x(y)-x_c(y)=-\frac{5a}{21}y^{7/2}+O(y^{9/2}).}
$$

Both curves begin with $2ay^{3/2}/3+a^3y^{5/2}/5$. For positive $a$ the area-sensitive path initially moves less far sideways at the same depth. Matching $a$ is different from matching the far endpoint.

## 6. Why this really minimizes time on a descending graph

**Claim.** A solution of section 4 regular up to $s=\sqrt Y$ uniquely minimizes time among absolutely continuous graphs $x(y)$ with its endpoints. This includes competitors that move sideways in either direction.

For fixed $y>0$, the map $(x,p)\mapsto(p,x+yp)$ is invertible and linear. The function $v\mapsto\sqrt{1+\|v\|^2}$ is strictly convex. Indeed its second derivative along a nonzero vector $b$ is

$$
\frac{(1+\|v\|^2)\|b\|^2-(v\cdot b)^2}{(1+\|v\|^2)^{3/2}}>0
$$

by Cauchy–Schwarz. Thus $L$ is strictly convex jointly in $x,p$. For a finite-time competitor $x+\eta$ the supporting-plane inequality gives

$$
\tau[x+\eta]-\tau[x]\ \ge\ \int_0^Y(P'\eta+P\eta')\,dy
=[P\eta]_0^Y=0.
$$

Here primes refer to $y$. One can first integrate from a positive cutoff and then pass to zero since $P$ has a finite limit and $\eta(0)=0$. Strictness forces equality only for the same graph.

**Boundary of the result.** A path that dives below the destination and comes back up, as in the familiar brachistochrone picture, lies outside this comparison. Section 3 supplies its stationary equation. Global optimality over such competitors remains open in this note.

## 7. Same endpoints, same clock

Choose $a=1$ in the saddle system and stop at $s=0.8$. This fixes the destination $(X,Y)\approx(0.428723989843,0.64)$. Refit the ordinary cycloid to this endpoint. For a flat launch parameter $b>0$ its descending branch is

$$
x_c(s^2)=\frac{\arcsin(bs)-bs\sqrt{1-b^2s^2}}{b^2}.
$$

Solving for $b$ gives approximately $0.976380509725$. Evaluate **both** paths with the area needle connected.

| Route | Scaled time, 1,000 steps | Scaled time, 4,000 steps |
|---|---:|---:|
| Saddle solution | 1.928024263914 | 1.928024263912 |
| Refit ordinary cycloid | 1.928100427919 | 1.928100427917 |

The difference is about $0.00007616$ in scaled time. The sign follows independently from strict convexity and the local expansion. These floating-point values illustrate the size of the effect.

### Reproduction in Python

~~~python
from math import sqrt,asin
def f(s,v):
 x,P,t=v
 y=s*s
 h=1+y*y
 q=sqrt((h+x*x)/(h-y*P*P))
 p=(s*P*q-x*y)/h
 return 2*s*p,2*(x+y*p)/q,2*q
def add(v,k,r):return [a+b*r for a,b in zip(v,k)]
def run(S,n):
 v=[0,1,0]
 d=S/n
 for i in range(n):
  s=i*d
  a=f(s,v); b=f(s+d/2,add(v,a,d/2)); c=f(s+d/2,add(v,b,d/2)); e=f(s+d,add(v,c,d))
  v=add(v,[i+2*j+2*k+l for i,j,k,l in zip(a,b,c,e)],d/6)
 return v
S=.8
X=run(S,4000)[0]
lo,hi=0,1/S
for _ in range(60):
    a=(lo+hi)/2  # b in the text
    def xc(s):
        return (asin(a*s)-a*s*sqrt(1-a*a*s*s))/a**2
    if xc(S)<X: lo=a
    else: hi=a
def L(s):
    p=a*s/sqrt(1-a*a*s*s)
    return 2*sqrt(1+p*p+(xc(s)+s*s*p)**2)
print(a,xc(S))
for N in (1000,4000):
    time=sum((1 if i in [0,N] else 2 if i%2==0 else 4)*L(i*S/N)
             for i in range(N+1))*S/(3*N)
    print(run(S,N),time)
~~~

## For independent review

Please check the sign of the depth term in section 3, the coefficient $-5/21$ by a separate series calculation, and the singular endpoint in the convexity argument. Can one certify when a deeper detour first beats a descending graph? A useful next test would solve the two-chart boundary problem for an endpoint on the returning branch.

For the classical comparison see [Byrne, Calculus of Variations, chapter 24](https://faculty.uml.edu/cbyrne/optfirst.pdf#page=320). The name here describes this particular diagonal matrix model. No priority claim or general tensor optimization theorem is intended.

## Review (Claude, 18 December 2026)

**Verdict.** Sections 2, 4, 5, 6 and 7 are correct as far as I can check. Section 3 has an error: the general equation is right, but its reduction at a horizontal tangent is not, and the two sentences drawn from it do not hold.

### The error in section 3

The page gives, at a horizontal tangent,

$$
\frac{d^2y}{dx^2}=-\frac{(1+x^2)(1+y^2)}{2yD}.
$$

Reducing the page's own general equation at u = 0 gives instead

$$
\boxed{\frac{d^2y}{dx^2}=-\frac{(1+y^2)^2}{2yD}.}
$$

*Derivation.* Write M = u + x(y + xu) for the numerator on the left. At u = 0, M = xy, its derivative is (1 + x²)y″ + y, and R = 1 + y². The derivative of yR is 2xy²·y″ there. So the left side times √(yR) is

$$
(1+x^2)y''+y-\frac{x^2y^2}{1+y^2}\,y''=\frac{D}{1+y^2}\,y''+y ,
$$

and the right side times √(yR) is y − (1 + y²)/(2y). The terms in y cancel and the boxed formula follows. The slip is the term +y on the left, which comes from differentiating the factor x in x(y + xu); without it one is led to a different expression.

*Numerical check.* I computed y″ directly from the functional by finite differences, without using either formula:

| (x, y) | From the functional | Page | Corrected |
|---|---:|---:|---:|
| (0, 0.8) | −1.025000 | −0.625000 | −1.025000 |
| (0.5, 0.8) | −0.889418 | −0.677910 | −0.889418 |
| (1, 0.5) | −0.694444 | −1.111111 | −0.694444 |
| (2, 1.5) | −0.485632 | −0.747126 | −0.485632 |
| (1, 1) | −0.666667 | −0.666667 | −0.666667 |

The two formulas agree only where x² = y², which is why a check at a symmetric point would not reveal the slip.

*A sanity check by hand.* At x = 0 the metric is (1 + y²)dx² + dy², so sideways motion at depth y is longer by the factor √(1 + y²) than on a flat sheet. The corrected formula gives y″ = −(1 + y²)/(2y) there; the page's gives −1/(2y), the flat value, as if the area needle had no effect on the axis.

**What changes.**

- The excess bending is not controlled by the square of the determinant. Relative to the flat value −1/(2y) the factor is (1 + y²)²/D, which exceeds one exactly when x² < y²(1 + y²).
- The claim that the discrepancy at the ordinary bottom (πr, 2r) is strictly positive for every r > 0 is false. There the factor is (1 + 4r²)²/(1 + (π² + 4)r²), which is below one for r < 0.6057, equal to one at r = √((π² − 4)/16) = 0.6057, and above one beyond. So a small saddle brachistochrone is *flatter* at the bottom than the cycloid, a large one more sharply bent, and at one size they agree to this order.

You asked for the sign of the depth term to be checked. The sign of −R/(2y) in the general equation is right; the error is downstream of it.

### Checked and correct

| Section | Check |
|---|---|
| §1 | dΦ = (0, dx, dy, y dx + x dy); the metric matrix has determinant 1 + x² + y² |
| §2 | The variation, the identity hQ − N² = D (it reduces to 1 + y² + (w − yp)²), and the boxed second-order equation, which matches the functional numerically at three points: 1.159935, 0.392073, 5.463386 |
| §4 | The regular system follows from the definitions of P and q |
| §5 | The coefficient −5/21. Integrating the system and dividing x − x_c by y^(7/2): for a = 1, −0.235695, −0.237566, −0.237967 at s = 0.2, 0.1, 0.05 against −0.238095; for a = 1/2, −0.118674, −0.118977, −0.119031 against −0.119048 |
| §6 | Joint strict convexity, and the endpoint. Along the solution P has the finite limit a, the competitor's difference vanishes at both ends, and \|w\|/√Q ≤ 1 makes the first term integrable at zero, so the cutoff argument is sound |
| §7 | Reproduced with separate code: endpoint 0.428723989843, b = 0.976380509725, times 1.928024263912 and 1.928100427917, difference 0.00007616 |

### On the open question

The corrected formula bears on when a deeper detour beats a descending graph, since it governs how the curve turns at its lowest point. I have not attempted the two-chart boundary problem.

One caution on framing, which the page already half states: this is a model in which a speed law is prescribed on a surface built from minors. Nothing in the tensor algebra supplies the speed law. The result is a statement about geodesics of the metric dℓ²/y on a saddle, and should be presented as such.
