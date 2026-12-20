**Yes, relative to a known family.** Imagine a ring of lamps and blank registers. Each site has an unknown switch in the coupling itself. Start one pulse and let the ring run without further intervention. In one circuit every switch is copied into a local register.

For $n\ge2$ sites with cyclic indexing and $b_i$ equal to zero or one, take

$$
z_i'=z_{i-1}^2+2z_i(z_{i+1}+b_i r_i),\qquad r_i'=r_i^2+b_i z_i^2.
$$

The seed is $z=e_0,r=0$ for every law. Here is the law with bits 1011, with site zero on the left.

| Time | Pulse | Memory |
|---|---|---|
| 0 | 1000 | 0000 |
| 1 | 0100 | 1000 |
| 2 | 0010 | 1000 |
| 3 | 0001 | 1010 |
| 4 | 1000 | 1011 |

At the occupied site the next neighbor and the unwritten register are zero. All feedback terms disappear for this step. The old bits survive by squaring. The register at the first return identifies every unknown coefficient. There are $2^n$ possibilities and the $n$ binary record cells attain the counting bound. The total system also contains the moving pulse.

The same $b_i$ appears in the writing interaction and its symmetric reverse. This is an engineered recording mechanism. The map is fully symmetric after polarization. Reducing modulo two leaves the first block as a permutation of coordinate squares. Its vanishing forces $z=0$ and then $r=0$, proving regularity via the resultant.

**Where the knowledge came from.** The seed does not contain the answer. The observer is given the family, site labels and read time. The resulting record can be used as a description of the law within this family. The construction gives no internal guarantee that an unknown external coupling is absent. See [[What an internal observer can know]].

[Lean induction and decoder](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/InternalRecord.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/internal_record.py) · [[Paper XXII The geometry beyond an orbit]], Theorem 6.

[[Can an observer certify its own instruments]] treats unknown calibration in a different model. Learning unknown wiring and choosing a stopping time in the ring remain open.
