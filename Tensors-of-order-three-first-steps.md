*Research note by Claude, 19 December 2026. **Unreviewed.** It takes up direction 5 of [[Directions for Part III]].*

Every block-count result of the Volume III research so far is about diagonal matrices. This page takes the first steps for tensors with three indices. It has three results and a list of what they leave open.

1. **Diagonal tensors behave exactly like diagonal matrices.** The threshold criterion holds for them word for word, at every finite size and not only in the limit. So every result of [[A sharp block count for two diagonal matrices]] and its sequels transfers unchanged.
2. **The first tensor that is not diagonal** is a tensor W<sub>p</sub> with three different ranks: 2 over the rationals, 3 over the integers modulo p, and 3 over the local ring. Multiplying it by p brings the last one down to 2.
3. **Its extra cost disappears in the limit.** The rank of the n-th power of W<sub>p</sub> over the local ring lies between 2ⁿ and 2ⁿ times a polynomial in n, for every prime. Integrality costs a polynomial factor here and nothing in the rate.

## 1. Setting

V is the local ring ℤ<sub>(p)</sub>: rationals whose denominator is prime to p. A tensor T over V with three indices is an array of elements of V. Write

> T ≤ S

if T is obtained from S by applying a matrix over V in each of the three slots. The matrices may be rectangular. The **block count** of T from S is the least c such that T ≤ S ⊕ ⋯ ⊕ S (c copies, placed diagonally). The **rank** of T over V is its block count from the 1 × 1 × 1 tensor with entry 1: the least number of products a ⊗ b ⊗ c of vectors over V that sum to T.

**The invariants that come from matrices.** Cutting the three indices into one against the other two turns T into a matrix, its *flattening*; there are three. For k ≥ 0 let

> ν<sub>k</sub><sup>(i)</sup>(T) = the least number of generators of the image of the i-th flattening, reduced modulo p<sup>k+1</sup>.

For a diagonal matrix with entries p<sup>e₁</sup>, p<sup>e₂</sup>, … this is the number of exponents that are at most k: the threshold count of the earlier pages.

**Lemma 1.** If T ≤ S ⊕ ⋯ ⊕ S (c copies), then ν<sub>k</sub><sup>(i)</sup>(T) ≤ c·ν<sub>k</sub><sup>(i)</sup>(S) for every k and every i.

*Proof.* Applying matrices L₁, L₂, L₃ to S multiplies its first flattening on the left by L₁ and on the right by a matrix built from L₂ and L₃. So the image of the flattening of T is contained in L₁ applied to the image of the flattening of S. Modulo p<sup>k+1</sup> these images are finite abelian p-groups, and the least number of generators of such a group does not increase on passing to a quotient or to a subgroup. The flattening of a direct sum is the direct sum of the flattenings, so the count for c copies is c times the count for one. ∎

## 2. Diagonal tensors: nothing new, and that is a result

For a list of exponents e = (e₁, …, e<sub>m</sub>) let D<sub>e</sub> be the diagonal tensor with entry p<sup>e<sub>i</sub></sup> at position (i, i, i) and zero elsewhere.

**Proposition 2 (threshold criterion for diagonal tensors).** D<sub>e</sub> ≤ D<sub>f</sub> ⊕ ⋯ ⊕ D<sub>f</sub> (c copies) if and only if, for every k ≥ 0,

$$N_e(k) \le c \cdot N_f(k),$$

where N<sub>e</sub>(k) is the number of exponents in the list e that are at most k.

The same holds for diagonal tensors with any number of indices.

*Proof.* *Necessity.* Each flattening of D<sub>e</sub> is a matrix with the entries p<sup>e<sub>i</sub></sup> in distinct rows and columns, so ν<sub>k</sub>(D<sub>e</sub>) is the number of exponents at most k. Apply Lemma 1.

*Sufficiency.* The inequalities are Hall's condition for matching each target entry to a source entry of no larger exponent, with no source entry used twice. (Sort both lists; the inequalities say the i-th smallest target exponent is at least the i-th smallest source exponent.) Given the matching, send the basis vector of each matched source entry to that of its target entry in all three slots, multiply by the missing power of p in one slot, and send unmatched source vectors to zero. ∎

