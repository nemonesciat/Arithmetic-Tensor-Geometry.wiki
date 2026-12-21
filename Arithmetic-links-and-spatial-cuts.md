# Arithmetic links and spatial cuts

[[Paper XXXVII Minimal predictive states]] · [[Minimum predictive geometry]] · [Explore the rotation experiment](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-4/)

[[Paper XXXVI Radix and arithmetic memory]] · [[Space faults and radix]] · [Try the four-message experiment](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-5/)

**Where does a distinction have to go, how many alternatives can cross, and when must they be told apart?** These are separate questions. Spatial dimension controls distances and the number of parallel routes in a regular mesh. The clock and locality set the speed of a hop. The arithmetic of a local instrument can constrain the number of symbols those routes carry. A deadline determines which prefixes of the received data must already be informative.

## One cut, two geometries

Take a grid with 2ℓ sites along each of d axes. Every site on the left has one independent m-valued message to deliver ℓ steps right. Local deterministic coding and storage are free. Each directed edge carries one of q labels per tick. There is no advance knowledge of other inputs.

Cut the mesh in half. There are (2ℓ)^(d−1) forward edges and ℓ times that many messages. Equal incoming transcripts force the same right-side result even with feedback. For q > 1 delivery therefore requires at least the larger of ℓ and ⌈ℓ log_q m⌉ ticks. Shifting one base-q digit at a time takes ℓ⌈log_q m⌉ ticks. At fixed side length dimension cancels from this count. At fixed volume N the distance is N^(1/d)/2. [Theorem 3](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-3/)

## Why change the arithmetic?

Ordinary wires need no frame change. Here we require each signed unit pulse to survive one orientation and vanish in a single second orientation shared by the whole alphabet. A relay multiplies by 9/16, tolerates pre-rounding errors up to 1/32 per coordinate, then rounds to integers. To vanish, a column of the second orthogonal frame must have every entry strictly smaller than 5/6 in magnitude. Silence also counts. Precision here limits the frame alone.

| Binary fractional places | Usable axes out of five | Labels | Ticks for a side-eight grid and decimal messages |
| --- | --- | --- | --- |
| 0 | 0 | 1 | Impossible |
| 1 | 4 | 9 | 5 |
| 2 or more | 5 | 11 | 4 |

At one bit a usable column has four half-sized entries. Two such columns missing different positions overlap in three signs, which cannot cancel. Five columns missing the same position would leave a zero row. At two bits, two overlapping four-axis reflections composed before rounding suffice. [Theorem 4 and experiment](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-4/)

## A deadline can defeat counting

On a line, number sources from the cut outward. The ith message first affects the crossing at tick i and must be determined by tick i+1 for delivery by ℓ+1. Start with one residual possibility. Divide q by the residual count, rounding down, to get the next remainder alphabet a. If zero, stop with failure. The new residual count is ⌈m/a⌉. Success requires the last count to fit q.

Why is this necessary? Distinct unresolved previous messages require disjoint next labels. One branch gets at most a of them for all m new inputs. Why sufficient? Send each remainder at tick one and its quotient at tick two. Both travel one step per tick. Where they overlap, the current remainder and preceding quotient fit in one label.

For ten inputs per source and nine labels the first four residual counts are 2, 3, 4, 5. The fifth is 10. Five messages cannot arrive in six ticks even though 100,000 possible inputs fit inside 531,441 possible transcripts. This converse is for a path. Can parallel rows pool unused labels in time to beat it? [Theorem 5](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-5/)

## What tensors remember

[Theorem 6](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-6/) separates finite precision from eventual approximation. With unlimited terminating digits, every radix gives dense orthogonal frames at width five and above. At widths three and four an odd prime factor is required. At width two a prime factor congruent to one modulo four is required. Strict inequalities survive approximation.

[Theorem 7](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-7/) assigns a deterministic matrix to each time-unrolled network. Composition contracts indices and parallel use takes tensor products. Identifying equal boundary responses gives an equivalence with the realized matrices on labelled ports. It loses route cost. An identity wire and a detour can agree on every input. Reversible coordinate changes alone cannot reproduce a category containing irreversible erasures. Rounding locations also matter. Twice rounding multiplication by 5/8 preserves one, while rounding once after both multiplications gives zero.

## Sources and review status

Cut arguments have a long history. See [Avestimehr, Diggavi and Tse](https://arxiv.org/abs/0906.5394) and [Goles and colleagues](https://arxiv.org/abs/0912.1777). Compare [Chang on streaming delay](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2007/EECS-2007-164.html), [Harada and Munemasa on weighing matrices](https://arxiv.org/abs/1011.5382), [Jaming and Matolcsi on flat frames](https://arxiv.org/abs/1505.03668), [Baez and Fong on network semantics](https://arxiv.org/abs/1504.05625) and [Rupel and Spivak on temporal wiring](https://arxiv.org/abs/1307.6894). The exact deadline criterion and the combined frame and latency example are candidates for review. Priority is open.

[Exact Python checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/04-realizations/exchange.py) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Exchange.lean) · [TensorScript rows](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm)

Lean checks counting under injectivity, arithmetic inequalities, orthogonality ingredients and digit examples. TensorScript checks two product rows. The general network arguments, density and categorical result have written proofs.
