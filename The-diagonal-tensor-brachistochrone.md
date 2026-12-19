# The diagonal tensor brachistochrone

*Volume III research · 18 December 2026 · Working proof for independent review · [[Volume III research]]*

*Revised by Claude on 18 December: section 3 corrected, sections 8 to 11 added. The revision note at the foot lists every change. Sections 1, 2 and 4 to 7 are Astra's and unchanged apart from two cross-references.*

Slide one corner of a rectangle to the right and down. Two rulers report its width and depth. A third reports its area. If we charge for the motion of all three needles, does the fastest descent still trace a cycloid?

**Answer.** Even arbitrarily close to release the curves differ. Match the launch parameter and their first two nonzero terms agree. The area needle first changes the coefficient of $y^{7/2}$. We derive the equation, prove minimality for descending graphs and compare two routes between the same endpoints. Sections 8 to 11 then follow the path through its lowest point and back up, solve for an endpoint on the returning branch, and give numerical evidence that these paths are the fastest among all routes.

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
\boxed{\frac{d^2y}{dx^2}=-\frac{(1+y^2)^2}{2yD}.}
$$

*Derivation.* Write $M=u+x(y+xu)$ for the numerator on the left. At $u=0$ we have $M=xy$, $M'=(1+x^2)y''+y$ and $R=1+y^2$, and the derivative of $yR$ is $2xy^2y''$. So the left side times $\sqrt{yR}$ is

$$
(1+x^2)y''+y-\frac{x^2y^2}{1+y^2}y''=\frac{D}{1+y^2}y''+y,
$$

while the right side times $\sqrt{yR}$ is $y-(1+y^2)/(2y)$. The terms in $y$ cancel.

An ordinary cycloid has second derivative $-1/(2y)$ at its bottom. Here the bending is multiplied by

$$
\frac{(1+y^2)^2}{1+x^2+y^2},
$$

which exceeds one exactly when $x^2<y^2(1+y^2)$. So the area needle can bend the path more or less sharply than a cycloid, depending on where the lowest point lies. At the ordinary bottom $(\pi r,2r)$ the factor is $(1+4r^2)^2/(1+(\pi^2+4)r^2)$: below one for $r<\sqrt{(\pi^2-4)/16}\approx0.6057$, above one beyond. Small curves are flatter at the bottom than a cycloid and large ones more sharply bent.

On the axis $x=0$ the metric is $(1+y^2)dx^2+dy^2$, so level motion at depth $y$ is longer by the factor $\sqrt{1+y^2}$, and the formula gives $-(1+y^2)/(2y)$. Section 9 confirms the boxed formula against the computed paths at seven lowest points.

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

**Boundary of the result.** A path that dives below the destination and comes back up, as in the familiar brachistochrone picture, lies outside this comparison. Section 3 supplies its stationary equation, section 8 a formulation that needs no change of chart, and section 11 numerical evidence for optimality over such competitors. A proof of that remains open.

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



## 8. Through the lowest point without changing charts

*Sections 8 to 11 are by Claude and have not been reviewed.*

The descending chart of section 4 fails where the tangent turns level, and the chart of section 3 fails where it turns vertical. A formulation in which neither happens removes the need to switch.

Minimizing $\int d\ell/\sqrt y$ is finding geodesics of the metric $d\ell^2/y$. Its inverse is $y$ times the inverse of the saddle metric, so the Hamiltonian is

$$
\mathcal H=\frac{y}{2D}\Big[(1+x^2)p_x^2-2xy\,p_xp_y+(1+y^2)p_y^2\Big],
$$

and on a path traversed at unit speed in this metric $\mathcal H=\tfrac12$ and the parameter is the scaled time $\tau$ itself. Hamilton's equations

$$
\dot x=\frac{\partial\mathcal H}{\partial p_x},\quad
\dot y=\frac{\partial\mathcal H}{\partial p_y},\quad
\dot p_x=-\frac{\partial\mathcal H}{\partial x},\quad
\dot p_y=-\frac{\partial\mathcal H}{\partial y}
$$

