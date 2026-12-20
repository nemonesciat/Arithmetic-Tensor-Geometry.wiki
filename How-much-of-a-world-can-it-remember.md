[[Home]] · [[Paper XXIX Can an observer learn the dimension of its world]] · [[Review queue]]

**Follow-up proposition for review.** This is separate from the five numbered statements in Paper XXIX.

## Can one quadratic orbit force the full reversible price?

Fix $N\ge 1$. An observer sees one bit per step, with an unknown starting phase and the same initial register for every phase. It must say whether all reports so far were one, at every stopping time from one through $N$. This is the clean single-feature case of [Paper XXIX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/paper-xxix-dimension.pdf). The observer receives no phase, origin, previous-output tape or access to the hidden state.

Take $2N$ coordinates with cyclic indices. Define the integral homogeneous quadratic map

$$
Q_i(x)=x_{i-1}^2.
$$

Starting on a standard basis vector, the orbit visits all basis vectors in order. Read the sum of the first $N$ coordinates. The periodic record consists of $N$ ones followed by $N$ zeros. The map is reversible on this orbit. The polynomial map on all integer vectors need not be invertible.

**Claim.** The exact size of a reversible observer register is $N+1$ states. An unrestricted register needs only two.

**Proof.** Every descending binary word of length $N$ appears as a window, including the two constant words. On such words the intersection of a prefix is its last bit. If two words led to equal final states, the last bits would agree. Cancel the common last update by reversibility. Since correctness is required at each earlier stop too, repeat the argument to recover the entire word. The $N+1$ descending words must therefore give different final states. Counting zeros modulo $N+1$ attains the bound. Without reversibility a flag recording whether a zero has occurred suffices, and the two possible first readings require two states.

Among cyclic schedules containing every descending window of length $N$, this period is shortest. The constant windows require at least $N$ ones and $N$ zeros per period unless the orbit is constant, which cannot supply both.

## Where the complexity resides

The observer sees a single orbit. The resource that drives the lower bound is uncertainty about the starting phase. If the phase and time were supplied without charge, the correct answer would follow from the known schedule. Also, the world in this construction grows with $N$. It stores the schedule in its dimension and the chosen reading.

This example establishes a memory lower bound for learning a feature from a restricted source. It does not show that a universally fixed tensor discovers its own dimension. For this descending-window strategy no fixed periodic orbit can work at every horizon, since a nonconstant periodic word has bounded constant runs.

## One fixed tensor works at every horizon

There is a stronger construction if the integer state is allowed to grow. Use the homogeneous quadratic map on four coordinates

$$
Q(t,n,x,y)=(t^2,t(n+t),nx-ty,ny+tx)
$$

with the single seed $(1,1,1,0)$. Read one precisely when $x>0$. Allow the observer to start at any unknown time along this single orbit. Neither the map nor the seed nor the observation depends on the horizon.

**Proof.** The first coordinate stays one and the second runs through the positive integers. Writing $z_n=x_n+i y_n$ gives

$$
z_{n+1}=(n+i)z_n.
$$

The nonzero complex coordinate has an unwrapped angle increasing by $\arctan(1/n)$ at step $n$. These increments tend to zero but have divergent sum, since $1/(2n)\le\arctan(1/n)\le1/n$. Hence the orbit crosses from the positive to the negative real-part half-plane infinitely often. For any fixed $N$, choose a late crossing at which every step in the preceding and following $N$ positions is less than $\pi/(2N+2)$. The last $N$ readings before the first nonpositive real part are ones, and the next $N$ readings are zeros. An exact boundary hit counts as zero. Thus every descending word of length $N$ occurs, for every $N$.

**Finite check.** Iterating with exact integer arithmetic for the first 6,000 readings, starting at the seed, gives 3 ones, 79 zeros, 1,823 ones and the first 4,095 zeros of the next run. The angle argument proves the unbounded statement.

The preceding cancellation proof now applies at every horizon to one fixed integral quadratic tensor. No finite reversible register can solve this clean task at all stopping times. Two unrestricted states suffice. The source trajectory has unbounded integer magnitudes; the construction is not a finite-state universe. The task concerns a feature of an observed window, not a proof that this tensor estimates its own dimension.

**Next question.** Can this separation survive if the observer has access to a bounded part of the source as auxiliary memory? How does it change when phase information is available only at a price?
