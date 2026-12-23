# Paper XXXIII · Arithmetic spectra and the geometry of learning order

<!-- library -->
[2 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxiii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXXIII) · [[Reusing the library]]
<!-- /library -->

Review draft · [Manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxiii-order.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxiii-order.tex) · [[Arithmetic and the order of learning]]

**How cheaply can we choose an order before training?** We know the labeled rows, horizon and step size. Each candidate repeats a modular walk or its exact reverse. A centered prefix score cannot distinguish the two directions. Earlier updates face more contraction, so a weighted score can.

## Results for review

- Theorem 1 expands a discounted recurrence by ordered curvature insertions. The residual identity is in [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/schedule.thm). [ATG.Schedule](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Schedule.lean) proves conditional ranking given valid bounds.
- Theorem 2 decomposes the scalar signal by gcd into unit-group correlations. Written proof with a computational cross-check. [Nuyens and Cools](https://drops.dagstuhl.de/entities/document/10.4230/DagSemProc.04401.3) developed a related computational method for lattice rules.
- The primary real-data predictor picked a best order in 194 of 320 cases. A two-candidate shortlist selected after that experiment was frozen for a synthetic sweep. At full precision the shortlist won 38/80 squared-loss tasks and 51/80 logistic tasks against the 32-order oracle by matching its minimum. Full reranking matched 35 and 57 respectively. The best predictor depends on the task. Search time exceeded the cost of one short run.

## Review question

Can one amortize the force transform over many rates, starts or training runs? Compare against equal-time random candidates and online gradient balancing. See [GraB](https://arxiv.org/abs/2205.10733) and [Sweeney](https://proceedings.mlr.press/v306/sweeney26a.html). Priority remains open.

[[Paper XXXIII Learning order]] · [[Paper XXXIV Arithmetic resolution]] · [Experiment archive](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/03-optimization/representation) · [TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Schedule-Order)

Related work · [Paper LI · The information economy of learning](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-LI-The-information-economy-of-learning) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/li.pdf) · [Protocol](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_protocol.md)