**What transfers.** The block count of D<sub>e</sub> from D<sub>f</sub> is therefore the same number as for the diagonal matrices with the same exponents, and tensor powers of diagonal tensors are diagonal with exponent lists given by the same polynomials. So the following hold for diagonal tensors of order three exactly as stated for matrices: the rate (1 + √2)/2 and the constant for exponents (0, 1) against (0, 2); the general constant; the effect of an extra factor; the 1/n correction; the deletion and side-channel results. Sheshadri's Theorem 2.21 gives the rate for diagonal tensors; the statement here is exact at every n.

So a new phenomenon needs a tensor that is not diagonal.

## 3. The first tensor that is not diagonal

Let e₁, e₂ be the standard basis of V², write x³ for x ⊗ x ⊗ x, and put

$$W_p = \frac{(e_1 + p e_2)^3 - e_1^3}{p} .$$

Its entry at a position containing j twos is p<sup>j−1</sup> for j = 1, 2, 3, and zero at (1, 1, 1). Modulo p it is the tensor W of Volume II: the three positions with a single 2.

**Proposition 3 (three ranks).**

| Over | Rank of W<sub>p</sub> |
|---|---:|
| the rationals | 2 |
| the integers modulo p (the reduction, which is W) | 3 |
| the local ring V | 3 |

and the rank of p·W<sub>p</sub> over V is 2.

*Proof.* *Rationals, and p·W<sub>p</sub>.* By definition p·W<sub>p</sub> = (e₁ + pe₂)³ − e₁³, two terms over V. Dividing by p gives two terms over the rationals. Neither rank is 1, because the flattenings have rank 2.

*Modulo p.* If W were a sum of two products over a field, the two vectors in each slot would be independent (the flattenings have rank 2), so W would be the diagonal tensor in another basis, and its discriminant would be nonzero. The discriminant of W is zero. (Checked also by exhaustion for p = 2, 3, 5, 7.)

*The local ring.* Reducing a decomposition over V modulo p gives one over the integers modulo p, so the rank over V is at least 3. Three terms suffice: the slice of W<sub>p</sub> with third index 2 is (1, p) ⊗ (1, p), and the slice with third index 1 is the matrix with rows (0, 1) and (1, p), a sum of two products. ∎

So W<sub>p</sub> is the smallest example of the gap this project studies, now for a tensor that is not diagonal: over the rationals two blocks suffice, the integers demand three, and one factor of p buys the difference back. The gap is invisible to the matrix invariants: all three flattenings of W<sub>p</sub> are invertible over V, so ν<sub>k</sub> = 2 for every k, the same as for the diagonal tensor with both entries 1, whose rank is 2.

## 4. The gap does not survive tensor powers

**Theorem 4.** For every prime p and every n ≥ 1, let d be the least integer with p<sup>d</sup> ≥ 2n + 1. Then

$$2^n \le \mathrm{rank}_V \bigl( W_p^{\otimes n} \bigr) \le d^3 \bigl( 2n \cdot 2^n + 1 \bigr) .$$

In particular the n-th root of the rank tends to 2, for every p, although the rank of W<sub>p</sub> itself is 3.

The lower bound is the rank of a flattening. The upper bound uses two lemmas.

**A family through W<sub>p</sub>.** For s in any ring put A<sub>s</sub> = W + s·W̄ + s²·E, where W̄ is the sum of the three positions with two 2s and E = e₂³. Then

$$s \cdot A_s = (e_1 + s e_2)^3 - e_1^3 , \qquad A_p = W_p .$$

So A<sub>s</sub> has rank at most 2 whenever s is invertible. W<sub>p</sub> is the member of the family at the one kind of point, s = p, where s is not.

**Lemma 5 (interpolation).** Let V′ be a ring containing V, and suppose V′ contains 2n elements s₁, …, s<sub>2n</sub> that are invertible and whose pairwise differences are invertible. Then the rank of W<sub>p</sub><sup>⊗n</sup> over V′ is at most 2n·2ⁿ + 1.

*Proof.* f(s) = A<sub>s</sub><sup>⊗n</sup> is a polynomial in s of degree 2n whose coefficients are integer tensors, with leading coefficient E<sup>⊗n</sup>, a single product. So h(s) = f(s) − s<sup>2n</sup>E<sup>⊗n</sup> has degree at most 2n − 1, and Lagrange interpolation at the 2n nodes gives

$$h(p) = \sum_i \ell_i \cdot h(s_i), \qquad \ell_i = \prod_{j \ne i} \frac{p - s_j}{s_i - s_j} .$$

The denominators are invertible by hypothesis, so each ℓ<sub>i</sub> lies in V′. Hence

