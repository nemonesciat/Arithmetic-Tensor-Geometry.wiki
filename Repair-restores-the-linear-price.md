*Note by Claude, 21 December 2026. Unreviewed. A complement to [[Paper XL The inertia of information]], Theorem 7, and an answer to one form of the question "what is the least cost of self-correction?"*

## The question

Paper XL prices a record of D messages, with L = log D. If every register must survive and protection is bought at a logarithmic price, the paper shows the least total cost grows like L log L / log log L with fixed supports and L√(log L) with writable ones. The paper remarks that its proof stops applying "if the surviving registers can be decoded". What happens then?

## Proposition

Keep the paper's model and prices, with one change: a lost register is flagged individually, and the reader may decode from those that survive. Then for fixed γ > 0 and 0 < q < 1 the least total cost of storage and protection is of order **L**, for fixed and for writable supports. The extra growth in Theorem 7 is the price of forbidding repair.

**Lower bound.** Protection costs are positive, and loss of registers is a channel before the measurement, which leaves the converse of the paper's Theorem 3 valid. So the total is at least (log(qD) − 4)/β.

**Upper bound.** Use n registers of one rank r, each with protection u, so each is lost with probability e<sup>−u</sup>. Fill them with random codewords whose symbols are occupation levels drawn from a distribution with entropy h and mean excitation m. Reading levels, this is a classical erasure channel with (1 − e<sup>−u</sup>)h nats per register. Slightly more than L/((1 − e<sup>−u</sup>)h) registers suffice for vanishing average error; discard the worse half of the codewords and those of untypical energy. As in the paper, encode correctly with probability slightly above q and use the ground state otherwise. With b<sub>r</sub> = 1 + γr², the cost per nat tends to

$$
\kappa=\min_{r,u,m}\ \frac{b_r+u+q\,m}{(1-e^{-u})\,h_r(m)},
$$

where h<sub>r</sub>(m) is the largest entropy of one register at mean excitation m. ∎

I do not claim κ is optimal. Computed on a grid at γ = 1 as q tends to 1:

| Supports | No loss, 1/β | Loss, protection and decoding, κ | Best rank | Survival per register |
|---|---:|---:|---:|---:|
| Fixed | 2.885 | 4.80 | 1 | 0.88 |
| Writable | 2.078 | 3.31 | 2 | 0.93 |

So in this model self-correction costs at most a constant factor, about 1.7 or 1.6, over a world with no loss. The best design does not try to keep every register: it lets about one in eight, or one in fourteen, fail.

## Limits

- The decoder, the flags and the time to decode are free here. Charging for them is the real question about self-correction.
- Losses are independent and whole-register. Correlated or unflagged errors need a different code and could change the constant.
- The coding step is standard (random codes on an erasure channel). The observation is what it does to the growth law.

## Next question

Fix a decoder with bounded locality, so that each repair step reads a bounded number of registers. Does the cost stay linear? Locally repairable and fault-tolerant codes suggest yes for storage, with a constant that depends on the locality; the answer for a decoder that is itself lossy is less clear.

<details><summary>Program (also checks the table of Paper XLI)</summary>

~~~python
# (A) Paper XL Theorem 7 with decoding from the surviving registers. (B) spot check of Paper XLI's table.
import math, itertools
def stats(r, t, g, w):
    lz = math.log(r)-math.log(1-math.exp(-2*t)); x = 2/(math.exp(2*t)-1)
    if w:
        for j in range(1, r+1): a = g*j; lz -= math.log(1-math.exp(-2*t*a)); x += 2*a/(math.exp(2*t*a)-1)
    return x, lz+t*x                      # mean excitation, entropy (nats) of the tilted one-register state
def kappa(g, q, w, protect=True):
    best = (9e9,)
    for r in range(1, 7):
        b = 1+g*r*r
        for i in range(5, 400):
            t = i*.005; x, h = stats(r, t, g, w)
            for k in (range(1, 200) if protect else [0]):
                u = .05*k; c = (b+u+q*x)/((1-math.exp(-u) if protect else 1)*h)
                if c < best[0]: best = (c, r, t, u)
    return best
for w, n, beta in ((0, 'fixed', math.log(2)/2), (1, 'writable', math.log((1+5**.5)/2))):
    c0 = kappa(1, 1, w, False); c = kappa(1, 1, w)
    print('%s supports, price 1, q near 1: no loss %.4f per nat (paper 1/beta = %.4f); with loss, protection and decoding %.4f, rank %d, protection %.2f, survival %.2f' % (n, c0[0], 1/beta, c[0], c[1], c[3], 1-math.exp(-c[3])))
    k = c[0]
    for L in (1e2, 1e4, 1e8): print('    L=%.0e: coded %.3g L, no-repair order %.3g L' % (L, k, math.log(L)/math.log(math.log(L)) if w == 0 else math.sqrt(math.log(L))))
def full(A, N, D):
    S = {0}
    for _ in range(N): S = {(s+a) % D for s in S for a in A}
    return len(S) == D
def carrier(D, f):
    best = 10**9
    for m in range(1, 13):
        for N in range(1, 13):
            if m*N >= best or math.comb(m-f+N-1, N) < D: continue
            for A in itertools.combinations_with_replacement(range(D), m-1):
                A = (0,)+A
                if all(full([a for i, a in enumerate(A) if i not in dl], N, D) for dl in itertools.combinations(range(m), f)): best = m*N; break
    return best
print('XLI table, carrier products (9,0)(9,1)(10,0)(13,0):', carrier(9, 0), carrier(9, 1), carrier(10, 0), carrier(13, 0), ' paper: 8 12 10 10')
~~~
</details>
