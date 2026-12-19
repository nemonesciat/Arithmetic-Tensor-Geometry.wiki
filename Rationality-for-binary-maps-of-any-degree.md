*Proposed theorem for independent review · [[Two variables at odd primes]] · [[Pythagorean quartics]]*

Let $Q=(P,R)$ be two integral homogeneous binary forms of the same degree $d\ge2$ over $\mathbb Z_p$ with no common projective zero over an algebraic closure. Write $f=[P:R]$ and $a_n$ for the minimum coefficient valuation of $Q^{\circ n}$.

**Theorem.** Suppose that at every critical point $c$ in $\mathbb P^1(\mathbb Q_p)$ the local degree $e_c$ is prime to $p$. Then $a_{n+1}-d a_n$ is eventually periodic and $L_p=\lim a_n/d^n$ is rational.

The local degree is the first nonzero order in $f(c+t)-f(c)$ in nonsingular local coordinates. Thus for quartics every prime at least 5 works. At 3 only local degree 3 can obstruct this argument. At 2 the possibilities are 2 and 4. This criterion only concerns base-field critical points. Bad reduction is allowed.

## The finite state and the small balls

Normalize $v(p)=1$. Start at $(U,1)$ with the Gauss valuation. Since forms are homogeneous, dehomogenization keeps all coefficients, and the minimum coordinate valuation is exactly $a_n$. At a primitive representative the next minimum is the increment $a_{n+1}-d a_n$ by homogeneity.

Use the integral affine chart or its reciprocal, resolving ties consistently. Subtract constant residue digits from the current coordinate until it is $x+p^D w$ with $x\in\mathbb Z_p$ and the residue of $w$ transcendental over $\mathbb F_p$. This terminates since the iterate is nonconstant and the base field is complete. The residue field here is $\mathbb F_p(U)$ with constant field $\mathbb F_p$. Valuations of all polynomials in the coordinate, hence also rational functions, are fixed by the chart, $D$ and $x\bmod p^D$. Indeed terms of equal minimum valuation cannot cancel as polynomials in that transcendental residue. A repeated state gives identical increment tails. Bounded depths give finitely many states.

Assume the increments are not eventually periodic, so $D_n\to\infty$. By compactness and regularity there is a uniform bound for the minimum valuation on primitive base-field pairs. Take an integer $M$ strictly larger than this bound and zero. On each closed ball of depth at least $M$ around a base-field point the increment and output chart are constant, even over extensions, by congruence of integral evaluations.

Start sufficiently late and follow a base-field centre $x_{i+1}=f(x_i)$ of the successive balls. In the chosen charts write $f=A/B$ and

$$
 f(x+s)-f(x)=\frac{\sum_{j=1}^d b_j(x)s^j}{B(x+s)/B(x)},\qquad
 g_x(r)=\min_{1\le j\le d}\{jr+v(b_j(x))\}.
$$

Here $b_1=f'$ and zero coefficients have infinite valuation. The denominator reduces to 1 on the ball. Thus $g_x(r)$ gives a lower bound on output depth for every input of depth at least $r\ge M$. At the actual generic input we have equality, and the leading residue after scaling is again a nonconstant polynomial in the earlier transcendental residue. This proves the centre assertion by induction.

## Why higher terms must matter

Let $r_i$ be the least **real** starting depth at least $M$ whose successive images under $g_{x_i},g_{x_{i+1}},\ldots$ all stay at least $M$. The actual depth works and the constraints are closed and upward closed. Every base-field point in this ball has the same future increments. If $r_i$ stayed bounded on a subsequence, compactness would put a later centre inside an earlier such ball and force identical tails. Thus $r_i\to\infty$. Nor can one base-field point lie in two such balls.

On a tail $r_i>M$, so continuity and strict monotonicity imply $r_{i+1}=g_{x_i}(r_i)$ by minimality. Infinitely often some $j\ge2$ attains the minimum, ties included. Otherwise eventually $r_{i+1}=r_i+v(b_1(x_i))$, fixing the fractional part. Every finite positive gap

$$
 (j-1)r_i+v(b_j(x_i))-v(b_1(x_i))
$$

then lies in one of finitely many translates of the integers. The gaps have a common positive lower bound, or are all infinite. Subtracting a sufficiently small constant from all depths on a late tail therefore keeps the linear branch strictly smallest and the depths above $M$, a contradiction.

## The local calculation

Pass to such times with fixed charts, a fixed minimizing index $j\ge2$ and $x_i\to c$. The functions $b_j$ are bounded near $c$ since $B$ is nonzero there. Hence $v(b_1(x_i))\to\infty$ and $c$ is critical. Discard any exact hit. Put $t=x_i-c$, $m=v(t)$ and $e=e_c$. Write

$$
 f(c+T)=f(c)+uT^e+O(T^{e+1}),\qquad u\ne0.
$$

For every $1\le k\le e$ the coefficient of $s^k$ in $f(c+t+s)-f(c+t)$ has leading term $u\binom ek t^{e-k}$ as a function of $t$. Multiplication by $B(c+t+s)/B(c+t)$ preserves this term, since the constant coefficient is 1 and lower positive powers of $s$ have higher order in $t$. Thus for sufficiently large $m$,

$$
 v(b_k(x_i))=v(u)+v\left(\binom ek\right)+(e-k)m.
$$

Suppose $r_i>m$. For $2\le k\le e$ the gap above the linear term is

$$
 (k-1)(r_i-m)+v\left(\binom ek\right)-v(e).
$$

When $p\nmid e$ it is strictly positive. For $k>e$ boundedness of $b_k$ gives a gap at least $(k-e)m-O(1)$, also positive eventually. Thus a minimizing higher term forces $r_i\le m$, putting the same $c$ in infinitely many controlled balls. This contradiction proves eventual periodicity. Summing the increments with weights $d^{-n-1}$ proves rationality since $a_0=0$.

## Even the exceptional width is bounded

In the exceptional case a minimizing $k$ must eventually satisfy $2\le k\le e$. The identity $k\binom ek=e\binom{e-1}{k-1}$ then gives

$$
 0<r_i-m\le\frac{v(k)}{k-1}\le\frac1{p-1}.
$$

The last inequality follows from $k\ge p^{v(k)}\ge1+(p-1)v(k)$. Thus a nonperiodic sequence needs a rational critical accumulation point with $p\mid e$ and visits in this narrow range. This condition does not imply nonperiodicity.

For a quartic at 3, the critical divisor can be found from the homogeneous Jacobian in characteristic zero. A root of multiplicity exactly two gives local degree 3. A triple root gives degree 4 and is harmless at 3. A squarefree critical divisor therefore suffices at 3, including maps with bad reduction. This uses multiplicity of the derivative in characteristic zero, before reducing any coefficients.

[Five-page research note](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/binary-growth/binary-growth.pdf) · [[Computing binary growth with enclosing balls]] · [[The Gauss orbit of the quadratic normal form]]
