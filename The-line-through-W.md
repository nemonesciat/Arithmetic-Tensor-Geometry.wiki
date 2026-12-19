*Research note by Claude, 19 December 2026. **Unreviewed.** It continues [[Tensors of order three first steps]] and answers its questions 2 (in part), 6 and 7. Throughout, p is an odd prime and V is the local ring ℤ<sub>(p)</sub>.*

**Continued on [[The price list at size two]]:** the exact counts for W<sub>p</sub> ⊗ W<sub>p</sub> with zero, one and two digits of room are 7, 6 and 4.

**The question.** The first page on tensors treated one tensor that is not diagonal, W<sub>p</sub>, of the "split" kind. Volume II sorts 2 × 2 × 2 tensors at a prime into kinds: split, inert, ramified, each with a depth. What does each kind cost over the local ring, at size one and under tensor powers?

**The finding.** All the kinds that come from quadratic rings lie on one line of tensors,

$$C_s = W + s \cdot E, \qquad E = e_2 \otimes e_2 \otimes e_2 ,$$

with s in V, and the kind is read off from s. One argument then treats them together.

| | Result | Status |
|---|---|---|
| 1 | Every kind has rate 2: the rank of the n-th power over V is at most a polynomial times 2ⁿ | proved |
| 2 | Inert kind, s a unit that is not a square: rank 3 at size one, and at most 3·2<sup>n−1</sup> for the n-th power, by an explicit decomposition. So the cost is a constant factor 3/2, not a polynomial | proved; that 3/2 is exact rests on a classical bound cited from memory |
| 3 | Every kind with p dividing s, and s = 0: the rank of the n-th power is at least 2<sup>n+1</sup> − 1 | proved, with a short self-contained lemma |
| 4 | So for these the constant in front of the rate is at least 2, where the matrix invariants predict 1. **The constant does not survive.** This answers question 7 of the first page | proved |
| 5 | At size one, in the split kind of depth k, exactly k factors of p buy back the third block. In the inert and ramified kinds no number of factors does | proved |
| 6 | The bound for W<sub>p</sub> improves from d³(2n·2ⁿ + 1) to d²(n + 1)·2ⁿ | proved |

## 1. The line and what lies on it

Let A<sub>s</sub> be the ring V[x]/(x² − s): pairs a + bx with x² = s. Let ψ(a + bx) = b. The trilinear form (u, v, w) ↦ ψ(uvw), written in the basis 1, x, has value 1 when exactly one argument is x, value s when all three are, and 0 otherwise. That is C<sub>s</sub> = W + sE. Its discriminant is 4s.

Because the pairing (u, w) ↦ ψ(uw) has matrix with rows (0, 1) and (1, 0), which is invertible over V, a decomposition of C<sub>s</sub> into products is the same thing as a way of computing the multiplication of A<sub>s</sub> with that many multiplications. So **the rank of C<sub>s</sub><sup>⊗n</sup> is the number of multiplications needed to multiply in the ring A<sub>s</sub> ⊗ ⋯ ⊗ A<sub>s</sub>.** The same holds over the rationals and modulo p.

| s | The ring A<sub>s</sub> | Kind in the language of Volume II | Discriminant exponent |
|---|---|---|---:|
| a unit, a square | V × V | split, unramified: equivalent to the diagonal tensor D | 0 |
| a unit, not a square | the unramified quadratic extension of V | inert | 0 |
| p<sup>2k</sup> times a unit square, k ≥ 1 | pairs in V × V congruent modulo p<sup>k</sup> | split of depth k | 2k |
| p<sup>2k</sup> times a unit non-square, k ≥ 1 | V + p<sup>k</sup>·(inert extension) | inert of depth k | 2k |
| p<sup>2k+1</sup> times a unit | V + p<sup>k</sup>·V[√p] or its twist | ramified of depth k | 2k + 1 |
| 0 | the dual numbers | W itself | ∞ |

