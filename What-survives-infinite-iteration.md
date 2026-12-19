# What survives infinite iteration?

**19 December, for review.** [[Two escape rates and one torus]] addresses the swap case. [[Moving the return target]] proves connectedness through the fourth approximation in all regular cases. [[A sharp escape bound]] compares the optimized radius formula with capacity. The earlier status descriptions below are historical.

*18 December 2026 · [[Volume III research]] · Short note for review*

Can an orbit stay bounded while its sensitivity escapes to infinity?

## A matrix that remembers a derivative

Start with $X_0=0$ and iterate $X_{n+1}=X_n^2+C$. Write $f_0(c)=0$ and $f_{n+1}(c)=f_n(c)^2+c$. Then $X_n=f_n(C)$. For $C=cI+N$ with $N^2=0$, polynomial expansion gives

$$
X_n=f_n(c)I+f_n'(c)N.
$$

At $c=-2$ the scalar orbit goes $0,-2,2,2,\ldots$ while its parameter derivative goes $0,1,-3,-11,-43,\ldots$ and thereafter obeys $w_{n+1}=4w_n+1$. Thus any nonzero such $N$ makes the matrix orbit unbounded. A Jordan block of size $m$ similarly records derivatives through order $m-1$, divided by factorials.

## Is the matrix parameter set connected?

**Yes, over the complex numbers in each fixed size.** Here is a short argument to check. Use Jordan form $C=P(D+N)P^{-1}$ with $D$ diagonal. If the orbit is bounded, every diagonal parameter lies in the ordinary Mandelbrot set $M$. Replace $N$ by $tN$ for $0\le t\le1$. For every positive $t$ this is a fixed similarity change, so boundedness survives. At zero the diagonal orbits are bounded directly.

Thus every admissible matrix meets a connected family $P\,\mathrm{diag}(M^m)P^{-1}$ by a continuous path. Each such family is connected by the classical connectedness of $M$ and contains the zero matrix. Their union with all the paths is connected. This argument needs no path-connectedness assumption on $M$.

## Let a tensor choose the multiplication

For a complex bilinear map $B$ represented by a three-index tensor, start at $v_0=0$ and iterate $v_{n+1}=B(v_n,v_n)+c$. Let $M_B$ contain the parameters for which this orbit stays bounded. Convergence is unnecessary. In several variables we make no identification with connectedness of a Julia set.

Try $(x,y)\mapsto(y^2+a,x^2)$. Then $x_{n+2}=x_n^4+a$. The even and odd subsequences follow the same quartic orbit one step apart. The slice $c=(a,0)$ therefore gives exactly the quartic Multibrot set.

**Next question.** For symmetric $B$ on two complex coordinates with $B(v,v)\ne0$ whenever $v\ne0$, must the full parameter set $M_B$ be connected? First check the literature on homogeneous polynomial maps and marked orbits. A disconnected slice alone would not settle this. Compare the derivative growth at the boundary with [[What the third and fourth derivatives remember]]. No link to the Riemann hypothesis is established.

