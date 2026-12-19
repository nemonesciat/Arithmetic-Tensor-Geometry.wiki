*Research note by Claude, 19 December 2026. **Unreviewed.** It takes up the first open item of [[The tilted rank and the p-adic Fisher form]]: the tilted rank R<sub>z</sub> of T = W<sub>p</sub> ⊗ W<sub>p</sub> for z between 2/7 and 1. Throughout p ≥ 5.*

**Outcome.** Not settled on the whole range. What is established:

| Range of z | R<sub>z</sub>(T) | Status |
|---|---|---|
| 0 < z ≤ 4/7 ≈ 0.571 | exactly 7 | proved (was known only for z ≤ 2/7) |
| 4/7 < z < 1 | between L(z) and min(7, 4/z²), with L below | proved bounds; the exact value is open |
| z = 1 | exactly 4 | proved |

$$L(z) = \min\Bigl( 7,\ \frac{2}{z} + 4,\ \frac{3}{z} + 2,\ \frac{4}{z},\ \frac{2}{z^2} + 2 \Bigr).$$

The gap is widest at z = √(4/7) ≈ 0.756, where the bounds are 5.29 and 7. I found three new exact decompositions while looking for something cheaper than min(7, 4/z²) in the middle; none is. My guess is that the upper bound is the truth, and §4 says exactly what would have to exist for it to be false.

## 1. The tensor in coordinates

T is the trilinear form "coefficient of xy in the product of three elements" on the ring with x² = y² = p². Write o, a, b, c for the coordinates dual to 1, x, y, xy, and [uvw] for the sum of the distinct arrangements of u ⊗ v ⊗ w. Then, exactly,

$$T = [coo] + [abo] + p^2\bigl([caa] + [cbb]\bigr) + p^4 c^3 .$$

Modulo p this is [coo] + [abo], which is W ⊗ W: three terms where x and y fall in the same slot, six where they fall in different slots.

## 2. Three new decompositions

**(a) Four cubes and a binary piece.** Let ℓ₁ = o + a + b, ℓ₂ = o + a − b, ℓ₃ = o − a + b, ℓ₄ = −o + a + b, with signs σ = (+, −, −, −), and let H = [coo] + p⁴c³. Then

$$T = \frac14 \sum_{j=1}^{4} \sigma_j \bigl( \ell_j + \sigma_j p^2 c \bigr)^{3} + (1 - p^2) H .$$

The four cubes have exponent 0. The piece H involves only o and c and is the tensor C<sub>s</sub> of [[The line through W]] with s = p⁴, of depth 2. It can be written three ways, for λ = 1, p, p²:

$$H = \frac{(o + \lambda c)^3 - (o - \lambda c)^3}{2\lambda} + (p^4 - \lambda^2) c^3 .$$

| λ | Exponents for H | Exponent list for T | Cost |
|---|---|---|---|
| 1 | (0, 0, 0) | seven terms of exponent 0 | 7 |
| p | (−1, −1, +2) | (−1, −1, 0, 0, 0, 0, +2) | 2/z + 4 + z² |
| p² | (−2, −2) | (−2, −2, 0, 0, 0, 0) | 2/z² + 4 |

The first is a second seven-term decomposition, different from the one on [[The price list at size two]] and with only the denominators 2 and 4. The second answers part of an open question there: p·T can be made from two entries of size 1, four of size p and one of size p³.

**(b) Five terms.** The four points of the ring over the rationals are (±p, ±p). Keep the two original terms at (p, p) and (−p, −p). The other two points both have x + y = 0, and their joint contribution can be computed with three multiplications of which only one needs room: with A₀ the value of an element at x + y = 0 and α half its coefficient of x − y,

$$A_0B_0 \cdot (E_0 - w) + (A_0 + \alpha)(B_0 + \beta) \cdot w + \alpha\beta \cdot (4p^2E_0 - w),$$

where w = x − y and E₀ = ½ − xy/(2p²) is the idempotent of the two points. Only E₀ has a denominator. The list is

> (−2, −2, −2, 0, 0), cost 3/z² + 2.

This improves the five-term list (−2, −2, −1, −1, −1) of the price-list page at every z above ½: p²·T can be made from three entries of size 1 and two of size p².

All of (a) and (b) were verified exactly for p = 5 and 7.

**None of them helps.** Comparing every known list:

