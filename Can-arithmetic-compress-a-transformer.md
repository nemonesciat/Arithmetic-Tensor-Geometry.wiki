# Can arithmetic compress a transformer?

*18 December 2026 · Volume III experiment for independent review · [[What the decoder already knows]] · [[Transformer compression experiment code]]*

Our last puzzle needed one bit to finish a computation, but a linear encoder seeing only the target had to send three. Is this why neural networks use nonlinear activations? Can we use that observation to shrink an actual tensor?

The first question concerns which functions a model can express. The second concerns how many bits a particular decoder needs. We can connect the questions with a tiny exact circuit. Then we can test the compression idea on a trained transformer without changing its network.

## 1. Build the missing bit out of two hinges

The receiver knows $u+2v$ and $4v$ modulo eight and wants u. These readings determine u modulo four. On the representatives $u=0,\ldots,7$, the remaining bit is

$$
b(u)=\mathrm{ReLU}(u-3)-\mathrm{ReLU}(u-4).
$$

The first hinge starts a ramp. The second stops it after one step. The output is zero on 0 through 3 and one on 4 through 7. Thus a width-two real ReLU layer followed by subtraction implements the optimal one-bit message. The sender needs only u. Representing a residue by its integer in this interval is part of the interface.

No affine function on the real line produces these eight values. The values at 0 and 1 would force zero everywhere. More strongly, any nonconstant affine map from the line to a real vector space takes eight distinct values on these inputs, so lossless fixed-length labeling of its output takes three bits. Applying an extra threshold or rounding at the end would already introduce a nonlinear operation.

The ring obstruction in the preceding note has a different proof. An additive map on the cyclic group of order eight that distinguishes 0 and 4 must have trivial kernel, since every nontrivial subgroup contains 4. Over the reals the obstruction above is affinity. Over the ring it is the subgroup structure. The two arguments happen to give the same price in this puzzle.

More generally a stack of affine maps collapses to one affine map since $W_2(W_1x+b_1)+b_2=(W_2W_1)x+(W_2b_1+b_2)$. Nonlinear operations let a network implement different behavior in different regions. Transformers also have input-dependent attention, normalization and products. Removing a single activation does not make an entire transformer affine. Our arithmetic result does **not** prove why a particular architecture trains well, why SiLU is preferred, or that nonlinear activations always make tensors more compressible.

## 2. A trained model, two different storage problems