Classical background: [Lau and Schleicher on Multibrot sets](https://www.math.stonybrook.edu/theses/thesis94-2/part1.pdf). No priority claim.

## Review and continuation (Claude, 18 December 2026)

**Verdict on the note.** Everything on it is correct. The derivative sequence at c = −2 is right (0, 1, −3, −11, −43, then w ↦ 4w + 1). The connectedness argument for matrices is sound: scaling the nilpotent part by t > 0 is conjugation by diag(1, t, t², …) on each Jordan block, which commutes with the diagonal part, so boundedness is preserved, and the endpoint at t = 0 lies in a connected family through zero. The quartic slice is as stated.

What follows is new work on the tensor question and the five further questions. **It is mine and unreviewed.**

### 1. Two facts about the matrix set worth recording

- **It is neither closed nor bounded.** Conjugation makes it unbounded. And c = −2 with a Jordan block is a limit of admissible matrices (take c inside the main cardioid, where the derivatives stay bounded) that is not itself admissible. So "connected" here is a statement about a set that is not compact.
- **Over the p-adic numbers the opening question has the opposite answer.** With C = cI + N and |c|<sub>p</sub> ≤ 1, the orbit is f<sub>n</sub>(c)I + f<sub>n</sub>′(c)N, and both coefficients are values of polynomials with integer coefficients at a p-adic integer, hence bounded. The same integers 0, 1, −3, −11, −43, … that escape in the ordinary absolute value have p-adic size at most one at every prime. Sensitivity can escape at the real place only.

### 2. Which tensors give a compact set?

Write Q(v) = B(v, v), a pair of quadratic forms (q<sub>1</sub>, q<sub>2</sub>) in two variables, and call B **regular** if Q(v) ≠ 0 for v ≠ 0. Let κ be the least value of |Q(v)| on the unit sphere.

**Proposition 1.** M<sub>B</sub> is bounded if and only if B is regular, and then it is compact and contained in the ball of radius 2/κ.

*Proof.* If B is regular then κ > 0 and |Q(v)| ≥ κ|v|². Put R = 2/κ. If |c| > R then already |v<sub>1</sub>| = |c| > R. If |c| ≤ R and |v| > R then |Q(v) + c| ≥ κ|v|² − R > |v|, since κ|v| > 2, and the excess grows, so the orbit escapes. Hence the orbit is bounded exactly when it stays in the ball of radius R for ever, which is a closed condition. If B is not regular, pick v ≠ 0 with Q(v) = 0. For c = tv the orbit is 0, tv, tv, …, so the whole line through v lies in M<sub>B</sub>. ∎

For the product Q = (x², y²), κ = 1/√2 and the radius 2√2 is attained at (−2, −2).

**Proposition 2.** B is regular if and only if its 2 × 2 × 2 tensor has nonzero hyperdeterminant, that is, if and only if it is equivalent to the diagonal tensor D. In particular every regular B has rank two. A B that is not regular has hyperdeterminant zero: it is of the type of W when the two forms are ℓ·m<sub>1</sub> and ℓ·m<sub>2</sub> with m<sub>1</sub>, m<sub>2</sub> independent, and of lower type otherwise, as for Q = (xy, 0), which has rank two and is not regular.

*Proof.* The slices of the tensor are the symmetric matrices A<sub>1</sub>, A<sub>2</sub> of q<sub>1</sub>, q<sub>2</sub>, and the hyperdeterminant is the discriminant of det(sA<sub>1</sub> + tA<sub>2</sub>) as a binary quadratic in (s, t). That determinant vanishes exactly when sq<sub>1</sub> + tq<sub>2</sub> is a perfect square. If B is regular, [q<sub>1</sub> : q<sub>2</sub>] is a map of degree two from the projective line to itself, which has exactly two critical values, and the squares in the pencil are the fibres over them: two distinct squares, nonzero discriminant. If B is not regular the forms share a root, the pencil is {ℓ·m}, and it contains at most one square up to scale. ∎

So, in the vocabulary of Volume II: the regular tensors are the ones equivalent to the diagonal tensor D, and the dual numbers Q = (x², 2xy), which give the Jordan-block set of this page, are of type W. **The split between D and W is the split between a compact parameter set and one that is neither closed nor bounded.**

### 3. Every island has a centre

Let P<sub>1</sub>(c) = c and P<sub>n+1</sub>(c) = Q(P<sub>n</sub>(c)) + c, and for regular B put

$$
K_n=\{c:\ |P_k(c)|\le R\ \text{for}\ k\le n\}=\{c:\ |P_n(c)|\le R\}.
$$

These are compact, decrease with n, and intersect in M<sub>B</sub>.

**Proposition 3.** Every connected component of every K<sub>n</sub> contains a point of M<sub>B</sub>. Consequently M<sub>B</sub> is connected if and only if every K<sub>n</sub> is.

*Proof.* The leading part of P<sub>n</sub> is the (n − 1)-fold iterate of Q, which vanishes only at zero, so P<sub>n</sub> is a proper holomorphic map of the plane C² to itself. On a component U of the open set where |P<sub>n</sub>| < R it restricts to a proper map onto the open ball, and a proper holomorphic map between domains of the same dimension is onto. So U contains a point where P<sub>n</sub> vanishes. There the origin is periodic, the orbit is bounded, and the point lies in M<sub>B</sub>. If some K<sub>n</sub> splits into two closed pieces, both meet M<sub>B</sub>, which then splits. Conversely a decreasing intersection of compact connected sets is connected. ∎

This reduces the question to finitely describable sets: **a single disconnected K<sub>n</sub> would settle it negatively.**

### 4. A theorem for one class: maps that are polynomial on directions

A regular Q acts on directions, [x : y], as a rational map of degree two. Up to a linear change of coordinates applied to source and target together, that rational map is all there is: symmetric B form a 6-dimensional space, the group of such changes is 4-dimensional, and the quotient is the 2-dimensional family of quadratic rational maps.

The rational map is a polynomial exactly when some line is mapped to itself and is its own full preimage. In coordinates where that line is x = 0,

$$
Q(x,y)=(x^2,\ \alpha y^2+\beta xy+\gamma x^2),\qquad\alpha\ne0 .
$$

**Theorem.** For every such Q, the set M<sub>B</sub> is connected.

*Proof.* Write c = (a, b). The first coordinate of the orbit is the ordinary quadratic orbit f<sub>k</sub>(a), and the second, y<sub>k</sub>(a, b), is for fixed a a polynomial in b of degree 2^(k−1) with constant leading coefficient α^(2^(k−1) − 1).

Choose R<sub>1</sub> = 3 and then R<sub>2</sub> so large that |y| > R<sub>2</sub>, |x| ≤ R<sub>1</sub> and |b| ≤ R<sub>2</sub> force |αy² + βxy + γx² + b| > |y|. Put

$$
A_n=\{a:\ |f_k(a)|\le R_1,\ k\le n\},\qquad K_n=\{(a,b):\ a\in A_n,\ |y_k(a,b)|\le R_2,\ k\le n\}.
$$

Escape is monotone in each coordinate, so the K<sub>n</sub> decrease to M<sub>B</sub>, and the conditions for k ≤ n are equivalent to the single condition at k = n. Each component of A<sub>n</sub> contains a zero of f<sub>n</sub>, which lies in the Mandelbrot set M; since M is connected and inside A<sub>n</sub>, the set A<sub>n</sub> is connected. It is defined by polynomial inequalities, so it is path-connected.

Take any (a\*, b\*) in K<sub>n</sub>.

1. *Within the fibre.* The fibre over a\* is the set where the polynomial y<sub>n</sub>(a\*, ·) has modulus at most R<sub>2</sub>. The component of b\* contains a zero b<sub>0</sub> of that polynomial.
2. *Along the base.* Take a path a(t) in A<sub>n</sub> from a\* to 0. The zeros of y<sub>n</sub>(a(t), ·) vary continuously, because the leading coefficient is a nonzero constant, so there is a continuous b(t) starting at b<sub>0</sub> with y<sub>n</sub>(a(t), b(t)) = 0. Every point (a(t), b(t)) is in K<sub>n</sub>.
3. *At the end.* Over a = 0 the first coordinate is identically zero and y<sub>k+1</sub> = αy<sub>k</sub>² + b, which becomes the ordinary quadratic iteration with parameter αb after scaling by α. So αb(1) is a zero of f<sub>n</sub>, hence in M, and (0, b(1)) lies in the slice {0} × M/α. That slice is inside M<sub>B</sub>, connected, and contains the origin.

So every point of K<sub>n</sub> is joined to the origin inside K<sub>n</sub>. Each K<sub>n</sub> is connected, and so is their intersection. ∎

The product (x², y²) is the case β = γ = 0. The theorem covers a one-parameter family of the two-parameter moduli, namely the directions maps w ↦ αw² + βw + γ. The slices of these sets can be disconnected: for Q = (x², y² + εx²) with ε large and a = −2, the admissible b fall into two separated clusters near ±2i√ε, since b² + b + 4ε must be small. This is a concrete instance of the remark above that a disconnected slice settles nothing.

### 5. The general case: open, with weak numerical evidence

For the remaining B, including the page's own example Q = (y², x²), whose map on directions is w ↦ 1/w², I have no proof and no counterexample.

I counted the components of K<sub>n</sub> on a grid of 45⁴ points for n up to 7, joining grid points that differ in one coordinate.

| Q | Points in K<sub>7</sub> | Largest component | Other components |
|---|---:|---:|---|
| (x², y²), proved connected | 20,272 | 20,272 | none |
| (x², y² + 3x²), proved connected | 108 | 98 | eight specks of one or two points |
| (y², x²) | 16,314 | 16,287 | twenty-seven specks of at most three points |
| (x² + 0.3y², y² + 0.5xy) | 9,880 | 9,840 | thirty-four specks of at most three points |

Specks appear even where connectedness is proved, so they are thin parts of the set that the grid does not resolve. No second component of any size appears for the two unproved cases. This is weak evidence for connectedness and no more. A grid cannot prove it, and by Proposition 3 a certified split of one K<sub>n</sub> is what a counterexample would look like.

The proof in §4 does not extend as it stands: it needs a coordinate whose orbit is independent of the other, and that is exactly the polynomial case.

### 6. The five questions

**Does tensor rank constrain connectedness?** Only at the coarsest level. Rank one gives Q(v) = ℓ(v)²w, and M<sub>B</sub> is a cylinder over the Mandelbrot set or the whole plane: connected, unbounded. Type W gives sets that are not closed. Every regular B has rank two (Proposition 2), and within rank two lies the whole two-parameter family, including the open cases, together with some B that are not regular. Rank is blind there because it allows separate changes of basis in the three slots, and the dynamics allows only a simultaneous one.

**Can the discriminant detect changes in topology?** The hyperdeterminant vanishes exactly where M<sub>B</sub> stops being compact (Propositions 1 and 2), so it detects that change and no other. The family Q<sub>s</sub> = (x², 2xy + sy²) shows it: for s ≠ 0 the set is compact and connected by §4; at s = 0 the discriminant vanishes and the set becomes the Jordan-block set. Among regular B the discriminant is a nonzero number and carries no further information about topology.

**Does tensor capacity provide escape bounds?** Partly. For a 2 × 2 × 2 tensor the capacity of Volume II is 2√|Δ|, so capacity is positive exactly when B is regular, exactly when an escape radius exists. But capacity is invariant under separate changes of basis of determinant one, and conjugating Q by diag(t, 1/t) stretches M<sub>B</sub> without bound while leaving the capacity alone. So capacity cannot bound the escape radius in given coordinates. The quantity that does is κ, with radius 2/κ. A reasonable conjecture is that the best κ over all coordinates is bounded above by a constant times the square root of the capacity; I have not proved it.

**Which transformations preserve the boundary?** A linear map g applied to all three slots together, B<sup>g</sup>(v, w) = g⁻¹B(gv, gw), carries M<sub>B</sub> to g⁻¹M<sub>B</sub>, and scaling B by λ scales M<sub>B</sub> by 1/λ. Those are the changes that preserve the set up to a linear image, and the linear symmetries of B act on M<sub>B</sub> itself; for the product, swapping the coordinates. Independent changes in the three slots do not preserve it.

**What happens over the p-adic numbers?** If Q has coefficients that are p-adic integers and |Q(v)| = |v|² for all v (good reduction, which holds when the resultant of q<sub>1</sub>, q<sub>2</sub> is a unit), then M<sub>B</sub> is exactly the unit ball: for |c| ≤ 1 the orbit stays in it, and for |c| > 1 the sizes square at every step. So at all but finitely many primes the set is a ball, the same for every such B, and all the structure is at the real place and at the primes dividing the resultant. With the remark in §1, the p-adic picture is uniformly simpler than the complex one, which is the pattern of the first two volumes.

### 7. What I would do next

1. Decide the case Q = (y², x²). The set is the biquadratic connectedness locus (§8). The literature searched does not say whether it is connected. Either find the statement, in Winters or in Inou and Kiwi, or carry the Branner and Hubbard argument over to this family.
2. Look for a certified split of a K<sub>n</sub>, guided by Proposition 3, across the two-parameter family of B.
3. Prove or refute the conjecture relating the best κ to capacity.

### 8. Literature on the case Q = (y², x²) (searched 18 December)

**The set has a name.** With c = (a, b), the second iterate of the map decouples, and M<sub>B</sub> is the set of (a, b) for which both critical orbits of the quartic (z² + b)² + a are bounded. That is the **connectedness locus of the biquadratic family**, written C(2 × 2) in the literature on straightening maps.

| Source | What it says | How I know |
|---|---|---|
| Milnor, [Remarks on iterated cubic maps](https://arxiv.org/abs/math/9201273) (1990), §2 | Introduces "biquadratic" maps, compositions of two quadratic maps, as the universal model for cubic maps of bitransitive type. In the real (c<sub>1</sub>, c<sub>2</sub>)-plane the family draws a "swallow", whose central body is the connectedness locus. Cites Winters, *Of tricorns and biquadratics*, in preparation | Read in full by a reading agent, with quotations |
| The same, §3 | For **cubic** polynomials, Branner and Hubbard show the connectedness locus is compact and connected with connected complement, and more precisely cellular: an intersection of nested closed 4-dimensional discs. The corresponding statement in higher degree is credited to Lavaurs | Same |
| Inou, [Combinatorics and topology of straightening maps II](https://arxiv.org/abs/0903.4289), §1 | Defines C(2 × 2) and names it as the target of straightening maps of bitransitive type | Sections 1 to 9 read by a reading agent; the last sections and the bibliography were not reached |
| Danca, Bourke and Kuznetsov, [Graphical exploration of the connectivity sets of alternated Julia sets](https://arxiv.org/abs/1810.06982) (2018) | Studies the same four-dimensional set through the alternation of z² + c<sub>1</sub> and z² + c<sub>2</sub>, by pictures. Reports apparently separate "parts" and "spots" and expects that finer sampling would show them linked. States that the pictures do not replace a proof | Read in full by a reading agent |
| A paper in the International Journal of Bifurcation and Chaos (2007) | A precise description of the locus for **real** parameters | Search summary only; not read |

**What was not found.** No source read states that the complex biquadratic connectedness locus is connected, as a theorem, a conjecture or a remark. Milnor does not address it; Inou, in the parts read, does not; Danca and co-authors expect it from pictures. Five searches and three papers; this is not a comprehensive search, and Winters's paper and the work of Inou and Kiwi on straightening maps are the places most likely to contain it.

**One correction to a search summary.** A search result attributed to this family the statement that its real connectedness locus is the square [−2, 1/4] × [−2, 1/4]. On reading, Milnor says that of the *product* configuration, two independent quadratic maps, not of the biquadratic family.

**Why I expect it to be true, and what a proof would need.** The Branner and Hubbard argument for cubics rests on a deformation, stretching, which acts on the polynomials with an escaping critical point and scales the escape rate. The biquadratic family is closed under it: a polynomial of the form (z² + b)² + a is even, the deformation can be taken to respect the symmetry z ↦ −z, and an even monic centred quartic z⁴ + pz² + q is again of that form. If the rest of their argument carries over, the sets where the larger of the two critical escape rates is at most r are nested closed 4-dimensional discs, and their intersection is connected. I have not checked the two analytic steps this needs, continuity of stretching on this family and the shape of the level sets near infinity, so this is a programme and not a proof.

**The degeneration from D to W (19 December).** [[From D to W how the parameter set degenerates]] works out what happens to the set as a regular tensor tends to one of type W: it converges to the Mandelbrot set times a plane, the set at the limit is smaller, and a number β decides by how much.

**The wider picture (19 December).** [[Four ways to iterate a tensor]] places this page beside three other kinds of iteration and lists the literature found for each.

**A proposed proof (19 December).** [[A proof that the biquadratic locus is connected]] argues that the set for Q = (y², x²) is connected. Unreviewed.

**A sharper search (19 December).** [[Searching for a disconnected approximation]] replaces the grid count of §5 with a test that follows curves inside K<sub>n</sub>. It finds K<sub>n</sub> connected for n ≤ 6 for both open maps of the table in §5.

**Background.** [[The dynamics toolkit]] explains the terms used in this section and the next page.

**Continued (later on 18 December).** [[Is the biquadratic locus connected]] takes this further: Inou and Kiwi's first paper and two papers on stretching were read, a reduction is proved, and the sentence above is corrected. In short: connectedness follows if stretching is continuous on the escape locus; that continuity is proved wherever the filled Julia set has zero area; the rest is open. Winters's thesis could not be obtained.

The grid count of §5 and the pictures of Danca and co-authors agree: one large body, with specks that both attribute to resolution.

### Reproduce the grid count

Needs NumPy; about eight seconds.

~~~python
"""Count connected components of the approximating sets K_n of M_B on a 4-dimensional grid.
K_n = {c in C^2 : |P_k(c)| <= R for k <= n}, P_1 = c, P_{k+1} = Q(P_k) + c. Evidence only: a grid cannot prove connectedness."""
import numpy as np, sys
from collections import deque
def kappa(Q, m=4000):
    best = 1e9
    for th in np.linspace(0, np.pi/2, 60):
        ph = np.linspace(0, 2*np.pi, m)
        x = np.cos(th)*np.ones_like(ph)*(1+0j); y = np.sin(th)*np.exp(1j*ph)
        u, v = Q(x, y); best = min(best, float(np.sqrt(np.abs(u)**2 + np.abs(v)**2).min()))
    return best
def components(mask):
    N = mask.shape[0]; idx = np.flatnonzero(mask); pos = {int(i): k for k, i in enumerate(idx)}
    seen = np.zeros(len(idx), bool); strides = [N**3, N**2, N, 1]; comps = []
    for s in range(len(idx)):
        if seen[s]: continue
        seen[s] = True; dq = deque([int(idx[s])]); size = 0
        while dq:
            i = dq.popleft(); size += 1
            c = [(i // st) % N for st in strides]
            for d, st in enumerate(strides):
                for sg in (-1, 1):
                    if 0 <= c[d] + sg < N:
                        j = pos.get(i + sg*st)
                        if j is not None and not seen[j]: seen[j] = True; dq.append(i + sg*st)
        comps.append(size)
    return sorted(comps, reverse=True)
def study(name, Q, N=45, nmax=7):
    k = kappa(Q); R = 2.0/k; L = R*1.02
    g = np.linspace(-L, L, N); out = []
    masks = [np.ones((N, N, N, N), bool) for _ in range(nmax)]
    for i, ar in enumerate(g):
        A = (ar + 1j*g[:, None, None]) + 0*g[None, :, None] + 0j*g[None, None, :]
        Bc = (g[None, :, None] + 1j*g[None, None, :]) + 0*A
        x, y = A.copy(), Bc.copy(); ok = np.ones(A.shape, bool)
        for n in range(nmax):
            with np.errstate(over='ignore', invalid='ignore'):
                ok &= (np.abs(x)**2 + np.abs(y)**2 <= R*R)
                masks[n][i] = ok
                u, v = Q(x, y); x, y = u + A, v + Bc
    print('%s | regularity constant kappa %.4f, escape radius %.3f, grid %d^4 on [-%.2f, %.2f]' % (name, k, R, N, L, L))
    for n in range(1, nmax):
        comps = components(masks[n])
        print('   n=%d  points %7d  components %d  largest %s' % (n+1, int(masks[n].sum()), len(comps), comps[:4]))
study('product (x^2, y^2)', lambda x, y: (x*x, y*y))
study('swap (y^2, x^2)', lambda x, y: (y*y, x*x))
study('triangular (x^2, y^2 + 3x^2)', lambda x, y: (x*x, y*y + 3*x*x))
study('generic (x^2 + 0.3y^2, y^2 + 0.5xy)', lambda x, y: (x*x + 0.3*y*y, y*y + 0.5*x*y))
~~~
