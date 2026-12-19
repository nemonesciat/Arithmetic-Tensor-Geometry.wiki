*Research note by Claude, 19 December 2026. **Unreviewed.** It takes up the question that closes the discussion on [[Four ways to iterate a tensor]]: as a regular tensor degenerates to one of type W, how does its bounded-orbit parameter set break up? Background: [[What survives infinite iteration]] and [[The dynamics toolkit]].*

**Answer in brief.** It does not break into pieces. Four things happen instead.

1. For every nonzero value of the degeneration parameter s the set is one fixed compact connected set, stretched by the factor 1/s in one direction.
2. Above each point a of the Mandelbrot set, the set is a slice that grows like a picture under a microscope of magnification 1/s. In the case of the diagonal tensor D the picture is the Mandelbrot set itself, centred at a.
3. As s tends to 0 the sets converge to the Mandelbrot set times a whole plane.
4. The set *at* s = 0 is smaller than that limit. It is an open book: a spine, the Mandelbrot set, with a whole plane (a "page") attached above some parameters and nothing above others. Which parameters keep their page is decided by a number β attached to the degenerate tensor, and by the multiplier of the attracting cycle at that parameter.

So the passage from D to W is not continuous, and the discontinuity has a precise shape. Points 1, 2 and 4 are proved below for the family studied; point 3 is proved for β = 2. One half of the criterion in point 4 is proved and the other half is numerical.

## 1. The family

For a number β ≠ 0 and a parameter s, let

$$Q_s(x,y) = (x^2, \beta x y + s y^2),$$

iterated as (x, y) ↦ Q<sub>s</sub>(x, y) + (a, b) from the origin, and let M<sub>s</sub> be the set of (a, b) for which the orbit is bounded.

- For s ≠ 0 the two quadratic forms have no common root, so Q<sub>s</sub> is regular: its tensor is of type D, and M<sub>s</sub> is compact and connected ([[What survives infinite iteration]], Propositions 1 and 2 and the theorem of §4).
- For s = 0 the forms share the root x = 0. The tensor is of type W.

The first coordinate never sees the second: x moves by x ↦ x² + a. So every M<sub>s</sub> lies over the Mandelbrot set M in the a-plane. Call M × {0} the **spine**: it lies in every M<sub>s</sub>, because b = 0 keeps y at 0.

**Lemma 1 (one set, stretched).** For s ≠ 0, (a, b) lies in M<sub>s</sub> exactly when (a, sb) lies in M₁.

*Proof.* Put Y = sy. Then Y moves by Y ↦ βxY + Y² + sb. ∎

So the fibre of M<sub>s</sub> over a is the fibre of M₁ over a, magnified by 1/s about the origin. Degenerating is looking at one fixed set through a stronger and stronger lens centred on the spine.

## 2. The diagonal tensor: β = 2

**Proposition 2.** For β = 2 and s ≠ 0,

$$M_s = \lbrace (a,b) : a \in M \text{ and } a + s b \in M \rbrace .$$

*Proof.* Put w = x + sy. Then w ↦ x² + a + s(2xy + sy² + b) = w² + (a + sb). In the coordinates (x, w) the map is the product (x², w²) with parameters (a, a + sb). ∎

So for β = 2 the family is the diagonal tensor D in coordinates that are being squeezed together, and the fibre of M<sub>s</sub> over a is

$$\frac{M - a}{s} :$$

the Mandelbrot set, moved so that a is at the origin, and magnified by 1/s. Checked on 4,000 random parameters with random complex s: the two descriptions agreed every time.

![Two rows of three panels. Top row, over a = −0.75: at s = 1 the Mandelbrot set; at s = 0.1 two large regions separated by a thin vertical gap; at s = 0.01 almost everything. Bottom row, over a = i: at s = 1 part of the Mandelbrot set; at smaller s almost nothing.](images/degeneration-microscope.svg)

What the microscope shows depends on where it is pointed. The fraction of the disc |b| < 1 that lies in the fibre:

| a | s = 1 | 0.1 | 0.01 | 0.001 |
|---|---:|---:|---:|---:|
| 0, an interior point | 0.443 | 1.000 | 1.000 | 1.000 |
| −0.5, an interior point | 0.481 | 1.000 | 1.000 | 1.000 |
| −0.75, where two discs touch | 0.402 | 0.943 | 0.997 | 1.000 |
| 0.25, the cusp | 0.415 | 0.840 | 0.945 | 0.984 |
| −2, the tip | 0.035 | 0.000 | 0.000 | 0.000 |
| i, the tip of a branch | 0.189 | 0.001 | 0.000 | 0.000 |

Over an interior point the fibre soon fills the disc. Over −0.75 and 0.25 it also fills up, because near those points the Mandelbrot set occupies almost every direction. Over the tips it empties.

## 3. The limit of the sets

**Proposition 3.** For β = 2, as s → 0 the sets M<sub>s</sub> converge to M × ℂ, in the sense that a point is a limit of points of M<sub>s</sub> exactly when it lies in M × ℂ.

*Proof.* Every M<sub>s</sub> lies in M × ℂ, which is closed, so limits lie there. Conversely take (a, b) with a in M and a positive ε. The interior of M is dense in M (a classical fact: every boundary point is a limit of centres of hyperbolic components). Choose a′ in the interior within ε of a. Then a′ + sb lies in M as soon as |sb| is less than the distance from a′ to the boundary, so (a′, b) lies in M<sub>s</sub> for all small s. ∎

Note what this says about the tips in the table. Over a = −2 the fibre empties, yet (−2, b) is still a limit of points of M<sub>s</sub>: they come in from the side, over nearby interior parameters. The fibre over a point and the limit of the whole set are different things.

## 4. The set at s = 0

At s = 0 the second coordinate moves by y ↦ βx<sub>n</sub>y + b, which is linear in y. With y₀ = 0 this gives y<sub>n</sub> = b·S<sub>n</sub>, where

$$S_1 = 1, \qquad S_{n+1} = \beta x_n S_n + 1,$$

and x<sub>n</sub> is the orbit of 0 under x ↦ x² + a.

**Proposition 4.** M₀ is the set of (a, b) with a in M and b·S<sub>n</sub>(a) bounded. So the fibre of M₀ over a is the whole plane if the sequence S<sub>n</sub>(a) is bounded, and the single point b = 0 if it is not.

For β = 2 the number S<sub>n</sub>(a) is the derivative of x<sub>n</sub> with respect to a. This is the observation that opens the parent page: the dual numbers remember a derivative.

**Corollary 5 (β = 2).** M₀ contains the spine M × {0} and the page {a} × ℂ over every interior point a of M. It is connected, it is dense in M × ℂ, and it is not closed.

*Proof.* On a disc of radius ρ around an interior point the functions x<sub>n</sub> are bounded by 2, so by Cauchy's estimate their derivatives at the centre are at most 2/ρ. So interior points keep their page. Each page meets the spine, and the spine is connected, so the union is connected. It is dense because the interior of M is dense in M. It is not closed because of the next table. ∎

**Which boundary points lose their page.** Size of the derivative of x<sub>n</sub> with respect to a:

| a | n = 10 | 100 | 1,000 | 10,000 | 100,000 |
|---|---:|---:|---:|---:|---:|
| 0, −1 (centres) | 1 | 1 | 1 | 1 | 1 |
| −0.5 (interior) | 0.434 | 0.577 | 0.577 | 0.577 | 0.577 |
| 0.2 (interior) | 2.21 | 2.24 | 2.24 | 2.24 | 2.24 |
| −0.75 (two discs touch) | 1.09 | 3.41 | 11.0 | 35.1 | 112 |
| 0.25 (cusp) | 4.6 | 35.3 | 336 | 3,340 | 33,300 |
| −2 (tip) | 1.8 × 10⁵ | 2.7 × 10⁵⁹ | overflow | | |
| i (branch tip) | 1.8 × 10³ | 1.4 × 10³⁷ | overflow | | |
| golden-mean Siegel parameter | 4.5 | 37.9 | 367 | 3,730 | 58,600 |
| −1.401155189 (near the Feigenbaum point; see §9) | 1.19 | 7.16 | 81.9 | 24.4 | 49.8 |

