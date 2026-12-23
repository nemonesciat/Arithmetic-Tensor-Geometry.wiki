# The information economy of learning

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/li/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=LI) · [[Reusing the library]]
<!-- /library -->

**Paper LI · Review draft 1** · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/li.pdf) · [Manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-li-feedback-price.tex) · [Lean steps](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/FeedbackPrice/)

## Can the cost of a correction determine where a network learns?

A trainer calculates a full gradient and must tell a remote copy which weights to change. If an update costs twice as much to deliver to one hidden bank, does the cheaper bank learn more? In this pilot, the answer depends strongly on whether the trainer remembers corrections that it could not deliver.

The model class was fixed in advance. A 64–32–10 tanh classifier was trained on scikit-learn's digits data with a different stratified split for each of twelve seeds. We held the split, initialization and 200 minibatches fixed within each comparison. Only the return channel is metered. The experiments do not give all methods equal compute, memory or energy.

## Six codecs under equal bit budgets

Each dense field has two or four bits. Sparse packets contain a 12-bit address and a four-bit correction. Every transmitted field costs its full width, even for a zero correction. The two columns show mean final accuracy over twelve paired seeds.

| Policy | 4,736 bits per round | 9,472 bits per round |
| --- | ---: | ---: |
| A · Uniform precision | 93.33% | 94.96% |
| B · Largest gradients | 93.46% | 94.50% |
| C · Random subset | 81.98% | 89.33% |
| D · Retain the residual | **95.06%** | **95.04%** |
| E · Diagonal curvature | 93.41% | 94.48% |
| F · Quantized gain and persistence forecast | 93.76% | 94.72% |

D keeps a local record of the difference between the desired and delivered correction. F gained 0.30 and 0.22 percentage points over B. At the higher budget the dense baseline nearly matched D. A larger test is needed to distinguish small differences. The CPU measurements and dispersions are in the paper.

## Which connections become useful?

The structural experiments start with zero input weights. Give the left 16 hidden units a cheap route and the right 16 an expensive one, then swap prices and repeat on the same data.

* **Fixed layout.** With a one-time address mask and a common bit-hop budget, the left share of installed input links moved from 61.27% to 34.80%. The score-selected layouts outperformed masks matched by bank counts, although the random control could select inactive pixels.
* **Dynamic routing.** Remove the mask and reallocate every round. The table shows the change in the left share in percentage points when the left bank becomes cheap. Each run costs 1,075,200 bit-hops. This and the following checks were exploratory.

| Left share of | Magnitude | With error feedback |
| --- | ---: | ---: |
| Nonzero corrections | 75.65 | 38.46 |
| Final nonzero input weights | 31.63 | 1.37 |
| Sum of absolute input weights | 53.54 | 1.06 |
| Absolute input weights on a common replay stream | 45.44 | 0.22 |

The replay drives both routes with the same gradients from dense SGD. The update traffic remains asymmetric while the cumulative corrections nearly agree with memory.

**Remove one bank without retraining.** Under magnitude routing, the cheaper half alone scored 90.51% and the expensive half 64.07%. With residual storage those accuracies were 88.57% and 87.94%. Prices influenced which units could carry the task. The experiment did not generate a new number of layers or neurons. A natural next experiment is to put a price on the memory itself and vary its precision.

## What the mathematics adds

With a residual initially zero, delivered corrections sum to desired corrections minus the last residual. For two routes with a common stream the difference in cumulative corrections is bounded by the sum of their residual norms. Nothing here guarantees those residuals stay small.

There is also an arithmetic constraint. Give a frame capacity two, with each coordinate allowed one packet per frame. Across two frames a cheap coordinate needs two packets and a dear one needs one double-price packet. They fit the total budget exactly and cannot be scheduled. The cheap coordinate must be present in both frames. [Theorem LI-4](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/li/#LI-4) gives the exact extra inequalities for even capacities. The small enumeration checked 463,680 vectors and ruled out 8,692 false positives from volume and individual limits alone. The theorem applies to known demands with no intermediate deadlines.

## Reproduction and status

[Protocol](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_protocol.md) · [Main training](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_price.py) · [Summary](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_summary.py) · [Routing and replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_routing.py) · [Ablation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_ablation.py) · [Schedule enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_cuts.py)

Raw tables · [Six policies](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_trials.csv) · [Fixed layouts](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_layouts.csv) · [Routing](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_routing.csv) · [Replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_replay.csv) · [Bank removal](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/feedback_ablation.csv)

Run in that order with Python, NumPy 2.1.3 and scikit-learn 1.6.1. Use a scratch copy since rerunning writes tables. Lean covers algebra, frame arithmetic, residual accounting and selected steps of the schedule proof. The code, measurements and full flow argument require separate review.

Related work includes [Baldi and Sadowski on learning channels](https://arxiv.org/abs/1506.06472), [Karimireddy et al. on error feedback](https://arxiv.org/abs/1901.09847), [Clune et al. on connection costs](https://arxiv.org/abs/1207.2743), [SNIP](https://arxiv.org/abs/1810.02340) and [RigL](https://arxiv.org/abs/1911.11134). Priority for the paired reversal experiment is open.

[Paper XXXIII](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxiii/) · [Paper XXXIV](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxiv/) · [Paper XXXV](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxv/) · [Paper L](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/l/)
