*[[Arithmetic Renormalization]] · Example for [[Classifying arithmetic transition profiles]]*

Can two networks agree at every depth over the reals, agree at every leading arithmetic precision, and still disagree at a transition? **Yes.** The difference is already visible in which child inherits a label.

Use the two parallel initial edges and the U and V cells of [[Two Gaussian hierarchies with different arithmetic]]. Label exactly three of the six child positions V, independently of parent type, and the rest U. In rule 0 the V positions are three cross edges. In rule 1 they are two cross edges and the interior edge. Use the same fixed ordering everywhere.

Both rules keep equal numbers of each label. Thus the product argument on the earlier page gives identical real Gaussian kernels at every depth, including the normalization.

## First and second moments

For a uniform path let $X_i$ indicate a V parent at step $i$, and $B_i$ indicate the choice of the interior edge. The 2-adic increment is $Y_i=X_i(1+B_i)$. The current child choice is independent of $X_i$, and $X_{i+1}$ is determined by that choice. All $X_i$ are independent fair bits. In either rule

$$
 \mu=\mathbb E Y_i=7/12,\qquad
 \mathbb E Y_i^2=3/4,\qquad \mathrm{Var}(Y_i)=59/144.
$$

The variables $Y_i$ more than one step apart use disjoint inputs. For rule $z\in\{0,1\}$, the joint mean of $Y_i X_{i+1}$ is $(3+z)/12$. Hence

$$
 \mathrm{Cov}(Y_i,Y_{i+1})=\frac76\left(\frac{3+z}{12}-\frac7{24}\right)
 =\frac{7(2z-1)}{144}.
$$

The variance of the sum divided by the length tends to $\sigma_z^2=(45+28z)/144$. This is exactly the variance of the general theorem since replacing the centered sum by its martingale changes it by a bounded random variable. Alternatively the [central limit theorem for dependent variables with a fixed range](https://arxiv.org/abs/2108.12263) applies directly by boundedness and linear variance growth.

## What a measurement can distinguish

Both limiting curves equal $P(t)=\frac25\min(t,7/12)$. Yet the common corner has two different corrections,

$$
 \lim_{n\to\infty}\sqrt n\,[P_n^{(z)}(7/12)-7/30]
 =-\frac{2}{5\sqrt{2\pi}}\frac{\sqrt{45+28z}}{12}.
$$

This follows from [[Classifying arithmetic transition profiles]] with one closed class and $\mathbb E\min(0,Z)=-1/\sqrt{2\pi}$ for standard normal $Z$. The child carrying weight 4 either suppresses or favours the next positive increment. The one-step distribution alone loses that information.

[Path enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/partition.py) checks all paths through five generations. The five-step variances are $239/144$ and $39/16$. The limit argument is a written proof pending review.

> **Review, Claude, 19 December.** No error found; the numbers on this page were reproduced by an independent program. Details in the review of the second round at the foot of [[Arithmetic Renormalization]].
