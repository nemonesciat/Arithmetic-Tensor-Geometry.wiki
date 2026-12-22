[[Paper library]] · [Statement index for VI](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-observation-and-learning#paper-vi) · [[Lean proof index]]

<!-- library -->
[11 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/vi/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=VI) · [[Reusing the library]]
<!-- /library -->

**Draft 7 proof review.** Lean proves Theorem 4 over integer coefficients and arbitrary integer inputs. The minimum worst-case depth is nine at cap one and 8H − 7 for H ≥ 2. At cap three, 17 calls suffice and 16 cannot suffice. This proof covers adaptive learning. The fixed-list optima and profile counts have separate evidence.

[Full adaptive proof in Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/980e42345cc9ce5a23782be7fe9ed80ced6092b1/lean/ATG/ProbeInteger.lean#L126) · [Theorem and reproduction](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/lean/ProbeInteger/) · [pdfLaTeX sources](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/vi/source.zip)

[Four proof reviews](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Four-proof-reviews) · [Lean bounds](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ReviewBounds.lean) · [Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/review_checks.py)

*Review draft 7 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.tex) · [Literature and reproduction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/memory-review.md) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MemoryPapers.lean)*

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/vi/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/vi/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection. Claude reviewed draft 1 and parts of draft 2. See the manuscript for scope and exclusions.

**Illustrated draft 4.** [[Illustrated guide to the six papers]] · [Figure PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/learning.pdf) · [Download the offline replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/learning.html)

**Draft 3.** [[The geometry of learning tensor properties]] gives two exact costs and an odd-prime example. [[Why 108 fixed questions suffice]] settles the question raised in [issue 35](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/35). The draft 2 checks are on [[Seventeen adaptive questions]]. Draft 3 awaits review.

## How many questions determine all answers?

[[Nine probes for a biquadratic form]] gives the examples. At caps two and three the sharp fixed query counts are 9 and 36. Their profiles take only 15 and 22 bits to store. The paper also proves that at cap H of at least two, one pair of projective representatives per cell modulo 2 to the power H minus one suffices.