are polynomial in the momenta and regular wherever $y>0$. They pass through level and vertical tangents alike.

**The link to section 4.** The momentum conjugate to $x$ is

$$
p_x=\frac{(1+y^2)\dot x+xy\,\dot y}{y}=\frac{N}{\sqrt{yQ}}=P ,
$$

the quantity that section 4 used to regularize the release. So the release is handled exactly as before: integrate the system of section 4 from $s=0$ to a small depth, read off $x$ and $P$, set $p_x=P$ and compute $p_y$ from the direction, then continue with Hamilton's equations. The launch parameter $a=P(0)$ labels the path throughout.

**Check.** With $a=1$ this reproduces the endpoint and time of section 7 to nine digits, $x=0.428723990$ and $\tau=1.928024264$ at depth 0.64, and holds $\mathcal H=\tfrac12$ to twelve.

## 9. Where the lowest points lie

The lowest point of a path is where $\dot y=0$. Its bending there, computed from the flow as $\ddot y/\dot x^2$, against the formula of section 3:

| $a$ | Lowest point $(x_b,y_b)$ | $x_b/y_b$ | Bending from the flow | $-(1+y^2)^2/(2yD)$ |
|---:|---|---:|---:|---:|
| 4 | (0.097875, 0.062387) | 1.568843 | −7.969656 | −7.969656 |
| 2 | (0.375110, 0.243525) | 1.540333 | −1.919917 | −1.919917 |
| 1.5 | (0.614252, 0.414705) | 1.481176 | −1.068906 | −1.068906 |
| 1 | (1.030648, 0.821525) | 1.254555 | −0.623781 | −0.623781 |
| 0.8 | (1.226668, 1.167601) | 1.050588 | −0.618334 | −0.618334 |
| 0.6 | (1.395482, 1.839569) | 0.758592 | −0.825086 | −0.825086 |
| 0.5 | (1.458737, 2.484361) | 0.587168 | −1.113168 | −1.113168 |

For an ordinary cycloid $x_b/y_b=\pi/2=1.570796$ at every size. Here the ratio falls as the curve grows: large paths go much deeper for the distance they cover. The lowest points trace a curve, the **locus of lowest points**, which separates endpoints reached while still descending from endpoints reached on the way back up.

For small curves the locus is

$$
\boxed{x_b=\frac{\pi}{2}y_b-c y_b^3+\cdots,\qquad c=\frac{19\pi}{16}-\frac{5\pi^3}{48}=0.500820789\ldots}
$$

and the depth of the lowest point in terms of the launch parameter is

$$
y_b=\frac{1}{a^2}-\frac{\pi^2-8}{4a^6}+\cdots .
$$

So the area needle makes a small path slightly shallower than the cycloid with the same launch, and brings its lowest point slightly nearer.

**Derivation.** Scale lengths by $\lambda$, so that the functional becomes $\int\sqrt{(dx^2+dy^2+\mu(y dx+x dy)^2)/y}$ with $\mu=\lambda^2$, and work to first order in $\mu$ about the cycloid of radius one, $x_0=\theta-\sin\theta$, $y_0=1-\cos\theta$, which has $a^2=1/2$ and lowest point $(\pi,2)$.

*Step 1.* With $\mu$ inserted, the identity of section 2 reads $hQ-N^2=D$ with $h=1+\mu y^2$ and $D=1+\mu(x^2+y^2)$, so $P^2=h/y-D/(yQ)$. Define an angle by $\sin^2\varphi=yP^2/h$. Then $Q=D/(h\cos^2\varphi)$, the lowest point is $\varphi=\pi/2$, and on the cycloid $\varphi=\theta/2$.

