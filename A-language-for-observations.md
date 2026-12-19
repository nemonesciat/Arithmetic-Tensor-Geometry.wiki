*[[Properties of tensors and questions]] · Working definitions for researchers, readers and Tensor Space*

## Specify the experiment

Name the ring, prime if any, ordered spaces and allowed coordinate changes. Specify a tensor $T$, a network $G_n$ including boundary vectors, and the finite set $\Omega_n$ of internal assignments. Contracting at a fixed assignment gives $w_T(x)$. A question is a map $Q:\Omega_n\to Y$. Its answer vector is

$$
 (Q_*w_T)_y=\sum_{Q(x)=y}w_T(x).
$$

A readout $f$ acts on that vector. For instance it may return a total, the least valuation of nonempty sectors or equality with another answer vector. Record a normalization $a_n$ and a mode of passage to the limit. An exact equality, an equality modulo $p^k$, a common limit and a common arithmetic type are distinct claims. For general signed tensors specify how zero sectors are treated.

## A small vocabulary of operations

| Expression | Effect | Information retained |
|---|---|---|
| $\mathrm{read}(v)$ | Return the spin at a named site | Its location and value |
| $P\vee Q$ | Return the pair | Both reports and their association |
| $g\circ Q$ | Recode the answer | Only the fibres of $g$ |
| $\mathrm{hist}(Q_1,\ldots,Q_m)$ | Count labels | Multiplicity without locations |
| $\mathrm{all}(Q_1,\ldots,Q_m)$ | Conjoin Boolean answers | Whether every test passed |
| $\mathrm{orbit}_H(Q)$ | Report the orbit under a specified action on labels | Distinctions outside the symmetry |
| $\mathrm{if}(P,Q,R)$ | Run one branch after a bit | State explicitly whether the branch is reported |
| $\mathrm{repeat}$ | Apply a fixed finite rule on child regions | Specify stopping and boundary conventions |

These expressions describe mathematical questions. They are a proposed notation for Tensor Space, with no claim of parser support. A rule that inspects the weights while inventing its labels belongs to a different experiment. Declare any dependence on the model first.

## Laws and failure tests

Write $P\preceq Q$ when $P$ can be obtained by recoding $Q$. Then $P$ is coarser. Two questions giving the same partition are equivalent up to renaming. Recodings compose because $(g\circ Q)_*=g_*Q_*$. Integral summation implies $\nu(P)\ge\nu(Q)$ for the common exponent. Hence along a chain the losses telescope. Incomparable questions obey no general diminishing returns principle, as [[The economy of observations]] shows.

For two tensors let $\Delta=Q_*w_T-Q_*w_{T'}$. The recoded question still detects the difference exactly when at least one fibre sum of $\Delta$ is nonzero. At precision $p^k$ replace nonzero by nonzero modulo $p^k$. To retain **every** distinction in a family, require that the kernel of $g_*$ meet the set of attainable differences only at zero. Replacing that set by its linear span gives a sufficient test which may be stronger than needed.

If a proposed invariant $F(T)$ must be recoverable from the answer vector, check whether $Q_*w_T=Q_*w_{T'}$ implies $F(T)=F(T')$ on the declared family. This is necessary and sufficient for a well-defined decoder on attainable answers. It says nothing about efficient computation. In contrast, preservation asks whether a chosen readout already gives the desired value without decoding.

## Work a case by hand

Take a marked subtree. Read its two child spins and ask whether all lower spins are zero. Over several marked subtrees one can report every triple, pool child values on global success, or return just the conjunction that every triple equals $(0,1,\mathrm{true})$. The last two are both recodings of the first. Neither determines the other in general. The histogram forgets order. The bit discards the histogram on failure. Theorem H shows how both can yield the same rate with a suitable rule.

For any new example record the allowed family, two candidate tensors, the strongest question, every recoding, the first differing exact answer, the first separating precision, and which difference remains after normalization. See [[Which questions detect input order]] and [[Tensor Space observation experiments]].
