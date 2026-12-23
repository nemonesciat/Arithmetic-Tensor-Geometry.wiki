# What it costs to make one ball look like two

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xliv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLIV) · [[Reusing the library]]
<!-- /library -->

**Paper XLIV · Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xliv-windows.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xliv-windows.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/window_cost.py) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/WindowCost.lean)

On a 100-site ring, colour 49 sites black in seven runs of length seven. Separate them by six white gaps of seven and one of nine. A sliding window of width 14 usually sees a perfect split. The observer's total variation error is exactly 1%. There are 14 changes of colour. If every window must split exactly in half, there must be **100** changes. What is the cost of those last two spare sites?

## Choose the experiment first

Partition one unit of material and send each part to one of two labelled spaces by a rigid motion. Outputs do not overlap in a given space. Compare one random particle's label and blurred position with flipping a fair coin and sampling uniformly from the chosen copy.

* Measuring total material detects the deficit immediately. One unit is missing at every precision.
* Testing a probability law normalizes both experiments to total mass one. The observer knows the copy label. A fair label alone does not guarantee the right position statistics.
* Measuring interface counts the boundary needed to disguise the gaps. It does not count program bits, branch labels or physical energy.

## Four results

1. **What stays hidden.** On a torus, someone who sees a noisy source position guesses its routing branch with probability at most one half plus the total variation error. At zero error at least one bit of branch uncertainty remains. Two complementary masks attain one bit. This is uncertainty per draw. The program defining the stripes can be short.
2. **Which geometry is cheapest.** On a side-n cyclic grid in d dimensions, averaging over a side-r box kills a product of Fourier modes whenever one factor vanishes. Exactly the same modes vanish for width g = gcd(n,r). Perfect balance requires even g and costs at least 2 n^d / g cuts, counting half the sum over both output masks. Alternating slabs of width g/2 attain this. The equality proof rules out a right-angle turn by counting double crossings.
3. **Why approximation matters.** For even r and n = kr + 2, allowing error 1/n changes the minimum from n^d to 2k n^(d−1). The ratio diverges if both k and r grow, even though error and relative window size tend to zero. The example above is k = 7. This arithmetic effect depends on exact zeros of a box average. It need not hold for other observers.
4. **The unit ball.** With uniform noise in a radius-ε ball and any fixed tolerance strictly between zero and one half, the minimum total output perimeter grows on the order of 1/ε. Two label choices suffice. No measurable partition gives exactly the desired noisy law at positive radius. A compactly supported difference cannot vanish under this convolution unless it already vanishes. No claim is made about physically duplicating a ball.

## A proposed rule for information

If every affordable experiment after a transformation pulls back to an affordable experiment before it, distinguishability cannot increase. This is restricted data processing. A proposed research programme is to specify the permissible tests and their prices as part of a tensor's representation. A box average is an explicit tensor product of observation operators. Its kernel explains which patterns can be hidden. The cut count measures the price of realizing them.

This is a modelling principle, not a new foundational axiom. [Mycielski and Świerczkowski](https://doi.org/10.4064/fm-54-1-67-71) connect infinite-game determinacy to measurability. The guessing game here is finite on grids and needs no such assumption. All bounds concern measurable designs and hold in ZFC as well. Restricting the available pieces is enough for the volume argument.

## Review and next experiments

The [Banach–Tarski theorem](https://doi.org/10.4064/fm-6-1-244-277), [Dougherty and Foreman](https://pmc.ncbi.nlm.nih.gov/articles/PMC50414/) and [Grabowski, Máthé and Pikhurko](https://arxiv.org/abs/1601.02958) frame the decomposition question. Compare [Wang et al.](https://arxiv.org/abs/2201.12238) on local balance, [Zhou](https://arxiv.org/abs/2210.10932) on mixing scales and [Galerne](https://www.ias-iss.org/ojs/IAS/article/view/22) on perimeter. Priority is open. We especially seek earlier sharp cut minima for cyclic box averages.

Run `python notes/visibility/window_cost.py` with assertions enabled. The exhaustive experiment covers 353,824 mask and width pairs. Lean checks the one-dimensional lower bound and stripe construction. The other results are manuscript arguments.

**Next question.** A designer commits to a mask. An observer can buy a second window width after seeing the first measurement. How much does it cost to force a detectable discrepancy? In one dimension the two period requirements combine by gcd. In higher dimensions different tensor factors can hide different frequencies. For example, on a 12 by 12 grid take the exclusive OR of horizontal stripes of width two and vertical stripes of width three. Every side-four and side-six box is balanced, yet some side-two boxes are constant. This costs 120 cuts, below the 144 needed for exact side-two balance. Compare this game with [[Paper VI Sharp dyadic probes for binary biquadratic forms]] and [[Volume III research programme]].

Related work · [Paper L · Paradoxical wiring and information conservation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-L-Paradoxical-wiring-and-information-conservation) · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/l.pdf) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paradox_check.py)