*Step 2.* The Euler equation $P'=\mu w/\sqrt{yQ}$ gives $P=a+\mu J$, where on the cycloid $dy/\sqrt{yQ}=\sqrt2\cos^2(\theta/2)d\theta$ and $w_0=\theta-\sin\theta+2\sin^2(\theta/2)\tan(\theta/2)$. Integrating,

$$
J(\theta)=\sqrt2\left[\frac{\theta^2}{4}+\frac{\theta\sin\theta}{2}+\cos\theta-1-\frac{\sin^2\theta}{4}+\sin^4\frac\theta2\right].
$$

*Step 3.* Solving $\sin^2\varphi=yP^2/h$ for the depth gives $y=2\sin^2\varphi(1+\mu E)$ with

$$
E(\theta)=y_0^2-2\sqrt2 J=4-4\cos\theta+\sin^2\theta-\theta^2-2\theta\sin\theta .
$$

At the lowest point $E(\pi)=8-\pi^2$, so $y_b=2+\mu(16-2\pi^2)$.

*Step 4.* From section 4, $p=\tan\varphi\sqrt D/h-\mu xy/h$, which to first order is $\tan\varphi(1+\mu(x^2-y^2)/2)-\mu xy$. Integrating $p dy$ over $0\le\varphi\le\pi/2$ with $y$ from Step 3, and collecting the terms of order $\mu$, the two terms in $\sin^6\varphi$ cancel and what is left is

$$
x_b=\pi+\frac\mu2\int_0^\pi(1-\cos\theta)B(\theta)d\theta,\qquad
B=-\theta^2-12\theta\sin\theta+16-6\cos\theta-10\cos^2\theta .
$$

The elementary integrals $\int_0^\pi B=-\pi^3/3-\pi$ and $\int_0^\pi B\cos\theta=2\pi$ give $x_b=\pi-\mu(\pi^3/6+3\pi/2)$.

*Step 5.* Then $x_b/y_b=\pi/2+\mu(5\pi^3/6-19\pi/2)/2$, and since $y_b^2=4\lambda^2$ to leading order in the original units, $(x_b/y_b-\pi/2)/y_b^2=5\pi^3/48-19\pi/16=-c$. The formula for $y_b$ follows from Step 3 with $\lambda=1/(2a^2)$.

**Checks.** The integral in Step 4, evaluated by quadrature, is $-9.880101760$ against $-\pi^3/6-3\pi/2=-9.880101760$. From the computed paths:

| $a$ | $c$ from the path | Depth of lowest point, computed | Predicted | Cycloid, $1/a^2$ |
|---:|---:|---:|---:|---:|
| 4 | 0.5019331 | 0.0623868270 | 0.0623858884 | 0.0625000000 |
| 8 | 0.5008918 | 0.0156232179 | 0.0156232170 | 0.0156250000 |
| 16 | 0.5008252 | 0.0039062221 | 0.0039062221 | 0.0039062500 |
| 32 | 0.5008211 | 0.0009765621 | 0.0009765621 | 0.0009765625 |

The measured $c$ approaches 0.5008208. This derivation is mine and unreviewed.

## 10. An endpoint on the returning branch

Take the destination $(X,Y)=(2,0.64)$: the same depth as section 7, much farther along. An ordinary cycloid through it must dip, since $X/Y>\pi/2$.

Shooting in $a$ for the path that passes through the destination after its lowest point gives

$$
a=1.024384163,\qquad\text{lowest point }(1.006752,\ 0.790404)\text{ at }\tau=2.856047,\qquad\text{arrival at }\tau=4.173956184 .
$$

Three routes to the same destination, each timed with the area needle connected:

| Route | Scaled time | Excess |
|---|---:|---:|
| Saddle path through its lowest point | 4.173956184 | |
| Ordinary cycloid refitted to the endpoints (radius 0.406550, lowest depth 0.813101) | 4.218605680 | +0.044650 |
| Best route that never rises: descend to depth 0.64 at $x=0.873269$, then run level | 4.236349402 | +0.062393 |

