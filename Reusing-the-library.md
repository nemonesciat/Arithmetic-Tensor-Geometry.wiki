# Reusing the library

[Search by question, result or Lean name](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/) · [Unified JSON](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/data/library.json) · [Manifest and checksum](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/data/manifest.json)

51 papers · 339 results · 1,558 Lean declarations. The original question benchmark and the applied supplement remain available as separate snapshots.

## Start with a question

For adaptive divisibility tests, follow [Paper VI, Theorem 4](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/vi/#vi-theorem-4) to [the integer theorem](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ProbeInteger/#ATG.ProbeGame.integer_adaptive). Read the hypotheses before applying it. A module name identifies related work. A named step can be a partial proof. An unmapped entry is a manuscript claim with no indexed formal link.

## Combine two proofs

How does the total response change if each mode has its own origin? In [Paper XLIX](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlix/), frame removes a constant shift from each response. Then modal_sum evaluates the sum under an edge normalization. [Build and check the example](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/reuse/).

~~~lean
import ATG.Response

open ATG.Response

-- Shifting each mode by its own constant preserves the weighted sum.
example {E V J : Type} [Fintype E] [Fintype J]
    (w : E → ℝ) (a b : E → V) (u : J → V → ℝ) (c : J → ℝ)
    (h : ∀ i, ∑ j, (u j (a i) - u j (b i)) ^ 2 = 2) :
    ∑ j, response w a b (fun x => u j x + c j) = 2 * ∑ i, w i := by
  simp_rw [frame]
  exact modal_sum w a b u h
~~~

## For agents

Use [query.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/tools/discovery/query.py) in a checkout of main or pass --file library.json after downloading the catalogue.

~~~text
python tools/discovery/query.py search adaptive divisibility
python tools/discovery/query.py show vi-theorem-4
python tools/discovery/query.py show ATG.Response.modal_sum
python tools/discovery/query.py deps ATG.Response.modal_sum
python tools/discovery/query.py lean ATG.Response.modal_sum
~~~

The JSON maps papers to results and results to declarations. Each declaration gives a pinned source, readable type, axiom list, import and check commands, direct references in its type and term, and reverse links in used_by. The graph covers indexed names only. Use Lean to verify an application. The paper links describe the intended mathematics and are curated separately from this graph.

## All 51 papers

| Paper and results | Entries | Related Lean modules |
| --- | ---: | --- |
| [I · Transcendental coefficient growth in ternary quadratic iteration](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/i/) | 6 | [TernaryMerge](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/TernaryMerge/), [TernaryOrbit](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/TernaryOrbit/), [TernaryValuation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/TernaryValuation/), [TernarySeparation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/TernarySeparation/) |
| [II · Critical geometry and finite tests for arithmetic growth](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/ii/) | 12 | [MovingPrice](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MovingPrice/), [SingularCubic](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/SingularCubic/) |
| [III · Moving prices in arithmetic tensor powers](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/iii/) | 7 | [MovingPrice](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MovingPrice/) |
| [IV · Transcendental arithmetic growth in integer spin systems](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/iv/) | 16 | [TernaryGrowth](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/TernaryGrowth/), [Pooling](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Pooling/) |
| [V · Pure tensor probes and the cost of a reference](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/v/) | 2 | [MemoryPapers](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MemoryPapers/), [Memory](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Memory/) |
| [VI · Sharp dyadic probes for binary biquadratic forms](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/vi/) | 11 | [MemoryPapers](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MemoryPapers/), [Adaptive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Adaptive/), [ProbeInteger](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ProbeInteger/), [Learning](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Learning/), [Memory](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Memory/), [ProbeGame](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ProbeGame/), [ReviewBounds](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ReviewBounds/) |
| [VII · Singular quartics and the cost of learning](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/vii/) | 3 | [Singular](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Singular/) |
| [VIII · Realizing multilinear operations by projection and transcendental growth by deletion](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/viii/) | 4 | [Realization](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Realization/), [Deletion](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Deletion/) |
| [IX · How many inputs reveal a group law?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/ix/) | 4 | [WordProfiles](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/WordProfiles/) |
| [X · Open and exceptional regions of arithmetic growth](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/x/) | 18 | [Instability](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Instability/), [OutputGrowth](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/OutputGrowth/), [OpenGrowth](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/OpenGrowth/), [Origins](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Origins/) |
| [XI · One tensor orbit, four arithmetic growth laws](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xi/) | 5 | [Feedback](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Feedback/), [FeedbackSpectrum](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/FeedbackSpectrum/) |
| [XII · Comparing tensor powers under embeddings that preserve iteration](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xii/) | 5 | [FeedbackSpectrum](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/FeedbackSpectrum/) |
| [XIII · Transcendental lattice growth with a fixed kernel in a changing tensor](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xiii/) | 5 | [ChangingTensor](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ChangingTensor/), [MemoryLearning](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MemoryLearning/) |
| [XIV · A solenoid with two-way feedback from an integral homogeneous map](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xiv/) | 3 | [ChangingTensor](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ChangingTensor/), [MemoryLearning](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MemoryLearning/) |
| [XV · Memory and learning in fractal tensor dynamics](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xv/) | 1 | [MemoryLearning](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MemoryLearning/) |
| [XVI · When removable couplings leave arithmetic memory](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xvi/) | 8 | [Coupling](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Coupling/) |
| [XVII · The Geometry of Arithmetic Memory and the Emergence of Invariants](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xvii/) | 7 | [Emergence](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Emergence/) |
| [XVIII · The cost of an arithmetic invariant](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xviii/) | 10 | [MemoryResources](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MemoryResources/) |
| [XIX · What does a change of basis cost?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xix/) | 5 | [FrameCost](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/FrameCost/) |
| [XX · The geometry of observation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xx/) | 8 | [RotationViews](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/RotationViews/) |
| [XXI · Which invariants can we compute?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxi/) | 9 | [Accessible](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Accessible/), [ReversibleGate](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ReversibleGate/), [OrbitGeometry](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/OrbitGeometry/) |
| [XXII · The geometry beyond an orbit](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxii/) | 8 | [Transverse](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Transverse/), [InternalRecord](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/InternalRecord/) |
| [XXIII · Can internal observers tell two worlds apart?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxiii/) | 11 | [LocalWorlds](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/LocalWorlds/), [JointSelection](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/JointSelection/), [DiagramCost](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/DiagramCost/) |
| [XXIV · The cost of making a diagram commute](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxiv/) | 12 | [DiagramCost](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/DiagramCost/), [Protocols](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Protocols/), [Consistency](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Consistency/), [ReviewBounds](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ReviewBounds/) |
| [XXV · Can consistency costs recover multiplication?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxv/) | 4 | [Reconstruction](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Reconstruction/) |
| [XXVI · Can a system discover its own consistency cost?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxvi/) | 6 | [InternalCost](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/InternalCost/) |
| [XXVII · What geometry must every observer simulate?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxvii/) | 4 | [ObservationCore](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ObservationCore/) |
| [XXVIII · Can an observer recover the geometry of its world?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxviii/) | 4 | [ObservationDistance](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ObservationDistance/) |
| [XXIX · Inferring coordinate count from finite prime-power maps](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxix/) | 5 | [InternalDimension](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/InternalDimension/) |
| [XXX · Dimension from within](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxx/) | 5 | [DimensionExchange](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/DimensionExchange/) |
| [XXXI · Can exchange laws determine geometry and arithmetic?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxi/) | 6 | [ExchangeReconstruction](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ExchangeReconstruction/) |
| [XXXII · Can an observer construct arithmetic from exchange laws?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxii/) | 5 | [ConstructedArithmetic](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ConstructedArithmetic/) |
| [XXXIII · Arithmetic spectra and the geometry of learning order](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxiii/) | 2 | [Schedule](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Schedule/) |
| [XXXIV · Arithmetic resolution and the geometry of predictability](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxiv/) | 2 | [Orientation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Orientation/), [Residual](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Residual/) |
| [XXXV · The arithmetic dynamics of representation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxv/) | 21 | [RoundedDynamics](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/RoundedDynamics/), [Entire](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Entire/), [RankOneOrder](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/RankOneOrder/), [FrameBudget](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/FrameBudget/), [WireFrame](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/WireFrame/), [MeshRadix](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MeshRadix/) |
| [XXXVI · Radix, orthogonal frames and the loss of arithmetic memory](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxvi/) | 7 | [MeshRadix](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MeshRadix/), [Exchange](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Exchange/), [Protocols](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Protocols/), [ReviewBounds](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ReviewBounds/) |
| [XXXVII · What must two predictors agree on? Minimal states and the cost of updating them](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxvii/) | 4 | [Predictive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Predictive/), [Protocols](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Protocols/), [ReviewBounds](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ReviewBounds/) |
| [XXXVIII · Hidden modes on metric graphs and readout bounds for rigid profiles](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxviii/) | 16 | [Transport](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Transport/) |
| [XXXIX · Traveling transitions and metric recovery in a nonlinear field model](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxix/) | 9 | [Inertia](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Inertia/) |
| [XL · Coding costs for oscillator registers with fixed or writable supports](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xl/) | 7 | [SupportCost](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/SupportCost/) |
| [XLI · Radius optimization for cyclic phase codes under prescribed tension](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xli/) | 5 | [CarrierScale](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/CarrierScale/) |
| [XLII · Can persistence select a geometry?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlii/) | 6 | [PersistentGeometry](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/PersistentGeometry/), [Persistence](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Persistence/) |
| [XLIII · Calibrating edge precisions from alternate paths](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xliii/) | 6 | [ObserverCalibration](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/ObserverCalibration/) |
| [XLIV · How much boundary can one bit hide?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xliv/) | 4 | [WindowCost](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/WindowCost/) |
| [XLV · The cost of witnessing a hidden pattern](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlv/) | 3 | [WitnessGame](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/WitnessGame/) |
| [XLVI · One reading or two?](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlvi/) | 6 | [PascalWitness](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/PascalWitness/) |
| [XLVII · A moving observer and the cost of missing data](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlvii/) | 6 | [MovingProbe](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/MovingProbe/) |
| [XLVIII · One symmetric tensor on every tree](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlviii/) | 4 | [Wiring](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Wiring/) |
| [XLIX · Hearing the wiring of a response tensor](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlix/) | 2 | [Response](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Response/) |
| [L · Paradoxical wiring and information conservation](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/l/) | 6 | [Paradox](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/Paradox/) |
| [LI · The information economy of learning](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/li/) | 4 | [FeedbackPrice](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/FeedbackPrice/) |