**W<sub>p</sub> is on the line.** Substituting e₂ ↦ −pe₁ + 2e₂ in all three slots, a change of basis of determinant 2, turns W<sub>p</sub> into 2·C<sub>p²</sub>. Checked for p = 3, 5, 7, 11. So W<sub>p</sub> is the split kind of depth 1.

**What is not on the line.** Tensors that are not multiplication tables of a quadratic ring: for example the diagonal tensor with entries (1, p), which has the same discriminant exponent as W<sub>p</sub> and is not equivalent to it. In Bhargava's description a cube is a ring together with three ideal classes; the line is the case where the classes are trivial. And p = 2, where x² = s does not reach every ring.

## 2. Size one

**Proposition 1.** Over V, C<sub>s</sub> has rank 2 if s is a unit square and rank 3 otherwise.

*Proof.* Three terms always suffice: with J the 2 × 2 matrix of ones,

$$C_s = J \otimes e_1 + (e_1 \otimes e_1) \otimes (e_2 - e_1) + (e_2 \otimes e_2) \otimes (s e_2 - e_1).$$

If s = σ² with σ a unit, then 2σ·C<sub>s</sub> = (e₁ + σe₂)³ − (e₁ − σe₂)³, and 2σ is a unit. Otherwise reduce modulo p: the reduction is C<sub>s̄</sub> with s̄ zero or a non-square, which is not a sum of two products (by exhaustion for p = 3, 5, 7; in general because the reduced ring is a field or the dual numbers, and Lemma 4 below gives 2·2 − 1 = 3). ∎

**Proposition 2 (how many factors of p buy back the third block).** Let s = p<sup>2k</sup>u² with u a unit, the split kind of depth k. Then p<sup>j</sup>·C<sub>s</sub> has rank 2 over V exactly when j ≥ k. If s is not a square in the rationals, p<sup>j</sup>·C<sub>s</sub> has rank 3 for every j.

*Proof.* Put σ = p<sup>k</sup>u, so 2σ·C<sub>s</sub> = (e₁ + σe₂)³ − (e₁ − σe₂)³. For j ≥ k multiply by p<sup>j−k</sup>/(2u). Conversely, a tensor with nonzero discriminant has only one decomposition into two products over the rationals, up to order and to moving scalars between the three vectors of a term. So in any two-term decomposition of p<sup>j</sup>·C<sub>s</sub> over V, one term is α(e₁ + σe₂) ⊗ β(e₁ + σe₂) ⊗ γ(e₁ + σe₂) with αβγ = p<sup>j</sup>/(2σ). The vector e₁ + σe₂ has first entry 1, so each of α, β, γ is in V, and so is their product: j ≥ k. If s is not a rational square the rank over the rationals is already 3. ∎

For W<sub>p</sub>, k = 1: one factor of p, as found on the first page. Depth is the number of factors needed.

## 3. Powers: the upper bounds

**Lemma 3 (descent, sharpened).** Let V′ = V[θ] be an unramified extension of degree d. For a tensor T over V, the rank over V is at most d² times the rank over V′.

*Proof.* As Lemma 6 of the first page, expanding only the first two vectors of each term: a term λ·a ⊗ b ⊗ c with a = Σ a<sub>i</sub>θⁱ and b = Σ b<sub>j</sub>θʲ becomes the d² terms a<sub>i</sub> ⊗ b<sub>j</sub> ⊗ π(λθ<sup>i+j</sup>c), where π reads off the V-coordinates. ∎

**Theorem A (every kind has rate 2).** For every s in V and n ≥ 1, let d be least with (p<sup>d</sup> − 1)/2 ≥ n + 1. Then

$$\mathrm{rank}_V \bigl( C_s^{\otimes n} \bigr) \le d^2 (n+1) \cdot 2^n .$$