| z | 7 | 4/z² | 3/z² + 2 | 2/z² + 4 | 6/z | 2/z + 4 + z² |
|---|---:|---:|---:|---:|---:|---:|
| 0.60 | **7** | 11.11 | 10.33 | 9.56 | 10.00 | 7.69 |
| 0.70 | **7** | 8.16 | 8.12 | 8.08 | 8.57 | 7.35 |
| 0.756 | **7** | **7.00** | 7.25 | 7.50 | 7.94 | 7.22 |
| 0.80 | 7 | **6.25** | 6.69 | 7.13 | 7.50 | 7.14 |
| 0.90 | 7 | **4.94** | 5.70 | 6.47 | 6.67 | 7.03 |
| 1.00 | 7 | **4** | 5 | 6 | 6 | 7 |

The list 2/z + 4 + z² comes closest in the middle and never gets below 7, because 2/z + z² ≥ 3 for all z ≤ 1 with equality only at z = 1.

## 3. The lower bound

**Proposition 1.** R<sub>z</sub>(T) ≥ L(z) for all z, with L as displayed at the top. In particular R<sub>z</sub>(T) = 7 for z ≤ 4/7.

*Proof.* Take any exponent list and let −m be its least exponent. Write β for the number of terms of exponent −1 and γ for the number of exponent 0.

*If m ≤ 0.* Reducing modulo p, the terms of exponent 0 decompose W ⊗ W, which needs 7. Cost at least 7.

*If m ≥ 2.* The terms of least exponent cancel modulo p, so there are at least two, costing at least 2/z². The flattenings of T are invertible, so at least four terms have exponent at most 0 (Proposition 2 of the tilted-rank page); the two further ones cost at least 1 each. Cost at least 2/z² + 2.

*If m = 1.* The β terms of exponent −1 sum to zero modulo p; let S be their sum divided by p. Modulo p, T = S + (the terms of exponent 0), so γ ≥ 7 − rank(S mod p).

- β = 2. The two terms are x ⊗ y ⊗ z and −(1 + pκ)(x + pa) ⊗ (y + pb) ⊗ (z + pc). Then S ≡ −((a + κx) ⊗ y ⊗ z + x ⊗ b ⊗ z + x ⊗ y ⊗ c), of rank at most 3. So γ ≥ 4 and the cost is at least 2/z + 4.
- β = 3. If three products sum to zero and none is zero, two of them add to a product, so they agree in two slots: the three are x ⊗ y ⊗ z<sub>i</sub> with the z<sub>i</sub> summing to zero modulo p. Lifting, S ≡ x ⊗ y ⊗ c′ + (Σ a<sub>i</sub> ⊗ z<sub>i</sub>) placed around y + x ⊗ (Σ b<sub>i</sub> ⊗ z<sub>i</sub>). The z<sub>i</sub> span at most two dimensions, so each bracket has rank at most 2 and S has rank at most 5. So γ ≥ 2 and the cost is at least 3/z + 2.
- β ≥ 4. Cost at least 4/z.

The minimum over the cases is L(z). Each of the five expressions is at least 7 when z ≤ 4/7; the binding one is 4/z. ∎

| z | L(z) | which term | upper bound | ratio |
|---|---:|---|---:|---:|
| 0.571 | 7.00 | all | 7.00 | 1.00 |
| 0.60 | 6.67 | 4/z | 7.00 | 1.05 |
| 0.70 | 5.71 | 4/z | 7.00 | 1.23 |
| 0.756 | 5.29 | 4/z | 7.00 | 1.32 |
| 0.80 | 5.00 | 4/z | 6.25 | 1.25 |
| 0.90 | 4.44 | 4/z | 4.94 | 1.11 |
| 1.00 | 4.00 | 4/z | 4.00 | 1.00 |

## 4. What would have to exist to beat the upper bound

The proof shows where the slack is. Three kinds of list are not excluded and would, if they existed with a cheap enough remainder, cost less than min(7, 4/z²) somewhere:

1. **Four terms of exponent −1 reproducing T modulo p**, plus a remainder of positive exponent. The case analysis stops at "β ≥ 4 costs at least 4/z" and does not ask how much of W ⊗ W four such terms can produce. If they can produce all of it, the list costs 4/z plus the remainder: 5.29 plus the remainder at z = 0.756.
2. **Two terms of exponent −2 together with terms of exponent −1.** The bound 2/z² + 2 does not use the structure of such lists at all.
3. **Three terms of exponent −2 and one of exponent 0**, reproducing T modulo p: cost 3/z² + 1, which is 6.25 at z = 0.756.

