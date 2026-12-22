[[Home]] · [[Volume III research]] · [[Where the theory is used]] · [[Verification register]]

## What does the tensor argument actually prove?

The [applied research programme](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/README.md) asks when a mathematical problem can be turned into an impossible exchange. Start by naming the quantity that must be large, the reason it must be small, and the exact operations allowed on each side. The choice of tensor and control of the errors usually require the most work.

| Guided reading | Calculation to do first | Where ATG enters |
|---|---|---|
| [[Applied ATG and the Riemann hypothesis]] | Count the powers of two in a product of differences. | Compare weighted prime multiplicities with a global size bound while retaining a gain from another digit. |
| [[Applied ATG and the abc inequality]] | Test which of three factors changed. | Compare a bounded cost with a logarithmic gain from an index shared across separated points. |
| [[Applied ATG and the BSD rank theorem]] | Average two rank-one matrices, then test a second moment. | Companion restriction families support the argument recovering independent directions. |

These are expositions of external work. See the [source notes and scope of formal checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/number-theory.md#source-and-verification-register). [[The adelic comparison theorem]] develops the central comparison tool. [[Where the theory is used]] surveys additional applications.

## Practical investigations

1. **Share a label.** In the [three-site laboratory](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/triangle.md), a direct construction costs 7 per bit. Large blocks approach 6. A 339-bit example costs about 6.853 per bit, with immense local spaces. The [script](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/triangle.py) counts the retained labels without allocating the tensors. Find a saving that survives a realistic memory budget.
2. **Design an instrument.** The [three-sensor example](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/sensors.md) uses slopes 0, 2 and 5. Every pair permits recovery over the rationals. Each pair loses precision at a different prime. With all three readings, integral recovery is exact but the best integer linear estimator of the second coordinate amplifies bounded noise ten times as much as the best rational linear estimator. [Run the checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/sensors.py).
3. **Price an approximation.** The [two-term calculation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/cancellation.md) shows that the largest term needed to approximate W grows on the scale of the inverse square root of the permitted error. At error $2^{-20}$ the necessary size is at least 128. A construction achieves 512. With three terms, size one gives exact recovery.

4. **Rewrite a computation.** [[Arithmetic homotopy and the cost of a proof]] gives two equal tensor maps whose schedules cannot be joined by adjacent swaps without temporarily losing a modular distinction. Measure both the number of swaps and the maximum number of collisions along the way.

## Where the method stops

**A proved limitation.** No collection of continuous real-valued monotones under arbitrary real local linear maps can characterize exact conversion, even on three binary legs. Every such test permits the conversion from the two-term diagonal tensor to W in the limit. Exact rank forbids it. [Read the short proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/README.md#a-limit-we-can-prove).

This rules out one family of certificates. It leaves discontinuous tests, bounded arithmetic maps and other formulations available. A claim about a whole mathematical domain would have to specify what counts as an allowed translation first.

**Criterion for a new application.** Give two instances that the proposed encoding must distinguish. Specify the free operations, show that the gain exceeds the losses and compare against a direct solution. The [planar ATG bound](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex#L185-L204) adds something concrete in the wire problem by handling two simultaneous errors. In the sensor problem the gcd calculation already settles the basic question.

[[Research by topic]] · [[The geometry of resource exchange]] · [[Review queue]]

[[The sharp universal rank exponent]] · [[Rank under feedback]] · [[From independent copies to observable histories]]
