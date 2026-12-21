# What a signed loop can reveal

[[Paper XLII Can persistence select a geometry]] · [Exact check](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/10-geometry)

## A question from lattice physics

In [Hamiltonian Formulation of Chiral Lattice Gauge Theories](https://cdn.openai.com/pdf/e30847dd-30ae-4b10-94c2-d0797c97be47/hamiltonian-formulation-of-chiral-lattice-gauge-theories.pdf), Nathaniel Craig describes a pairing field that gaps unwanted mirror fermions while preserving gauge symmetry. The opening and conclusions distinguish a proof-of-principle construction from another intended to make simulation practical. Pages 6–7 discuss which charges a detector actually sees and credit extensive GPT-Ada assistance. These distinctions prompted the following observation exercise. It does not model chiral fermions or prove a claim about their mass.

## Change one rule

Paper XLII measures differences. In a separate noiseless problem let an edge store xᵢ − sᵢⱼ xⱼ over a field, with a known sign +1 or −1. Ask for all site values, including the offset. A difference between two possible answers must satisfy hᵢ = sᵢⱼ hⱼ. Along any path the signs multiply. Going around a loop with negative product forces hᵢ = −hᵢ.

When two is invertible this forces zero throughout that component. If every loop has positive product, propagate any nonzero starting value along paths to get a consistent ambiguity. Thus each component needs a negative loop. In characteristic two every sign reads as +1 and a constant ambiguity always remains.

This is standard signed incidence theory. See [Zaslavsky on signed graph matrices](https://people.math.binghamton.edu/zaslav/Tpapers/mtso.pdf) and [Kenyon on vector bundle Laplacians](https://arxiv.org/abs/1001.4028). A change of sign convention at a site changes incident signs but preserves every loop product. The observation is about transport around a closed path, independent of the local sign convention.

## After one loss

For a simple graph on n sites over a field of characteristic other than two, at least n+1 records are necessary for full recovery after any one erasure. Otherwise fewer than n scalar equations remain.

For n at least five the bound is attained. Take two cycles sharing one site with lengths three and n−2. Choose one negative edge on each. Losing one edge keeps the network connected and leaves one negative loop. Relative storage needed a cycle at budget n. Requiring absolute answers with signed comparisons costs one additional record for this family.

Four sites are exceptional. Five edges form three internally disjoint paths between the two degree-three sites. Erasing one edge on each path in separate trials forces each of the three possible cycles to have negative product. Multiplying their products gives +1 since each edge occurs twice, a contradiction. Six edges suffice with all negative signs because a triangle survives every loss.

[The enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/10-geometry/signs.json) finds eight labelled signed designs at six links on four sites and 240 at six links on five sites over the field of three elements. Over the field of two elements none works. These are elementary consequences and checks, with no priority claim. The underlying network can remain identical while changing arithmetic destroys a distinction.