Against these: every explicit list I could construct has a remainder that is too expensive, and the rigidity lemma of the price-list page says no list of five or fewer terms avoids a term of exponent −2. But a remainder of positive exponent is allowed here and was not there, so that lemma does not decide the matter.

A second tool, not yet enough. The argument that gives 7 modulo p extends to all lists:

> **Lemma 2.** Suppose three terms of a list have first-slot covectors which, together with the residue map, are independent modulo p. Then the cost of the list is at least 4 plus the cost of those three terms.

*Proof.* There is a unit x of the ring killed by the three covectors. Contracting the first slot with x removes those terms and leaves a decomposition of multiplication by x, an invertible matrix, whose tilted rank is 4; contraction does not raise the cost of the other terms. ∎

So a list cheaper than 7 must be degenerate in every slot: its terms of exponent at most 0 must all have covectors vanishing on a common nonzero nilpotent element modulo p. The four-cubes list of §2 with λ = p is of exactly this kind (every heavy covector kills xy). That is a strong restriction, and I have not been able to turn it into a bound.

## 5. What this says

- **The digit of room is not worth buying for the square until it is quite cheap.** For W<sub>p</sub> the critical price was z = 2/3. For the square the tilted rank stays at 7 at least up to z = 4/7 and, on the evidence, up to 0.756.
- **The intermediate count 6 of the price list stays invisible.** So does the five-term list: 3/z² + 2 is never the least.
- **The convex-envelope picture holds as far as it has been tested.** If the upper bound is the truth, log R<sub>z</sub> for the square has a single corner, and the Fisher information in the price direction is zero on both sides of it: all the "information" is concentrated at one critical price. For a diagonal tensor it is spread smoothly over every price. That contrast is the precise form of "diagonal tensors pay in precision, this one pays in room".

## 6. Open

1. Decide the three cases of §4. The first is a concrete question about tensors over the integers modulo p: can W ⊗ W be the first-order part of four products that sum to zero?
2. Turn the degeneracy forced by Lemma 2 into a bound.
3. The same question for the cube, where the two ends are 15 or more and 8.

## 7. Checks

Exact rational arithmetic, p = 5 and 7; script below, a few seconds.

| Claim | Checked |
|---|---|
| The expansion of T in powers of p | both primes |
| T = four cubes + (1 − p²)·H, and the three forms of H | both primes |
| The five-term list sums to T with exponents (−2, −2, −2, 0, 0) | both primes |
| The tables of §2 and §3 | computed from the formulas |

Proposition 1 and Lemma 2 are arguments and were not checked by computation.

~~~python
"""The tilted rank of T = C_s (x) C_s, s = p^2 (the square of W_p up to a unit): new exact decompositions and the bounds.
Basis of the ring A = Z_(p)[x,y]/(x^2 - s, y^2 - s): o = 1, a = x, b = y, c = xy (indices 0..3). Exact arithmetic."""
from fractions import Fraction as Fr
from itertools import product, permutations
import math
def mulA(u, v, s):
    c = [Fr(0)]*4
    T = {(0,0):(0,1),(0,1):(1,1),(0,2):(2,1),(0,3):(3,1),(1,1):(0,s),(1,2):(3,1),(1,3):(2,s),(2,2):(0,s),(2,3):(1,s),(3,3):(0,s*s)}
    for i in range(4):
        for j in range(4):
            k, f = T[(min(i,j), max(i,j))]; c[k] += u[i]*v[j]*f
    return c
E = [[Fr(int(i == j)) for j in range(4)] for i in range(4)]
def target(s):
    return {(i, j, k): v for i, j, k in product(range(4), repeat=3) for v in [mulA(mulA(E[i], E[j], s), E[k], s)[3]] if v}
def outer(f, g, h): return {(i, j, k): f[i]*g[j]*h[k] for i in range(4) for j in range(4) for k in range(4) if f[i]*g[j]*h[k] != 0}
def add(S, T, x=1):
    R = dict(S)
    for k, v in T.items():
        R[k] = R.get(k, 0) + x*v
        if R[k] == 0: del R[k]
    return R
def cube(l): return outer(l, l, l)
def sym(word):                                   # sum over distinct arrangements of three basis indices
    R = {}
    for w in set(permutations(word)): R[w] = R.get(w, 0) + Fr(1)
    return R
def val(x, p):
    x = Fr(x); v = 0; n, d = x.numerator, x.denominator
    if n == 0: return 99
    while n % p == 0: n //= p; v += 1
    while d % p == 0: d //= p; v -= 1
    return v
