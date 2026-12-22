# The inertia of information

[Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlix-response.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlix-response.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Response.lean) · [Exact experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/response_check.py)

Relative controls redistribute a fixed total response across modes. For a simple graph with calibrated integer half-gaps satisfying additive separation, spectral moments through order three recover the edge assignment at one exact temperature under the stated arithmetic hypotheses.

[[Paper XLII Can persistence select a geometry]] · [[Repair restores the linear price]] · [[What a signed loop can reveal]]

[[Paper XLI Can a persistent record select its own size]] · [Optimal carriers and announced outages](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-3/) · [The price of a second copy](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xli-4/)

**Research programme** · [[Paper XL The inertia of information]] · [Maintaining the carrier](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xl-7/)

We study three different prices. How hard is it to translate a persistent pattern? How much occupied geometry does readable information require? How much must we spend to keep that geometry usable? Papers XXXVIII and XXXIX motivate the first question. XL isolates the second and third in an oscillator model. A central test is whether a measurement misses an entire family of relative motions.

[Paper XXXVIII, draft 4](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xxxviii.pdf) · [Theorem 16](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-16/) · [Readout experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/06-transport/readout.py) · [[The geometry of persistence and the cost of motion]]

**How much inertia must a library of records have if it fits in a given space and every record must be readable?**

Imagine encoding D messages by normalized scalar shapes on a line. Each is carried rigidly. The field has a kinetic cost σ times half the integrated squared speed of change. Translating a shape therefore gives inertia σ times its integrated squared slope. A reader gets one measurement with one positive operator per message, summing to the identity. The Born rule gives the probability of reading a message correctly. We require success at least q for **every** message.

X is the mean squared distance from a common origin, averaged uniformly over messages. M is their mean inertia. Broadening all the shapes can reduce M arbitrarily while keeping every success probability fixed, if the reader is rescaled too. The scale-invariant quantity is XM/σ.

## Two sharp conclusions

* With a single component and perfect readout, XM/σ is at least D²/4. This is 4ᵇ/4 for b bits. Equality is possible.
* Supply one independent component per label and the price drops to 1/4 for any number of messages. This comparison treats the components as free resources.

In the first setting information must be encoded in spatial variation. In the second it can be stored in the component index. The conclusion is a law about the field, reader and permitted resources together. It assigns no universal mass in kilograms to a bit.

## Allowing readout errors

The proof reduces a spatial problem to the spectrum of a harmonic oscillator. The oscillator is a mathematical device for combining two costs. No physical trap is required. For r components list the energies 1, 3, 5, …, repeating each r times. Use the first D and write them as aⱼ.

For any s greater than −1 set wⱼ = 1/(aⱼ + s), S = Σ wⱼ and T = Σ wⱼ². Mix the modes with a Fourier matrix, weighting their amplitudes by wⱼ, then use the unweighted Fourier basis for readout. Every label has the same success S²/(DT). The construction attains the lower bound at that success.

For four scalar messages the three operating points are

| Minimum correct readout | Minimum XM/σ |
|---|---:|
| 25%, random guessing | 0.25 |
| 125/164, about 76.2% | 6241/6724, about 0.928 |
| 100% | 4 |

The proof compresses the cost operator onto the span of the messages, bounds the measurement by an inverse trace, and uses the harmonic mean inequality. The same spectral expression applies to a single quadratic cost under a per-label cost ceiling and average success. We do not relax both requirements at once.

## Prior work and review

[Energy-constrained communication](https://arxiv.org/abs/2405.07231), [photon-number constrained discrimination](https://arxiv.org/abs/2412.13000) and [purity-bounded uncertainty](https://arxiv.org/abs/quant-ph/0411067) already study closely related restrictions. A [mass–energy–information equivalence proposal](https://researchportal.port.ac.uk/en/publications/the-mass-energy-information-equivalence-principle/) asks a different physical question. Our cost is kinetic, with specified rigid motion and readout. It is not a thermodynamic erasure cost.

Please check whether the exact all-spectrum optimization in Theorem 16 has a prior equivalent formulation. In particular compare the worst-label success and mean-cost quantifiers. No priority claim has been established. The next problem is to add noise in preparation and a physical cost for components.

[[Inertia and the cost of preserving a record]] separates the energy needed to change a record from the inertia needed to move it. [[Scale selection and joint reconstruction]] asks what an observer can identify without prior units.