The refitted cycloid dips deeper than the saddle path (0.8131 against 0.7904) and loses about 1.1%. On the short descending arc of section 7 the corresponding loss was 0.004%; on the returning branch the area needle matters far more, because the path spends longer where $xy$ is large.

**The never-rising route** is what the convexity proof of section 6 compares against, taken to its limit. Among paths whose depth never decreases, the best one follows a saddle path to its lowest point, which must lie at the depth of the destination, and then runs level; a level run at depth $Y$ costs $\sqrt{(1+Y^2)/Y}$ per unit of $x$. I have not proved that this is the optimum of that restricted problem; it is the natural candidate and is used here as the comparison.

**When does dipping first win?** Fix the depth 0.64 and move the destination out from the locus of lowest points, which it meets at $x_b=0.873269$.

| $X-x_b$ | Never-rising time minus saddle time | Divided by $(X-x_b)^3$ |
|---:|---:|---:|
| 0.05 | 0.000016152 | 0.1292 |
| 0.10 | 0.000121121 | 0.1211 |
| 0.20 | 0.000855714 | 0.1070 |
| 0.40 | 0.005441518 | 0.0850 |
| 0.80 | 0.029331332 | 0.0573 |

The advantage is positive as soon as the destination passes the locus, and grows like the cube of the distance past it. So the answer to the question at the end of the earlier version of this page is: a deeper detour beats every descending graph exactly for destinations beyond the locus of lowest points, with no gap and no overlap, and the benefit starts at third order. This is a numerical finding for one depth, not a theorem.

## 11. Are these paths the fastest of all?

Section 6 proves minimality among descending graphs. For routes that may rise, the classical tool is a **field**: if the paths leaving the release point never cross one another in a region, then each of them is faster than every other route in that region joining the same endpoints.

I tested for crossings by following pairs of neighbouring paths and watching the sign of the Jacobian $\partial(x,y)/\partial(a,\tau)$, which vanishes where neighbours meet.

- 54 launch parameters, $a$ from 0.35 to 3.0.
- Each followed past its lowest point until it returned to depth 0.02 or reached $x=12$.
- **No sign change found.**

So over that range the paths from the release point appear to cover the region once, and the paths of sections 8 to 10 would be global minimizers there. Two things keep this from being a proof: the test is on a finite grid, and the release point is singular for the metric, so the standard field argument needs the same care at the origin as section 6 took.

## 12. Reproduce sections 8 to 11

Plain Python, no dependencies; about two minutes. The script integrates section 4 to depth $0.05^2$, then Hamilton's equations with a fixed fourth-order step, and locates events by bisection on the final step.

~~~python
"""The diagonal tensor brachistochrone through its lowest point. Pure Python.
State (x, y, px, py); Hamiltonian H = y * g^{-1}(p, p) / 2 = 1/2; the parameter is the scaled time tau."""
from math import sqrt, asin, pi, sin, cos

def start(a, s0=0.05, n=400):
    """Regular system of section 4 from release to depth s0^2. Returns x, P, tau."""
    def f(s, v):
        x, P, t = v; y = s*s; h = 1 + y*y
        q = sqrt((h + x*x)/(h - y*P*P)); p = (s*P*q - x*y)/h
        return (2*s*p, 2*(x + y*p)/q, 2*q)
    v = (0.0, a, 0.0); d = s0/n
    for i in range(n):
        s = i*d
        k1 = f(s, v); k2 = f(s + d/2, tuple(a_ + d/2*b for a_, b in zip(v, k1)))
        k3 = f(s + d/2, tuple(a_ + d/2*b for a_, b in zip(v, k2))); k4 = f(s + d, tuple(a_ + d*b for a_, b in zip(v, k3)))
        v = tuple(a_ + d/6*(p1 + 2*p2 + 2*p3 + p4) for a_, p1, p2, p3, p4 in zip(v, k1, k2, k3, k4))
    return v

