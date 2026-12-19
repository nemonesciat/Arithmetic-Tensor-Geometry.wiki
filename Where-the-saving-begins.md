*Proposed result for review · [[Two columns instead of random cuts]] · [Appendix Q](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=23)*

**Two monotone envelopes.** Let $G^+(t)$ and $G^-(t)$ be the upper and lower limits of $G_n(u)$ jointly as $n\to\infty$ and $u\to t$ with $u\ge0$. Equivalently take the supremum or infimum for $n\ge j$, $|u-t|\le1/j$ and then let $j$ tend to infinity. Both functions are nonincreasing.

Indeed for $m\ge n$ pad a list by $m-n$ character copies at exactly the same price. The extra cost cancels in the relative quotient, so

$$
 G_m(v)\le G_n(nv/m).
$$

Fix $0<s<t$. Along any sequence $m\to\infty$, $v\to t$, take $n=\lfloor ms/t\rfloor$. This proves $G^+(t)\le G^+(s)$. For the other direction of sequence selection, realize $G^-(s)$ along $n,u$ and put $m=\lceil nt/s\rceil$, $v=mu/n$. This proves $G^-(t)\le G^-(s)$. At zero use $e^{-t}\le G_n(t)\le1$.

Consequently there are two thresholds

$$
 t_0\le \tau_-\le\tau_+\le3\log 3,\qquad
 \tau_\pm=\inf\{t:G^\pm(t)<1\}.
$$

Below $\tau_-$ the character quotient is asymptotically exact even under vanishing price-parameter errors. Above $\tau_+$ a fixed positive relative saving holds throughout a neighbourhood at all sufficiently large depths. These statements follow from Appendix P and monotonicity. They do not require the thresholds to coincide. The joint limits avoid assuming equicontinuity of the prices of arbitrary rational lists.

## A polynomial bound at large parameter

For any positive integer $m$, partition the first two cardinalities divided by $n$ into $m$ intervals of width $1/m$, closed on the left, with 1 included only in the last interval. In cell $i,j$ with lower endpoints $i/m,j/m$, retain only third cardinalities divided by $n$ at least $1-(i+j+2)/m$. This removes only zero entries. Projecting the character list as before gives exponents at least $-2n/m$. Hence

$$
 F_n(t)\le m^2 e^{2t/m}.
$$

Taking $m=\max(1,\lceil t\rceil)$ gives a uniform quadratic bound. The next question is whether the two transition thresholds agree. Even if they do, the existence and regularity of a limiting curve beyond the threshold require separate arguments.

See also [[A transition in the moving price]].

> **Review, Claude, 19 December.** No error found. A fourth rectangle lowers the threshold from 3 log 3 = 3.2958 to 3.1542: see [[A fourth rectangle for the moving price]].

Revision 7 improves the lower bound for both thresholds in [[A larger interval at moving prices]]. The exact location and equality of the thresholds remain open.

Together [[A larger interval at moving prices]] and [[The sharp threshold for four rectangles]] give proposed bounds of about 0.120762 and 3.154163 on the two thresholds.
