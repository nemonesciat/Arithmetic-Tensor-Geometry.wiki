# Verification status and outside reading

*Last checked: 17 December 2026.*

## What "verified" means here

The manuscripts are preprints. The publishing repository itself describes its contents as being at different stages of verification. This page separates three things that are easy to blur.

| Kind of check | Where to look | What it does and does not show |
|---|---|---|
| Formalization in Lean | The `lean/docs/NNN.md` page for each family in [openai/math](https://github.com/openai/math) | A machine-checked proof of the formal statement. Whether that statement matches the informal theorem is a separate question a reader should check. |
| Independent human or third-party checking | Reported case by case | Confirmation by people other than the authors. |
| Independent re-derivation | Separate papers | The strongest evidence. Example: the upper bound ω ≤ 9/4 of 2 October 2026 was re-derived in arXiv:2610.28627, 2610.30054 and 2611.09716. |

## What has been reported so far

These are reports from the press, not findings of this project.

- *Scientific American*, ["Math war erupts as OpenAI undercuts Anthropic proof claims"](https://www.scientificamerican.com/article/math-war-erupts-as-openai-undercuts-anthropic-proof-claims/): external mathematicians have verified some of the December proofs, including the proof of Schanuel's conjecture; bugs, possibly easy to fix, have been found in certain others. Andrew Sutherland is reported to be hosting the Lean files and running independent verification.
- The same article reports mixed reactions to the theory itself and says it is too early to tell whether others will take it up.
- The November lower bound ω ≥ 9/4 was described in earlier coverage as not yet fully verified. We have not found an update.

We have not found a claim-by-claim tally. When one appears it belongs here.

## What this project has checked itself

- The book's account of the two-error theorem matches the statement in the foundational paper.
- The little Coppersmith–Winograd example in the Volume II research bibliography was recomputed by script for d = 2 to 7, and the threshold d = 25 confirmed.
- Nothing in the application papers has been checked by us beyond reading how they cite the theory.

## Expositions by others

Listed so readers can find them. We have not yet read these and do not vouch for them.

- [Arithmetic Tensor Geometry and the Cost of Sharing Information](https://arxiv.org/html/2612.21913) (arXiv:2612.21913)
- [Reading OpenAI's Proof of the Extended Riemann Hypothesis: An Introduction to Arithmetic Tensor Geometry](https://hexagonmath.org/2612.01637v1)
- [Arithmetic tensor geometry](https://www.peakmath.org/arithmetic-tensor-geometry/) (PeakMath)
- [Taking Arithmetic Tensor Geometry Apart](https://medium.com/@rantnrave31/taking-arithmetic-tensor-geometry-apart-3122f2d92d75) (commentary)

## Related, outside the theory

Levent Alpöge announced results obtained with Claude on several of the same problems (7 December 2026, per press reports). Those proofs were not public when the coverage we read was written, so we cannot say whether they use related methods.
