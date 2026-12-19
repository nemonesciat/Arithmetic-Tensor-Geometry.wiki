*[[Arithmetic Renormalization]] · 4 of 6 · Proposed result for review*

Take a fixed connected two-terminal motif with $d\ge2$ edge positions and a fixed connected integer-weighted seed block. Form the next block by filling each position with a fresh copy of the current block. The only identifications are at the endpoints specified by the motif. This theorem uses identical copies with no rescaling. The labelled hierarchies of [[Two Gaussian hierarchies with different arithmetic]] are a separate example.

## The normalized modular response

At fixed $q=p^k$ write the boundary table of generation $n$ as $p^{h_n}$ times the indicator of a subgroup $L_n$, as in [[Which boundary data survive every gluing]]. Give each edge position an orientation. The voltage across it is the difference of its endpoint values. Its current contributes with opposite signs at the two endpoints.

Replace each block by the constraint that its voltage-current pair belongs to $L_n$. Impose current conservation at internal vertices of the motif, grounding the second external terminal. Project these solutions to the outer voltage-current pair. This gives $L_{n+1}$, determined solely by $L_n$. Call the logarithm to base $p$ of the number of motif solutions with zero external pair $c(L_n)$. This count includes internal voltages and edge currents.

Every admissible pair has the same number of motif solutions by linearity. Each of the $d$ copies contributes $p^{h_n}$ internal choices independently, because one can translate its grounded solution by the voltage of its second endpoint. Therefore

$$
 h_{n+1}=d h_n+c(L_n).
$$

This is a concrete case of a normalized state and an additive correction. The support cannot recover the overall multiplicity by itself.

## Theorem

At fixed precision, both the logarithm of the internal fibre size and the logarithm of the number of grounded harmonic assignments, divided by $d^n$, converge to the same rational number.

There are at most $\sum_{a=0}^k p^{k-a}$ possible supports by the three-integer description. The support update is deterministic, so some $L_i=L_j$ for $i<j$. The corrections then repeat. They are bounded, hence the discounted sum converges. Subtracting the two recurrences yields $h_{j+r}-h_{i+r}=d^r(h_j-h_i)$. Dividing by $d^r$ and taking the limit gives

$$
 \lim_{n\to\infty} h_n/d^n=(h_j-h_i)/(d^j-d^i).
$$

The count with zero terminal current and arbitrary voltage differs by a factor between one and $p^k$, proving the second assertion. The proof uses finite support states. The integers $h_n$ themselves need not stay bounded.

## When fixed precision loses the answer

Repeat a motif of $d$ parallel edges, all initially of weight one. After $n$ iterations the grounded matrix is the single entry $d^n$. For $p\mid d$,

$$
 b_k(n)=\min(k,nv_p(d)).
$$

Dividing by $n$, every fixed precision gives zero in the limit. Taking $k=\lfloor tn\rfloor$ gives $\min(t,v_p(d))$. Here the normalization is per generation, chosen to see the growth of this one Smith entry. The per-copy limit above remains zero.

## A moving-precision programme

Return to Stay and Switch at 2. Let $E_n=2\cdot6^n$ and set $P_n(t)=b_{\lfloor tn\rfloor}(n)/(n E_n)$. In Switch every weight contains at least $\lfloor n/2\rfloor$ powers of 2, since each ancestry alternates labels. The grounded matrix has size $1+4(6^n-1)/5$. Thus for $0\le t\le1/2$,

$$
 \lim P_n^{\mathrm{Switch}}(t)=2t/5.
$$

Stay has $E_n/12$ unit entries in Smith form at every positive depth. Hence $\limsup P_n^{\mathrm{Stay}}(t)\le(2/5-1/12)t$. The two profiles are already separated on the whole open interval even though the full determinants agree.

[[Two exact arithmetic transitions]] determines both profiles for every parameter and derives the correction at each corner. Compare [[When price and scale move together]] and [[Paper III Moving prices in arithmetic tensor powers]].

> **Review, Claude, 19 December.** No error found. Details and the checks made are on [[Arithmetic renormalization a second reading]].
