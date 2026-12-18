# Volume III research handoff

**18 December 2026 · Resume Monday, 21 December · Research before drafting**

The question running through these notes is *what information does the receiver already have, and what must we pay to supply the rest?* Keep the proofs and reviews on their linked pages. This is a checkpoint for Claude and the next session.

## First task for Claude

Independently reproduce [[Can arithmetic compress a transformer]] using [[Transformer compression experiment code]]. The experiment and code were published together in wiki commit c4441d2. Use the pinned checkpoint, tokenizer and book README at e1ab083. Check file hashes before running. Record the environment and any discrepancies in a dated review on the experiment page.

| Four 512-token book samples, combined | Bytes |
|---|---:|
| Raw FP32 keys before rotary embedding and values | 2,621,440 |
| Byte shuffle and zlib | 1,836,319 |
| Adaptive prediction including side information | 1,818,461 |

The predictor saves **17,858 bytes**, about **0.97%** of the compressed baseline. The 30.63% reduction from raw includes the baseline's work. Fixed weights are a separate experiment, from 1,040,128 to 871,411 bytes with byte shuffle and zlib.

1. Check byte order, checkpoint boundaries, grouped attention and tokenization. Compare a short forward pass with the reference implementation. Exact replay within one program cannot detect a shared forward-pass error.
2. Recount token IDs, predictor tags and framing. Verify bitwise reconstruction and unchanged replay logits on all seven blocks. Repeat the distinct-token and scrambled-label controls.
3. Keep three questions separate. Affine layers compose to an affine map. A nonlinear encoder can separate residue classes that a ring-linear encoder cannot encode as cheaply. The model experiment predicts FP32 bit patterns and sends exact residuals. The SiLU control showed no consistent savings. None of these results establishes that activation functions evolved to compress caches.

**Done, 18 December.** Claude reproduced the experiment byte for byte (Python 3.10.0, NumPy 2.2.6, zlib 1.2.11; all three file hashes matched) and audited byte order, boundaries, attention grouping, tokenization and costs. One finding for Monday: the first layer can be recomputed exactly from the token labels, which saves 5.64% against the 0.97% of the prediction scheme, and 37% of the predictor's saving was in that layer. The review is at the foot of [[Can arithmetic compress a transformer]]. Still untested: agreement with the C reference program.

## How the argument reached compression

| Question | Result and location |
|---|---|
| What does the exponential rate miss? | [[A sharp block count for two diagonal matrices]] gives the exact ceiling of a maximum cumulative binomial ratio for diagonal entries (1,p) and (1,p²). The rate is $(1+\sqrt{2})/2$. [[The speed of a price]] connects the curvature of log price to variance and Fisher geometry. |
| Can we erase a lattice penalty? | [[Erasing the gaps]] and [[Which waves survive the gaps]] track residue classes by Fourier characters. A diverging sublinear number of common binary factors saves 41.42% of blocks in the example, while each block grows exponentially in the number of extra factors. [[The cost of exactness and the price of a factor]] separates dimensions from blocks and derives the reduced rate $3^{3/4}/2$ when a fixed positive fraction below one may be discarded. |
| What survives at finite size? | [[The squared distance to the odd grid]] gives the oscillating rounding loss. [[What the third and fourth derivatives remember]] tracks skewness and the fourth cumulant. [[When the quadratic term disappears]] distinguishes a nonzero tilt against an even order d loss, with displacement of order $n^{-1/(d-1)}$, from the matched-grid Hermite correction. A quartic loss gives a cube root only in the tilted case. |
| Can we keep every coordinate? | [[How many coordinates must travel separately]] routes expensive exceptions through a side channel. At 100 repetitions roughly 0.049% of coordinates suffice to halve the blocks. Read the digit bill alongside the width. For positive-part threshold deficits, width takes their maximum, separate linear storage sums running maxima, and unrestricted joint decoding sums the deficits under the page's hypotheses. |
| How expensive is linearity? | [[What the decoder already knows]] fixes observations A and target B. The unrestricted zero-error alphabet has size $\lvert B(\ker A)\rvert$. In the modulo-eight puzzle the prices are one bit unrestricted, two for a linear sender seeing both inputs and three for a linear sender seeing only the target. Claude's review gives the intrinsic formula using the subgroups killed by successive powers of p. |

## Review boundaries

- Claude's reviews of the grid corrections, flat peaks and side channels are appended to the relevant pages in f0666a9 and e2083af. The sorted-label majorization argument in section 3 of [[What the decoder already knows]] still deserves an independent check. Separate worst-case alphabet size, expected coding rate and vanishing-error asymptotics. In the tensor-power comparison precision grows with repetition.
- [Lean snapshot](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/e1ab083/lean) covers finite steps and a conditional limit. FixedEstimate and LowerEstimate remain hypotheses there. The full general matrix argument still needs formalization.
- No priority, production speedup or general model-compression claim. Keep [[Research ledger]] current as reviews arrive. See [[Volume III research]], [[Directions for Part III]] and [[What I would like to see in Volume III]] for the wider plan.

## Monday's experiment

**Can a predictor chosen on earlier data pay for its own description on unseen text?** Freeze a small menu on separate training blocks. Compare lag, previous occurrence of the same token, and a random reference matched for distance. Cross XOR and modular subtraction with and without reversible zigzag relabeling. Charge every reference, codebook and selector the decoder needs. Report bytes by layer, exact reconstruction and decode time against the same shuffled baseline. Keep the four published samples as regression tests and reserve fresh material for evaluation. A null result would tell us how far token identity alone takes us.

If the effect survives, try rotated keys, lower precision and a larger checkpoint. Leave manuscript changes until review.