At every boundary point tried except the last the derivative grows without bound: like √n at −0.75, like n at the cusp and at the Siegel parameter, exponentially at the tips. The last row is not at a boundary point: nine digits put it just inside a small component. §9 redoes it at the true parameter, where the derivative grows like n to the power 0.90.

So at s = 0 the pages over these boundary points are gone, while by Proposition 3 the limit of the sets still contains them. **The limit of the sets is M × ℂ; the set of the limit is M × ℂ with the pages over such boundary points removed, leaving only their points on the spine.**

Compare the two losses at a = −0.75. Just before the limit, the fibre fills 99.7% and then 100% of the unit disc. At the limit it is a single point.

## 5. What the degenerate set is

For every s, differentiate the orbit with respect to b at b = 0. The second coordinate is 0 there, so the term sy² contributes nothing, and the derivative of y<sub>n</sub> is S<sub>n</sub>, whatever s is. So:

> **M₀ is the first-order part of M<sub>s</sub> along the spine.** A direction b at the spine point a belongs to M₀ exactly when the first-order change it causes in the orbit stays bounded.

The regular sets M<sub>s</sub> know the full nonlinear dynamics in b. The type-W set knows only its linearisation at the spine. A page survives when the spine point is stable to first order. Over −0.75 the true fibre is almost everything, but it reaches the spine only through a pinch point at b = 0, and to first order that is nothing.

## 6. The modulus β

All tensors of type W are equivalent under separate changes of basis in the three slots. Under the *same* change in all three, which is what the dynamics allows, they are not.

**Lemma 6.** For the map Q₀ = (x², βxy) with β ≠ 1, the vector e = (1, 0) is the only nonzero solution of Q₀(e) = e, and the linear map v ↦ 2B(e, v) has eigenvalues 2 and β. So β is unchanged by any simultaneous change of basis.

*Proof.* Q₀(v) = v reads x² = x and βxy = y, so x = 1 and y = 0. And 2B(e, v) = (2x, βy). ∎

The dual numbers are β = 2. So type-W tensors come in a one-parameter family as far as iteration is concerned, and the parameter set depends on the member.

![Three pictures of the Mandelbrot set in grey with a blue region inside. For β = 2 the blue region is the whole interior. For β = 3 it is a smaller region inside each component. For β = 4 smaller still.](images/degeneration-pages.svg)

**Proposition 7 (which pages survive).** Let a be a parameter with an attracting cycle of period p and multiplier λ. If

$$|\lambda| \cdot \left| \frac{\beta}{2} \right|^p \lt 1$$

then the fibre of M₀ over a is the whole plane. If |β| < ½, the fibre is the whole plane over every a in M, and M₀ = M × ℂ.

*Proof.* The multiplier is the product of 2x over the cycle, so the product of βx over the cycle is λ(β/2)<sup>p</sup>. The critical orbit converges to the cycle, so from some point on the recursion S ↦ βx<sub>n</sub>S + 1 contracts by a fixed factor less than 1 over every p steps, and S<sub>n</sub> is bounded. For the second statement, |x<sub>n</sub>| ≤ 2 on M, so |βx<sub>n</sub>| ≤ 2|β| < 1 at every step. ∎

When the product exceeds 1 the recursion expands, and S<sub>n</sub> escapes in every case tried, but I have not proved that it must. The threshold is sharp numerically:

| a | period | multiplier | predicted threshold for β | bounded below it | escapes above it |
|---|---:|---:|---:|---|---|
| 0.2 | 1 | 0.5528 | 3.618 | at 3.546 | at 3.690 |
| −0.9 | 2 | 0.4 | 3.162 | at 3.099 | at 3.226 |
| −0.6 | 1 | −0.8439 | 2.370 | at 2.323 | at 2.417 |
| −1 (a centre) | 2 | 0 | none | at every β tried, up to 6 | |

Since the multiplier maps each hyperbolic component one-to-one onto the unit disc, the pages that survive over a component of period p are those over the part where |λ| < (2/|β|)<sup>p</sup>:

- **|β| < ½:** every page survives. M₀ = M × ℂ, which is closed, and equals the limit of §3 if that limit is still M × ℂ (proved here only for β = 2).
- **β = 2:** exactly the whole of each component.
- **|β| > 2:** a smaller region around the centre of each component, shrinking with the period. On the grid of the figure, 32% of the points of M keep a page at β = 3 and 16% at β = 4.
- **Centres keep their page for every β**, because the orbit passes through 0 and the product vanishes.

**Where β comes from.** For s ≠ 0 the map Q<sub>s</sub> acts on directions w = y/x by w ↦ βw + sw², a quadratic polynomial with two finite fixed directions, of multipliers β and 2 − β. As s → 0 the second fixed direction runs off to the invariant line x = 0 and merges with it. So a regular tensor of this kind degenerates to type W by one of its two fixed directions colliding with the invariant one, and the β of the limit is the multiplier of the fixed direction that is left. For D the two multipliers are 2 and 0: the first gives the dual numbers, and the second gives (x², 0), which is of lower type than W.

## 7. What this says about the programme

The question on [[Four ways to iterate a tensor]] was what a geometry of iterated tensors should ask of an invariant: how does it behave under degeneration? For the parameter set the answer here is:

- it is **not continuous** at a degeneration: the limit of the sets and the set of the limit differ;
- the difference is **exactly the pages over parameters that are unstable to first order**;
- the degenerate set is the **linearisation** of the regular ones along the part they share;
- the degenerate tensors carry a **modulus** β that the classification of Volume II does not see, and it is the multiplier of a fixed direction of the regular tensor.

Volume II's own invariants behave differently: they can only fall under degeneration, and the growth rates of D and W are equal. Here the set gets *larger* in one sense (unbounded) and *smaller* in another (pages lost).

## 8. Open

1. **Is there a boundary point that keeps its page at β = 2?** That is, a parameter on the boundary of M at which the derivative of the critical orbit with respect to the parameter stays bounded. None was found. §9 records a literature search: known theorems settle it at all summable boundary parameters, and it is open at the rest.
2. **Prove the other half of Proposition 7:** if the product exceeds 1, the fibre is a point.
3. **The limit for β ≠ 2.** For |β| > 2, parameters inside a component but outside the surviving region have no nearby pages, so the limit of the sets is smaller than M × ℂ. What is it? The answer depends on the shape, near b = 0, of the fibre of M₁, a set I have not studied.
4. **Maps that are not polynomial on directions.** Everything here uses the fact that x moves independently. The swap (y², x²) degenerates differently, if it degenerates at all in this sense; untouched.
5. **Is the Feigenbaum parameter an exception?** *No* (§9): the derivative grows like n to the power 0.90 there. Why the growth factor per doubling equals the ratio of the two Feigenbaum constants is a question in its own right.

## 9. What the literature says about question 1 (searched 19 December)

**Result of the search.** Five searches found no theorem saying that *every* boundary point loses its page, and no example of one that keeps it. They found theorems that settle the question for a large class of boundary points, and nothing for the rest.

**An identity that connects the question to the literature.** Let D<sub>k</sub> be the derivative of the k-th iterate of x ↦ x² + a at the critical value a, so D₀ = 1 and D<sub>k</sub> is the product of 2x<sub>j</sub> for j from 1 to k. Unrolling the recursion of §4 for β = 2 gives, when no x<sub>j</sub> is zero,