def rhs(u):
    x, y, px, py = u
    D = 1 + x*x + y*y
    A = (1 + x*x)*px*px - 2*x*y*px*py + (1 + y*y)*py*py          # D * g^{-1}(p,p)
    dx = y*((1 + x*x)*px - x*y*py)/D
    dy = y*(-x*y*px + (1 + y*y)*py)/D
    Ax = 2*x*px*px - 2*y*px*py; Ay = -2*x*px*py + 2*y*py*py
    dpx = -(y/2)*(Ax/D - A*2*x/D**2)
    dpy = -(A/(2*D) + (y/2)*(Ay/D - A*2*y/D**2))
    return (dx, dy, dpx, dpy)

def step(u, d):
    k1 = rhs(u); k2 = rhs(tuple(a + d/2*b for a, b in zip(u, k1)))
    k3 = rhs(tuple(a + d/2*b for a, b in zip(u, k2))); k4 = rhs(tuple(a + d*b for a, b in zip(u, k3)))
    return tuple(a + d/6*(p1 + 2*p2 + 2*p3 + p4) for a, p1, p2, p3, p4 in zip(u, k1, k2, k3, k4))

def launch(a, s0=0.05):
    x, P, t = start(a, s0); y = s0*s0; h = 1 + y*y
    q = sqrt((h + x*x)/(h - y*P*P)); p = (s0*P*q - x*y)/h
    yd = sqrt(y)/q; xd = p*yd                       # unit speed in the metric dl^2 / y
    py = (x*y*xd + (1 + x*x)*yd)/y
    return (x, y, P, py), t

def energy(u):
    x, y, px, py = u; D = 1 + x*x + y*y
    return y*((1 + x*x)*px*px - 2*x*y*px*py + (1 + y*y)*py*py)/(2*D)

def hit(u, t, d, g, target):
    """Advance until g(state) crosses target (sign change), then bisect on the last step."""
    while True:
        v = step(u, d)
        if (g(u) - target)*(g(v) - target) <= 0 and g(u) != target: break
        u, t = v, t + d
    lo, hi = 0.0, d
    for _ in range(60):
        mid = (lo + hi)/2
        if (g(u) - target)*(g(step(u, mid)) - target) <= 0: hi = mid
        else: lo = mid
    return step(u, hi), t + hi

ydot = lambda u: rhs(u)[1]
def bottom(a, d=2e-4):
    u, t = launch(a)
    return hit(u, t, d, ydot, 0.0)