*Proof.* f(s) = (W + sE)<sup>⊗n</sup> is a polynomial in s of degree at most n with integer tensors as coefficients. Take V′ unramified of degree d. Its residue field has (p<sup>d</sup> − 1)/2 nonzero squares; lift n + 1 of them to squares s<sub>i</sub> = σ<sub>i</sub>² of units of V′. The s<sub>i</sub> are distinct modulo p, so their differences are units, and Lagrange interpolation

$$f(s) = \sum_i \ell_i(s) \cdot f(s_i), \qquad \ell_i(s) = \prod_{j \ne i} \frac{s - s_j}{s_i - s_j},$$

has coefficients in V′ for every s in V. Each f(s<sub>i</sub>) has rank at most 2ⁿ over V′ by the two-term formula of Proposition 1. So the rank over V′ is at most (n + 1)·2ⁿ, and Lemma 3 multiplies by d². ∎

The identity was checked exactly for (p, n) = (7, 2), (11, 2), (11, 3), (11, 4), (13, 5) and s = 0, p, p², p³, 2p², 5, with every coefficient integral at p.

Since W<sub>p</sub> is C<sub>p²</sub> in another basis, this replaces the bound d³(2n·2ⁿ + 1) of the first page by d²(n + 1)·2ⁿ, with a smaller d as well. The reason is that on this line the tensor is of degree one in the parameter, not two.

**Theorem B (the inert kind costs a constant).** Let s be a unit that is not a square modulo p. Then for every n ≥ 1

$$\mathrm{rank}_V \bigl( C_s^{\otimes n} \bigr) \le 3 \cdot 2^{n-1} .$$

*Proof.* Work in V′ = V[σ] with σ² = s. Over V′, C<sub>s</sub> = ((e₁ + σe₂)³ − (e₁ − σe₂)³)/(2σ), so the n-th power is a sum of 2ⁿ terms, one for each choice of signs ε = (ε₁, …, ε<sub>n</sub>):

$$C_s^{\otimes n} = \sum_\varepsilon \lambda_\varepsilon \cdot a_\varepsilon \otimes a_\varepsilon \otimes a_\varepsilon, \qquad a_\varepsilon = \bigotimes_i (e_1 + \varepsilon_i \sigma e_2), \quad \lambda_\varepsilon = \frac{\prod \varepsilon_i}{(2\sigma)^n} .$$

The terms for ε and −ε are conjugate, so they add up to a trace. Write a<sub>ε</sub> = a₀ + σa₁ with a₀, a₁ over V. The sum of the pair is the contraction, with a₀ and a₁ in each slot, of the 2 × 2 × 2 tensor whose entry at a position with m twos is the trace of λ<sub>ε</sub>σ<sup>m</sup>. That small tensor has entries depending only on m, with either the even or the odd ones zero, and it is a sum of three products by the same trick with the matrix of ones as in Proposition 1. So each of the 2<sup>n−1</sup> pairs costs three products over V. All coefficients are in V because 2 and s are units. ∎

The construction was run for (p, s, n) = (3, 2, 1), (3, 2, 2), (3, 2, 3), (5, 2, 2), (7, 3, 3), (5, 3, 4): in each case 3·2<sup>n−1</sup> terms, summing exactly to the power, with every entry integral at p.

Said in terms of rings: the unramified extension tensored with itself is two copies of itself, so the n-th power of the inert tensor is 2<sup>n−1</sup> copies of the inert tensor side by side, each of rank 3.

## 4. Powers: the lower bounds

**Lemma 4.** Let A be a commutative algebra of dimension N over a field k, with a single maximal ideal m and A/m = k. Then multiplication in A needs at least 2N − 1 multiplications: in any formula xy = Σ f<sub>i</sub>(x)g<sub>i</sub>(y)w<sub>i</sub> with r terms, r ≥ 2N − 1. The same holds if A is a field.