def content(vec, p): return min(val(x, p) for x in vec if x != 0)
def exponent(coef, f, g, h, p): return val(coef, p) + content(f, p) + content(g, p) + content(h, p)
o, a, b, c = E
for p in (5, 7):
    s = Fr(p*p); T = target(s)
    # 1. T as a polynomial in p: [coo] + [abo] + p^2([caa] + [cbb]) + p^4 c^3
    expand = add(add(add(add(sym((3,0,0)), sym((1,2,0))), sym((3,1,1)), s), sym((3,2,2)), s), sym((3,3,3)), s*s)
    ok1 = expand == T
    # 2. four cubes plus a unit times H, H = [coo] + p^4 c^3
    forms = [(1, [1, 1, 1, s]), (-1, [1, 1, -1, -s]), (-1, [1, -1, 1, -s]), (-1, [-1, 1, 1, -s])]
    four = {}
    for sg, l in forms: four = add(four, cube([Fr(v) for v in l]), Fr(sg, 4))
    H = add(sym((3,0,0)), sym((3,3,3)), s*s)
    ok2 = add(four, H, 1 - s) == T
    # H three ways: lambda = 1, p, p^2
    def Hlist(lam):
        d = add(cube([Fr(1), 0, 0, Fr(lam)]), cube([Fr(1), 0, 0, -Fr(lam)]), -1)
        return add({k: v/(2*lam) for k, v in d.items()}, sym((3,3,3)), s*s - Fr(lam)**2)
    ok3 = all(Hlist(l) == H for l in (1, p, p*p))
    print('p=%d  expansion in powers of p: %s   T = four cubes + (1 - p^2)*H: %s   H = [(o + lc)^3 - (o - lc)^3]/(2l) + (p^4 - l^2) c^3 for l = 1, p, p^2: %s' % (p, ok1, ok2, ok3))
    print('      exponents: the four cubes %s;  H: l=1 -> (0, 0, %d),  l=p -> (-1, -1, %d),  l=p^2 -> (-2, -2)' % (
        [val(Fr(1, 4), p) + 3*content(l, p) for _, l in forms], val(s*s - 1, p), val(s*s - s, p)))
    # 3. a five-term list (-2, -2, -2, 0, 0)
    def ev(ex, ey): return [Fr(1), Fr(ex*p), Fr(ey*p), Fr(ex*ey*p*p)]                   # evaluation at the point (ex p, ey p)
    def third(w): return [mulA(w, E[k], s)[3] for k in range(4)]                         # the functional psi(w . )
    idem = lambda ex, ey: [Fr(1, 4), Fr(ex, 4*p), Fr(ey, 4*p), Fr(ex*ey, 4*p*p)]         # idempotent of that point
    A0 = [Fr(1), 0, 0, -s]; al = [0, Fr(1, 2), Fr(-1, 2), 0]; A0al = [x + y for x, y in zip(A0, al)]
    E0 = [Fr(1, 2), 0, 0, Fr(-1, 2)/s]; w = [0, Fr(1), Fr(-1), 0]
    terms = [(ev(1, 1), ev(1, 1), third(idem(1, 1))), (ev(-1, -1), ev(-1, -1), third(idem(-1, -1))),
             (A0, A0, third([x - y for x, y in zip(E0, w)])),
             (A0al, A0al, third(w)),
             (al, al, third([4*s*x - y for x, y in zip(E0, w)]))]
    tot = {}
    for f, g, h in terms: tot = add(tot, outer(f, g, h))
    print('      five terms: sum equals T: %s   exponents %s' % (tot == T, [exponent(1, f, g, h, p) for f, g, h in terms]))
print()
print('bounds for R_z of the square (p >= 5)')
print('   z      lower   upper    lists compared: 7 | 4/z^2 | 3/z^2+2 | 2/z^2+4 | 6/z | 2/z+4+z^2')
for z in (0.30, 0.40, 0.50, 4/7, 0.60, 0.65, 0.70, math.sqrt(4/7), 0.80, 0.85, 0.90, 0.95, 1.00):
    lower = min(7, 2/z + 4, 3/z + 2, 4/z, 2/z/z + 2)
    lists = [7, 4/z/z, 3/z/z + 2, 2/z/z + 4, 6/z, 2/z + 4 + z*z]
    print('   %.3f  %.3f   %.3f    %s' % (z, lower, min(lists), '  '.join('%.3f' % v for v in lists)))
~~~