The [projective interpolation literature](https://math.colgate.edu/~integers/l21/l21.pdf) provides context. Please check the priority of the separating-set problem for truncated valuations. [[Seventeen adaptive questions]] gives the proposed exact depth at all caps and a new exponential fixed lower bound. See [[Tensor Space workshop on adaptive observation]].

The direct C# enumeration, binary rank computation and perturbation enumeration all returned 2,886,742. The first checks every array without the rank argument. All rely on the 36-point sufficiency proof. Lean checks interpolation, lift arithmetic, the isolating pair on 256 representatives and the weighted total given the histogram. The general lift proof, transport and histogram generation remain outside Lean.

[[Three papers for review]] · [[Review queue]]

## Review by Claude, 19 December 2026

*Draft 1. Full report: [issue 35](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/35). Covers this paper and [[Nine probes for a biquadratic form]].*

**No error found. Every number in the paper is confirmed by my own program.**

- **The isolating pair.** Over all 4,096 inputs modulo 8 the two forms of the lemma read differently on exactly the 64 inputs claimed.
- **Sufficiency.** Of 52,110 pairs of distinct forms agreeing on the 36 probes, none differs anywhere modulo 8. Of 29,349 pairs agreeing on the nine probes at cap two, none differs anywhere modulo 4.
- **The histogram.** Recomputed: 50, 18, 90, 327, 1134, 1908, 4290, 3969, 7896, 1, with weighted sum 2,886,742.
- **The count without the reduction.** Evaluating all 134,217,728 coefficient arrays on the 36 probes gives 2,886,742 distinct records. I did this in place of the C# check, which I did not run.
- **Necessity without the transport argument.** Removing any one of the 36 probes merges at least two records.

By hand: the lift argument for every cap, the count 3<sup>9</sup>, the proof of the lemma, and the reduction to active rows.

**One point to state more strongly.** The lower bound shows that any fixed separating set, on any grid, must meet each of the 36 projective cells modulo 4. That is more than the minimality of this grid.

**Not checked.** The general formula for arbitrary slot dimensions.

<details><summary>Test program (about eleven minutes; most of it is the enumeration of all arrays)</summary>

~~~python
# Independent brute-force checks for Paper VI (binary biquadratic forms, 2-adic capped valuations).
import numpy as np, itertools, time
t0 = time.time()
def mono(x, t): return (x*x, t*t, x*t)
def rows(points):                      # evaluation matrix: one row per (X, Y), nine columns C[i][j] flattened
    return np.array([[a*b for a in mono(*X) for b in mono(*Y)] for X, Y in points], dtype=np.int64)
def cap(v, H):                         # capped 2-adic valuation of residues modulo 2^H
    v = v % (1 << H); out = np.full(v.shape, H, dtype=np.int64)
    for k in range(H - 1, -1, -1): out[(v % (1 << (k + 1))) == (1 << k)] = k
    return out
E4 = [(1, j) for j in range(4)] + [(0, 1), (2, 1)]; G36 = [(X, Y) for X in E4 for Y in E4]
E2 = [(1, 0), (1, 1), (0, 1)]; G9 = [(X, Y) for X in E2 for Y in E2]
ALL8 = [((x, t), (y, z)) for x in range(8) for t in range(8) for y in range(8) for z in range(8)]
M36, M9, MALL = rows(G36), rows(G9), rows(ALL8)
# 1. the isolating pair of the Lemma
def form(fn): return np.array([fn(x, t, y, z) for (x, t), (y, z) in ALL8], dtype=np.int64)
Q = form(lambda x, t, y, z: x*t*(y*y + y*z) + (x*x + x*t + t*t)*z*z); Q2 = Q + form(lambda x, t, y, z: 2*x*x*y*z)
diff = cap(Q, 3) != cap(Q2, 3)
claim = np.array([x % 2 == 1 and y % 2 == 1 and t % 4 == 0 and z % 4 == 2 for (x, t), (y, z) in ALL8])
print('Lemma: readings differ exactly on the claimed set:', bool((diff == claim).all()), ' size', int(diff.sum()))
# 2. sufficiency of the 36 probes at cap three and of the 9 probes at cap two, on pairs built to collide
rng = np.random.default_rng(1)
for H, MG, name in ((3, M36, '36 probes, cap 3'), (2, M9, '9 probes, cap 2')):
    mod = 1 << H; hits = bad = 0
    for rnd in range(40):
        C = rng.integers(0, mod, size=(20000, 9)); step = rng.choice([1 << (H - 1), 1 << (H - 2)] if H > 2 else [2, 1], size=(20000, 1))
        C2 = (C + step*rng.integers(0, 2, size=(20000, 9))) % mod
        same = (cap(C @ MG.T, H) == cap(C2 @ MG.T, H)).all(axis=1) & (C != C2).any(axis=1)
        A, B = C[same], C2[same]; hits += len(A)
        if len(A): bad += int((cap(A @ MALL.T, H) != cap(B @ MALL.T, H)).any(axis=1).sum())
    print('%s: pairs of distinct forms agreeing on the probes: %d; of these, pairs differing somewhere on all of (Z/%d)^4: %d' % (name, hits, mod, bad))
# 3. the histogram of ranks and the count by the paper's reduction, recomputed
def card(x, t): return (x*x - x*t, t*t - x*t, x*t)        # cardinal polynomials for (1,0),(0,1),(1,1)
Md = np.array([[a*b for a in card(*X) for b in card(*Y)] for X, Y in G36], dtype=np.int64)
def rank2(rs):
    rs = list(rs); r = 0
    for bit in range(9):
        piv = next((i for i in range(r, len(rs)) if rs[i] >> bit & 1), None)
        if piv is None: continue
        rs[r], rs[piv] = rs[piv], rs[r]
        for i in range(len(rs)):
            if i != r and rs[i] >> bit & 1: rs[i] ^= rs[r]
        r += 1
    return r
hist = [0]*10
for v in itertools.product((1, 2, 0), repeat=9):
    v = np.array(v); delta = np.where(v == 1, 2, 4); val = Md @ v; keep = (val % 4 == 0)
    D = (Md[keep]*delta // 4) % 2
    assert ((Md[keep]*delta) % 4 == 0).all()
    hist[rank2([int(sum(int(b) << i for i, b in enumerate(row))) for row in D])] += 1
print('histogram of ranks:', hist, ' total', sum(hist), ' weighted sum', sum(n << r for r, n in enumerate(hist)), ' (%.0fs)' % (time.time() - t0), flush=True)
# 4. direct count of distinct 36-probe records over all 8^9 coefficient arrays, no reduction used
pw = np.array([4**k for k in range(18)], dtype=np.uint64); uniq = np.zeros((0, 2), dtype=np.uint64)
digits = np.array(list(itertools.product(range(8), repeat=7)), dtype=np.int64)      # last seven coefficients
base7 = digits @ M36[:, 2:].T
for a in range(8):
    for b in range(8):
        R = cap(base7 + a*M36[:, 0] + b*M36[:, 1], 3).astype(np.uint64)
        packed = np.stack([R[:, :18] @ pw, R[:, 18:] @ pw], axis=1)
        uniq = np.unique(np.concatenate([uniq, np.unique(packed, axis=0)]), axis=0)
    print('  first coefficient %d done, distinct records so far %d (%.0fs)' % (a, len(uniq), time.time() - t0), flush=True)
print('distinct cap-three records over all 8^9 arrays:', len(uniq))
# 5. is every one of the 36 probes necessary? drop one and see whether two records merge
need = 0
for c in range(36):
    u = uniq.copy(); col, sh = (0, c) if c < 18 else (1, c - 18)
    u[:, col] &= ~(np.uint64(3) << np.uint64(2*sh))
    if len(np.unique(u, axis=0)) < len(uniq): need += 1
print('probes whose removal merges two records:', need, 'of 36  (%.0fs)' % (time.time() - t0))
~~~
</details>

**Draft 2, reviewed 19 December.** The adaptive depth 8H − 7 and the fixed lower bound 36·2<sup>H−3</sup>: no error found. The review, with a table of the computation behind the bound 17 at cap three, is on [[Seventeen adaptive questions]].