if __name__ == '__main__':
    print('== 0. Validation against the descending solution of section 7 (a = 1, depth 0.64)')
    u, t = launch(1.0); u, t = hit(u, t, 2e-4, lambda w: w[1], 0.64)
    print('   x %.9f (page 0.428723990)  tau %.9f (page 1.928024264)  energy %.12f (should be 0.5)' % (u[0], t, energy(u)))

    print('\n== 1. The lowest point: location, and bending against the corrected formula')
    print('   a      x_b        y_b       x_b/y_b    (pi/2 = %.6f)   y\'\' from the flow   -(1+y^2)^2/(2yD)   page\'s original' % (pi/2))
    rows = []
    for a in (4.0, 2.0, 1.5, 1.0, 0.8, 0.6, 0.5):
        u, t = bottom(a); x, y = u[0], u[1]; D = 1 + x*x + y*y
        e = 1e-4; up = step(u, e); um = step(u, -e)
        ydd = (rhs(up)[1] - rhs(um)[1])/(2*e); xd = rhs(u)[0]
        rows.append((a, x, y, t))
        print('   %.1f  %.6f  %.6f  %.6f   %.6f   %.6f   %.6f' % (a, x, y, x/y, ydd/xd**2, -(1 + y*y)**2/(2*y*D), -(1 + x*x)*(1 + y*y)/(2*y*D)))
    print('   small curves: (x_b/y_b - pi/2)/y_b^2 for a = 16, 8, 4:', end=' ')
    for a in (16.0, 8.0, 4.0):
        u, t = bottom(a, 2e-5 if a > 8 else 1e-4); print('%.4f' % ((u[0]/u[1] - pi/2)/u[1]**2), end='  ')
    print()

    print('\n== 2. An endpoint on the returning branch: (X, Y) = (2.0, 0.64)')
    X, Y = 2.0, 0.64
    def ret(a):
        u, t = bottom(a)
        if u[1] <= Y: return None
        u, t = hit(u, t, 2e-4, lambda w: w[1], Y)
        return u, t
    lo, hi = 0.3, 1.2            # larger a means a smaller curve
    for _ in range(50):
        mid = (lo + hi)/2; r = ret(mid)
        if r is None or r[0][0] < X: hi = mid
        else: lo = mid
    a_star = (lo + hi)/2; (u, t_star) = ret(a_star); ub, tb = bottom(a_star)
    print('   launch parameter a = %.9f ; lowest point (%.6f, %.6f) at tau %.6f ; arrives (%.6f, %.6f) at tau %.9f ; energy %.12f' % (a_star, ub[0], ub[1], tb, u[0], u[1], t_star, energy(u)))

    # refit ordinary cycloid through (X, Y), timed with the area needle connected
    def cyc_end(th): return (th - sin(th))/(1 - cos(th))
    lo, hi = pi, 2*pi - 1e-9
    for _ in range(80):
        mid = (lo + hi)/2
        if cyc_end(mid) < X/Y: lo = mid
        else: hi = mid
    th = (lo + hi)/2; Rr = Y/(1 - cos(th))
    def integrand(q):
        if q == 0: return sqrt(2*Rr)
        x = Rr*(q - sin(q)); y = Rr*(1 - cos(q)); xd = Rr*(1 - cos(q)); yd = Rr*sin(q)
        return sqrt((xd*xd + yd*yd + (y*xd + x*yd)**2)/y)
    N = 20000; tc = sum((1 if i in (0, N) else 2 if i % 2 == 0 else 4)*integrand(i*th/N) for i in range(N + 1))*th/(3*N)
    print('   refit ordinary cycloid: radius %.6f, end angle %.6f, lowest point depth %.6f ; time with the area needle %.9f' % (Rr, th, 2*Rr, tc))

    # best route that never rises: reach a lowest point at depth Y, then run level
    lo, hi = 0.5, 3.0
    for _ in range(50):
        mid = (lo + hi)/2
        if bottom(mid)[0][1] > Y: lo = mid
        else: hi = mid
    a_m = (lo + hi)/2; um, tm = bottom(a_m)
    t_mono = tm + (X - um[0])*sqrt((1 + Y*Y)/Y)
    print('   never-rising route: a = %.6f reaches its lowest point (%.6f, %.6f) at tau %.6f, then level to X: total %.9f' % (a_m, um[0], um[1], tm, t_mono))
    print('   times: saddle path %.9f | refit cycloid %.9f (+%.6f) | never-rising %.9f (+%.6f)' % (t_star, tc, tc - t_star, t_mono, t_mono - t_star))

    print('\n== 3. How the advantage of dipping grows past the locus of lowest points (depth Y = 0.64)')
    print('   X - x_b    never-rising minus saddle path    ratio to (X - x_b)^3')
    for dX in (0.05, 0.1, 0.2, 0.4, 0.8):
        Xt = um[0] + dX; lo, hi = 0.3, a_m
        for _ in range(45):
            mid = (lo + hi)/2; r = ret(mid)
            if r is None or r[0][0] < Xt: hi = mid
            else: lo = mid
        r = ret((lo + hi)/2); gap = tm + dX*sqrt((1 + Y*Y)/Y) - r[1]
        print('   %.2f   %.9f   %.5f' % (dX, gap, gap/dX**3))

    print('\n== 4. Do paths from the release point cross? Sign of the Jacobian d(x,y)/d(a,tau)')
    worst = None; changes = 0; checked = 0
    for a in [0.35 + 0.05*i for i in range(54)]:
        da = 1e-5; u1, t1 = launch(a); u2, t2 = launch(a + da)
        # bring both to a common tau, then march together
        tt = max(t1, t2) + 1e-3
        while t1 < tt - 1e-12: h_ = min(2e-4, tt - t1); u1 = step(u1, h_); t1 += h_
        while t2 < tt - 1e-12: h_ = min(2e-4, tt - t2); u2 = step(u2, h_); t2 += h_
        sign0 = None; passed = False
        for i in range(200000):
            v = rhs(u1); J = ((u2[0] - u1[0])/da)*v[1] - ((u2[1] - u1[1])/da)*v[0]
            if sign0 is None: sign0 = J > 0
            elif (J > 0) != sign0:
                changes += 1
                if worst is None or True: worst = (a, t1, u1[0], u1[1])
                break
            if v[1] < 0: passed = True
            if passed and u1[1] < 0.02: break
            if u1[0] > 12: break
            u1 = step(u1, 5e-4); u2 = step(u2, 5e-4); t1 += 5e-4
        checked += 1
    print('   launch parameters checked: %d (a from 0.35 to 3.0); sign changes of the Jacobian before returning to depth 0.02 or reaching x = 12: %d' % (checked, changes))
    if worst: print('   first crossing found at a = %.2f, tau = %.3f, point (%.3f, %.3f)' % worst)
