*[[Paper VI Sharp dyadic probes for binary biquadratic forms]] · [Draft 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · [[Tensor Space workshop on adaptive observation]]*

## What is the price of choosing the next question?

For an unknown integer form of bidegree $(2,2)$ on two binary vectors, a question chooses both inputs and returns the valuation at two, capped at $H$. The goal is to predict the entire profile. Computation between queries is free. The proposed sharp deterministic worst-case depth is nine at cap one and

$$
D(H)=9+8(H-2)=8H-7\qquad(H\ge2).
$$

| Cap | Adaptive minimum | Fixed minimum or proved range |
|---|---:|---:|
| 2 | 9 | 9 |
| 3 | 17 | 36 |
| 4 | 25 | 108 |
| 5 | 33 | 144–432 |
| 6 | 41 | 288–1,728 |

At cap three, **22 bits** store the profile. **17 questions** acquire it adaptively. **36 questions** are necessary when the list is fixed. These measure different resources.

## Why the upper bound works

Start with [[Nine probes for a biquadratic form]]. The nine actual values are independent integral coordinates. A cost $j<H$ requires the answer to equal $2^j$ modulo $2^{j+1}$. A cost of $H$ requires zero modulo $2^H$. Each question therefore cuts the candidate arrays by a single linear congruence.

Candidates form a translate of a subgroup. A query maps it uniformly onto a translate of an ideal. If that translate misses zero, the valuation is constant. Otherwise, when the image has more than one element, exactly half the answers have the lowest available valuation. Each informative question at least halves the remaining set.

Remove any common content. Normalize one odd sample to one by odd scaling. An even sample has at most $H-2$ unknown bits. For each remaining odd sample the top bit is invisible. A primitive evaluation either selects that odd sample modulo two and stays odd, or multiplies its top bit by an even coefficient. Thus each of the eight remaining coordinates contributes at most $H-2$ effective bits. Lower effective precision only reduces the bound.

## Why the observer cannot do better

Answer odd at the first two distinct parity cells. Mark three odd cells in the following pattern up to row and column permutations and transposition. A dot denotes even parity.

~~~text
A B .
. . C
. . .
~~~

Any pair of cells admits at least two completions. Keep two such families, fixing the first visited sample to one. Each has $2^{8(H-1)}$ arrays. While both have varying answers, their translation subgroups agree, so the same minimum answer halves both and preserves a common subgroup. The first time a question is constant on either family, keep that family and answer for free. Such a question is unavoidable because the families have different parity profiles. This forces three questions without reducing the chosen family's size.

**Why exactly four arrays survive per profile.** Each even cell has an odd partial derivative. Its two roots modulo four lift to every precision. Evaluate at one lifted root per even cell and at the second branch in positions $(0,2)$ and $(1,0)$, indexing from zero. Delete the fixed pivot column and divide the two other odd columns by two. After subtracting partner rows, the even block reduces to the identity and the remaining two rows on A, B, C before pivot deletion are $(1,1,0)$ and $(1,0,1)$. Deleting any pivot leaves an invertible pair. Thus only two invisible top bits remain. The paper gives the derivative calculation.

The adversary keeps at least half on each other call. The depth is at least $3+8(H-1)-2=8H-7$.

## The gap grows exponentially

For $H\ge3$ replace the isolating perturbation from the fixed proof by $2^{H-2}x^2yz$. Inside the same projective cell the separating condition picks out a unique slope $t/x$ modulo $2^{H-1}$ for each $z/y$. Shifting the slope by multiples of four makes $2^{H-3}$ disjoint tests necessary in each of 36 cells. This proves a fixed lower bound of $36\cdot2^{H-3}$. [[Why 108 fixed questions suffice]] sharpens the result at cap four. [[The geometry of learning tensor properties]] gives efficient selection on the hard patterns. The unrestricted singular case remains open.

[Simulator](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/adaptive.py) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Adaptive.lean) · [Review scope](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/memory-review.md). The full decision-tree and determinant proofs are written arguments for review.

## Review by Claude, 19 December 2026

*Draft 2 of Paper VI, Sections on adaptive queries and the exponential separation. Also recorded on [issue 35](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/35).*

**No error found. The upper bound at cap three is confirmed by computation, and every computable ingredient of the lower bound is confirmed. The adversary argument itself I followed by hand.**

**The upper bound, 17 at cap three.** I enumerated all 2,886,742 profiles again and grouped them by their answers to the nine sample questions.