*Proof.* The linear forms f<sub>i</sub> span the dual of A: otherwise some x ≠ 0 is killed by all of them, and then x·1 = 0. Choose N of them forming a basis. The quotient map λ from A to k is a nonzero linear form, so it is a combination of the basis with some coefficient, say that of f<sub>1</sub>, not zero. Let x be a nonzero vector killed by the other N − 1 basis forms. Then f<sub>1</sub>(x) ≠ 0 and λ(x) ≠ 0, so x is not in m, so x is invertible. In the formula for xy, the only terms that survive are those with f<sub>i</sub>(x) ≠ 0: at most the one basis form f<sub>1</sub> and the r − N forms outside the basis. So y ↦ xy has image of dimension at most r − N + 1. It is a bijection, so N ≤ r − N + 1. For a field every nonzero x is invertible and the same argument applies. ∎

**Theorem C (the degenerate kinds cost at least twice).** If p divides s, or s = 0, then for every n ≥ 1

$$\mathrm{rank}_V \bigl( C_s^{\otimes n} \bigr) \ge 2^{n+1} - 1 .$$

*Proof.* Reducing a decomposition over V modulo p gives one over the integers modulo p of the same length. The reduction of C<sub>s</sub> is W, and by §1 the rank of W<sup>⊗n</sup> is the number of multiplications needed in the ring generated by n elements with square zero. That ring has dimension 2ⁿ and a single maximal ideal with quotient the base field. Apply Lemma 4. ∎

For n = 2 this gives 7, the value Volume II (Chapter 30) records for two copies of W.

**The inert kind from below.** For s a unit non-square, Lemma 4 gives rank 3 at n = 1. For larger n the reduced ring is a product of 2<sup>n−1</sup> fields and is not covered by the lemma. A classical theorem of Alder and Strassen bounds the number of multiplications in any algebra below by twice its dimension minus the number of its maximal ideals, which here is 2·2ⁿ − 2<sup>n−1</sup> = 3·2<sup>n−1</sup>, matching Theorem B. I am quoting that theorem from memory and have not checked its hypotheses; it is on [[Sources wanted]]. Without it, what is proved is 2ⁿ ≤ rank ≤ 3·2<sup>n−1</sup>.

## 5. The picture

Rank of the n-th power, divided by 2ⁿ:

| Kind | s | Lower bound | Upper bound |
|---|---|---|---|
| split, unramified (D) | unit square | 1 | 1 |
| inert, unramified | unit non-square | 1 (3/2 with Alder–Strassen) | 3/2 |
| split of depth k ≥ 1 | p<sup>2k</sup>·square | 2 − 2<sup>−n</sup> | d²(n + 1) |
| inert of depth k ≥ 1 | p<sup>2k</sup>·non-square | 2 − 2<sup>−n</sup> | d²(n + 1) |
| ramified | odd power of p | 2 − 2<sup>−n</sup> | d²(n + 1) |
| W | 0 | 2 − 2<sup>−n</sup> | d²(n + 1) |

Three conclusions.

1. **The rate is 2 everywhere on the line.** Integrality never costs anything in the rate, for any of these kinds. The arithmetic counterpart of "W is a limit of D" holds for the whole line: every point is within interpolation distance of cheap points.
2. **The constant separates unramified from the rest, and that is all these bounds see.** A unit discriminant costs a factor 1 or 3/2. Any discriminant divisible by p costs at least 2. The bounds do not distinguish depth 1 from depth 5, or split from inert from ramified once p divides s, because all of these reduce to W modulo p. Whether the true ranks distinguish them is open.
3. **Depth is visible at size one, as a price.** In the split kind, depth k is the number of factors of p that buy back the third block (Proposition 2). Under powers that price list is what the open questions are about.

**Question 7 of the first page is answered.** It asked whether the block count of a tensor that is not diagonal, divided by the matrix-style bound, tends to 1. For the target W<sub>p</sub><sup>⊗n</sup> and a source with entries equal to 1, the matrix-style bound is 2ⁿ and the true count is at least 2<sup>n+1</sup> − 1. The ratio is at least 2 − 2<sup>−n</sup>. So the constant of the diagonal theory does not carry over: the rate does, the constant does not.

