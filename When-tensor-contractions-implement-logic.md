# When tensor contractions implement logic

[[Paper XXI Accessible invariants]] · [[Sources on computational tensor dynamics]]

## Odd prime gates

Use $h'=h^2$ starting at one. Copy by $hx$, take a conjunction by $xy$ and negate by $h^2-hx$. A mixed coefficient one is shared between symmetric slots using the inverse of two. Every coordinate is homogeneous quadratic.

A Boolean circuit for one machine step can be layered with copies. Give every gate a register. Feed outputs back to the configuration bank by a copy step. To avoid independent interleaved computations, initialize each layer with its partial evaluation on the starting configuration. The bank then holds each successor for the full circuit delay before advancing again. Absorbing halts give a stable answer.

The cost is in a growing number of wires and a growing initial configuration. The result alone says nothing about universality of a fixed tensor.

## Dyadic gates

If both inputs carry a scale $s$, doubling their product computes AND at scale $2s^2$. A copy costs $2sx$ and negation costs $2s^2-2sx$. Every mixed term now has even coefficient. The scale consumes precision with depth. See [[Predicting quadratic tensors modulo powers of two]].

## The gravitational comparison

[Doron-Arad and Mossel, Theorem 1](https://arxiv.org/pdf/2612.22767) encode quantified formulas through gravitational encounters. Their prediction problem has rational initial data and permits fixed physical time. Our discrete reduction uses a growing network and a potentially exponential iteration count represented in binary. The common lesson is to identify the information carried between steps, the mechanism implementing a gate and the observable exposing the answer. There is no transfer of the gravitational theorem to our setting by analogy.
