# Arithmetic and the order of learning

[Interactive pilot](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/optimization/) · [Prospective plan](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/dab2d26b0190ab65f3e30ccfd53035ca960d1345/experiments/03-optimization/prediction/PLAN.md) · [Results, literature and reproduction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/03-optimization/prediction)

**Can the geometry of a dataset tell us which order to learn from it?** Fix the learner, learning rate and training horizon. Give the observer the labeled training rows. Ask for the best of 32 orders before taking the first training step.

Iris and Wine motivated a prospective test on Seeds and Banknote Authentication. With one curvature correction the predictor chose a best order in 194/320 full-precision comparisons, placed among the best eight in 311 and beat fresh reshuffling in 280. Splits overlap. Mean held-out loss changed from 0.2641 to 0.2628. An exploratory equal-size pool of random candidates narrowed the advantage to 186/320 wins.

## Six questions

1. **Which frequencies matter?** A gradient applied early is discounted by later updates. Summing with geometric weights preserves phase. Grouping positions by gcd turns all modular stride predictions into correlations on unit groups. The direct and Fourier implementations agreed within 1e-12 per coordinate. Compare [Nuyens and Cools](https://drops.dagstuhl.de/entities/document/10.4230/DagSemProc.04401.3).
2. **Which direction matters?** Maximum centered prefix size cannot tell an order from its reverse. The primary score earned 88% direction credit. The affine swap retains translations and the commutator. See [Sweeney on transfer order](https://proceedings.mlr.press/v306/sweeney26a.html) and [GraB on balancing](https://arxiv.org/abs/2205.10733).
3. **How many interactions?** Zero, one and two curvature insertions gave 173, 194 and 209 exact hits, yet almost identical win counts against reshuffling.
4. **What does selection cost?** Full direct ranking scans 3,840 rows per predictor against 1,200 training updates. Exploratory scalar screening followed by reranking two candidates achieved 193 hits. Freeze this rule before replication and measure time and peak memory.
5. **When does precision matter?** At step 0.05, rounding to a 1/256 grid reduced exact hits from 95 to 9 out of 160. At step 0.20 they fell from 99 to 93. Vary rate and grid independently.
6. **How much evidence is enough?** Try to certify the winner from a cheap summary, refining only candidates whose error intervals overlap. Measure abstention and cost against exhaustive evaluation.

[TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Schedule-Order) checks the affine identities. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Schedule.lean) checks propagation and ranking given valid error bounds. The experimental score remains heuristic. There is no claim of priority, general neural performance or verified speedup.

[[Home]]

**Applied review drafts** · [[Paper XXXIII Learning order]] · [[Paper XXXIV Arithmetic resolution]] · [Experiment archive](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/03-optimization/representation) · [TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Schedule-Order)
