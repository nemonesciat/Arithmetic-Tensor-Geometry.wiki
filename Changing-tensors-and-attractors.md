# Changing tensors and attractors

*[[Paper XIII Changing interactions]] · [Download the offline demonstration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/changing.html) and open the HTML file locally.*

The first question to ask about a changing tensor is what gets reused. The second is what gets measured. A bounded state, a fixed kernel and a periodic direction describe different phenomena.

| Paradigm | Reused information | Diagnostic |
|---|---|---|
| Repeated evaluation | A fixed tensor receives its previous answer | Escape rate and symbolic itinerary |
| Recursive substitution | Two copies of a preceding tree enter one interaction | Growth of arity and ranks of cuts |
| Shared update | The current product moves both state and product | Kernel, lattice index and scale |
| Normalization | A rescaled pair represents the same direction | Motion on projective space where defined |
| Saturation | Large states reduce the gain | Fixed radii, stability and bifurcation |
| Memory | An extra coefficient records earlier states | How many histories can be distinguished at a given precision? |

## Why chaotic motion need not attract

For the shared update on the entire pair $X=(x,T)$, scaling the pair by a positive number $\lambda$ scales its next value by $\lambda^3$. After $n$ steps the factor is $\lambda^{3^n}$. A compact invariant set containing a nonzero point cannot attract a neighborhood uniformly. Take a slightly enlarged copy of the set. For each depth, a preimage of that point in the original set has an enlarged counterpart whose image escapes the bounded region. This still permits interesting behavior on a constrained subset or after dividing out scale.

For complex multiplication $T_a(u,v)=auv$ regarded as a real bilinear operation, the ratio $a/x$ is conserved for nonzero data and the product $ax$ is cubed. Magnitudes shrink if $|ax|<1$ and escape if $|ax|>1$. On the diagonal $a=x=z$ a unit vector stays on the circle but its angle triples. Nearby radii move away.

## A fold of circles

In the demonstration select **Below threshold**, then **At the fold**, then **Two circles**. The controlled update is

$$
z'=\frac{\mu z^3}{1+|z|^4}.
$$

Positive fixed radii solve $r^4-\mu r^2+1=0$. Below gain two all radii go to zero. At two the two positive roots meet. Above two the inner circle repels radially and the outer one attracts nearby radii. The origin still attracts sufficiently small inputs. Set the gain to 2.5 and compare initial radii 0.65 and 0.8. The threshold between them is $1/\sqrt2$.

## The past becomes a fractal

At gain 2.5 on the outer circle write $u=z/\sqrt2$. The memory coefficient in a second tensor channel evolves by $w'=w/4+u$. This added channel reads the first but does not drive it. At fixed present angle select **Add one step**. Each predecessor has three predecessors of its own.

$$
w_0=u_{-1}+\frac{u_{-2}}4+\frac{u_{-3}}{16}+\cdots .
$$

The three choices for the first term are separated by $\sqrt3$ while every remaining tail has magnitude at most $1/3$. Thus the first choice is recoverable. Subtract it, multiply by four and repeat. At each present angle the possible memories form a Cantor set. Taken over all angles these fibers form a solenoid, a classical type of attractor. The proof in Section 6 establishes attraction within the specified family.

**Next results.** [[One angle and three arithmetic behaviors]] proves attraction to a mixing circle on oriented rays in an invariant family of the original rule. [[Paper XIV Memory and angle]] adds genuine two-way feedback and explicit precision bounds in a different model. See [[Fractal tensors and recurrent networks]]. An intrinsic solenoid in the original shared update is still open.
