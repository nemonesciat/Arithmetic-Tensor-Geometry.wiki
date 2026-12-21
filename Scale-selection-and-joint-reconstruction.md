# Scale selection and joint reconstruction

[Paper XXXIX, draft 2](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xxxix.pdf) · [[The geometry of persistence and the cost of motion]] · [[The inertia of information]]

## Can a system choose its own size?

[Theorem 7](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-7/) separates a scale shared by all solutions from one chosen by the initial state. Suppose rescaling everything must rescale the answer. If the entire input stays identical under doubling, the answer must equal twice itself. No positive finite length can do this. Even a random choice with a probability law unchanged by doubling fails, since every doubling interval would have to receive the same probability.

An individual state can break the symmetry. A competition between a cost that grows with width and one that falls with width can select an exact ratio. The original kink's mass times its rotational inertia is π²/2 in the paper's units even though the interaction scale changes either factor. Compare [Townes solitons](https://arxiv.org/abs/2103.03156) and [quantum dimensional transmutation](https://arxiv.org/abs/hep-th/0003255). Neither makes the choice of physical inputs irrelevant.

## What can form from radiation?

[Theorem 8](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-8/) gives a necessary energy threshold. Compact initial disturbances about a single vacuum preserve both ends at any finite time. To reach the opposite pole and return requires at least twice the kink rest energy. A lower threshold applies to partial excursions. Above threshold we have no formation theorem. [Romańczukiewicz](https://arxiv.org/abs/hep-th/0501066) studies pair creation in another field model.

Constraining motion to a marked great circle gives an integer ladder of minimum energies |n|M. For more than one transition this is an infimum approached by separating the transitions. These values are neither trapped vibrational frequencies nor a list of elementary masses. The integer winding restriction can disappear on the full sphere.

## Learning both the ruler and the law

[Theorem 9](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-9/) studies a field with a marked polar coordinate u. The metric is ℓ² du² + G dφ², and the potential is F²/2. The observer can apply a known family of exponential modulations and measure rest mass and angular inertia. The two curves determine

$$
A=\ell F,\qquad B=\ell G/F.
$$

If the coordinate is calibrated arclength, this gives F = A and G = AB. If the calibration is unknown, multiplying ℓ by a positive smooth factor h and dividing F by h and G by h² leaves every reading unchanged. Take h equal to one near the poles. Even total lengths can differ.

**Area survives.** The area density is √(AB). A local measurement of the static profile slope in inverse form C = dx/du gives the missing information. Then ℓ = √(AC), F = √(A/C) and G = B/C.

In the [synthetic test](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/07-inertia/joint.py) two meridian lengths are 3.141593 and 3.490305. Mass and angular response agree at all five tested controls. The proof covers the entire curve and needs exact data around zero. [Vachaspati](https://arxiv.org/abs/hep-th/0309086) studies reconstruction from different observables, the excitation spectrum of a defect.

**Next question.** With finite precision and only finitely many controls, how much of the area density remains recoverable before the separate geometry and law become impossible to estimate?
