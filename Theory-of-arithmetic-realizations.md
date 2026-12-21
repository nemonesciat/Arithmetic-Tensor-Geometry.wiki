# A theory of arithmetic realizations

[[How many bits are in a frame]] · [Applied theorem catalogue](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/) · XXXV, Theorems 13–21 · [[Circuits in a frame]] · [[Space faults and radix]] · [[Paper XXXVI Radix and arithmetic memory]]

[[Computational power of a fixed tensor]] · [Rank-one proof module](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RankOneOrder.lean)

[[Paper XXXV Arithmetic realizations]] · [[Paper XXXIV Arithmetic resolution]] · [[Paper XXXIII Learning order]] · [Experiment archive](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/04-realizations)

A geometric law F becomes a computation after choosing coordinates U, arithmetic Q and observations O. Changing representation while carrying the grid and readout along preserves the experiment. Changing coordinates inside a fixed arithmetic system may change what happens.

## Three independent questions

1. **Time.** At fixed precision, which transitions, attractors and memories occur? Record transient trees and cycles separately. Paper XXXV demonstrates any finite deterministic rule on designated states even for a map with constant exact second iterate.
2. **Precision.** Which graphs recur as the grid is refined? For a common rational center and affine contractions, translate by the integer part of the scaled center. The fractional part runs through a modular orbit. For a one-third contraction the fixed-point count minus one reads the XOR of adjacent binary digits of the center. This separates rational and irrational centers by eventual periodicity.
3. **Observation.** Which states have distinguishable futures? Identify states whose entire allowed output sequences agree. This quotient is deterministic. An exact lattice observer can read a permanent register while an observer using a fixed distance threshold eventually sees no separation.

## The six investigations

| Direction | Current answer | Next stronger test |
|---|---|---|
| Finite simulation | All trajectories enter the code in the guarded construction | Minimize rank at fixed margin |
| Autonomous memory | Affine globally, quadratic on an invariant cube | Minimize dimension at fixed noise margin |
| Arithmetic centers | A digit readout, and a complexity obstruction for algebraic irrationals | Classify graph frequencies without assuming normal digits |
| Frames | An explicit rational rotation erases every simulated rule | Characterize all preserving frames |
| Macroscopic observation | For a fixed Euclidean threshold and contraction bound, dimension must grow at least as inverse grid spacing squared. Independent copies attain the exponent. | Include readout budget and noise |
| Design | Implement a controller or suppress accidental feedback with the same exact geometry | Count precision inside the multiply, coefficient storage and energy |

## Where the literature enters

[Alon, Dewdney and Ott](https://people.cs.georgetown.edu/~cnewport/teaching/cosc844-spring17/pubs/nn-finite.pdf) study neural simulation of automata. [Goles and Olivos](https://www.sciencedirect.com/science/article/pii/0012365X80901211) study symmetric threshold dynamics. [Baier and collaborators](https://arxiv.org/abs/2009.13353) study rounded reachability. [Akiyama and Pethő](https://arxiv.org/abs/1206.3868) study periodic orbits of discretized rotations. [Adamczewski and Bugeaud](https://annals.math.princeton.edu/2007/165-2/p04) supply the digit complexity theorem. The proposed contribution connects these questions under strong restrictions on what the exact map can remember.

[[Entire recurrent graphs and unbounded computation]] answers the earlier question about unintended cycles. The remaining optimization problem is to realize a prescribed recurrent graph with minimum rank, wiring and arithmetic precision. Compare [OpenAI's arithmetic tensor geometry](https://github.com/openai/math/tree/main/preprints/Arithmetic-tensor-geometry-December-11-2026), which measures wire cost for a different tensor transport problem. We have no formal reduction between the two cost models.
