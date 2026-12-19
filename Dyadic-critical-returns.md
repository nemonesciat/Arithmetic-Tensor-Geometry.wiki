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