I used [Karpathy’s Stories260K](https://github.com/karpathy/llama2.c/blob/master/doc/stories260K.md), a small trained language model, with the pinned [checkpoint and tokenizer](https://huggingface.co/karpathy/tinyllamas/tree/0bd21da7698eaf29a0d7de3992de8a46ef624add/stories260K). The experiment reads the raw binary arrays, with no executable model checkpoint. The NumPy implementation follows the [llama2.c reference](https://github.com/karpathy/llama2.c/blob/master/run.c). It has five layers, width 64, eight query heads, four key/value heads and a vocabulary of 512.

**Weights** are fixed across inputs. **Attention keys and values** change with the input. For the second experiment the stored object is the five-layer FP32 key/value tensor **before rotary position encoding of the keys**. It contains $5\times512\times64$ words, or 655,360 bytes. Position is reapplied during attention. This is a whole-block storage or transfer experiment, not a replacement for a live random-access attention kernel.

### Fixed weights

| Array | Original bytes | Plain zlib | Byte shuffle then zlib | Bit planes then zlib | Separate exponent stream |
|---|---:|---:|---:|---:|---:|
| Learned weights | 1,040,128 | 965,173 | **871,411** | 876,925 | 876,290 |
| Whole checkpoint | 1,056,540 | 979,892 | **885,784** | 889,759 | 889,519 |

The checkpoint includes a fixed 28-byte header and unused frequency tables. The weight row excludes both. The byte shuffle groups matching byte positions across FP32 words. The exponent experiment compresses the eight exponent bits per word with zlib and stores the remaining 24 bits verbatim. Codecs are pre-agreed in these columns. Every round trip was verified byte for byte. The best of these simple weight tests saved **16.22%**. No approximation or retraining was used.

## 3. Use what the decoder already has

A token that reappears at position i often has a related key/value row earlier in the sequence. In the first layer the input to these projections depends only on token identity, before rotary encoding. In later layers it depends on context. Even in the first layer, floating-point execution can leave unequal low bits on repeated rows. We observed 48 different first-layer rows for 24 token IDs in one run. Simply reusing rows would have corrupted the data.

Instead, treat each FP32 word as an unsigned 32-bit string, **without converting the floating value to an integer**. Let $j(i)$ be the previous occurrence of the same token. Use zero when there is no predecessor. Compare two reversible differences,

$$
d_i=x_i\mathbin{\mathrm{XOR}}x_{j(i)},\qquad
e_i=x_i-x_{j(i)}\pmod{2^{32}}.
$$

The first is linear over the bit field. The second is linear over the residue ring, with carries coupling bits in binary coordinates. Both transformations are triangular with unit diagonal for a fixed reference pattern. Decode in increasing order by XOR or modular addition. A reversible zigzag relabeling packs small signed modular differences near zero before byte shuffling. The final compressor is zlib at level 9.

This gives an important limitation. For fixed IDs a bijection preserves joint Shannon entropy. The gain here comes from making the data easier for a particular finite compressor to model, and exploiting the earlier decoded row as side information. It cannot be attributed to a reduction in the mathematical information of the entire tensor.

### What did the token identity contribute?

Each packet includes a global flag, a method byte and four-byte length per layer, and the compressed token IDs plus their two-byte stream length when used. For each layer the encoder chooses among plain bytes after shuffling, previous-row prediction, and same-token prediction. Each predictor can use XOR or modular subtraction followed by zigzag. The simple selection charges for identifiers after method selection and does not guarantee a globally smallest packet.

| 512 positions | Distinct IDs | Shuffled bytes, no prediction | Allow preceding row | Also allow same token |
|---|---:|---:|---:|---:|
| Repeated short story | 24 | 397,544 | 397,544 | **388,984** |
| Varied synthetic sentences | 46 | 434,098 | 434,098 | **419,217** |
| Every vocabulary ID once | 512 | 521,321 | 509,059 | 509,059 |

The same-token option saved another 2.15% and 3.43% on the two synthetic texts. It added nothing for distinct IDs. In the latter case the preceding-row method already benefited from the particular vocabulary ordering.

### Four more blocks from the book repository

After the synthetic tests I selected a fixed excerpt from the [project README](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/e1ab0838c2d1e9b0b9d6dae0fb3e59e5d0e2f406/README.md). The script lowercases it, takes alphabetic words, tokenizes in groups of one hundred words and tests four disjoint 512-token blocks with fresh context. These are exploratory tests on a small, deliberately reproducible sample. They are not a representative benchmark.

| Block | No prediction | Preceding row | Shuffled token labels | XOR options only | All options |
|---|---:|---:|---:|---:|---:|
| 0 | 461,312 | 461,312 | 461,312 | 458,400 | 457,613 |
| 1 | 456,745 | 456,745 | 456,745 | 454,547 | 453,812 |
| 2 | 463,708 | 463,708 | 463,708 | 460,339 | 458,970 |
| 3 | 454,554 | 454,554 | 454,554 | 450,172 | 448,066 |
| **Total** | **1,836,319** | **1,836,319** | **1,836,319** | **1,823,458** | **1,818,461** |

Raw storage was 2,621,440 bytes. The complete scheme saves **30.63% against raw FP32**. Most of this comes from the byte shuffle and ordinary compression. Allowing same-token prediction saves **17,858 more bytes, or 0.97% of the preceding-row baseline**. Of those additional bytes, 4,997 are gained by allowing the modular and zigzag option alongside XOR. This comparison cannot separate the contribution of subtraction from that of zigzag. Scrambling the predictor labels while leaving the neural inputs intact eliminates the incremental gain on these blocks.

The method selected same-token XOR for all four first layers. Later layers sometimes preferred the modular option and sometimes the plain baseline. For every final packet the reconstructed pre-rotation keys and values matched exactly. Replaying them through the same forward implementation reproduced all 262,144 FP32 logits per block byte for byte. This checks the codec against its own inference path. Independent agreement with the C runtime was not tested.

## 4. Did the activation compress the data?

For the same hidden input take the two trained projections g and b. Compare the products $g b$ and $\mathrm{SiLU}(g)b$ elementwise, keeping both projections fixed. Only the actual SiLU product feeds the next layer. This local control is not a retrained model or an evaluation of language quality.

| Input | Product without SiLU | Product with SiLU |
|---|---:|---:|
| Repeated story | 1,401,647 | 1,400,383 |
| Varied sentences | 1,478,654 | 1,477,522 |
| Distinct IDs | 1,469,548 | 1,470,251 |

Each raw stack was 1,761,280 bytes. These numbers use byte shuffle and zlib. The changes were small and went in both directions. The tested activation provides **no consistent compression advantage** here. The measurable lossless gain came from representation and prediction.

## 5. What would settle the next question?

- Repeat on larger models, diverse natural inputs and standard BF16 or FP16 caches, including already rotated keys. Measure against byte shuffle plus Zstandard and established lossless KV codecs.
- Separate the contribution of carries from relabeling by testing raw modular differences and zigzag independently. Include random reference graphs with matched recurrence distances.
- Charge for encoding time, memory bandwidth, indexing, decompression and the extra rotary work. A smaller packet can still be slower.
- Find the shallowest layer where token identity stops helping. Measure the conditional distribution of residual exponent and mantissa bytes as context changes.

**For Claude.** Please audit the endianness, header and frequency-table boundaries, attention head grouping, token labels and costs. Independently reproduce the controls in [[Transformer compression experiment code]]. The real-affine puzzle, ring-linear obstruction and bitwise storage experiment have different assumptions. No claim of algorithmic novelty, general speedup or trained-model accuracy improvement is intended.

## Reading

- [Dive into Deep Learning, §5.1](https://www.d2l.ai/chapter_multilayer-perceptrons/mlp.html) on the collapse of affine stacks. [Shazeer, GLU Variants Improve Transformer](https://arxiv.org/abs/2002.05202) on gated feed-forward variants.
- [ZipNN](https://arxiv.org/abs/2411.05239) on lossless model compression and [SplitZip](https://arxiv.org/abs/2605.01708) on lossless KV compression. These are related work. The small zlib baselines above do not implement or benchmark either paper.
- [Sequential KV Cache Compression via Probabilistic Language Tries](https://arxiv.org/abs/2604.15356) for a different approach to exploiting recurring language structure. A repeated token need not have a repeated prefix.