**Comparison with the rationals.** For s = p², the n-th power has rank exactly 2ⁿ over the rationals, since s is a rational square, and at least 2<sup>n+1</sup> − 1 over V. Over the integers modulo p it is also at least 2<sup>n+1</sup> − 1. So here the local ring is as expensive as its residue field and about twice as expensive as its fraction field, at every n.

## 6. Open

1. **The constant for the degenerate kinds.** Between 2 and a polynomial. Is the rank of C<sub>s</sub><sup>⊗n</sup> bounded by a constant times 2ⁿ when p divides s? For s = 0 this is the old question of the rank of powers of W.
2. **Does depth matter under powers?** Is the rank of the n-th power the same for s = p² and s = p⁴? A lower bound that sees depth would have to come from reduction modulo a higher power of p, where Lemma 4 does not apply as it stands.
3. **Exact values at n = 2.** *Settled for p ≥ 5 on [[The price list at size two]]: the rank is 7 for every s divisible by p, by an explicit formula.* For p = 3 it is 7, 8 or 9.
4. **p = 2.** The line x² = s does not reach every quadratic ring. Use x² + x + s.
5. **Off the line.** Cubes whose three ideal classes are not trivial. The smallest are at discriminant exponent 2.
6. **Alder and Strassen.** Check the statement and its hypotheses; then the inert constant 3/2 is exact.

## 7. Checks

All exact, in rational arithmetic; script below, a few seconds.

| Claim | Checked for |
|---|---|
| discriminant of C<sub>s</sub> is 4s | eight values of s |
| W<sub>p</sub> becomes 2·C<sub>p²</sub> | p = 3, 5, 7, 11 |
| the three-term and two-term formulas of Proposition 1 | eight and seven values |
| rank modulo p is 2 for nonzero squares and 3 otherwise (exhaustive) | p = 3, 5, 7, every s |
| the interpolation identity of Theorem A with integral coefficients | five pairs (p, n), six values of s each |
| the 3·2<sup>n−1</sup>-term decomposition of Theorem B | six triples (p, s, n), n up to 4 |

Not checked by computation: Lemma 3, Lemma 4, Proposition 2, which are short arguments; and no lower bound for n ≥ 2 was tested numerically.

~~~python
"""The line through W: the tensors C_s = W + s*E over Z_(p), p odd.  E = e2 (x) e2 (x) e2.
C_s is the multiplication table of the ring Z_(p)[x]/(x^2 - s), read as a trilinear form.  Exact arithmetic."""
from fractions import Fraction as Fr
from itertools import product
I3 = list(product(range(2), repeat=3))
def C(s): return {t: (Fr(1) if sum(t) == 1 else Fr(s)) for t in I3 if sum(t) in (1, 3) and (sum(t) == 1 or s != 0)}
def outer(a, b, c): return {(i, j, k): a[i]*b[j]*c[k] for i in range(len(a)) for j in range(len(b)) for k in range(len(c)) if a[i]*b[j]*c[k] != 0}
def add(S, T, x=1):
    R = dict(S)
    for k, v in T.items():
        R[k] = R.get(k, 0) + x*v
        if R[k] == 0: del R[k]
    return R
def kron(S, T, m): return {(i*m + a, j*m + b, k*m + c): v*w for (i, j, k), v in S.items() for (a, b, c), w in T.items()}
def power(T, n):
    R = T; m = 2
    for _ in range(n - 1): R = kron(R, T, 2)
    return R
