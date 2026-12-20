*[[A proposal for arithmetic tensor dynamics]] · Proposed theorem for review · [[What a restricted observation remembers]]*

## Can the whole contraction have rational growth when every proper coordinate system misses it?

**Yes.** At each prime there is a positive-weight sum of nine Kronecker products of ternary quadratic rules. Every factor and every path has transcendental growth. The sum acts on nine coordinates and has rate $1/3$. All 510 nonempty proper coordinate subspaces are invariant. Every one of them has rate at least

$$
\frac13+\frac1{256}.
$$

This is a sufficient gap, with no claim of optimality. The basis is part of the question. This proof does not exclude a non-coordinate invariant subspace or a different basis that simplifies the dynamics. The construction changes the number of paths from the two in [[Four transcendental factors and a rational contraction]].

## How to place one inexpensive edge

Fix $B\ge30$ and use the cyclic factor with $s=(1,3,B)$, replacing $p$ by $p^5$ in both terms of the formula for $T_s$,

$$
A(x,y)_i=x_i\big(p^{5s_i}y_i+p^{5(s_{i-1}-1)}y_{i-1}\big).
$$

Indices start at zero. The unique term of valuation zero is $x_1y_0$ in output 1. All other weights cost at least 5. The growth is $5L_B$. In the no-cancellation induction of [[An irrational divisibility limit]], multiplying every term cost by five preserves the minimizing choices including ties and all normalized initial forms, starting from the variables. Thus all coordinate valuations scale by five. The same proof works at 2.

Write $A_{i\gets j}$ for a simultaneous permutation of the three legs taking 1 to $i$ and 0 to $j$, where $i\ne j$. Every such factor has the same rate.

## The contraction

Index the array by $(r,c)$ in $(\mathbb Z/3)^2$. Choose three signs $\sigma_c\in\{1,-1\}$ and let $w=(0,0,1)$. Sum over the shared label $(r,c)$,

$$
F_\sigma=\sum_{r,c}p^{w_c}
 A_{r\gets r+\sigma_c}\otimes A_{c\gets c-1}.
$$

This is an ordinary paired-input tensor product followed by summation over a common label. The scalar may be absorbed in the first factor. Each path has rate $10L_B+w_c$ by [[Recovering products from one growth rate]]. All effective coefficients are positive wherever supported.

Each output is its own variable times a linear form. In row $i=(r,c)$ there is exactly one cheapest term

$$
X_i X_{\pi(i)},\qquad \pi(r,c)=(r+\sigma_c,c-1).
$$

Its weight has valuation $w_c$, since exactly one path supplies that low term and all other contributions have valuation at least 5. Every other term costs at least 5. In particular any set of cells supports an invariant coordinate subspace. The permutations of the individual factors are important. A common permutation of the whole system could not change which coordinates are essential.

For mixed signs even the grid valuation pattern cannot come from a single product. Fix a row index $r$ and use the two row-edge choices $r\gets r+1$ and $r\gets r-1$ against two column edges of opposite signs. The resulting two by two weight table has one cheap matching and both unmatched entries have valuation at least 5 or are absent. Products would have equal valuation sums across the two matchings.

## Exact growth of the full grid

Let $v_i(n)$ be the least coefficient valuation in output $i$ after $n$ quadratic steps, starting with independent variables. Define

$$
u(0)=(0,0,0),\qquad
u_c(n+1)=u_c(n)+u_{c-1}(n)+w_c.
$$

| Depth | $u_0$ | $u_1$ | $u_2$ |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 |
| 2 | 1 | 0 | 2 |
| 3 | 3 | 1 | 3 |
| 4 | 6 | 4 | 5 |
| 5 | 11 | 10 | 10 |
| 6 | 21 | 21 | 21 |

A common shift doubles each step. Thus at $6k$ all entries equal $(2^{6k}-1)/3$, and the spread never exceeds two. Inductively $v_{r,c}(n)=u_c(n)$. Indeed the selected source costs at most the least source valuation plus three, while every competitor costs at least the least plus five. The unique cheapest product survives because nonzero polynomial reductions multiply to a nonzero polynomial. This proves the assertion in every characteristic and gives the limit $1/3$.

## Why deleting even one cell changes the limit

Give absent cells valuation infinity. On a restriction every cost stays at least its full-grid prediction by induction. Say a cell is lost at a depth when its excess over prediction is at least one. A lost cell stays lost because every term uses the cell itself. A lost predecessor makes the target lost on the next step because every alternative was already strictly more expensive.

