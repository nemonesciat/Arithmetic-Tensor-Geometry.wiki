# Minimum predictive geometry

[[Paper XXXVII Minimal predictive states]] · [Interactive rotation experiment](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-4/) · [[Arithmetic links and spatial cuts]]

**What must two successful predictors agree on?** Give both the same set of interventions and questions. Identify two histories when every permitted future test gives the same answer. This defines the smallest exact response record by number of labels. Adding questions can separate histories previously seen as identical.

A shortest code need not have a unique angle or scale. A shear can be reversed at the decoder. A particular geometry appears once we say how to measure response differences. For a finite list of tests, take the largest absolute difference in their answers. Uniform prediction error δ moves pairwise distances by at most 2δ. If distinct true profiles are more than 4δ apart, thresholding at 2δ recovers their partition. Average success alone can miss a rare distinction.

## Three bits that change under observation rules

The world is a uniform three-bit string. Ask for one uniformly chosen bit. A snapshot is stored once. An internally updated record must also be able to compute the next record from the previous record and a supplied action, without returning to the original state. We allow errors in answering the question even when the update has to be exact.

| Stored bits | Snapshot | All bit flips | Flips and cyclic shifts |
| --- | --- | --- | --- |
| 0 | 50% | 50% | 50% |
| 1 | 75% | 66⅔% | 50% |
| 2 | 83⅓% | 83⅓% | 50% |
| 3 | 100% | 100% | 100% |

The majority bit is a good snapshot. But 100 and 010 have the same majority. Flipping their first bits gives 000 and 110 with different majorities. The old majority and the flip instruction cannot determine the new majority.

With all flips allowed, every hidden difference remains hidden after translation by any mask. A cyclic shift can carry any changed bit to the requested position. Thus one collision pairs every state with an indistinguishable state giving the opposite answer. Total parity remains perfectly trackable in one bit. The loss depends on which question is asked.

## How small can interdependent answers be?

Two signs a and b give three answers a, b and ab. Store a and ab instead, and multiplication returns b. In general r bits generate all 2ʳ − 1 nonconstant parity signs. These functions are mutually orthogonal, so an exact linear readout of all of them needs that many real features. The smaller nonlinear record trades storage for computation and requires a query mask.

For exact updates store a basis of a space of queries stable under the transposes of all allowed linear actions. The smallest space containing all required masks and their transforms gives the exact bit count. For approximate answers, maximize the question probability mass captured by such a space under the bit budget.

## What if occasional update errors are allowed?

Follow one parity through its transformed questions. Let D be their mean best error and β twice the best accuracy on any of them minus one. Under uniform independent states, masks and group elements the probability of a wrong next record is at least βD. Pair opposite answers within each stored label. Both members receive the same simulated update, while the best true decoder gains β expected successes over the pair under a random mask. The missing successes require wrong updates. [Assumptions and proof scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-4/)

## Evidence and precedents

All 4,140 partitions passed the inequality. In a separate pilot, 40 small linear networks learned three cyclic readings. Rotating hidden coordinates and compensating the decoder preserved every unrounded answer. Sign quantization changed even the best recoverable accuracy across angles for 19 of 20 width-three networks and 5 of 20 width-six networks. The wider models have twice the sign budget. Both experiments are finite controls.

The minimum quotient follows the tradition of [Shalizi and Crutchfield](https://arxiv.org/abs/cond-mat/9907176), [Barnett and Crutchfield](https://arxiv.org/abs/1412.2690) and [Littman, Sutton and Singh](https://proceedings.neurips.cc/paper_files/paper/2001/hash/1e4d36177d71bbb3558e43af9577d70e-Abstract.html). Compare [predictive rate–distortion](https://arxiv.org/abs/1412.2859), [linear sketches](https://arxiv.org/abs/1611.01879), [the Platonic representation hypothesis](https://arxiv.org/abs/2405.07987), [I-JEPA](https://arxiv.org/abs/2301.08243) and [SpinQuant](https://arxiv.org/abs/2405.16406). The orbit inequality is a candidate for review. Priority is open.

Next investigate nonuniform masks, updates built from local generators and whether the lower bound is sharp under partial symmetry.
