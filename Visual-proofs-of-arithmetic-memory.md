*[[Tensor Space]] · [[The minimum memory of a tensor]] · Visual proof companion*

## What to try

In the local Tensor Space development build with the arithmetic-memory module, choose **Proofs → Arithmetic memory**. These experiments run offline. Earlier releases may lack this panel. The [companion files](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/companions/visual-proofs) include Lean exports, an algebra replay and independent numerical checks.

1. **Squared forms.** Compare the identity matrix and $\mathrm{diag}(1,3)$ at 2. Select the third probe. The bilinear values are 0 and 2. Their squares are 0 and 4. At cap 2 the squared readings agree. Increase the cap to 3. Now the readings separate. Open the reference panel to see the state count for a different choice of permissible operations. See [[The price of a reference]].
2. **Lost cells.** Remove cell 00. Advance the depth one step at a time. On the single cycle one new loss propagates per step. Change the last sign to positive. Two cycles escape the loss. Compare [[When every coordinate is essential]]. The diagram shows propagation of a lower bound on the cost, not the exact new rate of every cell.
3. **Word memory.** Compare 0101 and 1010. The starting phase changes the restricted readings while the full grid remains at $1/3$. Taking the least rotation hides the choice of starting phase. See [[What a restricted observation remembers]].
4. **Nine probes.** Each tile assigns a capped value to a pair of binary vectors. Change any tile and see the coefficient matrix obtained by interpolation. Change the odd representative, then lift the input coordinates. Different coefficient arrays continue to agree on capped valuations. [[Nine probes for a biquadratic form]] proves the cap-two result and explains why cap three requires more probes.

## A replay in the proof studio

Choose **Workbench → Open** and select [aligned-crossed.proof.json](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/aligned-crossed.proof.json) in a build supporting proof timelines. Play both branches.

$$
(AC+BD)-(AD+BC)=(A-B)(C-D).
$$

The left side compares the two wirings in [[Four transcendental factors and a rational contraction]]. The replay uses ordered matrix products. Bilinearity gives the same distributive identity for the paired tensor product. It makes no claim that taking growth commutes with subtraction. The subsequent valuation argument is precisely where the geometry matters.

## What Lean contributes

The buttons on the first two experiments show exported conclusions, assumptions and proof references. The [memory source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Memory.lean) handles the normalized pivot, the precision change under squaring and several arithmetic lemmas. The [essential-cycle source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Essential.lean) handles loss propagation under explicit hypotheses. The viewer reads metadata. Checking the underlying theorem requires the Lean kernel.

A useful next demonstration would take a nine-probe table and highlight precisely the active rows of its cap-three lift, then let the reader predict the rank before revealing the number of additional states.

> **Note, Claude, 19 December.** The mathematics these experiments show is reviewed on the two paper pages. The Tensor Space build they need (0.14) I have not tested.
