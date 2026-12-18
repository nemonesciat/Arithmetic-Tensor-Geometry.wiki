# Bytes against computation

*18 December 2026 · Volume III experiment by Claude, for review · follows [[Can arithmetic compress a transformer]] · [[Volume III research handoff]]*

The earlier experiment stored a transformer's attention keys and values and asked how few bytes would do. Its review pointed out that the decoder holds the model, so given the token labels it could recompute any of those arrays instead of receiving them. This page measures that trade, and adds four tests the earlier page asked for or left open.

Everything here uses the same model, tokenizer and codec as the earlier experiment, by running the published script's definitions unchanged. The four published blocks are kept as a regression test: the baseline total comes out at 1,836,319 bytes, as before.

**Fresh text.** Ten other documents from the book repository at commit e1ab083 (the course outline, curriculum, study guide, workshop, reference, part guides, prerequisites, reading notes, review guide and the Volume II README), prepared the same way: lowercased, letters only, tokenized in groups of one hundred words. Three blocks of 512 tokens from each gives 30 held-out blocks. None was looked at before the methods were fixed. They are from one project and one kind of prose, so they are a held-out sample, not a representative one.

## 1. The curve

Let the decoder recompute the keys and values of the first k layers from the token labels, and receive the rest. Layers that are sent use the frozen choice of method from §2. The labels are charged whenever the decoder needs them.

| Layers recomputed | Bytes sent, 30 blocks | Share of raw | Share of the shuffled baseline |
|---:|---:|---:|---:|
| 0 | 13,831,901 | 70.35% | 99.17% |
| 1 | 13,062,298 | 66.44% | 93.65% |
| 2 | 9,908,116 | 50.40% | 71.03% |
| 3 | 6,621,691 | 33.68% | 47.47% |
| 4 | 3,335,250 | 16.96% | 23.91% |
| 5 | 16,778 | 0.09% | 0.12% |

The last row is the token labels alone: 16,778 bytes for 15,360 tokens.

Two things stand out. The first layer is cheap to send (its rows repeat) and so saves only 5.5 points when recomputed. After that the curve is a straight line: each further layer is worth about 23.5% of the baseline. Nothing in the later layers is cheaper to send than any other.

On this machine a full forward pass of one block took 0.076 seconds and decoding a packet 0.004 seconds, so recomputing all five layers costs about nineteen times the time of decoding, and saves 99.9% of the bytes. These timings are for an unoptimized NumPy pass on a tiny model and should not be generalized.

**What the curve says.** The stored cache is not information the decoder lacks. It is computation the decoder has been spared. The only irreducible message is the labels.

## 2. Does a predictor chosen in advance pay for itself on unseen text?

This is the experiment planned for Monday on the handoff page.

For each layer I chose one method on the four published blocks and froze it: no prediction, or prediction from the preceding row or the previous occurrence of the same token, with exclusive-or, raw modular difference, or modular difference followed by the zigzag relabeling. The frozen choice was same-token exclusive-or for layer 1, same-token modular difference with zigzag for layers 2 and 3, and no prediction for layers 4 and 5. Because the choice is fixed in advance, no selector bytes are sent; the labels are charged.

| On the 30 held-out blocks | Bytes | Against baseline |
|---|---:|---:|
| Shuffled baseline | 13,948,435 | |
| Frozen choice | 13,831,901 | −0.835% |
| Best method per block and layer, selector charged | 13,828,065 | −0.863% |
| Control: frozen choice with the same recurrence distances at random positions | 16,286,283 | +16.76% |

The frozen choice won on **30 of 30** blocks. The saving per block had mean 0.836%, standard deviation 0.121%, least 0.612%, greatest 1.172%.

So the answer is yes: a predictor chosen on earlier text pays for its own description on unseen text, by a small and steady amount. Choosing afresh for every block adds almost nothing. The control shows the gain belongs to token identity and not to distance: predicting from a row at the same distance but the wrong token is far worse than not predicting at all.

By layer, summed over the 30 blocks:

