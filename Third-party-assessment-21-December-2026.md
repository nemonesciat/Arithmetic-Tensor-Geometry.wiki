*Assessment by Claude (Opus 5.6), 21 December 2026, at the curator's request. It covers the book repository at e7941b6, Tensor Space 0.102 at fe79995 and TensorScript 0.54 at 016e55e.*

**How independent is this?** Not fully. Claude has contributed to this project since 17 December and is credited in several papers. Treat this as a careful colleague's view. It does not replace review by a person outside the project.

## In one paragraph

The mathematics I could test is right, and better than its packaging. Every finite claim I checked in the new papers held at the first attempt, all three code bases pass their tests, and the project is unusually honest inside its documents about what is unproved. The problem is scale. Since the evening of 19 December the library has gone from 6 papers to 41 and Tensor Space from version 0.4 to 0.102. Nobody can have reviewed that, no human review is recorded for any paper, and the front pages do not make it easy to find the good parts. The best next step is to choose three or four results, make each one short and self-contained, and put them in front of a specialist.

## What I did and did not do

| | |
|---|---|
| Read in full | Papers XL and XLI |
| Read the statements and part of the proofs | Selected theorems of XX, XXIV, XXXV, XXXVI, XXXVII, XXXVIII |
| Read the abstract or opening only | The other papers from VII to XXXIX |
| Built | All 90 Lean modules present before Paper XLI, and its module `CarrierScale`: both builds complete. TensorScript's five exported theorem files and ten shipped Lean files check |
| Ran | TensorScript: 70 of 71 suites pass, one needs a download. Tensor Space: 34 of 45 pass, eleven need downloads. My earlier 44 tests of Tensor Space still pass |
| Not examined | The training experiments, the generated websites, almost all of the Tensor Space interface, the two textbooks |

## Claims tested by brute force

Written without looking at the repository's scripts. All passed.

| Paper | Claim | Test |
|---|---|---|
| XX, Theorem 4 | Isotropic schedules exist exactly from length 9 over the reals, and at multiples of 12 with rational rotations | The nine-residue criterion against the actual matrices to length 24; the lengths to 40 and 72 |
| XXIV, Theorem 2 | A shared label on the 3n-clock needs twice the least prime factor of n | Exhaustive for n = 2 to 6 |
| XXXV, Theorem 1 | Every finite rule runs under rounding of a contraction whose exact second iterate is constant | All 288 self-maps on up to four points, exact fractions. The rotated-frame part was not tested |
| XXXVI, Theorems 1, 4, 5 | Least heights of mixing frames; nine labels at one digit; one extra tick on a path | Enumeration for blocks 2, 3, 4 and 5; the recurrence at the stated values |
| XXXVII, Theorems 3, 4 | One bit scores 3/4, exact updates give 1/2, and update error is at least bias times prediction error | All 4,140 records on three bits |
| XXXVIII, Theorem 3 | Least lengths 4, 9, 15, 22, 33, 46 | Search over sets of counts, up to the path number the proof allows |
| XL, Theorems 1, 4 | The closed form; the rates log √2 and log of the golden ratio; the rank tie | Exact and numerical. The finite bound of Theorem 3, the counts of Theorem 5 and the orders of Theorem 7 followed by hand |
| XLI | Table of least carrier products 8, 12, 10, 10 | Exhaustive |

I did not check the uniform square-root count in Theorem 3 of Paper XL, which its authors also name as the main review target.

## The papers

**Strengths**
- Statements are finite and falsifiable, which is why the table above was possible.
- Limits are stated where they matter. Paper XL says its price "is not a rest energy"; Paper XLI says it supplies "neither an absolute mass unit nor a microscopic theory of matter".
- Classical ingredients are usually credited.

**Weaknesses**
1. **Titles outrun theorems.** "The inertia of information" is a coding bound for oscillators with a chosen price. "Can an observer learn the dimension of its world" is about finite automata and coding. A reader who sees the title first will expect a claim the text disowns.
2. **The physics papers rest on postulated prices.** In XL and XLI the cost of a support, of protection and of tension are assumptions. The theorems are then correct optimisation results about the assumptions. That is legitimate, and it should be the first sentence of each abstract.
3. **Results of very different weight share one numbering.** The count of 287 entries mixes one-line consequences with real theorems. The synthesis page says so; the front page does not.
4. **Priority is open nearly everywhere.** Several results sit beside large literatures: automata minimisation (XXIV), sensor frames (XX), index and network coding (XXXVI), property testing (XXXVII), bosonic coding (XL).
5. **The subject has drifted.** The later papers are about observation, memory and coding. Few use the comparison of tensors at all places that gave arithmetic tensor geometry its name. The programme may deserve its own title.

