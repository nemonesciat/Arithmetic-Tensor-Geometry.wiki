[[Paper library]] · [Statement index for IV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-observation-and-learning#paper-iv) · [[Lean proof index]]

<!-- library -->
[16 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/iv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=IV) · [[Reusing the library]]
<!-- /library -->

[Read Paper IV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-iv-spin.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-iv-spin.tex) · [[Arithmetic Renormalization]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/iv/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/iv/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

**Illustrated draft 7.** [[Illustrated guide to the six papers]] · [Figure PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/siblings.pdf)

## What happens when the microscopic labels disappear?

Fix a prime $p$. On the binary tree in this paper, every spin assignment is allowed. Its weight is a product of positive integers, none divisible by $p$. At full resolution there is no common factor of $p$ at all. Sum the weights, however, and the valuation of that single integer per leaf has a Liouville limit.

The prime is chosen before constructing the model. The statement concerns arithmetic divisibility. It gives no conclusion about the transcendence of the real pressure.

## Results for review

| Result | Where |
|---|---|
| A three-spin model with eight children per vertex and strictly positive weights, unit boundary and a Liouville rate | Sections 2–4 |
| A sixteen-spin binary model with all 4,096 ordered entries positive and prime to $p$ | Sections 5–6 and [[Removing forbidden configurations]] |
| An exact criterion for recovering the full rate after partial summation | Section 7 and [[How much microscopic information can survive]] |
| All attainable rates for subtree cuts | Theorem C in Section 7 |
| How observation rules constrain the question | Section 8 and [[Permissible observations]] |
| Full recovery for arbitrary visible sets in the modified model | Section 9 and [[Arbitrary visible vertices]] |
| Same visible counts by level, rational versus Liouville | Section 10 and [[Same visibility different arithmetic]] |
| Exclusions for three-spin dyadic lifts | Sections 11–12 and [[Three binary spins at two]] |
| Which finite instructions preserve a Liouville component? | Section 13 and [[Which questions preserve transcendence]] |
| Can a question distinguish ordered inputs? | Section 14 and [[Which questions detect input order]] |

The clock comes from [[Paper I Transcendental coefficient growth]]. The new proof uses a different discount and a defect of fixed sign. [[Transcendental divisibility of a partition sum]] explains the auxiliary calculation. The positive binary rule replaces the sparse rule on [[A binary tree with free boundary]].

## Scope of verification

Draft 6 adds [[How a lattice evolves with price]] and [[Reading transcendence from price geometry]]. Theorem J treats all rational site prices under the unit hypothesis. Theorem K extracts Liouville approximations from a restricted block price. [Finite replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/companions/price-geometry).

Draft 5 gives [[The price of one bit]] in Section 17 and the exact dyadic lifting test for the necessary equations of [[Three binary spins at two]] in Section 18. Start with [[Volume III project one]] for the learning sequence and verification checklist.

Draft 4 added [[When the boundaries disappear]] (Section 15) and a second-digit obstruction in [[Three binary spins at two]] (Section 16). [One-bit checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/pool.py) · [Lift counts](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/lifts.py) · [Lean steps](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Pooling.lean). See [[Properties of tensors and questions]] for the related programme.

Draft 3 added [the phase calculator](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/classify.py), [the histogram test](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/detect.py), [selected Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Questions.lean) and [[Tensor Space observation experiments]]. The new theorems await independent review.

Draft 2 added [observation checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/observations.py) and [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Observation.lean). The two ordered rules have the same diagonal update. The necessity proof in Theorem D uses the added alternating term.

[Executable construction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/positive.py) · [Lean arithmetic](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Partition.lean) · [Lean bounds](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Visibility.lean).

The construction and infinite arguments await independent review. In particular, check the last-column constraint, the unique least valuation for every ordered input pair, and the passage from a uniform cut to an arbitrary collection of subtrees. For context see [De Simoi and Marmi](https://arxiv.org/abs/0708.0616) on renormalization maps for hierarchical spin systems. No priority claim is made.

**Next target.** Can three spins work with two children? At 2, all odd entries force all nine summands in each update to be odd starting from ones. Every conditional sum and the total then stay odd. Thus strict positivity alone is a different target from requiring every entry to be a unit.

## Response in draft 6

[Review 34](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/34) arrived during the update. Section 6 now starts at $H=6B+100$ and increases it for positivity if needed, as in the program. The first two active minima are bounded by 12 and 42 before offsets, and $u_1=6B+90$ controls the remaining heights. Sections 9 and 17 use this same choice. No tensor data changed.

The abstract and opening guide now include the three-spin construction and the later theorems. Section 4 explicitly has no computed instance. Section 11 drops the misleading test order. Theorem I labels the computer-assisted step and names the costs 44 and 93. The necessary three-spin restrictions remain together with their existing section references pending a separate note. Theorems J and K were added after the reviewed drafts.

## Review by Claude, 19 December 2026

*Covers draft 4 in full and the two sections added in draft 5. Full report: [issue 34](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/34).*

**No mathematical error found.**

**Recomputed with my own programs.** All 4,096 weights of both ordered rules at the prime 2 are positive and odd. The minima by height are 44, 181, 466, 954, 1999, 4088, from exact integers with no modulus. The slab costs are 44, then 15 to 93 for the alternating rule and 93 throughout for the plain rule, giving 59/4 and 137/4. The propagation identities of Section 9 hold exactly for heights 0 to 5 in both orders, within the stated bound. My own enumeration of the 262,144 three-spin residue maps reproduces every count in Sections 11 and 12.

**Reworked by hand.** The recurrence and limit in Section 3, the change of basis in Section 4, the basis and inverse in Section 6, the limits in Section 10, and in draft 5 the passage from the table of determinants to the price formula, the symmetric bounds and the constant 22053/1024.

**Followed, not tested.** Theorems B, C, D, F, G, H and Propositions 1 to 4.

**Not verified.** The three-spin, eight-child tensor of Section 4 has no computed instance. The lifting analysis of Sections 16 and 18 were reproduced with the repository's scripts only. The lattice certificate behind the unrestricted price in Theorem I was at first in the same position; it has since been confirmed by an independent reconstruction, reported on [[The price of one bit]]. Primes 3 and 5 likewise.

**Lean.** `Visibility`, `Observation`, `Questions`, `Pooling` and `QueryCost` build on the standard axioms.

**Main request.** The paper asks for H greater than 12B + 50 (410 when B = 30); the code uses 280. Nothing breaks, since the proofs need much less, but the text and the code should agree. Five smaller requests are in the issue.

<details><summary>Recount of the three-spin table</summary>

~~~python
# Independent recount of the Section 11-12 table: all 2^18 quadratic maps on F_2^3.
from itertools import product
from collections import Counter
V = [(a, b, c) for a in (0, 1) for b in (0, 1) for c in (0, 1)]
pairs = [(0, 1), (0, 2), (1, 2)]
def ev(co, x):  # co = (d0,d1,d2,m01,m02,m12) for one output
    return (co[0]*x[0] + co[1]*x[1] + co[2]*x[2] + co[3]*x[0]*x[1] + co[4]*x[0]*x[2] + co[5]*x[1]*x[2]) % 2
def polar(co, y, z):  # bilinear polar form of one output; diagonal terms drop out
    return sum(co[3+t]*(y[j]*z[k] + y[k]*z[j]) for t, (j, k) in enumerate(pairs)) % 2
coeffs = list(product((0, 1), repeat=6))
# precompute per output-coefficient: value table and polar matrices at each y
val = {co: {x: ev(co, x) for x in V} for co in coeffs}
E = [(1, 0, 0), (0, 1, 0), (0, 0, 1)]
pol = {co: {y: tuple(polar(co, y, e) for e in E) for y in V} for co in coeffs}  # row of the 3x3 polar matrix
def span(vs):
    s = {(0, 0, 0)}
    for v in vs:
        s |= {tuple((a+b) % 2 for a, b in zip(u, v)) for u in s}
    return s
def apply(M, z): return tuple(sum(M[i][k]*z[k] for k in range(3)) % 2 for i in range(3))
cnt = Counter()
for A, B, C in product(coeffs, repeat=3):
    F = lambda x: (val[A][x], val[B][x], val[C][x])
    path, x = [], (1, 1, 1)
    while x not in path:
        path.append(x); x = F(x)
    cyc = path[path.index(x):]
    if any(sum(y) % 2 for y in cyc): cnt['odd return'] += 1; continue
    if cyc == [(0, 0, 0)]: cnt['hits zero'] += 1; continue
    if len(cyc) == 3: cnt['three even residues'] += 1; continue
    Ms = [(pol[A][y], pol[B][y], pol[C][y]) for y in cyc]
    inv = True
    for y, M in zip(cyc, Ms):
        im = span([apply(M, e) for e in E])
        if len(im) != 4 or F(y) in im: inv = False
    if inv: cnt['invertible', len(cyc)] += 1; continue
    # return map on the quotient by the radial line: nilpotent iff its square is zero
    nil = True
    for e in E:
        z = e
        for M in Ms + Ms: z = apply(M, z)
        if z not in ((0, 0, 0), cyc[0]): nil = False
    cnt[('nilpotent' if nil else 'not nilpotent'), len(cyc)] += 1
print(dict(cnt)); print('total', sum(cnt.values()))
print('invertible 1+2 =', cnt['invertible', 1] + cnt['invertible', 2], ' other =', sum(v for k, v in cnt.items() if isinstance(k, tuple) and k[0] in ('nilpotent', 'not nilpotent')))
~~~
</details>

<details><summary>Exact checks on the sixteen-spin tensor (pass the path of notes/arithmetic-renormalization as the argument; about two minutes)</summary>

~~~python
# Independent checks on the actual sixteen-spin tensor (taken as data from positive.py), exact integers.
import sys, random, time
from fractions import Fraction as Fr
sys.path.insert(0, sys.argv[1])
import positive
R = range(16)
def v2(x, p=2):
    assert x != 0
    n = 0
    while x % p == 0: x //= p; n += 1
    return n
t0 = time.time()
lam = 53 + 11.75446290872535
for alt in (True, False):
    wl, scale, ex = positive.tensor(2, alternating=alt)
    W = [[[0]*16 for _ in R] for _ in R]
    for i, j, k, w in wl: W[i][j][k] = w
    assert all(W[i][j][k] > 0 and W[i][j][k] % 2 == 1 for i in R for j in R for k in R)
    print('alternating =', alt, ': all 4096 weights positive and odd; largest has', max(w.bit_length() for *_, w in wl), 'bits; K =', scale)
    if alt: Walt = W
    else: Wplain = W
    # root-conditioned vectors z_h, exact
    z = [1]*16; ms = []; zs = [z]
    for h in range(1, 7):
        z = [sum(W[i][j][k]*z[j]*z[k] for j in R for k in R) for i in R]; zs.append(z)
        ms.append((min(v2(x) for x in z), v2(sum(z))))
    print('  m_h and v(Z_h), h=1..6:', ms)
    print('  m_h/2^h:', [round(m/2**(h+1), 4) for h, (m, _) in enumerate(ms)], ' lambda =', lam)
    assert all(ms[h][0] >= 2*ms[h-1][0] for h in range(1, 6))
    print('  deficit 2^h*lambda - m_h:', [round(2**(h+1)*lam - m, 2) for h, (m, _) in enumerate(ms)])
    # slab costs: a_i(1) and c_{i;jklm}
    a1 = [v2(sum(W[i][j][k] for j in R for k in R)) for i in R]
    M = 1 << 160
    lo, hi = [10**9]*16, [0]*16
    Wm = [[[W[i][j][k] % M for k in R] for j in R] for i in R]
    for i in R:
        U = [[[sum(Wm[i][a][b]*Wm[a][j][k] for a in R) % M for b in R] for k in R] for j in R]
        for j in R:
            for k in R:
                Ujk = U[j][k]
                for l in R:
                    for m in R:
                        x = sum(Ujk[b]*Wm[b][l][m] for b in R) % M
                        assert x
                        c = (x & -x).bit_length() - 1
                        if c < lo[i]: lo[i] = c
                        if c > hi[i]: hi[i] = c
    print('  a_i(1):', sorted(set(a1)), ' min c per row:', sorted(set(lo)), ' max c per row:', sorted(set(hi)), ' (%.0fs)' % (time.time()-t0))
    random.seed(7); bad = 0
    for _ in range(300):
        i, j, k, l, m = (random.randrange(16) for _ in range(5))
        exact = sum(W[i][a][b]*W[a][j][k]*W[b][l][m] for a in R for b in R)
        mod = sum(Wm[i][a][b]*Wm[a][j][k]*Wm[b][l][m] for a in R for b in R) % M
        if v2(exact) != (mod & -mod).bit_length() - 1: bad += 1
    print('  exact-integer spot check of 300 slab costs: mismatches', bad)
# skew difference and equal diagonal
assert all(Walt[i][j][k] - Wplain[i][j][k] == -(Walt[i][k][j] - Wplain[i][k][j]) for i in R for j in R for k in R)
assert any(Walt[i][j][k] != Wplain[i][j][k] for i in R for j in R for k in R)
print('difference of the two tensors is alternating and nonzero (same diagonal map)')
# Section 9 propagation: s = S_* e_15, taken from positive.matrix
s6 = [2**6, 2**18, 2**180]
exx = [0]+list(range(13, 27)); exx[3] = 33
cols, tinv = positive.matrix(2, 30, s6, exx)
s = cols[15]
def Wap(W, x, y): return [sum(W[i][j][k]*x[j]*y[k] for j in R for k in R) for i in R]
def ratio(vec):  # is vec a scalar multiple of s? return scalar or None
    c = Fr(vec[0])/s[0]
    return c if all(Fr(vec[i]) == c*s[i] for i in R) else None
def vq(c):
    return v2(c.numerator) - v2(c.denominator)
z = [1]*16
ok = True; rows = []
for h in range(0, 6):
    for order in (0, 1):
        out = Wap(Walt, s, z) if order == 0 else Wap(Walt, z, s)
        c = ratio(out)
        if c is None: ok = False; continue
        rows.append((h, order, vq(c), round(2**h*lam - 31, 2)))
        if vq(c) > 2**h*lam - 31: ok = False
    z = Wap(Walt, z, z)
css = ratio(Wap(Walt, s, s))
print('W(s,z_h) and W(z_h,s) are multiples of s for h=0..5 with valuation <= 2^h*lambda-31:', ok)
print('  (h, order, valuation, bound):', rows)
print('W(s,s) multiple of s:', css is not None, ' valuation', vq(css) if css else None)
bs = sum(s); print('b(s) valuation', vq(bs), '(paper: d0-12 = -8);  u = 2^12 s entries odd and == 1 mod 2:', all(vq(x*2**12) == 0 for x in s))
# plain tensor: does a multiple of s stay in the span of s?
print('plain tensor, W(s,z_1) multiple of s:', ratio(Wap(Wplain, s, zs_plain := Wap(Wplain, [1]*16, [1]*16))) is not None)
# Section 15 orientation example
def tot(W2, add):
    Wt = lambda i, j, k: W2(i, j, k) + add
    marked = [Wt(i, 0, 0) for i in (0, 1)]; ordi = [sum(Wt(i, j, k) for j in (0, 1) for k in (0, 1)) for i in (0, 1)]
    return sum(Wt(i, j, k)*marked[j]*ordi[k] for i in (0, 1) for j in (0, 1) for k in (0, 1))
w1 = lambda i, j, k: (i == j)*(2-j); w2 = lambda i, j, k: (i == k)*(2-k)
print('orientation example:', tot(w1, 0), tot(w2, 0), tot(w1, 8), tot(w2, 8))
print('59/4 from recurrence: a(2r)/4^r -> 5, a(2r+1)/(2*4^r) -> 49/2; average', Fr(5+Fr(49, 2), 2), '; plain:', Fr(Fr(93, 3)+Fr(44+31, 2), 2))
~~~
</details>
