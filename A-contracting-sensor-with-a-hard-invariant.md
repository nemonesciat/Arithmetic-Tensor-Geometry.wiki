# A contracting sensor with a hard invariant

[[Paper XXI Accessible invariants]] · Theorems 4 and 6

An odd-prime simulation eventually settles its answer to a bit $A$. For fixed parameters put $g=u\cdot v+bA$. The final sensor rule on $p\mathbb Z_p$ is

$$
y'=y^2+p^r g .
$$

It contracts differences between two starts for the same forcing. It therefore converges to a unique limit $Y(g)$. Subtract the equations for two limits. Since $1-Y(g)-Y(g')$ is a unit,

$$
v_p(Y(g)-Y(g'))=r+v_p(g-g').
$$

Initial differences in the sensor disappear. Differences in the persistent input survive with exactly $r$ digits of delay. At precision $r$ we cannot detect the forcing. At $r+1$ the answer can depend on an arbitrary polynomial-space computation.

## A family of limit sets

Set $u=v=0$ and allow $b$ to have digits zero or one. If $A=0$ every limit is zero. If $A=1$ the number of residues at precision $k$ is $2^{\max(0,k-r)}$, giving box dimension $\log 2/\log p$. Thus an accepting computation selects a scaled copy of the entire input family.

This construction supplies the digit set through the seeds. It neither generates those digits from one seed nor proves a chaotic attractor. Can a fixed interaction do that under a natural finite preparation rule?

[[Can one measurement be discarded]] · [[Catalogue of tensor dynamics]]
