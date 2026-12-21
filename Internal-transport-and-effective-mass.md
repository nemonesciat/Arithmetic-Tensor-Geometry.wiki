# Internal transport and effective mass

[[Paper XXXVIII The least length of a hidden mode]] · [Design a network and remove paths](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-3/) · [[Arithmetic links and spatial cuts]] · [[Minimum predictive geometry]]

**Can a persistent object consist of internal motion?** There are three separate tests. Does the assembled system have a rest frame? Does the energy remain localized? Which dynamical or geometric rule selects the allowed energies? Passing any one leaves the others open.

## Six investigations

### 1. Mass from geometry

For a null electromagnetic field with local energy current cu times a unit vector n, average the directions with weights proportional to energy density u. The squared ratio (Mc²/E)² is 1 − |mean n|². Opposing flows give positive system mass even without confinement. A linked field such as the [Maxwell Hopfion](https://arxiv.org/abs/1502.01382) illustrates this distinction. Its total momentum has magnitude E/(2c).

### 2. Memory in a standing wave

Take two junctions joined by several paths. Attach an open lead to each junction. A standing wave with zero amplitude on both leads is invisible there. At a chosen wavenumber k only paths containing whole numbers of half waves can contribute. Their sine amplitudes must sum to zero separately on even and odd counts. For instance, paths of lengths 1, 2, 3, 4 and 5 half waves admit the amplitude vector (a, b, c, −b, −a−c). Three free values survive. The pattern requires a known phase to read. It has no automatic protection against material losses or timing errors.

### 3. Confinement

The free Maxwell stress tensor in flat space has zero trace. Conservation makes the second moment of energy about the center grow quadratically for positive invariant mass, provided it is finite and the boundary terms vanish. A closed field line alone cannot maintain a bounded pulse. The graph instead supplies junctions at which slopes cancel. Change length 5 to 5.01 and only two modes remain at the target. Make every pair of lengths incommensurate and there are no exactly dark modes.

### 4. Internal access and external exchange

At fixed frequency the number of hidden amplitudes plus the rank of the boundary residual matrix equals the number of resonant paths. A reader with access to interior antinodes needs exactly one coherent real measurement per hidden dimension. The terminals alone cannot distinguish any of these amplitudes. Boundary rank measures independent residual constraints, not communication speed. An experiment on readout cost should fix noise, energy and elapsed time, couple a probe temporarily and measure both decoding error and escaped energy.

### 5. Particle-like behavior

A scalar wave on ordinary spacetime times this internal graph has separated modes with effective mass ℏk/c. Such modes can propagate freely in the external directions. In a second model add positive support tension τ and keep J quanta in one mode. Under uniform scaling alone, support energy grows with length while mode energy falls inversely. Their sum has a minimum. This leaves the dynamics of the support and the stability of individual path lengths unresolved.

### 6. Quantization and arithmetic

Measure lengths in half waves at the target. An earlier mode exists on a pair of target-resonant paths if their counts share a divisor greater than two, or if both can be halved to integers of the same parity. An odd prime therefore cannot occur in two counts. At most two counts may be even, with different residues modulo four.

For at least d hidden modes after up to f cuts, set h = d + f. Cuts count lost dimensions after the remaining system is prepared again. They do not preserve the old message. With distinct lengths, the minimum sum C of half-wave counts is 1 plus the first h odd primes for h = 1 or 2. For h ≥ 3 use 7 plus the first h−1 odd primes.

| Initial dimensions h | Counts attaining the minimum | C |
|---|---|---|
| 1 | 1, 3 | 4 |
| 2 | 1, 3, 5 | 9 |
| 3 | 1, 2, 3, 4, 5 | 15 |
| 4 | 1, 2, 3, 4, 5, 7 | 22 |
| 5 | 1, 2, 3, 4, 5, 7, 11 | 33 |
| 6 | 1, 2, 3, 4, 5, 7, 11, 13 | 46 |

At fixed total finite length L, the minimum first dark mass is πℏC/(cL). If identical paths are allowed the price drops to h+1. These primes come from a design constraint. They do not predict the masses of elementary particles.

## Historical and mathematical precedents

- [Wheeler’s geons](https://doi.org/10.1103/PhysRev.97.511) investigate fields bound by gravity. [Battye, Cotterill and Pearson](https://arxiv.org/abs/2112.08066) study stability of current-supported string loops. [Dürr and collaborators](https://arxiv.org/abs/0906.3599) compute light hadron masses in lattice QCD. Their binding mechanisms differ.
- Williamson and van der Mark, *Is the electron a photon with toroidal topology?* (1997), section 7, leave the dynamical confinement mechanism open. No electron identification is assumed here.
- [Kühn and Rohleder](https://arxiv.org/abs/1602.03394) give the general vertex-invisible multiplicity theorem. [Nortier](https://arxiv.org/abs/2001.07102) treats graph extra dimensions. [Gnutzmann, Schanz and Smilansky](https://arxiv.org/abs/1212.4682) study topological scattering resonances. Finite lifetimes must be distinguished from exact cancellation.

## What happens when the support responds?

**Try to build a trap without choosing its location.** Place an amplitude at every site of the infinite chain. Every adjacent pair can excite a spring. The spring displacement in turn controls how readily the amplitude moves between those sites. At fixed total squared amplitude (charge), an energy minimum picks two neighboring sites. The equations are the same everywhere. The choice of pair belongs to the state.

[Theorem 8](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-8/) gives an exact energy accounting. Excited springs, imperfect phase alignment, insufficient weight on edges and charge on nonadjacent pairs all cost energy. On a bipartite graph, enough charge would have to be on nonadjacent sites to move out of the chosen pair. The conserved energy can forbid that crossing. On the infinite chain with unit charge, focusing coefficient 1/4 and background coupling 0.0001, at least 99.68% stays on the original pair for all time when started at the ideal minimum. The bound concerns instantaneous charge, not accumulated flux.

This is a classical lattice model with a supplied adjacency law. The pair does not carry a circulating current. Stability means nearby states stay nearby. It gives no process that cools arbitrary data to the minimum. Compare [bond-modulated hopping](https://arxiv.org/abs/2308.01961), [discrete breathers](https://arxiv.org/abs/patt-sol/9704004) and [regularized clique optimization](https://arxiv.org/abs/1709.02486).

**Read the phase without leaving the spring ringing.** [Theorem 9](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxviii-9/) assumes a reference clock, passive extraction, no baseline transmission and joint bounded noise. Extract total charge L in one pulse and the spring retains L²/8 of excess energy. Take half now and half after half an oscillator period and it retains zero. Both schemes separate the same initial phases equally well. The charge is still gone. This uses [Singer and Seering’s input shaping](https://doi.org/10.1115/1.2894142). The model couples a decoding threshold to the minimum disturbance at every shorter deadline.

**Three controls.** In a fixed two-arm graph the resonant amplitude lifetime grows as inverse squared detuning, consistent with [Lee and Zworski](https://arxiv.org/abs/1602.04866). In a single cycle with a lead at each vertex the optimization needs only an even total half-wave count. On a triangle-free lattice, overlaps between prepared pairs reconstruct the line graph and hence adjacency by [Whitney’s principle](https://doi.org/10.2307/2371086). None of these requires an identification with a physical electron.

**What is intrinsic about mass?** For a wave operator that separates, an internal eigenvalue λ gives an inverse length √λ. The dimensionless number mcL/ℏ compares that scale with a specified total length L. An absolute rest mass additionally requires a propagation law and physical units. An energy gap for a bound pair alone does not supply them.

## Carrying a current

[[Inertia and the cost of preserving a record]] studies an exact moving pulse with two possible windings. A heavier third channel can remove their switching barrier at fixed momentum. This changes models from the pinned pair. Stable circulation in a self-generated loop under generic background hopping remains open.