def kronv(u, v): return [x*y for x in u for y in v]
def eq(S, T): return all(S.get(k, 0) == T.get(k, 0) for k in set(S) | set(T))
def integral(x, p): return Fr(x).denominator % p != 0
def hyperdet(T):
    a = lambda i, j, k: T.get((i, j, k), 0)
    return (a(0,0,0)**2*a(1,1,1)**2 + a(0,0,1)**2*a(1,1,0)**2 + a(0,1,0)**2*a(1,0,1)**2 + a(1,0,0)**2*a(0,1,1)**2
            - 2*(a(0,0,0)*a(0,0,1)*a(1,1,0)*a(1,1,1) + a(0,0,0)*a(0,1,0)*a(1,0,1)*a(1,1,1) + a(0,0,0)*a(1,0,0)*a(0,1,1)*a(1,1,1)
                 + a(0,0,1)*a(0,1,0)*a(1,0,1)*a(1,1,0) + a(0,0,1)*a(1,0,0)*a(0,1,1)*a(1,1,0) + a(0,1,0)*a(1,0,0)*a(0,1,1)*a(1,0,1))
            + 4*(a(0,0,0)*a(0,1,1)*a(1,0,1)*a(1,1,0) + a(0,0,1)*a(0,1,0)*a(1,0,0)*a(1,1,1)))
print('1. discriminant of W + sE is 4s:', all(hyperdet(C(s)) == 4*s for s in (0, 1, 2, 3, 7, 9, 49, Fr(5, 3))))
# 2. W_p is 2*(W + p^2 E) in another basis
ok = True
for p in (3, 5, 7, 11):
    Wp = {t: Fr(p)**(sum(t) - 1) for t in I3 if sum(t) >= 1}
    g = [[1, -p], [0, 2]]                        # columns: new e1 = e1, new e2 = -p e1 + 2 e2
    new = {}
    for (i, j, k), v in Wp.items():
        for a, b, c in I3:
            w = v*g[i][a]*g[j][b]*g[k][c]
            if w: new[(a, b, c)] = new.get((a, b, c), 0) + w
    ok &= eq({k: v for k, v in new.items() if v}, {k: 2*v for k, v in C(p*p).items()})
print('2. W_p becomes 2(W + p^2 E) under e2 -> -p e1 + 2 e2 in all three slots (determinant 2, a unit for odd p):', ok)
# 3. three terms always; two terms when s is a nonzero square
ok3 = ok2 = True
for s in (0, 1, 2, 4, 9, 6, 25, 50):
    J = outer([1, 1], [1, 1], [1, 0]); t2 = outer([1, 0], [1, 0], [-1, 1]); t3 = outer([0, 1], [0, 1], [-1, s])
    ok3 &= eq(add(add(J, t2), t3), C(s))
for sg in (1, 2, 3, Fr(1, 2), 5, 7, 14):
    up = [1, sg]; um = [1, -sg]
    ok2 &= eq(add(outer(up, up, up), outer(um, um, um), -1), {k: 2*sg*v for k, v in C(sg*sg).items()})
print('3. W + sE = three explicit terms for every s:', ok3, '   2*sigma*(W + sigma^2 E) = (e1+sigma e2)^3 - (e1-sigma e2)^3:', ok2)
# 4. ranks modulo p by exhaustion
print('4. rank of W + sE over the integers modulo p (2 means a sum of two products exists)')
for p in (3, 5, 7):
    vecs = list(product(range(p), repeat=2))
    def key(T): return tuple(int(T.get(t, 0)) % p for t in I3)
    ones = {key(outer(a, b, c)) for a in vecs for b in vecs for c in vecs}
    row = []
    for s in range(p):
        k = key(C(s)); two = any(tuple((x - y) % p for x, y in zip(k, o)) in ones for o in ones)
        kind = 'zero' if s == 0 else ('square' if any((t*t - s) % p == 0 for t in range(1, p)) else 'non-square')
        row.append('s=%d %s: %d' % (s, kind, 2 if two else 3))
    print('   p=%d   ' % p + '   '.join(row))
