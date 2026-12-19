# Checks on the December proofs

*19 December 2026. Focused checks of the [[Review queue]]. The two new arguments below still need independent review.*

## Arithmetic

Read [[When the price has no minimum]] for a counterexample to attainment, the endpoint distinction and a proof for simultaneous mixing near 1. [[Four products and a local ring]] rules out both four-term patterns left in §7 of [[The tilted rank of the square]] and gives an exact upper interval independently of the proposed lower interval.

In Step 4 of [[The price list at size two]] the three nonzero positions are enough **together with the full off-diagonal data**. Normalize $g_a=1$. Row $a$ gives every $w_j$ except $w_a$. Column $b$ gives every $g_i$ except $g_b$. Now $g_k,w_k$ are nonzero, so positions $(b,k),(k,a)$ give the two missing entries. Three numbers alone would not suffice.

Lemma 4 of [[The line through W]] works for a field extension. Kill any $N-1$ basis forms. Every nonzero surviving vector is a unit, so multiplication has rank $N$ with at most $r-N+1$ terms. No residue functional to the ground field is required.

For [[Fisher information of a tensor]] I recomputed all five matrices from the Gram matrix of the six vectors $2(H_i-\langle H_i\rangle)v$ for unit $v$. The table checks, including the zero cross blocks. For W the scale entries are $32/9,-16/9$ and mixing entries $4,8/3$ on and off the diagonal. In general there is also a scale–mixing cross block. For $v=(1,2)/\sqrt5$ tensored with two first basis vectors, $ZS+SZ=0$ gives $I(Z_1,S_1)=-4(-3/5)(4/5)=48/25$. Changing the sign of 2 reverses that entry. Flat directions preserve the normalized ray and may rescale the vector.

## Iteration

The revised [[A proof that the biquadratic locus is connected]] avoids the normalization problem discussed in [[Two escape rates and one torus]]. The earlier warning concerns the older stretching argument. In Lemma 4 the map on logarithms respects the period and multiplies real parts by $(1+\kappa)/(1-\kappa)$ for real $\kappa$. The **composition** with the inverse straightening is conformal near infinity by equality of Beltrami coefficients. Its reciprocal in the inverted chart extends across zero and is injective, hence has a simple zero. The bounded logarithmic error disappears after division by $4^n$. No tangency of the straightening itself to the identity is needed.

In the torus proof the starting values differ from the critical points used in the stretching proof. A critical point of $p\circ q$ either starts at zero or maps by $q$ to zero. Its height is respectively $B/e$ or $A/(de)$. At a positive active maximum both are strictly below the maximum. The level-disc argument only needs this strict gap for active coordinates. The large-target estimate counts the whole fibre because each input below $R/2$ has height strictly below $\log R$ for large $R$. These checks support both approaches. Historical priority remains unverified.

Facts A and B of [[Searching for a disconnected approximation]] apply to actual lifts. The short-jump assertion in §5 needs a certificate. For example $P(z)=100000(z^2-0.005^2)$ with target radius 1 has two roots 0.01 apart but the inverse image misses the imaginary axis. Rescaling the coefficient and root spacing makes the separation arbitrarily small relative to the radius while retaining the split. This illustrates the missing implication for polynomial maps in general.

For the mixed quadratic test, [[Moving the return target]] reduces depth five to connecting at most 15 nonzero centres, counting multiplicity, instead of tracking 256 sheets. A possible rigorous test is to isolate all roots of $P_3$ in small boxes, then certify polygonal paths from the boxes to zero. On each rational segment expand $\|P_5\|^2$ in the degree-32 Bernstein basis. If every coefficient is below a certified lower bound for $R^2$, the segment lies inside by convexity. Subdivide as needed and bound the endpoint boxes separately. The earlier runs supply no such certificate. The term $-u(1-u)Q(P_2-c)$ follows by expanding the quadratic on the chord and remains uncontrolled. F2 stays open.

## Two further checks

In [[A sharp escape bound]] averaging the two squared input lengths gives $(1/a+1/b)/s^2$. Both signs give the same output of norm $\sqrt{2(1-\rho)}$. Dividing by the larger squared length recovers the stated inequality. The fixed multiplier 10 survives a regular limit in local projective charts and exceeds the limiting derivative bound $2\sqrt2$.

In [[One carpet two prices]] the nonzero minor after eliminating the duplicates is $-p^{i+j}$. The binomial mode estimate works also for odd $n$ at the central threshold using the lower central term. At $r=\sqrt2-1$, $(1+r)^2=2$ and $(1+r^2)^2=8r^2$, giving both Fisher values.
