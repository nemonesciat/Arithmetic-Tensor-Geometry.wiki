# Inertia and the cost of preserving a record

[Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor) · Relative controls redistribute a fixed total response across modes. For a simple graph with calibrated integer half-gaps satisfying additive separation, spectral moments through order three recover the edge assignment at one exact temperature under the stated arithmetic hypotheses.

[[Internal transport and effective mass]] · [[Paper XXXVIII The least length of a hidden mode]] · [Manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxviii-transport.pdf) · [Experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/06-transport)

**Can inertia emerge from carrying information?** In a field theory the answer depends on which changes count as motion and which changes would destroy the record. Three tests make the question precise.

| Test | Experiment | Quantity |
|---|---|---|
| Rest gap | Compare one excitation at rest with a specified vacuum | Energy difference |
| Inertia | Measure how energy changes for small positive and negative momentum | Inverse momentum curvature |
| Persistence | Try every allowed continuous path between two records at fixed charge and momentum | Smallest peak energy above the initial state |

## A pulse that carries a bit

Imagine three parallel channels extending indefinitely. Around their triangle the phase can advance by a third of a turn per step, or retreat by a third. The sign is a bit. An attractive nonlinearity maintains a localized pulse along the line. The internal triangle is given. The pulse has no axial wall. This is a new model after the pinned pair in Theorem 8.

[Theorem 11](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-11/) gives an exact traveling pulse for both signs. With channel mass m, total integrated intensity N and focusing coefficient g, its mechanical inertia is mN. Holding m and N fixed while changing g alters the strength of the binding without changing this inertia.

[Theorem 12](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-12/) prices the switch. At equal mass and focusing strength the energy barrier is mg²N³/32. A continuous switch must at some point have exactly half the charge left in the initial channel. The field can approach the bound by forming two widely separated pulses. At fixed coupling, a guarantee against larger energy perturbations requires more charge and hence greater inertia. Adding equally good internal labels can increase record capacity at the same inertia if extra channels are free.

## When motion opens a cheaper route

[Theorem 13](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-13/) is the priority for review. The third channel pays an excitation energy but has a higher kinetic mass. At fixed total momentum that makes motion cheaper. We match its binding coefficient to the other two. For each proposed auxiliary charge fraction, compare two costs.

1. The highest energy on the way to that fraction while the opposite winding remains empty.
2. The energy where both windings have equal charge at that fraction.

Minimize the greater cost over all fractions. Every path has to reach a tie. A path that uses just the first winding, then both, then just the other winding attains the limiting price. Lifting this argument from fractions to fields requires an infinite line and permits temporary fragmentation.

In the example the auxiliary channel is 50% heavier. Both binding magnitude and full auxiliary excitation cost are one. K is half the initial translational kinetic energy.

| K | Barrier on a grid with 160 divisions |
|---:|---:|
| 0 | 0.7500 |
| 2 | 0.4579 |
| 3 | 0.1480 |
| 3.5 | 0.0449 |
| 4 | 0 |

The independent grid search allows changes between any two populations. The analytic threshold is exactly four here. A zero barrier permits paths of arbitrarily small excess. An unperturbed pure pulse still solves the equations. The proof gives no guarantee of autonomous switching, no rate and no universal speed limit.

## What changes if geometry must be preserved?

[Theorem 14](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-14/) assumes a rigidly translated field with kinetic cost proportional to the squared time derivative. The price is then proportional to the squared spatial derivative. Fitting more orthogonal shapes into a fixed interval requires higher frequencies. Requiring every superposition to remain affordable costs more than carrying each named shape. Extra components can absorb that difference. This is an application of [Ky Fan's variational principle](https://pmc.ncbi.nlm.nih.gov/articles/PMC1063101/).

[Theorem 15](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-15/) returns to the graph. A relativistic dispersion law turns a hidden mode's frequency into inertia. In this case a minimum length involving sums of primes determines a minimum inertia for a prescribed degeneracy and deletion budget. The parallel graph, dispersion law and one-excitation normalization are essential. The primes do not predict elementary particle masses.

## Physical precedents and the next experiment

* [Rainville and colleagues](https://pubmed.ncbi.nlm.nih.gov/16371997/) compare mass differences with nuclear transition energy. A closed system can change mass by changing internal energy. Equal-energy messages need not differ in mass.
* [Klaers and colleagues](https://arxiv.org/abs/1007.4088) demonstrate a photon gas with an effective transverse mass in a microcavity. Mirrors supply the confinement.
* [Törmä, Liang and Peotta](https://arxiv.org/abs/1810.09870) relate pair mobility to quantum geometry in flat bands.
* [Dos Santos and colleagues](https://arxiv.org/abs/2410.12610) study moving vortices in three coupled cores. [Helm and colleagues](https://arxiv.org/abs/1401.7202) calculate the energy needed to split a bright soliton. Priority is open for the specific constrained route and threshold.

A laboratory analogue would first require independent calibration of all three dispersion curves and mixed nonlinearities. Measure the pulse energy at opposite momenta and compare curvature with the separately measured energy landscape at fixed populations. Failure to switch under a particular drive cannot by itself falsify a path theorem.

## What if the pulse has to stay together?

**Supplementary proposition for review.** In the equal-mass model of Theorem 12 take a strictly positive mixed penalty, for example the manuscript interaction with κ > 0. Fix a finite radius R. Require the variance of the total intensity divided by total charge to be at most R² at every stage, measured about its instantaneous center. If paths exist, their barrier is strictly greater than mg²N³/32.

**Argument.** Otherwise choose a sequence of paths approaching that price. On each choose a point with half of the total charge in the initial winding, translate its center to zero and undo the common boost. This preserves the variance and subtracts the same kinetic energy on every path. The fixed charge and bounded energies bound the first derivatives in square norm by the one-dimensional estimate preceding Theorem 11. The charge outside distance A is at most NR²/A². Local compactness on each bounded interval followed by this tail estimate gives a subsequence converging strongly in square norm on the full line. Uniform bounds on the amplitudes then give strong fourth-power norm convergence. All channel charges, quartic integrals and offsets converge. The derivative energy is weakly lower semicontinuous.

The limit would attain the unrestricted half-charge lower bound. Equality requires zero auxiliary charge since its offset is positive. Both remaining channels must attain their scalar square bounds, hence each has a translated sech profile of positive charge. Such profiles are nonzero at every finite position, so the integral of their squared product is strictly positive. This contradicts the required zero mixed penalty. The argument proves a strict gap for each finite R without calculating its size.

**Next question.** How fast does this extra price vanish as the allowed radius grows? Can it protect a record even when the unrestricted momentum threshold has been passed? This supplementary argument is a written proof for the equal-mass case only.


**Follow-up.** Paper XXXIX proves a finite-radius reserve beyond the free threshold at a critical matching of parameters. See [[The geometry of persistence and the cost of motion]].

## Draft 4 · [[The inertia of information]]

[Theorem 16](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-16/) gives the sharp spread and inertia price for a reader that must achieve a specified probability of success on each message.
