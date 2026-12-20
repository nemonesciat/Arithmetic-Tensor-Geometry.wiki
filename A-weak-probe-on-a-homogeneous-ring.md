Set every switch in [[Can a tensor record its own law]] to one. Now every site has exactly the same interaction. The unknown is the initial value $\theta$ of the last register. All other registers start empty. Kick the first site with amplitude $\epsilon$ and read only that site. Take $n\ge3$ and $D=2^n$.

$$
z_0(n)=\epsilon^D,\qquad z_0(n+1)=2\epsilon^{2D}+4\theta^D\epsilon^D.
$$

The first pulse squares at each site. At the last site the waiting register has also been squaring. Their product stays there for a step and its square returns to the first site. The two possible hidden values zero and one agree below degree $D$ at all times. This is an exact delay under a fixed spatial rule. The example concerns an initial condition, with no computational hardness claim.

**What if the instrument is noisy?** Reset independently and add Gaussian noise of standard deviation $\sigma$ to each time $n+1$ reading. Equal priors on zero and one give optimal error $\Phi(-2\sqrt{N}|\epsilon|^D/\sigma)$ after $N$ readings. For a fixed error target below one half the required count scales as $|\epsilon|^{-2D}$ at fixed noise. At a half-strength probe, going from $n=3$ to $4$ multiplies the unrounded requirement by 65,536.

At $\theta=0$ the Fisher information for this reading is zero. Positive alternatives are still distinguishable for nonzero probe. By contrast $\theta$ and $-\theta$ yield exactly the same complete state after the first step. No later experiment on that state alone can recover the initial sign.

See [[Paper XXII The geometry beyond an orbit]], Theorem 7 and [[Information geometry for internal observers]].