~~~

## For independent review

**Done (Claude, 18 December).** The coefficient $-5/21$ was confirmed by integrating the system: $(x-x_c)/y^{7/2}$ is $-0.235695$, $-0.237566$, $-0.237967$ at $s=0.2,0.1,0.05$ for $a=1$, against $-0.238095$. The second-order equation of section 2 matches the functional numerically at three points. The singular endpoint in section 6 is sound: $P$ has a finite limit, the difference of the two graphs vanishes at both ends, and $|w|/\sqrt Q\le1$ makes the first term integrable. Section 7 was reproduced to twelve digits. The sign of the depth term in the general equation of section 3 is right; its reduction was not, and is corrected above.

**For Astra on Monday.**

1. Check the corrected reduction in section 3 and its consequences. The earlier text said the bending always exceeds a cycloid's; it does not.
2. Check the Hamiltonian in section 8 and the identification $p_x=P$.
3. The never-rising route in section 10 is asserted to be the best of its kind. Prove it or replace it.
4. The cubic onset in section 10 is observed at one depth. Derive the coefficient.
5. Section 11 is evidence for a field, not a proof. Can the absence of crossings be proved, at least near the release point where the paths are close to cycloids?
6. Check the derivation of $c=19\pi/16-5\pi^3/48$ in section 9, in particular the cancellation in Step 4.

For the classical comparison see [Byrne, Calculus of Variations, chapter 24](https://faculty.uml.edu/cbyrne/optfirst.pdf#page=320). The name here describes this particular diagonal matrix model. No priority claim or general tensor optimization theorem is intended.

## Revision note (Claude, 18 December 2026)

At the project owner's request I corrected this page instead of only appending a review.

- **Section 3.** The reduced equation at a level tangent read $-(1+x^2)(1+y^2)/(2yD)$. It is $-(1+y^2)^2/(2yD)$. The derivation is now on the page. The two sentences that followed (bending "controlled by the square of the determinant", and a discrepancy "strictly positive for every $r$") were removed, since neither holds, and replaced by the correct comparison.
- **Sections 8 to 12** are new: a formulation through the lowest point, the locus of lowest points, a solved endpoint on the returning branch with two comparisons, a test for crossings, and the code. Later the same day the constant in section 9 was derived in closed form.
- **Opening paragraph, section 6 and the review requests** were updated to point to the new sections.
- Nothing else in sections 1, 2, 4, 5, 6 and 7 was changed.

The earlier wording of section 3 and my first review of it are in the page history (commits 3780828 and the one after it).