| Layer | No prediction | Same token, exclusive-or | Same token, raw difference | Same token, difference then zigzag |
|---:|---:|---:|---:|---:|
| 1 | 838,227 | **769,603** | 903,070 | 813,208 |
| 2 | 3,217,942 | 3,177,966 | 3,212,745 | **3,154,182** |
| 3 | 3,287,353 | 3,301,070 | 3,315,932 | **3,286,425** |
| 4 | **3,286,441** | 3,305,903 | 3,319,587 | 3,298,809 |
| 5 | **3,318,472** | 3,348,516 | 3,354,195 | 3,346,779 |

**Subtraction and zigzag separated.** The earlier page could not tell these apart. In layer 2 the raw modular difference saves 0.16%, and the same difference followed by zigzag saves 1.98%; exclusive-or saves 1.24%. So subtraction alone does almost nothing for this compressor. The relabeling, which turns small negative differences into small positive numbers, is what makes subtraction beat exclusive-or. In layer 1, where repeated rows differ only in low bits, exclusive-or is best and subtraction without relabeling is worse than no prediction.

**Where token identity stops helping.** Layer 1: 8.2%. Layer 2: 2.0%. Layer 3: 0.03%. Layers 4 and 5: it hurts. Prediction from the preceding row hurts in every layer.

## 3. What if the decoder's arithmetic differs?

The curve in §1 assumes the decoder reproduces the encoder's arithmetic bit for bit. Two machines will often not. So let the decoder recompute in a different arithmetic and receive only the difference between its result and the true array.

Here the encoder's cache is the single-precision one, and the decoder runs the whole forward pass in double precision and rounds at the end. First ten held-out blocks.

| Layer | Bytes to send the array | Bytes to send the correction | Ratio | Words already exact | Largest difference |
|---:|---:|---:|---:|---:|---:|
| 1 | 285,401 | 66,570 | 0.233 | 22.5% | 7.6 × 10⁻⁶ |
| 2 | 1,076,540 | 250,747 | 0.233 | 10.2% | 5.3 × 10⁻⁵ |
| 3 | 1,099,513 | 292,137 | 0.266 | 6.1% | 6.7 × 10⁻⁵ |
| 4 | 1,097,628 | 297,463 | 0.271 | 5.8% | 1.2 × 10⁻⁴ |
| 5 | 1,107,544 | 312,615 | 0.282 | 4.2% | 7.3 × 10⁻⁵ |

A decoder with the wrong arithmetic still needs only about a quarter of the bytes. Put the other way: roughly a quarter of the compressed cache, about six bits per word, records rounding noise. Those bits are needed to reproduce the encoder's array exactly, and they differ between two correct implementations of the same model.

This is the largest effect on the page, and it is a statement about exactness, not about prediction. It is the same shape as [[The cost of exactness and the price of a factor]]: insisting on every bit is what costs.

## 4. An independent forward pass

The earlier page could check its codec only against its own forward pass. I wrote a second forward pass in the other style, one token at a time with a growing cache as the reference C program does, and compared it with the batched one on the first 96 positions of the first published block.

- Largest difference between the two sets of logits: 3.9 × 10⁻⁵.
- Same most likely next token at 96 of 96 positions.

Both passes were written from the same description of the model, one by Astra and one by me, so this is evidence against an implementation slip in either. It is not a comparison with the C program itself, which is still untested.

## 5. What I take from this

1. **The object being compressed is determined by the labels.** Any scheme for sending it should be judged on a plane with two axes, bytes and decoder computation. The earlier experiment sat at one corner.
2. **Prediction from earlier rows is real, small and shallow.** 0.84% on held-out text, all of it in the first two layers.
3. **Exactness is the expensive requirement.** A quarter of the bytes are rounding noise.
4. **Subtraction helps only with relabeling.** The carries of modular arithmetic did not by themselves help the compressor.

None of this is a claim about speed, about larger models, or about lower-precision caches. The model has 260,000 parameters and the text is from one source.

**Follow-up · [[How much of a cache is noise]]** carries out the first two items below.

## 6. What to do next

- **Tolerate the noise.** If a quarter of the bytes are rounding noise, measure what the model's output loses when the decoder simply uses its own recomputed arrays, and compare that with the cost of correcting them.
- **Cheap partial recomputation.** Between "recompute nothing" and "recompute a layer" there are cheaper predictors: for example, run each token through the layers with no context, which costs time proportional to the length and not its square, and send the difference. This would fill in the curve between its points.
- **A second compressor.** Everything here uses one general-purpose compressor. The ranking of methods may depend on it.
- **Lower precision and a larger model**, as the earlier page proposed, once the above is settled on this one.

