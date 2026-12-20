# Fractal tensors and recurrent networks

The phrase “fractal tensor” can refer to three different constructions. A tensor decomposition can generate a self-similar picture. A finite tensor can generate a fractal invariant set when it acts repeatedly. A changing tensor can itself trace a complicated path in coefficient space. A proof about one construction need not apply to the other two.

## What has already been studied?

* [Gelß and Schütte](https://arxiv.org/abs/1812.00814) construct self-similar patterns using Kronecker products and tensor decompositions.
* [Mayer and Obst](https://arxiv.org/abs/2205.09348) study fractal representations of input histories in echo-state networks. A hidden state can organize histories by how recently their inputs differ.
* [Irie, Schlag, Csordás and Schmidhuber](https://arxiv.org/abs/2202.05780) study self-referential weight matrices that modify themselves at runtime. This is especially close to the changing-interaction viewpoint.
* [Kruglov, Kuznetsov and Pikovsky](https://arxiv.org/abs/1401.0454) study an expanding phase mechanism for a solenoid in a distributed system. Solenoid topology is classical.
* For the arithmetic side, [Sanna](https://www.mathstat.dal.ca/FQ/Papers1/54-2/Sanna02242016.pdf) treats valuations of Lucas sequences, and [Cornelissen and Reynolds](https://arxiv.org/abs/1107.2203) derive divisibility sequences from determinants of Jacobians. These are ingredients and parallels to [[One angle and three arithmetic behaviors]].

## Feedback, learning and backpropagation

A recurrent network repeatedly applies a map to a hidden state. In [[Paper XIV Memory and angle]], the state contains the angle and a memory. In [[Paper XIII Changing interactions]], the interaction coefficients themselves also evolve. Either system can be unrolled in time as a computation graph.

A separate question is how to adjust a parameter to minimize an error. Given a map $s_{j+1}=F_a(s_j)$, a fixed initial state and a terminal loss $L(s_n)$, [backpropagation](https://doi.org/10.1038/323533a0) carries sensitivities from the loss back through the computation. In row-vector convention,

$$
\lambda_n=DL(s_n),\qquad \lambda_j=\lambda_{j+1}D_sF_a(s_j).
$$

Each use of the parameter contributes $\lambda_{j+1}\partial_a F_a(s_j)$ to the gradient. The optimizer then decides how to change the parameter. An autonomous system can have feedback and a fractal attractor without a training loss.

Here is a simple distinction one can measure. For the one-way memory example, the derivative of the angle after $n$ steps with respect to its original angle is $3^n$ in local coordinates. The derivative of memory with respect to its original value at fixed original angle is $4^{-n}$. The same computation amplifies one perturbation and erases another. With two-way feedback the Jacobians mix these directions. The separate factors no longer describe the full derivative.

**Partial answer.** [[Memory precision and gradient stability]] gives matching precision and derivative exponents in a separated binary model, and quantitative cone estimates in the smooth two-way model.

**Research question.** Does the geometry of a memory fiber control the precision needed to decode the past and the conditioning of gradients used to train the system? Decoding and differentiation are different tasks, and a common bound would need a proof.