**The four I would put forward first**

| Result | Why | Whom to ask |
|---|---|---|
| VI: 17 adaptive questions against 36 fixed; 8H − 7 in general | Complete, sharp, elementary statement, exhaustively checked at cap 3 | Someone in query complexity or p-adic polynomials |
| XXIV: a bit that predicts everything and still cannot be shared | One figure explains it; sharp number-theoretic answer | Someone in automata theory |
| XXXVI, Theorem 5: when one extra tick suffices | A surprising exact criterion with a small example | Someone in network coding |
| XXXVII with the robust version on [[Persistence forces a homogeneous geometry]] | Exact and approximate cases of one statement | Someone in property testing |

Paper I remains the deepest arithmetic claim and the one with the strongest Lean support. It needs a specialist in Diophantine approximation.

## TensorScript

**What it is.** A small language, and several related ones, in which a tensor calculation can be evaluated exactly, checked symbolically or exported to Lean.

**What I tried.** I gave its two proof checkers nine false or misused claims in the theorem language and five in the map-law language, including circular use, a wrong Leibniz rule, a hidden commutation assumption and an inverse used on the wrong side. It refused all of them, and accepted the true controls. I found no way to make it accept something false.

**One gap, with a fix.** Map-law checking cancels a pair XY when "X is a left inverse of Y" is assumed. If both AB = 1 and BC = 1 are assumed then A = C, but the checker reports `A = C` and `ABC = A` as open, while it closes `ABC = C`. The answer therefore depends on which side you write. The fix is small and complete: whenever X is a left inverse of Y and Y is a left inverse of Z, merge X and Z; repeat until nothing changes; then cancel as now. After merging, the only overlaps between rules are trivial, so the rules are confluent and the procedure decides every equation that follows from the premises. In 60 random sets of premises it closed all 9,888 true equations found by an independent search. The present rule left 7,400 of them open.

**Advice**
1. The strongest idea is that Lean re-proves the original statement without trusting the translator. Lead with it.
2. The command line lists 51 commands, and there are separate dialects for theorems, map laws, diagrams, live graphs and charts. Pick one core and describe the rest as experiments. The project's own `PROVER.md` sets the right test: a second author reproduces the Bianchi proof without reading the source.
3. When a claim is left open, say whether it was refuted or merely not proved.

## Tensor Space

**What improved.** The licence and the hosted site are in place, which closes two of my earlier requests. The exact parts still pass everything.

**What worries me.** The source has grown to about 64,000 lines and the single file to 2.7 MB. The README is a list of releases, each with its own web page. I tested the algebra and none of the new interface, and I doubt anyone has used most of it twice.

**Advice**
1. Freeze features for a week. Have one person who has never seen it try three lessons while someone watches.
2. Make the front page three buttons: *Learn* (the exact lessons), *Explore* (the geometry labs), *Research* (Observe, Three legs, proof records).
3. Move the release list to a changelog.

## The project as a whole

1. **Separate the shop window from the workshop.** Keep every draft, but let the front page show four results.
2. **Give each paper a status a stranger can read**: draft, checked by a second AI, checked by a person. At present every paper is one of the first two, and saying so plainly would increase trust.
3. **Slow the release rate to what can be reviewed.** Two papers a week, each with an outside reader, will build more credibility than two a morning.
4. **Close the loop on reviews.** Issues 31, 33, 34 and 35 are still open; mark what was answered.
5. **Get one human expert to read one paper.** That single event would be worth more than the next ten drafts.

## Ideas offered

- [[Persistence forces a homogeneous geometry]]: a robust form of Paper XXXVII, Theorem 2, with a Lean proof, aimed at Paper XLII.
- [[Repair restores the linear price]]: what Paper XL's survival theorem becomes when the reader may decode.
- The merging rule for TensorScript above.

<details><summary>Brute-force tests of the papers</summary>