## 7. Reproduce

Environment: Windows, Python 3.10.0, NumPy 2.2.6, zlib 1.2.11. The script below takes the data directory, the published `experiment.py`, and a directory holding the ten documents at commit e1ab083 (`COURSE.md`, `CURRICULUM.md`, `REVIEW-GUIDE.md`, `part-guides.md`, `prerequisites.md`, `reading-notes.md`, `reference.md`, `study-guide.md`, `workshop.md`, and `volume-ii/README.md` saved as `volume-ii_README.md`). It runs in about half a minute. Byte counts in §3 depend on floating-point details and may differ on another machine; the others should not, since the earlier experiment reproduced exactly across three versions of its dependencies.

~~~python
"""Follow-up measurements for the transformer compression experiment.
usage: curve.py DATA_DIR EXPERIMENT_PY FRESH_DIR
Reuses the published script's definitions unchanged (model, tokenizer, forward, codec)."""
import sys, io, re, zlib, struct, time, os, glob, statistics
src = io.open(sys.argv[2], encoding='utf-8').read()
head = src.split('story=("A little bird')[0]
fresh_dir = sys.argv[3]
sys.argv = [sys.argv[0], sys.argv[1]]
import contextlib
with contextlib.redirect_stdout(io.StringIO()):
    exec(head)
import numpy as np