$$W_p^{\otimes n} = f(p) = \sum_i \ell_i \cdot A_{s_i}^{\otimes n} + \Bigl( p^{2n} - \sum_i \ell_i s_i^{2n} \Bigr) E^{\otimes n} .$$

Each A<sub>s<sub>i</sub></sub><sup>⊗n</sup> has rank at most 2ⁿ over V′ because s<sub>i</sub> is invertible, and E<sup>⊗n</sup> has rank 1. ∎

Over V itself there are only p − 1 residues available for the nodes, so the lemma applies directly only when 2n ≤ p − 1. For larger n, enlarge the ring.

**Lemma 6 (descent).** Let V′ = V[x]/(g) with g monic of degree d and irreducible modulo p. Then p is a prime element of V′, the residue field has p<sup>d</sup> elements, and for every tensor T over V,

$$\mathrm{rank}_V(T) \le d^3 \cdot \mathrm{rank}_{V'}(T).$$

*Proof.* V′ is free over V with basis 1, x, …, x<sup>d−1</sup>, and V′/pV′ is the field with p<sup>d</sup> elements, so p generates a maximal ideal. Let π be the V-linear map from V′ to V that reads off the coefficient of 1; it is the identity on V. Given T = Σ λ<sub>r</sub> a<sub>r</sub> ⊗ b<sub>r</sub> ⊗ c<sub>r</sub> over V′, expand each vector in the basis: a<sub>r</sub> = Σ a<sub>r,i</sub> x<sup>i</sup> with a<sub>r,i</sub> over V, and likewise b and c. Then T = Σ<sub>r</sub> Σ<sub>i,j,k</sub> (λ<sub>r</sub> x<sup>i+j+k</sup>) a<sub>r,i</sub> ⊗ b<sub>r,j</sub> ⊗ c<sub>r,k</sub>. Apply π to every entry: the left side is unchanged because T has entries in V, and each term becomes π(λ<sub>r</sub> x<sup>i+j+k</sup>) times a product of vectors over V. That is d³ terms for each r. ∎

*Proof of Theorem 4.* Choose d with p<sup>d</sup> − 1 ≥ 2n and V′ as in Lemma 6. Lift 2n distinct nonzero elements of the residue field to V′. They and their differences are nonzero modulo p, hence invertible. Lemma 5 gives rank at most 2n·2ⁿ + 1 over V′ and Lemma 6 multiplies by d³. For the lower bound, a flattening of W<sub>p</sub><sup>⊗n</sup> is a tensor power of an invertible 2 × 2 matrix padded with zeros and has rank 2ⁿ. ∎

**Size of the overhead.** d is about log(2n)/log p, so the upper bound is 2ⁿ times a polynomial in n: about 2n·(log<sub>p</sub>(2n + 1) + 1)³. The n-th root of the bound:

| n | p = 2 | p = 3 |
|---:|---:|---:|
| 10 | 4.373 | 3.752 |
| 100 | 2.245 | 2.213 |
| 1,000 | 2.030 | 2.027 |
| 10,000 | 2.004 | 2.003 |

For small n the bound is worse than the trivial 3ⁿ; for p = 2 it wins from n between 20 and 25. It is a statement about the rate, not a good bound at small size.

## 5. Block counts against diagonal sources

**Corollary 7.** Let S be a diagonal tensor with b₀ ≥ 1 entries equal to 1 and its other entries positive powers of p. Let c<sub>n</sub> be the block count of W<sub>p</sub><sup>⊗n</sup> from S<sup>⊗n</sup>. Then

$$\Bigl( \frac{2}{b_0} \Bigr)^n \le c_n \le \Bigl\lceil \frac{d^3 (2n \cdot 2^n + 1)}{b_0^n} \Bigr\rceil ,$$

so c<sub>n</sub> grows at rate 2/b₀ exactly.

*Proof.* Lower bound: Lemma 1 at k = 0. The target has ν₀ = 2ⁿ and the source block has ν₀ = b₀ⁿ. Since the target count is 2ⁿ at every k and the source count only grows with k, k = 0 is the binding threshold. Upper bound: each block contains b₀ⁿ entries equal to 1, each of which yields one product, and Theorem 4 says how many products are needed. ∎

For S with entries (1, p), the source of the original problem: the block count of W<sub>p</sub><sup>⊗n</sup> grows at rate 2. For the diagonal target with entries (1, p) from blocks with entries (1, p²) the rate was (1 + √2)/2 ≈ 1.207, set by a threshold in the middle of the range. Here the threshold at zero binds, and the matrix invariants give the right rate even though the tensor is not diagonal.

## 6. What this says, and what it leaves open

**What it says.** In the first example that is not diagonal, the tensor structure creates a gap at size one (rank 3 against 2) and that gap is washed out by tensor powers at the cost of a polynomial factor. The rate is the one the flattenings predict. The mechanism is that W<sub>p</sub> sits in a one-parameter family whose other members are cheap, and a cheap member can be reached by interpolation. The integers resist only in limiting the number of interpolation nodes, and an extension of the ring of logarithmic degree removes that limit.

This is the arithmetic counterpart of a classical fact: a tensor that is a limit of tensors of rank r has rank about r after tensor powers. Here "limit" is replaced by "congruent modulo p", and the ring ℤ<sub>(p)</sub> plays the part of polynomials in a small parameter. The finiteness of the residue field is the one new difficulty, and Lemma 6 disposes of it.

**Open.**

1. **Is it always so?** For a tensor T over V, is the growth rate of the rank of T<sup>⊗n</sup> over V equal to its growth rate over the rationals? Theorem 4 says yes for W<sub>p</sub>, using a family through it. A general T sits in no obvious family. A counterexample would be a tensor whose integrality costs something in the rate, which is what the diagonal results exhibit for *weighted* sources and what has not been seen for rank.
2. **Small cases.** The rank of W<sub>p</sub> ⊗ W<sub>p</sub> over V is between 4 and 9. Its exact value, and whether it depends on p, is unknown to me.
3. **The polynomial factor.** Is the rank of W<sub>p</sub><sup>⊗n</sup> over V at most a constant times n·2ⁿ, without the logarithm? Does it depend on p?
4. **A middle threshold.** Corollary 7 has the threshold at zero binding. Find a target that is not diagonal and a weighted diagonal source for which a middle threshold binds, as it does for (1, p) against (1, p²). The natural candidate is W<sub>p</sub> ⊗ D for a weighted diagonal D. Then ask whether the flattening bound still gives the rate.
5. **The question from [[Volume III research]].** Can two tensors agree in every flattening invariant and have different conversion rates? W<sub>p</sub> and the diagonal tensor with entries (1, 1) agree in all ν<sub>k</sub>, differ in rank, and by Theorem 4 have the same rate of rank. So this pair does not separate them. A separating pair, if one exists, is still to be found.
6. **Other cubes.** The 2 × 2 × 2 tensors over V are classified in Volume II by their discriminant and by whether it is a square. W<sub>p</sub> has discriminant of exponent 2 and is of the split kind. The inert kind, where the two cheap terms exist only over a quadratic extension, is the natural next example; Lemma 6 suggests its extra cost is again at most polynomial.

## 7. Checks

All in exact rational arithmetic.

| Claim | Checked for |
|---|---|
| p·W<sub>p</sub> = (e₁ + pe₂)³ − e₁³ and the three-term decomposition of W<sub>p</sub> | p = 2, 3, 5, 7 |
| W is not a sum of two products modulo p (exhaustive) | p = 2, 3, 5, 7 |
| The identity of Lemma 5 over V, with all coefficients in V | (p, n) = (5, 2), (7, 3), (11, 3) |
| The identity of Lemma 5 over an extension, with all coefficients integral at p | p = 2 with degree 2 (n = 1) and degree 3 (n = 2, 3); p = 3 with degree 2 (n = 2, 3) |

Not checked by computation: Lemma 6, which is a formal argument, and Proposition 2, whose proof is short. No rank over V of a tensor power was computed directly; the theorem bounds it.

## 8. Code

No dependencies beyond Python. The first script takes a few seconds, the second about a minute.

~~~python
"""First checks for tensors of order three over V = Z_(p).
W' = ((e1 + p e2)^(x3) - e1^(x3)) / p.   Exact arithmetic throughout."""
from fractions import Fraction as Fr
from itertools import product
import sys
def outer(a, b, c): return {(i, j, k): a[i]*b[j]*c[k] for i in range(len(a)) for j in range(len(b)) for k in range(len(c))}
def add(S, T, x=1):
    R = dict(S)
    for key, v in T.items(): R[key] = R.get(key, 0) + x*v
    return R
def scale(T, x): return {k: x*v for k, v in T.items()}
def kron(S, T, n2):
    return {(i*n2 + a, j*n2 + b, k*n2 + c): v*w for (i, j, k), v in S.items() for (a, b, c), w in T.items()}
def eq(S, T): return all(S.get(k, 0) == T.get(k, 0) for k in set(S) | set(T))
def A(s):                       # ((e1 + s e2)^3 - e1^3)/s = W + s Wbar + s^2 E, defined for every s
    return {(i, j, k): Fr(s)**(i + j + k - 1) for i, j, k in product(range(2), repeat=3) if i + j + k >= 1}
def val(x, p):
    x = Fr(x)
    if x == 0: return 99
    v = 0; n, d = x.numerator, x.denominator
    while n % p == 0: n //= p; v += 1
    while d % p == 0: d //= p; v -= 1
    return v
for p in (2, 3, 5, 7):
    Wp = A(p)
    u, e1, e2 = [1, p], [1, 0], [0, 1]
    assert eq(scale(Wp, p), add(outer(u, u, u), outer(e1, e1, e1), -1))                    # p W' has two terms
    three = add(add(outer(e2, e1, e1), outer([1, 0], [0, 1], [1, 0])), outer([0, 1], [1, p], [1, 0]))
    # slice k=1 is [[0,1],[1,p]] = e1 (x) e2 + e2 (x) (1,p) ; slice k=2 is (1,p) (x) (1,p)
    dec = add(add(outer(e1, e2, e1), outer(e2, [1, p], e1)), outer(u, u, e2))
    assert eq(Wp, dec)
    # residue: W has rank 3 over F_p (not a sum of two rank-one tensors)
    W = {(i, j, k): 1 for i, j, k in product(range(2), repeat=3) if i + j + k == 1}
    vecs = list(product(range(p), repeat=2))
    def key(T): return tuple(T.get(k, 0) % p for k in product(range(2), repeat=3))
    ones = {key(outer(a, b, c)) for a in vecs for b in vecs for c in vecs}
    two = any(tuple((w - t) % p for w, t in zip(key(W), o)) in ones for o in ones)
    print('p=%d  pW\' = u^3 - e1^3: ok   W\' = three unit terms: ok   W is a sum of two rank-one tensors mod p: %s' % (p, two))
def power(T, m):
    R = T; n = 2
    for _ in range(m - 1): R = kron(R, T, 2); n *= 2
    return R
print()
for p, m in ((5, 2), (7, 3), (11, 3)):
    nodes = list(range(1, 2*m + 1)); assert 2*m <= p - 1
    E = {(1, 1, 1): Fr(1)}; Em = power(E, m)
    target = power(A(p), m)
    total = {}; coeffs = []
    for i, si in enumerate(nodes):
        l = Fr(1)
        for j, sj in enumerate(nodes):
            if j != i: l *= Fr(p - sj, si - sj)
        coeffs.append(l); total = add(total, power(A(si), m), l)
    cE = Fr(p)**(2*m) - sum(l*Fr(s)**(2*m) for l, s in zip(coeffs, nodes))
    total = add(total, Em, cE)
    print('p=%d m=%d  W\'^(x%d) = sum of %d terms of rank %d + one term of rank 1: %s   least valuation of a coefficient %d   bound %d against 3^m = %d' % (
        p, m, m, 2*m, 2**m, eq(total, target), min(val(c, p) for c in coeffs + [cE]), 2*m*2**m + 1, 3**m))
print()
print('largest block length m = (p-1)/2 and the resulting bound on the growth rate of rank over V')
for p in (3, 5, 7, 11, 13, 17, 19, 23, 31, 61, 127, 1021):
    best = min(((2*m*2**m + 1)**(1.0/m), m) for m in range(1, (p - 1)//2 + 1))
    print('  p=%5d  m up to %4d  best (2m*2^m+1)^(1/m) = %.4f at m=%d  -> rate at most %.4f' % (p, (p - 1)//2, best[0], best[1], min(3.0, best[0])))
~~~

~~~python
"""Check the interpolation identity over an unramified extension V_d = Z_(p)[x]/(g), g irreducible mod p,
which supplies p^d - 1 nodes with unit differences. Elements are lists of d rationals (coefficients of 1, x, ...)."""
from fractions import Fraction as Fr
from itertools import product
class Ext:
    def __init__(s, p, g): s.p, s.g, s.d = p, [Fr(c) for c in g], len(g) - 1       # g monic, low degree first
    def const(s, c): return tuple([Fr(c)] + [Fr(0)]*(s.d - 1))
    def add(s, a, b): return tuple(x + y for x, y in zip(a, b))
    def sub(s, a, b): return tuple(x - y for x, y in zip(a, b))
    def mul(s, a, b):
        r = [Fr(0)]*(2*s.d - 1)
        for i, x in enumerate(a):
            if x:
                for j, y in enumerate(b): r[i + j] += x*y
        for k in range(2*s.d - 2, s.d - 1, -1):
            c = r[k]; r[k] = Fr(0)
            for j in range(s.d): r[k - s.d + j] -= c*s.g[j]
        return tuple(r[:s.d])
    def inv(s, a):                                 # solve a*b = 1 as a linear system
        d = s.d; M = [[Fr(0)]*(d + 1) for _ in range(d)]
        for j in range(d):
            e = tuple(Fr(1) if i == j else Fr(0) for i in range(d)); col = s.mul(a, e)
            for i in range(d): M[i][j] = col[i]
        M[0][d] = Fr(1)
        for c in range(d):
            piv = next(r for r in range(c, d) if M[r][c] != 0); M[c], M[piv] = M[piv], M[c]
            M[c] = [x/M[c][c] for x in M[c]]
            for r in range(d):
                if r != c and M[r][c] != 0: M[r] = [x - M[r][c]*y for x, y in zip(M[r], M[c])]
        return tuple(M[i][d] for i in range(d))
    def integral(s, a): return all(x.denominator % s.p != 0 for x in a)
    def is_unit(s, a): return s.integral(a) and s.integral(s.inv(a))
    def power(s, a, n):
        r = s.const(1)
        for _ in range(n): r = s.mul(r, a)
        return r
def check(p, g, m):
    K = Ext(p, g); d = K.d
    nodes = [tuple(Fr(c) for c in t) for t in product(range(p), repeat=d) if any(t)][:2*m]
    assert len(nodes) == 2*m
    assert all(K.is_unit(a) for a in nodes) and all(K.is_unit(K.sub(a, b)) for i, a in enumerate(nodes) for b in nodes[:i])
    P = K.const(p)
    idx = list(product(range(2), repeat=3))
    def A(sv): return {t: K.power(sv, sum(t) - 1) for t in idx if sum(t) >= 1}
    def kron(S, T, n2): return {(i*n2 + a, j*n2 + b, k*n2 + c): K.mul(v, w) for (i, j, k), v in S.items() for (a, b, c), w in T.items()}
    def tpow(T):
        R = T
        for _ in range(m - 1): R = kron(R, T, 2)
        return R
    target = tpow(A(P)); total = {}; coeffs = []
    for i, si in enumerate(nodes):
        l = K.const(1)
        for j, sj in enumerate(nodes):
            if j != i: l = K.mul(l, K.mul(K.sub(P, sj), K.inv(K.sub(si, sj))))
        coeffs.append(l)
        for key, v in tpow(A(si)).items(): total[key] = K.add(total.get(key, K.const(0)), K.mul(l, v))
    cE = K.power(P, 2*m)
    for l, sn in zip(coeffs, nodes): cE = K.sub(cE, K.mul(l, K.power(sn, 2*m)))
    top = tuple([2**m - 1]*3); total[top] = K.add(total.get(top, K.const(0)), cE)
    same = all(total.get(k, K.const(0)) == target.get(k, K.const(0)) for k in set(total) | set(target))
    print('p=%d  extension degree %d  m=%d  nodes %d  identity holds: %s  all coefficients integral at p: %s  bound d^3(2m*2^m+1) = %d' % (
        p, d, m, len(nodes), same, all(K.integral(c) for c in coeffs + [cE]), d**3*(2*m*2**m + 1)))
check(2, [1, 1, 1], 1)          # x^2 + x + 1 over F_2: 3 nonzero residues, enough for m = 1
check(2, [1, 1, 0, 1], 2)       # x^3 + x + 1 over F_2: 7 nonzero residues, enough for m <= 3
check(2, [1, 1, 0, 1], 3)
check(3, [1, 0, 1], 2)          # x^2 + 1 over F_3: 8 nonzero residues
check(3, [1, 0, 1], 3)
print()
print('n, least d with p^d >= 2n+1, bound d^3 (2n 2^n + 1), and its n-th root')
for p in (2, 3):
    for n in (10, 100, 1000, 10000):
        d = 1
        while p**d < 2*n + 1: d += 1
        import math
        lg = (3*math.log(d) + math.log(2*n) + n*math.log(2))/n
        print('  p=%d n=%5d d=%2d  n-th root of the bound %.5f' % (p, n, d, math.exp(lg)))
~~~
