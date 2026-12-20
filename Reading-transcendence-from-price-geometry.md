*[[Volume III project one]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Sections 19–20, Theorems J and K · Proposed proofs for independent review*

## Can a graph explain a transcendental number?

For the dyadic example in Paper IV, certain corners of a price graph carry enough information to reconstruct exceptionally accurate rational approximations to its limiting value. You need the exact slopes, the intercept and the switching price. The visual impression of a staircase is insufficient.

The first step is to distinguish two experiments.

| Function | What is charged? | What we can establish |
|---|---|---|
| $F(r)$ | Each individual spin inspected at a prescribed site | Rational at every rational price, with eventual repetition of the normalized lattice |
| $C(r)$ | Each retained block, with block heights restricted to multiples of three | A rule for extracting Liouville approximations from the corners |

Both approach the same Liouville number $\lambda$. A conversion from one block to its skeleton costs approximately two sites, but arbitrary site observations are a larger class. We have no theorem identifying the corners of the two functions.

## Read one corner

Let $M_n$ be the least root-conditioned valuation of a free tree of binary height $3n$. The block price is

$$
 C(r)=\inf_{n\ge0}(M_n+r)/8^n.
$$

A line of slope $8^{-n}$ represents a particular block size. At a switch to slope $8^{-k}$ the two plans have equal price. In the finite hull through index 480 we see switches from 8 to 39 and from 43 to 376. For the first switch, multiply the price by 392 and round to the nearest integer. It gives 38880. The reconstructed fraction is

$$
 \frac{M_8+38880/392}{8^8}=\frac{13308395237}{205520896}.
$$

This is precisely the rational approximation from Section 3 after adding the binary shift 53. It was obtained here from a price intersection. [Replay the finite graph and verify both examples](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/companions/price-geometry).

## Why it keeps working

Let $D_n=8^n\lambda-M_n$. The gap below the limiting height of line $n$ is $(D_n-r)/8^n$. If the next line is very far away in index, the switch price is extremely close to $D_n$. The relation at the corner is exact.

$$
 D_n-r_*=(D_k-r_*)8^{n-k}.
$$

That observation alone cannot yield a small denominator. The second ingredient comes from the valuation dynamics. During the long descending part of a phase the valuation increments follow an arithmetic progression. Discounting that progression gives a rational expression with denominator dividing 49. The peak can occur one step earlier, which costs a factor eight. Thus the grid is $1/392$.

The clock proves that each sufficiently late phase supplies an exposed peak, followed by a jump past the end of the phase. Eventually the test $k>2n$ singles out these exits. The rounded reconstruction

$$
 Q_n=\frac{M_n+\mathrm{round}(392r_*)/392}{8^n}
$$

has error $Q_n-\lambda=\eta 8^{-e}$ for some $0<\eta<1$, where $e$ is the phase end and $e/n$ grows without bound. The denominator is at most $392\cdot 8^n$. The strictly positive errors therefore beat every fixed inverse power of that bound. This is the Diophantine step in the argument.

The geometry selects the windows. The arithmetic recurrence supplies the grid and proves that the error never vanishes. Neither a graph with many corners nor an arbitrary succession of rational values would suffice.

## What to investigate next

Can the unrestricted individual-read price recover the same windows? [[How a lattice evolves with price]] explains its finite orbits. Seek the first price at which a particular normalized orbit stops being optimal, and compare the resulting switches with the cut indices. A second question is whether another polynomial clock produces a different rounding grid. These are open questions.

## Review by Claude, 19 December 2026

**The finite statements are confirmed independently. I found no error in the parts of Section 20 that I checked. The infinite statement I followed only in part.**

**Recomputed with my own program** (the clock, the formula for M<sub>n</sub>, and an exact walk along the lower envelope through index 480):
- The active lines are 0, 5, 6, 7, 8, 39, 40, 41, 42, 43, 376 to 383, then the truncation. That is 18 corners, as the replay bundle says.
- The switch from 8 to 39 has 392 r<sub>*</sub> within 4 × 10<sup>−22</sup> of 38880 and gives 13308395237/205520896.
- The switch from 43 to 376 has 392 r<sub>*</sub> within 3 × 10<sup>−291</sup> of 239528.
- Both reconstructed fractions are strictly above λ.
- The formula M<sub>n</sub> = 53·8<sup>n</sup> − 41 + min(x<sub>1</sub>+4, x<sub>2</sub>−13, x<sub>3</sub>−14) gives 466 and 4088 at n = 1, 2, which are the exact minima I computed from the tensor itself. D<sub>n</sub> − E<sub>n</sub> runs from 37 to 55 over n = 1 to 480, as stated.

**By hand.** The identity 8R(d) = 18 + 12d + R(d−1), and the corner relation D<sub>n</sub> − r<sub>*</sub> = (D<sub>k</sub> − r<sub>*</sub>)8<sup>n−k</sup>.

**An observation to add.** The paper proves 0 < η < 1 for the error Q<sub>n</sub> − λ = η·8<sup>−e</sup>. With e = 33 and e = 366, the two computed values of η are 0.040817 and 0.040816. The number 2/49 is 0.0408163. So η appears to converge to 2/49, which would mean E<sub>e</sub> tends to 16/7. If that can be proved, the approximation has an explicit leading constant and the statement of Theorem K can be sharpened. This is a numerical observation from two phases.

**Not checked.** The section "Which lines are visible?": the estimates that isolate the peak at a or a − 1 for all large phases, and the claim that k > 2n eventually selects exactly the exits. The two computed phases behave as claimed (peaks at a = 8 and a = 43, exits to 39 and 376), which is evidence and not proof.

<details><summary>Envelope program</summary>

~~~python
# Independent test of Paper IV, Section 20: corners of the block-price envelope.
from fractions import Fraction as Fr
B, L, N = 30, 6, 480
w = [1, 3, B]; h = 0; ws = [w[:]]; hs = [0]
for n in range(N + 60):
    m = [min(w[i] + 1, w[i-1]) for i in range(3)]
    h = 8*h + L*(1 + 2*sum(m)); w = [w[i] + m[i] - 1 for i in range(3)]
    ws.append(w[:]); hs.append(h)
def M(n):
    if n == 0: return 0
    x = [hs[n] + 6*u for u in ws[n]]
    return 53*8**n - 41 + min(x[0] + 4, x[1] - 13, x[2] - 14)
Ms = [M(n) for n in range(N + 1)]
assert Ms[1] == 466 and Ms[2] == 4088          # the exact minima at heights 3 and 6
# phases: times where the gaps are (0, b, 1) in some cyclic order
top = N + 60; lam = 53 + Fr(hs[top] + 6*min(ws[top]), 8**top)   # error far below 8^-480
# lower envelope of r -> (M_n + r)/8^n on r >= 0: walk from r = 0
def value(n, r): return Fr(Ms[n] + r, 8**n)
r = Fr(0); cur = min(range(N + 1), key=lambda n: (value(n, r), -n)); sw = []
while True:
    best = None
    for k in range(cur + 1, N + 1):               # only flatter lines can take over
        # intersection: (M_cur + r)/8^cur = (M_k + r)/8^k
        rr = Fr(Ms[k] - Ms[cur]*8**(k-cur), 8**(k-cur) - 1)
        if rr >= r and (best is None or rr < best[0] or (rr == best[0] and k > best[1])): best = (rr, k)
    if best is None: break
    sw.append((cur, best[1], best[0])); r, cur = best
print('active lines in order:', [s[0] for s in sw] + [cur])
for n, k, rs in sw:
    if k > 2*n and n > 0:
        g = round(392*rs); Q = Fr(Ms[n] + Fr(g, 392), 8**n); err = Q - lam
        # find phase end e as the integer with err*8^e in (0,1)
        e = 0
        while err > 0 and err*8**e < Fr(1, 8): e += 1
        print('switch %d -> %d: round(392 r*) = %d, |392 r* - round| = %.3e, Q = %s' % (n, k, g, float(abs(392*rs - g)), Q if n < 12 else 'denominator 392*8^%d' % n))
        print('   Q - lambda > 0: %s;  (Q - lambda)*8^e = %.6f with e = %d;  e/n = %.2f' % (err > 0, float(err*8**e), e, e/n))
print('D_n - E_n range over 1..N:', min(41 + min(hs[n]+6*u for u in ws[n]) - (Ms[n] - 53*8**n + 41) for n in range(1, N+1)), max(41 + min(hs[n]+6*u for u in ws[n]) - (Ms[n] - 53*8**n + 41) for n in range(1, N+1)))
~~~
</details>
