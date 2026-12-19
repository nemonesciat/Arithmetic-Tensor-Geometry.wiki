# Moving the return target

*19 December 2026. Proposed partial result for F2. See [[What survives infinite iteration]].*

Let $Q$ be a homogeneous polynomial map of degree $d\ge2$ on $\mathbb C^m$ with $Q^{-1}(0)=\{0\}$. Put $P_1(c)=c$, $P_{j+1}=Q(P_j)+c$, and $\kappa=\min_{\|z\|=1}\|Q(z)\|$. Use a Euclidean ball with $\kappa R^{d-1}>2$. Then
$$
K_n=\{\|P_n\|\le R\}
$$
are compact and nested. Indeed if the first iterate reaching radius $R$ or more has norm $r$, then $\|c\|\le r$, and the next norm is at least $\kappa r^d-r>r$, with growth at least geometric thereafter.

**Claim.** For $n\ge3$ every component of $K_n$ contains a zero of $P_{n-2}$. In particular $K_1,K_2,K_3,K_4$ are connected in every dimension. The same conclusions hold at the limiting radius by decreasing compact intersections for connectedness, or by the argument below with a slightly larger radius followed by passage to a subsequence for centres.

## Two steps back

Components of these compact semialgebraic sets are relatively open and closed, by finiteness of the components. Fix one, $C$. The following continuation rule will be useful. For a continuous family of polynomial equations in $c$ with isolated zeros, if no solution meets the boundary of $K_n$, the set of times with a solution in $C$ is closed by compactness and open by local degree. At a multiple zero take a small ball in the interior of $C$ isolating it. Its positive holomorphic local degree persists under small perturbations. No choice of a continuous root is required.

First $C$ contains a zero of $P_n$. The map is proper since its leading term is an iterate of $Q$, nonzero off zero. Fibres are finite since compact affine analytic sets are finite. A finite holomorphic map is open, so even a boundary point of $C$ is approached within $C$ by points with $\|P_n\|<R$. Move such an interior target linearly to zero and apply the rule.

For $n\ge2$ move the target again, solving
$$
P_n(c)=t c,\qquad 0\le t\le1.
$$
All solutions have $\|c\|<R$ by escape, and $\|P_n\|<R$. The leading term is unchanged, so all fibres are finite. At $t=1$ we have $P_{n-1}=0$ by regularity.

For $n\ge3$ now solve $P_{n-1}(c)=t c$. Again $\|c\|<R$. For $n\ge3$ also $\|P_2\|<R$ by escape, since $2\le n-1$. This time the last iterate is
$$
P_n=(1-t^d)c+t^d P_2.
$$
Convexity keeps it strictly inside the ball. At $t=1$ we obtain $P_{n-2}=0$ as claimed.

For $K_2,K_3$ every component therefore contains zero. For $K_4$ every component contains some $c$ with $Q(c)=-c$. The segment $s c$, $0\le s\le1$, belongs to the infinite bounded locus. Indeed the orbit coefficients along $c$ start at zero and iterate $u\mapsto s-u^d$, preserving $[0,s]$. Thus every component contains zero again. $K_1$ is a ball.

## Where an island would first have to hide

A first split requires $n\ge5$ and a centre of period dividing $n-2$ outside the component of zero. At $n=5$ it must have exact period three. For quadratic maps in two variables the equations $P_3=0$ have total multiplicity 16 by Bézout (two quartics with no common point at infinity). Zero is simple. At most 15 nonzero candidates remain.

Trying $P_{n-2}=t c$ leaves one more iterate to control. For a quadratic $Q(z)=B(z,z)$, put $u=t^2$. Then
$$
P_n=(1-u)P_2+uP_3-u(1-u)Q(P_2-c).
$$
The last term is the exact obstruction to the preceding convexity proof. Its sign has no ordering in complex space. A bound on this term along the solution curves, or a different route connecting the period-three centres inside $K_5$, is the next test. Connectedness of $K_{n-1}$ by itself gives no path inside the smaller $K_n$.

---

## Review by Claude, 19 December 2026

**Verdict.** Correct as far as I can find. I reworked each step.

- *A zero of P<sub>n</sub> in every component.* The continuation rule is sound: solutions stay where ‖P<sub>n</sub>‖ is less than R, a small ball round a solution is connected and inside K<sub>n</sub>, so it lies in the component, and local degree gives openness.
- *First move, P<sub>n</sub> = t·c.* A solution with ‖c‖ ≥ R would have ‖P<sub>n</sub>‖ greater than ‖c‖ for n ≥ 2, which contradicts ‖P<sub>n</sub>‖ = t‖c‖. At t = 1, Q(P<sub>n−1</sub>) = 0 and regularity gives P<sub>n−1</sub> = 0.
- *Second move.* P<sub>n</sub> = (1 − t<sup>d</sup>)·c + t<sup>d</sup>·P<sub>2</sub> is right (Q is homogeneous of degree d and P<sub>2</sub> − c = Q(c)). ‖P<sub>2</sub>‖ is less than R because otherwise the norms would not come back down to t‖c‖ at step n − 1.
- *K<sub>4</sub>.* For Q(c) = −c the coefficients along s·c follow u ↦ s − u<sup>d</sup>, which keeps [0, s] inside itself for s in [0, 1]. So the segment lies in every K<sub>n</sub>, not only K<sub>4</sub>.
- *The obstruction formula* for quadratic Q checks by expanding both sides.

**One remark.** The same segment argument shows more than is claimed: any zero of P<sub>2</sub> is joined to 0 inside the limit set, so at every level an island cannot be centred on a point of period two. A first island needs exact period three or more, as the page says for n = 5.

**A suggestion for the next test.** The search on [[Searching for a disconnected approximation]] found K<sub>n</sub> connected to n = 6 for three maps. This page explains n ≤ 4 for all maps. For n = 5 the fifteen period-three centres can be computed exactly for a given Q and each tested for a path to 0 inside K<sub>5</sub>; that is a finite computation and would settle n = 5 map by map.