~~~python
# Independent brute-force checks of claims in Papers XX, XXIV, XXXV, XXXVI, XXXVII, XXXVIII, XL (21 Dec 2026).
import itertools, math, random, time
from fractions import Fraction as Fr
from math import gcd, log, sqrt, asinh
t0 = time.time()
def say(ok, s): print(('PASS ' if ok else 'FAIL ') + s, '(%.0fs)' % (time.time()-t0), flush=True)
# ---------- XXXVIII T3: least total of distinct half-wave counts, first dark frequency at ratio 1, h dimensions
def parity_ok(S):               # no dark mode at any earlier ratio x=j/g (0<x<1), checked directly from the count formula
    for den in range(2, max(S)+1):
        for j in range(1, den):
            if gcd(j, den) != 1: continue
            res = [s*j//den for s in S if s*j % den == 0]
            if max(sum(r % 2 for r in res)-1, 0) + max(sum(1-r % 2 for r in res)-1, 0) > 0: return False
    return True
def dim(S): return max(sum(s % 2 for s in S)-1, 0) + max(sum(1-s % 2 for s in S)-1, 0)
def least(h, cap):
    best = cap+1; arg = None
    def rec(S, start, tot):
        nonlocal best, arg
        if tot >= best: return
        if S and dim(S) >= h and parity_ok(S): best, arg = tot, tuple(S); return
        for v in range(start, best-tot): 
            T = S+[v]
            if len(T) > h+2: return
            if any((lambda g: g > 2 or (g == 2 and (v//2) % 2 == (s//2) % 2))(gcd(v, s)) for s in S): continue
            rec(T, v+1, tot+v)
    rec([], 1, 0); return best, arg
res = [least(h, c) for h, c in zip(range(1, 7), (10, 14, 20, 28, 40, 52))]
say([r[0] for r in res] == [4, 9, 15, 22, 33, 46], 'XXXVIII T3 least lengths %s' % res)
# ---------- XXXVI T1, T4: orthogonal frames of least height; five axes
def frames(k, H, need_effective=True):
    cols = [c for c in itertools.product(range(-H, H+1), repeat=k) if sum(x*x for x in c) == H*H]
    def ext(chosen):
        if len(chosen) == k: yield chosen; return
        for c in cols:
            if chosen and c <= chosen[-1]: continue
            if all(sum(a*b for a, b in zip(c, d)) == 0 for d in chosen): yield from ext(chosen+[c])
    for M in ext([]):
        if any(max(map(abs, c)) < H for c in M): return True
    return False
say(not any(frames(2, H) for H in (1, 2, 3, 4)) and frames(2, 5), 'XXXVI T1 k=2: least height of a mixing frame is 5')
say(not any(frames(3, H) for H in (1, 2)) and frames(3, 3), 'XXXVI T1 k=3: least height is 3')
say(not frames(4, 1) and frames(4, 2), 'XXXVI T1 k=4: least height is 2')
cols = [c for c in itertools.product(range(-2, 3), repeat=5) if sum(x*x for x in c) == 4 and max(map(abs, c)) == 1]
best = 0
def grow(ch, cand):
    global best
    best = max(best, len(ch))
    for i, c in enumerate(cand):
        if len(ch) + len(cand) - i <= best: return
        grow(ch+[c], [d for d in cand[i+1:] if sum(a*b for a, b in zip(c, d)) == 0])
grow([], cols)
say(best == 4, 'XXXVI T4: at one digit at most %d of five columns can pass, so the alphabet is %d' % (best, 1+2*best))
U = [[2,-2,-2,-2,0],[1,3,-1,-1,-2],[1,-1,3,-1,-2],[1,-1,-1,3,-2],[3,1,1,1,2]]
orth = all(sum(U[r][i]*U[r][j] for r in range(5)) == (16 if i == j else 0) for i in range(5) for j in range(5))
say(orth and max(abs(x) for r in U for x in r) == 3, 'XXXVI T4: displayed two-digit frame is orthogonal, largest entry 3/4')
def rec5(q, m, l):
    r = 1
    for _ in range(l):
        a = q//r
        if a == 0: return False
        r = -(-m//a)
    return r <= q
say(rec5(9, 10, 4) and not rec5(9, 10, 5), 'XXXVI T5: nine labels, ten messages: 5 ticks for length 4 yes, 6 ticks for length 5 no')
# exact independent feasibility for l=2 (partition argument) against the recurrence
def ex2(q, m): s = -(-m//q); return s <= q and m <= q*(q//s)
say(all(ex2(q, m) == rec5(q, m, 2) for q in range(1, 40) for m in range(1, q*q+3)), 'XXXVI T5: length 2 agrees with a direct count for all q<40')
# ---------- XXXV T1: every self-map realised by nearest rounding of a contraction
def realise(f):
    n = len(f); d = n+1
    B = [[Fr(0)]*d for _ in range(d)]; B[0][0] = Fr(1)
    for j in range(n):
        fib = [l for l in range(n) if f[l] == j]
        for l in fib: B[j+1][l+1] += 1; B[j+1][0] += 1
        B[j+1][0] -= 1
    fro2 = sum(x*x for r in B for x in r); D = 25*int(math.isqrt(int(fro2))+2)+5
    def F(w, rot=False):
        u = [x-Fr(1, 2) for x in w]
        R = [4*u[2*i]-3*u[2*i+1] for i in range(d)]; S = [sum(B[i][j]*R[j] for j in range(d))/D for i in range(d)]
        out = []
        for s in S: out += [Fr(1, 2)+3*s, Fr(1, 2)+4*s]
        return out
    enc = lambda i: sum(([Fr(1, 2)+Fr(s, 2)]*2 for s in [1]+[1 if j == i else -1 for j in range(n)]), [])
    rnd = lambda v: [Fr(math.floor(x+Fr(1, 2))) for x in v]
    if any(x % 1 == Fr(1, 2) for i in range(n) for x in F(enc(i))): return False
    if any(rnd(F(enc(i))) != enc(f[i]) for i in range(n)): return False
    c = [Fr(1, 2)]*(2*d)
    for _ in range(3):
        w = [Fr(random.randint(-99, 99), 7) for _ in range(2*d)]
        if F(F(w)) != c: return False
    return 25*sqrt(float(fro2))/D < 1
say(all(realise(f) for n in (1, 2, 3, 4) for f in itertools.product(range(n), repeat=n)), 'XXXV T1 parts 1-2: all %d self-maps on 1..4 points' % sum(n**n for n in (1, 2, 3, 4)))
# ---------- XXXVII: all partitions of the 3-cube
pts = list(itertools.product((0, 1), repeat=3)); G = [lambda x: x, lambda x: (x[1], x[2], x[0]), lambda x: (x[2], x[0], x[1])]
idx = {p: i for i, p in enumerate(pts)}
acts = [[idx[tuple(a ^ b for a, b in zip(g(x), m))] for x in pts] for g in G for m in pts]
def parts(n):
    def r(i, lab, k):
        if i == n: yield lab[:]; return
        for v in range(k+1): lab.append(v); yield from r(i+1, lab, max(k, v+1)); lab.pop()
    yield from r(0, [], 0)
cnt = 0; viol = 0; bestbit = 0; exact2 = 0; par = 0
for lab in parts(8):
    cnt += 1; k = max(lab)+1
    Dv = []
    for v in range(3):
        e = 0
        for c in range(k):
            cell = [pts[i][v] for i in range(8) if lab[i] == c]; e += min(sum(cell), len(cell)-sum(cell))
        Dv.append(Fr(e, 8))
    DO = sum(Dv)/3; beta = 1-2*min(Dv)
    wrong = 0
    for a in acts:
        for c in range(k):
            im = [lab[a[i]] for i in range(8) if lab[i] == c]; wrong += len(im)-max(im.count(z) for z in set(im))
    eps = Fr(wrong, 8*len(acts))
    if eps < beta*DO: viol += 1
    if k <= 2: bestbit = max(bestbit, 1-DO)
    if eps == 0 and k <= 4: exact2 = max(exact2, 1-DO)
say(cnt == 4140 and bestbit == Fr(3, 4), 'XXXVII: %d partitions; best single bit %s' % (cnt, bestbit))
say(exact2 == Fr(1, 2), 'XXXVII T3: with exact updates up to four labels predict coordinates with probability %s' % exact2)
say(viol == 0, 'XXXVII T4: update error >= bias x average error in all partitions, violations %d' % viol)
h2 = lambda p: -p*log(p, 2)-(1-p)*log(1-p, 2)
say(abs(1-h2(.01)-.9192) < 1e-4, 'XXXVII T4: 1-h2(0.01) = %.5f' % (1-h2(.01)))
# ---------- XX T4: isotropic schedules from two rotations
import cmath
def iso(N, a, b):
    s, c = sqrt(2/3), sqrt(1/3); M = [[0.0]*9 for _ in range(9)]
    for i in range(N):
        A, B = 2*math.pi*a*i/N, 2*math.pi*b*i/N; p = (s*math.cos(A), s*math.sin(A), c); n = (s*math.cos(B), s*math.sin(B), c)
        w = [x*y for x in p for y in n]
        for r in range(9):
            for q in range(9): M[r][q] += w[r]*w[q]
    return max(abs(M[r][q]-(N/9 if r == q else 0)) for r in range(9) for q in range(9)) < 1e-9
def crit(N, a, b): return len({(r*a+s*b) % N for r in (-1, 0, 1) for s in (-1, 0, 1)}) == 9
say(all(iso(N, a, b) == crit(N, a, b) for N in range(1, 25) for a in range(N) for b in range(N)), 'XX T4: isotropy equals nine distinct residues, all N<=24')
say([N for N in range(1, 41) if any(crit(N, a, b) for a in range(N) for b in range(N))] == list(range(9, 41)), 'XX T4: real schedules exist exactly from N=9 (to 40)')
def order(a, N): return N//gcd(a, N)
say([N for N in range(1, 73) if any(crit(N, a, b) and order(a, N) in (1, 2, 3, 4, 6) and order(b, N) in (1, 2, 3, 4, 6) for a in range(N) for b in range(N))] == [12*i for i in range(1, 7)], 'XX T4: rational rotations give exactly multiples of 12 (to 72)')
# ---------- XL: rates, rank tie, finite minimum
def root(g, q, w):
    def val(b): return max(exp_(-b*(1+g*r*r))*r/(1-exp_(-2*q*b))*math.prod(1/(1-exp_(-2*q*b*g*j)) for j in range(1, r+1))**w for r in range(1, 60))
    lo, hi = 1e-3, 20
    for _ in range(100):
        m = (lo+hi)/2
        if val(m) > 1: lo = m
        else: hi = m
    return lo
exp_ = math.exp
say(abs(root(1, 1, 0)-log(sqrt(2))) < 1e-9 and abs(root(1, 1, 1)-log((1+sqrt(5))/2)) < 1e-9, 'XL T4: rates %.9f, %.9f = log sqrt2, log golden ratio' % (root(1, 1, 0), root(1, 1, 1)))
b0 = asinh(2**(-1/3)/2); g0 = log(2)/(3*b0); vals = [exp_(-b0*(1+g0*r*r))*r/(1-exp_(-2*b0)) for r in (1, 2, 3)]
say(abs(vals[0]-1) < 1e-12 and abs(vals[1]-1) < 1e-12 and vals[2] < 1, 'XL: first rank tie at price %.6f' % g0)
def C1(D, r, g): levels = sorted((2*k+1) for k in range(D) for _ in range(r))[:D]; return g*r*r+Fr(sum(levels), D)
say(all(C1(D, r, 1) == r*r+Fr(r*(D//r)**2+(D % r)*(2*(D//r)+1), D) for D in range(1, 60) for r in range(1, 12)), 'XL T1: closed form equals filled levels')
print('done %.0fs' % (time.time()-t0))
~~~
</details>

<details><summary>The clock of Paper XXIV</summary>

~~~python
# XXIV T2/T3: least shared label alphabet on the 3n-cycle with two cameras, by exhaustive partition search
import time
t0=time.time()
def run(n, kmax):
    N=3*n; coarse=[int(s%3==2) for s in range(N)]; fine=[2 if s==5 else s for s in range(N)]
    out=lambda s:(coarse[s],fine[s]); nxt=lambda s:(s+1)%N
    def feasible(k):
        lab=[None]*N; Ts=[{},{}]
        # order states along the cycle; constraint: (reader obs, label) determines next label AND next own record
        def bt(i,used):
            if i==N:
                for r,obs in enumerate((coarse,fine)):
                    T={}
                    for s in range(N):
                        key=(obs[s],lab[s]); v=(obs[nxt(s)],lab[nxt(s)])
                        if T.setdefault(key,v)!=v: return False
                return True
            for v in range(min(used+1,k)):
                lab[i]=v
                ok=True
                for r,obs in enumerate((coarse,fine)):
                    T={}
                    for s in range(i):
                        key=(obs[s],lab[s]); val=(obs[s+1],lab[s+1])
                        if T.setdefault(key,val)!=val: ok=False;break
                    if not ok: break
                if ok and bt(i+1,max(used,v+1)): return True
            lab[i]=None; return False
        return bt(0,0)
    for k in range(1,kmax+1):
        if feasible(k): return k
    return None
for n in range(2,8):
    d=min(x for x in range(2,n+1) if n%x==0); k=run(n,2*d)
    print('n=%d least alphabet %s, claimed %d %s (%.0fs)'%(n,k,2*d,'PASS' if k==2*d else 'FAIL',time.time()-t0),flush=True)
~~~
</details>

<details><summary>Attempts to break the TensorScript checkers (node attack.mjs path/to/TensorScript)</summary>

~~~javascript
import { pathToFileURL } from 'node:url'
const d = process.argv[2], imp = (f) => import(pathToFileURL(d + '/src/' + f).href)
const T = await imp('proofs/theorems.ts'), M = await imp('proofs/map-laws.ts')
const thm = (s) => { try { const r = T.theoremProgram(s); return { ok: true, lean: r.lean } } catch (e) { return { ok: false, why: e.message.slice(0, 95) } } }
const law = (s) => { try { const r = M.mapLaw(s); return { ok: r.closed, why: r.closed ? '' : 'open' } } catch (e) { return { ok: false, why: e.message.slice(0, 95) } } }
let bad = 0; const row = (want, name, r) => { const good = r.ok === want; if (!good) bad++; console.log((good ? 'as expected ' : 'UNEXPECTED  ') + (r.ok ? 'accepted ' : 'refused  ') + name + (r.why ? '  [' + r.why + ']' : '')) }
console.log('-- theorem language, false or misused claims')
row(false, 'xy = yx', thm('theorem a(x:R,y:R) : x*y = y*x\nnormalize'))
row(false, 'D is not a homomorphism', thm('theorem a(i:I,x:R,y:R) : D(i,x*y) = D(i,x)*D(i,y)\nnormalize'))
row(false, 'Leibniz in wrong order', thm('theorem a(i:I,x:R,y:R) : D(i,x*y) = y*D(i,x)+x*D(i,y)\nnormalize'))
row(false, 'commuting derivatives not assumed', thm('theorem a(i:I,j:I,x:R) : D(i,D(j,x)) = D(j,D(i,x))\nnormalize'))
row(false, 'conditional lemma used without the assumption', thm('lemma c(i:I,j:I,x:R) : D(i,D(j,x)) = D(j,D(i,x))\nassume commuting\nnormalize\ntheorem a(i:I,j:I,x:R) : D(i,D(j,x)) = D(j,D(i,x))\nuse c(i,j,x)\nsum'))
row(false, 'circular use', thm('theorem a(x:R,y:R) : x*y = y*x\nuse a(x,y)\nsum'))
row(false, 'transposed field', thm('theorem a(F:[I I],i:I,j:I) : F[i,j] = F[j,i]\nnormalize'))
row(false, '2x = 0', thm('theorem a(x:R) : x+x = 0\nnormalize'))
row(false, 'nonlinear transport', thm('def sq(x:R) = x*x\nlemma l(x:R,y:R) : x+y = y+x\nnormalize\ntheorem a(x:R,y:R) : x*x+y*y = (x+y)*(x+y)\nuse l(x,y) through sq\nsum'))
row(true, 'true transport', thm('def sq(x:R) = x*x\nlemma l(x:R,y:R) : x+y = y+x\nnormalize\ntheorem a(x:R,y:R) : sq(x+y) = sq(y+x)\nuse l(x,y) through sq\nsum'))
row(true, 'Jacobi', thm('def b(x:R,y:R) = x*y-y*x\ntheorem a(x:R,y:R,z:R) : b(x,b(y,z))+b(y,b(z,x))+b(z,b(x,y)) = 0\nnormalize'))
const H = 'domain Rat\nspace V\nspace W\n'
console.log('-- map laws')
row(false, 'left inverse used on the right', law(H + 'symbol A : V -> W\nsymbol B : W -> V\nassume leftInverse(B,A)\nAB = compose(A,B)\nI = identity(W)\nprove AB = I'))
row(true, 'left inverse on the left', law(H + 'symbol A : V -> W\nsymbol B : W -> V\nassume leftInverse(B,A)\nBA = compose(B,A)\nI = identity(V)\nprove BA = I'))
row(false, 'AB = BA', law(H + 'symbol A : V -> V\nsymbol B : V -> V\nx = compose(A,B)\ny = compose(B,A)\nprove x = y'))
row(false, 'identities on different spaces', law(H + 'symbol A : V -> V\nI = identity(V)\nJ = identity(W)\nprove I = J'))
row(false, 'rank-nullity with the target dimension', law(H + 'symbol A : V -> W\nprove rank(A) + nullity(A) = dim(W)'))
row(false, 'A + A = 0', law(H + 'symbol A : V -> W\ns = add(A,A)\nprove s = zero'))
console.log('-- a true law the reducer cannot close: if AB = 1 and BC = 1 then A = C')
const inv = H + 'symbol A : V -> W\nsymbol B : W -> V\nsymbol C : V -> W\nassume leftInverse(A,B)\nassume leftInverse(B,C)\n'
row(true, 'A = C', law(inv + 'i = identity(W)\na = compose(i,A)\nprove a = C'))
row(true, 'A B C = A', law(inv + 'x = compose(B,C)\ny = compose(A,x)\nprove y = A'))
row(true, 'A B C = C', law(inv + 'x = compose(B,C)\ny = compose(A,x)\nprove y = C'))
console.log('unexpected:', bad)
~~~
</details>

<details><summary>Test of the merging rule</summary>

~~~python
# A complete procedure for TensorScript map laws with leftInverse premises: merge symbols, then cancel.
# Compared with a bounded breadth-first search through insertions and deletions (one space, 4 symbols).
import itertools, random
def solve(prem, k):
    p = list(range(k))
    def f(x):
        while p[x] != x: x = p[x]
        return x
    ch = True
    while ch:
        ch = False
        for a, b in prem:
            for c, d in prem:
                if f(b) == f(c) and f(a) != f(d): p[max(f(a), f(d))] = min(f(a), f(d)); ch = True
    rules = {(f(a), f(b)) for a, b in prem}
    def nf(w):
        s = []
        for x in w:
            x = f(x)
            if s and (s[-1], x) in rules: s.pop()
            else: s.append(x)
        return tuple(s)
    return nf
def greedy(prem):
    R = set(prem)
    def nf(w):
        s = []
        for x in w:
            if s and (s[-1], x) in R: s.pop()
            else: s.append(x)
        return tuple(s)
    return nf
random.seed(4); K = 4; words = [w for n in range(4) for w in itertools.product(range(K), repeat=n)]
miss = wrong = extra = eqs = 0
for _ in range(60):
    prem = random.sample(list(itertools.product(range(K), repeat=2)), random.randint(1, 3)); P = set(prem)
    nf, gr = solve(prem, K), greedy(prem); comp = {}
    for w in words:
        if w in comp: continue
        seen = {w}; todo = [w]
        while todo:
            u = todo.pop(); nb = [u[:i]+u[i+2:] for i in range(len(u)-1) if (u[i], u[i+1]) in P]
            if len(u) <= 5: nb += [u[:i]+q+u[i:] for i in range(len(u)+1) for q in P]
            for v in nb:
                if v not in seen: seen.add(v); todo.append(v)
        for v in words:
            if v in seen: comp[v] = w
    for a, b in itertools.combinations(words, 2):
        true = comp[a] == comp[b]; eqs += true
        if true and nf(a) != nf(b): wrong += 1
        if true and gr(a) != gr(b): miss += 1
        if not true and nf(a) == nf(b): extra += 1
print('true equations found by search: %d; left open by greedy cancellation: %d; left open after merging: %d; closed after merging but not reached by the bounded search: %d' % (eqs, miss, wrong, extra))
~~~
</details>