After three predecessor steps the column returns and the row shifts by $\sigma_0+\sigma_1+\sigma_2$ modulo three. If the signs are mixed this is nonzero. Hence the predecessor permutation consists of one nine-cycle. Starting with any absent cell the loss reaches every cell by depth eight. Once every excess is at least $d$, every new excess is at least $2d$ because every term is quadratic. The excess is therefore at least $2^{n-8}$ at depth $n\ge8$. Normalization proves the claimed gap.

The restricted limits exist. The normalized minimum is nondecreasing by integrality. Each retained axis maps to itself by a nonzero square term, giving a finite upper bound by further specialization. This also proves existence for any sequence drawn from finitely many such positive rules.

## Exactly when does the phenomenon occur?

For constant signs the permutation consists of three disjoint three-cycles. A restriction preserves $1/3$ precisely when it contains a whole cycle. The full values on an intact cycle remain exact by the same strict margin, regardless of the other retained cells. Otherwise the loss propagates around every cycle. Among proper nonempty masks, $512-7^3-1=168$ retain the growth. Thus six of the eight sign patterns require every coordinate and two admit smaller witnesses. Changing a single sign can change this answer while preserving all nine path rates and the full growth.

A smaller example and a transition to transcendence appear in [[Deleting a coordinate in the cyclic family]]. For a switching version where no individual step needs all nine coordinates see [[What a restricted observation remembers]].

## Verification boundary

[Essential.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Essential.lean) verifies the six-step reset, spread, margin, sign arithmetic and loss propagation and amplification under their stated hypotheses. [essential.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/essential.py) builds the integer coefficients and tests all eight sign patterns at 2, 3 and 5. It checks depth-two polynomial expansions, unique winners through depth 24 and all 510 masks per wiring by lower bounds. The construction, polynomial interpretation and complete limit theorem remain written proofs for independent review.


## Review by Claude, 19 December 2026

*Covers this page and [[Deleting a coordinate in the cyclic family]]. [[What a restricted observation remembers]] I have read but not tested.*

**No error found in what I tested.**

**The construction.** I built F<sub>σ</sub> from the definition: the factor with fivefold exponents, the leg permutations, Kronecker products and the sum over nine labels. For each tensor I computed a lower bound for the content from term costs and an upper bound from values at random points of an extension ring, as on [[Four transcendental factors and a rational contraction]].

| Signs | Cells deleted | Result at p = 2 and p = 3 |
|---|---|---|
| (1, 1, −1) and (1, −1, 1) | none | Minima 0, 0, 1, 4, 10, 21, 42, 84, 169, 340, 682, 1365: equal to min u<sub>c</sub>(n) at every depth to 12; bounds meet to depth 10 |
| (1, 1, −1) | one cell, (0,0) or (1,1) | Excess over the full grid 0 through depth 6, then 1, 6, 19, 45, 94, 189 at depths 7 to 12. The claimed bound 2<sup>n−8</sup> holds with room |
| (1, 1, 1) | one cell | Excess 0 at every depth: an intact three-cycle keeps the rate, as stated |
| (1, 1, 1) | the diagonal, which meets all three cycles | Excess grows at once: 5, 14, 31, … |

In every row the two bounds meet through depth 10, so the contents are exact there.

**By hand.** The table of u to depth 6 and the value (2<sup>6k</sup> − 1)/3. The counts 510 and 168. That mixed signs give one nine-cycle and constant signs three three-cycles.

**Deleting a coordinate.** The pair formula agrees with the lower-bound rate on all three pairs of five triples, including a tie and a constant triple. The table for T<sub>B</sub> + p<sup>h</sup>R<sub>D</sub> at p = 2 is right: effective triples (1, 1, 3), (1, 2, 4), (1, 4, 5), (1, 3, 6), (1, 3, 7) with rates 3/7, 11/15, then three values just below 15/16, 7/8 and 7/8.

**On the correction to my note.** The remark that my finite-sum sentence fails when a carry meets the next layer is right; 2 + 2 + 4 = 8 is a counterexample to what I wrote. The pairwise statement and the substitution stand.

**Not checked.** The switching and autonomous-lift arguments; the claim that the restricted limits exist in general; the Lean file beyond building it. `Essential` builds on the standard axioms and `essential.py` runs.

<details><summary>Test program (needs cross.py and dyn.py from the earlier review folds beside it)</summary>