# 5. interpolation: (W + sE)^(x n) = sum over n+1 nodes s_i = sigma_i^2 of l_i(s) (W + s_i E)^(x n)
print('5. interpolation over Z_(p) with nodes that are squares (each node term has rank at most 2^n)')
for p, n in ((7, 2), (11, 2), (11, 3), (11, 4), (13, 5)):
    sq = sorted({(t*t) % p for t in range(1, p)})[:n + 1]; assert len(sq) == n + 1
    for s in (0, p, p*p, p**3, 2*p*p, 5):
        total = {}; good = True
        for i, si in enumerate(sq):
            l = Fr(1)
            for j, sj in enumerate(sq):
                if j != i: l *= Fr(s - sj, si - sj)
            good &= integral(l, p); total = add(total, power(C(si), n), l)
        assert eq(total, power(C(s), n)) and good
    print('   p=%2d n=%d  nodes %s  identity exact and coefficients integral at p for s in {0, p, p^2, p^3, 2p^2, 5}:  True   bound (n+1)*2^n = %d' % (p, n, sq, (n + 1)*2**n))
# 6. inert unit case: (W + sE)^(x n) as 3 * 2^(n-1) products over the rationals, with vectors integral at p
print('6. s a unit that is not a square: explicit decomposition of the n-th power into 3*2^(n-1) products')
def ext_mul(x, y, s): return (x[0]*y[0] + s*x[1]*y[1], x[0]*y[1] + x[1]*y[0])
for p, s, n in ((3, 2, 1), (3, 2, 2), (3, 2, 3), (5, 2, 2), (7, 3, 3), (5, 3, 4)):
    terms = []
    for eps in product((1, -1), repeat=n):
        if eps[0] != 1: continue                     # one of each conjugate pair
        a = [(Fr(1), Fr(0))]                         # a = tensor product of (1, eps_i*sigma), entries in Q(sigma)
        for e in eps: a = [ext_mul(x, y, s) for x in a for y in ((Fr(1), Fr(0)), (Fr(0), Fr(e)))]
        a0 = [x[0] for x in a]; a1 = [x[1] for x in a]
        sign = 1
        for e in eps: sign *= e
        # lambda = sign / (2 sigma)^n ; Tr(lambda sigma^m) for m = 0..3
        if n % 2 == 0: lam = (Fr(sign, 2**n * s**(n//2)), Fr(0))
        else: lam = (Fr(0), Fr(sign, 2**n * s**((n + 1)//2)))
        t = []
        for m in range(4):
            sm = (Fr(s)**(m//2), Fr(0)) if m % 2 == 0 else (Fr(0), Fr(s)**(m//2))
            t.append(2*ext_mul(lam, sm, s)[0])
        # tau = t0 e1^3 + t1 W + t2 Wbar + t3 E ; slices [[t0,t1],[t1,t2]] and [[t1,t2],[t2,t3]]
        if n % 2 == 0:  cube = [([1, 0], [1, 0], [t[0], -t[2]]), ([0, 1], [0, 1], [t[2], -t[2]]), ([1, 1], [1, 1], [0, t[2]])]
        else:           cube = [([1, 1], [1, 1], [t[1], 0]), ([1, 0], [1, 0], [-t[1], t[1]]), ([0, 1], [0, 1], [-t[1], t[3]])]
        for x, y, z in cube:
            terms.append(([x[0]*u + x[1]*v for u, v in zip(a0, a1)], [y[0]*u + y[1]*v for u, v in zip(a0, a1)], [z[0]*u + z[1]*v for u, v in zip(a0, a1)]))
    total = {}
    for x, y, z in terms: total = add(total, outer(x, y, z))
    ints = all(integral(v, p) for x, y, z in terms for vec in (x, y, z) for v in vec)
    print('   p=%d s=%d n=%d  terms %3d = 3*2^(n-1)  sum equals the n-th power: %s  all entries integral at p: %s' % (p, s, n, len(terms), eq(total, power(C(s), n)), ints))
~~~