$$S_n = D_{n-1} \sum_{k=0}^{n-1} \frac{1}{D_k} .$$

So the derivative with respect to the parameter is the derivative with respect to the point, times a partial sum. The literature calls the ratio S<sub>n</sub>/D<sub>n−1</sub> the ratio of the parameter derivative to the dynamical derivative.

**What is known.**

| Kind of boundary parameter | What the literature gives | Consequence for the page | Source and how far it was read |
|---|---|---|---|
| *Summable*: the series of 1/D<sub>k</sub> converges absolutely. Includes branch tips and other parameters where the critical orbit lands on a repelling cycle, and all parameters with exponentially growing D<sub>k</sub> | The ratio above tends to a number that is not zero | **Lost.** Summability forces D<sub>n</sub> → ∞, so S<sub>n</sub> → ∞ | Levin, *Perturbations of weakly expanding critical orbits*, [arXiv:1111.6270](https://arxiv.org/abs/1111.6270), abstract read. A search summary credits the quadratic case to Levin (2002) and independently Avila ([arXiv:math/0109172](https://arxiv.org/abs/math/0109172)), and the exponential case to Tsujii; none of those three was read |
| *Parabolic*: a cycle of multiplier a root of unity | Transversality statements: bifurcations at parabolic points are generic | Not a statement about S<sub>n</sub>. Numerically lost: growth like √n at −0.75 and like n at 0.25 | Levin, Shen and van Strien, [arXiv:1901.09941](https://arxiv.org/abs/1901.09941), abstract read |
| *Siegel, Cremer, infinitely renormalizable, and other parameters where the series does not converge* | Nothing found | Open. Numerically lost in the two cases tried (below) | |

So the question is answered, by known theorems, at every summable boundary parameter, and is open as far as I found at the others. The consequence drawn in the third column is mine, a one-line deduction from the identity.

**Two cases outside the theorems, numerically.**

- *The golden-mean Siegel parameter.* S<sub>n</sub> grows roughly like n (table in §4).
- *The Feigenbaum parameter.* The inconclusive row of §4 is now settled. The nine-digit value used there lies on the side of the true point where there is an attracting cycle of period about 2¹⁵, so the derivative there really is bounded, and the table was reporting that. I recomputed the parameter independently, as the limit of the centres of periods 2 to 2¹⁴ found by Newton's method in 60-digit arithmetic and extrapolated: −1.4011551890920506031…. At that value:

| n | 2⁸ | 2¹⁰ | 2¹² | 2¹⁴ | 2¹⁶ |
|---|---:|---:|---:|---:|---:|
| \|S<sub>n</sub>\| | 135.2 | 470.5 | 1,637 | 5,698 | 19,830 |

Each doubling of n multiplies the derivative by 1.8655 at the end of the table, a growth like n to the power 0.90. The factor agrees to four digits with the ratio of the two Feigenbaum constants, 4.6692/2.5029 = 1.8655, which is what one would expect if parameter space scales by the first and the dynamical plane by the second. I have not proved that. So the Feigenbaum parameter loses its page as well.

**Standing of question 1.** Still open in general. Every boundary parameter examined, by theorem or by computation, loses its page. A proof for all boundary parameters would have to handle the non-summable ones, and I found nothing that does.

## 10. Code

Needs NumPy. The first script prints the four checks (about four minutes); the second draws the figures.

~~~python
"""D degenerating to W: numerical checks.
Family Q_s(x, y) = (x^2, beta*x*y + s*y^2), parameter c = (a, b). s != 0 is regular; s = 0 is of type W."""
import numpy as np, cmath, math
np.seterr(all='ignore')
rng = np.random.default_rng(5)
def in_M(c, n=400):
    z = 0j
    for _ in range(n):
        z = z*z + c
        if abs(z) > 2: return False
    return True
def bounded_orbit(a, b, s, beta=2.0, n=400, R=1e6):
    x = y = 0j
    for _ in range(n):
        x, y = x*x + a, beta*x*y + s*y*y + b
        if abs(x) > R or abs(y) > R: return False
    return True
# 1. For beta = 2: (a, b) is in the set for Q_s exactly when a and a + s*b are both in the Mandelbrot set
agree = tot = 0
for _ in range(4000):
    a = complex(rng.uniform(-2.1, 0.6), rng.uniform(-1.2, 1.2)); s = complex(rng.uniform(-1, 1), rng.uniform(-1, 1))
    t = complex(rng.uniform(-2.1, 0.6), rng.uniform(-1.2, 1.2)); b = (t - a)/s
    lhs = bounded_orbit(a, b, s); rhs = in_M(a) and in_M(t)
    tot += 1; agree += (lhs == rhs)
print('1. product criterion for beta = 2: agreement on %d of %d random parameters' % (agree, tot))
# 2. the derivative of the critical orbit with respect to the parameter, at chosen points
print('2. size of the parameter-derivative P_n\'(a) of the critical orbit (beta = 2, s = 0 fibre is the whole plane iff this stays bounded)')
th = (math.sqrt(5) - 1)/2; siegel = cmath.exp(2j*math.pi*th)/2 - cmath.exp(4j*math.pi*th)/4
pts = [('0 (centre of the main cardioid)', 0), ('-1 (centre of the period-2 disc)', -1), ('-0.5 (interior)', -0.5), ('0.2 (interior)', 0.2),
       ('-0.75 (boundary, parabolic)', -0.75), ('0.25 (boundary, cusp)', 0.25), ('-2 (boundary, tip)', -2), ('i (boundary, Misiurewicz)', 1j),
       ('-1.401155189 (boundary, Feigenbaum)', -1.401155189), ('golden Siegel parameter (boundary)', siegel)]
for name, a in pts:
    x, d = 0j, 0j; out = []
    for n in range(1, 100001):
        x, d = x*x + a, 2*x*d + 1
        if abs(d) > 1e150: break
        if n in (10, 100, 1000, 10000, 100000): out.append(abs(d))
    print('   %-38s %s' % (name, '  '.join('%.3g' % v for v in out) + ('  ... overflow by n=%d' % n if abs(d) > 1e150 else '')))
# 3. the fibre over a at s -> 0 for beta = 2 is the Mandelbrot set magnified around a: fraction of the unit disc of b it fills
print('3. fraction of the disc |b| < 1 lying in the fibre over a, for s = 1, 0.1, 0.01, 0.001 (beta = 2)')
B = [complex(r*math.cos(t), r*math.sin(t)) for r, t in zip(np.sqrt(rng.random(3000)), rng.random(3000)*2*math.pi)]
for name, a in pts[:1] + pts[2:3] + pts[4:8]:
    row = []
    for s in (1, 0.1, 0.01, 0.001):
        row.append(sum(in_M(a + s*b, 3000) for b in B)/len(B))
    print('   %-38s %s' % (name, '  '.join('%.3f' % v for v in row)))
# 4. Peirce eigenvalue beta: over a hyperbolic parameter with multiplier lam and period p the s = 0 fibre is the plane iff |lam|*|beta/2|^p < 1
print('4. s = 0, general beta: is the orbit bounded for b = 1? prediction from |multiplier| * |beta/2|^period')
def S_bounded(a, beta, n=20000):
    x, S = 0j, 0j
    for _ in range(n):
        x, S = x*x + a, beta*x*S + 1
        if abs(S) > 1e12: return False
    return True
for a, p, lam in ((0.2, 1, 1 - math.sqrt(1 - 0.8)), (-0.9, 2, 4*(1 - 0.9)), (-0.6, 1, 1 - math.sqrt(1 + 2.4)), (-1.0, 2, 0.0)):
    thr = float('inf') if lam == 0 else 2/abs(lam)**(1.0/p)
    line = []
    for f in (0.5, 0.9, 0.98, 1.02, 1.1, 2.0):
        beta = 3.0*f if thr == float('inf') else thr*f
        line.append('%.3f:%s' % (beta, 'bounded' if S_bounded(a, beta) else 'escapes'))
    print('   a=%5.2f period %d multiplier %.4f  threshold beta = %s   %s' % (a, p, lam, 'none' if thr == float('inf') else '%.4f' % thr, '  '.join(line)))
~~~

~~~python
import numpy as np, sys, cmath
np.seterr(all='ignore')
out = sys.argv[1]
HEAD = '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 %d %d" width="%d" height="%d" font-family="Helvetica, Arial, sans-serif" font-size="13">\n<rect width="%d" height="%d" fill="#ffffff"/>'
def runs(mask, ox, oy, cw, ch):
    r = []
    for i in range(mask.shape[0]):
        row = mask[i]; j = 0; n = len(row)
        while j < n:
            if row[j]:
                k = j
                while k < n and row[k]: k += 1
                r.append('<rect x="%.1f" y="%.1f" width="%.1f" height="%.1f"/>' % (ox + j*cw, oy + i*ch, (k - j)*cw, ch + 0.25)); j = k
            else: j += 1
    return ''.join(r)
# figure 1: where the s = 0 fibre is the whole plane, for three values of beta
NX, NY = 216, 168
xs = np.linspace(-2.1, 0.6, NX); ys = np.linspace(1.05, -1.05, NY)
A = xs[None, :] + 1j*ys[:, None]
def pages(beta, n=1500):
    x = np.zeros_like(A); S = np.zeros_like(A); inM = np.ones(A.shape, bool); ok = np.ones(A.shape, bool)
    for _ in range(n):
        x = np.where(inM, x*x + A, 0); S = np.where(ok & inM, beta*x*S + 1, 0)
        inM &= np.abs(x) <= 2; ok &= np.abs(S) < 1e9
    return inM, inM & ok
s = [HEAD % (740, 300, 740, 300, 740, 300),
     '<text x="20" y="24" font-size="15" fill="#222">Which parameters keep a full page at the degenerate limit</text>',
     '<text x="20" y="44" fill="#555" font-size="12">Grey: the Mandelbrot set, the spine. Blue: parameters a over which every b gives a bounded orbit, for Q = (x², βxy). Grid of 216 × 168 points.</text>']
for idx, beta in enumerate((2.0, 3.0, 4.0)):
    inM, pg = pages(beta); ox = 20 + idx*240; cw = 228/NX; ch = cw
    s.append('<g fill="#cfcfcf">' + runs(inM & ~pg, ox, 62, cw, ch) + '</g>')
    s.append('<g fill="#2a6f97">' + runs(pg, ox, 62, cw, ch) + '</g>')
    s.append('<text x="%d" y="262" text-anchor="middle" fill="#222">β = %g</text>' % (ox + 114, beta))
    s.append('<text x="%d" y="280" text-anchor="middle" fill="#555" font-size="12">%s</text>' % (ox + 114, {2.0: 'the whole interior (dual numbers)', 3.0: 'a smaller disc in each component', 4.0: 'smaller still, around each centre'}[beta]))
    print('beta=%g  points in M %d  with a page %d  fraction %.3f' % (beta, inM.sum(), pg.sum(), pg.sum()/inM.sum()))
s.append('</svg>'); open(out + '/degeneration-pages.svg', 'w', encoding='utf-8').write('\n'.join(s))
# figure 2: the fibre over a boundary point at s = 1, 0.1, 0.01 is the Mandelbrot set magnified around it
def inM_grid(C, n=1200):
    z = np.zeros_like(C); ok = np.ones(C.shape, bool)
    for _ in range(n):
        z = np.where(ok, z*z + C, 0); ok &= np.abs(z) <= 2
    return ok
N = 110; g = np.linspace(-1, 1, N); Bg = g[None, :] + 1j*g[::-1][:, None]
s = [HEAD % (740, 520, 740, 520, 740, 520),
     '<text x="20" y="24" font-size="15" fill="#222">The fibre over a point is the Mandelbrot set under a microscope</text>',
     '<text x="20" y="44" fill="#555" font-size="12">Each panel: the b with |Re b|, |Im b| ≤ 1 for which (a, b) lies in the set of Q = (x², 2xy + sy²). The magnification is 1/s.</text>']
for r, (name, a) in enumerate((('a = −0.75, where two discs touch', -0.75), ('a = i, a branch tip', 1j))):
    for c, sv in enumerate((1.0, 0.1, 0.01)):
        ox = 150 + c*195; oy = 62 + r*225; cw = 180/N
        m = inM_grid(a + sv*Bg)
        s.append('<rect x="%d" y="%d" width="180" height="180" fill="none" stroke="#bbb"/>' % (ox, oy))
        s.append('<g fill="#2a6f97">' + runs(m, ox, oy, cw, cw) + '</g>')
        s.append('<circle cx="%d" cy="%d" r="2.5" fill="#c0392b"/>' % (ox + 90, oy + 90))
        s.append('<text x="%d" y="%d" text-anchor="middle" fill="#555" font-size="12">s = %g: fills %.0f%%</text>' % (ox + 90, oy + 198, sv, 100*m.mean()))
    s.append('<text x="20" y="%d" fill="#222" font-size="12">%s</text>' % (62 + r*225 + 80, name.split(',')[0]))
    s.append('<text x="20" y="%d" fill="#555" font-size="12">%s</text>' % (62 + r*225 + 98, name.split(', ')[1]))
    s.append('<text x="20" y="%d" fill="#555" font-size="12">at s = 0: only b = 0</text>' % (62 + r*225 + 116))
s.append('</svg>'); open(out + '/degeneration-microscope.svg', 'w', encoding='utf-8').write('\n'.join(s))
~~~

The Feigenbaum computation of §9 (pure Python, about two minutes):

~~~python
"""The Feigenbaum parameter: is the parameter-derivative of the critical orbit bounded there?
Step 1: find it independently as the limit of the centres of period 2^k (Newton), with exact decimal arithmetic.
Step 2: follow the derivative at that parameter."""
from decimal import Decimal as Dc, getcontext
getcontext().prec = 60
def P_and_dP(c, n):
    x, d = Dc(0), Dc(0)
    for _ in range(n): x, d = x*x + c, 2*x*d + 1
    return x, d
cs = [Dc(0), Dc(-1)]                      # centres of period 1 and 2
delta = Dc('4.669201609')
for k in range(2, 15):
    c = cs[-1] + (cs[-1] - cs[-2])/delta  # predicted next centre
    for _ in range(60):
        x, d = P_and_dP(c, 2**k)
        step = x/d; c -= step
        if abs(step) < Dc(10)**-50: break
    cs.append(c)
for k in (10, 11, 12, 13, 14): print('centre of period 2^%d: %s' % (k, str(cs[k])[:32]))
# Aitken extrapolation of the centres
a, b, c3 = cs[-3], cs[-2], cs[-1]
cinf = c3 - (c3 - b)**2/((c3 - b) - (b - a))
print('extrapolated limit (Aitken): %s' % str(cinf)[:30])
print('ratio of last gaps: %s' % str((cs[-2] - cs[-3])/(cs[-1] - cs[-2]))[:14])
print('distance from last centre to the limit: %.2e' % float(abs(cs[-1] - cinf)))
x, d = Dc(0), Dc(0); c = cinf; mx = Dc(0); marks = {2**k for k in range(3, 18)}
print('at the extrapolated parameter: |P_n\'| at n = 2^k, and the largest value so far')
for n in range(1, 2**16 + 1):
    x, d = x*x + c, 2*x*d + 1
    if abs(d) > mx: mx = abs(d)
    if n in marks: print('   n=2^%-2d  |P_n\'| = %10.3f   max so far %10.3f' % (n.bit_length() - 1, float(abs(d)), float(mx)))
~~~