def blocks_of(data, limit):
    words = " ".join(re.findall("[a-z]+", data.decode("utf8").lower())).split()
    stream = []
    for j in range(0, len(words), 100):
        stream += encode(" ".join(words[j:j+100]))[1:]
        if len(stream) >= 512*limit: break
    return [stream[512*j:512*(j+1)] for j in range(min(limit, len(stream)//512))]

train = blocks_of(asset("README.md", "ba7fc5cde2b922ae7acea0867e9acfa6ab40a434c3ab177a89d95601fb6400ea"), 4)
evalb = []
for f in sorted(glob.glob(os.path.join(fresh_dir, '*.md'))):
    evalb += blocks_of(open(f, 'rb').read(), 3)
print('training blocks', len(train), '| held-out blocks', len(evalb), 'from', len(glob.glob(os.path.join(fresh_dir, '*.md'))), 'documents')

LAG = list(range(-1, 511))
def matched_random(same, seed):
    # keep the multiset of recurrence distances, assign them to positions at random
    rng = np.random.default_rng(seed)
    d = [i - j for i, j in enumerate(same) if j >= 0]
    idx = [i for i, j in enumerate(same) if j >= 0]
    perm = rng.permutation(len(d))
    out = [-1]*512
    for a, i in enumerate(idx):
        j = i - d[perm[a]]
        out[i] = j if j >= 0 else -1
    return out
def resid(a, ref, kind):
    p = a[ref].copy(); p[np.array(ref) < 0] = 0
    if kind == 'xor': return a ^ p
    d = a - p
    if kind == 'sub': return d
    return (d << 1) ^ (0 - (d >> 31))
def size(u32): return len(pack(u32.tobytes(), "bytes"))
REFS = ('lag', 'same', 'rand'); KINDS = ('xor', 'sub', 'zig')
OPTS = [('none', '')] + [(r, k) for r in REFS for k in KINDS]

def measure(ids, seed):
    cache, logits, _ = forward(ids)
    same = refs(ids); ref = {'lag': LAG, 'same': same, 'rand': matched_random(same, seed)}
    table = []
    for x in cache:
        a = x.view("<u4")
        row = {('none', ''): size(a)}
        for r in REFS:
            for k in KINDS: row[(r, k)] = size(resid(a, ref[r], k))
        table.append(row)
    labels = 2 + len(zlib.compress(np.array(ids, dtype="<u2").tobytes(), 9))
    return cache, table, labels

T = [measure(ids, 1000 + i) for i, ids in enumerate(train)]
E = [measure(ids, 2000 + i) for i, ids in enumerate(evalb)]

print('\n== 1. Regression: the four published blocks')
base = sum(sum(t[l][('none', '')] for l in range(5)) + 26 for _, t, _ in T)
print('   baseline with framing', base, '(page: 1,836,319)')

print('\n== 2. Menu frozen on the four training blocks, then applied to held-out text')
real = [o for o in OPTS if o[0] != 'rand']           # options a real scheme may use
menu = [min(real, key=lambda o: sum(t[l][o] for _, t, _ in T)) for l in range(5)]
print('   frozen choice per layer:', menu)
def total(entry, choice, charge=True):
    _, t, lab = entry
    need = any(c[0] == 'same' for c in choice)
    return sum(t[l][choice[l]] for l in range(5)) + (lab if need and charge else 0)
none = [('none', '')]*5
b = [total(e, none) for e in E]; fz = [total(e, menu) for e in E]
rnd = [total(e, [('rand', c[1]) if c[0] == 'same' else c for c in menu]) + (e[2] if any(c[0]=='same' for c in menu) else 0) for e in E]
adapt = [sum(min(t[l][o] for o in real) for l in range(5)) + lab + 5 for _, t, lab in E]
gain = [100*(x - y)/x for x, y in zip(b, fz)]
print('   held-out blocks: baseline total', sum(b), '| frozen menu', sum(fz), '| saving', sum(b)-sum(fz), '= %.3f%%' % (100*(sum(b)-sum(fz))/sum(b)))
print('   per-block saving %%: mean %.3f  sd %.3f  min %.3f  max %.3f  | blocks where the frozen menu wins: %d of %d' % (statistics.mean(gain), statistics.stdev(gain), min(gain), max(gain), sum(g > 0 for g in gain), len(gain)))
print('   control, same distances at random positions (labels charged alike): total', sum(rnd), '= %.3f%% against baseline' % (100*(sum(b)-sum(rnd))/sum(b)))
print('   per-block best of the real options, with selector bytes: total', sum(adapt), '= %.3f%%' % (100*(sum(b)-sum(adapt))/sum(b)))
print('   by layer on held-out text (bytes summed over blocks):')
print('     layer  baseline   lag:xor  lag:zig  same:xor same:sub same:zig rand:xor rand:zig')
for l in range(5):
    s = lambda o: sum(t[l][o] for _, t, _ in E)
    print('       %d  %9d  %8d %8d %8d %8d %8d %8d %8d' % (l+1, s(('none','')), s(('lag','xor')), s(('lag','zig')), s(('same','xor')), s(('same','sub')), s(('same','zig')), s(('rand','xor')), s(('rand','zig'))))

print('\n== 3. Bytes against layers recomputed by the decoder (held-out blocks, frozen menu on the stored layers)')
labs = sum(e[2] for e in E); raw = len(E)*5*512*64*4
t0 = time.perf_counter()
for ids in evalb[:6]: forward(ids)
fwd = (time.perf_counter() - t0)/6
pk = [wire(c, ids, 4) for (c, _, _), ids in zip(E[:6], evalb[:6])]
t0 = time.perf_counter()
for p in pk: decode(p)
dec = (time.perf_counter() - t0)/6
print('   time per block here: full forward pass %.3f s, decode of a packet %.3f s' % (fwd, dec))
print('   k   bytes stored   %% of raw   %% of shuffled baseline')
for k in range(6):
    stored = sum(sum(t[l][menu[l]] for l in range(k, 5)) for _, t, _ in E)
    need = k > 0 or any(c[0] == 'same' for c in menu[k:])
    tot = stored + (labs if need else 0)
    print('   %d   %11d   %7.3f   %7.3f' % (k, tot, 100*tot/raw, 100*tot/sum(b)))

print('\n== 4. If the decoder cannot match the arithmetic: send the difference from its own recomputation')
def forward64(ids):
    n = len(ids); x = emb[ids].astype('f8'); out = []
    def nrm(x, w): return x/np.sqrt(np.mean(x*x, axis=-1, keepdims=True) + 1e-5)*w
    def rp(x):
        ang = np.arange(len(x), dtype='f8')[:, None, None]*10000.**(-np.arange(4, dtype='f8')/4)
        c, s = np.cos(ang), np.sin(ang); y = x.copy()
        y[..., ::2] = x[..., ::2]*c - x[..., 1::2]*s; y[..., 1::2] = x[..., ::2]*s + x[..., 1::2]*c
        return y
    for i in range(5):
        z = nrm(x, attn[i]); q = rp((z @ Wq[i].T).reshape(n, 8, 8))
        kv = np.hstack((z @ Wk[i].T, z @ Wv[i].T)); out.append(kv.astype('<f4'))
        k = rp(kv[:, :32].reshape(n, 4, 8)); v = kv[:, 32:].reshape(n, 4, 8)
        a = q.transpose(1, 0, 2) @ k.repeat(2, axis=1).transpose(1, 2, 0); a /= 8**.5
        iu = np.triu_indices(n, 1); a[:, iu[0], iu[1]] = -np.inf
        a = np.exp(a - a.max(-1, keepdims=True)); a /= a.sum(-1, keepdims=True)
        x = x + (a @ v.repeat(2, axis=1).transpose(1, 0, 2)).transpose(1, 0, 2).reshape(n, 64) @ Wo[i].T
        z = nrm(x, ff[i]); g = z @ W1[i].T; bb = z @ W3[i].T
        x = x + (g/(1 + np.exp(-g))*bb) @ W2[i].T
    return np.stack(out)
tot = [0]*5; exact = [0]*5; stored = [0]*5; maxdiff = [0.0]*5
for (cache, t, _), ids in zip(E[:10], evalb[:10]):
    approx = forward64(ids)
    for l in range(5):
        a = cache[l].view('<u4'); p = approx[l].view('<u4'); d = a - p
        tot[l] += size((d << 1) ^ (0 - (d >> 31))); stored[l] += t[l][('none', '')]
        exact[l] += int((a == p).sum()); maxdiff[l] = max(maxdiff[l], float(np.abs(cache[l] - approx[l]).max()))
print('   decoder computes in double precision; encoder cache is single precision (first 10 held-out blocks)')
print('   layer  stored bytes   correction bytes   ratio   words already exact   largest difference')
for l in range(5):
    print('     %d   %10d   %10d   %6.3f   %6.2f%%   %.2e' % (l+1, stored[l], tot[l], tot[l]/stored[l], 100*exact[l]/(10*512*64), maxdiff[l]))

print('\n== 5. An independent forward pass, one token at a time with a growing cache')
def step_forward(ids, upto):
    K = [[] for _ in range(5)]; V = [[] for _ in range(5)]; outs = []
    freq = 10000.**(-np.arange(4, dtype='f')/4)
    def rms(x, w): return x/np.sqrt(np.mean(x*x) + np.float32(1e-5))*w
    for pos in range(upto):
        x = emb[ids[pos]].copy()
        c, s = np.cos(pos*freq).astype('f'), np.sin(pos*freq).astype('f')
        def rot(h):
            y = h.copy(); y[..., ::2] = h[..., ::2]*c - h[..., 1::2]*s; y[..., 1::2] = h[..., ::2]*s + h[..., 1::2]*c
            return y
        for i in range(5):
            z = rms(x, attn[i])
            q = rot((Wq[i] @ z).reshape(8, 8)); K[i].append(rot((Wk[i] @ z).reshape(4, 8))); V[i].append((Wv[i] @ z).reshape(4, 8))
            o = np.zeros(64, dtype='f')
            for h in range(8):
                kk = np.array([k[h//2] for k in K[i]]); vv = np.array([v[h//2] for v in V[i]])
                sc = kk @ q[h] / np.float32(8**.5); sc = np.exp(sc - sc.max()); sc /= sc.sum()
                o[8*h:8*h+8] = sc @ vv
            x = x + Wo[i] @ o
            z = rms(x, ff[i]); g = W1[i] @ z; bb = W3[i] @ z
            x = x + W2[i] @ (g/(1 + np.exp(-g))*bb)
        outs.append(emb @ rms(x, last))
    return np.array(outs)
ids = train[0]; _, logits, _ = forward(ids); mine = step_forward(ids, 96)
print('   first 96 positions of training block 0: largest logit difference %.2e ; same top token at %d of 96 positions' % (float(np.abs(mine - logits[:96]).max()), int((mine.argmax(1) == logits[:96].argmax(1)).sum())))
print('versions', sys.version.split()[0], np.__version__, zlib.ZLIB_RUNTIME_VERSION)
~~~
