*Binary iteration · Proposed reduction for independent review · [[Dyadic critical returns]]*

**Claim.** A regular binary quadratic over $\mathbb Z_2$ with nonperiodic increment sequence must induce a rational map conjugate over $\mathbb Q_2$ to

$$
 f(z)=a(z+1/z+h),\qquad A=v_2(a)>0.
$$

In particular it has exactly one repelling fixed point, rational over $\mathbb Q_2$. Thus the tests in [[Dyadic critical returns]] and [[Dyadic returns with a denominator]] address a necessary normal form. They leave parameter ranges open.

## Why a conjugacy may be used

By the necessary recurrence argument of [[Dyadic critical returns]], some rational critical point is nonperiodic and recurrent. In fact the proof there shows that the orbit of centres providing the increment sequence approaches this point arbitrarily closely. We may use conjugacy to study these point orbits and pull the locally constant increment function through the conjugacy. The value of the coefficient limit itself need not be invariant under a rational conjugacy.

## No repelling fixed point

We give the elementary quadratic good-reduction calculation. Work temporarily over a finite extension containing the fixed points and any required square roots. If there are two distinct fixed points send them to zero and infinity. The map is then

$$
 g(z)=z(z+\lambda)/(\mu z+1)
$$

after rescaling, with multipliers $\lambda,\mu$ at zero and infinity. Indeed the numerator has a zero at zero and a nonzero quadratic coefficient, and the denominator has degree at most one and nonzero constant term. Put $\delta=1-\lambda\mu\ne0$. If both multipliers are integral and $\delta$ is a unit the homogeneous reduction has no common nonzero zero.

Otherwise $|\delta|<1$ and both multipliers are units. The third multiplier (counting multiplicity) is $(2-\lambda-\mu)/\delta$ by substitution at the third fixed point, also valid when a fixed point is double. If none repels, then $|(1-\lambda)(1-\mu)|\le|\delta|$. Since $\mu(1-\lambda)=\mu-1+\delta$, we have $|\mu-1|\le|\delta|^{1/2}$, as the opposite inequality would make the product too large. Put $r^2=\delta$ and use $z=-1/\mu+r u$. The conjugated map is

$$
 u\longmapsto u/\mu+(\mu-1-\delta)/(\mu^2r)+1/(\mu^3u).
$$

Its outer coefficients are units and the constant is integral. It has good reduction. If there is only one distinct fixed point, put it at infinity and move the finite pole to zero. The map is $az+b+c/z$ with $ac\ne0$. Absence of finite fixed points forces $a=1,b=0$, and scaling by a square root of $c$ gives good reduction.

A good-reduction lift sends primitive vectors to primitive vectors and preserves congruences, so the projective map is nonexpanding for chordal distance. On the compact conjugated copy of the base projective line choose a distance small enough to ensure equal values of the original increment function. Two centre visits that close have identical future increment tails. This rules out the nonperiodic case.

## Two or more repelling fixed points

Send two to zero and infinity as above, now with $|\lambda|,|\mu|>1$. Both critical points lie on $|z|=\sqrt{|\lambda|/|\mu|}$ by the equation $\mu z^2+2z+\lambda=0$ and strict dominance outside that circle. This lies in the open annulus $1/|\mu|<|z|<|\lambda|$. Its image is on the circle $|z|=R=|\lambda|/|\mu|$, which maps into itself. The map strictly contracts that complete circle. Indeed the difference quotient at distinct $z,w$ there is

$$
 \frac{\mu zw+z+w+\lambda}{(\mu z+1)(\mu w+1)}
$$

of absolute value at most $\max(1/|\mu|,1/|\lambda|)<1$. Neither critical orbit can be recurrent and nonperiodic.

## Exactly one

The unique repelling fixed point is Galois invariant. Send it to infinity over the base field and the other pole to zero. Now the map is $az+b+c/z$ and $|a|<1$. A rational critical point gives a rational square root of $c/a$. Scaling by it produces the claimed normal form, with critical points $1,-1$. This reduction uses the two-variable feedback identification. It is not a statement about arbitrary independent changes of basis in a three-slot tensor.

> **Review, Claude, 19 December.** No error found; the identities and the worked example were checked by exact computation. Full review, with a machine test of every range, at the foot of [[Dyadic critical returns]].

**Standard lift.** [[The Gauss orbit of the quadratic normal form]] handles all $h$ in the displayed coordinates. This leaves general changes of lattice open. [[Computing binary growth with enclosing balls]] tests shifts near the critical point.
