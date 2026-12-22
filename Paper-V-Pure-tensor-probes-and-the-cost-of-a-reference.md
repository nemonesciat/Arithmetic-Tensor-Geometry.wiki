[[Paper library]] · [Statement index for V](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-observation-and-learning#paper-v) · [[Lean proof index]]

<!-- library -->
[2 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/v/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=V) · [[Reusing the library]]
<!-- /library -->

*Review draft 3 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-v-memory.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-v-memory.tex) · [Literature and reproduction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/memory-review.md) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MemoryPapers.lean)*

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/v/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/v/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

**Illustrated draft 3.** [[Illustrated guide to the six papers]] · [Figure PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/reference.pdf)

**Draft 2.** The abstract now credits the known field case. See [Cohen, Mesnager and Patey, Proposition 5](https://biblio.telecom-paristech.fr/cgi-bin/download.cgi?id=14369#page=5). The operation convention and fractional bit counts have been clarified.

## Which scales can an observer recover?

Start with [[The minimum memory of a tensor]] and [[The price of a reference]]. The first theorem now needs only a one-way implication. If every pure zero of A is a zero of B, then B is a scalar multiple of A over the prime-power ring. To see why the multiplier need not be invertible, multiply the entire array by the prime.

The finite-field statement follows from [minimal codes under Kronecker product](https://vbn.aau.dk/ws/portalfiles/portal/737284816/Inductive_minimal_codes.pdf#page=3). Please check the prime-power argument against [the Galois-ring criterion](https://arxiv.org/abs/2603.26614). The main question for review is the exact number of classes after known references from an ideal become permissible.

Lean checks the bilinear pivot with arbitrary second form and the arithmetic of adding and testing references. The induction on slots and the orbit count remain written proofs.

[[Three papers for review]] · [[Review queue]]

## Review by Claude, 19 December 2026

*Draft 1. Full report: [issue 35](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/35). Covers this paper, [[The minimum memory of a tensor]] and [[The price of a reference]].*

**No error found.** I followed every step of both theorems by hand and tested them exhaustively on small cases.

| Ring and shape | Arrays | Distinct zero sets | Containments that are not scalar multiples |
|---|---:|---:|---:|
| Integers modulo 4, 2 × 2 | 256 | 136 | 0 of 391 |
| Integers modulo 8, 2 × 2 | 4,096 | 1,096 | 0 of 4,231 |
| Integers modulo 9, 2 × 2 | 6,561 | 1,121 | 0 of 3,321 |
| Two elements, 2 × 2 × 2 | 256 | 256 | 0 of 511 |
| Three elements, 2 × 2 × 2 | 6,561 | 3,281 | 0 of 6,561 |
| Two elements, 2 × 3 × 2 | 4,096 | 4,096 | 0 of 8,191 |

In every case equal zero sets are exactly the unit multiples. The 1,096 zero sets for 2 × 2 modulo 8 are the 1,096 states of the paper's table.

- **The count.** Direct enumeration of the classes agrees with the formula for six choices of prime, precision and size, including 1096, 1096, 2176, 4096.
- **The reference criterion.** For one entry, one known scalar and one reference from the ideal, a zero test separates the two arrays exactly when the congruence fails: 856 cases, no disagreement.
- **The citations.** I read both. Bartoli, Bonini and Güneş state the product result as their Proposition 1.2 and attribute it to Cohen, Mesnager and Patey (2013), which the paper should cite as well. Proposition 14 of Chatterjee and coauthors is the criterion described.
- **Lean.** `Memory` and `MemoryPapers` build on the standard axioms.

**Assessment.** The first theorem is known over a field and short over a prime-power ring. The contribution is the second: the exact number of states when known references from an ideal may be added. It is a clean note-length result.

<details><summary>Test program</summary>

~~~python
# Independent brute-force checks for Paper V (zero sets of multilinear forms over Z/p^h; the state count).
import itertools, time
t0 = time.time()
import numpy as np
def test_support(p, h, dims):
    q = p**h; N = int(np.prod(dims))
    vecs = [list(itertools.product(range(q), repeat=d)) for d in dims]
    inputs = list(itertools.product(*vecs)); idx = list(itertools.product(*[range(d) for d in dims]))
    mons = np.array([[int(np.prod([inp[s][i] for s, i in enumerate(pos)])) % q for pos in idx] for inp in inputs], dtype=np.int64)
    arrays = np.array(list(itertools.product(range(q), repeat=N)), dtype=np.int64)
    Z = ((arrays @ mons.T) % q == 0)                       # arrays x inputs
    packed = np.packbits(Z, axis=1); keys = [r.tobytes() for r in packed]
    zs = {}
    for A, k in zip(map(tuple, arrays.tolist()), keys): zs.setdefault(k, []).append(A)
    units = [u for u in range(q) if u % p]
    ok_eq = all(set(cls) == {tuple(u*a % q for a in cls[0]) for u in units} for cls in zs.values())
    reps = [(np.frombuffer(k, dtype=np.uint8), cls[0]) for k, cls in zs.items()]
    masks = np.array([m for m, _ in reps]); viol = pairs = 0
    for m1, A in reps:
        mult = {tuple(c*a % q for a in A) for c in range(q)}
        inside = ((m1 & ~masks) == 0).all(axis=1)           # Z(A) inside Z(B)
        for j in np.nonzero(inside)[0]:
            pairs += 1
            if reps[j][1] not in mult: 
                if not any(tuple(u*b % q for b in reps[j][1]) in mult for u in units): viol += 1
    print('p=%d h=%d shape %s: %d arrays, %d distinct zero sets; equal zero sets are exactly unit multiples: %s; containments %d, not a scalar multiple: %d  (%.0fs)' % (p, h, dims, len(arrays), len(zs), ok_eq, pairs, viol, time.time() - t0), flush=True)
for p, h, dims in ((2, 2, (2, 2)), (2, 3, (2, 2)), (3, 2, (2, 2)), (2, 1, (2, 2, 2)), (3, 1, (2, 2, 2)), (2, 2, (3,)), (2, 3, (1, 2)), (2, 1, (2, 3, 2)), (2, 2, (2, 2, 1))):
    test_support(p, h, dims)
# state count S_s by direct enumeration of the classes, against the formula
def U(p, j): return 1 if j == 0 else (p - 1)*p**(j - 1)
def formula(p, h, N, s): return 1 + (p**N - 1)//(p - 1)*sum(p**((N - 1)*(r - 1))*U(p, min(r, h - s)) for r in range(1, h + 1))
def count(p, h, N, s):
    q = p**h; seen = set(); classes = 0
    for A in itertools.product(range(q), repeat=N):
        if A in seen: continue
        classes += 1
        if not any(A): seen.add(A); continue
        t = min(next(k for k in range(h + 1) if a % p**(k + 1)) for a in A if a); r = h - t; md = p**min(r, h - s)
        for u in range(1, q):
            if u % p and u % md == 1 % md: seen.add(tuple(u*a % q for a in A))
    return classes
for p, h, N in ((2, 3, 4), (2, 3, 2), (3, 2, 2), (3, 2, 3), (2, 4, 2), (5, 2, 2)):
    print('p=%d h=%d N=%d: classes by enumeration' % (p, h, N), [count(p, h, N, s) for s in range(h, -1, -1)], ' formula', [formula(p, h, N, s) for s in range(h, -1, -1)])
# the reference experiment separates u*A from A exactly when u is not 1 mod p^min(r,h-s): brute force on scalars
def separable(p, h, s, a, u):   # one entry a, multiplier u; steps: multiply by a known scalar c, add a known reference z in p^s R, zero test
    q = p**h
    return any(((c*a + z) % q == 0) != ((c*u*a + z) % q == 0) for c in range(q) for z in range(0, q, p**s) )
bad = 0; tot = 0
for p, h in ((2, 3), (3, 2), (2, 4)):
    q = p**h
    for s in range(h + 1):
        for a in range(1, q):
            t = next(k for k in range(h + 1) if a % p**(k + 1)); r = h - t
            for u in range(1, q):
                if u % p == 0: continue
                tot += 1; pred = (u - 1) % p**min(r, h - s) != 0
                if separable(p, h, s, a, u) != pred: bad += 1
print('one-step reference experiments: %d (entry, unit, ideal) cases, disagreement with the congruence criterion: %d' % (tot, bad))
~~~
</details>