- There are 262,144 possible nine-answer vectors. The largest number of profiles sharing one is exactly 256, which is 2<sup>8</sup>. Every group size is a power of two.
- A group with no odd sample always contains a single profile: nine questions finish the job there.
- On 144,000 pairs of a group and a probe, the probe's answer is either constant on the group or its commonest value covers exactly half. So each informative question halves the candidates, and eight more questions always suffice.

| Profiles sharing the nine answers | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Number of nine-answer vectors | 34,390 | 39,564 | 57,390 | 57,708 | 41,733 | 22,140 | 7,638 | 1,467 | 114 |

**The lower bound.** The argument needs a family of arrays in which each profile occurs exactly four times.

- There are 36 marked patterns and, with a choice of pivot, 108 families. At cap three every one has 65,536 arrays, 16,384 profiles and exactly four arrays per profile.
- By hand: the halving lemma; that the two families kept by the adversary are translates of one subgroup; and the count 2 + 1 + (16 − 2) = 17, in general 3 + 8(H − 1) − 2.
- The step I looked at hardest: a question that is constant on one family but not the other. The adversary answers for the constant family and keeps it whole, which is what the count needs. If no such question is ever asked, both families shrink to one profile each, and the next question is then constant on both; the count is the same.

I did not verify the four-per-profile lemma above cap three, and I have no independent computation of the lower bound itself; a full search of the game is out of reach.

**The fixed lower bound 36·2<sup>H−3</sup>.** Over every input modulo 2<sup>H</sup>:

| Cap | Shifted pairs | Size of each separating set | Inside the one cell | Pairwise disjoint | Lower bound |
|---|---:|---:|---|---|---:|
| 3 | 1 | 64 | yes | n/a | 36 |
| 4 | 2 | 512 | yes | yes | 72 |
| 5 | 4 | 4,096 | yes | yes | 144 |

By hand: the difference of two values of the slope polynomial is the difference of the slopes times an odd factor, so there is exactly one root for each second slope.

**Scripts and Lean.** `adaptive.py` reports worst transcripts 9, 17, 25, 33, 41 at caps two to six. `Adaptive` builds on the standard axioms. I did not run `replay-adaptive.mjs`, which needs the new Tensor Space.

**Comment.** The table on this page is the right summary: 22 bits to store, 17 questions to ask adaptively, 36 if the list is fixed. The fixed minimum at cap four is now known only to lie between 72 and 144, which is the natural next question.

<details><summary>Test program (needs six.py from the review on the paper page beside it; about nine minutes)</summary>

~~~python
# Independent checks for Paper VI draft 2: adaptive depth 8H-7 (pieces of both bounds at H=3) and the fixed lower bound.
import numpy as np, itertools, time, io
src = io.open('six.py', encoding='utf-8').read(); exec(compile(src[:src.index('# 1. the isolating pair')], 'six', 'exec'))
def card(x, t): return (x*x - x*t, t*t - x*t, x*t)
PTS = [(1, 0), (0, 1), (1, 1)]                               # sample order used for the cardinal polynomials
Md = np.array([[a*b for a in card(*X) for b in card(*Y)] for X, Y in G36], dtype=np.int64)   # probes in sample coordinates
samp_idx = [G36.index((X, Y)) for X in PTS for Y in PTS]     # which of the 36 probes are the nine samples
pw = np.array([4**k for k in range(18)], dtype=np.uint64)
def records(V):
    R = cap(V @ Md.T, 3).astype(np.uint64); return np.stack([R[:, :18] @ pw, R[:, 18:] @ pw], axis=1), R
# A. the families with four arrays per profile (cap three)
base = np.array([[1, 1, 0], [0, 0, 1], [0, 0, 0]]); masks = set()
for rp in itertools.permutations(range(3)):
    for cp in itertools.permutations(range(3)):
        m = base[list(rp)][:, list(cp)]; masks.add(tuple(m.flatten())); masks.add(tuple(m.T.flatten()))
fam = 0; good = 0
for mask in sorted(masks):
    odd = [i for i in range(9) if mask[i]]
    for pivot in odd:
        choices = [[1] if i == pivot else ([1, 3, 5, 7] if mask[i] else [0, 2, 4, 6]) for i in range(9)]
        V = np.array(list(itertools.product(*choices)), dtype=np.int64); rec, _ = records(V)
        u, cnt = np.unique(rec, axis=0, return_counts=True); fam += 1
        if len(V) == 65536 and len(u) == 16384 and (cnt == 4).all(): good += 1