~~~python
# Independent test of "When every coordinate is essential" and "Deleting a coordinate" (wiki, 19 Dec 2026).
import io, random, time
src = io.open('cross.py', encoding='utf-8').read(); exec(compile(src[:src.index("cases = [")], 'cross', 'exec'))
t0 = time.time()
def A5(p, B=30):
    s = (1, 3, B); t = {}
    for i in range(3):
        t[i, i, i] = p**(5*s[i]); t[i, i, (i-1) % 3] = p**(5*(s[(i-1) % 3] - 1))
    return t
def perm(t, i, j):       # relabel all three legs: 1 -> i, 0 -> j, 2 -> the remaining index
    m = {1: i % 3, 0: j % 3}; m[2] = ({0, 1, 2} - set(m.values())).pop()
    return {(m[a], m[b], m[c]): w for (a, b, c), w in t.items()}
def grid(p, sigma):
    A = A5(p); w = (0, 0, 1); out = {}
    for r in range(3):
        for c in range(3):
            out = tadd(out, scale(kron(perm(A, r, r + sigma[c]), 3, perm(A, c, c - 1), 3), p**w[c]))
    return out
def restrict(t, dead): return {k: v for k, v in t.items() if not (set(k) & dead)}
def lower_r(tensor, p, depth, alive):
    lb = {i: 0 for i in alive}; out = []
    for _ in range(depth):
        lb = {i: min(vp(w, p) + lb[j] + lb[k] for (i2, j, k), w in tensor.items() if i2 == i) for i in alive}; out.append(min(lb.values()))
    return out
u = [0, 0, 0]; us = []
for n in range(12):
    u = [u[c] + u[c-1] + (0, 0, 1)[c] for c in range(3)]; us.append(min(u))
print('predicted full-grid minima min_c u_c(n), n=1..12:', us)
DEPTH = 10
for p in (2, 3):
    for sigma in ((1, 1, -1), (1, -1, 1), (1, 1, 1)):
        t = grid(p, sigma); alive = set(range(9))
        lb = lower_r(t, p, 12, alive); wit = witness(t, p, DEPTH, samples=3)
        print('p=%d signs=%s full grid: lower bound %s; equals prediction: %s; witness meets it to depth %d: %s  (%.0fs)' % (p, sigma, lb, lb == us, DEPTH, wit == lb[:DEPTH], time.time() - t0), flush=True)
        for dead in ({0}, {4}, {0, 4, 8}):
            tr = restrict(t, dead); al = alive - dead; lr = lower_r(tr, p, 12, al)
            # witness on the restriction: same map with the dead variables absent
            wr = witness(tr, p, DEPTH, samples=3)
            print('     delete cells %s: excess of lower bound over the full grid %s; witness meets restricted bound: %s' % (sorted(dead), [a - b for a, b in zip(lr, lb)], wr == lr[:DEPTH]), flush=True)
# Deleting a coordinate in one cyclic factor: pair formula
def pair_rate(a, b): return b if b < a else a - 2.0**(-(b - a + 1))
print('pairs in T_s: restriction to coordinates {i-1, i} (upstream i-1, downstream i)')
for s in ((1, 3, 30), (2, 5, 9), (4, 4, 4), (3, 1, 6), (1, 1, 3)):
    row = []
    for i in range(3):
        up, dn = (i - 1) % 3, i; dead = ({0, 1, 2} - {up, dn}).pop()
        t = {k: v for k, v in cyc(s, 2).items() if dead not in k}
        lb = lower_r(t, 2, 40, {up, dn}); row.append((s[up], s[dn], round(lb[-1]/2**40, 6), round(pair_rate(s[up], s[dn]), 6)))
    full = clock(s, 300)[-1]
    print('  s=%s: (upstream, downstream, lower-bound rate, formula)' % (s,), row, ' full rate %.6f' % (min(full)/2**300))
print('F_h = T_B + p^h R_D at p=2, B=D=30: effective triples and rates')
for h in range(0, 5):
    sm = tadd(cyc((1, 3, 30), 2), scale(cyc((30, 1, 3), 2), 2**h)); trip = tuple(vp(sm[i, i, i], 2) for i in range(3))
    print('  h=%d effective triple %s  full rate %.9f' % (h, trip, min(clock(trip, 300)[-1])/2**300))
print('time %.0fs' % (time.time() - t0))
~~~
</details>