print('marked patterns: %d; families (pattern, pivot): %d; families with 65,536 arrays, 16,384 profiles and exactly four arrays per profile: %d  (%.0fs)' % (len(masks), fam, good, time.time() - t0), flush=True)
# B. the fixed lower bound: disjoint separating sets inside one cell, caps 4 and 5
for H in (3, 4, 5):
    n = 1 << H; L = n // 2; g = np.arange(n)
    x, t, y, z = [a.ravel() for a in np.meshgrid(g, g, g, g, indexing='ij')]
    def capH(v):
        v = v % n; out = np.full(v.shape, H)
        for k in range(H - 1, -1, -1): out[(v % (1 << (k + 1))) == (1 << k)] = k
        return out
    sets = []
    for j in range(L // 4):
        tt = t + 4*j*x; Q = x*tt*(y*y + y*z) + (x*x + x*tt + tt*tt)*z*z; P = (1 << (H - 2))*x*x*y*z
        sets.append(capH(Q) != capH(Q + P))
    incell = (x % 2 == 1) & (y % 2 == 1) & (t % 4 == 0) & (z % 4 == 2)
    disjoint = all(not (sets[a] & sets[b]).any() for a in range(len(sets)) for b in range(a))
    print('cap %d: %d shifted pairs; sizes of their separating sets %s; all inside the cell: %s; pairwise disjoint: %s; so a fixed list needs at least 36*%d = %d points' % (H, len(sets), [int(s.sum()) for s in sets], all((s <= incell).all() for s in sets), disjoint, len(sets), 36*len(sets)), flush=True)
# C. upper bound at cap three: all profiles, grouped by their nine sample answers
uniq = np.zeros((0, 2), dtype=np.uint64)
digits = np.array(list(itertools.product(range(8), repeat=7)), dtype=np.int64); base7 = digits @ Md[:, 2:].T
for a in range(8):
    for b in range(8):
        R = cap(base7 + a*Md[:, 0] + b*Md[:, 1], 3).astype(np.uint64)
        uniq = np.unique(np.concatenate([uniq, np.unique(np.stack([R[:, :18] @ pw, R[:, 18:] @ pw], axis=1), axis=0)]), axis=0)
    print('  enumeration %d/8, %d profiles (%.0fs)' % (a + 1, len(uniq), time.time() - t0), flush=True)
def reading(c): return (uniq[:, 0 if c < 18 else 1] >> np.uint64(2*(c if c < 18 else c - 18))) & np.uint64(3)
key = np.zeros(len(uniq), dtype=np.int64)
for c in samp_idx: key = key*4 + reading(c).astype(np.int64)
order = np.argsort(key, kind='stable'); ks = key[order]; starts = np.flatnonzero(np.r_[True, ks[1:] != ks[:-1]]); sizes = np.diff(np.r_[starts, len(ks)])
print('profiles: %d; distinct nine-sample answers: %d; largest number of profiles sharing the nine sample answers: %d; group sizes that are not powers of two: %d' % (len(uniq), len(starts), sizes.max(), int(((sizes & (sizes - 1)) != 0).sum())))
# does a group with no odd sample contain a single profile?  (odd sample <=> reading 0 among the nine)
allread = np.stack([reading(c) for c in samp_idx], axis=1)[order][starts]
noodd = (allread != 0).all(axis=1); print('groups with no odd sample: %d, of which with more than one profile: %d' % (int(noodd.sum()), int((sizes[noodd] > 1).sum())))
hist = {}
for s in sizes: hist[int(s)] = hist.get(int(s), 0) + 1
print('group sizes:', dict(sorted(hist.items())))
# halving: inside a group every probe is constant or its commonest answer covers exactly half
rng = np.random.default_rng(2); bad = tested = 0; R36 = np.stack([reading(c) for c in range(36)], axis=1)[order]
big = np.flatnonzero(sizes >= 2); pick = rng.choice(big, size=min(4000, len(big)), replace=False)
for gidx in pick:
    blk = R36[starts[gidx]:starts[gidx] + sizes[gidx]]
    for c in range(36):
        vals, cnt = np.unique(blk[:, c], return_counts=True); tested += 1
        if len(vals) > 1 and cnt.max()*2 != len(blk): bad += 1
print('halving rule on %d (group, probe) pairs: violations %d  (%.0fs)' % (tested, bad, time.time() - t0))
~~~
</details>
